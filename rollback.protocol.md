# Inverse-Op Rollback Protocol (`rollback.protocol.md`)

## 1. Overview

Rather than storing full-document `JSONB` snapshots (which reintroduces TOAST write amplification), this protocol implements **O(1)-per-mutation Undo/Redo** using an append-only **Inverse-Operation Log (`doc_ops`)**.

- `doc_blocks` always holds the **current state** (for fast `doc_read` and `doc_compile`).
- `doc_ops` records only the **before-image `de-op`s** of the rows touched by each revision, allowing instant rollback without scanning `doc_blocks` or replaying from `rev = 0`.

---

## 2. PostgreSQL DDL (`doc_ops`)

```sql
CREATE TABLE doc_ops (
    doc_id       TEXT NOT NULL REFERENCES documents(doc_id) ON DELETE CASCADE,
    rev          INTEGER NOT NULL,           -- The revision produced by this mutation
    op_type      TEXT NOT NULL,              -- "mutate_blocks" | "upsert_table" | "upsert_figure" | "manage_citations" | "compile_meta" | "rollback"
    actor_id     TEXT NOT NULL,
    inverse_ops  JSONB NOT NULL,             -- Array<InverseOp> executed to undo `rev`
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (doc_id, rev)
);
```

- **Retention Window**: Retain the most recent $N$ revisions per document (e.g., `N = 50`; prune `WHERE doc_id = $1 AND rev <= current_rev - 50` periodically or on write).

---

## 3. Deterministic `InverseOp` Primitives (TypeScript)

Because `id`s are immutable and ordering uses Fractional Indexing (`sort_key`), every mutation across `documents`, `doc_blocks`, and `doc_citations` maps to **6 deterministic `de-op` primitives**:

```ts
export type InverseOp =
  | { kind: "delete_blocks"; ids: string[] }
  | { kind: "restore_blocks"; rows: StoredBlockRow[] }
  | { kind: "set_sort_keys"; pairs: Array<{ id: string; sort_key: string }> }
  | { kind: "delete_citations"; keys: string[] }
  | { kind: "restore_citations"; rows: StoredCitationRow[] }
  | { kind: "restore_header"; target: DocumentIR["target"]; meta: DocumentMeta; theme: DocumentTheme };
```

| Mutation (`op`) | Recorded `de-op` (`inverse_ops`) |
| :--- | :--- |
| `doc_mutate_blocks(insert)` | `delete_blocks(inserted_ids)` |
| `doc_mutate_blocks(delete)` | `restore_blocks(deleted_rows)` (restores exact `id` and `sort_key`) |
| `doc_mutate_blocks(replace)` | `delete_blocks(newly_inserted_ids)` + `restore_blocks(overwritten_and_deleted_rows)` |
| `doc_mutate_blocks(move)` | `set_sort_keys(old_pairs)` |
| `doc_upsert_table` / `doc_upsert_figure` | `delete_blocks([id])` if created; `restore_blocks([old_row])` if updated |
| `doc_manage_citations` | `delete_citations(newly_inserted_keys)` + `restore_citations(overwritten_or_deleted_rows)` |
| `doc_compile` Phase-A (`update_*`) | `restore_header(old_target, old_meta, old_theme)` |
| `sort_key` Rebalance (if triggered) | `set_sort_keys(all_pre_rebalance_pairs)` appended in the same `doc_ops` row |

---

## 4. Stack-Ordered, Forward-Moving Rollback Transaction

1. **Stack-Only (`rev DESC`) Constraint**: Rollback MUST revert revisions sequentially from `current_rev` down to `target_rev + 1` in `rev DESC` order—never cherry-picking a single middle revision. This prevents `idx_doc_blocks_label` unique-key collisions if a deleted label was later reused.
2. **Forward-Moving Revision**: Rolling back NEVER decrements `documents.revision` (which would collide with `(doc_id, revision)` `PagedDocument` LRU caches). Instead, it executes the `de-op`s, increments `revision = current_rev + 1`, and records its own `op_type: "rollback"` entry (whose `inverse_ops` enables Redo).

```sql
BEGIN;
SELECT revision FROM documents WHERE doc_id = $1 AND tenant_id = $2 FOR UPDATE;
-- Validate: target_rev < current_rev AND target_rev >= min_retained_rev
SELECT rev, inverse_ops
  FROM doc_ops
 WHERE doc_id = $1 AND rev > $target_rev
 ORDER BY rev DESC;
-- Apply each InverseOp sequentially; collect redo InverseOps into `rollback_inverse_ops`
INSERT INTO doc_ops (doc_id, rev, op_type, actor_id, inverse_ops)
VALUES ($1, current_rev + 1, 'rollback', $actor_id, $rollback_inverse_ops);
UPDATE documents SET revision = revision + 1, updated_at = now() WHERE doc_id = $1;
COMMIT;
```

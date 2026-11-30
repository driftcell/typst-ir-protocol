# PostgreSQL Storage, Fractional Indexing & Concurrency Protocol (`storage.protocol.md`)

## 1. Overview

Storing an entire `DocumentIR` as a single `JSONB` row in PostgreSQL causes severe **MVCC + TOAST write amplification**. This protocol decomposes persistence into **three normalized tables** (`documents`, `doc_blocks`, `doc_citations`), using **Fractional Indexing (`sort_key`)** for $O(1)$ block ordering, **universal `refs` extraction**, and **two-phase lock semantics**.

---

## 2. Canonical PostgreSQL DDL

```sql
-- 1. Lightweight Document Header (Concurrency Lock Anchor + Global Metadata)
CREATE TABLE documents (
    doc_id      TEXT PRIMARY KEY,
    tenant_id   TEXT NOT NULL,
    revision    INTEGER NOT NULL DEFAULT 0,
    target      JSONB NOT NULL DEFAULT '{"format":"pdf"}'::jsonb,
    meta        JSONB NOT NULL DEFAULT '{}'::jsonb,
    theme       JSONB NOT NULL DEFAULT '{"preset":"editorial-report"}'::jsonb,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_documents_tenant ON documents (tenant_id, updated_at DESC);

-- 2. Block-Level Content Table (Zero TOAST Write Amplification)
CREATE TABLE doc_blocks (
    doc_id       TEXT NOT NULL REFERENCES documents(doc_id) ON DELETE CASCADE,
    id           TEXT NOT NULL,               -- Immutable tiktoken-aligned ID (e.g., "oak-42")
    sort_key     TEXT COLLATE "C" NOT NULL,   -- Fractional index for O(1) ordering
    block_type   TEXT NOT NULL,               -- "heading" | "paragraph" | "table" | "figure" | ...
    label        TEXT,                        -- Optional unique semantic label (e.g., "sec:arch")
    payload      JSONB NOT NULL,              -- Single-block fields (content, columns, asset_id, etc.)
    refs         TEXT[] NOT NULL DEFAULT '{}',-- Extracted @key references across ALL rich-text fields
    updated_rev  INTEGER NOT NULL DEFAULT 0,  -- Document revision when this block was last modified
    PRIMARY KEY (doc_id, id)
);

CREATE INDEX idx_doc_blocks_order   ON doc_blocks (doc_id, sort_key COLLATE "C");
CREATE INDEX idx_doc_blocks_outline ON doc_blocks (doc_id, sort_key COLLATE "C") WHERE block_type = 'heading';
CREATE UNIQUE INDEX idx_doc_blocks_label ON doc_blocks (doc_id, label) WHERE label IS NOT NULL;
CREATE INDEX idx_doc_blocks_refs    ON doc_blocks USING GIN (refs);

-- 3. Per-Document Citation Registry (Hayagriva Entries)
CREATE TABLE doc_citations (
    doc_id      TEXT NOT NULL REFERENCES documents(doc_id) ON DELETE CASCADE,
    cite_key    TEXT NOT NULL,
    entry       JSONB NOT NULL,               -- HayagrivaEntry JSON
    updated_rev INTEGER NOT NULL DEFAULT 0,
    PRIMARY KEY (doc_id, cite_key)
);
```

### Universal `refs` Extraction & Cross-Table Uniqueness
1. **Universal `refs` Scanning**: Before persisting ANY block into `doc_blocks`, the ingestion layer MUST scan **all** rich-text strings in that block—including `ParagraphNode.content`, `HeadingNode.content`, `TableCell.content`, `FigureNode.caption`/`note`/`source`, `ListItem.content`, and `QuoteNode.content`—and store deduplicated `@key`s in `doc_blocks.refs`.
2. **Cross-Table Label/Citation Mutual Exclusion**: Every write to `doc_blocks.label` MUST verify no matching `cite_key` exists in `doc_citations`, and every write to `doc_citations.cite_key` MUST verify no matching `label` exists in `doc_blocks`.

### `doc_search` Strategy (Mixed CJK / English)
Because a single document typically contains $10^2$–$10^3$ blocks and queries are strictly scoped by `WHERE doc_id = $1` (scanning only a few hundred rows via `idx_doc_blocks_order`), `doc_search` uses case-insensitive substring matching (`payload::text ILIKE '%' || $2 || '%'`) plus regex word-boundary scoring in Rust—avoiding external CJK tokenizer plugins (`to_tsvector('simple', ...)` fails on Chinese). If a deployment scales beyond 10k blocks per doc, an optional `pg_trgm` GIN index on `payload::text` may be added.

---

## 3. Fractional Indexing (`sort_key`) Rules

`doc_blocks.sort_key` uses **base-62 ASCII lexicographical keys** (`0-9A-Za-z`, ordered strictly by `COLLATE "C"`):

1. **Insert After (`after_id`)**: Compute `midpoint(prev_key, next_key)` in $O(1)$ without touching other rows.
2. **Batch Insert**: When Markdown parses into $k$ blocks, generate $k$ evenly spaced keys within `(prev_key, next_key)`.
3. **Move (`op: "move"`)**: Recompute `sort_key` strictly in the order of `target_ids` (enabling sibling reordering). `after_id` MUST NOT be inside `target_ids`.
4. **Rebalancing**: If `char_length(new_sort_key) > 64`, re-index the document's `sort_key`s in-transaction to compact 2–4 char keys.

---

## 4. Concurrency Control & Transaction Flows

### 4.1 Write Serialization (Header-Row `FOR UPDATE`)
1. **Idempotent Lazy Init**: `INSERT INTO documents (doc_id, tenant_id) VALUES ($1, $2) ON CONFLICT (doc_id) DO NOTHING;`
2. **Acquire Write Lock & Bump Revision**:
   ```sql
   BEGIN;
   SELECT revision FROM documents WHERE doc_id = $1 AND tenant_id = $2 FOR UPDATE;
   -- Perform block/citation mutations (setting updated_rev = current_revision + 1)
   UPDATE documents SET revision = revision + 1, updated_at = now() WHERE doc_id = $1;
   COMMIT;
   ```

### 4.2 Range & Node-Level Conflict Detection (`replace` / `delete` / `move`)
- **`replace [start_id, end_id]`**:
  1. Assert `sort_key(start_id) <= sort_key(end_id)`.
  2. When `X-Base-Revision` is provided, assert **every** block in `sort_key BETWEEN start_key AND end_key` has `updated_rev <= base_revision`.
  3. Reject if any target block in the range is a `FigureNode` (`Use doc_upsert_table / doc_upsert_figure to update #<id>`).
- **`move`**: Reject if `after_id` is in `target_ids`.

### 4.3 Two-Phase `doc_compile` & Deep JSON Merge Patch (`target` / `meta` / `theme`)
Because PostgreSQL `jsonb || jsonb` only performs a **shallow** top-level merge (which would wipe sibling keys inside `theme.typography` or `theme.page`), Phase-A MUST perform **RFC 7396 Deep Merge + `null` key stripping** (either in Rust after `SELECT ... FOR UPDATE` or via explicit sub-object merging in SQL):

1. **Phase A (Conditional Micro-Write Tx)**: Executed ONLY if `update_target`, `update_meta`, or `update_theme` is non-empty:
   ```sql
   BEGIN;
   SELECT revision FROM documents WHERE doc_id = $1 AND tenant_id = $2 FOR UPDATE;
   UPDATE documents
      SET target = jsonb_strip_nulls(target || COALESCE($3, '{}'::jsonb)),
          meta   = jsonb_strip_nulls(meta   || COALESCE($4, '{}'::jsonb)),
          theme  = jsonb_strip_nulls(
                     theme || COALESCE($5, '{}'::jsonb) ||
                     jsonb_build_object(
                       'page',       COALESCE(theme->'page', '{}'::jsonb)       || COALESCE($5->'page', '{}'::jsonb),
                       'typography', COALESCE(theme->'typography', '{}'::jsonb) || COALESCE($5->'typography', '{}'::jsonb)
                     )
                   ),
          revision = revision + 1,
          updated_at = now()
    WHERE doc_id = $1 AND tenant_id = $2;
   COMMIT;
   ```
2. **Phase B (Lock-Free Snapshot Compile)**:
   ```sql
   BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY;
   SELECT revision, target, meta, theme FROM documents WHERE doc_id = $1 AND tenant_id = $2;
   SELECT id, block_type, label, payload FROM doc_blocks WHERE doc_id = $1 ORDER BY sort_key COLLATE "C" ASC;
   SELECT cite_key, entry FROM doc_citations WHERE doc_id = $1 ORDER BY cite_key ASC;
   COMMIT;
   ```
3. **Shared `PagedDocument` LRU Cache**: Cache compiled `PagedDocument` keyed by `(doc_id, revision)` with bounded capacity (e.g., `max_entries = 32` or byte-budget eviction). Because `update_target` also bumps `revision`, PDF/UA-1 vs. standard PDF caches never collide (HTML export uses Typst's `HtmlDocument` pipeline and bypasses `PagedDocument` cache).

# PostgreSQL Storage, Fractional Indexing & Concurrency Protocol (`storage.protocol.md`)

## 1. Overview

Storing an entire `DocumentIR` as a single `JSONB` row in PostgreSQL causes severe **MVCC + TOAST write amplification** (every single-paragraph edit rewrites the entire compressed TOAST blob and full-page WAL). This protocol decomposes persistence into **three normalized tables** (`documents`, `doc_blocks`, `doc_citations`), using **Fractional Indexing (`sort_key`)** for $O(1)$ block ordering and **header-row locking (`FOR UPDATE`)** for zero-contention concurrency control.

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
    refs         TEXT[] NOT NULL DEFAULT '{}',-- Extracted @key references for O(1) citation checks
    updated_rev  INTEGER NOT NULL DEFAULT 0,  -- Document revision when this block was last modified
    PRIMARY KEY (doc_id, id)
);

-- Fast ordered document/section reads, outline projections, and full-text search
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

*(Note: Managed SSR ECharts outputs referenced by `FigureNode.body.asset_id` are resolved via the platform's existing chart/artifact store keyed by `(tenant_id, doc_id, asset_id)` without requiring LLM file uploads.)*

---

## 3. Fractional Indexing (`sort_key`) Rules

Integer `position` columns force $O(N)$ row rewrites on mid-document insertions. Instead, `doc_blocks.sort_key` uses **base-62 ASCII lexicographical keys** (`0-9A-Za-z`, ordered strictly by `COLLATE "C"`):

1. **Insert After (`after_id`)**:
   - Look up `prev_key` of `after_id` (or `NULL` if prepending at index 0) and `next_key` of the immediately following block (`ORDER BY sort_key COLLATE "C" ASC LIMIT 1`).
   - Compute `midpoint(prev_key, next_key)` in $O(1)$ without touching any other rows.
   - Example: inserting between `"a0"` and `"a1"` yields `"a0V"`.
2. **Batch Insert (`doc_mutate_blocks` with multi-block Markdown)**:
   - When a single Markdown payload parses into $k$ blocks, generate $k$ evenly spaced keys within `(prev_key, next_key)` and `INSERT` them in a single multi-row statement.
3. **Move (`op: "move"`)**:
   - Recomputes `sort_key` only for the moved `target_ids` between the new `prev_key` and `next_key`.
4. **Rebalancing**:
   - If `char_length(new_sort_key) > 64` (rare in <1,000-block reports), trigger an in-transaction re-indexing of the document's `sort_key`s to compact 2–4 char keys.

---

## 4. Concurrency Control & Transaction Flows

### 4.1 Write Serialization (Header-Row `FOR UPDATE`)
To prevent **Lost Updates** when an LLM emits parallel tool calls in a single turn (or when multiple subagents write concurrently) **without** forcing the LLM to pass `expected_revision`:

1. **Idempotent Lazy Init** (for pre-allocated `doc_id`s in Stateless Streamable HTTP):
   ```sql
   INSERT INTO documents (doc_id, tenant_id)
   VALUES ($1, $2)
   ON CONFLICT (doc_id) DO NOTHING;
   ```
2. **Acquire Document Write Lock & Bump Revision**:
   ```sql
   BEGIN;
   SELECT revision FROM documents WHERE doc_id = $1 AND tenant_id = $2 FOR UPDATE;
   -- Perform block/citation mutations (setting updated_rev = current_revision + 1)
   UPDATE documents SET revision = revision + 1, updated_at = now() WHERE doc_id = $1;
   COMMIT;
   ```

### 4.2 Node-Level Conflict Detection (`replace` / `delete`)
When a Host runtime forwards `X-Base-Revision` (the `revision` from the Agent's most recent `doc_read`):
- **`insert` / `upsert_citations`**: Safe to merge under the `FOR UPDATE` lock as long as `after_id` still exists.
- **`replace` / `delete`**: Check `updated_rev` of the target rows in `doc_blocks`:
  - If every target block has `updated_rev <= base_revision`, proceed silently even if other sections were edited.
  - If any target block has `updated_rev > base_revision` (or was already deleted), abort and return a concise Askama conflict receipt:
    ```text
    CONFLICT #jade-19: modified at rev=5; run doc_read(node_ids=["jade-19"]) first
    ```

### 4.3 Non-Blocking `doc_compile` & `doc_preview` Snapshots
`doc_compile` and `doc_preview` MUST NOT acquire `FOR UPDATE`. They read a consistent snapshot in a short read-only transaction, release the DB connection immediately, and run Askama + Typst compilation (or reuse the `(doc_id, revision)` `PagedDocument` cache) out of transaction:

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY;
SELECT revision, target, meta, theme FROM documents WHERE doc_id = $1 AND tenant_id = $2;
SELECT id, block_type, label, payload FROM doc_blocks WHERE doc_id = $1 ORDER BY sort_key COLLATE "C" ASC;
SELECT cite_key, entry FROM doc_citations WHERE doc_id = $1 ORDER BY cite_key ASC;
COMMIT;
```

---

## 5. Fast Queries Enabled by the Schema

- **`doc_get_outline`**: Queries only `idx_doc_blocks_outline` (`WHERE block_type = 'heading'`), skipping all paragraph/table/figure payloads.
- **`doc_search`**: Scans `doc_blocks.payload::text ILIKE $2` (optionally accelerated with a `pg_trgm` GIN index) ordered by `sort_key COLLATE "C"`, returning only `#node_id` and ~30-char snippets.
- **`doc_manage_citations(op: "delete" | "prune")`**: Uses `idx_doc_blocks_refs` (`WHERE doc_id = $1 AND refs @> ARRAY[$2]`) to verify referential integrity in $O(1)$ index time without loading document text.

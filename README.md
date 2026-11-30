# Typst Agent IR Protocol (`v1.3.2` — Implementation-Ready Baseline)

This specification defines the **Intermediate Representation (IR)** and **MCP Tool Contract** for an AI-Agent-driven document authoring system that compiles deterministically to **Typst 0.15.x** (targeting PDF/UA-1, PDF/A-2a, HTML/MathML, and SVG).

## 1. Design Philosophy

1. **Single Source of Truth (PostgreSQL Block IR) vs. Zero-Loss Markdown Surface**:
   - The server stores a strongly typed, flat, addressable IR across PostgreSQL tables (`documents`, `doc_blocks` with Fractional Indexing, `doc_citations`, plus `doc_ops` inverse-op undo log) to eliminate TOAST write amplification.
   - Agents read and write **compact Markdown** (with inline `$math$`, `^[footnote]`, `@ref`/`@cite`, and minimal `<!-- #id [k=v] -->` non-default attribute anchors) parsed via `pulldown-cmark` (`ENABLE_MATH`, `ENABLE_TABLES`, `ENABLE_STRIKETHROUGH`, `ENABLE_FOOTNOTES`) + AST post-processing.
2. **Dual-Channel MCP Responses (`rmcp` + Askama)**:
   - `CallToolResult.content`: Rendered via **Askama** micro-templates into token-efficient plain text / Markdown (zero-echo receipts, `<!-- #<id> -->` anchors, single-line lint hints) plus `ImageContent` (`image/png`) for visual inspection via `doc_preview`.
   - `CallToolResult.structured_content`: Returns full strongly typed JSON payloads (`revision`, IR diffs, `BlockNode[]` with `refs`, outline trees, mapped diagnostics) for the host UI, preview canvas, and validators.
3. **Stateless Multi-Tenant Isolation (`DocScope`) & Two-Phase Lock Semantics**:
   - Tools never accept `doc_id` or `tenant_id` from the LLM. Under Stateless Streamable HTTP (`rmcp 3.x`), `DocScope` is bound out-of-band via `http::request::Parts` (Scoped JWT, Path `/mcp/docs/{doc_id}`, or `X-Doc-Id`) with idempotent Lazy Init.
   - Concurrent writes serialize via `SELECT ... FOR UPDATE` on `documents` plus range/node-level `updated_rev` conflict detection; `doc_compile` splits conditional `update_target`/`update_meta`/`update_theme` into a microsecond Phase-A write tx before running Phase-B lock-free `REPEATABLE READ` snapshot compilation.
   - Every mutation records an O(1) `de-op` (`InverseOp`) in `doc_ops` for stack-ordered, forward-moving `doc_rollback`.
4. **System-Generated Chart Assets & Zero Raw-Typst Escape Hatches**:
   - All visual assets are produced by data + SSR ECharts and referenced via managed `asset_id`s—never arbitrary file paths or raw Typst drawing scripts.
5. **Native `typst-syntax` Math Validation & Multi-Page `doc_preview` Cropping**:
   - Math expressions pass a ~60-symbol single-pass `phf::Map` normalizer and `typst_syntax::parse_math` ingestion check (with static hints for parameterized LaTeX constructs).
   - Inline-attached zero-layout `#metadata("ir:start/end:#<id>")` markers let `doc_compile` and `doc_preview` share a single `(doc_id, revision)` `PagedDocument` LRU cache and support multi-page full-width region cropping without disturbing heading `sticky: true` or `par.spacing`.

## 2. Compilation Pipeline

```text
Agent (Markdown + @refs + structured tool calls)
   │  [1. Ingestion: DocScope + FOR UPDATE tx + pulldown-cmark + math norm/lint + doc_ops]
   ▼
PostgreSQL IR (documents + doc_blocks [sort_key, refs] + doc_citations + doc_ops [de-op])
   │  [2. Transpiler: REPEATABLE READ snapshot + .typ + inline #metadata markers + Source Map]
   ▼
Typst 0.15.x Source (.typ + bundled #ir-figure / theme macros + bytes(hayagriva_yaml))
   │  [3. Typst Compiler (Shared PagedDocument LRU Cache)]
   ▼
PDF / HTML / SVG + Mapped Diagnostics + Cropped PNG Previews (Askama + ImageContent + JSON)
```

## 3. Consolidated MCP Tool Surface (10 Orthogonal Tools)

| Tool | Responsibility |
| :--- | :--- |
| `doc_get_outline` | Compact indented outline (`#id`, `[H1..H6]`, `label`, block/char counts) + optional `meta`/`citations` summary |
| `doc_read` | Read blocks by `section_id` or `node_ids` in zero-loss Markdown with minimal `<!-- #<id> [k=v] -->` anchors |
| `doc_search` | Lightweight full-text search across blocks (`ILIKE` + boundary scoring) returning `#node_id`s and snippets |
| `doc_mutate_blocks` | Insert, range-replace (with ID inheritance), delete, or move Markdown blocks (`insert` \| `replace` \| `delete` \| `move`) |
| `doc_upsert_table` | Create or tri-state partially update (`T \| null \| undefined`) structured tables with `caption`, `note`, `source` |
| `doc_upsert_figure` | Create or tri-state partially update captioned SSR ECharts figures by managed `asset_id` with `alt` |
| `doc_manage_citations` | Manage PostgreSQL Hayagriva bibliography entries (`upsert` \| `list` \| `delete` \| `prune`) |
| `doc_rollback` | Stack-ordered forward-moving rollback to `target_rev` (default `current_rev - 1`) via `doc_ops` `de-op`s |
| `doc_compile` | Two-phase target/meta/theme merge + lock-free Typst compile to PDF/HTML/SVG with `#node_id` diagnostics |
| `doc_preview` | Render cropped block-level (`node_ids`, including multi-page slices), section, or page PNGs (`ImageContent`) |

## 4. Protocol Index

| File | Scope |
| :--- | :--- |
| [`document.protocol.md`](./document.protocol.md) | Root `DocumentIR` contract, `meta`, `theme`, `DocScope`, PDF/UA-1 & inline `#metadata` attachment rules |
| [`tools.protocol.md`](./tools.protocol.md) | Complete Request, Askama `content` micro-templates, `ImageContent`, and `structured_content` for all 10 tools |
| [`storage.protocol.md`](./storage.protocol.md) | PostgreSQL 3-table DDL, `doc_search` `ILIKE`, Fractional Indexing, Rust-side merge Phase-A tx, and LRU cache |
| [`rollback.protocol.md`](./rollback.protocol.md) | `doc_ops` DDL, 6 `InverseOp` (`de-op`) primitives, stack-ordered forward-moving rollback, and Redo support |
| [`heading.protocol.md`](./heading.protocol.md) | `heading` node contract, non-default `[outlined/numbering]` round-trip, and outline projection |
| [`paragraph.protocol.md`](./paragraph.protocol.md) | `paragraph` node contract, `align` (`#set par(justify: true)`), `[]` escaping, and `phf::Map` math normalizer |
| [`table.protocol.md`](./table.protocol.md) | `table` node contract, `rows=N` preview folding (>15 rows), partial updates, and `FigureNode` protection |
| [`figure.protocol.md`](./figure.protocol.md) | `figure` wrapper contract, managed `asset_id` (SSR ECharts), tri-state patch, and `alt` rules |
| [`citations.protocol.md`](./citations.protocol.md) | `HayagrivaEntry`, `BibliographyNode` (Typst 0.15 multi-bib), and `doc_manage_citations` |
| [`blocks.protocol.md`](./blocks.protocol.md) | `ListNode`, `CodeBlockNode`, `MathBlockNode`, `QuoteNode`, `DividerNode`, `OutlineNode`, and `replace` ID inheritance |

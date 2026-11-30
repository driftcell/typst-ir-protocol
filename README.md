# Typst Agent IR Protocol (`v1.2`)

This specification defines the **Intermediate Representation (IR)** and **MCP Tool Contract** for an AI-Agent-driven document authoring system that compiles deterministically to **Typst 0.15.x** (targeting PDF/UA-1, PDF/A-2a, HTML/MathML, and SVG).

## 1. Design Philosophy

1. **Single Source of Truth (PostgreSQL Block IR) vs. Agent Surface (Markdown)**:
   - The server stores a strongly typed, flat, addressable IR across PostgreSQL tables (`documents`, `doc_blocks` with Fractional Indexing, `doc_citations`) to eliminate TOAST write amplification.
   - Agents read and write **compact Markdown** (with inline `$math$`, `^[footnote]`, and `@ref`/`@cite` syntax) parsed via `pulldown-cmark` (`ENABLE_MATH`, `ENABLE_TABLES`, `ENABLE_STRIKETHROUGH`, `ENABLE_FOOTNOTES`) to minimize token overhead and eliminate JSON syntax errors.
2. **Dual-Channel MCP Responses (`rmcp` + Askama)**:
   - `CallToolResult.content`: Rendered via **Askama** micro-templates into token-efficient plain text / Markdown (zero-echo receipts, `<!-- #<id> -->` anchors, single-line lint hints) plus `ImageContent` (`image/png`) for visual inspection via `doc_preview`.
   - `CallToolResult.structured_content`: Returns full strongly typed JSON payloads (`revision`, IR diffs, `BlockNode[]` with `refs`, outline trees, mapped diagnostics) for the host UI, preview canvas, and validators.
3. **Stateless Multi-Tenant Isolation (`DocScope`) & Header-Lock Concurrency**:
   - Tools never accept `doc_id` or `tenant_id` from the LLM. Under Stateless Streamable HTTP (`rmcp 3.x`), `DocScope` is bound out-of-band via `http::request::Parts` (Scoped JWT, Path `/mcp/docs/{doc_id}`, or `X-Doc-Id`) with idempotent Lazy Init.
   - Concurrent writes (e.g., parallel LLM tool calls) serialize via `SELECT ... FOR UPDATE` on `documents` plus node-level `updated_rev` conflict detection, while `doc_compile` and `doc_preview` read lock-free `REPEATABLE READ` snapshots.
4. **System-Generated Chart Assets & Zero Raw-Typst Escape Hatches**:
   - All visual assets are produced by data + SSR ECharts and referenced via managed `asset_id`s—never arbitrary file paths or raw Typst drawing scripts (`TypstRaw*` removed).
5. **Native `typst-syntax` Math Validation & Block-Level Visual Preview**:
   - Math expressions are validated at ingestion time via `typst_syntax::parse_math` (plus lightweight common LaTeX symbol normalization), eliminating `mitex` Wasm overhead.
   - Vision-capable Agents inspect layout and overflow directly via `doc_preview` (`node_ids` full-width cropped strips or page previews).
6. **Tiktoken-Aligned Immutable Node IDs & Typst 0.14 / 0.15 Alignment**:
   - Server-generated short BPE-friendly IDs (`oak-42`, `jade-19`); explicit separation between `#title()` and `heading(level: 1)`; PDF/UA-1 + PDF/A-2a compliance (`alt` on images, `table.header` + row-header columns); native `.pdf`/`.svg` vector charts, variable font weights (`100..900`), `#divider()`, and scoped multiple bibliographies.

## 2. Compilation Pipeline

```text
Agent (Markdown + @refs + structured tool calls)
   │  [1. Ingestion: DocScope auth + FOR UPDATE tx + pulldown-cmark + typst_syntax::parse_math + lint]
   ▼
PostgreSQL IR (documents + doc_blocks [sort_key] + doc_citations)
   │  [2. Transpiler: REPEATABLE READ snapshot + .typ emission + line-to-node_id source map]
   ▼
Typst 0.15.x Source (.typ + bundled #ir-figure / theme macros + bytes(hayagriva_yaml))
   │  [3. Typst Compiler (Native)]
   ▼
PDF / HTML / SVG + Mapped Diagnostics + Cropped PNG Previews (Askama + ImageContent + JSON)
```

## 3. Consolidated MCP Tool Surface (9 Orthogonal Tools)

| Tool | Responsibility |
| :--- | :--- |
| `doc_get_outline` | Compact indented outline (`#id`, `[H1..H6]`, `label`, block/char counts) + optional `meta`/`citations` summary |
| `doc_read` | Read blocks by `section_id` or `node_ids` in compact Markdown with minimal `<!-- #<id> -->` anchors |
| `doc_search` | Lightweight full-text search across blocks returning matching `#node_id`s and short snippets |
| `doc_mutate_blocks` | Insert, range-replace, delete, or move Markdown blocks in-stream (`insert` \| `replace` \| `delete` \| `move`) |
| `doc_upsert_table` | Create/update structured tables (`(string \| TableCell)[][]`, spans, headers/footers, `caption`, `note`, `source`) |
| `doc_upsert_figure` | Create/update captioned SSR ECharts / system-generated chart figures by managed `asset_id` with `alt` |
| `doc_manage_citations` | Manage PostgreSQL Hayagriva bibliography entries (`upsert` \| `list` \| `delete` \| `prune`) |
| `doc_compile` | Optionally patch `meta`/`theme`, transpile IR to `.typ`, and compile to PDF/HTML/SVG with `#node_id`-mapped diagnostics |
| `doc_preview` | Render cropped block-level (`node_ids`), section-level, or page-level PNGs (`ImageContent`) for VLM visual inspection |

## 4. Protocol Index

| File | Scope |
| :--- | :--- |
| [`document.protocol.md`](./document.protocol.md) | Root `DocumentIR` contract (`v1.2`), `meta`, `theme`, `citations` registry, and Stateless Streamable HTTP `DocScope` |
| [`tools.protocol.md`](./tools.protocol.md) | Complete Request, Askama `content` micro-templates, `ImageContent`, and `structured_content` schemas for all 9 MCP tools |
| [`storage.protocol.md`](./storage.protocol.md) | PostgreSQL 3-table DDL (`documents`, `doc_blocks`, `doc_citations`), Fractional Indexing `sort_key`, and concurrency locks |
| [`heading.protocol.md`](./heading.protocol.md) | `heading` node contract, outline projection, and `title` separation |
| [`paragraph.protocol.md`](./paragraph.protocol.md) | `paragraph` node contract, inline markup, `^[footnote]`, `typst-syntax` math check, and `@ref`/`@cite` resolution |
| [`table.protocol.md`](./table.protocol.md) | `table` node contract, `(string \| TableCell)` compact input, spans, row/col headers, and accessibility |
| [`figure.protocol.md`](./figure.protocol.md) | `figure` wrapper contract, managed `asset_id` (SSR ECharts), breakable vs. unbreakable `#ir-figure`, and `alt` rules |
| [`citations.protocol.md`](./citations.protocol.md) | `HayagrivaEntry`, `BibliographyNode` (Typst 0.15 multi-bib), and `doc_manage_citations` (`upsert`/`list`/`delete`/`prune`) |
| [`blocks.protocol.md`](./blocks.protocol.md) | `ListNode`, `CodeBlockNode`, `MathBlockNode`, `QuoteNode` (GFM alerts), `DividerNode`, `OutlineNode`, and `doc_mutate_blocks` |

# Typst Agent IR Protocol (`v1.1`)

This specification defines the **Intermediate Representation (IR)** and **MCP Tool Contract** for an AI-Agent-driven document authoring system that compiles deterministically to **Typst 0.15.x** (targeting PDF/UA-1, PDF/A-2a, HTML/MathML, and SVG).

## 1. Design Philosophy

1. **Single Source of Truth (PostgreSQL Block IR) vs. Agent Surface (Markdown)**:
   - The server stores a strongly typed, flat, addressable IR across three PostgreSQL tables (`documents`, `doc_blocks` with Fractional Indexing, `doc_citations`) to eliminate TOAST write amplification.
   - Agents read and write **compact Markdown** (with inline `$math$`, `^[footnote]`, and `@ref`/`@cite` syntax) parsed via `pulldown-cmark` (`ENABLE_MATH`, `ENABLE_TABLES`, `ENABLE_STRIKETHROUGH`, `ENABLE_FOOTNOTES`) to minimize token overhead and eliminate JSON syntax errors.
2. **Dual-Channel MCP Responses (`rmcp` + Askama)**:
   - `CallToolResult.content`: Rendered via **Askama** micro-templates into token-efficient plain text / Markdown (zero-echo receipts, `<!-- #<id> -->` anchors, single-line lint hints) for the LLM context.
   - `CallToolResult.structured_content`: Returns full strongly typed JSON payloads (`revision`, IR diffs, `BlockNode[]` with `refs`, outline trees, mapped diagnostics) for the host UI, preview canvas, and validators.
3. **Stateless Multi-Tenant Isolation (`DocScope`) & Header-Lock Concurrency**:
   - Tools never accept `doc_id` or `tenant_id` from the LLM. Under Stateless Streamable HTTP (`rmcp 3.x`), `DocScope` is bound out-of-band via `http::request::Parts` (Scoped JWT, Path `/mcp/docs/{doc_id}`, or `X-Doc-Id`) with idempotent Lazy Init.
   - Concurrent writes (e.g., parallel LLM tool calls) serialize via `SELECT ... FOR UPDATE` on `documents` plus node-level `updated_rev` conflict detection, while `doc_compile` reads a lock-free `REPEATABLE READ` snapshot.
4. **Tiktoken-Aligned Immutable Node IDs**:
   - Structural node `id`s are **server-generated upon ingestion** and remain immutable for the lifetime of the node (never sequential `p_1` / `p_2` counters, and never content hashes).
   - IDs use BPE-friendly short tokens (e.g., `oak-42`, `jade-19` from a curated single-token word list, or shuffled 3–4 digit codes) to minimize token cost (2–3 tokens) and prevent LLM transcription errors.
   - Semantic `label`s (e.g., `sec:intro`, `fig:arch`) are decoupled from `id` and may be specified by the Agent for `@` cross-referencing.
5. **Typst 0.14 / 0.15 Alignment**:
   - Explicit separation between document `title` (`#title()`) and `heading(level: 1)`.
   - First-class accessibility (`alt` on images vs. raw figures, `table.header` + row-header columns) for PDF/UA-1 + PDF/A-2a compliance.
   - Native `.pdf` vector image support, variable font weights (`100..900`), `#divider()` thematic breaks, and scoped multiple bibliographies (`target`, `group`).

## 2. Compilation Pipeline

```text
Agent (Markdown + @refs + structured tool calls)
   │  [1. Ingestion: DocScope auth + FOR UPDATE tx + pulldown-cmark + @key scanner + lint]
   ▼
PostgreSQL IR (documents + doc_blocks [sort_key] + doc_citations)
   │  [2. Transpiler: REPEATABLE READ snapshot + .typ emission + line-to-node_id source map]
   ▼
Typst 0.15.x Source (.typ + bundled #ir-figure / theme macros + bytes(hayagriva_yaml))
   │  [3. Typst Compiler (Native or Wasm)]
   ▼
PDF (PDF/UA-1 + PDF/A-2a) / HTML / SVG + Mapped Diagnostics (Askama content + JSON structured)
```

## 3. Consolidated MCP Tool Surface (7 Orthogonal Tools)

| Tool | Responsibility |
| :--- | :--- |
| `doc_get_outline` | Compact indented outline (`#id`, `[H1..H6]`, `label`, block/char counts) + optional `meta`/`citations` summary |
| `doc_read` | Read blocks by `section_id` or `node_ids` in compact Markdown with minimal `<!-- #<id> -->` anchors |
| `doc_mutate_blocks` | Insert, range-replace, delete, or move Markdown blocks in-stream (`insert` \| `replace` \| `delete` \| `move`) |
| `doc_upsert_table` | Create/update structured tables (`(string \| TableCell)[][]`, spans, headers/footers, `caption`, `note`, `source`) |
| `doc_upsert_figure` | Create/update captioned images (PNG/JPEG/SVG/PDF) or `typst_raw` diagrams (`CeTZ`) with accessibility `alt` |
| `doc_manage_citations` | Manage in-memory/PG Hayagriva bibliography entries (`upsert` \| `list` \| `delete` \| `prune`) |
| `doc_compile` | Optionally patch `meta`/`theme`, transpile IR to `.typ`, and compile to PDF/HTML/SVG with `#node_id`-mapped diagnostics |

## 4. Protocol Index

| File | Scope |
| :--- | :--- |
| [`document.protocol.md`](./document.protocol.md) | Root `DocumentIR` contract, `meta`, `theme`, `citations` registry, and Stateless Streamable HTTP `DocScope` |
| [`tools.protocol.md`](./tools.protocol.md) | Complete Request, Askama `content` micro-templates, and `structured_content` schemas for all 7 MCP tools |
| [`storage.protocol.md`](./storage.protocol.md) | PostgreSQL 3-table DDL (`documents`, `doc_blocks`, `doc_citations`), Fractional Indexing `sort_key`, and concurrency locks |
| [`heading.protocol.md`](./heading.protocol.md) | `heading` node contract, outline projection, and `title` separation |
| [`paragraph.protocol.md`](./paragraph.protocol.md) | `paragraph` node contract, inline markup, `^[footnote]`, and `@ref`/`@cite` resolution |
| [`table.protocol.md`](./table.protocol.md) | `table` node contract, `(string \| TableCell)` compact input, spans, row/col headers, and accessibility |
| [`figure.protocol.md`](./figure.protocol.md) | `figure` wrapper contract, breakable vs. unbreakable `#ir-figure`, width measurement safety, and `alt` rules |
| [`citations.protocol.md`](./citations.protocol.md) | `HayagrivaEntry`, `BibliographyNode` (Typst 0.15 multi-bib), and `doc_manage_citations` (`upsert`/`list`/`delete`/`prune`) |
| [`blocks.protocol.md`](./blocks.protocol.md) | `ListNode`, `CodeBlockNode`, `MathBlockNode`, `QuoteNode` (with GFM alerts), `DividerNode`, `OutlineNode`, `TypstRawEscapeNode`, and `doc_mutate_blocks` |

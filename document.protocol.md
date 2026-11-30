# Document Root Protocol (`document.protocol.md`)

## 1. Overview

The `DocumentIR` is the top-level container for a single document. It strictly separates **document metadata** (`meta`), **declarative styling** (`theme`), **bibliography registry** (`citations`), and **ordered semantic content** (`nodes`).

Agents MUST NOT author raw `#set` or `#show` rules inside `nodes`; all global styling is controlled declaratively through `theme`.

---

## 2. Canonical Schema (TypeScript)

```ts
export interface DocumentIR {
  ir_version: "1.3.1";
  /** Monotonic optimistic-concurrency revision incremented on every mutation. */
  revision: number;
  target: {
    format: "pdf" | "html" | "svg";
    standards?: Array<"pdf/ua-1" | "pdf/a-2a" | "pdf/a-2b" | "pdf/a-3b">;
  };
  meta: DocumentMeta;
  theme: DocumentTheme;
  /**
   * Hayagriva citation registry keyed by citation key.
   * Managed via `doc_manage_citations`; rendered by `BibliographyNode` in `nodes`.
   */
  citations: Record<string, HayagrivaEntry>;
  nodes: BlockNode[];
}

export interface DocumentMeta {
  /** Maps to Typst `#title()`. Distinct from `heading(level: 1)`. */
  title: string;
  subtitle?: string;
  authors?: string[];
  /** ISO-8601 date string (YYYY-MM-DD) or "auto". */
  date?: string;
  /** BCP-47 language tag (e.g., "en", "zh"). Maps to `#set text(lang: ...)`. */
  lang: string;
  keywords?: string[];
}

export interface DocumentTheme {
  /** Named built-in Typst template preset (e.g., "editorial-report", "academic-paper"). */
  preset: string;
  page?: {
    paper?: "a4" | "us-letter" | "a5";
    margin?: string | { top?: string; bottom?: string; left?: string; right?: string };
    header?: string;
    footer?: string;
  };
  typography?: {
    body_font?: string;
    heading_font?: string;
    mono_font?: string;
    size?: string;       // e.g., "10.5pt"
    leading?: string;    // e.g., "0.65em"
    /** Supports Typst 0.15 variable font weights (100..900). */
    body_weight?: number;
  };
  heading_numbering?: string | null; // e.g., "1.1", "I.A", or null
  /** Default CSL bibliography style when a `BibliographyNode` omits `style`. */
  bibliography_style?: string;       // e.g., "ieee", "apa", "gb-7714-2015-numeric"
}

export type BlockNode =
  | HeadingNode
  | ParagraphNode
  | FigureNode
  | TableNode
  | ListNode
  | CodeBlockNode
  | MathBlockNode
  | QuoteNode
  | DividerNode
  | OutlineNode
  | BibliographyNode;
```

---

## 3. Structural & Semantic Invariants

1. **Flat Block Sequence**:
   - `nodes` is a flat, ordered array of `BlockNode`s (not nested by section).
   - Hierarchy is derived from `HeadingNode.level`. This keeps insertion, deletion, and movement O(1) by `id`.
2. **Title vs. Level-1 Heading (Typst 0.14+ / 0.15)**:
   - `meta.title` compiles to Typst's `#title()` element (and `#set document(title: ...)`).
   - `HeadingNode(level: 1)` MUST only represent top-level document sections, never the document title.
3. **Immutable Node IDs**:
   - Every node in `nodes` MUST have a unique `id` assigned by the server on creation (`oak-42`, `jade-19`).
4. **Cross-Table Label & Citation Namespace Isolation**:
   - In Typst, `@key` resolves both block `<label>`s and bibliography `cite_key`s.
   - Block `label`s SHOULD use reserved colon namespaces (`sec:*`, `fig:*`, `tbl:*`, `eq:*`, `lst:*`), and `cite_key`s MUST NOT use those reserved prefixes.
   - Write validation MUST enforce cross-table uniqueness between `doc_blocks.label` and `doc_citations.cite_key`.
5. **Clean Agent Read Surface**:
   - Server-computed fields (`refs`, `updated_rev`, `sort_key`) are omitted from Agent-facing read payloads and emitted only in `structured_content`.

---

## 4. Multi-Tenant SaaS & Stateless Streamable HTTP Scope (`rmcp`)

1. **Out-of-Band `DocScope` Binding (Zero LLM `doc_id` Params)**:
   - Tool schemas MUST NOT accept `doc_id` or `tenant_id` from the LLM.
   - Resolved by HTTP gateway/middleware (`Scoped Bearer JWT`, `POST /mcp/docs/{doc_id}`, or `X-Doc-Id`) and extracted via `Extension<http::request::Parts>`.
2. **Pre-Allocated ID + Idempotent Lazy Init**:
   - On the first tool call for an uninitialized `(tenant_id, doc_id)`, the server executes `INSERT INTO documents (doc_id, tenant_id) VALUES ($1, $2) ON CONFLICT DO NOTHING`.
3. **Externalized Persistence**:
   - State is persisted in PostgreSQL (`storage.protocol.md`), never in process memory.

---

## 5. Transpilation & Compliance Rules (`DocumentIR -> .typ`)

1. **PDF/UA-1 Pre-Checks**: When `target.standards` includes `"pdf/ua-1"`, `doc_compile` MUST reject empty `meta.title` or `meta.lang` before invoking Typst.
2. **Font & Missing-Glyph Guardrails**: Emit `text(lang: meta.lang, fallback: false)` (or surface missing-glyph compiler warnings mapped to `#node_id`) so missing CJK/system fonts never silently render tofu (`□`) while reporting success.
3. **Unified String Literal Escaping (`typst_str_literal`)**: Every user/Agent string emitted into Typst string literals—including `#set document(...)`, `header`/`footer`, `#raw(...)`, `#link(...)`, `#image(..., alt: ...)`, and `bytes(...)`—MUST pass through `typst_str_literal` (`\` → `\\`, `"` → `\"`, wrapped in `"..."`) to prevent syntax breaks or code injection.
4. **Inline-Attached Preview Markers (Zero Layout Side-Effects)**:
   - Always emit `#metadata("ir:start:#<id>")` and `#metadata("ir:end:#<id>")` while recording the line-to-`node_id` Source Map.
   - **NEVER** emit `ir:start` / `ir:end` as standalone blank-line blocks between paragraphs (which interferes with `v(weak: true)` or heading `sticky: true`).
   - **Element-Specific Placement**:
     - `HeadingNode` (preserving `sticky: true` and `<label>`): `#heading(level: 2)[#metadata("ir:start:#oak-12")Title#metadata("ir:end:#oak-12")] <sec:arch>`
     - `FigureNode` (including floating `placement: "top" | "bottom"`): emit markers **inside** `#ir-figure` around its content, not outside `#figure`.
     - Standard unlabelled blocks: wrap tightly inline `#[#metadata("ir:start:#id")<block_expr>#metadata("ir:end:#id")]`.
   - Because markers are always present with zero layout impact, `doc_compile` and `doc_preview` safely share the same `(doc_id, revision)` `PagedDocument` LRU cache (PDF pipeline; HTML export uses Typst's `HtmlDocument` pipeline).
5. Auto-append `#bibliography(__ir_bib, style: ...)` if `@cite`s exist without an explicit `BibliographyNode`.
6. Map Typst compiler errors and layout convergence warnings back to `#node_id` via the Source Map.

---

## 6. Associated MCP Tools (`rmcp`)

Full Request, Askama `content` templates, `ImageContent` preview specs, and `structured_content` schemas for all 9 tools are specified in [`tools.protocol.md`](./tools.protocol.md).

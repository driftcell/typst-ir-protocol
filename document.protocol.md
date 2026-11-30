# Document Root Protocol (`document.protocol.md`)

## 1. Overview

The `DocumentIR` is the top-level container for a single document. It strictly separates **document metadata** (`meta`), **declarative styling** (`theme`), **bibliography registry** (`citations`), and **ordered semantic content** (`nodes`).

Agents MUST NOT author raw `#set` or `#show` rules inside `nodes`; all global styling is controlled declaratively through `theme`.

---

## 2. Canonical Schema (TypeScript)

```ts
export interface DocumentIR {
  ir_version: "1.2";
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
   - Every node in `nodes` MUST have a unique `id` assigned by the server on creation.
   - `id`s are tiktoken-aligned short identifiers (e.g., `oak-42`, `jade-19`).
4. **Label & Citation Registry**:
   - The server maintains an index of all declared `label`s across `nodes` and all citation keys in `DocumentIR.citations`.
   - Any dangling `@key` in `nodes` MUST be surfaced immediately as a non-blocking lint warning in the mutating tool's `CallToolResult.content`, with closest candidate keys suggested.
5. **Clean Agent Read Surface**:
   - Server-computed fields (such as `refs` on `ParagraphNode` and `HeadingNode`) are omitted from Agent-facing read payloads to avoid Context Window bloat, and emitted only in `structured_content` for UI/validators.

---

## 4. Multi-Tenant SaaS & Stateless Streamable HTTP Scope (`rmcp`)

In multi-tenant SaaS deployments (especially **Stateless Streamable HTTP** under MCP `2026-07-28` / `rmcp 3.x`, where no sticky `Mcp-Session-Id` state is kept in server memory):

1. **Out-of-Band `DocScope` Binding (Zero LLM `doc_id` Params)**:
   - Tool schemas MUST NOT accept `doc_id` or `tenant_id` from the LLM.
   - The HTTP gateway / middleware resolves an authenticated `DocScope`:
     ```ts
     export interface DocScope {
       tenant_id: string;
       doc_id: string;
       actor_id: string;
     }
     ```
   - Supported binding channels (in order of preference):
     1. **Scoped Bearer JWT**: Claims embed `{ tenant_id, doc_id, actor_id }` against a single `POST /mcp` endpoint.
     2. **URL Path Parameter**: `POST /mcp/docs/{doc_id}` paired with `Authorization: Bearer <token>` ACL verification.
     3. **Internal Service Header**: `X-Doc-Id` header for trusted internal Agent runtimes.
   - `rmcp` extracts `DocScope` inside tool handlers via `Extension<http::request::Parts>` (or `RequestContext<RoleServer>.extensions`).
2. **Pre-Allocated ID + Idempotent Lazy Init**:
   - For "start from blank document" flows, the Host pre-allocates a deterministic/ULID `doc_id` before launching the MCP connection.
   - On the first tool call for an uninitialized `(tenant_id, doc_id)`, the server executes an idempotent lazy initialization (`INSERT ... ON CONFLICT DO NOTHING`) to create the empty `DocumentIR` (`revision: 0`).
3. **Externalized Persistence & Document-Level Locking**:
   - `DocumentIR` state MUST be persisted externally in PostgreSQL (`storage.protocol.md`) keyed by `(tenant_id, doc_id)` rather than held in process memory.

---

## 5. Transpilation Rules (`DocumentIR -> .typ`)

1. Emit `#set document(title: ..., author: ..., date: ..., keywords: ...)` from `meta`.
2. Emit template import and `#set` rules from `theme` (page geometry, fonts, `text(lang: meta.lang)`, `heading(numbering: ...)`).
3. Emit `#title()` if `meta.title` is non-empty.
4. Serialize `DocumentIR.citations` to Hayagriva YAML bytes (`#let __ir_bib_bytes = bytes("...")`) when non-empty.
5. Iterate over `nodes`, emitting each node's `.typ` representation while recording a **Source Map** (`Array<{ node_id, start_line, end_line }>`). In `doc_preview` mode, inject zero-layout `#metadata("ir:start:#<id>")` and `#metadata("ir:end:#<id>")` markers for bounding-box cropping.
6. If `DocumentIR.nodes` contains `@cite` references but no explicit `BibliographyNode`, auto-append a default `#bibliography(__ir_bib_bytes, style: ...)` at the end of the document.
7. On Typst compiler errors or Typst 0.15 layout convergence warnings, map the `.typ` line number back to `node_id` before returning diagnostics to the Agent.

---

## 6. Associated MCP Tools (`rmcp`)

Full Request, Askama `content` templates, `ImageContent` preview specs, and `structured_content` schemas for all 9 tools are specified in [`tools.protocol.md`](./tools.protocol.md).

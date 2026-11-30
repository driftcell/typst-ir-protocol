# Citations & Bibliography Protocol (`citations.protocol.md`)

## 1. Overview

In an Agent-driven workflow, references are discovered dynamically from web searches, APIs, or knowledge bases rather than pre-existing in static `.bib` files. This protocol replaces static file-path configuration with an **in-memory Hayagriva citation registry** (`DocumentIR.citations`) and a dedicated **`doc_manage_citations`** MCP tool, while mapping in-stream **`BibliographyNode`** directly to Typst 0.15's multi-bibliography model.

---

## 2. Canonical Schema (TypeScript)

### 2.1 In-Memory Citation Entry (Hayagriva-Aligned)

```ts
export interface HayagrivaEntry {
  /** Entry type aligned with Hayagriva / CSL. */
  type:
    | "article"
    | "book"
    | "chapter"
    | "proceedings"
    | "report"
    | "thesis"
    | "web"
    | "misc";
  title: string;
  /** Author names (e.g., ["Ashish Vaswani", "Noam Shazeer"] or ["Ministry of Education"]). */
  author?: string[];
  /** Publication date (YYYY, YYYY-MM, or YYYY-MM-DD). */
  date?: string;
  /** Canonical URL for web sources or online papers. */
  url?: string;
  /** Journal, conference proceedings, or publisher name. */
  parent?: {
    type?: "periodical" | "proceedings" | "book" | "blog";
    title?: string;
    volume?: string | number;
    issue?: string | number;
  };
  publisher?: string;
  doi?: string;
  "page-range"?: string;
}
```

### 2.2 In-Stream `BibliographyNode` (Typst 0.15 Multi-Bibliography)

```ts
export interface BibliographyNode {
  /** Immutable server-generated tiktoken-aligned ID (e.g., "bib-01"). */
  id: string;
  type: "bibliography";
  /** Section heading for the reference list (defaults to theme/locale default, e.g., "References"). */
  title?: string | null;
  /** CSL style name or path (e.g., "ieee", "apa", "gb-7714-2015-numeric"). Overrides theme default. */
  style?: string;
  /** Include all entries in `DocumentIR.citations` even if uncited. Defaults to `false`. */
  full?: boolean;
  /**
   * Typst 0.15 `target` selector (e.g., heading label `"sec:chapter1"`) for scoped bibliographies.
   * Defaults to `"auto"` (closest preceding/following scope).
   */
  target?: string | "auto";
  /** Typst 0.15 `group` ID to share or reset numbering across multiple bibliographies. */
  group?: string | null;
}
```

---

## 3. Associated MCP Tool: `doc_manage_citations`

A single 4-operation tool manages the complete citation lifecycle with minimal token overhead:

| Operation | Input | Behavior & Safety Guarantees | `content` (Agent Receipt) |
| :--- | :--- | :--- | :--- |
| `upsert` | `{ op: "upsert", entries: Record<string, HayagrivaEntry> }` | Inserts or updates citation entries by key. Validates `type`, `title`, and key format (`[a-zA-Z0-9_.:-]+`). | Confirms registered `@key`s and flags any missing recommended fields (`date`, `url`). |
| `list` | `{ op: "list", query?: string }` | Searches/lists available keys in `DocumentIR.citations` (filterable by title/author/key substring). | Ultra-compact 1-line-per-entry Markdown: `- @vaswani2017: Attention Is All You Need (2017) [cited: 2x]`. |
| `delete` | `{ op: "delete", keys: string[], force?: boolean }` | **Safe Delete**: Checks `nodes` `refs` index first. Rejects deletion of any key still cited in `nodes` unless `force: true` is passed. | Lists deleted keys, OR `Blocked: @vaswani2017 is still cited in #jade-19, #pine-04 (pass force: true to override)`. |
| `prune` | `{ op: "prune" }` | Scans `DocumentIR.nodes` for all active `@cite` keys and removes every zero-reference dead entry from `DocumentIR.citations`. | Returns `Pruned N unused citations: @old2022, @draft2024` (or `No unused citations found`). |

---

## 4. Transpilation Rules (`DocumentIR.citations + BibliographyNode -> .typ`)

1. **Zero-Disk Hayagriva Bytes Injection**:
   - The server serializes `DocumentIR.citations` to Hayagriva YAML and embeds it via Typst's native `bytes(...)` source parameter:
     ```typst
     #let __ir_bib = bytes("vaswani2017:\n  type: article\n  title: Attention Is All You Need\n  ...")
     ```
2. **In-Stream Rendering**:
   - Each `BibliographyNode` transpiles to:
     ```typst
     #bibliography(
       __ir_bib,
       title: [References],
       style: "gb-7714-2015-numeric",
       full: false,
     )
     ```
   - When `target` or `group` is specified (Typst 0.15+), emits `target: <sec:chapter1>` / `group: "main"`.
3. **Markdown Authoring of `BibliographyNode`**:
   - Agents can place a bibliography at any point in the document via `doc_mutate_blocks` using the directive `<!-- bibliography style="apa" title="参考文献" -->` (or omit it to let `doc_compile` auto-append the default bibliography at the end).

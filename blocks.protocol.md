# Remaining Block Nodes & Stream Mutation Protocol (`blocks.protocol.md`)

## 1. Overview

This specification defines the remaining semantic `BlockNode` types declared in `document.protocol.md` (`ListNode`, `CodeBlockNode`, `MathBlockNode`, `QuoteNode`, `DividerNode`, `OutlineNode`, `TypstRawEscapeNode`) and the formal contract for **`doc_mutate_blocks`**.

---

## 2. Canonical Schemas (TypeScript)

```ts
export interface ListNode {
  id: string;
  type: "list";
  ordered: boolean;
  /** Starting index for ordered lists. Defaults to `1`. */
  start?: number;
  items: ListItem[];
}

export interface ListItem {
  /** Inline-formatted text (flat string, see paragraph.protocol.md). */
  content: string;
  /** Optional nested sub-lists. */
  children?: ListNode[];
}

export interface CodeBlockNode {
  id: string;
  type: "code_block";
  /** Language tag for syntax highlighting (e.g., "rust", "python", "sql"). */
  lang?: string;
  code: string;
  /** Optional caption if wrapped in a listing figure. */
  caption?: string;
  label?: string;
}

export interface MathBlockNode {
  id: string;
  type: "math_block";
  /** Typst display math expression (or server-converted via `mitex`). */
  content: string;
  /**
   * Optional label (e.g., "eq:loss").
   * Equation numbering `(1)` is emitted ONLY when `label` is present.
   */
  label?: string;
}

export interface QuoteNode {
  id: string;
  type: "quote";
  /** Standard blockquote or semantic callout (from GFM alerts `> [!NOTE]`). */
  variant?: "quote" | "note" | "tip" | "warning" | "important";
  /** Optional attribution for standard quotes (e.g., "Ada Lovelace"). */
  attribution?: string;
  /** Inline-formatted paragraphs inside the quote/callout. */
  content: string[];
}

export interface DividerNode {
  id: string;
  type: "divider";
}

export interface OutlineNode {
  id: string;
  type: "outline";
  title?: string | null;
  depth?: number;
  /** Target element kind: headings (default), figures, or tables. */
  target?: "heading" | "figure" | "table";
}

export interface TypstRawEscapeNode {
  id: string;
  type: "typst_raw";
  /** Restricted raw Typst block (disabled in strict mode unless allowlisted). */
  code: string;
}
```

---

## 3. Markdown Ingestion Rules (`pulldown-cmark`)

| Markdown Syntax | Parsed `BlockNode` | Typst 0.15 Transpilation |
| :--- | :--- | :--- |
| `- item` / `1. item` | `ListNode` | `- item` / `+ item` (or `#enum(start: n)[...]`) |
| ```` ```rust ... ``` ```` | `CodeBlockNode` | ```` ```rust ... ``` ```` (wrapped in `#figure` if `caption`/`label` given) |
| `$$ E = m c^2 $$ {#eq:e}` | `MathBlockNode` | `$ E = m c^2 $` (with `#math.equation(numbering: "(1)")` if `label` present) |
| `> quote text` | `QuoteNode(variant: "quote")` | `#quote(block: true)[...]` |
| `> [!NOTE]\n> text` | `QuoteNode(variant: "note")` | Theme `#ir-callout(kind: "note")[...]` macro |
| `---` or `***` | `DividerNode` | `#divider()` (Typst 0.15 native element) |
| `<!-- toc depth=2 -->` | `OutlineNode` | `#outline(depth: 2)` |

---

## 4. Associated MCP Tool: `doc_mutate_blocks`

Replaces fragmented insert/patch/delete/move tools with a single stream-oriented mutation contract:

```ts
export interface DocMutateBlocksInput {
  op: "insert" | "replace" | "delete" | "move";
  /**
   * Anchor block ID for `insert` or `move`.
   * - Omit or `undefined` on `insert`: appends to the end of the document.
   * - `null`: inserts at the very beginning of the document (index 0).
   */
  after_id?: string | null;
  /**
   * Target block IDs for `replace`, `delete`, or `move`:
   * - `replace`: `[start_id]` (single block) or `[start_id, end_id]` (contiguous range).
   * - `delete` / `move`: array of one or more block IDs.
   */
  target_ids?: string[];
  /** Raw Markdown payload (required for `insert` and `replace`). */
  markdown?: string;
}
```

### Immediate Lint Receipt (`CallToolResult.content`)

Every `doc_mutate_blocks` call returns:
1. **Assigned ID Mapping**: e.g., `Inserted 3 blocks after #oak-12: #pine-04 [H2], #jade-19 [P], #fern-08 [List]`.
2. **Inline Lint Warnings** (non-blocking):
   - Unresolved `@key`s with top-3 closest `label` or `citation` suggestions.
   - Duplicate `label` collisions.
   - Math syntax pre-check errors (e.g., unconverted LaTeX macros when `mitex` fallback is disabled).

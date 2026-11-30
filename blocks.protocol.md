# Remaining Block Nodes & Stream Mutation Protocol (`blocks.protocol.md`)

## 1. Overview

This specification defines the remaining semantic `BlockNode` types declared in `document.protocol.md` (`ListNode`, `CodeBlockNode`, `MathBlockNode`, `QuoteNode`, `DividerNode`, `OutlineNode`) and the formal contract for **`doc_mutate_blocks`**.

---

## 2. Canonical Schemas (TypeScript)

```ts
export interface ListNode {
  id: string;
  type: "list";
  ordered: boolean;
  start?: number;
  items: ListItem[];
}

export interface ListItem {
  content: string;
  children?: ListNode[];
}

export interface CodeBlockNode {
  id: string;
  type: "code_block";
  lang?: string;
  code: string;
  caption?: string;
  label?: string;
}

export interface MathBlockNode {
  id: string;
  type: "math_block";
  /** Typst display math expression (normalized + validated via `typst_syntax::parse_math`). */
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
  variant?: "quote" | "note" | "tip" | "warning" | "important";
  attribution?: string;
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
  target?: "heading" | "figure" | "table";
}
```

---

## 3. Two-Step `pulldown-cmark` Ingestion & Zero-Loss Round-Trip

Because standard `pulldown-cmark` does not natively attach `{#label}` after `$$ ... $$` or parse HTML directive comments, ingestion applies a **two-step AST post-processor**:

1. **Display Math Label Extraction**: When `Event::End(TagEnd::Math(DisplayMath))` is immediately followed on the same line by a `Text` event matching `^\s*\{#([a-zA-Z_][a-zA-Z0-9_.:-]*)\}`, strip the suffix and assign `MathBlockNode.label`.
2. **Anchor vs. Directive HTML Comment Disambiguation**:
   - `<!-- #<id> ([...])? -->`: Stored in the parser's **pending anchor register** and attached to the immediately following block.
   - `<!--\s*(toc|bibliography)\b(.*?)-->`: Parsed by a strict `key=value` parser into an `OutlineNode` or `BibliographyNode`, **consuming** any pending anchor register cleanly (preventing double-comment collisions on `doc_read` → `replace` round-trips).
3. **Non-Default Attribute Round-Trip (`meta_tag`)**: On `doc_read`, non-default block attributes serialize in `<!-- #id [k=v] -->` (e.g., `<!-- #code-03 [label=lst:cfg, caption="Config"] -->`, `<!-- #q-02 [attribution="Ada"] -->`) and are restored on `doc_mutate_blocks(op: "replace")`.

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

```ts
export interface DocMutateBlocksInput {
  op: "insert" | "replace" | "delete" | "move";
  /** Anchor for `insert` / `move`. Omit = append to end; `null` = prepend at index 0. */
  after_id?: string | null;
  /** `[start_id]` or `[start_id, end_id]` for `replace`; one or more IDs for `delete` / `move`. */
  target_ids?: string[];
  /** Required for `insert` and `replace`. */
  markdown?: string;
}
```

### `replace` Anchor ID Inheritance & Comment Consumption
- **1:1 Same-Type Replace**: When `target_ids` is `[id]` and the submitted `markdown` parses into 1 block of the same `type`, the server **MUST preserve the original `id`** in-place (incrementing `updated_rev`) whether or not the Agent kept the `<!-- #id [...] -->` header.
  - If `<!-- #id [k=v] -->` is present, parse and apply its non-default attributes.
  - If omitted, reset non-default attributes to standard defaults.
  - Clients MUST NOT forge arbitrary new IDs via HTML comments.
- **1:N or M:N Range Replace**: Any parsed block preceded by `<!-- #existing-id [...] -->` matching a compatible block in the replaced `[start_id, end_id]` range reuses `existing-id`; remaining new blocks receive fresh server-generated short IDs, accurately reported in `inserted_ids`, `updated_ids`, and `deleted_ids`.

### Safety & Validation Invariants
- **`replace` Range Safety**: Assert `sort_key(start_id) <= sort_key(end_id)` and (when `X-Base-Revision` is set) assert every block in `[start_id, end_id]` has `updated_rev <= base_revision`. Reject if any target block is a `FigureNode`.
- **`move` Order & Cycle Safety**: Assert `after_id` is NOT in `target_ids`, and assign new `sort_key`s strictly in the order of `target_ids`.
- **Universal `refs` + Math Lint**: Extract `@key`s across all nested items/lines and run the single-pass `phf::Map` math normalizer + `typst_syntax::parse_math` pre-check.

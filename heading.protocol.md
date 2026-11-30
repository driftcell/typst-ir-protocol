# Heading Node Protocol (`heading.protocol.md`)

## 1. Overview

`HeadingNode` represents a semantic section heading (`=`, `==`, ...) in Typst. In accordance with Typst 0.14/0.15 semantics, headings define the navigable outline and section numbering of the document and MUST NOT be used for the main document title (`meta.title`).

---

## 2. Canonical Schema (TypeScript)

```ts
export interface HeadingNode {
  /** Immutable server-generated tiktoken-aligned ID (e.g., "oak-12"). */
  id: string;
  type: "heading";
  /** Absolute heading depth (1 to 6). */
  level: 1 | 2 | 3 | 4 | 5 | 6;
  /** Optional semantic label for `@ref` cross-referencing (e.g., "sec:architecture"). */
  label?: string;
  /** Whether to include in `#outline()`. Defaults to `true`. */
  outlined?: boolean;
  /** Override document-level numbering for this heading (set `null` for unnumbered). */
  numbering?: string | null;
  /** Inline-formatted heading text (flat string, see paragraph.protocol.md). */
  content: string;
  /**
   * Server-internal index of `@key` references in `content`.
   * Omitted from Agent-facing `doc_read` payloads; exposed in `structured_content`.
   */
  refs?: RefEntry[];
}
```

---

## 3. Markdown Ingestion & Zero-Loss Round-Trip

Agents author headings using standard ATX Markdown syntax via `doc_mutate_blocks` (`op: "insert"` or `op: "replace"`):

- `# Section Title` → `level: 1`
- `## Subsection Title` → `level: 2`
- Optional trailing anchor syntax `{#sec:arch}` is stripped from `content` and stored in `HeadingNode.label`:
  ```markdown
  ## System Architecture {#sec:arch}
  ```
- **Non-Default Attribute Round-Trip (`meta_tag`)**: When `outlined == false` or `numbering` overrides the document default, `doc_read` emits `<!-- #oak-12 [outlined=false, numbering=none] -->` so `replace` preserves them without loss.

### Validation Rules
1. `level` MUST be between `1` and `6`.
2. `content` MUST NOT contain block-level elements or line breaks.
3. If `label` is provided, it MUST match Typst's identifier pattern (`[a-zA-Z_][a-zA-Z0-9_.:-]*`), SHOULD use the `sec:` prefix, and MUST be unique across both `doc_blocks.label` and `doc_citations.cite_key`.

---

## 4. Transpilation Rules (`HeadingNode -> .typ`)

`HeadingNode` transpiles to Typst's function form, placing `#metadata` preview markers **inside** the heading content so `<label>` attaches directly to `#heading(...)` and `sticky: true` widow/orphan protection remains intact:

```typst
#heading(level: 2)[#metadata("ir:start:#pine-04")System Architecture#metadata("ir:end:#pine-04")] <sec:arch>
#heading(level: 1, numbering: none, outlined: false)[#metadata("ir:start:#oak-12")Preface#metadata("ir:end:#oak-12")]
```

---

## 5. Outline Projection (`doc_get_outline`)

```text
- #oak-12 [H1] Introduction <sec:intro> (3 blocks, ~410 chars)
  - #pine-04 [H2] System Architecture <sec:arch> (5 blocks, ~820 chars)
- #jade-19 [H1] Evaluation (4 blocks, ~650 chars)
```

When an Agent passes `section_id: "pine-04"` to `doc_read`, the server slices `nodes` starting at `#pine-04` up to (but excluding) the next `HeadingNode` with `level <= 2`.

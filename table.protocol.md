# Table Node Protocol (`table.protocol.md`)

## 1. Overview

`TableNode` represents structured, two-dimensional tabular data. To comply with **Typst 0.14 / 0.15 PDF/UA-1 accessibility** and support clean multi-page pagination, `TableNode` explicitly separates `headers`, `rows`, and `footers` rather than treating all rows as an undifferentiated grid.

- When a table requires a `caption`, `label` (for `@tbl:...` references), `note`, or `source`, it is wrapped in a `FigureNode` with `kind: "table"` (see `figure.protocol.md`).
- Purely decorative/layout grids MUST NOT use `TableNode`.

---

## 2. Canonical Schema (TypeScript)

```ts
export interface TableNode {
  /** Immutable server-generated tiktoken-aligned ID (e.g., "bolt-07"). */
  id: string;
  type: "table";
  /** Column track sizes using Typst lengths/fractions (e.g., ["auto", "1fr", "1fr"]). */
  columns: Array<string | number>;
  /** Default column-wise alignments. */
  align?: Array<"left" | "center" | "right" | "auto">;
  /** Number of leading columns acting as row headers (`<TH scope="row">`). Defaults to `0`. */
  header_columns?: number;
  /** Header rows (compiled to `table.header(repeat: true, ...)`). */
  headers: TableCell[][];
  /** Body data rows. */
  rows: TableCell[][];
  /** Optional summary/total rows (compiled to `table.footer(...)`). */
  footers?: TableCell[][];
  /** Whether the table footer repeats across page breaks. Defaults to `false`. */
  repeat_footer?: boolean;
}

export interface TableCell {
  /** Inline-formatted cell text (flat string, same inline rules as ParagraphNode). */
  content: string;
  colspan?: number; // Default: 1
  rowspan?: number; // Default: 1
  align?: "left" | "center" | "right" | "auto";
  bold?: boolean;
}

export type TableCellInput = string | TableCell;
```

---

## 3. Ingestion, Tri-State Updates & Zero-Loss Round-Trip

1. **Simple Tables (via `doc_mutate_blocks`)**:
   - Standard GFM pipe tables (`| col1 | col2 |`) map into a bare `TableNode` (`columns` defaulted to `1fr`).
2. **Rich / Annotated Tables (via `doc_upsert_table`)**:
   - **Compact Cell Input**: Accepts `(string | TableCell)[][]` for `headers`, `rows`, and `footers`.
   - **Tri-State Partial Updates (`T | null | undefined`)**: When `id` is provided, `headers` and `rows` are **optional**. Omitting a field (`undefined`) preserves its stored value; passing `null` explicitly clears `caption`, `note`, `source`, `label`, or `footers`. (If all of `caption`/`note`/`source`/`label` are cleared, keep `FigureNode(caption: "")` and omit the caption line in `#ir-figure`.)
   - **In-Place Upgrade**: If `doc_upsert_table` receives an `id` pointing to a bare `TableNode` (created earlier via Markdown), the server upgrades it in-place to `FigureNode(kind: "table")` while preserving the exact `id`.
3. **Zero-Loss `doc_read` (Large-Table Folding) & `replace` Guard**:
   - `doc_read` renders `FigureNode(kind: "table")` with `rows=<N>` in `meta_tag`:
     ```markdown
     <!-- #bolt-07 [figure:table, label=tbl:rev, rows=24, cols=5, spans=true, use=doc_upsert_table] -->
     | Metric | 2025 | 2026 | ... |
     | --- | --- | --- | --- |
     | Row 1 | ... | ... | ... |
     | ... (17 rows omitted; call doc_read format="json" for full grid) |
     | Row 24 | ... | ... | ... |
     > Caption: 2026 Quarterly Revenue
     > Note: Amounts in CNY millions.
     ```
   - For rich tables exceeding **15 rows**, `doc_read(format: "markdown")` renders only the **first 5 rows and last 2 rows** to protect the LLM context window while guiding Agents to use partial `doc_upsert_table` updates.
   - If an Agent calls `doc_mutate_blocks(op: "replace")` targeting a `FigureNode(kind: "table")`, the server MUST reject the overwrite and return: `Use doc_upsert_table to update #bolt-07`.

---

## 4. Validation Rules

1. Every row in `headers`, `rows`, and `footers` MUST resolve to the same effective column count after accounting for `colspan` and `rowspan`.
2. `columns.length` MUST equal the resolved column count (auto-inferred if omitted on creation).
3. `note` and `source` MUST NOT be placed inside `TableNode.footers`; they belong on the enclosing `FigureNode`.
4. All `TableCell.content` strings are scanned for `@key` references into `doc_blocks.refs`.

---

## 5. Transpilation Rules (`TableNode -> .typ`)

- `headers` emit `table.header(repeat: true, ...)`; `footers` emit `table.footer(repeat: <repeat_footer>, ...)`.
- When `header_columns > 0` and PDF/UA-1 + `a11y-extras` are enabled, leading body cells emit `pdf.header-cell(scope: "row")[...]`.
- Visual styling is inherited from `DocumentTheme.preset` via `#show table` rules.

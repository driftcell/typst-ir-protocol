# Table Node Protocol (`table.protocol.md`)

## 1. Overview

`TableNode` represents structured, two-dimensional tabular data. To comply with **Typst 0.14 / 0.15 PDF/UA-1 accessibility** and support clean multi-page pagination, `TableNode` explicitly separates `headers`, `rows`, and `footers` rather than treating all rows as an undifferentiated grid.

- When a table requires a `caption`, `label` (for `@tbl:...` references), `note`, or `source`, it MUST be wrapped in a `FigureNode` with `kind: "table"` (see `figure.protocol.md`).
- Purely decorative/layout grids MUST NOT use `TableNode` (accessibility readers announce `table` as tabular data).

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
  /**
   * Number of leading columns acting as row headers (`<TH scope="row">`) for PDF/UA-1.
   * Defaults to `0`.
   */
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
  /** Optional semantic emphasis (e.g., total row). */
  bold?: boolean;
}

/** Token-efficient input accepted by `doc_upsert_table`. */
export type TableCellInput = string | TableCell;
```

---

## 3. Ingestion Paths (Token-Efficient Shorthand)

1. **Simple Tables (via `doc_mutate_blocks`)**:
   - Standard GFM pipe tables (`| col1 | col2 |`) parsed by `pulldown-cmark` (`ENABLE_TABLES`) map directly into `TableNode` with `headers` (1 row), `rows`, and `columns` defaulted to `1fr` per column.
   - Column alignments (`:---`, `:---:`, `---:`) map to `TableNode.align`.
2. **Rich / Annotated Tables (via `doc_upsert_table`)**:
   - Used whenever the table needs `caption`, `note`, `source`, `label`, `colspan`/`rowspan`, `header_columns`, custom `columns` widths, or `footers`.
   - **Compact Cell Input**: `doc_upsert_table` accepts `(string | TableCell)[][]` for `headers`, `rows`, and `footers`. Plain strings normalize to `{ content: "..." }` on ingestion, saving >40% output tokens on standard tables:
     ```json
     {
       "headers": [["Metric", "2025", "2026"]],
       "rows": [
         ["Latency (P95)", "180 ms", "95 ms"],
         [{ "content": "Total Savings", "colspan": 2, "bold": true }, "47.2%"]
       ]
     }
     ```
   - `doc_upsert_table` creates/updates a `FigureNode(kind: "table")` containing the `TableNode` as its `body`.

---

## 4. Validation Rules

1. Every row in `headers`, `rows`, and `footers` MUST resolve to the same effective column count after accounting for `colspan` and `rowspan`. Mismatches return an immediate error in `CallToolResult.content`.
2. `columns.length` MUST equal the resolved column count (if omitted on creation, the server infers `columns` as `["auto", "1fr", ...]`).
3. `note` (e.g., column units) and `source` (data attribution) MUST NOT be placed inside `TableNode.footers`; they belong on the enclosing `FigureNode` so PDF/UA-1 screen readers do not misread prose notes as data cells.

---

## 5. Transpilation Rules (`TableNode -> .typ`)

```typst
#table(
  columns: (auto, 1fr, 1fr),
  align: (left, right, right),
  table.header(
    repeat: true,
    [Metric], [2025], [2026],
  ),
  [Latency (P95)], [180 ms], [95 ms],
  table.cell(colspan: 2)[#strong[Total Savings]], [47.2%],
)
```

- `headers` are always wrapped in `table.header(repeat: true, ...)` so multi-page tables repeat headers automatically and emit proper `<TH>` PDF/UA tags.
- `footers`, when present, are wrapped in `table.footer(repeat: <repeat_footer>, ...)`.
- When `header_columns > 0` and PDF/UA-1 is enabled with `a11y-extras`, leading body cells in columns `0 .. header_columns - 1` emit `pdf.header-cell(scope: "row")[...]`.
- Cells with `colspan > 1`, `rowspan > 1`, or cell-level `align` emit `table.cell(colspan: ..., rowspan: ..., align: ...)[...]`.
- Visual styling (three-line booktabs rules, header fill, cell inset) is inherited from `DocumentTheme.preset` via `#show table` rules, never hardcoded per cell.

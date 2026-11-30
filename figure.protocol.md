# Figure, Image, Note & Source Protocol (`figure.protocol.md`)

## 1. Overview

`FigureNode` is the semantic wrapper for captioned, referenceable visual and tabular artifacts (`image`, `table`, or `typst_raw`).

Because Typst's built-in `figure()` only provides `caption` (and has no native `note` or `source` parameters), this protocol promotes **`note`** (e.g., column units, abbreviations) and **`source`** (data attribution) to **first-class IR fields**, handled deterministically by the Transpiler and theme macro (`#ir-figure`).

---

## 2. Canonical Schema (TypeScript)

```ts
export interface FigureNode {
  /** Immutable server-generated tiktoken-aligned ID (e.g., "wave-88"). */
  id: string;
  type: "figure";
  kind: "image" | "table" | "raw";
  /** Semantic label for `@fig:...` or `@tbl:...` cross-referencing. */
  label?: string;
  /** Figure caption (kept clean for `#outline(target: figure)`). */
  caption: string;
  /** Optional explanatory note (e.g., "Note: Values in USD millions."). */
  note?: string;
  /** Optional attribution (e.g., "Source: Q3 2026 Financial Report."). */
  source?: string;
  /** Placement behavior. Defaults to `"inline"`. */
  placement?: "inline" | "top" | "bottom";
  /** Whether to include in `#outline()`. Defaults to `true`. */
  outlined?: boolean;
  /**
   * Whether the figure may break across pages.
   * Defaults to `true` for `kind: "table"`, `false` for `kind: "image" | "raw"`.
   */
  breakable?: boolean;
  body: ImageBody | TableNode | TypstRawBody;
}

export interface ImageBody {
  type: "image";
  /** Relative asset path. Supports PNG, JPEG, SVG, and native PDF (Typst 0.14+). */
  src: string;
  /** Width expression (e.g., "85%", "12cm", "auto"). Defaults to "100%". */
  width?: string;
  /** Mandatory or strongly recommended alt text for PDF/UA-1 accessibility. */
  alt: string;
}

export interface TypstRawBody {
  type: "typst_raw";
  /** Escape-hatch Typst code (e.g., CeTZ diagram) executed inside the figure. */
  code: string;
  /** Required when `standards` includes `"pdf/ua-1"`, emitted on `#figure(alt: ...)`. */
  alt?: string;
}
```

---

## 3. Typst Native Practice & Transpilation Rules

To avoid polluting `#outline(target: figure)` while keeping `caption`, `note`, and `source` visually cohesive and accessible:

1. **Caption Positioning**:
   - `kind: "table"` → `caption` placed **above** the table (`position: top`).
   - `kind: "image" | "raw"` → `caption` placed **below** the visual (`position: bottom`).
2. **Pagination & Breakability Safety**:
   - `kind: "table"` MUST default to `breakable: true` so multi-page tables paginate cleanly with `table.header(repeat: true)` instead of overflowing a single page.
   - `kind: "image" | "raw"` defaults to `breakable: false` so graphics stay intact with their caption, note, and source.
3. **Width-Matched Notes & Sources (Avoiding `1fr` `measure()` Convergence Bugs)**:
   - The Transpiler emits a call to the theme's `#ir-figure(...)` helper macro:
     ```typst
     #ir-figure(
       kind: table,
       breakable: true,
       full_width: true, // true when table has `fr` tracks or image width is "100%"
       caption: [2026 Quarterly Revenue],
       note: [Note: Amounts in CNY millions; Q3 is unaudited.],
       source: [Source: Company Q3 2026 Report],
       label: <tbl:revenue>,
     )[
       #table(...)
     ]
     ```
   - Inside `#ir-figure`:
     - **Fast Path (`full_width: true`)**: When `ImageBody.width == "100%"` or `TableNode.columns` contains `*fr` tracks, `#ir-figure` directly uses `width: 100%` without calling `measure(body)`. (Calling `measure()` on unconstrained `1fr` tables collapses width or triggers Typst 0.15 layout convergence warnings.)
     - **Measured Path (`full_width: false`)**: For fixed-width images or pure-`auto` narrow tables, uses `context { let w = measure(body).width; ... }` so `note` and `source` align cleanly to the rendered width.
     - Guards `caption` with an `in-outline` state (or places `note`/`source` inside the figure container outside `caption`) so `#outline(target: figure)` displays **only** `caption`.
4. **Native PDF Vector Images (Typst 0.14+)**:
   - `ImageBody.src` accepts `.pdf` vector charts directly (e.g., `assets/chart.pdf`), transpiled via `#image("assets/chart.pdf", width: 85%, alt: "...")`.
5. **Accessibility Enforcement (`alt` Placement)**:
   - `kind: "image"` → `alt` MUST be emitted on `#image(..., alt: "...")` and **omitted** from `#figure(...)` (per Typst PDF/UA-1 rules, setting `alt` on both is invalid).
   - `kind: "raw"` → because Typst marks raw geometric shapes/paths as PDF artifacts, `alt` MUST be emitted on `#figure(..., alt: "...")` so screen readers receive the diagram description.
   - When `DocumentIR.target.standards` includes `"pdf/ua-1"`, missing `alt` returns an immediate validation error in `doc_upsert_figure`.

---

## 4. Associated MCP Tools (`rmcp`)

- `doc_upsert_figure`: `{ id?, after_id?, src?, raw_typst?, alt, caption, note?, source?, label?, width?, placement?, breakable? }`
- `doc_upsert_table`: `{ id?, after_id?, headers, rows, footers?, columns?, align?, header_columns?, caption?, note?, source?, label?, breakable? }`
- **Read Representation (`doc_read` in Markdown mode)**:
  ```markdown
  <!-- #wave-88 [figure:image, label=fig:arch, width=85%] -->
  ![System architecture pipeline](assets/arch.pdf)
  > Caption: End-to-end compilation pipeline
  > Note: Dashed boxes indicate Wasm-sandboxed stages.
  > Source: Internal Architecture Spec v1.0
  ```

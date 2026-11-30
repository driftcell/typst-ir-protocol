# Paragraph & Inline Text Protocol (`paragraph.protocol.md`)

## 1. Overview

`ParagraphNode` is the fundamental prose unit. To maximize Agent token efficiency and eliminate deep `RichText[]` AST boilerplate, `content` is stored as a **flat `string`** using constrained inline markup, while the server maintains a lightweight internal `refs` index for static integrity checks.

---

## 2. Canonical Schema (TypeScript)

```ts
export interface ParagraphNode {
  /** Immutable server-generated tiktoken-aligned ID (e.g., "jade-19"). */
  id: string;
  type: "paragraph";
  /** Optional paragraph-level horizontal alignment override. */
  align?: "start" | "center" | "end" | "justify";
  /** Constrained inline-markup string (parsed via pulldown-cmark on ingestion). */
  content: string;
  /**
   * Server-internal extracted `@key` references/citations present in `content`.
   * Omitted from Agent-facing `doc_read` payloads; exposed in `structured_content`.
   */
  refs?: RefEntry[];
}

export interface RefEntry {
  /** Raw key without `@` (e.g., "fig:arch", "vaswani2017"). */
  key: string;
  /** Resolved classification against DocumentIR labels & citations. */
  kind: "ref" | "cite" | "unresolved";
  /** Citation form modifier when applicable. */
  form?: "normal" | "prose" | "year" | "author";
  /** Optional supplement inside `[...]` (e.g., "p. 42", "Chapter"). */
  supplement?: string;
}
```

---

## 3. Inline Markup Contract (Agent Authoring Surface)

Agents write standard Markdown inline syntax inside `content` (parsed via `pulldown-cmark` with `ENABLE_MATH`, `ENABLE_STRIKETHROUGH`, and `ENABLE_FOOTNOTES`):

| Feature | Agent Input Syntax | Typst Transpiled Output | Notes |
| :--- | :--- | :--- | :--- |
| Strong (Bold) | `**text**` | `#strong[text]` | Function form bypasses Typst's `*` word-boundary limitation |
| Emphasis (Italic) | `*text*` | `#emph[text]` | Function form bypasses Typst's `_` word-boundary limitation |
| Inline Code | `` `code` `` | `#raw(typst_str_literal("code"))` | Uses `typst_str_literal` (`\`→`\\`, `"`→`\"`) to prevent quote injection |
| Strikethrough | `~~text~~` | `#strike[text]` | — |
| Hyperlink | `[label](https://...)` | `#link(typst_str_literal(url))[label]` | — |
| Inline Math | `$E = m c^2$` | `$E = m c^2$` | Normalized + validated via `typst_syntax::parse_math` |
| Inline Footnote | `^[footnote text]` | `#footnote[footnote text]` | Avoids polluting `citations` with explanatory remarks |
| Cross-ref / Citation | `@key` / `@key[p. 42]` | `@key` / `@key[p. 42]` | Falls back to `#cite(label("key"))` if `key` contains `/` |
| Prose / Year / Author Cite | `@key!prose` / `@key!year` / `@key!author` | `#cite(<key>, form: "prose" \| "year" \| "author")` | Enables natural author-year prose (e.g., `@moe2025!author (@moe2025!year)`) |

### Math Dialect Validation & Single-Pass Lexer Normalizer
Rather than embedding Wasm LaTeX plugins (`mitex`), the ingestion pipeline:
1. **Single-Pass Lexer Normalizer (<5µs, `phf::Map`)**: MUST scan `\` followed by a complete `[a-zA-Z]+` identifier (or `\%`) and look up the full token in a `phf::Map`—**never** chained `str::replace` (which would corrupt `\infty` / `\int` when replacing `\in`, or `\subseteq` when replacing `\subset`). If the character immediately following a matched token is an ASCII letter, insert a single space to prevent identifier merging.
   - Operators & relations: `\times` → `times`, `\cdot` → `dot`, `\div` → `div`, `\pm` → `plus.minus`, `\mp` → `minus.plus`, `\approx` → `approx`, `\neq` → `!=`, `\leq` → `<=`, `\geq` → `>=`, `\equiv` → `equiv`, `\sim` → `tilde.op`, `\propto` → `prop`, `\in` → `in`, `\notin` → `in.not`, `\subset` → `subset`, `\subseteq` → `subset.eq`, `\cup` → `union`, `\cap` → `inter`, `\forall` → `forall`, `\exists` → `exists`, `\infty` → `oo`, `\partial` → `diff`, `\nabla` → `nabla`, `\to` / `\rightarrow` → `->`, `\leftarrow` → `<-`, `\Rightarrow` → `=>`, `\Leftrightarrow` → `<=>`, `\%` → `%`.
   - Big operators & functions: `\sum` → `sum`, `\prod` → `product`, `\int` → `integral`, `\lim` → `lim`, `\log` → `log`, `\ln` → `ln`, `\exp` → `exp`, `\max` → `max`, `\min` → `min`.
   - Greek letters: `\alpha`..`\omega`, `\Gamma`, `\Delta`, `\Theta`, `\Lambda`, `\Sigma`, `\Phi`, `\Psi`, `\Omega` → bare Typst symbol names (`alpha`..`omega`, `Gamma`, etc.).
2. **`typst_syntax::parse_math` Check**: Runs on every `$ ... $` span. Parameterized LaTeX constructs (`\frac{a}{b}`, `\sqrt{x}`, `\text{...}`, `\mathbb{R}`, `\begin{bmatrix}`) are NOT auto-rewritten; instead, `MATH_SYNTAX` returns a precise 1-line lint suggestion (e.g., `use (a)/(b) instead of \frac{a}{b}`, `use sqrt(x) instead of \sqrt{x}`, `use RR instead of \mathbb{R}`).

### Strict Plain-Text & String-Literal Escaping
- **`escape_typst_text(s: &str)`**: MUST escape `\`, `#`, `$`, `*`, `_`, `` ` ``, `<`, `>`, `@`, `~`, `[`, and `]` (all prefixed with `\`) **exclusively** on `pulldown-cmark` `Event::Text` nodes—never on `Event::Math` or `Event::Code`. Escaping `[` and `]` prevents unbalanced brackets in prose (e.g. `(0, 1]`) from prematurely closing `#strong[...]` or `#footnote[...]` blocks.
- **`typst_str_literal(s: &str)`**: Escapes `\` → `\\` and `"` → `\"` inside `"..."` for all Typst string literals (`#raw(...)`, `#link(...)`, `bytes(...)`, `alt`, `#set document(...)`, `header`/`footer`).

---

## 4. `@` Reference & Citation Resolution Rules

During ingestion (`doc_mutate_blocks` / `doc_upsert_table` / `doc_upsert_figure`), the server scans **all** rich-text fields for `@` tokens:
1. **Email Exclusion**: Patterns preceded by an alphanumeric character (`dev@example.com`) are ignored.
2. **Classification**: Matches `doc_blocks.label` → `ref`; matches `doc_citations.cite_key` → `cite`; else `unresolved` (surface top-3 fuzzy matches in lint receipt).
3. **Multi-Citation Normalization**: `@smith2023, @doe2024` → `@smith2023 @doe2024`.
4. **Special-Character Keys**: Keys with `/` transpile to `#cite(label(typst_str_literal(key)))`.

---

## 5. Zero-Loss `doc_read` Anchor Format

In `doc_read(format: "markdown")`, default attributes emit only `<!-- #id -->`. Non-default attributes (e.g., `ParagraphNode.align`) serialize in `meta_tag` and are parsed back on `replace`:

```markdown
<!-- #jade-19 [align=center] -->
Recent benchmarks show a 47.2% latency reduction @smith2023^[Measured on A100 clusters.].
```

---

## 6. Transpilation Rules (`ParagraphNode -> .typ`)

In Typst 0.15, the `alignment` type accepts only `start | left | center | right | end` (`#align(justify)[...]` is a compile-time type error). Transpile `ParagraphNode.align` using scoped `#set` rules:

- **`align: undefined`**: Emit inline content followed by a blank line.
- **`align: "start" | "center" | "end"`**: Emit `#[#set align(<align>); <content>]` (followed by a blank line).
- **`align: "justify"`**: Emit `#[#set par(justify: true); <content>]` (followed by a blank line).

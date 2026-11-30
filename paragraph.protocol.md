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
| Inline Code | `` `code` `` | `` #raw("code") `` | Escapes `#`, `$`, `*`, `\` safely |
| Strikethrough | `~~text~~` | `#strike[text]` | — |
| Hyperlink | `[label](https://...)` | `#link("https://...")[label]` | — |
| Inline Math | `$E = m c^2$` | `$E = m c^2$` | Validated at ingestion via `typst_syntax::parse_math` |
| Inline Footnote | `^[footnote text]` | `#footnote[footnote text]` | Avoids polluting `citations` with explanatory remarks |
| Cross-ref / Citation | `@key` / `@key[p. 42]` | `@key` / `@key[p. 42]` | Falls back to `#cite(label("key"))` if `key` contains `/` |
| Prose / Year / Author Cite | `@key!prose` / `@key!year` / `@key!author` | `#cite(<key>, form: "prose" \| "year" \| "author")` | Enables natural author-year prose (e.g., `@moe2025!author (@moe2025!year)`) |

### Math Dialect Validation (`typst_syntax::parse_math`)
Rather than embedding Wasm LaTeX plugins (`mitex`) at compile time, the ingestion pipeline:
1. Applies lightweight normalization for high-frequency LaTeX slip-ups (`\times` → `times`, `\approx` → `approx`, `\leq`/`\geq` → `<=`/`>=`, `\cdot` → `dot`, `\%` → `%`).
2. Runs `typst_syntax::parse_math` in microseconds on every `$ ... $` span. Any syntax error or unsupported LaTeX macro (e.g., `\frac`, `\mathbb`) is surfaced immediately in the mutating tool's lint receipt with a Typst syntax hint.

### Why `#strong[...]` / `#emph[...]` in `.typ` Output?
Typst's native `*...*` and `_..._` shorthands only work at word boundaries (e.g., `*eng*lish` fails, and unspaced CJK characters can misparse). Emitting `#strong[...]` and `#emph[...]` guarantees 100% deterministic compilation regardless of surrounding characters, while keeping the Agent's Markdown surface clean.

---

## 4. `@` Reference & Citation Resolution Rules

During ingestion (`doc_mutate_blocks` / `doc_upsert_table`), the server scans `Event::Text` for `@` tokens:

1. **Email Exclusion**: Patterns preceded by an alphanumeric character (e.g., `dev@example.com`) are ignored and emitted as literal text.
2. **Classification**:
   - Matches a `label` in `DocumentIR.nodes` → `kind: "ref"`.
   - Matches a key in `DocumentIR.citations` → `kind: "cite"`.
   - Matches neither → `kind: "unresolved"`.
3. **Immediate Unresolved `@` Lint Receipt**:
   - The mutating tool returns a non-blocking lint warning in `CallToolResult.content` listing the closest matching labels/citation keys (fuzzy top-3).
   - If left unresolved at `doc_compile` time, literal non-reference tokens (e.g., `@username` handles) may be escaped as `\@username` if configured, or fail validation in strict mode.
4. **Multi-Citation Normalization**:
   - Adjacent citations separated only by commas/spaces (e.g., `@smith2023, @doe2024`) are normalized to `@smith2023 @doe2024` so Typst's CSL engine merges them properly (e.g., `[1, 2]`).
5. **Special-Character Keys**:
   - Keys containing `/` or characters disallowed in Typst's `<>` label literal (e.g., `DBLP:books/lib/Knuth86a`) are transpiled to `#cite(label("DBLP:books/lib/Knuth86a"))`.

---

## 5. Minimal `doc_read` Anchor Format

When `doc_read` returns prose or headings in Markdown mode, each block is prefixed only by its minimal ID anchor to preserve tokens:

```markdown
<!-- #jade-19 -->
Recent benchmarks show a 47.2% latency reduction @smith2023^[Measured on A100 clusters.].
```

---

## 6. Character Escaping in Plain Text

All non-markup text segments emitted to `.typ` MUST escape Typst's active markup characters (`#`, `$`, `*`, `_`, `` ` ``, `\`, `<`, `>`, `@` when literal) so user/LLM prose can never inject unintended Typst code.

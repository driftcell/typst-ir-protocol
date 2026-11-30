# MCP Tool I/O & Askama Template Protocol (`tools.protocol.md`)

## 1. Overview

This specification defines the exact **Request**, **Unstructured `CallToolResult.content`** (rendered via **Askama** micro-templates for the LLM context, plus `ImageContent` for `doc_preview`), and **Structured `CallToolResult.structured_content`** (strongly typed JSON for the Host UI / Canvas) for all **9 MCP tools**.

### Token-Efficiency & Askama Rendering Rules
1. **Zero-Echo Policy**: Mutating tools NEVER echo back the inserted/updated Markdown body in `content`; they return only `rev`, assigned `#id`s, and localized lint receipts.
2. **No JSON in `content`**: `CallToolResult.content` MUST be rendered using Askama plain-text/Markdown templates (`ext = "txt"` or `.txt`/`.md` template files, where Askama defaults to `escape = "none"`)—never `serde_json::to_string`.
3. **Askama-Verified Syntax**: Templates use standard Askama built-in filters (`| upper`, `| join(", ")`, `| indent(...)`) and native Rust expressions (`{% if let Some(x) = opt %}`) so they compile directly without custom filter boilerplate.
4. **Host-Only `structured_content`**: Full `BlockNode[]` (including server-computed `refs`), `diff`, `outline_tree`, and `diagnostics` live exclusively in `structured_content` and are stripped before entering the LLM message history.

---

## 2. Shared Types

```ts
export interface LintItem {
  node_id: string;
  severity: "warn" | "error";
  code: string; // e.g., "UNRESOLVED_REF", "DUPLICATE_LABEL", "TABLE_COL_MISMATCH", "MISSING_ALT", "MATH_SYNTAX"
  message: string;
  suggestions?: string[];
}

export interface CompileDiagnostic {
  node_id?: string | null; // Mapped via Source Map; null if document-level
  severity: "warn" | "error";
  line?: number;
  message: string;
  hint?: string;
}
```

---

## 3. Tool Contracts (9 Orthogonal Tools)

### 3.1 `doc_get_outline`

**Request**
```ts
export interface DocGetOutlineRequest {
  include_meta?: boolean;       // Default: false
  include_citations?: boolean;  // Default: false
}
```

**Unstructured `content` (Askama `.txt` Template)**
```askama
DOC rev={{ revision }} | {{ total_blocks }} blocks | ~{{ total_chars }} chars
{%- if let Some(m) = meta %}
META title="{{ m.title }}" lang={{ m.lang }} preset={{ theme_preset }}
{%- endif %}
OUTLINE:
{%- for h in headings %}
{% for _ in 0..h.depth_indent %}  {% endfor %}- #{{ h.id }} [H{{ h.level }}] {{ h.title }}{% if let Some(lbl) = h.label %} <{{ lbl }}>{% endif %} ({{ h.block_count }} blocks, ~{{ h.char_count }} chars)
{%- endfor %}
{%- if let Some(cites) = citations %}
CITATIONS ({{ cites.len() }}): {% for c in cites %}@{{ c.key }}{% if !loop.last %}, {% endif %}{% endfor %}
{%- endif %}
```

**`structured_content`**
```ts
export interface DocGetOutlineStructured {
  doc_id: string;
  revision: number;
  total_blocks: number;
  total_chars: number;
  meta?: DocumentMeta;
  theme?: DocumentTheme;
  outline: Array<{
    id: string;
    level: 1 | 2 | 3 | 4 | 5 | 6;
    label?: string;
    title: string;
    block_count: number;
    char_count: number;
  }>;
  citation_keys?: string[];
}
```

---

### 3.2 `doc_read`

**Request**
```ts
export interface DocReadRequest {
  section_id?: string;   // Heading ID; slices until next heading with level <= target.level
  node_ids?: string[];   // Explicit block IDs (ignored if section_id is set)
  /** Defaults to "markdown". Prefer omitting in Agent calls. */
  format?: "markdown" | "json";
}
```

**Unstructured `content` (Askama `.md` Template)**
```askama
DOC rev={{ revision }} | showing {{ blocks.len() }} blocks
{% for b in blocks %}
<!-- #{{ b.id }}{% if let Some(tag) = b.meta_tag %} [{{ tag }}]{% endif %} -->
{{ b.markdown }}
{% endfor %}
```

**`structured_content`**
```ts
export interface DocReadStructured {
  doc_id: string;
  revision: number;
  blocks: BlockNode[]; // Full IR nodes including internal `refs`
}
```

---

### 3.3 `doc_search`

**Request**
```ts
export interface DocSearchRequest {
  query: string;        // Case-insensitive substring or trigram search across block payloads
  limit?: number;       // Default: 10, max: 30
}
```

**Unstructured `content` (Askama `.txt` Template)**
```askama
SEARCH "{{ query }}" | {{ matches.len() }} hits (rev={{ revision }})
{%- for m in matches %}
- #{{ m.node_id }} [{{ m.block_type }}]{% if let Some(sec) = m.section_title %} in "{{ sec }}"{% endif %}: {{ m.snippet }}
{%- endfor %}
```

**`structured_content`**
```ts
export interface DocSearchStructured {
  doc_id: string;
  revision: number;
  query: string;
  matches: Array<{
    node_id: string;
    block_type: string;
    section_id?: string;
    section_title?: string;
    snippet: string;
  }>;
}
```

---

### 3.4 `doc_mutate_blocks`

**Request**
```ts
export interface DocMutateBlocksRequest {
  op: "insert" | "replace" | "delete" | "move";
  /** Anchor for `insert` / `move`. Omit = append to end; `null` = prepend at index 0. */
  after_id?: string | null;
  /** `[start_id]` or `[start_id, end_id]` for `replace`; one or more IDs for `delete` / `move`. */
  target_ids?: string[];
  /** Required for `insert` and `replace`. */
  markdown?: string;
}
```

**Unstructured `content` (Askama `.txt` Template)**
```askama
OK rev={{ revision }} | {{ op_summary }}
{%- for w in lint %}
{{ w.severity | upper }} #{{ w.node_id }}: {{ w.message }}{% if !w.suggestions.is_empty() %} -> try: {{ w.suggestions | join(", ") }}{% endif %}
{%- endfor %}
```

**`structured_content`**
```ts
export interface DocMutateBlocksStructured {
  doc_id: string;
  revision: number;
  inserted_ids: string[];
  updated_ids: string[];
  deleted_ids: string[];
  lint: LintItem[];
}
```

---

### 3.5 `doc_upsert_table`

**Request**
```ts
export interface DocUpsertTableRequest {
  id?: string; // FigureNode ID when updating; omit to insert
  after_id?: string | null;
  columns?: Array<string | number>;
  align?: Array<"left" | "center" | "right" | "auto">;
  header_columns?: number;
  headers: TableCellInput[][]; // `string | TableCell`
  rows: TableCellInput[][];
  footers?: TableCellInput[][];
  repeat_footer?: boolean;
  caption?: string;
  note?: string;
  source?: string;
  label?: string;
  breakable?: boolean;
}
```

**Unstructured `content` (Askama `.txt` Template)**
```askama
OK rev={{ revision }} | {{ action }} table #{{ id }}{% if let Some(lbl) = label %} <{{ lbl }}>{% endif %} ({{ rows_count }}x{{ cols_count }})
{%- for w in lint %}
{{ w.severity | upper }} #{{ w.node_id }}: {{ w.message }}
{%- endfor %}
```

**`structured_content`**
```ts
export interface DocUpsertTableStructured {
  doc_id: string;
  revision: number;
  node: FigureNode;
  lint: LintItem[];
}
```

---

### 3.6 `doc_upsert_figure`

**Request**
```ts
export interface DocUpsertFigureRequest {
  id?: string; // FigureNode ID when updating; omit to insert
  after_id?: string | null;
  /** Managed SSR ECharts / system-generated asset ID. */
  asset_id: string;
  alt: string;        // Required for PDF/UA-1
  caption: string;
  note?: string;
  source?: string;
  label?: string;
  width?: string;     // Default: "100%"
  placement?: "inline" | "top" | "bottom";
  breakable?: boolean;
}
```

**Unstructured `content` (Askama `.txt` Template)**
```askama
OK rev={{ revision }} | {{ action }} figure:image #{{ id }} (asset={{ asset_id }}){% if let Some(lbl) = label %} <{{ lbl }}>{% endif %}
{%- for w in lint %}
{{ w.severity | upper }} #{{ w.node_id }}: {{ w.message }}
{%- endfor %}
```

**`structured_content`**
```ts
export interface DocUpsertFigureStructured {
  doc_id: string;
  revision: number;
  node: FigureNode;
  lint: LintItem[];
}
```

---

### 3.7 `doc_manage_citations`

**Request**
```ts
export type DocManageCitationsRequest =
  | { op: "upsert"; entries: Record<string, HayagrivaEntry> }
  | { op: "list"; query?: string }
  | { op: "delete"; keys: string[]; force?: boolean }
  | { op: "prune" };
```

**Unstructured `content` (Askama `.txt` Templates)**
- **`upsert` / `delete` / `prune`**:
  ```askama
  OK rev={{ revision }} | {{ summary }}
  {%- for b in blocked %}
  BLOCKED @{{ b.key }}: still cited in {{ b.node_ids | join(", ") }} (pass force=true to override)
  {%- endfor %}
  ```
- **`list`**:
  ```askama
  CITATIONS ({{ items.len() }}):
  {%- for item in items %}
  - @{{ item.key }}: {{ item.title }}{% if let Some(d) = item.date %} ({{ d }}){% endif %} [cited: {{ item.cite_count }}x]
  {%- endfor %}
  ```

**`structured_content`**
```ts
export interface DocManageCitationsStructured {
  doc_id: string;
  revision: number;
  op: "upsert" | "list" | "delete" | "prune";
  affected_keys: string[];
  blocked?: Array<{ key: string; node_ids: string[] }>;
  entries?: Record<string, HayagrivaEntry & { cite_count: number }>;
}
```

---

### 3.8 `doc_compile`

**Request**
```ts
export interface DocCompileRequest {
  format?: "pdf" | "html" | "svg";
  update_meta?: Partial<DocumentMeta>;
  update_theme?: Partial<DocumentTheme>;
}
```

**Unstructured `content` (Askama `.txt` Template)**
```askama
{%- if status == "success" -%}
COMPILED {{ format | upper }} rev={{ revision }} | {{ pages }} pages | {{ artifact_uri }}
{%- else -%}
COMPILE FAILED rev={{ revision }} | {{ error_count }} errors, {{ warn_count }} warnings
{%- endif %}
{%- for d in diagnostics %}
{{ d.severity | upper }}{% if let Some(nid) = d.node_id %} #{{ nid }}{% endif %}: {{ d.message }}{% if let Some(h) = d.hint %} | fix: {{ h }}{% endif %}
{%- endfor %}
```

**`structured_content`**
```ts
export interface DocCompileStructured {
  doc_id: string;
  revision: number;
  status: "success" | "failed";
  format: "pdf" | "html" | "svg";
  artifact_uri?: string;
  pages?: number;
  diagnostics: CompileDiagnostic[];
}
```

---

### 3.9 `doc_preview` (VLM Visual Introspection)

**Request**
```ts
export interface DocPreviewRequest {
  /**
   * 1. Block-level cropped preview (highest vision-token efficiency).
   * Crops full page width (0..page.width) vertically around each node's bounding box (+16pt pad).
   */
  node_ids?: string[];
  /** 2. Section-level preview (renders pages spanned by the section). */
  section_id?: string;
  /** 3. Whole-page preview (capped at 4 pages per call). */
  pages?: number[];
  /** Defaults to 150 for `node_ids` crops, 110 for whole pages. */
  dpi?: number;
}
```

**`CallToolResult.content` (`TextContent` + `ImageContent[]`)**
Returns 1 Askama `.txt` header followed by `rmcp::model::Content::image(base64, "image/png")` items:
```askama
PREVIEW rev={{ revision }} | mode={{ mode }} | dpi={{ dpi }} | {{ images.len() }} images (total_pages={{ total_pages }})
{%- for img in images %}
- [{{ loop.index }}] page={{ img.page }}{% if let Some(nid) = img.node_id %} node=#{{ nid }}{% endif %} ({{ img.width_px }}x{{ img.height_px }})
{%- endfor %}
```

**Implementation Notes**:
- **Revision Cache**: Reuses cached `PagedDocument` for `(doc_id, revision)` so Agents can preview immediately after `doc_upsert_table` / `doc_upsert_figure` without calling `doc_compile` first.
- **Full-Width Cropping**: Horizontal crop MUST span `0 .. page.width` so VLM can detect table/equation right-margin overflows.

**`structured_content`**
```ts
export interface DocPreviewStructured {
  doc_id: string;
  revision: number;
  total_pages: number;
  dpi: number;
  regions: Array<{
    page: number;
    node_id?: string;
    width_px: number;
    height_px: number;
  }>;
}
```

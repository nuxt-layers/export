# Export contract

> **Summary:** the complete public contract of `@nuxt-layers/export`: what a consumer installs and supplies, every export, type, rule, limit and failure, and the behaviour a conforming implementation or test double must show. A consumer needs no other document.

## Status

| | |
|---|---|
| **Lifecycle** | **Target contract.** Nothing is implemented; it is not evidence of release or verification |
| **Artefact** | `export`: stateless technical library, framework-independent |
| **Package** | `@nuxt-layers/export` |
| **Contract** | `Export`, version `1` |
| **Implemented** | No package exists |
| **Released** | No |
| **Verified** | No |
| **Canonical records** | The approved Export conceptual design and this contract. The implementation is built from them |
| **Discovery interfaces** | `discover-formats`, `render-document`, `render-pdf`, `render-docx`, `discover-files`, `generate-file`, `export-errors` |

Words follow their RFC 2119 meaning: **must** is mandatory, **should** recommended, **may** optional. External standards are named by their entry in [RESOURCES.md](RESOURCES.md).

## 1. Purpose and ownership

Export turns approved, semantic content into safe, verified files: documents, workbooks, slide presentations, data files, visual files and ZIP packages. It is called in process and keeps nothing between calls.

| Export owns | Export never does |
|---|---|
| Format and profile discovery, option and model validation | Query, select, calculate, redact or own source content |
| Rendering, serialisation, packaging and output verification | Parse, import, edit or transcode existing files |
| The transient generation models of §6 | Store files, run jobs, schedule, deliver or retry |
| Its limits, error and warning codes and qualified results | Authenticate, authorise, publish or decide disclosure |
| | Render with a remote service, or fetch a URL |

| Responsibility outside Export | Owner |
|---|---|
| Rich-text format and tree validation | Rich Text |
| Content, revisions, calculations, redaction and source authority | The source owner that calls Export |
| Access, assurance, policy and legal constraints | The requesting owner with its providers |
| Export jobs, snapshots, recipients, expiry, holds and recovery | The requesting domain |
| Saved bytes and delivery | Storage and the delivery provider |
| Audit evidence and operational records | The requesting owner, through Audit and Logging |

A generated file is a representation. It proves no issue, award, accuracy, disclosure right or legal conformity.

## 2. Install and integrate

```json
"@nuxt-layers/export": "github:nuxt-layers/export#master",
"@nuxt-layers/rich-text": "github:nuxt-layers/rich-text#master"
```

```ts
import { discoverFiles, generateFile, type ExportEditorial } from '@nuxt-layers/export'
```

These lines apply once the package exists.

- One entry point, the package root. No other import path is public.
- Native ECMAScript modules with TypeScript declarations; no CommonJS build. Ready-to-run output is installed; no install script or consumer compilation.
- Node.js 22 or later, server side. A browser or build-time mode is not offered until it is separately accepted and added here.
- `@nuxt-layers/rich-text` is a peer dependency: the host holds one copy. Rendering libraries are private dependencies.
- Not a Nuxt layer. No composition call, plugin, registration, initialisation, readiness or shutdown.
- A consumer's lockfile must record each package as its `codeload.github.com` tarball, never `git@github.com`.

If the package or its peer is missing or incompatible, consumption fails at import. A host that treats generation as optional must load it conditionally and offer no generated format when it is absent; its native exchanges must keep working.

## 3. Settings, host inputs and permissions

- **Settings:** none. No environment variable, file, registry, clock setting or ambient state changes document content.
- **Host passes:** nothing at composition. Every input is an argument of the call.
- **Infrastructure:** none: no database, object store, queue, cache, scheduler, secret or network.
- **Permissions, tenancy and accounts:** none. No account, user, tenant, organisation, group, role or credential is accepted or implied.

The caller **must**, on the server:

1. establish subject, tenant, resource, action, assurance, purpose and entitlement, apply redaction and record required evidence **before** passing protected values;
2. bind every resolver to that same source and context; a resolver must never use a more privileged account, infer authority from an identifier or change context during a call;
3. recheck standing during resolution, and cancel the call if it is lost;
4. recheck recipient, destination, snapshot freshness and revision **before releasing** the output, preview included;
5. never deserialise a resolver, backend, cancellation signal or progress observer from user input, or let untrusted code choose one.

A preview, a signed URL or a successful result grants no authority. Unknown required authority must refuse.

## 4. Operations

```ts
export declare function discoverFiles(input?: ExportEditorial.DiscoveryInput): Promise<ExportEditorial.FileDiscoveryResult>
export declare function generateFile(input: ExportEditorial.FileRequest): Promise<ExportEditorial.ByteResult | ExportEditorial.FileStream>

export declare function discoverFormats(input?: ExportEditorial.DiscoveryInput): Promise<DiscoveryResult>
export declare function renderDocument(input: RenderRequest): Promise<RenderResult | RenderStream>
export declare function renderPdf(input: FixedRenderRequest<'pdf'>): Promise<RenderResult | RenderStream>
export declare function renderDocx(input: FixedRenderRequest<'docx'>): Promise<RenderResult | RenderStream>

export declare function exportErrors(): ExportErrorDefinitions
export declare const EXPORT_LIMITS: Readonly<Required<ExportEditorial.Limits>>   // the ceilings of §9
export declare const EXPORT_SCHEMAS: ExportSchemas
```

| Operation | Behaviour |
|---|---|
| `generateFile` | Every input kind and format of §5 |
| `discoverFiles` | The catalogue of every pair in §5, available or not. Reads no content and fetches no resource |
| `renderDocument` | A Rich Text tree to PDF or DOCX. The same rules, verification and failures as `generateFile` for a `document` input, with the result shapes of §7.3 |
| `renderPdf`, `renderDocx` | `renderDocument` with a fixed format. `format` may be omitted or must equal it, otherwise `export.invalid-request` |
| `discoverFormats` | The version-1 PDF and DOCX entries only; `discoverFiles` gives the expanded catalogue |
| `exportErrors` | The frozen error catalogue and warning definitions of §10. Synchronous |

Rules for every operation:

- **Never throws or rejects.** Every outcome is a typed result.
- **Byte or stream.** `outputMode: 'stream'` validly selected gives a stream, even for a refused request; anything else gives a byte result. Tell them apart with `'status' in result`.
- **Independent.** A repeated call does the work again. There is no job identifier, idempotency key, deduplication, cache or durable acceptance.
- **Concurrent.** Calls share nothing mutable. The caller controls admission and aggregate concurrency.
- **Snapshot.** Before its first asynchronous step a call copies the request, supplied bytes and selected backend identity. Later changes by the caller have no effect, except the cancellation signal. Resolved bytes are copied on arrival. A value that cannot be copied safely is refused.
- **Plain data.** Only own data properties are read and accessors are never invoked. Objects are closed: unknown properties are refused. Arrays are dense. Nothing is coerced. The only callables are the trusted ports of §8.
- **Caller's values** are never mutated, and callbacks and buffers are not retained after the result settles.

## 5. Inputs, formats and options

### 5.1 Conversion pairs

A request is one input kind and one format. Nothing is selected or substituted implicitly. Every pair supports bytes and streams, and every pair is required of a conforming implementation; a selected backend may still report one unavailable.

| Input kind | Format | Media type | Profiles |
|---|---|---|---|
| `document` | `pdf` | `application/pdf` | `standard`, `pdf-a-4`, `pdf-ua-2` |
| `document` | `docx` | `application/vnd.openxmlformats-officedocument.wordprocessingml.document` | `standard` |
| `document` | `odt` | `application/vnd.oasis.opendocument.text` | `standard` |
| `document` | `rtf` | `application/rtf` | `standard` |
| `document` | `html` | `text/html; charset=utf-8` | `standard` |
| `document` | `txt` | `text/plain; charset=utf-8` | `standard` |
| `document` | `markdown` (extension `md`) | `text/markdown; charset=utf-8` | `standard` |
| `workbook` | `xlsx` | `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` | `standard` |
| `workbook` | `ods` | `application/vnd.oasis.opendocument.spreadsheet` | `standard` |
| `presentation` | `pptx` | `application/vnd.openxmlformats-officedocument.presentationml.presentation` | `standard` |
| `presentation` | `odp` | `application/vnd.oasis.opendocument.presentation` | `standard` |
| `presentation` | `pdf` | `application/pdf` | `standard` |
| `dataset` | `csv` | `text/csv; charset=utf-8` | `standard` |
| `dataset` | `tsv` | `text/tab-separated-values; charset=utf-8` | `standard` |
| `dataset`, `structured` | `json` | `application/json` | `standard` |
| `dataset`, `structured` | `xml` | `application/xml; charset=utf-8` | `standard` |
| `visual` | `pdf` | `application/pdf` | `standard` |
| `visual` | `svg` | `image/svg+xml` | `standard` |
| `visual` | `png` | `image/png` | `standard` |
| `visual` | `jpeg` (extension `jpg`) | `image/jpeg` | `standard` |
| `package` | `zip` | `application/zip` | `standard` |

The extension equals the format unless shown. A format that is not offered for the input kind is `export.unsupported-format`; an unoffered profile is `export.unsupported-profile`.

### 5.2 Options and defaults

| Option | Default | Applies to |
|---|---|---|
| `locale` (BCP 47) | `en-GB` | All. An unsupported locale is refused unless `fallbackLocale` names a supported one |
| `direction` | `auto` | All |
| `fallbackLocale` | none | All |
| `layout` | A4, portrait, 20 mm each margin | `document` to `pdf`, `docx`, `odt`, `rtf` |
| `typography` | Bundled licensed font, `normal`, 11 pt | `document` to `pdf`, `docx`, `odt`, `rtf`, `html`; `presentation`; `visual` |
| `featurePolicy` | `strict` | `document`, `presentation`, `visual` |
| `outputMode` | `bytes` | All |
| `attribution` | none | All |
| `projections` | `[]` | Codes of §5.3 |
| `formulaMode` | `values` | `workbook` |
| `dateMode` | `iso-text` | `workbook` |
| `includeHeader` | `true` | `dataset` to `csv`, `tsv` |
| `raster` | 96 dpi, quality 90, white | `visual` to `png` (`dpi`, 72–300), `jpeg` (`dpi`, `jpegQuality` 1–100, opaque `background`) |

- An option outside its row is `export.invalid-request`, as is an empty `allowedSubstitutions` or a duplicate projection or substitution.
- A4 is 210 × 297 mm, A3 297 × 420 mm and Letter 215.9 × 279.4 mm. Landscape swaps dimensions, not named margins. Margins are finite, non-negative and leave at least 25 × 25 mm.
- Body size is 6–72 pt. `typography.style` is the base style; emphasis adds to it. Line spacing is 1.25, text is black on white with start alignment, and headings 1–6 are bold at 1.8, 1.5, 1.3, 1.15, 1.05 and 1 times the body size.
- `direction: 'auto'` resolves each paragraph from its first strong character, else from the locale. The result reports the document base direction.
- `attribution.sourceReference` and `sourceRevision` come together. They are returned to the caller and **never embedded**. Only `title` (≤512) and `language` (default: the effective locale) enter the file's metadata.

### 5.3 Losses that need approval

Two approvals are separate and both default to none:

- **Projections** (`options.projections`) approve a loss that the chosen format causes.
- **Substitutions** (`options.featurePolicy`) approve a stand-in for a resource that is missing or blocked.

| Projection | Permits only | May be approved for | `count` |
|---|---|---|---|
| `flat-text` | Losing types, units and descriptive metadata, never records or values | `csv`, `tsv` | Columns |
| `format-styling` | Losing unsupported styling while meaning stays readable | `txt`, `workbook`, `presentation`, `visual` | Elements or cells |
| `image-alt` | Alternative text in place of an image | `txt`, `markdown` | Images |
| `inert-link` | A link's label without activation | `txt` | Links |
| `formula-values` | Exact source-calculated values in place of formulas | `workbook` | Formula cells |
| `sheet-rename` | Changed sheet names, references preserved | `workbook` | Sheets |
| `number-as-text` | Exact canonical text for a number the format cannot hold | `workbook` | Cells |
| `error-as-text` | An error token for an error the format cannot hold | `workbook` | Cells |
| `notes-omitted` | Leaving out speaker notes | `presentation` to `pdf` | Slides with notes |
| `visual-raster` | Flattening to pixels | `png`, `jpeg` | Pages |
| `jpeg-loss` | JPEG compression | `jpeg` | Pages |
| `link-omitted` | Labels without link activation | `svg`, `png`, `jpeg` | Links |

- Approving a code outside its column is `export.invalid-request`. Approving an applicable code that turns out to be unnecessary is allowed and reports nothing.
- A required loss without approval is `export.projection-required`. Approval never relaxes safety, redaction, required semantics or a named conformance profile.
- `flat-text` is required for `csv` or `tsv` exactly when a column's type is not `text`, a column has a `unit`, any cell is `blank`, or the dataset has a `title` or `description`.
- `visual-raster` is always required for `png` and `jpeg`, and `jpeg-loss` for `jpeg`.

| Substitution | Used when | Result |
|---|---|---|
| `image-alt` | An image is missing or blocked | Its alternative text |
| `inert-link` | A link destination is missing or blocked | Its visible label, never the destination or identifier |
| `font-substitute` | A selected font is missing or blocked | A pre-approved bundled family, in catalogue order, same style, covering every affected character |

A substitution covers only a genuine `missing` or `blocked` answer. Unsafe, malformed, timed-out, failed or uncertain resources always fail.

## 6. Models

### 6.1 Types

```ts
import type { RichTextProfile, RichTextTreeExchange } from '@nuxt-layers/rich-text'

export namespace ExportEditorial {
  export type Token = string                       // [A-Za-z0-9][A-Za-z0-9._:-]{0,95}
  export type Colour = string                      // #RRGGBB or #RRGGBBAA, upper-case hexadecimal
  export type ProjectionCode = 'flat-text'|'format-styling'|'image-alt'|'inert-link'|'formula-values'|'sheet-rename'|
    'number-as-text'|'error-as-text'|'notes-omitted'|'visual-raster'|'jpeg-loss'|'link-omitted'
  export type Substitution = 'image-alt'|'inert-link'|'font-substitute'

  export type Scalar = { kind: 'blank' } | { kind: 'text'|'decimal'|'date'|'datetime'; value: string }
    | { kind: 'number'; value: number } | { kind: 'boolean'; value: boolean }
    | { kind: 'error'; value: 'DIV0'|'REF'|'VALUE'|'NUM'|'CYCLE'|'LIMIT' }

  export interface Ref { kind: 'ref'; sheetId: Token; rowId: Token; columnId: Token; absoluteRow: boolean; absoluteColumn: boolean }
  export type FormulaExpr = { kind: 'literal'; value: number } | Ref | { kind: 'range'; start: Ref; end: Ref }
    | { kind: 'unary'; op: 'plus'|'minus'; operand: FormulaExpr }
    | { kind: 'binary'; op: 'add'|'subtract'|'multiply'|'divide'; left: FormulaExpr; right: FormulaExpr }
    | { kind: 'function'; name: 'SUM'|'MIN'|'MAX'; args: readonly FormulaExpr[] }
  export interface FormulaValue { kind: 'formula'; calculated: Scalar; sourceCalculationVersion: Token; expression?: FormulaExpr }

  export interface Style { bold?: boolean; italic?: boolean; foreground?: Colour; background?: Colour;
    alignment?: 'start'|'centre'|'end'; numberFormat?: 'general'|'integer'|'decimal'|'percent'|'date'|'datetime';
    places?: number; fontSize?: number }
  export interface Dimension { id: Token; size?: number }
  export interface Cell { rowId: Token; columnId: Token; value: Scalar | FormulaValue; style?: Style }
  export interface Chart { kind: 'bar'|'column'|'line'|'pie'; title: string; description: string; categories: readonly string[];
    series: readonly { name: string; unit?: string; values: readonly (number|null)[] }[] }
  export interface PlacedChart { rowId: Token; columnId: Token; width: number; height: number; chart: Chart }
  export interface Sheet { id: Token; name: string; rows: readonly Dimension[]; columns: readonly Dimension[];
    cells: readonly Cell[]; frozenRows?: number; frozenColumns?: number; charts?: readonly PlacedChart[] }
  export interface Workbook { version: 1; title: string; sheets: readonly Sheet[] }

  export interface Dataset { version: 1; columns: readonly { id: Token; label: string;
    type: Scalar['kind']|'mixed'; unit?: string }[]; rows: readonly (readonly Scalar[])[]; title?: string; description?: string }
  export type StructuredValue = null | boolean | number | string | readonly StructuredValue[]
    | { readonly [key: string]: StructuredValue }

  export interface Box { x: number; y: number; width: number; height: number }
  export interface Shape { kind: 'rectangle'|'ellipse'|'line'|'path'; fill?: Colour; stroke?: Colour;
    strokeWidth?: number; points?: readonly { x: number; y: number }[]; closed?: boolean; label?: string }

  export type ResourceKey = { kind: 'asset-image'; id: string } | { kind: 'asset-link'; id: string } | { kind: 'document-link'; id: string }
    | { kind: 'site-link'; destination: string } | { kind: 'font'; family: Token; style: 'normal'|'italic'|'bold'|'bold-italic' }

  export type ElementBody =
    | { kind: 'text'; text: RichTextTreeExchange }
    | { kind: 'image'; image: { asset: Extract<ResourceKey,{kind:'asset-image'}>; alt: string } }
    | { kind: 'chart'; chart: Chart } | { kind: 'table'; table: Dataset } | { kind: 'shape'; shape: Shape }
  export type Element = { id: Token; box: Box; rotation?: number; style?: Style; description?: string } & ElementBody
  export type SlideElement = { id: Token; box?: Box; rotation?: number; style?: Style; description?: string } & ElementBody

  export interface Slide { id: Token; title: string; description: string; layout: 'positioned'|'title-body'|'two-column';
    titleText?: RichTextTreeExchange; elements: readonly SlideElement[]; notes?: RichTextTreeExchange }
  export interface Presentation { version: 1; title: string; width?: number; height?: number; slides: readonly Slide[] }
  export interface Visual { version: 1; title: string; description: string;
    pages: readonly { id: Token; width: number; height: number; background?: Colour; elements: readonly Element[] }[] }

  export type PackageChild = SinglePair & { version: 1;
    options?: Omit<FileOptions,'outputMode'|'attribution'> & { attribution?: { title?: string; language?: string } };
    resources?: Resources }
  export type PackageEntry = { name: string } & ({ file: PackageChild } | { attachment: ImageResource }
    | { attachmentText: string } | { attachmentValue: StructuredValue })
  export interface Package { version: 1; entries: readonly PackageEntry[] }

  export type SinglePair =
    | { input: { kind: 'document'; content: RichTextTreeExchange }; format: 'pdf'|'docx'|'odt'|'rtf'|'html'|'txt'|'markdown'; profile?: 'standard'|'pdf-a-4'|'pdf-ua-2' }
    | { input: { kind: 'workbook'; content: Workbook }; format: 'xlsx'|'ods'; profile?: 'standard' }
    | { input: { kind: 'presentation'; content: Presentation }; format: 'pptx'|'odp'|'pdf'; profile?: 'standard' }
    | { input: { kind: 'dataset'; content: Dataset }; format: 'csv'|'tsv'|'json'|'xml'; profile?: 'standard' }
    | { input: { kind: 'structured'; content: StructuredValue }; format: 'json'|'xml'; profile?: 'standard' }
    | { input: { kind: 'visual'; content: Visual }; format: 'pdf'|'svg'|'png'|'jpeg'; profile?: 'standard' }
  export type FilePair = SinglePair | { input: { kind: 'package'; content: Package }; format: 'zip'; profile?: 'standard' }
  export type FileInput = FilePair['input']
  export type Format = FilePair['format']
  export type Profile = 'standard'|'pdf-a-4'|'pdf-ua-2'

  export interface FileOptions { locale?: string; direction?: 'auto'|'ltr'|'rtl'; fallbackLocale?: string;
    layout?: { pageSize?: 'A4'|'A3'|'Letter'; orientation?: 'portrait'|'landscape'; margins?: { top: number; right: number; bottom: number; left: number } };
    typography?: { family?: Token; style?: 'normal'|'italic'|'bold'|'bold-italic'; bodySize?: number };
    featurePolicy?: 'strict' | { kind: 'degraded'; allowedSubstitutions: readonly Substitution[] };
    outputMode?: 'bytes'|'stream'; attribution?: { sourceReference?: Token; sourceRevision?: Token; title?: string; language?: string };
    projections?: readonly ProjectionCode[]; formulaMode?: 'values'|'formulas'; dateMode?: 'iso-text'|'native';
    includeHeader?: boolean; raster?: { dpi?: number; jpegQuality?: number; background?: Colour } }

  export type FileRequest = FilePair & { version: 1; options?: FileOptions; execution?: Execution; resources?: Resources }
}
```

### 6.2 Rules for every model

- Models are transient output representations, not source formats. A source owner maps its own content to them.
- Fields are required unless marked `?`. Cyclic structures, accessors, custom prototypes, `bigint`, `undefined` values in arrays, non-finite numbers, negative zero and unsupported versions are refused.
- Strings are valid Unicode: no NUL, no control other than tab, CR and LF, no unpaired surrogate. Source text is preserved.
- A string in an Export model is at most 10 000 UTF-16 code units, and a title, label or name at most 512 unless a tighter limit applies. Text inside a Rich Text tree follows Rich Text's own limits instead. Both count towards the aggregate limits of §9.
- A `decimal` is canonical decimal text of at most 100 digits, with no exponent and never negative zero. A `title` in `attribution` holds no control character.
- Identifiers are `Token`s. Asset, document and link values follow Rich Text's own grammar.
- Counts are safe integers, coordinates finite and sizes positive.
- Every Rich Text tree is validated through Rich Text's `validateRichTextTree` with its own version and profile. Export never repairs a tree, parses Markdown input or accepts HTML or templates.
- A shape or model defect is `export.invalid-model`; a tree Rich Text refuses is `export.invalid-tree`; a well-formed but unknown `version` is `export.unsupported-version`.

### 6.3 Document

The tree supports all of Rich Text's blocks, inlines, profiles and tables. Order, nesting, text, reading order and meaning are preserved; text is literal; code keeps its whitespace; line breaks and mixed direction are kept. An empty tree gives one empty PDF page, an empty DOCX or ODT body, or zero bytes for `txt` and `markdown`.

| Format | Must deliver |
|---|---|
| `pdf` | ISO 32000-2 subset: fixed pages of the requested geometry, embedded licensed fonts with Unicode mapping, selectable text, safe link annotations, embedded images, tags for headings, lists and table headers and cells, logical reading order, language and alternative text. No script, launch action, attachment or remote fetch |
| `pdf-a-4`, `pdf-ua-2` | Additionally validated against ISO 19005-4 or ISO 14289-2. Standard PDF is never a substitute; incompatible input is refused |
| `docx` | ECMA-376 / ISO/IEC 29500: editable text, native styles, numbering, tables with header rows, section geometry, language, direction, accessible images and links. No macro, OLE, executable field, external template or remote relationship. Page count and pixel appearance are not promised |
| `odt` | ODF 1.4: the same editable, structured content |
| `rtf` | RTF 1.9.1 Unicode text with native formatting, lists, tables, sections, safe links and static images; literal braces, backslashes and controls escaped. No object, file field or DDE |
| `html` | Standalone semantic UTF-8 HTML with language, direction, title, embedded images and fonts and fixed trusted styling. No script, event attribute, frame, form, remote resource or active SVG |
| `txt` | Text, paragraphs, list numbering, table labels in row order, code whitespace |
| `markdown` | Rich Text's CommonMark and GFM dialect with safe escaping and LF, verified by reading it back with Rich Text |

Fit and pagination: images fit the printable area proportionately without crop or enlargement; long runs wrap without changing the text; headings stay with following content where feasible; lists continue numbering; tables fit the width, wrap cells, repeat headers and split rows without loss. Content that cannot fit is `export.layout-overflow`; a glyph or construct that cannot be represented is `export.unsupported-feature`. Nothing is shrunk, clipped or dropped.

### 6.4 Workbook

| Rule | Detail |
|---|---|
| Size | 1–20 sheets, 1–10 000 rows and 1–256 columns each, at most 100 000 populated cells |
| Sizes | A row or column `size` is in points |
| Identity | Sheet, row and column ids are unique; cells are sparse, one per existing coordinate; freeze counts do not exceed dimensions |
| Sheet names | Non-empty, ≤80 code points, unique ignoring case. A portable name has at most 31 code points, none of `: / \ ? * [ ]` and no leading or trailing apostrophe. Otherwise `sheet-rename` approval replaces bad characters with `_`, truncates and appends a unique number; `sheetNames` returns the mapping |
| Values | Blank stays blank; text stays text even if it looks like a formula. No locale coercion, rounding or aggregation |
| Numbers | A `number` the target cannot round-trip (more than 15 significant digits in XLSX) and every `decimal` need `number-as-text` |
| Dates | `date` is `YYYY-MM-DD`; `datetime` is a UTC RFC 3339 instant with at most 3 fraction digits. Written as ISO text unless `dateMode: 'native'`, which covers 1904-01-01 to 9999-12-31 and labels UTC; a value it cannot hold exactly is `export.unsupported-feature` |
| Errors | `DIV0`, `REF`, `VALUE`, `NUM` are native errors; `CYCLE` and `LIMIT` need `error-as-text` |
| Preserved | Native editable sheets in order, cell types and styles, row and column sizes, freeze panes and native charts, each verified |
| Excluded | Hidden sheets or rows, merges, protection, external cells, macros |

**Formulas.** `formulaMode: 'values'` writes the source's calculated value and needs `formula-values` when formulas exist. `formulas` mode writes only the typed expression, as local same-workbook addresses with explicit grouping. The supported subset is finite numeric literals; references to numeric literals or compatible numeric formulas; unary plus and minus; `+ - * /` with a successful finite numeric result and no division by zero; and `SUM`, `MIN`, `MAX` of one or more non-empty numeric ranges. Ranges appear only as function arguments, on one sheet, with ordered ends. An expression has at most 1 024 nodes, depth 32 and 10 000 referenced cells. Anything else, including an absent expression, needs `formula-values`. Export never evaluates a formula and never writes a native formula string from the caller.

### 6.5 Dataset and structured data

A dataset has 1 or more uniquely identified columns (≤256), at most 10 000 rows and 100 000 values. Each row has exactly one value per column; `blank` fits any column, other values match the column type unless it is `mixed`.

**CSV and TSV.** UTF-8 without BOM; every record ends CRLF, the last included; a field holding the delimiter, `"`, CR or LF is quoted with quotes doubled. The header row holds the column labels. Blank is an empty field; boolean `true` or `false`; number its shortest round-trip form; decimal, date and datetime their value; error its token; text verbatim. A text value or header that begins with `=`, `+`, `-`, `@` or a control character, or with whitespace followed by one of those, is prefixed with `'`, counted in `csvNeutralised`. This cannot be turned off. A dataset with no rows gives the header only, or zero bytes without one.

**JSON.** RFC 8259, UTF-8 without BOM, no insignificant whitespace or final newline, object keys in code-point order, arrays in order, numbers as ECMAScript prints them. A dataset serialises as the `Dataset` value itself.

**XML.** XML 1.0, the same values as JSON, in exactly this vocabulary, with no whitespace between elements, no final newline, DTD, entity or XInclude:

```text
<?xml version="1.0" encoding="UTF-8"?><value xmlns="urn:nuxt-layers:export:value:1">V</value>
V = <null/> | <boolean>true|false</boolean> | <number>N</number> | <string>TEXT</string>
  | <array><item>V</item>…</array> | <object><entry key="K">V</entry>…</object>
```

An empty string, array or object has an empty element pair. Text escapes `&`, `<` and `>` as `&amp;`, `&lt;`, `&gt;` and CR as `&#13;`; keys also escape `"` as `&quot;`, tab as `&#9;` and LF as `&#10;`. A character XML forbids is `export.invalid-model`.

### 6.6 Presentation and visual

| Rule | Detail |
|---|---|
| Presentation | 1–100 slides; unique slide ids and element ids per slide. `width` and `height` come together, 25–1 000 mm, default 338.67 × 190.5 |
| Visual | 1–100 pages of 25–1 000 mm; exactly one for `svg`, `png`, `jpeg`. A page may have no elements. Background defaults to transparent in SVG and PNG, white in PDF and JPEG |
| Layouts | `positioned`: every element has a box, no `titleText`. `title-body`, `two-column`: a `titleText` or non-empty `title`, exactly one or two body elements, no boxes; title band 15 % of height, margins 5 %, equal columns, gutter 4 % |
| Geometry | Boxes in mm within the page, with rotation in [0, 360) about the centre; rotated bounds stay on the page. Array order is paint order. No overflow or unintended overlap |
| Elements | Non-text elements need a `description`, or the chart's description or the image's `alt` |
| Shapes | Points are within the box. A line has exactly two, a path at least two, other shapes none; `strokeWidth` 0–100 pt. No path language |
| Charts | 1–1 000 categories, 1–20 uniquely named series of that length with comparable units; a pie has one series, no gaps, non-negative values and a positive total. `null` is a gap, never zero. Bar and column axes include zero. Labels or legend and a data alternative are required; colour is never the only cue |
| Text size | `style.fontSize` 6–200 pt; `places` 0–10, only with `decimal`. A style that the format cannot express needs `format-styling` |
| Totals | At most 5 000 objects, 100 000 path points and 100 charts |
| Raster | At most 16 megapixels per page and 64 megapixels in total |

Editable formats use native objects and charts. Notes are written only when supplied, natively in `pptx` and `odp`. No hidden slide, animation, macro, external resource or embedded object. Visual `pdf` has one tagged page per page with selectable text. SVG uses inert SVG 1.1 geometry with title and description: no script, `foreignObject`, external reference, animation or filter. PNG is lossless RGBA; JPEG baseline opaque RGB. Raster results return `accessibleDescription`.

### 6.7 Package

1–63 entries, at most 64 MiB expanded in total. A name is relative ASCII, segments of 1–64 characters, total ≤240, with no empty, `.` or `..` segment, backslash, drive prefix, trailing dot or space, reserved device name or case-insensitive collision; `manifest.json` is reserved. The extension matches the content: the child's format, `png` or `jpg` for an image attachment, `txt` for text, `json` for a value.

- Children are generated and verified first, under the parent's cancellation, deadline and limits, with no fresh allowance. One failed child fails the package.
- A child carries its own options and resources, never execution, output mode, another package or a source reference.
- Attachments are validated and stripped of unnecessary metadata like generated files.
- The ZIP uses store or deflate with a fixed timestamp: no encryption, ZIP64, symlink or nested archive. It ends with `manifest.json`: `{"version":1,"entries":[{"name","mediaType","byteLength","sha256"}]}` in supplied order.
- A degraded child makes the package `degraded`; its warnings are aggregated.

## 7. Results

### 7.1 Status

| Status | Meaning | Carries |
|---|---|---|
| `completed` | Verified, no loss | Metadata, warnings (empty), bytes in byte mode |
| `degraded` | Verified, with approved substitutions, projections or CSV neutralisation | The same, warnings non-empty |
| `rejected` | Refused before work | Failure |
| `failed` | Work failed | Failure |
| `cancelled` | Cancelled or closed | Failure |
| `timed_out` | Deadline or reported timeout | Failure |
| `uncertain` | A port reported an unknown outcome | Failure |

Only `completed` and `degraded` produce usable output. A settled result never changes.

### 7.2 File results

```ts
export namespace ExportEditorial {
  export type Loss = { projection: ProjectionCode; count: number }
  export interface PackageMember { name: string; mediaType: string; byteLength: number; digest: Digest; status: 'completed'|'degraded' }
  export type Digest = { algorithm: 'sha-256'; value: string }         // 64 lower-case hexadecimal
  export interface FileMetadata { version: 1; inputKind: FileInput['kind']; inputVersion: 1;
    sourceProfile?: string; format: Format; profile: string; rendererVersion: Token; backendId: Token; backendVersion: Token;
    locale: string; direction: 'ltr'|'rtl'; mediaType: string; extension: string; byteLength: number;
    digest: Digest; sourceReference?: Token; sourceRevision?: Token;
    conformance: string; reproducibility: 'semantic'|'byte-identical'; accessibleDescription?: string;
    sheetNames?: readonly { old: string; new: string }[]; losses: readonly Loss[]; csvNeutralised?: number;
    entries?: readonly PackageMember[] }
  export type Warning = { code: string; messageKey: string; substitution?: string; projection?: ProjectionCode; count?: number }
  export interface Diagnostics { elapsedMs: number; processedResources: number; emittedBytes: number; correlation?: Token }
  export interface FailureFact { version: 1; schemaVersion: 1; source: 'export'; revision: string; inputCode: string;
    code: string; category: string; messageKey: string; retry: 'no'|'conditional'|'unknown'; outcome: string; correlation?: Token }
  export type Terminal = { version: 1; diagnostics: Diagnostics } &
    ({ status: 'completed'|'degraded'; metadata: FileMetadata; warnings: readonly Warning[] }
     | { status: 'rejected'|'failed'|'cancelled'|'timed_out'|'uncertain'; failure: FailureFact })
  export type ByteResult = { version: 1; diagnostics: Diagnostics } &
    ({ status: 'completed'|'degraded'; metadata: FileMetadata; warnings: readonly Warning[]; bytes: Uint8Array }
     | { status: 'rejected'|'failed'|'cancelled'|'timed_out'|'uncertain'; failure: FailureFact })
  export interface FileStream { version: 1; pull(): Promise<Uint8Array | null>; close(): void; cancel(): void; terminal: Promise<Terminal> }
}
```

- `byteLength` and `digest` are measured over the exact bytes. The digest is a checksum, not a signature.
- `sourceProfile` is present for `document` only. `entries` is present for `package` only. Optional members are omitted, never `null`.
- `conformance` is `standard` or the validated named profile. `reproducibility` is `byte-identical` only where demonstrated.
- `losses` are in the order of `ProjectionCode`.
- `diagnostics` holds safe counts only.

### 7.3 Document rendering results

```ts
export type RenderFormat = 'pdf'|'docx'
export type RenderOptions = Pick<ExportEditorial.FileOptions, 'locale'|'direction'|'fallbackLocale'|'layout'|
  'typography'|'featurePolicy'|'outputMode'|'attribution'>
export interface RenderRequest { version: 1; content: RichTextTreeExchange; format: RenderFormat;
  profile?: ExportEditorial.Profile; options?: RenderOptions; execution?: ExportEditorial.Execution;
  resources?: ExportEditorial.Resources }
export type FixedRenderRequest<F extends RenderFormat> = Omit<RenderRequest,'format'> & { format?: F }

export interface DocumentMetadata { version: 1; format: RenderFormat; profile: string; sourceVersion: 1;
  sourceProfile: RichTextProfile; rendererVersion: ExportEditorial.Token; backendId: ExportEditorial.Token;
  backendVersion: ExportEditorial.Token; locale: string; direction: 'ltr'|'rtl'; mediaType: string; extension: string;
  byteLength: number; digest?: ExportEditorial.Digest; sourceReference?: ExportEditorial.Token;
  sourceRevision?: ExportEditorial.Token; conformance: string; reproducibility: 'semantic'|'byte-identical' }

type Success = { status: 'completed'|'degraded'; metadata: DocumentMetadata; warnings: readonly ExportEditorial.Warning[] }
type Failure = { status: 'rejected'|'failed'|'cancelled'|'timed_out'|'uncertain'; failure: ExportEditorial.FailureFact }
type Envelope = { version: 1; diagnostics: ExportEditorial.Diagnostics }
export type RenderTerminal = Envelope & (Success | Failure)
export type RenderResult = Envelope & (Success & { bytes: Uint8Array } | Failure)
export interface RenderStream { version: 1; pull(): Promise<Uint8Array | null>; close(): void; cancel(): void;
  terminal: Promise<RenderTerminal> }
```

A PDF or DOCX always has a positive length. `profile` is `standard` only for DOCX. A consumer must accept an absent `digest`; `generateFile` always gives one.

### 7.4 Streams

1. The whole file is generated, bounded and verified before the first chunk. Backend bytes are never passed through unverified.
2. `pull` answers ordered, non-empty chunks of at most 1 048 576 bytes, then `null`. It never rejects. After `null` or settlement it keeps answering `null`.
3. One pull at a time, one unread chunk at most; no seek or replay. A concurrent or invalid pull settles `failed` with `export.stream-failed`.
4. `null` means **no more chunks**, not success. Always await `terminal`.
5. Success settles only after the consumer has pulled `null`. Awaiting `terminal` without draining ends `timed_out`.
6. `close` or `cancel` before that settles `cancelled`; afterwards both are harmless. An abandoned stream expires at the call deadline. `terminal` settles exactly once, even if nothing is pulled.
7. A valid zero-byte output answers `null` first; the terminal result has length 0 and the digest of no bytes.
8. The consumer must stage chunks privately, check the length and digest after success, then reauthorise before release. On any other status it must destroy them. Never pipe an incomplete stream to an end user.

## 8. Ports and execution

All are optional, per call, and supplied by trusted server code.

```ts
export namespace ExportEditorial {
  export interface Limits { maxReferences?: number; maxResourceBytes?: number; maxEncodedResourceBytes?: number; maxImagePixels?: number;
    maxDecodedResourceBytes?: number; maxPdfPages?: number; maxOutputBytes?: number; maxExpandedOutputBytes?: number;
    maxDiagnostics?: number; maxElapsedMs?: number; maxMemoryBytes?: number; maxWork?: number }
  export interface Cancellation { readonly cancelled: boolean; subscribe(handler: () => void): () => void }
  export interface Progress { version: 1; stage: 'validation'|'resolution'|'conversion'|'verification'; processed: number; total?: number }
  export interface Execution { limits?: Limits; cancellation?: Cancellation; progress?: (p: Progress) => void|Promise<void>;
    correlation?: Token; backend?: Backend }

  export type ImageResource = { key: ResourceKey; mediaType: string; bytes: Uint8Array }
  export type AvailableResource = ImageResource | { key: ResourceKey; destination: string }
  export interface ResolutionRequest { version: 1; key: ResourceKey; limits: Limits; cancellation: Cancellation }
  export type ResolutionResult = { version: 1; key: ResourceKey } &
    ({ status: 'available'; resource: AvailableResource } | { status: 'missing'|'blocked'|'failed'|'timed_out'|'uncertain' })
  export interface Resources { supplied?: readonly AvailableResource[];
    resolve?: (r: ResolutionRequest) => ResolutionResult|Promise<ResolutionResult> }

  export interface BackendRequest { version: 1; content: FileInput | RichTextTreeExchange; format: Format; profile: Profile;
    options: FileOptions; resources: readonly AvailableResource[]; limits: Limits; cancellation: Cancellation;
    progress?: (p: Progress) => void|Promise<void> }
  export type BackendFailure = { version: 1; status: 'unavailable'|'failed'|'cancelled'|'timed_out'|'uncertain' }
  export type BackendResult = BackendFailure | { version: 1; status: 'rendered'; bytes: Uint8Array | AsyncIterable<Uint8Array>;
    substitutions: readonly { substitution: Substitution; count: number }[]; losses: readonly Loss[];
    sheetNames?: readonly { old: string; new: string }[]; csvNeutralised?: number }
  export interface Backend { readonly version: 1; readonly id: Token; readonly backendVersion: Token;
    discover(input: { version: 1; limits: Limits; cancellation: Cancellation }):
      Catalogue | BackendFailure | Promise<Catalogue | BackendFailure>
    render(request: BackendRequest): BackendResult | Promise<BackendResult> }
}
```

`ImageResource` also carries font bytes. A resource `key` of kind `asset-image` or `font` takes bytes; a link key takes a `destination`.

**Cancellation.** A one-way signal; it may already be cancelled. Subscriptions are released at settlement. From an `AbortSignal`:

```ts
const cancellation: ExportEditorial.Cancellation = {
  get cancelled() { return signal.aborted },
  subscribe(handler) {
    signal.addEventListener('abort', handler, { once: true })
    return () => signal.removeEventListener('abort', handler)
  }
}
```

**Resources.** Export finds references in the validated input and selected fonts only: asset images (`image` nodes and elements), `asset:`, `doc:` and site-relative links, and fonts not bundled. `https:` and `mailto:` destinations are emitted as given and never followed.

- Supplied entries win; the resolver is asked once per absent key. Duplicate, conflicting or unreferenced supplied entries are `export.invalid-request`. Without a resolver an absent key is `missing`.
- A link resolves to an absolute HTTPS destination approved by the caller. The emitted destination is checked again: no credentials, ambiguous authority, control character or other scheme. Site-relative, document and asset links are never emitted unresolved.
- Images are static PNG or JPEG and fonts licensed, embeddable OpenType or TrueType without executable outlines (`image/png`, `image/jpeg`, `font/otf`, `font/ttf`); others only if advertised. Type is taken from the content, not the declared MIME. Orientation, colour and transparency are preserved and unnecessary metadata removed. No system font is ever used.
- An identifier is never a path or URL, and the same identifier in two calls is not the same resource.
- A throwing or rejecting resolver is `export.resource-unavailable`; a malformed answer `export.resource-invalid`; a late answer is ignored.

**Progress.** Only where the catalogue advertises it. Stages arrive in the order listed, `processed` rising within a stage and never above `total`, at most 256 calls. An observer that throws or rejects gives `export.progress-failed`. Completion is never announced before the result.

**Backend.** Absent, the bundled local backend runs. A backend is trusted code that does no source query, implicit network or file access, external effect or retry, and receives no credential, resolver, source reference or correlation; only the approved title and language reach it. Export validates what it returns: a malformed or mismatched answer is `export.output-invalid`, an unexpected rejection `export.render-failed`. Its success is not verification. A selected backend that is unavailable is refused, never silently replaced. No backend may send content out of the process to a remote service.

## 9. Limits

Per-call `limits` may only lower these; a higher, zero or non-integer value is `export.invalid-request`.

| `Limits` member | Ceiling |
|---|---|
| `maxReferences` | 256 distinct resource keys |
| `maxResourceBytes` | 8 388 608 encoded, per resource |
| `maxEncodedResourceBytes` | 33 554 432 encoded, all resources |
| `maxImagePixels` | 16 000 000 per image |
| `maxDecodedResourceBytes` | 67 108 864 decoded, all resources |
| `maxPdfPages` | 500 |
| `maxOutputBytes` | 67 108 864 emitted |
| `maxExpandedOutputBytes` | 67 108 864 expanded package contents |
| `maxDiagnostics` | 2 048 aggregated warnings |
| `maxElapsedMs` | 30 000, from call to result, stream consumption included |
| `maxMemoryBytes` | 268 435 456 incremental peak |
| `maxWork` | 10 000 000 logical units |

Fixed model limits: 100 000 visited nodes or entries, 1 000 000 UTF-16 code units in aggregate and depth 64, package children included, plus §6 and any stricter Rich Text limit. A work unit is one entry visited or produced, one KiB decoded, or one layout or verification step; repeats count again. Excess is `export.limit-exceeded`, except time, which is `export.timed-out`. Nothing is truncated.

## 10. Errors and warnings

```ts
export interface ExportErrorDefinitions {                     // deeply frozen
  readonly catalogue: { readonly schemaVersion: 1; readonly source: 'export'; readonly revision: '2';
    readonly definitions: readonly { readonly inputCode: string; readonly code: string;
      readonly category: 'invalid'|'not_found'|'forbidden'|'unavailable'|'conflict'|'internal';
      readonly messageKey: string; readonly retry: 'no'|'conditional'|'unknown';
      readonly severity: 'info'|'error' }[] }
  readonly warnings: readonly { readonly code: string; readonly messageKey: string; readonly severity: 'warning' }[]
}
```

The catalogue has the shape of the Error Normalisation `Catalogue` and may be passed to it unchanged; Export does not depend on that package. `inputCode`, `code` and `messageKey` are the same string. Severity is `error` except `export.cancelled`, which is `info`.

| Code | Category | Outcome (status) | Retry | Means |
|---|---|---|---|---|
| `export.invalid-request` | `invalid` | `rejected` | `no` | Malformed request, option, limit, signal or conflicting keys |
| `export.invalid-model` | `invalid` | `rejected` | `no` | Invalid model, reference or shape |
| `export.projection-required` | `invalid` | `rejected`, or `failed` if found in verification | `no` | A needed loss was not approved |
| `export.invalid-tree` | `invalid` | `rejected` | `no` | Rich Text refuses the tree |
| `export.unsupported-version` | `invalid` | `rejected` | `no` | Well-formed, unsupported version |
| `export.unsupported-format` | `invalid` | `rejected` | `no` | Format not offered for the input |
| `export.unsupported-profile` | `invalid` | `rejected` | `no` | Unsupported profile, locale, layout or mode |
| `export.unsupported-feature` | `invalid` | `rejected` in preflight, else `failed` | `no` | A construct or glyph cannot be represented |
| `export.resource-missing` | `not_found` | `rejected` | `conditional` | Required resource missing |
| `export.resource-blocked` | `forbidden` | `rejected` | `no` | Resolution refused |
| `export.resource-invalid` | `invalid` | `rejected` | `no` | Unsafe, malformed or mismatched resource |
| `export.resource-unavailable` | `unavailable` | `failed` | `conditional` | Resolver failed |
| `export.unsupported-resource` | `invalid` | `rejected` | `no` | Well-formed, unsupported encoding |
| `export.backend-unavailable` | `unavailable` | `rejected` in preflight, else `failed` | `conditional` | Selected backend unavailable |
| `export.limit-exceeded` | `invalid` | `rejected` in preflight, else `failed` | `no` | A non-time budget is exhausted |
| `export.layout-overflow` | `invalid` | `failed` | `no` | Content cannot fit without loss |
| `export.cancelled` | `conflict` | `cancelled` | `conditional` | Cancelled or closed |
| `export.timed-out` | `unavailable` | `timed_out` | `conditional` | Deadline, or a port reported a timeout |
| `export.uncertain` | `unavailable` | `uncertain` | `unknown` | A port reported an unknown outcome |
| `export.render-failed` | `internal` | `failed` | `conditional` | Unexpected fault |
| `export.output-invalid` | `internal` | `failed` | `no` | Malformed backend answer or failed verification |
| `export.stream-failed` | `unavailable` | `failed` | `conditional` | Stream interrupted or misused |
| `export.progress-failed` | `internal` | `failed` | `conditional` | Progress observer failed |

The catalogue lists definitions in this order. A failure's `version` and `schemaVersion` are `1`, `revision` `'2'`, and `outcome` the status.

**Precedence.** The first terminal fault wins, in this order: request shape and types; versions; model and tree validation; format; profile, options and projections; limits; backend availability; resources (supplied list, then first occurrence order, then fonts; unsafe before unsupported); conversion and layout; verification; stream completion. Caller cancellation, then an elapsed deadline, observed before completion override a contemporaneous fault.

**Port answers.** Resolver or backend `timed_out` is `export.timed-out`; `uncertain` is `export.uncertain`; resolver `failed` is `export.resource-unavailable`; backend `unavailable`, `failed` and `cancelled` are `export.backend-unavailable`, `export.render-failed` and `export.cancelled`.

**Retry.** Export never retries or falls back. `conditional` is advice, not permission: correct or re-establish the cause and authority, then call again. No status proves anything about an effect outside Export, and Export has none.

**Disclosure.** A failure holds no exception, content, identifier, destination or provider detail. It is source-side information: show the public a generic failure unless mapping has been approved, and send correlation only with diagnostic approval. `correlation` is present only when supplied.

| Warning code | Carries | Means |
|---|---|---|
| `export.warning.resource-omitted` | `substitution: 'image-alt'`, `count` | Image replaced by its alternative text |
| `export.warning.link-inert` | `substitution: 'inert-link'`, `count` | Link replaced by its label |
| `export.warning.feature-degraded` | `substitution`, `count` | Optional supplement to another substitution warning; never required |
| `export.warning.projection-applied` | `projection`, `count` | Approved loss applied |
| `export.warning.csv-neutralised` | `count` | Text neutralised against formula execution |
| `export.warning.font-substituted` | `substitution: 'font-substitute'`, `count` | Approved fallback font used |

`messageKey` equals `code`. Identical warnings are aggregated and listed in this order, then by projection order. Warnings beyond `maxDiagnostics` fail with `export.limit-exceeded`; none is suppressed.

## 11. Discovery and schemas

```ts
export namespace ExportEditorial {
  export interface DiscoveryInput { version?: 1; backend?: Backend; cancellation?: Cancellation }
  export interface FormatEntry { inputKind: string; supportedInputVersions: readonly number[]; format: string; profile: string;
    mime: string; extension: string; runtimes: readonly string[]; options: FileOptions; outputModes: readonly ('bytes'|'stream')[];
    projections: readonly ProjectionCode[]; effectiveLimits: Limits; availability: 'available'|'unavailable'; reason?: string;
    limitations: readonly string[]; resources: readonly string[]; fonts: readonly string[]; scripts: readonly string[];
    accessibility: readonly string[]; conformance: readonly string[]; progress: boolean; digest: boolean; reproducibility: 'semantic'|'byte-identical';
    contentProfiles?: readonly RichTextProfile[]; substitutions?: readonly Substitution[] }
  export interface Catalogue { version: 1; rendererVersion: Token; selectedBackendId: Token; backendVersion: Token;
    entries: readonly FormatEntry[] }
  export type FileDiscoveryResult = { version: 1; ok: true; catalogue: Catalogue } | { version: 1; ok: false; failure: FailureFact }
}
export type DiscoveryResult = ExportEditorial.FileDiscoveryResult   // entries: document pdf and docx only, no projections
```

- One entry per input kind, format and profile, ordered as §5.1. Unavailable mandatory pairs are listed with `availability: 'unavailable'` and a safe `reason`, never left out.
- `options` holds the accepted options at their defaults; an absent member is not accepted.
- A conforming implementation always gives `substitutions`, and `contentProfiles` for Rich Text inputs.
- `discoverFormats` lists `pdf` in each profile and `docx`, with `projections` empty.
- Discovery obeys time, work and memory limits, and verifies a supplied backend's catalogue before returning it. A failed discovery has no catalogue.
- Availability can change between discovery and generation. Discovery is advice; the generation result is authoritative. Advertise only what the selected backend has been verified to do.

```ts
export type ExportSchemas = Readonly<Record<
  'fileRequest'|'renderRequest'|'fileTerminal'|'renderTerminal'|'fileDiscoveryResult'|'errorDefinitions', object>>
```

`EXPORT_SCHEMAS` holds frozen JSON Schema (Draft 2020-12) documents for the plain-data part of each shape; callables and byte arrays are left to the operations. Passing a schema does not show that a request is safe or will be accepted.

## 12. Guarantees and consumer obligations

**Guaranteed:**

- A successful result means the exact bytes were verified: signature or encoding and media type, readable structure and required parts, valid references, approved embedded resources, no active or hidden content, semantic coverage of the input, the declared substitutions and losses, bounds and any claimed conformance.
- No partial, unverified or placeholder output, and no success on uncertainty.
- No document author, workstation, path, revision history, comment, source identifier or ambient timestamp is embedded. No removed or redacted content is added back.
- No network, filesystem persistence, log, audit record, event or retained content. Temporary buffers are released on every exit.
- Text is never translated, recalculated, reformatted by locale or silently omitted.
- Cancellation and the deadline interrupt non-responsive work.

**The consumer must** meet §3, supply redacted and exact-revision content with meaningful alternative text and headings, approve only losses its user or policy accepts, check status before using output, store and deliver it under its own rules, and treat output as having the input's classification.

Standard output is not a claim of PDF/A, PDF/UA, accessibility-law or records conformance. Security baseline: OWASP ASVS 5.0 Level 2, with relevant Level 3 controls.

## 13. User interfaces

Export has no screens, routes, components, help or message files. The presenting owner offers the export action and must:

- offer only formats that discovery reports available, and explain unavailable ones;
- show each required loss and substitution before the user confirms it, and each warning afterwards;
- offer progress and cancellation where the work is noticeable, and never present an uncertain or partial result as a file;
- translate every `export.*` message key, with `en-GB` and fallback wording, never showing raw codes or content in messages;
- meet WCAG 2.2 AA for its controls and announce outcomes accessibly.

Durable export jobs, history, downloads and their headers, HTTP mappings and file import belong to that owner. Export has no HTTP API, events, messages or subscriptions.

## 14. Relationships

Export consumes two public contracts and depends on no consumer, so there is no cycle. Every consumer calls Export; Export never calls back except through the ports the consumer passes.

| Provider → consumer | Interface and information | Owner, access and context | Success, failure and absence |
|---|---|---|---|
| Rich Text → Export | `RichTextTreeExchange`, `validateRichTextTree`, save check and read for Markdown output | Source owns content; Rich Text the format. No permissions | Refusal is `export.invalid-tree`. Without a compatible package Export cannot be consumed |
| Error Normalisation → Export | Catalogue shape, categories, outcomes (types only) | Export owns its codes | No runtime dependency |
| Export → Publisher | `discoverFiles`, `generateFile` through Publisher's own file-generation port | Publisher owns content, revision, calculations and release | Without Export, generated formats are not offered; native JSON, CSV and TSV work |
| Export → Reporting | `discoverFiles`, `generateFile` through Reporting's own exporter port | Reporting owns values, scope and disclosure | Without Export, CSV and JSON only |
| Export → other source owners | `generateFile` or `renderDocument` | The calling owner | The source keeps working; the document feature is unavailable |

A content editor obtains files through the content owner, never by calling Export with protected bytes. Mapping between an owner's port and Export's types belongs to that owner or its host adapter; Export's types do not change to match a port.

### 14.1 Legacy rendering operations

`renderDocument({ content, format, … })` and `generateFile({ input: { kind: 'document', content }, format, … })` give the same bytes, losses and failures for equal inputs. Their metadata differs in shape: `sourceVersion` and `sourceProfile` in the first, `inputKind`, `inputVersion` and `sourceProfile` in the second, where `digest` is always present.

### 14.2 Guidance for consumer adapters

This subsection is informative. Each consumer's published contract defines its port and prevails for it.

| Publisher `PublisherFileGenerator` | Adapter over Export |
|---|---|
| `formats()` | Available `discoverFiles` entries: `workbook` as `workbook`, `visual` as `whiteboard`, with `projections` as `losses` |
| `generate` projection | Map Publisher's `Workbook` to `ExportEditorial.Workbook`, supplying each formula's calculated value and calculation version from Publisher; map its `Whiteboard` to `Visual`, with geometry in millimetres and connectors resolved to shapes |
| `approvedLosses` | `options.projections`; a value that is not a `ProjectionCode` for the pair is refused |
| `signal` | `execution.cancellation` (§8) |
| Answer | `bytes`, `metadata.mediaType`, `metadata.digest.value`; any status other than `completed` or `degraded` rejects the promise |

| Reporting `ExporterPort` | Adapter over Export |
|---|---|
| `formats()` | Available `discoverFiles` entries whose format Reporting names, with `mime` as `mediaType` |
| `report` | Map the result, column labels and limitations to a `dataset`, `structured`, `document`, `workbook` or `presentation` input |
| `deadline` | `execution.limits.maxElapsedMs`, the time remaining and at most 30 000; with none remaining, do not call |
| `allowRepresentationLoss` | When false, approve nothing. When true, approve only the projections its user was shown |
| Call mode | Byte mode, because the port states success before the bytes are read |
| `completed`, `degraded` | `rendered`, with `byteLength` as `size` and `digest.value` as `sha256` |
| `rejected` | `refused` with `failure.code` |
| `failed`, `cancelled`, `timed_out` | `failed` with `failure.code` |
| `uncertain` | `unknown` with `failure.code` |

## 15. Compatibility and versioning

- The contract version is independent of the package version. Hosts follow `master` during development.
- Compatible: a new input kind, format, profile, code of a new name, optional request member or optional result member, with unchanged results for existing calls.
- Breaking, needing a new contract version and coordinated consumers: removing or renaming anything, a new required member, a tighter limit, a changed default, output meaning or code meaning.
- Consumers must treat an unknown warning or error code, input kind or format as unsupported rather than guess.
- A changed catalogue definition changes `revision`. An unsupported version is refused, never downgraded.

## 16. Test doubles

A consumer may develop against a double before Export exists. It must:

- implement these exports and types, the same statuses, codes, precedence, stream behaviour and warning rules;
- enforce at least request shape, format pairs, options and approvals, cancellation, and the limits it can measure;
- reproduce JSON, XML, CSV and TSV exactly if it produces them; for every other format answer only with prepared fixtures whose length and digest match their bytes, else `export.backend-unavailable`;
- allow each failure status, degradation and unavailability to be forced;
- report `backendId` and `rendererVersion` as `test-double`, hold no state between calls and grant no authority;
- live only in test and development code, never shipped or aliased into production.

A double establishes nothing about formats or verification; where it and this contract differ, this contract holds.

### Conformance vectors

`req(x)` is `{ version: 1, ...x }`. `D` is the dataset `{ version: 1, columns: [{ id: 'a', label: 'a', type: 'text' }], rows: [[{ kind: 'text', value: '=1+1' }]] }`. `J` is `{ b: 1, a: [true, null] }`.

| Ref | Call | Answer |
|---|---|---|
| V01 | `exportErrors()` | Revision `'2'`, 23 definitions, 6 warnings, frozen |
| V02 | `generateFile(req({ input: { kind: 'structured', content: J }, format: 'json' }))` | `completed`; `{"a":[true,null],"b":1}`, 23 bytes, SHA-256 `51705a2c9eb3e7e410a58f696a770c3ac3885a0cf43eb7fc88f5e47c11d4d30d` |
| V03 | V02 with `format: 'xml'` | `completed`; 244 bytes, SHA-256 `bc29419aa823bafdee0396bf7d9997ebd359dececa01600ebbb2bd63b739f4d2` |
| V04 | `generateFile(req({ input: { kind: 'dataset', content: D }, format: 'csv' }))` | `degraded`; `a` CRLF `'=1+1` CRLF, 10 bytes, SHA-256 `08d51eeee5007b37d9007f51d9c11cde942bb5ddaaf7093316549095f33cbd72`; `csvNeutralised` 1; one `csv-neutralised` warning |
| V05 | V04 with column type `mixed` | `rejected`, `export.projection-required` |
| V06 | V05 with `options: { projections: ['flat-text'] }` | `degraded`; V04's bytes; losses `flat-text` 1; two warnings |
| V07 | V04 with `rows: []` and `options: { includeHeader: false }` | `completed`; 0 bytes, SHA-256 `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| V08 | V02 with `extra: true` | `rejected`, `export.invalid-request` |
| V09 | V02 with `version: 2` | `rejected`, `export.unsupported-version` |
| V10 | V02 with `format: 'docx'` | `rejected`, `export.unsupported-format` |
| V11 | V02 with `content: -0` | `rejected`, `export.invalid-model` |
| V12 | V02 with an already cancelled signal | `cancelled`, `export.cancelled` |
| V13 | V02 with `options: { layout: {} }` | `rejected`, `export.invalid-request` |
| V14 | V08 with `options: { outputMode: 'stream' }` | A stream: `pull` answers `null`, `terminal` `rejected` |
| V15 | V02 in stream mode, `close()` before pulling | `cancelled`, `export.cancelled` |
| V16 | V02 in stream mode, drained | Chunks concatenate to V02's bytes; `terminal` `completed` |
| V17 | A package with one entry named `manifest.json` | `rejected`, `export.invalid-model` |

## 17. Acceptance

An implementation conforms when the following are demonstrated through the package root alone, on the Node.js version in its `toolchain.json`. Readers and validators must be independent of the writer; a file opening, or a backend reporting success, is not enough.

1. Every export, type, default, limit, vector, code and precedence rule; an independent consumer installs from this document with only Rich Text.
2. Every pair of §5.1 in byte and stream modes, empty and representative, with each profile validated independently and unadvertised profiles refused.
3. Every Rich Text construct and profile; page sizes, orientations, margins, scripts, mixed direction, long runs, repeated headers, tall rows and overflow.
4. Every approval and refusal of §5.3; workbook names, values, dates, errors and formula subset; delimited, JSON and XML round trips; slide layouts, charts, raster settings; package names, manifest and failed child.
5. Hostile input: cycles, accessors, forged trees, unsafe fonts and images, archive expansion, injection, traversal, metadata leakage and unsafe backend output, refused before the first chunk.
6. Mutation after invocation, concurrent calls with equal identifiers and different bytes, cancellation at every stage, every stream misuse and single settlement.
7. Every limit at and beyond its boundary. Over 30 warmed runs per pair, p95 ≤5 s for: a 10 000 character document with two 1 MiB images; two sheets of 500 cells with a chart; ten slides with a chart and two 1 MiB images; 1 000 × 10 values; 10 000 structured scalars; ten shapes and a 1 MiB image per page; five small package entries. Four concurrent calls stay within 1 GiB incremental peak.
8. Dependency and font licences permit commercial use; no network or optional service is needed.

Integrated acceptance additionally requires, for each selected consumer, real source authorisation and redaction before the call, rechecks before release, and accessible presentation of losses, progress and failures.

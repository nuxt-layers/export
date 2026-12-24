
# Export — document, workbook and visual generation facet

**Status:** target public contract facet version 1 for Publisher's exact-revision generation and Content Editor's presentation. Not a completed Export library, accepted implementation or release. Authoritative design: [Export stateless library record](https://github.com/nuxt-layers/architecture/blob/master/docs/libraries/export/stateless-library-record.md). Other required conversion pairs in the design remain required of the eventual Export library; this facet specifies the relevant overloads without making claims of full artefact readiness. No new business dependency, storage, HTTP API, authentication, persistent jobs or user interface. Publisher is the source owner, authorises inputs and releases files. Content Editor requests owner exports only, never supplies arbitrary protected bytes or calls an internal renderer.

Target root exports `discoverFiles` and `generateFile` for the `discover-files` and `generate-file` contracts; `ExportEditorial` types below. Use exact compatible revision once implemented. Legacy discover-formats and render-document compatibility remains unchanged; no replacement of an existing entry point or change to its semantics. Public generation input is a transient semantic projection, not Publisher's canonical editing format.

```ts
import type { RichTextTreeExchange } from '@nuxt-layers/rich-text'
export namespace ExportEditorial {
  export type Token = string
  export type Colour = string
  export type ProjectionCode = 'flat-text'|'format-styling'|'image-alt'|'inert-link'|'formula-values'|'sheet-rename'|
    'number-as-text'|'error-as-text'|'notes-omitted'|'visual-raster'|'jpeg-loss'|'link-omitted'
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
  export interface Box { x: number; y: number; width: number; height: number }
  export interface Shape { kind: 'rectangle'|'ellipse'|'line'|'path'; fill?: Colour; stroke?: Colour;
    strokeWidth?: number; points?: readonly { x: number; y: number }[]; closed?: boolean; label?: string }
  export type ResourceKey = { kind: 'asset-image'; id: string } | { kind: 'asset-link'; id: string } | { kind: 'document-link'; id: string }
    | { kind: 'site-link'; destination: string } | { kind: 'font'; family: Token; style: 'normal'|'italic'|'bold'|'bold-italic' }
  export type Element = { id: Token; box: Box; rotation?: number; style?: Style; description?: string } &
    ({ kind: 'text'; text: RichTextTreeExchange } | { kind: 'image'; image: { asset: Extract<ResourceKey,{kind:'asset-image'}>; alt: string } }
     | { kind: 'chart'; chart: Chart } | { kind: 'table'; table: Dataset } | { kind: 'shape'; shape: Shape })
  export interface Visual { version: 1; title: string; description: string;
    pages: readonly { id: Token; width: number; height: number; background?: Colour; elements: readonly Element[] }[] }
  export type FilePair =
    | { input: { kind: 'document'; content: RichTextTreeExchange }; format: 'pdf'|'docx'|'odt'|'rtf'|'html'|'txt'|'markdown'; profile?: 'standard'|'pdf-a-4'|'pdf-ua-2' }
    | { input: { kind: 'workbook'; content: Workbook }; format: 'xlsx'|'ods'; profile?: 'standard' }
    | { input: { kind: 'visual'; content: Visual }; format: 'pdf'|'svg'|'png'|'jpeg'; profile?: 'standard' }
  export type Format = FilePair['format']
  export interface FileOptions { locale?: string; direction?: 'auto'|'ltr'|'rtl'; fallbackLocale?: string;
    layout?: { pageSize?: 'A4'|'A3'|'Letter'; orientation?: 'portrait'|'landscape'; margins?: { top: number; right: number; bottom: number; left: number } };
    typography?: { family?: Token; style?: 'normal'|'italic'|'bold'|'bold-italic'; bodySize?: number };
    featurePolicy?: 'strict' | { kind: 'degraded'; allowedSubstitutions: readonly ('image-alt'|'inert-link'|'font-substitute')[] };
    outputMode?: 'bytes'|'stream'; attribution?: { sourceReference?: Token; sourceRevision?: Token; title?: string; language?: string };
    projections?: readonly ProjectionCode[]; formulaMode?: 'values'|'formulas'; dateMode?: 'iso-text'|'native';
    raster?: { dpi?: number; jpegQuality?: number; background?: Colour } }
  export interface Limits { maxReferences?: number; maxResourceBytes?: number; maxEncodedResourceBytes?: number; maxImagePixels?: number;
    maxDecodedResourceBytes?: number; maxPdfPages?: number; maxOutputBytes?: number; maxExpandedOutputBytes?: number;
    maxDiagnostics?: number; maxElapsedMs?: number; maxMemoryBytes?: number; maxWork?: number }
  export interface Cancellation { readonly cancelled: boolean; subscribe(handler: () => void): () => void }
  export type AvailableResource = { key: ResourceKey; mediaType: string; bytes: Uint8Array } | { key: ResourceKey; destination: string }
  export interface ResolutionRequest { version: 1; key: ResourceKey; limits: Limits; cancellation: Cancellation }
  export type ResolutionResult = { version: 1; key: ResourceKey } &
    ({ status: 'available'; resource: AvailableResource } | { status: 'missing'|'blocked'|'failed'|'timed_out'|'uncertain' })
  export interface Progress { version: 1; stage: 'validation'|'resolution'|'conversion'|'verification'; processed: number; total?: number }
  export interface Execution { limits?: Limits; cancellation?: Cancellation; progress?: (p: Progress) => void|Promise<void>; correlation?: Token }
  export type FileRequest = FilePair & { version: 1; options?: FileOptions; execution?: Execution;
    resources?: { supplied?: readonly AvailableResource[]; resolve?: (r: ResolutionRequest) => ResolutionResult|Promise<ResolutionResult> } }
  export type Loss = { projection: ProjectionCode; count: number }
  export interface FileMetadata { version: 1; inputKind: FilePair['input']['kind']; inputVersion: 1;
    sourceProfile?: string; format: Format; profile: string; rendererVersion: Token; backendId: Token; backendVersion: Token;
    locale: string; direction: 'ltr'|'rtl'; mediaType: string; extension: string; byteLength: number;
    digest: { algorithm: 'sha-256'; value: string }; sourceReference?: Token; sourceRevision?: Token;
    conformance: string; reproducibility: 'semantic'|'byte-identical'; accessibleDescription?: string;
    sheetNames?: readonly { old: string; new: string }[]; losses: readonly Loss[]; csvNeutralised?: number }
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
  export interface FormatEntry { inputKind: string; supportedInputVersions: readonly number[]; format: string; profile: string;
    mime: string; extension: string; runtimes: readonly string[]; options: FileOptions; outputModes: readonly ('bytes'|'stream')[];
    projections: readonly ProjectionCode[]; effectiveLimits: Limits; availability: 'available'|'unavailable'; reason?: string;
    limitations: readonly string[]; resources: readonly string[]; fonts: readonly string[]; scripts: readonly string[];
    accessibility: readonly string[]; conformance: readonly string[]; progress: boolean; digest: boolean; reproducibility: 'semantic'|'byte-identical' }
  export type FileDiscoveryResult = { version: 1; ok: true; catalogue: { version: 1; rendererVersion: Token;
    selectedBackendId: Token; backendVersion: Token; entries: readonly FormatEntry[] } }
    | { version: 1; ok: false; failure: FailureFact }
}
export declare function discoverFiles(input?: { version?: 1; cancellation?: ExportEditorial.Cancellation }): Promise<ExportEditorial.FileDiscoveryResult>
export declare function generateFile(input: ExportEditorial.FileRequest): Promise<ExportEditorial.ByteResult | ExportEditorial.FileStream>
```

FilePair is only the overload scope of this facet; additional pairs and trusted compatible backend selection in the approved full contract may be added compatibly. Defaults: version 1, standard profile, bytes, en-GB, auto direction, A4 portrait, 20mm margins, 11pt body, strict feature policy, no approved projections, values formula mode, ISO text date mode. PDF/A-4 and PDF/UA-2 only document pdf. Reject nonapplicable options, unknown fields/versions, cyclic or executable data, getters, nonfinite or negative-zero generation values. Valid Unicode scalar sequences; source text ≤10,000 code units, titles/labels ≤512. Token syntax ASCII alphanumeric first, then letters/digits/dot/underscore/colon/hyphen, total 1–96 characters. Colours uppercase #RRGGBB/#RRGGBBAA. Workbook 1–20 sheets, 1–10,000 rows, 1–256 columns, unique stable IDs, sparse cells refer to existing coordinates; ≤1,024 formula nodes, depth 32 and 10,000 referenced cells. Visual pages 25–1,000 mm, one page for SVG/PNG/JPEG, 1–100 pages otherwise; positioned elements within canvas, description required and shape geometry only. Strict aggregate budgets below. Source supplies exact calculated values, not browser-derived guesses.

**Workbook.** Map source sheet/row/column IDs to output positions once. Sheet names unique case-insensitively and portable within 31 Unicode code points; exclude colon, slash, backslash, question mark, asterisk, brackets and leading/trailing apostrophe. With explicit sheet-rename approval replace forbidden characters with underscore, truncate and append a unique numeric suffix within limit; return ordered old/new mapping to trusted caller, never logs. Blank stays blank; text stays text, including formula-like prefixes; numbers retain source precision within verified target precision; values beyond exact native round-trip precision (including Excel's effective 15 significant decimal digits) require number-as-text approval and canonical exact text. Exact arbitrary decimals likewise require that approval, reporting loss of numeric editability. Date/datetime default to ISO text; native dates only on explicit selection and lossless representation (Gregorian 1904-01-01 to 9999-12-31, datetime UTC meaning labelled explicitly). No locale coercion, automatic rounding or aggregation. Preserve declared cell styles, dimensions, freeze counts and charts.

Formula mode values (default) writes exact source-calculated value/error; if formulas exist require formula-values approval. Formulas mode maps only the typed AST in §3.1 to escaped local same-workbook addresses with copy flags and explicit grouping. Baseline compatible subset: finite numeric literals, reference to existing numeric literal or compatible numeric formula, unary plus/minus, addition/subtraction/multiplication/division with finite successful numeric calculated value and no zero division in the source-approved evaluation, SUM/MIN/MAX of one or more nonempty numeric-only range arguments. Reject cyclic/missing refs, error results, implicit conversions, unverified semantics or other constructs; with formula-values approval use exact supplied value instead. Native formula strings, external references, macros, volatile functions, network, DDE and custom functions prohibited. Preserve error as native error where exact or approved textual token. Do not evaluate formulas or certify future recalculation: verify structurally, compare supplied cached values where supported and demonstrate independent-reader equivalence of the supported subset. Source owner owns validation and calculation.

**Delimited and structured data.** Preserve order and declared column types, blanks and text; CSV/TSV alone cannot recover typed absence, units or provenance. Require flat-text approval for those losses; source retains companion metadata or uses JSON/XML. Encode blank as empty field, boolean as true/false, number as shortest round-trip decimal, decimal/date/datetime as canonical value, error as its explicit token, text verbatim except required neutralisation. Quote delimiters, quotes and CR/LF; double embedded quotes. Text/header beginning with =, +, -, @, control whitespace, or leading whitespace followed by a formula trigger receives protective apostrophe, with count returned. Numeric negatives remain numeric text. This mandatory transformation is never disabled. JSON uses deterministic Unicode code-point key order, arrays retain order, rejects duplicates/non-finite values. Negative zero is not a valid generation value; the source supplies zero where its semantics allow that. XML uses fixed typed vocabulary and rejects forbidden characters. No silent transformation of source facts.

**Slides and visuals.** Preserve ordered visible elements and explicit geometry. Automatic title-body/two-column layouts use title band 15% height, 5% margins, remaining content area, equal columns and 4% gutter; no overflow or unintended overlap. Positioned objects retain deliberate z-order; rotate about the box centre and verify rotated bounds. Default slide size 338.67 × 190.5 mm (16:9); 254 × 190.5 mm (4:3) or custom 25–1,000 mm per dimension. Charts use supplied categories, values, units and series only; bar/column, line and pie, native in editable outputs, drawn in fixed/visual outputs. Missing value is gap, never zero; pie nonnegative with positive total, one series, no gaps. Bar/column axis includes zero; line covers all values; labels/legend and accessible data alternative required; no colour-only meaning. Renderer owns technical geometry/ticks, not business calculations. Raster 96 dpi default, selectable 72–300; PNG transparency, JPEG white default or explicit opaque background and quality integer 1–100 (90 default). Require visual-raster and, for JPEG, jpeg-loss approval; return accessible description separately. Visual SVG/PNG/JPEG never activate links; preserve labels with approved link-omitted. No user-supplied markup.



**Bounds and isolation.** Apply applicable source and model bounds as well as the following upper ceilings. Per-call limits may only tighten them. Reject before allocation where possible; account for decoding, decompression, fonts, repeated references, expansion, layout, verification and output. Bound individual and aggregate work and do not retain a shared content cache or global queue.

| Resource | Ceiling |
|---|---|
| Input models (aggregate including all package children) | 100,000 visited nodes/entries, 1,000,000 aggregate UTF-16 code units, depth 64, canonical stricter limits apply |
| Resources | 256 distinct references, 8 MiB encoded per resource, 32 MiB aggregate encoded, 16 megapixels per image, 64 MiB aggregate decoded resource bytes |
| Document/output | 500 fixed PDF pages; DOCX has no promised page count; 64 MiB emitted bytes and 64 MiB expanded package contents; 2,048 aggregated diagnostic entries |
| Work | 30 s elapsed from invocation to terminal result including resolution, backend, verification, observer and stream consumption; 256 MiB incremental peak memory; 10,000,000 logical work units (visited/produced entries, decoded bytes in 1 KiB blocks, layout and verification actions; repeated work counts again); cooperative or isolated interruption so non-responsive work cannot block indefinitely |

Independent calls cannot share mutable content, options or resource results; immutable bundled definitions may be shared. Each call is confined to one caller-authorised data and resource context, regardless of account, membership, organisation or tenant. The same opaque asset identifier in two contexts never implies the same resource. Do not combine inputs or reuse resolver results across calls, even for the same caller. Public data receives the same safety checks. An explicitly authorised cross-scope document is assembled and redacted by its source owner before invocation; it creates no standing access or inheritance. Tenant and installation settings, including lower limits, are resolved by the caller and passed as immutable options; there is no shared mutable renderer configuration or context switch. Caller controls aggregate concurrency/admission; a selected backend must support bounded interruption and isolation or be unavailable. There are no durable records, persistence, migrations, transactions, recovery process, outbox, stored queries or reusable search/discovery index. Format discovery is a query of immutable technical capabilities, not domain discovery (CDC-07, CDC-38).




Resources only approved caller-provided bytes/references, matching key and kind. No network or implicit filesystem, executable SVG, active markup, hidden content or external workbook links. Verify actual emitted media, length, accessible structure/semantic equivalence, mandatory digest and permitted losses. Stream chunks ≤1 MiB, ordered single pull, null means end; terminal success only after end observed, all bytes privately staged and verified; no valid output on cancellation, failed verification, uncertainty or timeout. Caller checks digest and reauthorises exact revision before release. No source query, mutation or durable job. Generation result is not publication eligibility. Caller retains its source ownership and context, selects compatible output and approved loss; no retries or fallback unless caller reauthorises.
### Errors and warnings

Export owns an immutable schema-1 [Error Normalisation](../error-normalisation/stateless-library-record.md#information-model) catalogue, source export, revision 2 (preserve revision-1 definitions and stable codes). Each row defines inputCode equal to stable code and messageKey; severity error unless stated. Category and retry are canonical catalogue fields; outcome is an occurrence fact. Callers normalise and sanitise via the designated public contract. Generic projection is code/category unclassified, messageKey error.unclassified, retry unknown; preserve source-attested outcome separately. Default public disclosure is generic; explicit approval permits mapped fields, independent diagnostic approval permits correlation. No raw exceptions, content, resource identifiers or provider details. Error message parameters, fields and correction keys absent initially.

| Code | Meaning / category | Outcome and retry |
|---|---|---|
| `export.invalid-request` | Malformed request, option, signal or conflicting keys / invalid | rejected; no |
| `export.invalid-model` | Invalid generation model, reference or shape / invalid | rejected; no |
| `export.projection-required` | Requested conversion requires unapproved loss / invalid | rejected, or failed if detected during verification; no |
| `export.invalid-tree` | Canonical validator refuses tree / invalid | rejected; no |
| `export.unsupported-version` | Well-formed unsupported contract/tree version / invalid | rejected; no |
| `export.unsupported-format` | Format unsupported / invalid | rejected; no |
| `export.unsupported-profile` | Unsupported profile, locale, layout or mode / invalid | rejected; no |
| `export.unsupported-feature` | Required construct or glyph cannot be represented / invalid | rejected in preflight, otherwise failed; no |
| `export.resource-missing` | Required resource missing / not_found | rejected; conditional |
| `export.resource-blocked` | Resolution refused / forbidden | rejected; no |
| `export.resource-invalid` | Unsafe, malformed or mismatched resource / invalid | rejected; no |
| `export.resource-unavailable` | Resolver failed or unavailable / unavailable | failed; conditional |
| `export.unsupported-resource` | Well-formed resource encoding unsupported / invalid | rejected; no |
| `export.backend-unavailable` | Selected compatible backend unavailable / unavailable | rejected in preflight, otherwise failed; conditional |
| `export.limit-exceeded` | Non-time resource/work/output budget exhausted / invalid | rejected in preflight, otherwise failed; no |
| `export.layout-overflow` | Required content cannot fit without loss / invalid | failed; no |
| `export.cancelled` | Caller cancellation, deliberate stream close or backend-confirmed cancellation / conflict | cancelled; conditional; info |
| `export.timed-out` | Deadline or reported resolver/backend timeout / unavailable | timed_out; conditional |
| `export.uncertain` | Resolver/backend outcome explicitly uncertain / unavailable | uncertain; unknown |
| `export.render-failed` | Unexpected discovery, validation dependency or conversion fault / internal | failed; conditional |
| `export.output-invalid` | Malformed backend response or failed output verification / internal | failed; no |
| `export.stream-failed` | Unexpected stream interruption or protocol violation / unavailable | failed; conditional |
| `export.progress-failed` | Progress observer throws/rejects / internal | failed; conditional |

Stop at first terminal fault in stage order: request shape/types, contract/input version, canonical input validation, format/pair, profile/options and projection approval, non-time limits, backend availability, resource resolution, conversion/layout, verification, stream completion. Within resolution check supplied list structure first, then resources in first tree occurrence order followed by selected fonts. Unsafe/malformed bytes take precedence over unsupported encoding; unsupported format differs from unavailable backend. Map resolver/backend timeout or uncertain outcome to the corresponding Export code, backend unavailable to backend-unavailable, backend failed to render-failed and backend cancelled to cancelled; malformed response as above; unexpected exceptions render-failed unless a more specific callable mapping applies. Caller cancellation or elapsed deadline observed before completion overrides contemporaneous faults (caller cancellation first when both observed together). Settled terminal result never changes. No automatic retry; retry advice cannot establish permission, rollback or safety.

Warnings are separate from the error catalogue. Message keys equal warning codes; severity warning; optional parameters substitution (approved FeaturePolicy token) and count (positive safe integer), validated together and independently approved for disclosure. The two generation warnings use the projection/count definitions in §3.1; no other parameters.

| Warning code | Permitted condition |
|---|---|
| `export.warning.resource-omitted` | Missing/blocked image replaced by original alt text under image-alt approval. |
| `export.warning.link-inert` | Missing/blocked destination replaced by visible label under inert-link approval. |
| `export.warning.feature-degraded` | Supplementary diagnostic for an explicitly approved substitution; include exact substitution token; never independent authority to omit content. |
| `export.warning.projection-applied` | Approved ProjectionCode applied; projection and count mandatory. |
| `export.warning.csv-neutralised` | Mandatory formula-neutralisation of text/header; count mandatory. |
| `export.warning.font-substituted` | Missing/explicitly blocked selected font replaced by approved licensed full-coverage font under font-substitute approval. |

Aggregate identical warnings, preserve catalogue order and count occurrences. Every substitution, approved projection or mandatory CSV neutralisation yields degraded; strict cannot return unapproved substitutions or projections. Diagnostic overflow fails limit-exceeded instead of suppressing required warnings. Failure may return safe diagnostics, never usable bytes.

**Not Applicable —** HTTP endpoints, external protocol serving, domain events, messaging and durable asynchronous acceptance: direct library calls only. The host owns downloads, RFC 6266 disposition, error transport mappings, evidence, delivery receipts, reconciliation and any file-import workflow. Export provides file generation and format exchange only.



Contract doubles reproduce supplied semantic input and permissions of the caller separately from Export (Export grants no access), availability, strict bounds, loss handling, terminal verification and cancellation. No fabricated verified bytes; tests and actual implementation acceptance remain future work.

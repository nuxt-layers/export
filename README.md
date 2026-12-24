# Export

Export turns approved content into safe, verified files: documents, workbooks, slide presentations, data files, images and ZIP packages. It runs in process on a server, stores nothing and never decides who may see the content.

This repository contains the target contract and declarations only, without implementation or release.

Development is AI-driven and follows the development protocol named in [RESOURCES.md](RESOURCES.md).

## Capabilities

| Input | Formats |
|---|---|
| Rich-text document | PDF (including PDF/A-4 and PDF/UA-2), DOCX, ODT, RTF, HTML, plain text, Markdown |
| Workbook | XLSX, ODS |
| Presentation | PPTX, ODP, PDF |
| Dataset | CSV, TSV, JSON, XML |
| Structured value | JSON, XML |
| Visual pages | PDF, SVG, PNG, JPEG |
| Package | ZIP |

Export does not import or convert existing files, calculate, query sources, run export jobs or provide screens. Any loss a format causes needs explicit approval.

## Integration

There is no package to install yet. The [contract](CONTRACT.md) gives the future package name, installation, operations, types, limits, errors and the rules for a test double, so consumers can develop now.

The library will need Node.js and Rich Text as its one peer dependency. It needs no database, queue, object store, network or framework. The calling application authorises and redacts content before the call, and stores and delivers the result.

## Repository documents

- [Contract](CONTRACT.md) — public integration surface and acceptance requirements.
- [Capability declaration](capability.json), [infrastructure requirements](infrastructure-requirements.json) and [toolchain](toolchain.json).
- [Resources](RESOURCES.md) — governing architecture, design, providers and standards.
- [Contributing](CONTRIBUTING.md) and [agent instructions](AGENTS.md).
- [Changelog](CHANGELOG.md).

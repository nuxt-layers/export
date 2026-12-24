# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Export design | Approved responsibility, behaviour and limits (EXP-01–09) | [stateless-library-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/libraries/export/stateless-library-record.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| ADR-0001 | Capability Repositories and Thin Composition Shells | [ADR-0001-capability-repositories-and-composition-shells.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0001-capability-repositories-and-composition-shells.md) |
| ADR-0008 | Continuous Development and Layer Integration | [ADR-0008-independent-layer-delivery.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0008-independent-layer-delivery.md) |
| ADR-0010 | Documentation Style | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Content, Rich Text, Help and Internationalisation | [ADR-0011-content-rich-text-help-and-internationalisation.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Trivial Composition | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Development Toolchain Baseline | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0016 | Controlled Layer Specialisation and Composition | [ADR-0016-controlled-layer-specialisation-and-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0016-controlled-layer-specialisation-and-composition.md) |
| ADR-0017 | Tenant Hierarchy and Accountable Digital Control | [ADR-0017-tenant-hierarchy-and-accountable-digital-control.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0017-tenant-hierarchy-and-accountable-digital-control.md) |
| ADR-0018 | Policy Authority, Governance and Commercial Entitlements | [ADR-0018-policy-governance-and-commercial-entitlements.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0018-policy-governance-and-commercial-entitlements.md) |
| ADR-0019 | Framework-independent software architecture | [ADR-0019-framework-independent-software-architecture.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) |
| ADR-0020 | Cryptographic agility and long-term security | [ADR-0020-cryptographic-agility-and-long-term-security.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0020-cryptographic-agility-and-long-term-security.md) |
| ADR-0022 | Cohesive domain architecture and shared information | [ADR-0022-cohesive-domain-architecture-and-shared-information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) |
| Engineering standard | Mandatory requirements | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| TypeScript Package standard | Mandatory requirements | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/typescript-package-standard.md) |
| Security standard | Mandatory requirements | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| Privacy standard | Mandatory requirements | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Presentation standard | Requirements for presenting owners | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| Information architecture | Canonical public contracts | [information.md](https://github.com/nuxt-layers/architecture/blob/master/docs/architecture/information.md) |

## Related contracts

| Entry | Role | Verified reference |
|---|---|---|
| Rich Text contract | Normative: tree format, validation and reading | [CONTRACT.md](https://github.com/nuxt-layers/rich-text/blob/master/CONTRACT.md) |
| Error Normalisation contract | Normative: catalogue shape, categories and outcomes | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Publisher contract | Informative: consumer port | [CONTRACT.md](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md) |
| Reporting contract | Informative: consumer port | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| Content Editor contract | Informative: owner-mediated consumer | [CONTRACT.md](https://github.com/nuxt-layers/content-editor/blob/master/CONTRACT.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## External standards

Editions and links as identified in the architecture resource register. Obtain the normative texts, applicable parts and errata before conformance work.

| Entry | Role | Reference |
|---|---|---|
| ISO 32000-2:2020 | Normative: PDF | [ISO 32000-2:2020](https://www.iso.org/standard/75839.html) |
| ISO 19005-4:2020 | Normative: PDF/A-4 | [ISO 19005-4:2020](https://www.iso.org/standard/71832.html) |
| ISO 14289-2:2024 | Normative: PDF/UA-2 | [ISO 14289-2:2024](https://www.iso.org/standard/82278.html) |
| ECMA-376 Office Open XML | Normative: DOCX, XLSX, PPTX | [ECMA-376 Office Open XML](https://ecma-international.org/publications-and-standards/standards/ecma-376/) |
| OpenDocument 1.4 | Normative: ODT, ODS, ODP | [OpenDocument 1.4](https://docs.oasis-open.org/office/OpenDocument/v1.4/os/part1-introduction/OpenDocument-v1.4-os-part1-introduction.html) |
| Microsoft RTF 1.9.1 | Normative: RTF | [Microsoft RTF 1.9.1](https://learn.microsoft.com/en-us/openspecs/exchange_server_protocols/ms-oxrtfex/3402a589-2578-4a15-99ce-04a91545f327) |
| WHATWG HTML | Normative: HTML | [WHATWG HTML](https://github.com/whatwg/html/blob/0162cee0c42a82267354d38fbc6a2503ee295b77/source) |
| RFC 4180 | Normative: CSV | [RFC 4180](https://www.rfc-editor.org/rfc/rfc4180.html) |
| RFC 8259 | Normative: JSON | [RFC 8259](https://www.rfc-editor.org/info/rfc8259/) |
| RFC 3629 | Normative: UTF-8 | [RFC 3629](https://www.rfc-editor.org/info/rfc3629/) |
| XML 1.0 Fifth Edition | Normative: XML | [XML 1.0 Fifth Edition](https://www.w3.org/TR/2008/REC-xml-20081126/) |
| SVG 1.1 Second Edition | Normative: SVG | [SVG 1.1 Second Edition](https://www.w3.org/TR/2011/REC-SVG11-20110816/) |
| PNG Third Edition | Normative: PNG | [PNG Third Edition](https://www.w3.org/TR/2025/REC-png-3-20250624/) |
| ISO/IEC 10918-1:1994 | Normative: JPEG | [ISO/IEC 10918-1:1994](https://www.iso.org/standard/18902.html) |
| ISO/IEC 21320-1:2015 | Normative: ZIP | [ISO/IEC 21320-1:2015](https://www.iso.org/standard/60101.html) |
| RFC 5646 | Normative: language tags | [RFC 5646](https://www.rfc-editor.org/info/rfc5646/) |
| WCAG 2.2 | Normative: accessibility of presenting screens | [WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) |
| OWASP ASVS 5.0.0 | Normative: security baseline | [OWASP ASVS 5.0.0](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/OWASP_Application_Security_Verification_Standard_5.0.0_en.pdf) |

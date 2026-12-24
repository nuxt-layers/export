# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

Export is a framework-independent, stateless TypeScript library that generates and verifies files from authorised semantic inputs. It owns conversion, format discovery, option and model validation, rendering, serialisation, packaging, output verification and its error and warning codes. It does not own source content, calculation, redaction, access, import, storage, jobs, delivery, evidence or user interfaces. [CONTRACT.md](CONTRACT.md) and the approved design are the canonical records; where they disagree, stop and reconcile them at their source.

- One public entry point, the package root. No Nuxt, Vue, Nitro, HTTP surface, database, queue, network access, remote renderer or settings.
- No state between calls and no infrastructure requirement. Rich Text is a peer dependency and the only validator of trees; Error Normalisation is a type-level contract only.
- Never emit unverified or partial output, never widen an approved loss and never embed source identity.
- Keep published names, signatures and codes compatible (contract §15). A new requirement starts in the design, then the contract.
- Rendering libraries are private dependencies with licences that permit commercial use. Choose them under EXP-07; no choice may change the public contract.

Before implementation, derive the assertion matrix and verification specification from the contract (§16, §17) and the development protocol. Run toolchain sync, with authorisation, when the package manifest is first created.

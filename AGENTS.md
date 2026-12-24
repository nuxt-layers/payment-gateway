# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

**Purpose.** Payment Gateway executes and verifies external payments for a qualified legal merchant: collection, customer action, capture, void, cancellation, refund, stored methods and mandates, reconciliation, disputes and evidence. [CONTRACT.md](CONTRACT.md) and the approved design (*Approved Payment Gateway design* in [RESOURCES.md](RESOURCES.md)) are the canonical records; the code is built from them.

**Status.** Target contract only: no implementation, package or verification exists. State that wherever it matters and never present target behaviour as released.

**Boundaries.**

- Own connections, payments, commands, movements, provider evidence, methods, mandates, reconciliation and the optional screens. Own no commercial obligation, price, fiscal document, ledger, party, access grant, approval, policy rule or generic connector.
- Money movement needs verified source authority. Never infer it from a quote, order, invoice, subscription or caller assertion.
- Never accept, store or log card or bank credentials. Entry is provider-hosted.
- Never report success that was not verified, create a second charge to resolve uncertainty, or fail over between providers.
- Refuse an operation whose provider gap (§14) is open. Never work around it, and never ship a substitute or permissive default as a production provider.

**Implementation.** Public entry points are only those in CONTRACT.md §2. Keep server logic free of Nuxt so `./server` composes without it; keep the Nuxt layer and screens optional. The testing export loads only in test configuration.

**Contract obligations.** Change CONTRACT.md, `capability.json`, `infrastructure-requirements.json` and CHANGELOG.md in the same pull request as the behaviour. Preserve accepted exports, facet signatures, error meanings and limits; a breaking change needs a new contract version and a reviewed migration. Keep the facet headings and code in §12, which consumers cite.

**Verification.** Implement against §13 (vectors PGW-V01 to PGW-V15 and criteria PGW-C01 to PGW-C10), test first where practical, including denial, isolation, concurrency, uncertainty, unavailable-provider and limit cases, against real PostgreSQL. Screens need WCAG 2.2 AA evidence and owner visual approval.

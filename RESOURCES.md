# Resources

The external documents this repository relies on. Other documents name these entries instead of linking outside the repository (ADR-0010). *Normative* entries bind the implementation; *Informative* entries do not.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch; no revision or release is pinned.

| Entry | Governs | Verified reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Declaration schemas | Manifest, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| ADR-0010 | Documentation rules | [ADR-0010-documentation-style.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012-trivial-composition.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013-development-toolchain-baseline.md](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |

## Shared repository resources

| Entry | Provides | Verified reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Payment Gateway design

Normative.

| Entry | Governs | Verified reference |
|---|---|---|
| Approved Payment Gateway design | Scope, responsibilities and behaviour | [services-record.md](https://github.com/nuxt-layers/architecture/blob/master/docs/services/payment-gateway/services-record.md) |
| Artefact descriptor | Classification and relationships | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/services/payment-gateway/artefact.json) |
| Architecture, identity, security, privacy, presentation, engineering and composition standards | Platform requirements | [standards](https://github.com/nuxt-layers/architecture/tree/master/docs/standards) |

## Provider contracts

Normative for the interfaces consumed. A target contract is not an accepted implementation.

| Entry | Verified reference |
|---|---|
| IAM Integration | [CONTRACT.md](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md) |
| Party | [CONTRACT.md](https://github.com/nuxt-layers/party/blob/master/CONTRACT.md) |
| Verification | [CONTRACT.md](https://github.com/nuxt-layers/verification/blob/master/CONTRACT.md) |
| Configuration | [CONTRACT.md](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) |
| UUID Generator | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| Clock | [CONTRACT.md](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) |
| Error Normalisation | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| Audit | [CONTRACT.md](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) |
| Logging | [CONTRACT.md](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) |
| Legal Compliance | [CONTRACT.md](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) |
| Privacy | [CONTRACT.md](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) |
| Integrations | [CONTRACT.md](https://github.com/nuxt-layers/integrations/blob/master/CONTRACT.md) |
| Message Queue | [CONTRACT.md](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) |
| Scheduler | [CONTRACT.md](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) |
| Cryptographic | [CONTRACT.md](https://github.com/nuxt-layers/cryptographic/blob/master/CONTRACT.md) |
| Policy | [CONTRACT.md](https://github.com/nuxt-layers/policy/blob/master/CONTRACT.md) |
| Workflow | [CONTRACT.md](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md) |
| Theme Manager | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| UI | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |
| Help | [CONTRACT.md](https://github.com/nuxt-layers/help/blob/master/CONTRACT.md) |
| Reporting | [CONTRACT.md](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) |
| Localisation | [CONTRACT.md](https://github.com/nuxt-layers/localisation/blob/master/CONTRACT.md) |

## Consumer contracts

Informative; they show how consumers use this contract.

| Entry | Verified reference |
|---|---|
| Accounting | [CONTRACT.md](https://github.com/nuxt-layers/accounting/blob/master/CONTRACT.md) |
| Billing | [CONTRACT.md](https://github.com/nuxt-layers/billing/blob/master/CONTRACT.md) |
| Booking | [CONTRACT.md](https://github.com/nuxt-layers/booking/blob/master/CONTRACT.md) |
| Checkout | [CONTRACT.md](https://github.com/nuxt-layers/checkout/blob/master/CONTRACT.md) |
| Order | [CONTRACT.md](https://github.com/nuxt-layers/order/blob/master/CONTRACT.md) |
| Subscription | [CONTRACT.md](https://github.com/nuxt-layers/subscription/blob/master/CONTRACT.md) |

## External standards

Normative where CONTRACT.md relies on them.

| Entry | Used for | Verified reference |
|---|---|---|
| ISO 4217 | Currency codes and exponents | [ISO 4217:2015](https://www.iso.org/standard/64758.html) |
| RFC 9457 | HTTP error representation | [RFC 9457](https://www.rfc-editor.org/info/rfc9457/) |
| OWASP ASVS 5.0 | Security verification | [OWASP ASVS 5.0.0](https://raw.githubusercontent.com/OWASP/ASVS/v5.0.0/5.0/OWASP_Application_Security_Verification_Standard_5.0.0_en.pdf) |
| PCI DSS v4.0.1 | Payment account data scope | [PCI SSC document library](https://www.pcisecuritystandards.org/document_library/?class=pcidss&doc=pci_dss) |
| UK Payment Services Regulations 2017 | Payment services duties | [legislation.gov.uk](https://www.legislation.gov.uk/uksi/2017/752/contents) |
| Strong customer authentication | Customer authentication duties | [FCA guidance](https://www.fca.org.uk/firms/strong-customer-authentication) |
| UK GDPR guidance | Personal data duties | [ICO](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/) |
| WCAG 2.2 | Accessibility of screens | [W3C Recommendation](https://www.w3.org/TR/WCAG22/) |

Informative.

| Entry | Used for | Verified reference |
|---|---|---|
| EMV 3-D Secure | Card authentication background | [EMVCo](https://www.emvco.com/emv-technologies/3-d-secure/) |
| Payment tokenisation | Token background | [EMVCo](https://www.emvco.com/emv-technologies/payment-tokenisation/) |
| Stripe testing | Reference sandbox provider | [Stripe documentation](https://docs.stripe.com/testing) |
| Nuxt layers | Layer composition | [Nuxt documentation](https://nuxt.com/docs/4.x/getting-started/layers) |

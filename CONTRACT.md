# Payment Gateway public contract

**Summary:** Payment Gateway executes and verifies external payments for a qualified legal merchant: collection, customer action, capture, void, cancellation, refund, stored methods and mandates, reconciliation, disputes and evidence. It owns payment execution and its evidence, never the commercial obligation or its accounting. This document is the handover for consumers, implementers and test substitutes.

| Item | Declaration |
|---|---|
| Lifecycle | **Target contract.** No implementation, package release or verification exists; it is not an accepted operational dependency |
| Artefact | `payment-gateway`, technical service in the domain classification, with optional presentation |
| Package | `@nuxt-layers/payment-gateway`; package metadata target `0.0.0` |
| Contract | `PaymentGateway`, `1.0.0-target` (compatibility 1), including the Booking facet and Subscription facet v1 (§12) |
| Canonical records | Approved Payment Gateway conceptual design (entry in [Resources](RESOURCES.md)) and this document |
| Runtime | Node.js 26 LTS, server only for money and data. Nuxt 4 only for the optional layer |
| Infrastructure | Owner-scoped PostgreSQL, qualified UTC, protected secrets and keys; see [`infrastructure-requirements.json`](infrastructure-requirements.json) |

"Must", "refuses" and "never" bind a conforming implementation and a conforming substitute. Behaviour is mandatory unless marked optional or conditional. External documents named here are entries in [Resources](RESOURCES.md). §14 lists provider and consumer contracts that do not yet meet this one; an affected operation is **refused** until the gap closes.

## 1. Purpose and ownership

| Payment Gateway owns | Owned elsewhere |
|---|---|
| Provider connections and merchant eligibility for its own execution | Legal parties and representation (Party); independent findings (Verification) |
| Payments, commands, attempts, movements and provider evidence | Commercial obligation, price, tax, discount, FX, fulfilment, collection and refund entitlement (Order, Checkout, Billing, Pricing, Subscription) |
| Provider-hosted method and mandate references | Fiscal documents (Invoice); ledger, allocation, bank receipt (Accounting) |
| Payment-specific provider adapter meaning, reconciliation, exceptions, read-only disputes | Generic transport, connections, callback authentication (Integrations) |
| Its events, outbox, errors, settings, permissions and screens | Access decisions (IAM); procedures (Workflow); policy rules (Policy); evidence custody (Audit); transport and scheduling (Message Queue, Scheduler) |

Excluded: card or bank credential handling, raw card entry, direct acquirer or network integration, payouts, splits, escrow, custody, banking, dispute contest or evidence submission, autonomous subscription billing, import of payment records, and any anonymous or public payment search.

## 2. Install

```json
"@nuxt-layers/payment-gateway": "github:nuxt-layers/payment-gateway#master"
```

This is the intended installation once an accepted implementation exists.

| Entry point | Contains | Needs Nuxt |
|---|---|---|
| `@nuxt-layers/payment-gateway` | Optional Nuxt layer: HTTP routes, screens, components | Yes |
| `…/server` | `composePaymentGateway`, the typed service, facets, tasks, relay | No |
| `…/contracts` | Types, limits, permissions, settings, errors, events, policy definition | No |
| `…/client` | Typed HTTP client for browser and server consumers | No |
| `…/testing` | Contract substitute and conformance vectors; test configuration only | No |
| `…/migrations` | `migratePaymentGateway` | No |
| `…/help/*`, `…/i18n/*` | Native help topics and message catalogues; data only | No |

No other import path is public. One composition call; capability-specific host code stays within 50 lines.

```ts
import { composePaymentGateway } from '@nuxt-layers/payment-gateway/server'

const payments = await composePaymentGateway({
  database: { pool, runtimeRole },
  modes: ['collection', 'reversal', 'reconciliation'],
  ports: hostPorts,          // §4
  adapters: [providerAdapter]
})
```

```ts
export type Mode = 'collection' | 'reversal' | 'reconciliation' | 'methods' | 'recurring' | 'information' | 'presentation'
export interface PaymentGatewayOptions<C> {
  database: { pool: import('pg').Pool; runtimeRole: string }
  modes: readonly Mode[]
  ports: PaymentGatewayPorts<C>                         // §4
  adapters: readonly PaymentProviderAdapter[]           // §8; explicitly selected only
  http?: { basePath?: string }                          // default '/api/payment-gateway'
  presentation?: false | { basePath?: string; paths?: Partial<Record<ScreenName, string | false>> } // default '/payments'
}
export interface PaymentGateway<C> {
  service: PaymentService<C>                            // §5
  booking: BookingPaymentFacet                          // §12
  subscription: SubscriptionPaymentGatewayFacetV1.Service // §12
  integrationsDestination: ProviderEvidenceDestination  // §8.2
  tasks: readonly { name: string; every: number; run(context: C): Promise<Result<JobReceipt>> }[]   // every: seconds
  relay(context: C, input: { cursor?: string; limit: number }): Promise<Result<RelayReceipt>>
  resources: Resources                                  // permissions, settings, errors, events, routes, messages, help
  readiness(context: C): Promise<Result<Health>>
  shutdown(graceMs?: number): Promise<void>
}
export declare function composePaymentGateway<C>(options: PaymentGatewayOptions<C>): Promise<PaymentGateway<C>>
export declare class PaymentGatewayCompositionError extends Error { readonly code: ErrorCode }
export declare function migratePaymentGateway(input: { pool: import('pg').Pool; runtimeRole: string }): Promise<{ applied: readonly string[] }>
```

The Nuxt layer is configured through one call, exported by `…/server`, `composePaymentGatewayNuxt<C>(nitroApp: unknown, options: PaymentGatewayOptions<C>): Promise<PaymentGateway<C>>`, returning the same object. Composition is all or nothing and once per application instance; a second call with different options refuses. Start-up checks schema version, resources, secret, profile and adapter compatibility and the ports each mode needs, and throws `PaymentGatewayCompositionError` otherwise. There is no in-memory, simulated or permissive fallback. Migrations run under a separate owner migration identity, never at request time; the runtime identity has no schema ownership or row-security bypass. `shutdown` stops admission, releases fenced leases after their checkpoint, leaves in-flight dispatch `unknown` and drains the outbox within the grace period.

| Mode | Adds | Additionally requires |
|---|---|---|
| `collection` | Preview, request, customer action, capture | Source authority, adapters, secrets, Integrations, Scheduler, Message Queue |
| `reversal` | Void, cancel, refund | Reversal and refund authority |
| `reconciliation` | Read-back, jobs, exceptions, disputes, evidence | Adapters, Scheduler |
| `methods` | Hosted method setup, mandates | Adapter support, payer session |
| `recurring` | Mandate-backed collection | `methods`, `collection`, `payment-gateway.recurringEnabled` |
| `information` | Payment options and information hand-off | Adapter support, `informationHandoffEnabled`, Privacy disclosure constraint |
| `presentation` | Screens and components | Theme Manager, UI, HTTP |

Queries, connections, events, export and custodian operations are present in every composition. An operation belonging to an unselected mode is refused with `unsupported_operation`; historical reads, revocation and reconciliation of admitted work remain available.

## 3. Settings

Declared through Configuration with the prefix `payment-gateway.`. Precedence: installation security limits, then tenant (narrows only), then merchant connection (narrows only). Account and group preferences never widen eligibility. Gateway has no settings write operation. A missing or invalid mandatory value refuses the affected execution. Admitted commands pin the setting revision; a stricter current value holds an undispatched command.

| Setting | Type, default | Bounds and effect |
|---|---|---|
| `enabled`, `environment` | boolean `false`; `'sandbox'\|'live'`, `sandbox` | Live needs approved legal, PCI and provider profiles; a connection's environment is immutable |
| `allowedCurrencies`, `allowedMethods`, `allowedRails` | string sets, empty | Empty denies; must be within provider capability |
| `captureModes` | set of `manual\|automatic`, `manual` | Provider-compatible |
| `recurringEnabled` | boolean, `false` | Opt-in |
| `maxPaymentMinor`, `maxRefundMinor` | currency → minor-unit string, none | Required live; no unlimited default |
| `legalProfile`, `retentionProfile` | qualified reference, none | Required live; retention gives duration per class, start, hold and destruction rule |
| `actionTtlSeconds`, `authorityTtlSeconds` | integer, 900, 300 | 30–1800, 30–900; never beyond provider or authority expiry |
| `providerTimeoutSeconds` | integer, 10 | 1–30 |
| `maxConnectionConcurrency`, `maxInstallationConcurrency` | integer, 10, 100 | 1–50, 1–500; connection ≤ installation |
| `maxPendingPerConnection`, `reconcileIntervalSeconds` | integer, 10000, 60 | 100–50000, 30–300; at least 10% of the queue reserved for recovery |
| `retryInitialSeconds`, `retryMaxSeconds`, `unknownAlertSeconds` | integer, 30, 3600, 900 | 5–60, 60–3600, 60–900; provider deadlines tighten |
| `callbackMaxBytes`, `replayToleranceSeconds` | integer, 1048576, 300 | 1024–1048576, 30–300 |
| `presentationEnabled`, `httpEnabled` | boolean, `false` | Installation only |
| `informationHandoffEnabled`, `informationTtlSeconds` | boolean `false`; integer 900 | 60–1800; narrower scopes may only disable or shorten |
| `returnOrigins` | allowlist of `{id, origin, path}`, empty | Exact HTTPS origin and path, selected by `id`; sandbox loopback only in a qualified environment; no hand-off without a match |
| `reportWindowDays`, `exportLimit` | integer, 31, 10000 | 1–31, 1–10000 |

## 4. Host passes

The host supplies connections, identity, providers and policy through these Gateway-owned ports. Each port is the narrowest shape Gateway consumes; it is **not** a claim about a provider's export. The binding maps a provider's published contract to it without loss (§14). Required means required for every composition unless a mode is named. A failed, unknown or late port answer is never treated as favourable. No port has a default.

```ts
export type Id = string            // canonical lower-case UUID for Gateway-owned records
export type Instant = string       // UTC, ISO 8601, millisecond precision
export type Digest = string        // 'sha-256:' followed by 64 lower-case hex characters
export interface Ref { owner: string; type: string; id: string; revision?: string }
export interface Scope { installationId: string; tenantId: string; ownerGroupId: string }
export interface MerchantScope extends Scope { merchant: Ref; environment: 'sandbox' | 'live' }

export interface Caller {
  kind: 'person' | 'workload'; actor: Ref; scope: Scope
  payerSession?: { sessionId: string; payer?: Ref; sourceSession?: Ref }   // guest or account payer
  representedBy?: Ref
}
export type Decision =
  | { allowed: true; decision: Ref; validUntil: Instant }
  | { allowed: false; reason: 'forbidden' | 'assurance_required' | 'unavailable' }

export type Qualified<T> =
  | { status: 'qualified'; value: T; evidence: readonly Ref[]; observedAt: Instant; validUntil: Instant; revision: string }
  | { status: 'refused' | 'unknown' | 'unavailable'; code: string }

export interface PaymentGatewayPorts<C> {
  resolveCaller(context: C): Promise<Caller | null>
  resolveServiceCaller(facet: 'booking' | 'subscription', claimed: object): Promise<Caller | null>  // §12
  decide(caller: Caller, permission: Permission, resource: AccessResource): Promise<Decision>
  time: { now(): Promise<Qualified<Instant>> }
  settings: SettingsPort
  party: PartyPort
  verification?: VerificationPort
  authority: SourceAuthorityPort                       // modes 'collection', 'reversal'
  secrets: { resolve(handle: Ref): Promise<Qualified<{ use<T>(f: (secret: Uint8Array) => Promise<T>): Promise<T> }>> }
  keys: { protect(bytes: Uint8Array, context: Ref): Promise<Qualified<Uint8Array>>; recover(bytes: Uint8Array, context: Ref): Promise<Qualified<Uint8Array>>; digest(bytes: Uint8Array): Promise<Qualified<Digest>> }
  audit: { define(definitions: readonly EvidenceDefinition[]): Promise<Qualified<true>>; submit(assertion: EvidenceAssertion): Promise<Qualified<Ref>> }
  diagnostics: { emit(record: DiagnosticRecord): Promise<void> }
  legal: { qualify(input: ConstraintQuery): Promise<Qualified<Constraint>> }
  privacy: { qualify(input: ConstraintQuery): Promise<Qualified<Constraint>> }
  events: { handoff(event: PaymentEvent): Promise<Qualified<Ref>> }
  policy?: PolicyPort                                  // where governed constraints are not confirmed absent
  procedure?: ProcedurePort                            // where a binding procedure may apply
}

export interface SettingsPort {
  declare(declarations: readonly SettingDeclaration[]): Promise<Qualified<true>>
  effective(scope: Scope | MerchantScope, keys: readonly SettingKey[]): Promise<Qualified<SettingValues>>
}
export interface PartyPort {
  getParty(input: { scope: Scope; party: Ref; asOf: Instant }): Promise<Qualified<{ usable: boolean }>>
  checkRepresentation(input: { scope: Scope; represented: Ref; representative: Ref; action: RepresentationAction; resource: Ref
    money?: Money; asOf: Instant; qualification?: string }): Promise<Qualified<{ result: 'supported' | 'not-supported' | 'indeterminate'; outstanding: readonly Ref[] }>>
}
export type RepresentationAction = 'payment-gateway.connection.manage' | 'payment-gateway.collect' | 'payment-gateway.capture' | 'payment-gateway.reverse' | 'payment-gateway.refund'
export interface VerificationPort { qualify(input: { scope: Scope; subject: Ref; claim: string; purpose: string }): Promise<Qualified<{ satisfied: boolean }>> }
export interface ConstraintQuery { scope: Scope; subject: Ref; action: string; purpose: string; at: Instant }
export interface Constraint { result: 'permitted' | 'restricted' | 'not-applicable' | 'unknown'; holds: readonly Ref[]; retention: readonly Ref[]; restrictions: readonly Ref[] }
```

Every identity above comes from verified server context, never from a body value. `supported` with outstanding joint actors is insufficient; a representation is neither an access permission nor a payment mandate.

### 4.1 Source authority

The **initiating source** (Order, Checkout, Billing, Subscription or a separately qualified source) supplies authority through this port, bound by the host to that owner's evidence. It is the only proof that a collection or reversal is commercially authorised: a quote, order, invoice, credit note, subscription or caller assertion alone is never enough.

```ts
export interface SourceAuthorityPort {
  verify(input: { scope: MerchantScope; authority: Ref; action: AuthorityAction; payment?: Ref }): Promise<Qualified<SourceAuthority>>
}
export type AuthorityAction = 'collect' | 'capture' | 'void' | 'cancel' | 'refund'
export interface SourceAuthority {
  authority: Ref                      // unique per authorisation; keys the spend reservation
  source: { ref: Ref; digest?: Digest }   // exact source type, identity and revision
  actions: readonly AuthorityAction[]
  merchant: Ref; payer?: Ref; representative?: Ref
  money: Money                        // upper limit for this authority across all payments and commands
  captureMode?: 'automatic' | 'manual'    // required with 'collect'
  method?: MethodKind; connection?: Ref; mandate?: Ref
  commandKey?: string                 // when the source binds one command identity
  expiresAt: Instant
}
```

Gateway verifies the authority at admission and again immediately before dispatch: tenant, merchant, source revision, action, money, actor, expiry and revocation. It atomically reserves the amount against `authority`; the total across all payment identities never exceeds `money`. The reservation is released only after a definitive no-effect result or unused expiry; `pending` and `unknown` keep it. Changed terms need new authority and a new identity.

### 4.2 Policy and procedure

```ts
export interface PolicyPort {
  register(definition: ExecutionPolicyDefinition): Promise<Qualified<Ref>>
  evaluate(input: { scope: MerchantScope; definition: 'payment-gateway.execution'; facts: ExecutionFacts; operation: ProcedureBinding }):
    Promise<Qualified<{ outcome: 'proceed' | 'hold' | 'indeterminate'; procedures: readonly string[]; policyRevisions: readonly Ref[] } | { outcome: 'confirmed-absent' }>>
}
export interface ExecutionFacts {
  operation: 'requestPayment' | 'capture' | 'void' | 'cancel' | 'refund' | 'retry' | 'activateConnection' | 'suspendConnection' | 'retireConnection' | 'registerMandate' | 'revokeMandate' | 'detachMethod'
  environment: 'sandbox' | 'live'; merchant: Ref; source?: Ref; resource?: Ref; currency?: string
  amountMinor?: string; method?: MethodKind; captureMode?: 'automatic' | 'manual'; state?: PaymentState; certainty?: Certainty; eligibility?: ConnectionStatus
}
export interface ProcedureBinding { source: Ref; operationKey: string; requestId: Id; subject: Ref; digest: Digest; profile: string; participants: readonly Ref[] }
export interface ProcedurePort {
  outcome(input: { scope: MerchantScope; binding: ProcedureBinding; procedure: 'payment-gateway.execution-approval'; evidence?: Ref }):
    Promise<Qualified<{ disposition: 'approved' | 'rejected' | 'pending' | 'not-required' }>>
}
```

`payment-gateway.execution` is a versioned declarative definition of the facts above, exported by `…/contracts`; it carries no personal data, secrets, raw payloads or expressions. Outcomes combine by intersection across installation, tenant and merchant or resource bindings: `hold` dominates, narrower scopes only narrow, all required procedures apply, and conflicts or missing coverage hold. `proceed` means only no further policy prohibition, never permission or authority. A composition without `policy` is valid only where the host's qualified evidence confirms no governed constraint applies; unavailability is not absence. A required procedure needs a current `approved` outcome bound to the exact command: inputs digest, scope, actor, command identity, policy and route revision, expected revision and validity. Where a command carries no procedure reference, Gateway asks the port for the outcome bound to that command; without one it refuses `procedure_required`. Resubmitting the identical command with evidence creates no second intent. Reads, reconciliation and recording externally observed effects are never blocked by new policy.

## 5. Client and server functions

### 5.1 Common types

```ts
export type Revision = number                    // positive, increases by one per committed change
export type Outcome = 'accepted' | 'pending' | 'action_required' | 'confirmed' | 'rejected' | 'cancelled' | 'unknown'
export type Certainty = 'verified' | 'not_committed' | 'uncertain'
export interface Result<T> {
  outcome: Outcome; certainty: Certainty; asOf: Instant; correlationId: string
  resourceId?: Id; commandId?: Id; revision?: Revision; providerObservedAt?: Instant
  value?: T; error?: PublicError
}
export interface PublicError { schemaVersion: 1; code: ErrorCode; category: Category; messageKey: string; retry: 'no' | 'conditional' | 'unknown'; field?: string; correlation?: string }
export type Category = 'invalid' | 'unauthenticated' | 'forbidden' | 'not_found' | 'conflict' | 'throttled' | 'unavailable' | 'internal' | 'unclassified'
export interface Page<T> { items: readonly T[]; cursor?: string; asOf: Instant; coverage: 'complete' | 'partial' | 'unknown'; filterRevision: string }
export interface Money { amountMinor: string; currency: string; exponent: number }
export interface MoneyInput { amountMinor: string; currency: string }
export type MethodKind = string                  // provider-qualified token, for example 'card', 'wallet', 'bank-transfer'
```

`accepted` is durable local admission, **not** provider success. `confirmed` is verified. `rejected` with `not_committed` states that this attempt moved no money, nothing about other attempts. A query returns `confirmed`/`verified` for the local snapshot; provider certainty, coverage and observation time are separate fields of the value. Operations resolve a `Result`; they never reject a promise for a domain or dependency failure.

**Money.** ISO 4217 alphabetic currency with its approved exponent. `amountMinor` matches `[1-9][0-9]{0,17}`; `'0'` is valid only in totals. No floating point, exponent notation, rounding or coercion; provider limits also apply. All related movements share one currency. Fees, settlement currency and exchange rates are separately labelled evidence, never added to principal or converted. Original amount and terms are immutable.

**Identity, concurrency and idempotency.** `idempotencyKey` is 1–128 characters of `[A-Za-z0-9._:-]`, unique per tenant, merchant and operation. Gateway stores a canonical digest of every consequential input; transport correlation and deadline are excluded. An identical replay, after reauthorisation, returns the original command and its current qualified outcome; different content is `idempotency_conflict`. Every mutation of an existing resource requires `expectedRevision`; a mismatch is `stale_revision`, except an identical replay. Capacity limits are enforced with scoped transactional locks or conditional updates, so concurrent commands cannot exceed them. Idempotency tombstones live as long as duplicate risk or retention requires.

**Deadlines and uncertainty.** A caller deadline or HTTP disconnection never cancels admitted work. Provider calls have the configured timeout and are never made inside an open database transaction. Intent is durably recorded before dispatch. A crash, timeout or ambiguous reply after dispatch leaves the command `unknown` with its reservation; Gateway reconciles by the original identity, never sends a new charge, never fails over to another provider, and never resends after the provider's idempotency window unless definitive non-execution and duplicate safety are proved. After an ambiguous response a client reads by identity or repeats the identical key; it never mints a new key.

### 5.2 Service

```ts
export interface PaymentService<C> {
  listPaymentOptions(c: C, i: OptionsInput): Promise<Result<PaymentOptions>>
  previewPayment(c: C, i: PaymentTerms): Promise<Result<PaymentPreview>>
  requestPayment(c: C, i: PaymentRequest): Promise<Result<Payment>>
  getPayment(c: C, i: { id: Id }): Promise<Result<Payment | PayerPayment>>
  listPayments(c: C, i: PaymentQuery): Promise<Result<Page<Payment>>>
  getHistory(c: C, i: PageInput & { id: Id }): Promise<Result<Page<HistoryEntry>>>
  getMovementEvidence(c: C, i: PageInput & { id: Id }): Promise<Result<Page<Evidence>>>
  previewCommand(c: C, i: CommandPreviewInput): Promise<Result<CommandPreview>>
  capture(c: C, i: CommandInput): Promise<Result<Command>>
  void(c: C, i: ReversalInput): Promise<Result<Command>>
  cancel(c: C, i: ReversalInput): Promise<Result<Command>>
  refund(c: C, i: ReversalInput & { captureId?: Id }): Promise<Result<Command>>
  beginCustomerAction(c: C, i: Mutation & { id: Id; returnTarget?: string }): Promise<Result<HandoffAction>>
  completeCustomerReturn(c: C, i: ReturnInput): Promise<Result<PayerPayment>>
  getSummary(c: C, i: SummaryQuery): Promise<Result<Summary>>
  exportPayments(c: C, i: ExportInput): Promise<Result<ExportFile>>
  createConnection(c: C, i: ConnectionDraft & { idempotencyKey: string }): Promise<Result<Connection>>
  getConnection(c: C, i: { id: Id }): Promise<Result<Connection>>
  listConnections(c: C, i: PageInput & { status?: ConnectionStatus; currency?: string; method?: MethodKind; merchant?: Ref }): Promise<Result<Page<Connection>>>
  verifyConnection(c: C, i: Mutation & { id: Id; evidence: readonly Ref[] }): Promise<Result<Connection>>
  activateConnection(c: C, i: Mutation & Governed & { id: Id; evidence: readonly Ref[]; replacementFor?: Id; defaultFor?: readonly { currency: string; method: MethodKind }[] }): Promise<Result<Connection>>
  suspendConnection(c: C, i: Mutation & Governed & { id: Id; reason: string }): Promise<Result<Connection>>
  retireConnection(c: C, i: Mutation & Governed & { id: Id; reason: string }): Promise<Result<Connection>>
  requestMethodSetup(c: C, i: { payer: Ref; connectionId: Id; consent: Ref; returnTarget?: string; idempotencyKey: string }): Promise<Result<MethodSetup>>
  completeMethodReturn(c: C, i: ReturnInput): Promise<Result<Method>>
  listMethods(c: C, i: PageInput & { connectionId?: Id }): Promise<Result<Page<Method>>>
  detachMethod(c: C, i: Mutation & Governed & { id: Id }): Promise<Result<Method>>
  listMandates(c: C, i: PageInput & { payer?: Ref; status?: MandateStatus }): Promise<Result<Page<Mandate>>>
  getMandate(c: C, i: { id: Id }): Promise<Result<Mandate>>
  registerMandate(c: C, i: MandateRegistration): Promise<Result<Mandate>>
  revokeMandate(c: C, i: Mutation & Governed & { id: Id; reason: string }): Promise<Result<Mandate>>
  reconcile(c: C, i: ReconcileInput): Promise<Result<JobReceipt>>
  retry(c: C, i: RetryInput): Promise<Result<Command>>
  getJob(c: C, i: { id: Id }): Promise<Result<Job>>
  cancelJob(c: C, i: Mutation & { id: Id }): Promise<Result<Job>>
  listExceptions(c: C, i: PageInput & { connectionId?: Id; status?: ExceptionRecord['status']; kind?: ErrorCode; from?: Instant; to?: Instant }): Promise<Result<Page<ExceptionRecord>>>
  getException(c: C, i: { id: Id }): Promise<Result<ExceptionRecord>>
  acknowledgeException(c: C, i: Mutation & { id: Id; reason: string }): Promise<Result<ExceptionRecord>>
  listDisputes(c: C, i: PageInput & { merchant?: Ref; status?: Dispute['status']; deadlineFrom?: Instant; deadlineTo?: Instant }): Promise<Result<Page<Dispute>>>
  getDispute(c: C, i: { id: Id }): Promise<Result<Dispute>>
  getHealth(c: C, i: { connectionId?: Id }): Promise<Result<Health>>
  beginInformationHandoff(c: C, i: InformationRequest): Promise<Result<InformationSession>>
  completeInformationHandoff(c: C, i: ReturnInput): Promise<Result<InformationResult>>
  getInformationResult(c: C, i: { id: Id }): Promise<Result<InformationResult>>
  intakeProviderEvent(c: C, i: { connectionId: Id; body: Uint8Array; headers: Readonly<Record<string, string>> }): Promise<Result<IntakeReceipt>>
  dispatchDueWork(c: C, i: Occurrence): Promise<Result<JobReceipt>>
  relayEvents(c: C, i: { cursor?: string; limit: number }): Promise<Result<RelayReceipt>>
  exportSubjectData(c: C, i: CustodianInstruction): Promise<Result<CustodianReceipt>>
  applyHold(c: C, i: CustodianInstruction): Promise<Result<CustodianReceipt>>
  disposeSubjectData(c: C, i: CustodianInstruction): Promise<Result<CustodianReceipt>>
}
```

Merchant scope is resolved from `c`; `merchant` in an input only selects among merchants the caller is authorised for. Unknown fields, prototype keys, malformed identifiers, unsafe text, unsupported enumerations and over-limit values are refused `invalid_input`. Text is NFC plain text; reasons are 1–512 characters.

### 5.3 Models

```ts
export interface PageInput { cursor?: string; limit?: number }          // default 50, maximum 100
export interface Mutation { expectedRevision: Revision; idempotencyKey: string }

export type PaymentState = 'requested' | 'dispatch_pending' | 'action_required' | 'authorised' | 'partially_captured' | 'captured'
  | 'partially_refunded' | 'refunded' | 'voided' | 'cancelled' | 'expired' | 'declined' | 'reversed' | 'unknown'
export type CommandKind = 'request' | 'capture' | 'void' | 'cancel' | 'refund' | 'setup' | 'revoke' | 'detach'
export type CommandState = 'admitted' | 'dispatching' | 'pending' | 'customer_action' | 'unknown' | 'confirmed' | 'rejected' | 'cancelled'
export type ConnectionStatus = 'draft' | 'verified' | 'active' | 'suspended' | 'expired' | 'revoked' | 'retired'
export type MandateStatus = 'pending' | 'active' | 'rejected' | 'unknown' | 'suspended' | 'expired' | 'revoked'

export interface PaymentTerms {
  authority: Ref; merchant: Ref; payer?: Ref; money: MoneyInput
  method?: MethodKind; connectionId?: Id; captureMode: 'automatic' | 'manual'
}
export interface PaymentRequest extends PaymentTerms { idempotencyKey: string; mandateId?: Id; procedure?: Ref }
export interface PaymentPreview {
  merchantName: string; source: { ref: Ref; digest?: Digest }; money: Money
  choices: readonly { connectionId: Id; methods: readonly MethodKind[]; captureModes: readonly ('automatic' | 'manual')[] }[]
  requirements: readonly ('step_up' | 'procedure' | 'customer_action')[]; expiresAt: Instant; refusal?: ErrorCode
}
export interface Totals {
  authorised: Money; captured: Money; voided: Money; refunded: Money; reversed: Money; disputed: Money
  reservedCapture: Money; reservedRefund: Money; settled?: Money; fees?: Money     // settled and fees: provider-reported only
}
export interface Payment {
  view: 'full'; id: Id; revision: Revision; scope: MerchantScope; createdAt: Instant; updatedAt: Instant
  source: { ref: Ref; digest?: Digest }; authority: Ref; payer?: Ref
  money: Money; captureMode: 'automatic' | 'manual'; method?: MethodKind; mandateId?: Id; connectionId: Id
  state: PaymentState; certainty: Certainty; inconsistent: boolean; openDispute: boolean
  totals: Totals; actionRequired: boolean; authorisationExpiresAt?: Instant; providerObservedAt?: Instant
}
export interface PayerPayment {
  view: 'payer'; id: Id; revision: Revision; merchantName: string; money: Money; method?: MethodKind
  state: PaymentState; certainty: Certainty; actionRequired: boolean; actionExpiresAt?: Instant; providerObservedAt?: Instant
}
export interface PaymentQuery extends PageInput {
  merchant?: Ref; source?: { id?: string; type?: string; owner?: string }; id?: Id; operation?: CommandKind
  method?: MethodKind; state?: PaymentState; currency?: string; connectionId?: Id
  from?: Instant; to?: Instant; disputed?: boolean; unknown?: boolean
  sort?: 'createdAt' | 'updatedAt' | 'amount'; direction?: 'asc' | 'desc'   // 'amount' requires currency
}
export interface Command {
  id: Id; revision: Revision; kind: CommandKind; paymentId?: Id; resource: Ref; authority: Ref
  money?: Money; reason?: string; state: CommandState; attempts: number; admittedAt: Instant; updatedAt: Instant; error?: PublicError
}
export interface CommandInput extends Mutation { paymentId: Id; authority: Ref; money?: MoneyInput; procedure?: Ref }
export interface ReversalInput extends CommandInput { reason: string }
export interface Governed { procedure?: Ref }                        // approval evidence where policy requires it
export interface CommandPreviewInput { paymentId: Id; kind: 'capture' | 'void' | 'cancel' | 'refund'; money?: MoneyInput; expectedRevision: Revision; authority: Ref }
export interface CommandPreview {
  revision: Revision; kind: CommandPreviewInput['kind']; requested?: Money; remaining?: Money
  restrictions: readonly Ref[]; requirements: readonly ('step_up' | 'procedure')[]; expiresAt: Instant; refusal?: ErrorCode
}
export interface Evidence {
  id: Id; kind: 'authorisation' | 'capture' | 'refund' | 'void' | 'cancellation' | 'reversal' | 'fee' | 'settlement' | 'dispute' | 'decline' | 'mandate' | 'correction' | 'eligibility'
  resource: Ref; commandId?: Id; money?: Money; direction?: 'debit' | 'credit'
  state: 'confirmed' | 'pending' | 'conflicting' | 'superseded' | 'unknown'
  effectiveAt?: Instant; observedAt: Instant; provenance: 'response' | 'callback' | 'read-back' | 'external'
  supersedes?: Id; sourceRevision: Revision
}
export type HistoryEntry = { type: 'command'; command: Command; recordedAt: Instant } | { type: 'evidence'; evidence: Evidence; recordedAt: Instant }

export interface ReturnInput { id: Id; correlation: string; providerData: Readonly<Record<string, string>> }  // id: payment, method or information session; data untrusted; correlation single-use
export interface HandoffAction { kind: 'redirect' | 'challenge'; url: string; method: 'GET' | 'POST'; fields?: Readonly<Record<string, string>>; expiresAt: Instant }

export interface SummaryQuery {
  from: Instant; to: Instant; basis: 'utc' | 'effective'; merchant?: Ref; currency?: string; connectionId?: Id; method?: MethodKind
  groupBy: readonly ('currency' | 'merchant' | 'provider' | 'method' | 'day')[]   // 'currency' is always applied
}
export interface Summary {
  window: { from: Instant; to: Instant }; providerCutoff?: Instant; coverage: 'complete' | 'partial' | 'unknown'
  rows: readonly { keys: Readonly<Record<string, string>>; count: number; requested: Money; authorised: Money; captured: Money
    refunded: Money; reversed: Money; pending: Money; disputed: Money; fees?: Money; settled?: Money }[]
}
export interface ExportInput { selection: PaymentQuery & { from: Instant; to: Instant }; format: 'json' | 'csv'; idempotencyKey: string }
export interface ExportFile {
  mediaType: 'application/json' | 'text/csv'; fileName: string; bytes: Uint8Array
  manifest: { schemaVersion: 1; cutoff: Instant; rows: number; coverage: 'complete' | 'partial'; digest: Digest; filterRevision: string }
}

export interface ConnectionDraft {
  provider: string; account: string; environment: 'sandbox' | 'live'; merchant: Ref; secret: { handle: Ref; version: string }
  capabilities: ConnectionCapabilities; representative: Ref; label?: string   // label ≤ 120
}
export interface ConnectionCapabilities {
  currencies: readonly string[]; methods: readonly MethodKind[]; rails: readonly string[]
  operations: readonly ('authorise' | 'capture' | 'partial-capture' | 'multiple-capture' | 'void' | 'partial-void' | 'cancel' | 'refund' | 'partial-refund' | 'method-setup' | 'recurring' | 'information')[]
  markets: readonly string[]; limits?: Readonly<Record<string, { minMinor?: string; maxMinor?: string }>>
}
export interface Connection {
  id: Id; revision: Revision; scope: MerchantScope; provider: string; account: string; status: ConnectionStatus
  capabilities: ConnectionCapabilities; restrictions: readonly Ref[]; evidence: readonly Ref[]; eligibleUntil?: Instant
  defaultFor: readonly { currency: string; method: MethodKind }[]; secretVersion: string; reason?: string; updatedAt: Instant
}

export interface MethodSetup { method: Method; action?: HandoffAction }
export interface Method { id: Id; revision: Revision; connectionId: Id; payer: Ref; kind: MethodKind; status: 'pending' | 'usable' | 'detached' | 'expired' | 'rejected' | 'unknown'; display?: { brand?: string; last4?: string }; expiresAt?: Instant }
export interface Mandate {
  id: Id; revision: Revision; methodId: Id; payer: Ref; merchant: Ref; source: Ref; status: MandateStatus
  limit?: Money; currency: string; recurring: boolean; cadence?: string; validFrom: Instant; validUntil?: Instant
}
export interface MandateRegistration { methodId: Id; source: Ref; consent: Ref; currency: string; limit?: MoneyInput; cadence?: string; validFrom: Instant; validUntil?: Instant; idempotencyKey: string; procedure?: Ref }

export interface ReconcileInput {
  target: { paymentId: Id } | { connectionId: Id; from: Instant; to: Instant }   // at most 24 hours per window
  reason: string; idempotencyKey: string
}
export interface RetryInput extends Mutation { commandId: Id; authority: Ref; procedure?: Ref }
export type JobState = 'queued' | 'running' | 'partial' | 'completed' | 'failed' | 'cancelled'
export interface JobReceipt { jobId: Id; state: JobState; checkpoint?: string }
export interface Job extends JobReceipt { revision: Revision; kind: 'reconciliation' | 'expiry' | 'dispute-deadline' | 'relay'; target: Ref; window?: { from: Instant; to: Instant }; attempts: number; dueAt: Instant; errors: readonly PublicError[]; coverage: 'complete' | 'partial' | 'unknown'; completedAt?: Instant }
export interface ExceptionRecord {
  id: Id; revision: Revision; resource: Ref; kind: ErrorCode; status: 'open' | 'acknowledged' | 'resolved'
  firstAt: Instant; lastAt: Instant; nextRetryAt?: Instant; money?: Money; operator?: Ref; note?: string; jobId?: Id; resolutionEvidence?: Ref
}
export interface Dispute {
  id: Id; revision: Revision; paymentId: Id; caseId: string; status: 'open' | 'evidence-required' | 'under-review' | 'won' | 'lost' | 'closed' | 'unknown'
  money: Money; reasonCategory: string; deadlines: readonly { kind: string; at: Instant }[]; evidence: readonly Ref[]; observedAt: Instant
}
export interface Health {
  asOf: Instant; state: 'ready' | 'degraded' | 'write-disabled' | 'unavailable'
  conditions: readonly ('provider-unavailable' | 'reconciliation-pending' | 'queue-saturated' | 'dependency-unavailable' | 'clock-unqualified' | 'evidence-delayed')[]
  connections: readonly { id: Id; status: ConnectionStatus; queued: number; oldestUnknownSeconds?: number; reconciledThrough?: Instant }[]
}

export interface OptionsInput { source: Ref; merchant: Ref; currency: string; amountMinor?: string; market?: string }
export interface PaymentOptions {
  options: readonly { connectionId: Id; methods: readonly MethodKind[]; captureModes: readonly ('automatic' | 'manual')[]; information: readonly InformationCategory[] }[]
  expiresAt: Instant
}
export type InformationCategory = 'contact' | 'shipping-address' | 'billing-address'
export interface InformationRequest { connectionId: Id; categories: readonly InformationCategory[]; source: Ref; purpose: string; returnTarget?: string; idempotencyKey: string }
export interface InformationSession { id: Id; status: 'action_required' | 'completed' | 'cancelled' | 'expired' | 'unknown'; action?: HandoffAction; expiresAt: Instant }
export interface InformationResult {
  id: Id; status: 'available' | 'incomplete' | 'unsupported' | 'cancelled' | 'expired' | 'unknown'
  contact?: { name?: string; email?: string; telephone?: string }
  shippingAddress?: PostalAddress; billingAddress?: PostalAddress
  provenance: { provider: string; observedAt: Instant; assurance: 'provider-asserted' }
  purpose: string; source: Ref; expiresAt: Instant
}
export interface PostalAddress { recipient?: string; lines: readonly string[]; locality?: string; region?: string; postalCode?: string; countryCode: string }

export interface Occurrence { scope: Scope; task: string; occurrenceId: string; fence: string }
export interface IntakeReceipt { receipt: Ref; disposition: 'accepted' | 'duplicate' | 'conflict' | 'quarantined' }
export interface RelayReceipt { offered: number; pending: number; cursor?: string }
export interface CustodianInstruction { instruction: Ref; subject: Ref; action: 'export' | 'hold' | 'release' | 'restrict' | 'erase'; scope: Scope; fence: string; idempotencyKey: string }
export interface CustodianReceipt { receipt: Ref; affected: readonly { class: string; count: number }[]; blocked: readonly { class: string; reason: ErrorCode }[] }
```

`MethodKind` values, `brand`, `last4` and addresses are shown only where policy and the disclosure constraint permit. Secrets, provider tokens, card data, raw provider payloads and hand-off values never appear in a list, event, export, log or a generic consumer's result. A `Payment` is returned to authorised operators and source services; a payer receives only `PayerPayment`, for the payment bound to their session.

### 5.4 Operations, HTTP and permissions

HTTP is optional except the callback and return entry points an enabled provider mode needs. Paths are relative to `/api/payment-gateway`. Every route runs the typed operation: same validation, permission, scope, authority and procedure. Permissions carry the prefix `payment-gateway:`; "own" means bound to the caller's payer session.

| Operation | HTTP | Permission | Mode |
|---|---|---|---|
| `listPaymentOptions` | `POST /options` | `initiate` | `information` or `collection` |
| `previewPayment` | `POST /payments/preview` | `initiate` | `collection` |
| `requestPayment` | `POST /payments` | `initiate` | `collection` |
| `getPayment` | `GET /payments/:id` | `view`, or own `pay` | all |
| `listPayments` | `GET /payments` | `view` | all |
| `getHistory` | `GET /payments/:id/history` | `view` | all |
| `getMovementEvidence` | `GET /payments/:id/evidence` | `evidence` | all |
| `previewCommand` | `POST /payments/:id/preview` | `capture`, `reverse` or `refund` by kind | as the command |
| `capture` | `POST /payments/:id/capture` | `capture` | `collection` |
| `void`, `cancel` | `POST /payments/:id/void`, `/cancel` | `reverse` | `reversal` |
| `refund` | `POST /payments/:id/refund` | `refund` | `reversal` |
| `beginCustomerAction` | `POST /payments/:id/action` | own `pay` | `collection` |
| `completeCustomerReturn` | `POST /payments/:id/return` | own `pay` | `collection` |
| `getSummary` | `GET /summary` | `view` | all |
| `exportPayments` | `POST /exports` | `export` | all |
| `createConnection`, `verifyConnection`, `activateConnection`, `suspendConnection`, `retireConnection` | `POST /connections`, `/connections/:id/{verify,activate,suspend,retire}` | `manage_connection` | all |
| `getConnection`, `listConnections` | `GET /connections/:id`, `/connections` | `view_connection` | all |
| `requestMethodSetup`, `completeMethodReturn` | `POST /methods/setup`, `/methods/:id/return` | own `pay` | `methods` |
| `listMethods` | `GET /methods` | own `pay` | `methods` |
| `detachMethod` | `POST /methods/:id/detach` | own `pay` or `manage_mandate` | `methods` |
| `listMandates`, `getMandate` | `GET /mandates`, `/mandates/:id` | `manage_mandate` or own `pay` | `methods` |
| `registerMandate` | `POST /mandates` | `manage_mandate` | `methods` |
| `revokeMandate` | `POST /mandates/:id/revoke` | `manage_mandate` or own `pay` | `methods` |
| `reconcile` | `POST /reconciliation` | `reconcile` | `reconciliation` |
| `retry` | `POST /commands/:id/retry` | `reconcile` **and** the original command's permission | `reconciliation` |
| `getJob`, `cancelJob` | `GET /jobs/:id`, `POST /jobs/:id/cancel` | `reconcile` | `reconciliation` |
| `listExceptions`, `getException`, `acknowledgeException` | `GET /exceptions`, `/exceptions/:id`, `POST /exceptions/:id/acknowledge` | `reconcile` | `reconciliation` |
| `listDisputes`, `getDispute` | `GET /disputes`, `/disputes/:id` | `dispute` | `reconciliation` |
| `getHealth` | `GET /health` | `diagnostics` | all |
| `beginInformationHandoff`, `completeInformationHandoff`, `getInformationResult` | `POST /information`, `/information/:id/return`, `GET /information/:id` | own `pay` | `information` |
| `intakeProviderEvent` | `POST /callbacks/:connectionId` | Authenticated provider or adapter; no user grant | adapter modes |
| `dispatchDueWork`, `relayEvents` | None | Registered Scheduler and relay workload identities | all |
| `exportSubjectData`, `applyHold`, `disposeSubjectData` | None | `rights` | all |

JSON bodies are the inputs above, UTF-8, at most 64 KiB; callbacks at most `callbackMaxBytes`. `GET` has no side effect. Browser mutations require CSRF and session binding. An export response carries the file, `Content-Disposition` and the base64url manifest in `X-Payment-Manifest`. `returnTarget` names a `returnOrigins` entry and may be omitted only when exactly one is allowed; no operation accepts a return address. A provider redirect lands on that inert host-owned `GET` page with `id` and `correlation` in its query; the page removes them and calls the `POST` return, passing the remaining provider values as `providerData`.

**Encoding.** `GET` inputs are query parameters: nested fields use dots (`source.id`, `merchant.owner`), arrays repeat the name, and values are the literal strings of §5.3. A path identity is not repeated in the body. Every JSON response is the operation's `Result<T>`; a failed status also carries the Problem Details members at the top level. The client resolves a `Result` for every HTTP answer; a transport failure after sending a mutation resolves `outcome: 'unknown'`, `certainty: 'uncertain'`.

| Status | Meaning |
|---|---|
| 200 / 201 / 202 | Query or terminal result / durable local resource created / durable `accepted`, `pending`, `action_required` or `unknown` with identity and correlation |
| 400 / 401 / 403 / 404 | Invalid / unauthenticated / denied, step-up or procedure / absent or inaccessible, indistinguishable |
| 409 / 429 / 503 / 500 | Stale, conflict or ineligible / throttled with `Retry-After` / unavailable before admission / safe unexpected, uncertain if admission cannot be established |

Errors use the RFC 9457 projection from Error Normalisation, carrying result certainty where disclosure allows. Callback responses: 2xx duplicate or durably accepted, 400 malformed, 401 or 403 bad signature or account, 409 conflicting event identity, 429 or 503 retryable intake failure. Acknowledge only after durable intake. The HTTP status never states the remote outcome.

`createPaymentGatewayClient({ baseUrl, fetch? })` from `…/client` returns `PaymentService` without the `context` argument and without the server-only operations (`intakeProviderEvent`, `dispatchDueWork`, `relayEvents` and custodian operations). Server consumers call the composed service directly.

## 6. Behaviour and lifecycle

### 6.1 Connections

`draft → verified → active`; `verified` or `active → suspended | expired | revoked`; `suspended | expired → verified` only on fresh evidence; `retired` is terminal for new operations. Verification independently establishes the legal payee, permitted representation, provider account control, capability and health by qualified evidence and authenticated read-back; failure leaves it unverified or suspended with a reason. One active default per tenant, legal payee, environment, currency and method; an eligible explicit choice overrides it only within policy, and no connection is inferred from another tenant. Cut-over activates the qualified replacement for new operations atomically and keeps the old account, settings and secret reference for outstanding attempts, refunds and disputes. No payment or mandate transfers. A revoked credential starts no movement; a separately permitted read-only binding to the same account may still reconcile.

### 6.2 Payments and commands

A command moves `admitted → dispatching → pending | customer_action | unknown → confirmed | rejected | cancelled`. `pending` and `unknown` are not final; later evidence confirms or corrects and never overwrites. Payment state is derived from committed evidence and commands.

| Operation | Preconditions | Guarantees |
|---|---|---|
| `requestPayment` | Active eligible connection, source authority, permitted mode and method | Terms, binding, command, reservation, intent and evidence obligation committed before dispatch; one logical provider intent. Automatic capture only where the authority includes it |
| `capture` | Verified unexpired authorisation; separate capture authority, or the original automatic approval | Reserves the amount; partial and multiple only if supported; a provider-declared final capture releases the rest only once verified |
| `void` | Verified uncaptured remainder; reversal authority | Releases the authorisation only; captured principal and history stay. Partial only where supported |
| `cancel` | Unsubmitted, or provider-cancellable pending intent | Before dispatch cancels atomically and releases; after dispatch requests provider cancellation; a competing capture needs reconciliation |
| `refund` | Verified capture; separately qualified refund authority; reason | Reserves the limit; original method through original connection only; a credit note is not authority |

Invariants: confirmed and reserved captures plus voids never exceed the authorised amount; a pending void or cancel blocks a conflicting capture; confirmed and reserved refunds plus reversals consuming principal never exceed the captured amount; a dispute holds the affected refundable principal unless the provider shows no overlap. Observations that break an invariant are kept unaltered, set `inconsistent`, freeze conflicting commands and open an exception. Changes made at the provider are recorded as `external` evidence, never as Gateway approvals. Partial capture then void of the remainder stays `partially_captured`. Local expiry stops new capture but does not prove funds were released.

`beginCustomerAction` returns or renews only a provider-approved, unexpired action bound to payer session, payment and return target; it never creates a charge. `completeCustomerReturn` consumes the correlation and performs authenticated read-back: browser success, failure or abandonment is never final. An expired challenge stays under reconciliation until a safe terminal state.

### 6.3 Methods and mandates

Setup is provider-hosted; only opaque references bound to merchant, payer and account are exposed. A mandate is `active` only on confirmed provider evidence with verified consent; otherwise `pending`, `rejected` or `unknown`. `active → suspended | expired | revoked`, with no automatic revival. Consent to save a method is not consent to charge. Revocation blocks new dispatch at once; provider revocation and unsettled movements are tracked separately. Detaching refuses while an active mandate remains. Each recurring collection is a new `requestPayment` with fresh source authority and a valid mandate; a required customer action returns `action_required` and authentication is never downgraded. Gateway schedules no charge. With recurring disabled, setup, registration and recurring requests are refused; reads, revocation and reconciliation remain.

### 6.4 Reconciliation, jobs and disputes

Provider events are authenticated before their content is trusted: supported mapping version, size, signature, timestamp and replay rules, merchant binding, event identity, money and references. They are deduplicated by connection and external event identity; the same identity with different content is a security exception. Out-of-order or missing events never regress trusted evidence; conflicts need authenticated current read-back, otherwise `unknown`. Unmatched events are quarantined with minimised fields and never linked by amount or email.

| Task | Every (seconds) | Behaviour |
|---|---|---|
| `payment-gateway.reconcile-due` | 60 | Pending and unknown items, backoff 30 seconds to 1 hour with jitter, honouring provider throttles |
| `payment-gateway.reconcile-window` | 86400 | Eligible connections, overlapping 48-hour observations, paged |
| `payment-gateway.expire` | 60 | Challenges, authorisations, mandates, connections, information sessions |
| `payment-gateway.dispute-deadlines` | 3600 | Daily review; within one hour of a near deadline |
| `payment-gateway.relay` | 60 | Outbox hand-off by stable event identity; never repeats money movement |

`tasks` is the platform task shape `{ name, every, run }`. One `run(context)` performs a bounded, scoped pass for the workload established from `context`, with internal leases and fences. `dispatchDueWork` is the same pass for a scheduler which supplies an occurrence identity and fence. A host that must classify results maps a completed job to completed, a refusal before any work to retryable or permanent by the error's retry advice, and anything uncertain to unknown.

Tasks are durable, scoped, leased, fenced and idempotent; overlapping work for one payment or window coalesces and missed work resumes. `cancelJob` cancels queued work or stops between pages, never dispatched money movement; required safety reconciliation is rescheduled. An item unresolved after `unknownAlertSeconds`, or an earlier provider deadline, escalates; nothing is finalised without evidence. `retry` reuses the original command and provider key, only while provider safety and current authority are established. `acknowledgeException` records a human note; only qualified reconciliation resolves. Disputes are read-only: Gateway offers no contest or evidence submission.

### 6.5 Payment options and information hand-off

`listPaymentOptions` needs no collection authority, reserves nothing and grants nothing; admission revalidates. An information hand-off is off by default and needs adapter support, an approved return target and a current Privacy disclosure constraint. It is bound to tenant, merchant, connection, payer session, source and purpose; returns only requested categories obtained by authenticated read-back; moves no money and creates no payment, mandate, account or address book. Returned facts are provider-asserted: not identity, address validity, consent, approval or authority. They are held encrypted, never evented, exported, logged or cached, and destroyed at expiry. Any unsupported or incomplete outcome yields no invented fact and the source continues on its standard path.

### 6.6 Queries, portability and retention

Lists are filtered by authorised scope before querying and each protected row is checked. Sorting is stable with an identity tie-break; cursors bind scope and filters and expire after 15 minutes (`invalid_input` thereafter). No free-text payer or card search. Summaries and exports keep currencies separate and never imply income or bank receipt. Exports: at most `exportLimit` rows over at most `reportWindowDays`; an over-limit selection is refused `limit_exceeded`, never truncated; CSV is formula-safe. Payment import is not supported. Holds and lawful disposition restrict or pseudonymise identifying fields, never erase required evidence or reopen duplicate-charge risk, and report actual affected and blocked classes. A missing retention profile prevents live admission.

### 6.7 Capacity, continuity and degraded operation

At 100 concurrent callers, 20 admitted commands and 100 scoped reads per second, with one million payments across 100 tenants on the reference database: p95 local admission at most 500 ms and list or detail at most 750 ms, excluding provider and customer time. At most 10 in-flight provider requests per connection and 100 per installation by default, and `maxPendingPerConnection` queued; beyond that new work is `throttled` before commitment and admitted work is preserved. Acknowledged commands survive process restart without loss. Disaster target RPO 15 minutes and RTO 4 hours, subject to qualified resources; after restore, fence old workers and reconcile identities before any write.

| Unavailable | Effect |
|---|---|
| Caller, access, database | All protected operations fail closed |
| Party, authority, settings, keys, secrets, legal, privacy | The affected new effect or disclosure is refused; no default is assumed |
| Qualified time | New time-sensitive effects refused `clock_unavailable`; external facts still recorded and labelled |
| Audit | Assertions stay pending in the outbox; new high-risk writes are held where custody cannot be durably secured; observed external movements are still recorded |
| Integrations or provider | No new provider effect; existing commands stay `pending` or `unknown`; reads continue |
| Message Queue | Events accumulate within bounds; admission stops if outbox or evidence capacity is unsafe |
| Scheduler | No new live work where required recovery cannot run; manual reconciliation remains |
| Logging | Bounded local status; payments unaffected |
| Theme Manager, UI | Headless operation only |

## 7. Errors, events and observability

### 7.1 Errors

Codes are stable, prefixed `payment-gateway.`, and published as an Error Normalisation catalogue with source `payment-gateway`. Messages are localisable keys `error.<code>`; no error discloses a secret, provider payload, stack, another scope or whether an inaccessible record exists.

| Code | Category, HTTP | Certainty | Retry |
|---|---|---|---|
| `invalid_input`, `invalid_money`, `invalid_reference`, `unsupported_rail`, `unsupported_operation` | `invalid`, 400 | `not_committed` | Correct the request |
| `unauthenticated` | `unauthenticated`, 401 | `not_committed` | After sign-in |
| `forbidden`, `assurance_required`, `procedure_required`, `missing_authority` | `forbidden`, 403 | `not_committed` | After step-up, approval or authority, with the same key |
| `not_found` | `not_found`, 404 | `not_committed` | No |
| `stale_revision`, `state_conflict`, `limit_exceeded`, `authority_expired`, `expired` | `conflict`, 409 | `not_committed` | Re-read, then a new decision |
| `idempotency_conflict` | `conflict`, 409 | `not_committed` for the new content | No; the original stands |
| `merchant_ineligible`, `mandate_ineligible`, `provider_declined` | `conflict`, 409 | `not_committed` | Only with a changed condition and a new identity |
| `incompatible_version`, `configuration_invalid`, `retention_blocked` | `conflict`, 409 | `not_committed` | After correction |
| `throttled` | `throttled`, 429 | `not_committed` | After the stated delay, same key |
| `provider_unavailable`, `dependency_unavailable`, `evidence_unavailable`, `clock_unavailable`, `store_unavailable` | `unavailable`, 503 | `not_committed` | Conditional, same key |
| `provider_unknown`, `reconciliation_required`, `evidence_conflict` | `unavailable`, 202 once admitted, else 503 | `uncertain` | Read or reconcile; never a new command |
| `callback_invalid` | `invalid`, 400, 401 or 403 | `not_committed` | No |
| `callback_conflict` | `conflict`, 409 | `uncertain` | Operator |
| `internal`, `unclassified` | 500 | `uncertain` unless proven otherwise | Read by identity |

Checks run in a fixed order and stop at the first failure: shape and limits, authentication, scope and visibility, permission and assurance, idempotent replay, resource revision and state, source authority, eligibility and mandate, policy and procedure, capacity, custody of intent and evidence. A check that would reveal an inaccessible resource yields `not_found`.

### 7.2 Events

`payment-gateway.` followed by `payment.requested`, `payment.action_required`, `payment.authorised`, `payment.captured`, `payment.declined`, `payment.voided`, `payment.cancelled`, `payment.expired`, `payment.refund_confirmed`, `payment.reversed`, `payment.disputed`, `payment.settlement_observed`, `payment.unknown`, `payment.reconciled`, `payment.corrected`, `payment.connection_changed`, `payment.method_changed`, `payment.mandate_changed` or `payment.exception_changed`.

```ts
export interface PaymentEvent {
  eventId: Id; type: PaymentEventType; schemaVersion: 1
  source: { type: 'payment' | 'command' | 'connection' | 'method' | 'mandate' | 'exception'; id: Id; revision: Revision }
  scope: MerchantScope; correlationId: string; causationId?: Id
  occurredAt?: Instant; committedAt: Instant
  outcome: Outcome; certainty: Certainty; state?: string; money?: Money
  sourceRef?: Ref; evidence?: Ref
}
```

Events are committed with the change in one transaction, delivered at least once through `events.handoff`, and ordered only by `source.revision` within one resource. Consumers deduplicate by `eventId`, ignore an older revision and read the current record before acting. An event is a notification: it is not authority, proof of receipt or an instruction to post. It carries no payer identity, method detail or provider payload. Consumers never write Gateway state by publishing events. A consumer's failure never blocks or reverses a payment.

### 7.3 Audit, diagnostics and health

Audit assertions (each name prefixed `payment-gateway.`), registered as definitions and submitted through `audit`: `connection_changed`, `authority_checked`, `payment_requested`, `capture_requested`, `void_requested`, `cancel_requested`, `refund_requested`, `operation_outcome`, `retry_requested`, `reconciliation_completed`, `exception_acknowledged`, `dispute_observed`, `method_changed`, `mandate_changed`, `information_requested`, `information_disclosed`, `protected_read`, `exported`, `custodian_action`, `access_denied`, `security_incident`, `policy_or_setting_changed`, `recovery_changed`. Each carries identity, scope, actor, action, resource, outcome, time, correlation and policy or settings revisions, never payment credentials or payloads. Assertions are committed to the outbox with the change and submitted until custody is acknowledged.

Diagnostics codes (same prefix): `provider_timeout`, `provider_failure`, `callback_rejected`, `event_conflict`, `reconciliation_lag`, `queue_saturated`, `dependency_failure`, `clock_unqualified`, `evidence_delivery_failed`, `configuration_rejected`, `recovery_started`, `recovery_completed`, `unexpected_failure`. Severity: `info` recovery; `warning` retryable outage, throttle, rejected callback, lag or configuration; `error` provider uncertainty, conflict or dependency failure; `critical` cross-scope or integrity failure. Records hold bounded identifiers and counts only. Diagnostics never replace audit evidence and their failure never changes an outcome.

Metrics, reported as bounded `counts` on diagnostic records and through `getHealth`: admissions by outcome and rail, read and dispatch latency, timeout, decline and unknown counts, oldest unknown, queue, outbox and audit lag, reconciliation coverage, rejected callbacks, throttles and connection readiness. No payer labels or unbounded values.

```ts
export type PaymentEventType = `payment-gateway.${string}`     // exactly the names above
export interface EvidenceDefinition { name: string; version: 1; risk: 'medium' | 'high' | 'critical'; fields: readonly string[] }
export interface EvidenceAssertion { id: Id; definition: string; version: 1; scope: Scope; actor: Ref; resource: Ref; outcome: Outcome; occurredAt: Instant; correlationId: string; context: Readonly<Record<string, string | number | boolean>> }
export interface DiagnosticRecord { code: string; severity: 'info' | 'warning' | 'error' | 'critical'; at?: Instant; correlationId?: string; counts?: Readonly<Record<string, number>>; connectionId?: Id }
export type ErrorCode = `payment-gateway.${string}`            // exactly the codes in §7.1
export declare const PAYMENT_GATEWAY_LIMITS: {             // exported by …/contracts
  idempotencyKey: 128; reason: 512; label: 120; pageDefault: 50; pageMaximum: 100; bodyBytes: 65536
  cursorSeconds: 900; reconcileWindowHours: 24 }
```

## 8. Provider adapters and inbound evidence

A provider adapter is trusted build-time server code, explicitly selected at composition. Money movement and provider wording are Gateway's; transport, connection custody and callback authentication are Integrations'. Card entry and method capture happen on provider-hosted surfaces only. The initial reference adapter targets Stripe Sandbox through Integrations; adding a provider needs no change to consumers.

### 8.1 Adapter

```ts
export interface PaymentProviderAdapter {
  readonly id: string
  describe(): AdapterDescription
  dispatch(input: AdapterCall): Promise<AdapterResult>
  lookup(input: AdapterLookup): Promise<AdapterResult>                       // by original identity
  verifyCallback(input: { connection: Connection; body: Uint8Array; headers: Readonly<Record<string, string>>; secret: AdapterSecret }): Promise<{ verified: true; observations: readonly Observation[] } | { verified: false }>
  listObservations(input: { connection: Connection; from: Instant; to: Instant; cursor?: string; secret: AdapterSecret }): Promise<{ observations: readonly Observation[]; cursor?: string; coverage: 'complete' | 'partial' | 'unknown' }>
  readInformation?(input: AdapterLookup & { categories: readonly InformationCategory[] }): Promise<AdapterInformation>  // required with 'information'
}
export interface AdapterInformation { status: InformationResult['status']; contact?: InformationResult['contact']; shippingAddress?: PostalAddress; billingAddress?: PostalAddress }
export interface AdapterDescription { id: string; provider: string; mappingVersion: string; apiVersion: string; capabilities: ConnectionCapabilities; idempotencyWindowSeconds: number }
export interface AdapterSecret { use<T>(f: (secret: Uint8Array) => Promise<T>): Promise<T> }
export interface AdapterCall { connection: Connection; operationKey: string; operation: ConnectionCapabilities['operations'][number] | 'revoke' | 'detach' | 'verify'
  money?: Money; method?: MethodKind; captureMode?: 'automatic' | 'manual'; finalCapture?: boolean
  remote?: string; captureRemote?: string; methodRemote?: string; mandateRemote?: string
  categories?: readonly InformationCategory[]; returnUrl?: string; secret: AdapterSecret; signal: AbortSignal }
export interface AdapterLookup { connection: Connection; operationKey: string; remote?: string; secret: AdapterSecret; signal: AbortSignal }
export type AdapterResult =
  | { status: 'confirmed' | 'pending'; observations: readonly Observation[]; remote: string }
  | { status: 'action_required'; action: HandoffAction; remote: string }
  | { status: 'declined' | 'refused-no-effect'; reason: string; remote?: string }
  | { status: 'unknown'; remote?: string }
export interface Observation { eventId: string; account: string; kind: Evidence['kind']; remote: string; operationKey?: string; money?: Money; state: Evidence['state']; effectiveAt?: Instant; providerRevision?: string; data: Readonly<Record<string, string>> }
```

An adapter must pass the operation key to the provider where supported, state its idempotency window, verify the account on every read, report only what it established, and classify anything else `unknown`. It never retries a mutation on its own, stores nothing and logs no payload.

`remote`, `captureRemote`, `methodRemote` and `mandateRemote` are provider references Gateway holds protected; a confirmed method setup or mandate returns its reference as `Observation.remote`, with `data.brand` and `data.last4` only where safe. A dispute observation carries `data.caseId`, `data.status` (the `Dispute` status values), `data.reasonCategory` and, where known, `data.responseDeadline`.

### 8.2 Inbound evidence

Provider events reach Gateway by exactly one configured path per connection:

- `intakeProviderEvent` (the callback route), with the adapter authenticating the raw bytes; or
- `integrationsDestination`, which is the `EvidenceDeliveryV1.Destination` published by Integrations.

```ts
export type ProviderEvidenceDestination = EvidenceDeliveryV1.Destination   // from the Integrations public contract
```

For the Integrations path the evidence `operation` is `payment-gateway.provider-observation`, `schemaVersion` `1`, and `data` is one `Observation`. Gateway verifies connection, scope, mapping revision, authority and freshness, commits, then returns a `DeliveryReceipt` with `accepted`, `rejected` or `conflict`. `provider-asserted` or `unknown` assurance never confirms a movement without read-back. Both paths apply the same deduplication, conflict and quarantine rules.

## 9. Permissions, security and privacy

### 9.1 Permissions

| Permission (`payment-gateway:`) | Effect | Risk |
|---|---|---|
| `view`, `view_connection`, `diagnostics` | view | medium |
| `evidence`, `dispute`, `export` | view | high |
| `pay` | change | medium |
| `initiate`, `capture`, `reverse`, `manage_mandate`, `reconcile` | change | high |
| `refund`, `manage_connection`, `rights` | change | critical |

```ts
export type Permission = `payment-gateway:${'view' | 'evidence' | 'initiate' | 'pay' | 'capture' | 'reverse' | 'refund' | 'view_connection' | 'manage_connection' | 'manage_mandate' | 'reconcile' | 'dispute' | 'export' | 'diagnostics' | 'rights'}`
export interface AccessResource { scope: Scope; type: 'payment' | 'command' | 'connection' | 'method' | 'mandate' | 'job' | 'exception' | 'dispute' | 'export' | 'installation'; id?: Id; merchant?: Ref; payer?: Ref }
```

A grant alone never authorises money movement: scope, payer or representative binding, source authority, eligibility and procedure also apply. High and critical human operations require phishing-resistant step-up within the access owner's freshness limit; otherwise `assurance_required`. A guest or account payer acts only on the payment or method bound to their verified session; an identifier, return link or possession of a URL grants nothing.

### 9.2 Security and isolation

- Every record carries installation, tenant, owner group, merchant and environment. Queries are scoped before execution and the database enforces row isolation with a forced policy on the runtime role. No cross-tenant aggregation is offered.
- No card number, verification value, bank credential or full provider token is accepted, stored, logged or returned. Entry is provider-hosted; adopters must keep their own pages out of card data handling.
- TLS for all traffic; provider and return addresses are allowlisted and redirect-safe; callbacks are size-limited, signed, time-bounded and replay-protected; browser mutations are CSRF-protected.
- Secrets are resolved per use through `secrets`, never held in settings, records, events, errors or logs. Protected fields are encrypted through `keys` with scope-bound context.
- Nothing is kept in browser storage. Gateway sets no cookie of its own.
- Verification targets OWASP ASVS 5.0 level 2, with level 3 for money movement and connection management; adopters assess PCI DSS scope, strong customer authentication and UK GDPR duties for their deployment. This contract claims no certification.

## 10. Screens and headless surface

Optional. Paths are under the presentation base path; each screen uses the same operations and permissions, and hiding a control is never a security boundary.

| Route | Component (`ScreenName`) | Shows |
|---|---|---|
| `/payments` | `PaymentsOverview` (`overview`) | Currency-separated summary, attention items |
| `/payments/transactions`, `/payments/transactions/:id` | `PaymentTransactions` (`transactions`), `PaymentDetail` (`detail`) | List, history, evidence, permitted actions |
| `/payments/providers` | `PaymentConnections` (`providers`) | Connections and eligibility |
| `/payments/exceptions`, `/payments/disputes`, `/payments/health` | `PaymentExceptions`, `PaymentDisputes`, `PaymentHealth` | Reconciliation, read-only disputes, health |
| Embedded | `PayerPaymentPanel` (`payer`) | Props `paymentId`, `returnTarget?`, `locale?`; emits `outcome`, `cancel` |
| Embedded, conditional | `PaymentInformationPanel` | Props `connectionId`, `categories`, `source`, `purpose`, `returnTarget?`, `locale?`; emits `result`, `cancel` |
| Embedded | `PaymentMethodsPanel` (`methods`) | Own methods and mandates. Props `connectionId?`, `consent?` (adding needs both), `returnTarget?`, `locale?`; emits `changed` |
| Embedded | `MandateAdministration` (`mandates`) | Merchant mandate registration and revocation. Props `merchant?`, `locale?`; emits `changed` |

```ts
export type ScreenName = 'overview' | 'transactions' | 'detail' | 'providers' | 'exceptions' | 'disputes' | 'health' | 'payer' | 'methods' | 'mandates'
export declare function createPaymentGatewayClient(options: { baseUrl: string; fetch?: typeof fetch }): PaymentClient
export type PaymentClient = { [K in keyof Omit<PaymentService<unknown>, 'intakeProviderEvent' | 'dispatchDueWork' | 'relayEvents' | 'exportSubjectData' | 'applyHold' | 'disposeSubjectData'>]: PaymentService<unknown>[K] extends (c: unknown, i: infer I) => infer R ? (input: I) => R : never }
export declare function usePaymentGateway(): PaymentClient        // optional Nuxt layer only
export interface Resources {
  permissions: readonly { name: Permission; effect: 'view' | 'change'; risk: 'medium' | 'high' | 'critical' }[]
  settings: readonly SettingDeclaration[]; errors: readonly ErrorCode[]; events: readonly PaymentEventType[]
  routes: readonly { screen: ScreenName; path: string; permission: Permission }[]
  messages: Readonly<Record<string, Readonly<Record<string, string>>>>   // locale, key, text
  help: readonly string[]; policy: ExecutionPolicyDefinition
}
export type SettingKey = `payment-gateway.${string}`             // exactly the settings in §3
export type SettingValues = Readonly<Partial<Record<SettingKey, unknown>>>
export interface SettingDeclaration { key: SettingKey; type: string; default?: unknown; scopes: readonly ('installation' | 'tenant' | 'connection')[]; minimum?: number; maximum?: number; secret: false }
export interface ExecutionPolicyDefinition { id: 'payment-gateway.execution'; version: 1; facts: readonly (keyof ExecutionFacts)[]; procedure: 'payment-gateway.execution-approval' }
```

Every screen has loading, empty, partial, denied, stale, unavailable and error states. Money always shows currency; `pending`, `unknown`, `action_required` and confirmed are distinct in words, not colour alone. A confirmation step states merchant, amount, currency, action and consequence before any movement, submission is disabled while in flight, and an ambiguous response leads to read-back, never a new submission. A return page never claims success from the URL. Simulated or sandbox providers show "SIMULATED — NO MONEY MOVED". Screens meet WCAG 2.2 AA, work by keyboard and at 320 CSS pixels, use Theme Manager and UI tokens with no private theme, and take all text from the `payment-gateway` message namespace (`error.<code>`, `state.*`, `screen.<name>.<title|empty|loading|unavailable>`, `action.*.<label|confirmation|pending|success|failure>`, `field.*`, `policy.*`, `status.*`, `journey.*`, `workspace.*`). Help topics are `payment-gateway.` followed by `overview`, `transactions`, `status`, `pay`, `customer-return`, `methods`, `mandates`, `capture`, `refund`, `reverse`, `providers`, `configuration`, `exceptions`, `reconciliation`, `disputes`, `health`, `export`, `privacy`, `integration` and `errors`. A host replaces or disables any route through `presentation.paths`, or omits presentation and calls the service or client.

**Headless surface.** Everything in §5 works without the layer, screens, Theme Manager, UI, Help, Reporting or Localisation.

## 11. Dependencies and consumer obligations

### 11.1 Providers

| Provider | Gateway consumes, through | Authoritative there | If unavailable or unqualified |
|---|---|---|---|
| IAM Integration | `resolveCaller`, `resolveServiceCaller`, `decide` | Identity, access, assurance | Deny |
| Party | `party` | Legal party and representation | Refuse the effect |
| Verification (optional) | `verification` | Independent findings | Refuse where a finding is required |
| Initiating source | `authority` | Commercial authority | Refuse the effect |
| Configuration | `settings` | Effective values | Refuse affected execution |
| UUID Generator | Composed library: `generateUuid(7)`, `validateUuid` | Identity format | Refuse allocation |
| Clock | `time` | Qualified time | §6.7 |
| Error Normalisation | Composed library | Error shape | Composition fails if absent |
| Audit, Logging | `audit`, `diagnostics` | Evidence custody; diagnostics | §6.7 |
| Legal Compliance, Privacy | `legal`, `privacy` | Constraints, holds, disclosure, retention | Refuse affected effect or disclosure |
| Integrations | Adapter transport, `integrationsDestination` | Connections, delivery, synchronisation | §6.7 |
| Message Queue, Scheduler | `events`, `tasks` | Transport and timing | §6.7 |
| Cryptographic | `keys` | Digests, encryption, key custody | Refuse protected effect |
| Policy, Workflow (conditional) | `policy`, `procedure` | Constraints; approvals | Hold |
| Theme Manager, UI, Help, Reporting, Localisation (optional) | Layer composition; resources | Presentation | Headless |

Consumers depend on Gateway; Gateway never depends on a source, Accounting, Booking or Subscription. A source implements `authority` through the host, so source and Gateway have no code or runtime cycle. Integrations delivers to Gateway only through its own published destination shape.

### 11.2 Consumers — you will hit this

- `accepted`, `pending` and a successful browser return are **not** payment. Act only on a verified read.
- Keep your idempotency key and payment identity; on doubt, read or repeat, never create another.
- Supply source authority through your own evidence; Gateway will not infer it from an order, invoice or subscription.
- A payment does not settle your obligation: allocation, fulfilment, fiscal documents and ledger entries are yours or their owners'.
- Refunds need their own authority and go back by the original method.
- Store Gateway references, not copies of its state; reread before consequential action.
- A refused or unavailable answer is not a negative fact.

### UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identities. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. 
Use the published `validate-uuid` operation, `validateUuid(input, expectedVersion)` (omit the expected version when no constraint applies), and accept only `ok: true, value: true`; use `formatUuid` for canonical conversion where needed. Reject malformed or inappropriate versions using the existing owner error contract. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

Gateway-owned records use version 7.

## 12. Published consumer facets

Facets are projections of §5 for one consumer. They add no operation, permission, route or storage, and never turn a partial, stale, unauthorised or contradictory result into a positive one.

### Common boundary

```ts
type ID = string
type Instant = string // canonical UTC
type Scope = { installationId: ID; tenantId: ID; ownerGroupId: ID }
type Ref = { owner: string; type: string; id: ID; scope: Scope; revision?: string }
type Context = { scope: Scope; actor: Ref; purpose: string; correlationId?: ID; deadline: Instant }
type Interval = { start: Instant; end: Instant }
type QueryResult<T> = { status: 'verified'; value: T; observedAt: Instant; validUntil: Instant; revision: string }
  | { status: 'refused'|'unknown'|'unavailable'; code: string }
type CommandResult<T> = { status: 'committed'; value: T; receipt: Ref; revision: string }
  | { status: 'rejected'; code: string }
  | { status: 'pending'|'unknown'; operation: Ref; code?: string }
type Command = { operationKey: string; expectedRevision?: string; evidence: readonly Ref[] }
```

These are local public projection shapes, not new shared runtime dependencies. Adapters map the provider's source-owned result and vocabulary losslessly; no positive projection from a partial, unauthorised, stale, contradictory or pending result. Request context is established from server authority, verified for exact installation, tenant, group, target, purpose and operation; no cross-scope disclosure by identifier. Caller deadline is a bounded upper limit, never evidence of cancellation. Source revisions are opaque. Reads are side-effect-free except required accountable observation; verify currentness on each consequential invocation. Commands bind operation key (1–128 ASCII characters), scope, actor, immutable content and target revision; where existing target is mutated, expectedRevision mandatory. Same key/content reconciles under current authority, changed content conflicts; unknown effect is reconciled by exact stable operation identity, never blind new mutation. Existing commitments survive provider failure and remain recoverable. No owner-specific rules are implemented in the host or Booking. Independent substitutes must enforce these conditions and refusal/unknown/expiry paths in test-only composition; production activation requires accepted compatibility and real-provider evidence.

### Funds-operation verification facet

```ts
type Money = { decimal: string; currency: string }
type Payment = { ref: Ref; sourceObligation: Ref; amount: Money; state: string; merchant: Ref; payer?: Ref }
type MovementEvidence = { ref: Ref; payment: Ref; sourceObligation: Ref; operation: Ref;
  amount: Money; state: string; occurredAt: Instant; evidence: readonly Ref[] }
interface BookingPaymentFacet {
  getPayment(c: Context, input: { id: ID }): Promise<QueryResult<Payment>>
  getMovementEvidence(c: Context, input: { id: ID; cursor?: string }): Promise<QueryResult<{ items: readonly MovementEvidence[]; cursor?: string }>>
}
```

view/evidence and current authorised reference from responsible commercial owner. Match exact obligation, merchant/payer if applicable, currency, amount, provider operation, committed source revision and qualified current movement evidence. Pending authorisation, customer action, unknown settlement, mismatched amount or superseded/reversed receipt is not payment confirmation. Booking does not request/capture/refund funds, compute amounts or store payment credentials; responsible order/billing/payment owner performs reconciliations or compensation. Unknown read-back means no dependent confirmation; never charge again. Verify conflicting evidence, partial amount, expiry, reversal and cross-tenant refusal.

### Subscription consumption facet v1

Scope: payment-initiation, payment-reconciliation, payment-refund. Normative source: the Payment Gateway conceptual design (entry in [Resources](RESOURCES.md)). This bounded, server-side target projection defines the independently mockable contract for Subscription consumption, not a replacement for the owner's full contract or a claim of implementation. The owner may adapt its complete public service into this facet; Subscription must not implement owner decisions. No runtime dependency on Subscription, new public HTTP route, or new permission is introduced. The named operations map to the conceptual design's corresponding operations and permissions. The projection returns only facts appropriate to the purpose and independently verified scope; reference scopes can differ only with explicit verified sharing/representation authority.

```ts
export namespace SubscriptionPaymentGatewayFacetV1 {
export type Instant = string
export type Decimal = string
export type Scope = {installationId:string;authorityDomain:'installation'|'application'} & (
 {scopeKind:'installation-system';tenantId?:never;ownerGroupId?:never} |
 {scopeKind:'tenant';tenantId:string;ownerGroupId?:never} |
 {scopeKind:'group'|'personal-tenant';tenantId:string;ownerGroupId:string} |
 {scopeKind:'personal-installation';tenantId?:never;ownerGroupId:string})
export interface Ref {owner:string;type:string;id:string;scope:Scope;revision?:string}
export interface Context {scope:Scope;actor:Ref;authority:Ref;purpose:string;correlationId:string;deadline:Instant}
export type Result<T> = {status:'verified';value:T;revision:string;observedAt:Instant;validUntil:Instant} | {status:'refused'|'unknown'|'unavailable';code:string}
export type CommandResult<T> = {status:'committed';value:T;receipt:Ref;revision:string} | {status:'pending'|'unknown';operation:Ref;code:string} | {status:'rejected';code:string}
export interface Money { amount:Decimal; currency:string }
export interface Mandate { mandate:Ref; payer:Ref; merchant:Ref; status:'active'|'inactive'|'unknown'; limit:Money|null; expiresAt:Instant|null; recurring:boolean }
export interface Payment { payment:Ref; authority:Ref; payer:Ref; merchant:Ref; amount:Money; state:'pending'|'authorised'|'captured'|'declined'|'cancelled'|'refunded'|'unknown'; movements:readonly {movement:Ref;kind:'capture'|'refund'|'reversal';amount:Money;verifiedAt:Instant}[] }
export interface Service {
 requestPayment(ctx:Context,input:{operationKey:string;authority:Ref;payer:Ref;merchant:Ref;amount:Money;mandate?:Ref;procedure?:Ref}):Promise<CommandResult<Payment>>
 getPayment(ctx:Context,input:{payment:Ref}):Promise<Result<Payment>>
 getMandate(ctx:Context,input:{mandate:Ref}):Promise<Result<Mandate>>
 refund(ctx:Context,input:{operationKey:string;payment:Ref;authority:Ref;amount:Money;reason:string;expectedRevision:string;capture?:Ref}):Promise<CommandResult<Payment>>
 reconcile(ctx:Context,input:{operationKey:string;payment:Ref;reason:string}):Promise<CommandResult<{job:Ref}>>
}
}
```

Times are UTC instants; decimal values are exact decimal strings with explicit currency or unit. Verify input authority, scope, reference type, current revision, permitted purpose and deadline at execution, not caller assertion. A verified result is only valid for its exact subject, authority, purpose, action, revision and validity interval; expiration, changed authority or conflicting evidence requires requalification. A verified negative is not unavailable. Use owner error codes normalised without revealing inaccessible existence; refused means no authorised effect, unavailable means no verified result, unknown means insufficient evidence. A command commitment confirms only the named owner operation, not any later external effect. Identical authorised key and canonical input return the original durable result; conflicting reuse is refused; pending/unknown must be reconciled by original identity before any new dispatch. Cancellation or timeout does not imply rollback. The owner applies its conceptual limits and permission vocabulary; no cross-tenant access, privileged browser caller or private data bypass.

Requires initiate, view (or scoped own pay), manage_mandate or own pay, refund, reconcile as applicable. Single authorised initiator per charge; independently verify Billing/other owner's exact collection authority, amount, payer, merchant, expiry, action and operation key. Mandate setup is separate provider-owned workflow; only current, qualified recurring mandate evidence permits reuse. Authorisation is not capture; verified refund movement is separate from original capture. Unknown blocks blind repeat; reconcile original identity.

Conformance: verify authorised and denied scope, stale revision/expiry, missing/unknown facts, dependency outage, operation replay and conflicting key (where commands apply), minimised output, and independent mock behaviour. Production availability requires implementation and separate acceptance.

### Facet projection rules

These rules apply to both facets and complete the sections above without changing their signatures.

**Trusted context.** A facet `Context` is a claim. The composed `resolveServiceCaller(facet, context)` must establish it from the server's verified workload and delegation; no field is a credential. An unestablished or mismatched scope, actor, authority or purpose is refused. Both facets address records that have an installation, tenant and owner group: a Subscription `scopeKind` of `installation-system`, `tenant` (without group) or `personal-installation` is refused until the design admits it.

**References and money.** A Gateway `Ref` has `owner: 'payment-gateway'`, `type` of `payment`, `command`, `movement`, `job`, `mandate` or `connection`, its identity, the verified scope and, where applicable, the revision as a decimal string. Decimal amounts convert exactly to and from minor units using the currency exponent; excess fraction digits, exponent notation and signs are rejected. A `verified` result has `validUntil` no later than 60 seconds after `observedAt`.

**Booking.** `getPayment` requires `view` and `getMovementEvidence` requires `evidence`. `Payment.state` is the Gateway `PaymentState`, reported `unknown` while a dispute is open or the record is inconsistent. `MovementEvidence.state` is `confirmed`, `pending`, `reversed`, `superseded` or `unknown`. A payment without the information the facet requires yields `unknown`, not an invented value. Booking never requests a money movement.

**Subscription payment state.** Projected fail closed:

| Gateway | Facet |
|---|---|
| `requested`, `dispatch_pending`, `action_required` | `pending` |
| `authorised`; `partially_captured` with an open remainder | `authorised` |
| `captured`, `partially_refunded` (refunds appear in `movements`) | `captured` |
| `partially_captured` with a closed remainder | `unknown` (verified captures appear in `movements`) |
| `refunded` | `refunded` |
| `voided` without capture, `cancelled`, `expired` | `cancelled` |
| `declined` | `declined` |
| `reversed`, `unknown`, open dispute, inconsistent | `unknown` |

**Subscription mandates and commands.** Mandate `pending` or `unknown` is `unknown`; `active` is `active`; `suspended`, `expired`, `revoked` or `rejected` is `inactive`; `limit: null` never means unlimited. `requestPayment` takes connection, method and capture mode from the source authority, or the eligible default connection. A command is `committed` only when the Gateway outcome is `confirmed`; `accepted`, `pending`, `action_required` or `unknown` give `pending` or `unknown` with the command as `operation` and the outcome as `code`; a refusal that had no effect is `rejected`. `reconcile` is `committed` once the job is durably queued, with `value.job`. `refund` carries no procedure reference: Gateway obtains the bound outcome through `procedure`, otherwise `rejected` with `payment-gateway.procedure_required`. `operationKey` is the idempotency key.

## 13. Substitutes, compatibility and verification

### 13.1 Contract substitute

```ts
export declare function createPaymentGatewaySubstitute<C>(options: {
  mode: 'test'; ports: Pick<PaymentGatewayPorts<C>, 'resolveCaller' | 'resolveServiceCaller' | 'decide' | 'authority'>
    & Partial<Pick<PaymentGatewayPorts<C>, 'party' | 'policy' | 'procedure' | 'legal' | 'privacy' | 'settings'>>
  clock: () => Instant; script?: readonly ScriptedOutcome[]
}): PaymentGateway<C> & { control: SubstituteControl }
export interface ScriptedOutcome { operation: string; result: AdapterResult['status'] | 'unavailable' | 'timeout' }
export declare const PAYMENT_GATEWAY_VECTORS: readonly { id: string; given: string; expect: string }[]   // §13.2
export interface SubstituteControl { configure(values: SettingValues): void; observe(o: Observation & { connectionId: Id }): Promise<void>; advance(seconds: number): void; fail(port: string, mode: 'unavailable' | 'unknown' | null): void; reset(): void }
```

Exported only from `…/testing`, refused outside a test configuration and never a production fallback. It keeps state in memory, moves no money, contacts no provider, and must reproduce this contract: validation, permission and scope denial, isolation, idempotency, revisions, reservations, state transitions, uncertainty, expiry, events and facet projections. An optional port left out is replaced by a qualified test fact which `control.fail` can withdraw; it has no `policy` or `procedure` requirement unless supplied. It defines no behaviour of its own. Consumers may write narrower stubs from §5 and §12 under the same rules.

### 13.2 Conformance vectors

| Id | Given | Expect |
|---|---|---|
| PGW-V01 | Same key and content twice | One command, one provider intent, same result |
| PGW-V02 | Same key, different amount | `idempotency_conflict`; original unchanged |
| PGW-V03 | Dispatch times out | `unknown`, reservation kept, no second dispatch; reconcile by original key |
| PGW-V04 | Two concurrent captures exceeding the authorisation | One succeeds; other `limit_exceeded` |
| PGW-V05 | Refunds exceeding captured principal | `limit_exceeded` |
| PGW-V06 | Browser return reports success, read-back pending | `pending` |
| PGW-V07 | Duplicate, reordered and conflicting provider events | One effect; no regression; conflict exception |
| PGW-V08 | Another tenant's identifier | `not_found` |
| PGW-V09 | Missing or expired source authority | `missing_authority` or `authority_expired`; no provider call |
| PGW-V10 | `amountMinor` `'0'`, decimal, 19 digits, wrong exponent | `invalid_money` |
| PGW-V11 | Payer session reads another payer's payment or method | `not_found` |
| PGW-V12 | Procedure required and absent, then approved | `procedure_required`, then one intent |
| PGW-V13 | Qualified time unavailable | New effects `clock_unavailable`; observations recorded |
| PGW-V14 | Facet state mapping for a disputed captured payment | Booking and Subscription report `unknown` |
| PGW-V15 | Information hand-off disabled | `unsupported_operation`; nothing retained |

### 13.3 Compatibility

Compatibility 1 is the surface in this document. Adding an optional input, field, operation, event or code is compatible; consumers must tolerate unknown output fields, events and codes, treating an unknown state or outcome as `unknown`. Removing or renaming, narrowing an input, changing a meaning, default or limit that loosens safety, or adding a required port is breaking and needs a new contract version with a migration path and overlap. The Booking and Subscription facets keep their published signatures. Deprecations are announced in the change log and retained for at least one compatible release. Stored records and idempotency identities survive upgrades; migrations are forward, ordered and checked at composition.

### 13.4 Acceptance

An implementation is accepted only with evidence, against real PostgreSQL and the reference provider sandbox, that:

| Id | Criterion |
|---|---|
| PGW-C01 | Connection eligibility, cut-over and revocation behave as §6.1 |
| PGW-C02 | Admission, reservations, invariants and idempotency hold under concurrency and process failure |
| PGW-C03 | Uncertain outcomes are reconciled without a duplicate movement |
| PGW-C04 | Callback authentication, deduplication, conflict and quarantine behave as §6.4 and §8 |
| PGW-C05 | Methods, mandates, recurring refusal and authentication requirements behave as §6.3 |
| PGW-C06 | Permission, step-up, payer binding and tenant isolation deny as §9 |
| PGW-C07 | Outages behave as §6.7; capacity and recovery targets are measured |
| PGW-C08 | Events, audit, diagnostics, export, holds and disposition behave as §6.6 and §7 |
| PGW-C09 | The composed, headless and substitute forms pass the vectors and both facets |
| PGW-C10 | Screens meet §10 with accessibility evidence and owner visual approval |

The conceptual design's acceptance table remains the fuller statement. Completeness of documentation is not evidence of any of these.

## 14. Outstanding reconciliation

None of these blocks independent implementation or consumption against this contract; each must close before the affected composition is operational. Until then the binding refuses the affected operation.

| # | With | Gap | Effect until closed |
|---|---|---|---|
| 1 | Party | Published representation check carries no money amount or qualification | Refuse where an authority limit must be checked |
| 2 | Verification | No payment qualified-finding facet is published | Refuse where a finding is required |
| 3 | Integrations | No adapter-registration facet or payment observation schema is published; `payment-gateway.provider-observation` needs registration | Integrations path unavailable |
| 4 | IAM Integration | Published access facet uses Authorisation types; mapping of step-up to `assurance_required` is unconfirmed | Binding must prove the mapping |
| 5 | Order, Checkout | Partial contracts; Checkout does not declare the options and information hand-off consumption its design requires | Those sources cannot supply authority or use the hand-off |
| 6 | Billing | Its `TypedQualificationPort` uses its own intent and receipt shapes | Billing-owned mapping: intent identity to `idempotencyKey`, snapshot digest to `source.digest` |
| 7 | Accounting | Its contract expects Gateway to call `recordFact` and `getSourceStatus` | Gateway does not. Accounting consumes events and `getMovementEvidence` |
| 8 | Subscription | Facet `refund` has no procedure field; three scope kinds have no Gateway equivalent | Procedure resolved through the port; those scopes refused |
| 9 | Scheduler | Its contribution also expects source-owned handler bindings, which this contract does not declare | `tasks` run on any scheduler; Scheduler handler registration needs agreement |
| 10 | Booking | Its `paymentGateway.verify` port has its own request and fact shapes | Booking-owned mapping from the Booking facet |
| 11 | Infrastructure | No catalogued resource for secret custody, key custody or controlled egress on every target | Live composition needs an approved resource |

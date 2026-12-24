# Payment Gateway public contract — Booking-facing target facet

| Status | Value |
|---|---|
| Version | 1.0.0-target (proposed) |
| Scope | Only the approved Payment Gateway interfaces consumed by Booking |
| Implementation / release / verification | Not established; this is a target proposal, not an accepted operational dependency |

The approved [conceptual record](https://github.com/nuxt-layers/architecture/blob/de36c73ea30f89d5e925d991cdfc10e8079408be/docs/services/payment-gateway/services-record.md) governs all other owner functionality. This is a bounded owner-side reconciliation, not the complete contract of unrelated owner operations. Proposed TypeScript signatures specify the directly composed server facet; no new browser routes or private imports. The owner provides the compatible service from its composition; the host selects the provider and verified scoped authority. No caller may substitute a body assertion for trusted request context. Target package: `@nuxt-layers/payment-gateway`.

## Common boundary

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

## Funds-operation verification facet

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

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identities. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. 
Use the published `validate-uuid` operation, `validateUuid(input, expectedVersion)` (omit the expected version when no constraint applies), and accept only `ok: true, value: true`; use `formatUuid` for canonical conversion where needed. Reject malformed or inappropriate versions using the existing owner error contract. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.


## Subscription consumption facet v1

Scope: payment-initiation, payment-reconciliation, payment-refund. Normative source: [PaymentGateway conceptual design](https://github.com/nuxt-layers/architecture/blob/master/docs/services/payment-gateway/services-record.md). This bounded, server-side target projection defines the independently mockable contract for Subscription consumption, not a replacement for the owner's full contract or a claim of implementation. The owner may adapt its complete public service into this facet; Subscription must not implement owner decisions. No runtime dependency on Subscription, new public HTTP route, or new permission is introduced. The named operations map to the conceptual design's corresponding operations and permissions. The projection returns only facts appropriate to the purpose and independently verified scope; reference scopes can differ only with explicit verified sharing/representation authority.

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


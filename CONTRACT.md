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

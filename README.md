# Payment Gateway

> Developed with AI assistance under the [Nuxt Layers development protocol](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md).

Payment Gateway executes and verifies external payments for a qualified legal merchant. It proves what a payment provider did; it does not decide what is owed, and it holds no card or bank credentials.

## Status

**Target contract only.** No implementation, package release or verified runtime exists, so it cannot yet be installed or take payments. Consumers can build against the [public contract](CONTRACT.md) with substitutes (§13). Some provider and consumer contracts still need reconciliation (§14).

## Capabilities

- Hosted collection, customer authentication, capture, void, cancellation and refund.
- Merchant provider connections, saved methods and recurring mandates.
- Reconciliation, exceptions, read-only disputes, evidence, summaries and export.
- Payment options and, where enabled, provider information hand-off.
- Optional merchant screens and payer components; fully usable headless.

## Requirements and integration

Node.js, PostgreSQL, and Nuxt for the optional layer; see [`toolchain.json`](toolchain.json) and [`infrastructure-requirements.json`](infrastructure-requirements.json). The host calls `composePaymentGateway` once with the modes, ports and provider adapters it needs (§2 and §4), and keeps identity, access, commercial authority and accounting.

## Documents

- [Public contract](CONTRACT.md)
- [Contributing](CONTRIBUTING.md)
- [Security](SECURITY.md)
- [Resources](RESOURCES.md)
- [Changelog](CHANGELOG.md)

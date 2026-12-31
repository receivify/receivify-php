# Changelog

All notable changes. The SDK follows [Semantic Versioning](https://semver.org/).

## 2.3.2 - 2026-12-31

- **Security hardening:** `parseOrderReference()` refuses a bare reference unless you pass `$acceptLegacy = true`, so a payment made for another shop on the same account can never match an order here.

## 2.3.1 - 2026-12-29

- **Security:** `classifyEvent()` and the new `isPaidEvent()` take the event's `data` and count an event as paid only when the invoice in it is paid. A forwarded part payment is `partial_forwarded`, never `paid`; `sweep.sent` without a status is ignored. Pass `$data` when you call `classifyEvent()`.
- New `paidProblem()`: checks that a paid invoice covers the order's current total and currency.
- New event `invoice.partial_forwarded`.

## 2.3.0 - 2026-12-03

### Added
- `getAccount()` (`GET /api/v1/account`).
- Payment links: `createPaymentLink`, `getPaymentLink`, `listPaymentLinks`, `autoPagingPaymentLinks`, `deactivatePaymentLink`.

### Earlier in 2.x
- 2.2.0: `ReceivifyPayoutGate::hiddenPairs()`. 2.1.0: order payment helpers.

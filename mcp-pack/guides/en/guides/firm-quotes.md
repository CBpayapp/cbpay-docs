---
title: "Firm payout quotes"
description: "Freeze a BO/BOB payout price before the customer accepts it"
slug: en/guides/firm-quotes
lang: en
source_url: https://docs.cbpayapp.com/en/guides/firm-quotes
---
> **Environments:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

A firm quote freezes the exact price of a Bolivia (`BO`/`BOB`) off-ramp for
three minutes. Use it when your customer must see and accept the precise
debit before you create a payout. The quote is single-use and uses the same
pricing resolver as execution, so the quoted amount is the amount charged.

Firm quotes currently support `bank_transfer` and `qr`. They do not move
funds when created. The account must already have enough available balance
for the settlement asset when you execute the payout.

```mermaid
sequenceDiagram
  autonumber
  participant App as Your app
  participant CB as CBPay
  participant User as Customer
  participant Rail as Local rail
  App->>CB: POST /v1/quotes
  CB-->>App: 201 open quote (3-minute TTL)
  App->>User: Display rate, fee and total debit
  User-->>App: Accepts the price
  alt Bank transfer
    App->>CB: POST /v1/payouts with quote_id
  else QR
    App->>CB: POST /v1/payouts/qr/confirm with quote_id
  end
  CB->>CB: Atomically validate and consume quote
  CB->>Rail: Execute BOB payout
  CB-->>App: payout_status_changed with firm_quote_id
```

## Create and display a quote

Use a unique idempotency key for the quote. The request field is `amount`,
the local BOB amount; `local_amount` is the corresponding response field.
`settlement_asset` is optional and must be one of the supported virtual
balances. If omitted, CBPay resolves your account's default asset.

### Request a bank-transfer quote

```bash
curl -X POST https://api.qbank.cl/platform/v1/quotes \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BO",
    "currency": "BOB",
    "method": "bank_transfer",
    "amount": "700.00",
    "settlement_asset": "USDT",
    "idempotency_key": "quote-2026-12-08-a"
  }'
```
### Request a QR quote

```bash
curl -X POST https://api.qbank.cl/platform/v1/quotes \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BO",
    "currency": "BOB",
    "method": "qr",
    "amount": "700.00",
    "settlement_asset": "USDT",
    "idempotency_key": "quote-2026-12-08-qr"
  }'
```
### Show the exact price

Both methods return the same quote shape:

```json
{
  "quote_id": "q_k7m2x9p4v6bdh2s8t0w1z4e6",
  "account_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "idempotency_key": "quote-2026-12-08-a",
  "country": "BO",
  "currency": "BOB",
  "method": "bank_transfer",
  "local_amount": "700.00",
  "rate": "6.910000",
  "rate_source": "lot",
  "usdt_amount": "101.302460",
  "fee": "0.300000",
  "total_debit": "101.602460",
  "settlement_asset": "USDT",
  "settlement_amount": "101.602460",
  "settlement_rate": "1",
  "status": "open",
  "expires_at": "2026-12-08T18:03:00Z",
  "created_at": "2026-12-08T18:00:00Z"
}
```

Display `rate`, `fee`, `total_debit`, `settlement_amount` and
`expires_at`. Do not recalculate the price from `GET /v1/rates`.
## Execute the accepted price

The execution parameters must match the quote exactly: country, currency,
method, amount and the resolved settlement asset. The quote does not replace
the payout's normal beneficiary validation or idempotency requirements.

### Bank transfer

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BO",
    "currency": "BOB",
    "method": "bank_transfer",
    "amount": "700.00",
    "settlement_asset": "USDT",
    "quote_id": "q_k7m2x9p4v6bdh2s8t0w1z4e6",
    "beneficiary": {
      "name": "Maria Lopez",
      "bank_code": "001",
      "account_number": "1234567890"
    },
    "idempotency_key": "payout-2026-12-08-a"
  }'
```

The response is the normal payout resource. Its `fx_rate`, `fee`,
`total_debit`, `settlement_amount` and `settlement_rate` honor the quote.
The response includes `firm_quote_id` with the consumed quote ID.

### QR

After scanning the QR and obtaining its `provider_reference`, confirm it with
the same quoted amount and quote ID:

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts/qr/confirm \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "provider_reference": "QR-REF-889923",
    "amount": "700.00",
    "currency": "BOB",
    "quote_id": "q_k7m2x9p4v6bdh2s8t0w1z4e6",
    "description": "QR lunch payment",
    "idempotency_key": "qr-2026-12-08-a"
  }'
```

The QR response has `method: "qr"` and the quoted price fields. The
`beneficiary.qr_reference` identifies the scanned QR.

> **Important**
Do not retry an ambiguous financial request by creating or sending a second
payout. Read the original payout with the same idempotency key. If the client
retries, it must reuse that same key.
## Quote lifecycle and history

| Status | Meaning | Action |
|---|---|---|
| `open` | The quote is within its three-minute TTL and unused. | Show it and execute it if accepted. |
| `expired` | `expires_at` has passed. | Request a new quote. |
| `consumed` | A payout or QR confirmation used it. | Reconcile through the payout and its webhook. |

Read one quote:

```bash
curl https://api.qbank.cl/platform/v1/quotes/q_k7m2x9p4v6bdh2s8t0w1z4e6 \
  -H "Authorization: Bearer <token>"
```

List quotes. Include both date bounds when filtering history:

```bash
curl "https://api.qbank.cl/platform/v1/quotes?from=2026-12-08&to=2026-12-08&status=consumed&page=1&page_size=50" \
  -H "Authorization: Bearer <token>"
```

Quotes are account-scoped. A quote belonging to another account returns `404`.
The list is operational history only; reconciliation belongs to the executed
payout.

## Webhook and reconciliation

The `payout_status_changed` webhook includes `firm_quote_id` when the payout
honored a quote:

```json
{
  "payout_id": "8e2a1b0c-9d8e-7f60-5a4b-3c2d1e0f9a8b",
  "account_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "country": "BO",
  "currency": "BOB",
  "local_amount": "700.00",
  "usdt_amount": "101.302460",
  "total_debit": "101.602460",
  "status": "completed",
  "status_code": "",
  "status_message": "",
  "bank_reference": "00761123456",
  "settlement_asset": "USDT",
  "settlement_amount": "101.602460",
  "firm_quote_id": "q_k7m2x9p4v6bdh2s8t0w1z4e6",
  "funds_debited": true,
  "compliance_pending": false,
  "predebit_failure": false,
  "idempotency_key": "payout-2026-12-08-a"
}
```

Persist the quote response, payout response and final webhook. Use
`firm_quote_id` to reconcile the frozen price with the executed payout.

## Errors and solutions

See the complete [error reference](https://docs.cbpayapp.com/en/errors) for the shared response
format.

| HTTP | Code | Solution |
|---|---|---|
| 400 | `idempotency_key_required` | Send a non-empty key in the body or `Idempotency-Key` header. |
| 400 | `quote_unsupported` | Request a quote only for BO/BOB `bank_transfer` or `qr`; omit `quote_id` for live pricing on other corridors. |
| 409 | `quote_mismatch` | Reuse the exact country, currency, method, amount and settlement asset, or request a new quote. |
| 409 | `quote_consumed` | Do not create another payout with that quote; reconcile the original payout and request a new quote if needed. |
| 422 | `quote_expired` | Request a new quote and execute it before `expires_at`. |
| 422 | `too_many_open_quotes` | Execute or wait for expiry; the account may have at most 20 open quotes. |
| 422 | `currency_not_supported` | Use `BO`/`BOB`; firm quotes are limited to this corridor in v1. |
| 400 | `invalid_settlement_asset` | Use a supported virtual settlement asset; local fiat settlement is not supported. |

## FAQ

#### How long does a quote last?
  Three minutes from `created_at`. Use `expires_at` as the authority and
  request a new quote after expiration.
#### Does creating a quote lock funds?
  No. Creating a quote only freezes pricing. The account must be prefunded;
  funds are checked and debited atomically when the payout executes.
#### Can I use a quote more than once?
  No. The first successful payout or QR confirmation consumes it atomically.
#### What happens if the live rate changes?
  Nothing to the accepted quote. The payout honors the frozen rate and amounts
  when all execution parameters match.
#### Can I use firm quotes for on-ramp?
  No. On-ramp is asynchronous and out of scope for v1; its rate is resolved
  when the funds are credited.
#### Can I use a firm quote for fiat transfers?
  No. `POST /v1/banking/fiat-transfers` rejects `quote_id` because that
  settlement is one-to-one and has no FX quote to freeze.

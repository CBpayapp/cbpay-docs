---
title: "Internal transfers"
description: "Move USDT, USDC, BTC or GOLD between CBPay accounts, free and instant"
slug: en/guides/transfers
lang: en
source_url: https://docs.cbpayapp.com/en/guides/transfers
---
> **Environments:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

> **Important**
**Breaking change — 2026-11-13.** BOB, MXN, ARS and CLP ledger balances, plus `BANK_*` mirrors, are Banking-only. Platform payouts, swaps, internal transfers, cards, checkout, POS and fees reject fiat settlement with HTTP `400`. Legacy accounts keep their explicit `USDT` default; new accounts use `USD` as the principal balance. Use Banking for fiat operations.
Internal transfers move balance between two **CBPay accounts**, atomically
in the ledger and **always free of charge** — the money never leaves the
ecosystem. They work with the four transferable assets (`USDT`, `USDC`, `BTC`,
`GOLD`) and always **between balances of the same currency**: the `asset`
you send is the `asset` the destination receives, with no conversion.

```mermaid
sequenceDiagram
    participant A as Source account
    participant CB as CBPay (ledger)
    participant B as Destination account
    A->>CB: POST /v1/transfers (idempotency_key)
    CB->>CB: Atomic movement:<br/>transfer_out (A) + transfer_in (B)
    CB-->>A: 201 completed (synchronous)
    CB-->>B: Webhook transfer_received
```

They work between **any combination of accounts**:

| From | To | Fee |
|---|---|---|
| Person | Person | 0 |
| Person | Company | 0 |
| Company | Person | 0 |
| Company | Company | 0 |

## Create a transfer

The destination is identified by `to_account_id`, `to_email`,
**`to_phone`** (verified phone) or **`to_contact_id`** (a
[contact](https://docs.cbpayapp.com/en/guides/contacts) from your book):

```bash By phone (verified)
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_phone": "+56987654321",
    "amount": "25.000000",
    "description": "Lunch",
    "idempotency_key": "lunch-2026-07-10-a"
  }'
```

```bash By contact
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_contact_id": "3f8a1b2c-…",
    "amount": "10.000000",
    "idempotency_key": "t-991"
  }'
```

```bash By email (person → person)
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_email": "carlos@example.com",
    "amount": "25.000000",
    "description": "Expense split",
    "idempotency_key": "split-2026-07-06-a"
  }'
```

```bash By account_id (person → company)
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_account_id": "ae8cf540-22a9-414d-82cc-8ac04732be4f",
    "amount": "120.500000",
    "description": "Monthly service payment",
    "idempotency_key": "serv-2026-07-a"
  }'
```

```bash Company → person (payroll)
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <company token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_email": "employee@example.com",
    "amount": "850.000000",
    "description": "July salary",
    "idempotency_key": "payroll-2026-07-emp01"
  }'
```

```bash In another currency (GOLD, grams of gold)
curl -X POST https://api.qbank.cl/platform/v1/transfers \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "to_email": "carlos@example.com",
    "asset": "GOLD",
    "amount": "2.500000",
    "description": "Gold gift",
    "idempotency_key": "gold-2026-07-09-a"
  }'
```

The request shape is identical for every combination (person or company,
in any direction) — only the calling credential changes. `asset` is
optional and defaults to the **sender's settlement asset** (`USD` is the principal balance); it accepts the seven platform settlement assets
(`USD`, `USDT`, `USDC`, `BTC`, `GOLD`, `SILVER`, `PLATINUM`), and the destination
receives **in that same asset**. Fiat balances and fiat transfers are handled in
[Banking](https://docs.cbpayapp.com/en/guides/banking), not by this platform endpoint.

Response `201` — the transfer is **synchronous and immediate**:

```json
{
  "transfer_id": "77b1…",
  "from_account_id": "…",
  "to_account_id": "…",
  "asset": "USDT",
  "amount": "25.000000",
  "description": "Expense split",
  "status": "completed",
  "created_at": "2026-07-06T20:10:00Z"
}
```

Replay with the same `idempotency_key` — `200` with the original transfer.
The replay returns the original response with `idempotency_hit: true` without
re-checking the balance or recipient. Payment links keep their own validation
errors (`already_paid`, `checkout_expired`, `checkout_amount_mismatch`,
`idempotency_conflict`). For a normal transfer, the processing order is
idempotent replay, available balance, abuse budget, and only then recipient
resolution. Therefore `402 insufficient_funds` is evaluated before recipient
errors, `self_transfer`, `contact_not_linked`, `invalid_phone` and
`recipient_required`.

After several unresolved recipients in a short period, the API returns
`429 too_many_attempts` and a `Retry-After` header in seconds. Respect that
header before trying again. Idempotent replays and payment-link payments are
not subject to this unresolved-recipient limit.

```json
{
  "transfer_id": "77b1…",
  "amount": "25.000000",
  "status": "completed",
  "idempotency_hit": true
}
```

The recipient can be notified via the `transfer_received` webhook, and both
sides see the movement in their history (`transfer_out` / `transfer_in`).

> **Note**
Every transfer saves the recipient as a [contact](https://docs.cbpayapp.com/en/guides/contacts)
automatically (send `"save_contact": false` to skip it). For safety,
`to_phone` only resolves accounts with an **OTP-verified** phone. If the
destination cannot be resolved for any supported identifier (email, alias, QR,
phone or account ID), including an ambiguous phone or an account that cannot
receive transfers, the API returns `404 recipient_not_found` with
`recipient not found or unable to receive transfers`.
## Querying transfers

List your account's transfers (sent and received), with pagination and date
filters:

```bash
curl "https://api.qbank.cl/platform/v1/transfers?from=2026-07-01&to=2026-07-07&page_size=50" \
  -H "Authorization: Bearer <token>"
```

Or fetch one by ID (visible only to the two parties):

```bash
curl https://api.qbank.cl/platform/v1/transfers/77b1… \
  -H "Authorization: Bearer <token>"
```

Each row carries `direction` (`sent` or `received`) from your perspective.

## Rules

- Only between **active** CBPay accounts; internal system accounts cannot
  receive.
- Always the **same currency on both sides**: there is no conversion
  between balances (`USDT`→`USDT`, `GOLD`→`GOLD`, …).
- You cannot transfer to yourself (`400 self_transfer`).
- Requires `idempotency_key` (body or `Idempotency-Key` header); replays
  return `200` with `idempotency_hit: true`.
- `amount` accepts up to the currency's decimals: 2 for `USD`, 6 for `USDT`/`USDC`/`GOLD`/`SILVER`/`PLATINUM`, and 8 for `BTC`.

## Errors

| HTTP | `error` | Cause |
|---|---|---|
| 400 | `recipient_required` | Missing `to_account_id`, `to_email`, `to_phone` and `to_contact_id` |
| 400 | `invalid_amount` | Invalid amount, too many decimals or unsupported `asset` |
| 400 | `invalid_phone` | `to_phone` could not be normalized to E.164 |
| 400 | `self_transfer` | Source and destination are the same account |
| 402 | `insufficient_funds` | Not enough available balance in that currency |
| 404 | `recipient_not_found` | The destination cannot be resolved by email, alias, QR, phone or account ID; this also covers ambiguous phones and accounts that cannot receive |
| 422 | `contact_not_linked` | The contact has no linked CBPay account |
| 429 | `too_many_attempts` | Several unresolved recipients were attempted in a short period; wait for the seconds in `Retry-After` before retrying |
| 429 | `rate_limited` | More than 60 requests in a minute or 600 in an hour, or too many of your transfers looking up a recipient at the same moment. Wait for `Retry-After` and retry with the same `idempotency_key` |

### Request-rate limit and checks order

`POST /v1/transfers` accepts up to **60 requests per minute and 600 per hour per account**. Beyond that it answers `429 rate_limited` with a `Retry-After` header; wait those seconds and retry with the same `idempotency_key`. The limits of every endpoint are in [Errors → Rate limits](https://docs.cbpayapp.com/en/errors#rate-limits-429).

For an ordinary transfer (one that does not pay a payment link), the checks run in this order, so the answer does not depend on whether the recipient exists until the very end:

1. **Replay.** An `idempotency_key` you already used returns the original transfer (`200`, `idempotency_hit: true`).
2. **Funds.** Without enough balance the answer is `402 insufficient_funds`.
3. **Your limits.** An amount outside your minimum, maximum or velocity limits answers `422` (`amount_below_minimum`, `amount_above_maximum` or `velocity_limit_exceeded`).
4. **Recipient.** Only then is the recipient looked up; any recipient that cannot be resolved answers `404 recipient_not_found`.

If many of your transfers are looking up a recipient at the same moment, the API answers `429 rate_limited` with `Retry-After: 1` and the message `too many transfers in progress for this account; retry in a moment`. Retry right away with the same `idempotency_key`.

## FAQ

#### Do internal transfers cost anything?
No — transfers between accounts of your organization are free and
instantaneous.
#### Can I transfer between different assets?
No — both sides move the **same** asset (USDT to USDT, USDC to USDC…). To
change asset, convert first with [Swaps](https://docs.cbpayapp.com/en/guides/swaps).
#### Can a transfer be reversed?
No — transfers are instantaneous and irreversible. If you sent to the wrong
account, coordinate the return with the counterparty.
#### How does sending by phone work?
`to_phone` only resolves **verified** phone numbers of your organization.
An unverified, unknown or ambiguous number answers `404 recipient_not_found`.
Use `to_alias` or the account ID when you know the destination.
#### What are to_alias and to_qr_token?
Alternative recipients: the account's immutable alias and its profile QR
token (`GET /v1/me/qr`). All resolve within your organization only.
#### What is checkout_token for?
It settles a [checkout link](https://docs.cbpayapp.com/en/guides/checkout) by internal transfer: the
destination is forced to the link's account and the amount must cover the
quoted due (`checkout_amount_mismatch`, 422, otherwise).
Money-out limit errors are listed in the public error reference.

## Contact privacy when saving a transfer

With `save_contact` enabled (the default), the saved contact contains the
recipient's visible name and linked account. It contains `email` or `phone`
only when that same value identified the recipient in this request:
`to_email`, `to_phone`, or a `to_contact_id` whose own contact has a phone and
no account link. Identification by account ID, alias, QR, a linked contact or
a checkout link does not copy the recipient's email or phone into the contact.
The resulting contact remains usable through `to_contact_id`.

```json
{
  "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
  "display_name": "Carlos Soto",
  "phone": "+56900000000",
  "cbpay_account_id": "389d34a3-6c61-4782-b822-95ac173068dc",
  "source": "transfer"
}
```

`GET /v1/contacts`, `GET /v1/contacts/{contactID}` and `GET /v1/me/search`
may therefore return a transfer-created contact without `email` or `phone`.
Search it by name or use its `to_contact_id`; searching by the recipient's
account email or phone will not find that contact. Existing transfer-created
contacts keep their name and account link but no longer expose the recipient's
email or phone.

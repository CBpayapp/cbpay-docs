---
title: "Swaps"
description: "Convert between your USD, USDT, USDC, BTC, GOLD, SILVER and PLATINUM balances instantly, with a prior quote and the execution rate of the moment"
slug: en/guides/swaps
lang: en
source_url: https://docs.cbpayapp.com/en/guides/swaps
---
> **Environments:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

> **Important**
**Breaking change — 2026-11-13.** BOB, MXN, ARS and CLP ledger balances, plus `BANK_*` mirrors, are Banking-only. Platform payouts, swaps, internal transfers, cards, checkout, POS and fees reject fiat settlement with HTTP `400`. Legacy accounts keep their explicit `USDT` default; new accounts use `USD` as the principal balance. Use Banking for fiat operations.
**Swaps** convert balance between your seven assets — `USD`, `USDT`, `USDC`,
`BTC`, `GOLD`, `SILVER` and `PLATINUM` — **synchronously and instantly**, without the money ever
leaving your account. Any pair works (including direct `BTC` ↔ `GOLD`,
and `USD` ↔ `USDT` at exact 1:1); local fiat (`BOB`, `MXN`, `ARS`) is not
swappable yet (`invalid_pair`).
The rate you see in the quote is the rate you execute at: the conversion
fee is **included in the rate**, not debited as a separate line. The
response exposes the fee for each leg and the effective total.

```mermaid
flowchart LR
    quote["GET /v1/swaps/quote<br/>(indicative, free)"] --> swapNode["POST /v1/swaps<br/>(rate of the moment)"]
    swapNode -->|"atomic in the ledger"| balances["BTC balance down<br/>GOLD balance up"]
    swapNode --> history["GET /v1/swaps<br/>(history + detail)"]
```

## 1. Quote (optional, free)

```bash
curl "https://api.qbank.cl/platform/v1/swaps/quote?from_asset=USDT&to_asset=BTC&amount=1000" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "from_asset": "USDT",
  "to_asset": "BTC",
  "from_amount": "1000.000000",
  "to_amount": "0.01568419",
  "rate": "0.00001568",
  "fees": [
    {"leg": "from", "asset": "USDT", "percent": "0.20"},
    {"leg": "to", "asset": "BTC", "percent": "0.15"}
  ],
  "fee_total_pct": "0.3500",
  "fee_note": "included_in_rate",
  "indicative": true
}
```

The quote is **indicative**: the swap executes at the rate of the `POST`
moment (BTC and GOLD prices move). Stablecoin pairs (`USDT` ↔ `USDC`) are
stable. In the portal, the Convert screen shows the fee beside each asset
and the total; `fee_note: included_in_rate` means there is no extra debit.

## 2. Execute the swap

```bash USDT → BTC
curl -X POST https://api.qbank.cl/platform/v1/swaps \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "from_asset": "USDT",
    "to_asset": "BTC",
    "amount": "1000",
    "idempotency_key": "swap-2026-07-10-a"
  }'
```

```bash BTC → GOLD (direct)
curl -X POST https://api.qbank.cl/platform/v1/swaps \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "from_asset": "BTC",
    "to_asset": "GOLD",
    "amount": "0.01",
    "idempotency_key": "swap-2026-07-10-b"
  }'
```

```bash USDT → USDC
curl -X POST https://api.qbank.cl/platform/v1/swaps \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "from_asset": "USDT",
    "to_asset": "USDC",
    "amount": "500",
    "idempotency_key": "swap-2026-07-10-c"
  }'
```

`amount` is in the **source** currency (`from_asset`), with up to its
decimals (6 for USDT/USDC/GOLD/SILVER/PLATINUM, 8 for BTC).

`201` response — the swap is synchronous, your balance changes instantly:

```json
{
  "swap_id": "8a1b2c3d-4e5f-6a7b-8c9d-0e1f2a3b4c5d",
  "account_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
  "from_asset": "USDT",
  "to_asset": "BTC",
  "from_amount": "1000.000000",
  "to_amount": "0.01568419",
  "rate": "0.00001568",
  "fees": [
    {"leg": "from", "asset": "USDT", "percent": "0.20"},
    {"leg": "to", "asset": "BTC", "percent": "0.15"}
  ],
  "fee_total_pct": "0.3500",
  "fee_note": "included_in_rate",
  "status": "completed",
  "idempotency_key": "swap-2026-07-10-a",
  "created_at": "2026-07-10T15:00:00Z"
}
```

Replaying with the same `idempotency_key` → `200` with the original swap
and `idempotency_hit: true` — **never re-executed**.

## 3. Query and history

```bash
# History with pagination, dates and currency filter (matches both legs)
curl "https://api.qbank.cl/platform/v1/swaps?from=2026-07-01&to=2026-07-10&asset=BTC&page=1&page_size=50" \
  -H "Authorization: Bearer <token>"

# Detail
curl https://api.qbank.cl/platform/v1/swaps/{swap_id} \
  -H "Authorization: Bearer <token>"
```

In your movements (`GET /v1/movements`) and in the
[statement](https://docs.cbpayapp.com/en/guides/statement) the swap shows as `swap_out` in the
source currency and `swap_in` in the destination, each reconciling in its
own section.

## Rules and limits

### Volatile-asset limits

BTC, GOLD, SILVER and PLATINUM use a dedicated account pool:

| Limit | Value | Window |
|---|---:|---|
| Per operation | 100,000 USDT equivalent | Each swap touching a volatile asset |
| Rolling volume | 500,000 USDT equivalent | 24 hours per account |

These limits are independent from the payout/card pool, which remains
10,000 USDT per operation and 50,000 USDT in rolling 24-hour volume. The
limits are checked against the operation's USDT-equivalent value. For example,
a BTC swap worth exactly 100,000 USDT is within the per-operation cap; a swap
worth 100,000.01 USDT is rejected with `422 settlement_limit_exceeded`.
`GET /v1/settlement` shows the limits for your account.

- **Same account**: the money never leaves your account — it only changes
  currency. That is why no OTP is required.
- **Any pair** between `USDT`, `USDC`, `BTC` and `GOLD` (source ≠
  destination).
- **Execution rate of the moment**: BTC and GOLD use the live execution
  price; if it is unavailable or stale the swap is rejected with
  `503 pricing_unavailable` (it never executes on an old price).
- **Volatile-currency limits** (BTC/GOLD/SILVER/PLATINUM, own swaps pool: 100,000 USDT
  per operation and 500,000 USDT rolling 24h per account; payouts and card purchases
  keep a separate 10,000 / 50,000 pool): `GET /v1/settlement` shows yours.
  USDT ↔ USDC has no limit.
- Requires your approved [identity verification](https://docs.cbpayapp.com/en/guides/kyc-overview) and the
  `swaps` service enabled.

### BTC price protection

For BTC swaps valued at USD 1,000 or more, CBPay checks the execution
reference against the current market book before the swap. The market quote
is requested at the swap's real BTC quantity, not at a fixed small sample. This
keeps the guard representative for large operations while preserving the
1% divergence threshold. If the divergence
exceeds the configured threshold, the request returns `422 guard_diverged`;
wait for convergence or split the operation and retry with the same
`idempotency_key`. If market data is temporarily unavailable, the swap may
continue with an operational alert and the execution-price safeguards still
apply. This protection does not apply to internal checkout/payin conversions
or OTC flows.

## Errors

| HTTP | `error` | Cause | Solution |
|---|---|---|---|
| 400 | `invalid_asset` | Currency outside USDT/USDC/BTC/GOLD/SILVER/PLATINUM | Check `from_asset`/`to_asset` |
| 400 | `invalid_pair` | Source and destination are the same currency | Pick different currencies |
| 400 | `invalid_amount` | Invalid amount or too many decimals | Respect the source currency's decimals |
| 400 | `amount_too_small` | The amount does not reach the destination's minimum unit | Increase the amount |
| 400 | `swap_asset_disabled` | One of the currencies is disabled for your organization | Contact your operator |
| 400 | `idempotency_key_required` | Missing idempotency key | Send it in the body or header |
| 402 | `insufficient_funds` | Not enough balance in the source currency | Fund or lower the amount |
| 403 | `verification_required` / `service_disabled` | Unverified account or service off | Complete onboarding / contact your operator |
| 422 | `settlement_limit_exceeded` | The swap exceeds the per-operation cap for volatile currencies | Split the operation |
| 422 | `settlement_daily_limit_exceeded` | You exceeded your 24h volume for volatile currencies | Retry later |
| 422 | `guard_diverged` | The BTC reference exceeded the pre-trade divergence threshold | Wait for convergence or split the operation; retry with the same idempotency key |
| 503 | `pricing_unavailable` | Execution price unavailable or stale | Retry in a few minutes |

## FAQ

#### Where do I see the conversion fee?
The Convert screen shows one fee percentage for each leg and the effective
`fee_total_pct`. The same values are returned by the quote and swap
responses in `fees`; `fee_note` is `included_in_rate`.
#### Why does the rate include the conversion fee?
The quoted rate is your account's **execution** rate: it includes the cost
of providing instant, guaranteed conversion (immediate liquidity, no
slippage, without leaving your account). Same philosophy as payout and
payin rates: what is quoted is exactly what you receive, with no surprise
fees afterwards. The fee is priced into that rate so the destination amount
is final and there is no second debit.
#### Why does the fee have two legs?
The conversion applies the configured spread to the asset you give and the
asset you receive. `fee_total_pct` is the effective sum shown for the pair;
it is informational and does not create a second ledger entry.
#### Is the quote guaranteed?
No — it is indicative. BTC and GOLD move, so execution uses the price at
the POST moment. Between stablecoins (USDT ↔ USDC) the difference is
negligible. For the final figure, check the `to_amount` in the swap
response (already credited).
#### Can I undo a swap?
There is no undo: an executed swap is final (your balance already changed).
You can swap back any time, at that moment's rate.
#### What are the volatile-asset limits?
BTC, GOLD, SILVER and PLATINUM have a dedicated limit of 100,000 USDT
equivalent per operation and 500,000 USDT of rolling 24-hour volume per
account. Payouts and card purchases keep their separate 10,000 / 50,000 USDT
pool. The exact operation value is used for the check.
#### Why was my BTC→GOLD swap rejected by limit if it was my first swap of the day?
Swaps have their own 24h pool (500,000 USDT per account), separate from payouts
and card purchases — so only other swaps could have filled it. Read the error:
`settlement_limit_exceeded` means this operation alone passed 100,000 USDT;
`settlement_daily_limit_exceeded` means your swaps in the last 24 hours passed
500,000 USDT. Note the reverse is not symmetric: the payout/card pool still
counts swap volume, so heavy swapping can block a later payout for 24 hours.
Check your caps at `GET /v1/settlement`.
#### What do I gain by holding GOLD or BTC balance?
GOLD represents grams of fine gold and BTC bitcoin: price exposure without
leaving the ecosystem. You can pay payouts, fees and card purchases straight
from those balances (multi-asset settlement), and swap back to USDT/USDC
whenever you want.
## USD as the principal ledger asset

Accounts use `USD` as the default for `settlement_asset` and
`payin_settlement_asset`; change it any time with `PUT /v1/settlement`.
In-flight operations are never re-quoted.

USD ledger amounts use cents (two decimal places). Direct credits and debits,
fees, and supported payout, checkout, POS, and card paths use USD only where
their asset field accepts it. Swaps between USD and USDT use 1:1 pricing and
do not use an FX oracle. Fiat balances and money-out operations are now owned by [Banking](https://docs.cbpayapp.com/en/guides/banking); the former platform fiat-ledger behavior is retained only in the historical guide.

Swap execution may have an internal back-office coverage workflow. This does
not change the `POST /v1/swaps` request or response, the execution rate, or
the account ledger contract.

A payin credited directly to a USD-principal account exposes
`credit_asset: USD` and the credited fiat amount in cents; `usdt_credited`
remains the USD-equivalent reporting field. A controversy hold follows the
credited asset: USD credits use `hold_asset: USD`. `disputed` and `held` use hold-asset units;
`disputed_usdt` and `held_usdt` are normalized equivalents.

## Checkout and ledger rate references

The same rate semantics are used outside the swap flow: checkout exposes `due_rate`, `rate_pair`, and the included-fee fields before payment, while `GET /v1/movements` records `executed_rate`, `rate_pair`, and `rate_source` after execution. A quote is indicative; the movement or completed swap response is the historical execution record.

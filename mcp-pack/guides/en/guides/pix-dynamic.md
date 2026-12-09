---
title: "Dynamic PIX QR (COB and COBV)"
description: "Resolve and confirm generic BACEN dynamic PIX QR charges safely."
slug: en/guides/pix-dynamic
lang: en
source_url: https://docs.cbpayapp.com/en/guides/pix-dynamic
---
> **Environments:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

Dynamic PIX QRs are BACEN EMV BR Codes whose payload points to a bank
collection. CBPay supports both `cob` (immediate collection) and `cobv`
(collection with due date and possible discount, interest and fine). Scanning
is read-only; money moves only at confirm.

> **Important**
Dynamic references are one-time. Never invent a `provider_reference`, never
confirm without a successful scan, and never send a second payment after an
ambiguous post-insert response. Read the payout and scan again with a new
idempotency key only when the documented transient path says to.
```mermaid
sequenceDiagram
  participant I as Integrator
  participant C as CBPay
  participant B as Beneficiary bank
  I->>C: POST /v1/payouts/qr/scan
  C->>B: Resolve location + verify JWS
  B-->>C: ATIVA COB/COBV + txid + amount
  C-->>I: 200 scanned + provider_reference#txid
  I->>C: POST /v1/payouts/qr/confirm
  C->>B: Re-resolve + pay by DICT with txid
  B-->>C: final or transient result
  C-->>I: 202 completed/failed, or 502
```

## 1. Scan

Send the complete EMV payload (also called “copia e cola”) to the free scan
endpoint. For Brazil use `country: "BR"` and `currency: "BRL"`.

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts/qr/scan \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BR",
    "currency": "BRL",
    "qr_payload": "<complete BACEN EMV payload>"
  }'
```

Example `cobv` response:

```json
{
  "scan_id": "PIXSCAN-9F2C41AA0B7D3E55",
  "provider_reference": "<EMV>#txid=a1b2c3d4e5f6478890abcdef12345678",
  "beneficiary_name": "GV EVENTOS LTDA",
  "destination_account": "contato@eventos.com",
  "amount": "103.00",
  "currency": "BRL",
  "status": "scanned",
  "qr_type": "dynamic",
  "cob_type": "cobv",
  "due_date": "2030-01-15",
  "expires_at": "",
  "amount_mutable": false,
  "amount_breakdown": {
    "original": "100.00",
    "abatimento": "",
    "discount": "0.00",
    "interest": "1.00",
    "fine": "2.00",
    "final": "103.00"
  }
}
```

`provider_reference` is the scanned EMV payload plus the verified BACEN
transaction ID. Store and pass it unchanged to confirm. `cob` normally
returns the current amount and may return `expires_at`; `cobv` returns
`due_date` and the bank-calculated `amount_breakdown`.

### Amount rules

| Field | Meaning |
| --- | --- |
| `cob_type: "cob"` | Immediate charge. The current amount must be paid. |
| `cob_type: "cobv"` | Due-date charge. The final amount includes applicable discount, interest and fine. |
| `amount_mutable: false` | Confirm must match the resolved final amount exactly. |
| `amount_mutable: true` | The payer chooses a positive amount and must send it in confirm. |
| `due_date` | The BACEN due date, when supplied by COBV. |
| `expires_at` | Read-expiry for an immediate COB, when supplied. |

COBV is resolved using `DPP` equal to today in São Paulo. Version 1 does not
schedule a future payment. Only `ATIVA` and a current charge are payable.

## 2. Confirm

Confirm sends the scanned reference and an idempotency key. The server
re-resolves the location immediately before payment, verifies that the same
`txid` is still present, and pays the PIX key through DICT.

```bash
curl -X POST https://api.qbank.cl/platform/v1/payouts/qr/confirm \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "country": "BR",
    "currency": "BRL",
    "provider_reference": "<EMV>#txid=a1b2c3d4e5f6478890abcdef12345678",
    "amount": "103.00",
    "description": "Invoice 4231",
    "idempotency_key": "pixdyn-4231-20261206-01"
  }'
```

The successful response is a normal payout resource:

```json
{
  "payout_id": "8e2a1b0c-9d8e-7f60-5a4b-3c2d1e0f9a8b",
  "method": "qr",
  "country": "BR",
  "currency": "BRL",
  "local_amount": "103.00",
  "status": "completed",
  "status_code": "",
  "status_message": "",
  "created_at": "2026-12-06T22:00:00Z",
  "updated_at": "2026-12-06T22:00:02Z"
}
```

The account's normal settlement balance, FX rate and fixed fee apply. All
money fields are decimal strings; do not use binary floating point.

## Rail matrix

| Rail | Scan | Confirm | Rule |
| --- | --- | --- | --- |
| DICT-capable rail | Resolves COB/COBV and verifies the signed bank response | Pays by DICT with the resolved PIX key and `txid` | The `txid` travels with the cashout for beneficiary reconciliation. |
| Read-only dynamic rail | Resolves COB/COBV for display | Rejects with a rail error | A rail that cannot pass the COB `txid` must not pay the bare key. |

The integrator uses the same API contract and does not select a provider.
When the active rail cannot confirm a dynamic QR, show the rail error and
ask the payer to use a supported rail; do not strip `#txid` or pay the key
directly.

## Lifecycle, failures and safe recovery

Before the payout insert, structural errors (bad EMV, invalid location or
invalid `provider_reference`) return `400` and do not consume the idempotency
key. After the payout insert, a dynamic re-resolution failure is represented
as `202` with a pending payout; the sweep reconciles it to `failed` and
refunds the debit. A transient bank timeout is returned as `502` when the
final result is unknown.

| Situation | Response | Next action |
| --- | --- | --- |
| Invalid signature, expired, paid or removed charge | `400 invalid_qr_payload` | Do not confirm. Ask for a fresh QR. |
| Location cannot resolve temporarily | `502 payout_provider_failed` | Do not resend. Read the payout; if transient, scan again and use a new key. |
| Same location now has another `txid` | `202` pending then failed/refunded | Scan the QR again and confirm the new `provider_reference`. |
| Amount changed | Failed payout, refunded | Show the new amount from a fresh scan; use a new key. |
| Dynamic confirm without txid passthrough | `400 invalid_qr_payload` (pre-insert) | Use a compatible DICT/txid rail; do not retry the same key. Ask for a fresh QR only if the QR was corrupt. |

For any post-insert ambiguity, the client—not CBPay—decides when to retry.
Never re-enqueue or resend a money operation with the same key after a
timeout. A new key is valid only after a new scan establishes a new
`provider_reference`.

## KYT and reconciliation

Run KYT again using the `#txid` from the scanned reference before confirm.
Keep the scan evidence, resolved amount, COB/COBV type, due date, breakdown,
JWS key identifier and payout ID in your audit trail. Read the payout with
`GET /v1/payouts/{payoutID}` when the result is not terminal.

```bash
curl https://api.qbank.cl/platform/v1/payouts/<payoutID> \
  -H "Authorization: Bearer <token>"
```

## Errors

| HTTP | Code | Solution |
| ---: | --- | --- |
| 400 | `invalid_qr_payload` | Scan the complete EMV code again; do not construct a reference manually. |
| 400 | `invalid_request` | Send `country`, `currency` and the required `qr_payload`/reference fields. |
| 409 | `idempotency_conflict` | Keep the original key and payload; use a new key only for a new scan. |
| 422 | `core_rejected` | Read the failed payout; the debit was refunded. Resolve the returned business reason. |
| 400 | `invalid_qr_payload` | The active rail cannot carry the dynamic txid. This is rejected before insert and does not consume the idempotency key. Use a compatible DICT/txid rail; do not retry the same key. Ask for a fresh QR only if the QR was corrupt. |
| 502 | `payout_provider_failed` | Treat the result as unknown, read the payout, then follow the scan-again path. |

See the [central error catalog](https://docs.cbpayapp.com/en/errors) for authentication and account
errors.

## FAQ

#### What is the difference between COB and COBV?
COB is an immediate collection. COBV has a due date and the beneficiary bank
can calculate discount, interest and fine; pay the returned final amount.
#### Can I confirm directly from the QR string?
No. Dynamic confirm requires the exact `provider_reference` returned by scan,
including `#txid`. This proves that the reference was resolved and prevents
paying an unverified location.
#### Why does the amount change between scan and confirm?
The bank may recalculate a COBV amount for São Paulo's current DPP, or the
charge may have changed. Scan again and show the current final amount.
#### What should I do after a 502?
Do not repeat the confirm. Read the payout first. If it is pending or
unknown, wait for reconciliation. If the client must try again, scan again
and use a new idempotency key; never reuse a post-insert key blindly.
#### Why can a rail scan but not pay it?
A rail can read the collection but lack COB transaction-ID passthrough.
Confirming the naked PIX key would break reconciliation, so the rail rejects
it deliberately.
#### Can I pay a future COBV due date?
No. The current implementation resolves DPP as today in São Paulo. A future
scheduled payment is not supported.

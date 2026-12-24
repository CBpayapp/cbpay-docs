---
title: "Webhooks"
description: "Receive signed events in real time"
slug: en/webhooks
lang: en
source_url: https://docs.cbpayapp.com/en/webhooks
---
Webhooks notify your own HTTPS callback about your account's events,
cryptographically signed.
```mermaid
sequenceDiagram
    autonumber
    participant CB as CBPay
    participant App as Your HTTPS endpoint
    CB->>App: Signed POST (X-Webhook-Signature, X-Webhook-Event-ID)
    alt You answer 2xx in time
        App-->>CB: 200 OK
        Note over CB: Delivery complete
    else Timeout or error
        App-->>CB: 5xx / timeout
        CB->>App: Retry with backoff (up to 5 attempts)
        Note over App: The same event can arrive twice —<br/>deduplicate by X-Webhook-Event-ID
    end
```
## Create a subscription
```bash
curl -X POST https://api.qbank.cl/platform/v1/webhooks/subscriptions \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "event_type": "payout_status_changed",
    "callback_url": "https://api.myapp.com/webhooks/cbpay",
    "secret": "a-secret-of-at-least-16-chars"
  }'
```
- `event_type`: one of the events below, or `*` for all.
- `callback_url`: the HTTPS endpoint that receives the events. Rules:
  - `https://` only.
  - A **domain name**, not an IP address (a literal IP is rejected even when it is public).
  - Port **443** (the default) or **8443**.
  - No credentials in the URL (`https://user:password@…`).
  - The domain must resolve to public addresses: `localhost`, private networks and cloud-internal addresses are rejected — for local development use an [HTTPS tunnel](https://docs.cbpayapp.com/en/environment-testing#testing-webhooks-in-local-development).
  - Up to 2,048 characters.
- `secret`: at least 16 characters; used to sign every delivery. Stored
  encrypted and cannot be retrieved.

Creation errors:

| HTTP | `error` | `message` | Fix |
|---|---|---|---|
| 400 | `invalid_callback_url` | `callback_url must use https` | Use an `https://` URL |
| 400 | `invalid_callback_url` | `callback_url must use a hostname, not an IP address` | Use a domain name |
| 400 | `invalid_callback_url` | `callback_url port is not allowed: use 443 or 8443` | Serve your endpoint on port 443 or 8443 |
| 400 | `invalid_callback_url` | `callback_url userinfo is not allowed` | Remove the credentials from the URL |
| 400 | `invalid_callback_url` | `callback_url host is not allowed`, `callback_url private or loopback IP is not allowed`, `callback_url host must resolve to a public IP` or `callback_url host resolves to private or loopback IP` | Point the domain to a public address |
| 400 | `weak_secret` | `secret must be at least 16 characters` | Use a longer secret |
| 429 | `rate_limited` | `too many requests to this endpoint; slow down and retry after the time indicated in Retry-After` | Account credentials can create up to 20 subscriptions per minute and 60 per hour; wait for `Retry-After` |

The subscription receives **your account's** events. You can list active
subscriptions at any time:
```bash
curl https://api.qbank.cl/platform/v1/webhooks/subscriptions \
  -H "Authorization: Bearer <token>"
```
```json
{
  "page": 1,
  "page_size": 50,
  "subscriptions": [
    {
      "id": "5f3a…",
      "event_type": "payout_status_changed",
      "callback_url": "https://api.myapp.com/webhooks/cbpay",
      "status": "active",
      "created_at": "2026-07-01T12:00:00Z"
    }
  ]
}
```
## Disabling and reactivating a subscription
When a callback is no longer used, disable it instead of deleting it
(subscriptions are **never deleted**: they stay `disabled` and you can
reactivate them at any time):
```bash
curl -X PATCH https://api.qbank.cl/platform/v1/webhooks/subscriptions/5f3a… \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{ "status": "disabled" }'
```
```json
{
  "id": "5f3a…",
  "event_type": "payout_status_changed",
  "callback_url": "https://api.myapp.com/webhooks/cbpay",
  "status": "disabled",
  "created_at": "2026-07-01T12:00:00Z"
}
```
To reactivate it, same call with `{ "status": "active" }`.
- The toggle governs **future** events: a `disabled` subscription stops
  receiving new events, but deliveries **already queued** are still sent.
- It is **idempotent**: repeating the current status answers `200` with no
  change.
- You can only touch **your account's** subscriptions: a subscription of
  another account answers `404` (it is indistinguishable from an inexistent
  one).
| HTTP | `error` | Fix |
|---|---|---|
| 400 | `invalid_status` | Status must be `active` or `disabled` |
| 404 | `not_found` | The subscription does not exist or belongs to another account |
## Events
| Event | When it fires |
|---|---|
| `payin_credited` | A fiat collection was received and credited |
| `payin_expired` | An active collection (QR / checkout) expired or failed without receiving the payment |
| `payin_refunded` | A [refund](https://docs.cbpayapp.com/en/guides/refunds) of a card payin reached a final state (includes issuer-imposed chargebacks) |
| `payin_settlement_scheduled` | A card payin was confirmed (`credited`, `payin_credited` fired) and its balance was scheduled for a future `settle_at` (org-configured settlement delay). Emitted exactly once at payment confirmation; the balance becomes available when due |
| `payout_status_changed` | A payout changed state |
| `transfer_received` | The account received an internal transfer |
| `payroll_credited` | The organization credited a salary to the account balance (direct treasury credit) |
| `org_expense_credited` | The organization paid an operating expense to the account balance (direct treasury credit) |
| `referral_credited` | The organization paid a referrer closing to the payout account balance (referral commission for the period) |
| `rwa_subscription_completed` | Royalty tokens were subscribed with USDT (net + fee debited, tokens credited) |
| `rwa_distribution_credited` | A royalty distribution credited USDT pro-rata on the snapshot balance |
| `rwa_redeem_completed` | Royalty tokens were redeemed for USDT at the project subscription price |
| `rwa_bridge_out_completed` | Title burned in the ledger was minted on-chain to the holder wallet |
| `rwa_bridge_out_failed` | The on-chain mint failed; the title was refunded automatically |
| `rwa_bridge_in_credited` | An on-chain burn was detected confirmed and the title was credited back |
| `rwa_secondary_offer_open` | Title was locked for an internal bilateral RFQ sale |
| `rwa_secondary_offer_closed` | An offer was cancelled or expired; the locked title returned to the maker |
| `rwa_secondary_filled` | A taker accepted an offer; title and USDT crossed atomically |
| `crypto_deposit_credited` | An on-chain deposit was confirmed and credited |
| `crypto_deposit_held` | An incoming deposit was held due to sender risk ([screening](https://docs.cbpayapp.com/en/guides/screenings)) |
| `crypto_deposit_alert` | A deposit was credited but the sender shows high risk (informational) |
| `crypto_deposit_under_review` | A deposit entered compliance review (`held` or `credited`); redacted mirror without the risk verdict — subscribe to operate held deposits |
| `crypto_withdrawal_status_changed` | An on-chain withdrawal changed state |
| `banking_customer_status_changed` | A banking profile verification changed (your own or a registered third party's — `customer_kind` tells them apart) |
| `banking_operation_status_changed` | A bank payment changed state |
| `card_transaction` | A card purchase was authorized, annulled or adjusted |
| `card_status_changed` | A card changed state (including automatic freezes) |
| `card_stored` | A payer's card was tokenized and saved with consent ([stored cards](https://docs.cbpayapp.com/en/guides/payins#stored-cards)) |
| `stored_card_revoked` | A stored card credential was revoked (merchant-initiated charges stop working) |
| `subscription_status_changed` | A subscription on a stored card changed state (`active` / `paused` / `past_due` / `canceled`) |
| `kyc_verification_status_changed` / `kyb_verification_status_changed` | An identity verification changed state (including your own onboarding, with `self_onboarding: true`) |
| `kyc_link_completed` / `kyb_link_completed` | A hosted verification link was completed |
| `kyc_document_validated` / `kyb_document_validated` | OCR finished for a document uploaded through the API |
| `kyc_liveness_completed` | A liveness check was completed from a liveness link |
| `aml_screening_updated` | AML/CFT screening updates (result, cases, risk, reviewed transaction) |
| `risk_report_ready` | A [Qscore](https://docs.cbpayapp.com/en/guides/qscore) credit report finished generating (it carries the score and band) |
| `risk_score_changed` | The score of a monitored subject moved (re-evaluation after new bureau data) |
| `risk_monitoring_alert` | A monitored [Qscore](https://docs.cbpayapp.com/en/guides/qscore) subject triggered an alert: the score dropped below your threshold, new bureau records appeared, or records were removed |
| `risk_batch_completed` | A [batch](https://docs.cbpayapp.com/en/guides/qscore-batch) of Qscore reports finished processing (exactly one webhook per batch, with item counts — never per subject) |
| `risk_consent_granted` | A [consent link](https://docs.cbpayapp.com/en/guides/qscore-consents) was authorized by the holder — positive banking facts flow into the subject's credit file |
| `risk_consent_revoked` | A [consent link](https://docs.cbpayapp.com/en/guides/qscore-consents) was declined by the holder or revoked by your account |
| `wallet_deposit_received` | An on-chain deposit arrived at a [segregated wallet](https://docs.cbpayapp.com/en/guides/segregated-wallets) (does not touch the ledger) |
| `wallet_send_status_changed` | A send from a segregated wallet changed status |
| `wallet_key_exported` | A segregated wallet's private key was exported (security alert) |
| `wallet_external_movement` | On-chain movement of a segregated wallet that did not go through the platform (expected under `client` custody) |
| `wallet_key_compromise_suspected` | **Critical alarm**: external outflow from a `cbpay`-custody wallet — possible key compromise |
| `wallet_signature_created` | A signature proof was created with a segregated wallet (EIP-191 / TIP-191 message signing) |
| `wallet_linked` | An external wallet (`custody=client`) was linked to the account by a signed nonce challenge |
| `txn_review_status_changed` | An operation held by the [transactional firewall](https://docs.cbpayapp.com/en/guides/transaction-reviews) changed review state (`in_review` / `info_requested` / `pending_provider` / `released` / `rejected`) — `pending_provider` means a banking application is waiting with the banking provider and is not actionable; neutral payload, internal reasons never travel; a rejection can also come from the automatic deadline sweep (auto-rejection) |
| `review_dispatch_failed` | A card or banking application was approved but activation dispatch failed; the payload includes `event`, `review_id`, `kind`, `title` and `path`. Retry the original approve operation idempotently; do not create a new application |
| `corridor_status_changed` | A payment corridor changed availability (`operational` / `degraded` / `down`) — broadcast, see the [service status guide](https://docs.cbpayapp.com/en/service-status) |
| `balance_adjusted` | An administrator applied a manual credit or debit to a balance |
| `account_status_changed` | The account's administrative status changed (`active` / `blocked` / `closed`) |
| `member_security_event` | A security event of one of the account's users (sign-in, credential change, new factor, revoked session) |
| `admin_announcement` | A named organization administrator approved a localized plain-text announcement for this account |
| `warroom_outreach` | A named platform god sent a plain-text security notice to this account |

RWA payloads use exact decimal strings and include the operation identifier:

```json
{
  "event_type": "rwa_distribution_credited",
  "distribution_id": "66666666-6666-4666-8666-666666666666",
  "project_code": "RWA-MIN01",
  "period": "2026-Q4",
  "tokens": "890.000000",
  "share_usdt": "12.500000",
  "fee_usdt": "0.125000",
  "status": "completed"
}
```

Verify the signature and deduplicate by `X-Webhook-Event-ID`. A delivery is a notification, not a command: use the corresponding `GET` endpoint to reconcile.

### Payload of each event
```json payin_credited
{
  "payin_id": "9c2a…",
  "account_id": "ae8c…",
  "country": "BO",
  "currency": "BOB",
  "local_amount": "700.00",
  "fx_rate": "6.91",
  "usdt_credited": "100.302460",
  "fee": "1.000000",
  "idempotency_key": "order-10042"
}
```
```json payin_expired
{
  "payin_id": "567d…",
  "account_id": "ae8c…",
  "status": "expired",
  "country": "BO",
  "currency": "BOB",
  "local_amount": "60.99",
  "reference": "CBK7Q2M4XZ9P",
  "idempotency_key": "order-10042"
}
```
```json payin_refunded
{
  "refund_id": "3a7d…",
  "payin_id": "9f1c…",
  "account_id": "c57f…",
  "kind": "refund",
  "status": "completed",
  "currency": "USD",
  "local_amount": "40.00",
  "usdt_debited": "40.000000",
  "idempotency_key": "refund-order-8842",
  "receipt_url": "https://api.qbank.cl/platform/v1/payin-refunds/3a7d…/receipt"
}
```
```json payin_settlement_scheduled
{
  "payin_id": "8b3e…",
  "account_id": "ae8c…",
  "country": "US",
  "currency": "USD",
  "local_amount": "498.75",
  "fx_rate": "1.010202",
  "usdt_gross": "493.811881",
  "fee": "27.159654",
  "usdt_net": "466.652227",
  "status": "credited",
  "settle_at": "2026-08-12T14:08:33Z",
  "idempotency_key": "order-10042",
  "receipt_url": "https://api.qbank.cl/platform/v1/payins/8b3e…/receipt"
}
```
> **Note**
With a settlement delay configured, both webhooks fire **at payment
confirmation**: `payin_settlement_scheduled` first (the balance is
scheduled for `settle_at`) and then `payin_credited` (the payin is
confirmed, `status: credited`). What waits until `settle_at` is only the
balance availability — the payin response carries `settlement_pending:
true` while it is pending and `settled_at` once it lands.
`usdt_net` is the amount that will be credited when due (gross − fee).
Amounts may come back empty (`""`) on historical rows without gross/fee.
When `settle_at` arrives, the settlement worker credits the balance and
emits `payin_credited` (the existing flow, unchanged).
```json payout_status_changed
{
  "payout_id": "0d4f…",
  "account_id": "ae8c…",
  "country": "MX",
  "currency": "MXN",
  "local_amount": "1500.00",
  "usdt_amount": "85.714286",
  "total_debit": "86.014286",
  "status": "completed",
  "status_code": "",
  "status_message": "",
  "bank_reference": "00761123456",
  "receipt_url": "https://api.qbank.cl/platform/v1/payouts/0d4f…/receipt",
  "funds_debited": true,
  "compliance_pending": false,
  "predebit_failure": false,
  "idempotency_key": "payroll-2026-07-001"
}
```
While technical beneficiary screening is pending, a `payout_status_changed`
payload may carry `status: "pending"`, `status_code: "compliance_pending"`,
`compliance_pending: true` and `funds_debited: false`. It does not include
`receipt_url` because no debit or receipt exists yet.
After screening returns `process`, the same payout may emit additional durable
transition events while it is still `pending`:
- `status_code: "compliance_dispatch_pending"` means the debit/hold exists and
  `funds_debited: true`, but core dispatch has not completed.
- `status_code: "compliance_dispatching"` means the dispatch claim is active.
- `status_code: "core_unreachable"` means dispatch or local settlement is
  ambiguous and reconciliation is pending; do not create a second payout.
Use `X-Webhook-Event-ID` to deduplicate each delivery, but do not assume one
event per payout: the platform persists these status revisions and later emits
the terminal `completed` or `failed` event. Terminal events carry the normal
receipt fields; a failed payout refunds the exact debit.
```json txn_review_status_changed
{
  "account_id": "ae8c…",
  "review_id": "7a3f…",
  "kind": "payout",
  "resource_id": "0d4f…",
  "status": "info_requested",
  "previous_status": "in_review",
  "amount": "1500.00",
  "asset": "USD"
}
```
```json transfer_received
{
  "transfer_id": "77b1…",
  "from_account_id": "389d…",
  "to_account_id": "ae8c…",
  "asset": "USDT",
  "amount": "25.000000",
  "description": "Expense split",
  "created_at": "2026-07-06T20:10:00Z"
}
```
```json crypto_deposit_credited
{
  "account_id": "ae8c…",
  "chain": "tron",
  "asset": "USDT",
  "tx_id": "b1946ac9…",
  "event_index": 0,
  "amount": "499.000000",
  "fee": "1.000000",
  "from_address": "TDonor…",
  "deposit_id": "a1b2…",
  "receipt_url": "https://api.qbank.cl/platform/v1/crypto/deposits/a1b2…/receipt"
}
```
```json crypto_deposit_held
{
  "account_id": "ae8c…",
  "hold_id": "c1d2e3f4…",
  "chain": "tron",
  "asset": "usdt",
  "tx_id": "8a5b3c…",
  "event_index": 1,
  "amount": "250.000000",
  "from_address": "TDonor…",
  "risk": "Severe",
  "status": "held"
}
```
```json crypto_deposit_alert
{
  "account_id": "ae8c…",
  "chain": "tron",
  "asset": "usdt",
  "tx_id": "9c6d4e…",
  "event_index": 0,
  "risk": "High",
  "status": "credited"
}
```
```json crypto_deposit_under_review
{
  "account_id": "ae8c…",
  "hold_id": "c1d2e3f4…",
  "chain": "tron",
  "asset": "usdt",
  "tx_id": "8a5b3c…",
  "event_index": 1,
  "amount": "250.000000",
  "from_address": "TDonor…",
  "status": "held"
}
```
```json crypto_withdrawal_status_changed
{
  "withdrawal_id": "5e8c…",
  "account_id": "ae8c…",
  "chain": "tron",
  "asset": "USDT",
  "tx_id": "7d3f01aa…",
  "status": "completed",
  "amount": "100.000000",
  "idempotency_key": "wd-2026-09-0042"
}
```
```json banking_customer_status_changed
{
  "account_id": "ae8c…",
  "customer_id": "9f2b…",
  "customer_kind": "third_party",
  "third_party_id": "77aa…",
  "kyc_status": "approved",
  "raw_status": "READY_FOR_MODERATION",
  "feedback_note": "Documents received",
  "feedback_source": "provider"
}
```
In `banking_customer_status_changed`, `customer_kind` tells your own
profile (`self`) apart from a third party you registered (`third_party`,
with its `third_party_id` — the same id as `GET /v1/banking/third-parties/{id}`).
The optional `raw_status`, `feedback_note`, and `feedback_source` fields carry
the provider's raw moderation state and note. `feedback_source` is
`provider`, `ours`, or `none`; use `kyc_status` for the normalized lifecycle.
```json banking_operation_status_changed
{
  "account_id": "ae8c…",
  "operation_id": "7e8a…",
  "status": "completed",
  "direction": "in",
  "amount": "80.00",
  "currency": "EUR",
  "payment_rail": "SEPA_INSTANT",
  "purpose": "banking_eur",
  "reference": "CJ-DEP-001"
}
```
```json card_transaction
{
  "account_id": "ae8c…",
  "card_id": "3c2b…",
  "transaction_id": "5e4d…",
  "status": "authorized",
  "amount_usdt": "16.170000",
  "merchant": "AMZN Mktp"
}
```
```json card_status_changed
{
  "account_id": "ae8c…",
  "card_id": "3c2b…",
  "status": "frozen",
  "reason": "monthly_fee_unpaid"
}
```
```json card_stored
{
  "stored_card_id": "a9b8…",
  "account_id": "ae8c…",
  "payer_reference": "payer@email.com",
  "brand": "VISA",
  "last4": "1234",
  "country": "BO",
  "currency": "BOB",
  "seed_payin_id": "9c2a…"
}
```
```json stored_card_revoked
{
  "stored_card_id": "a9b8…",
  "account_id": "ae8c…",
  "payer_reference": "payer@email.com",
  "brand": "VISA",
  "last4": "1234"
}
```
```json subscription_status_changed
{
  "subscription_id": "4f1e…",
  "account_id": "ae8c…",
  "stored_card_id": "a9b8…",
  "status": "past_due",
  "period": 3,
  "next_charge_at": "2026-08-01T12:00:00Z",
  "payer_reference": "payer@email.com",
  "reason": "dunning_exhausted",
  "failed_attempts": 3
}
```
```json kyc_verification_status_changed
{
  "account_id": "ae8c…",
  "kind": "kyc",
  "event": "approved",
  "submission_id": "c3d4…",
  "external_customer_id": "cust_789",
  "status": "approved",
  "risk_band": "low",
  "decision": "approved",
  "decision_source": "auto"
}
```
When the event carries a final decision (`approved`, `rejected` or
`changes_requested`), the payload includes `decision_source`: `"auto"` if the
automatic decision engine resolved it (clean applications are approved in
seconds without human intervention), `"admin"` if a compliance officer decided
it from the review console. The field is omitted for older submissions without
engine data.
```json kyb_link_completed
{
  "account_id": "ae8c…",
  "kind": "kyb",
  "event": "link_completed",
  "link_id": "b2c3…",
  "submission_id": "d4e5…",
  "external_customer_id": "cust_456",
  "status": "completed"
}
```
```json kyc_document_validated
{
  "account_id": "ae8c…",
  "kind": "kyc",
  "submission_id": "c3d4…",
  "external_customer_id": "cust_789",
  "category": "identity",
  "outcome": "MATCH",
  "score": 0.97,
  "summary": "Document matches the submitted identity"
}
```
```json kyc_liveness_completed
{
  "account_id": "ae8c…",
  "kind": "kyc",
  "submission_id": "c3d4…",
  "external_customer_id": "cust_789",
  "outcome": "PASS",
  "passed": true
}
```
```json aml_screening_updated
{
  "account_id": "ae8c…",
  "screening_event": "compliance_risk_changed",
  "customer_id": "cus_8f2e…",
  "data": { "risk_level": "high" }
}
```
```json wallet_deposit_received
{
  "wallet_id": "b7e3…",
  "account_id": "ae8c…",
  "chain": "tron",
  "asset": "USDT",
  "tx_id": "b1946ac9…",
  "amount_raw": "125000000",
  "from_address": "TDonor…"
}
```
```json wallet_send_status_changed
{
  "send_id": "9c8b…",
  "wallet_id": "b7e3…",
  "account_id": "ae8c…",
  "chain": "tron",
  "asset": "USDT",
  "tx_id": "b1946ac9…",
  "status": "completed",
  "amount_raw": "25500000",
  "idempotency_key": "send-0042"
}
```
```json wallet_key_exported
{
  "wallet_id": "b7e3…",
  "account_id": "ae8c…",
  "chain": "tron",
  "asset": "USDT",
  "address": "TRmSZRaMAqLEevAdGwo3R43bRBXamWR5bd"
}
```
```json wallet_external_movement
{
  "wallet_id": "b7e3…",
  "account_id": "ae8c…",
  "chain": "tron",
  "asset": "USDT",
  "direction": "out",
  "tx_id": "9a3c1e5f…",
  "amount_raw": "25000000",
  "custody": "client"
}
```
```json wallet_key_compromise_suspected
{
  "wallet_id": "b7e3…",
  "account_id": "ae8c…",
  "chain": "tron",
  "asset": "USDT",
  "direction": "out",
  "tx_id": "9a3c1e5f…",
  "amount_raw": "25000000",
  "custody": "cbpay"
}
```
```json wallet_signature_created
{
  "proof_id": "c41d…",
  "account_id": "ae8c…",
  "wallet_id": "b7e3…",
  "chain": "eth",
  "address": "0x71C7656EC7ab88b098defB751B7401B5f6d8976F",
  "purpose": "wallet_ownership",
  "proof_code": "G9f2c…",
  "verify_url": "https://api.qbank.cl/platform/v1/public/signature-proofs/G9f2c…"
}
```
```json wallet_linked
{
  "link_id": "d52e…",
  "account_id": "ae8c…",
  "chain": "eth",
  "address": "0x71C7656EC7ab88b098defB751B7401B5f6d8976F",
  "proof_id": "c41d…"
}
```
```json risk_report_ready
{
  "report_id": "9f1c…",
  "subject_id": "6aa2…",
  "doc_id": "76.123.456-7",
  "country": "CL",
  "subject_type": "person",
  "score": 712,
  "band": "B",
  "verify_code": "Q9f1c2e7a5b6d4c8e9a0f1d2b3c4d5e6f0123456789ab"
}
```
```json risk_score_changed
{
  "subject_id": "6aa2…",
  "report_id": "9f1c…",
  "old_score": 688,
  "new_score": 712,
  "old_band": "C",
  "new_band": "B"
}
```
```json risk_monitoring_alert
{
  "monitoring_id": "7c9e2f14-5b6a-4c8d-9e1f-3a7b5c2d8e91",
  "subject_id": "8f5fb0d2-1d45-4a0e-9d5c-2d39f2b7a112",
  "doc_id": "12.345.678-5",
  "country": "CL",
  "subject_type": "person",
  "triggers": ["score_drop_below", "new_records"],
  "score": 487,
  "previous_score": 512,
  "band": "D",
  "record_count": 3,
  "detected_at": "2026-08-08T18:41:12Z",
  "new_records": [
    {
      "source": "res_chile",
      "record_type": "debt_collection",
      "reported_at": "2026-08-05T00:00:00Z",
      "amount": "450000",
      "currency": "CLP",
      "status": "open"
    }
  ]
}
```
```json risk_batch_completed
{
  "batch_id": "b7f2c1a4-3e5d-4f8a-9c2b-1d0e6a8f4c5d",
  "status": "completed_with_errors",
  "total_items": 4,
  "succeeded_items": 3,
  "failed_items": 1,
  "country": "CL",
  "purpose": "credit_evaluation"
}
```
```json risk_consent_granted
{
  "consent_id": "c3a1e9b2-7f4d-4c8a-9e1b-2a5c6d7e8f9a",
  "subject_id": "s8b2c4d6-1e3f-4a5b-9c7d-8e9f0a1b2c3d",
  "country": "CL",
  "doc_id": "76123456-8",
  "subject_type": "person",
  "purpose": "credit_evaluation",
  "status": "granted",
  "previous_status": "pending",
  "holder_name": "Maria Jose Contreras Soto",
  "openfinance_link_id": "9f1a2b3c-4d5e-4f6a-8b9c-0d1e2f3a4b5c",
  "granted_at": "2026-08-09T15:42:10Z"
}
```
```json risk_consent_revoked
{
  "consent_id": "c3a1e9b2-7f4d-4c8a-9e1b-2a5c6d7e8f9a",
  "subject_id": "s8b2c4d6-1e3f-4a5b-9c7d-8e9f0a1b2c3d",
  "country": "CL",
  "doc_id": "76123456-8",
  "subject_type": "person",
  "purpose": "credit_evaluation",
  "status": "revoked",
  "previous_status": "granted",
  "revoked_at": "2026-08-11T09:05:33Z"
}
```
```json corridor_status_changed
{
  "flow": "payout",
  "country": "VE",
  "currency": "VES",
  "method": "bank_transfer",
  "status": "down",
  "previous_status": "operational",
  "since": "2026-07-24T22:10:00Z",
  "reason": "consecutive infrastructure failures"
}
```
```json balance_adjusted
{
  "account_id": "ae8c…",
  "asset": "USDT",
  "amount": "25.000000",
  "direction": "credit",
  "reason": "goodwill credit",
  "available": "1025.000000",
  "held": "0.000000"
}
```
```json account_status_changed
{
  "account_id": "ae8c…",
  "status": "blocked",
  "previous_status": "active"
}
```
```json member_security_event
{
  "account_id": "ae8c…",
  "member_id": "3f7b…",
  "event_type": "password_changed"
}
```
For account-scoped subscriptions, `ip` and `user_agent` are intentionally
redacted. Organization-wide security views retain the forensic `user_agent`
and the resolved actor IP fields (`actor_ip`, `actor_ip_source`) for admin
audit; those admin-only fields are not part of the public webhook contract.
In `payout_status_changed`, a technical-screening update can be `pending`
before any debit. Final updates are `completed` or `failed` (with `failed`,
the debit has already been refunded by the time you receive the event).
`crypto_withdrawal_status_changed` uses `completed` or `failed`.
For `payout_status_changed`, `status_code` and `status_message` are the
normalized outcome reported by the core. `status_message` may be empty when
the rail provides no additional detail; it is scrubbed before delivery and
never contains an upstream provider identity.
### Pre-debit terminal failures
If screening fails before the debit path, the event can be terminal
`status: "failed"` with `predebit_failure: true` and
`funds_debited: false`; `receipt_url` is omitted. A post-debit failure is
different: its exact debit is refunded before the terminal event. The platform
can also persist non-terminal transition revisions, so one payout may produce
more than one `payout_status_changed` delivery; deduplicate by
`X-Webhook-Event-ID` and do not create a second payout.
## Delivery format
Every delivery is a JSON `POST` with these headers:
| Header | Content |
|---|---|
| `X-Webhook-Event` | Event type |
| `X-Webhook-Event-ID` | Unique event ID |
| `X-Webhook-Delivery-ID` | This delivery's ID (changes across retries) |
| `X-Webhook-Timestamp` | Unix timestamp (seconds, UTC) |
| `X-Webhook-Signature` | Original V1 HMAC signature (see below) |
| `X-Webhook-Signature-V2` | V2 HMAC signature (see below) |
## Verify the signatures
CBPay sends both signature headers on every platform webhook delivery. V1
remains valid and continues to be sent, so adopting V2 is not a breaking
change. New integrations should verify V2 first and keep the V1 fallback
while migrating existing receivers.

| Header | Signed input |
|---|---|
| `X-Webhook-Signature` (V1) | `timestamp + "." + raw_body` |
| `X-Webhook-Signature-V2` | `timestamp + "." + event_type + "." + event_id + "." + raw_body` |

Both inputs use the `X-Webhook-Timestamp`, `X-Webhook-Event` and
`X-Webhook-Event-ID` values from the same request where applicable. The
result is lowercase hexadecimal HMAC-SHA256 using the subscription secret.
V2 binds the event type and event ID to the signature, so do not take those
values from a re-serialized JSON payload. `X-Webhook-Delivery-ID` is for
delivery traceability; deduplicate by `X-Webhook-Event-ID`.
```javascript Node.js
const crypto = require("crypto");
function timingSafeHexEqual(provided, expected) {
  const a = Buffer.from(provided, "hex");
  const b = Buffer.from(expected, "hex");
  return a.length === b.length && crypto.timingSafeEqual(a, b);
}
function verifyWebhook(req, secret) {
  const ts = req.headers["x-webhook-timestamp"];
  const signatureV2 = req.headers["x-webhook-signature-v2"];
  const signatureV1 = req.headers["x-webhook-signature"];
  const useV2 = Boolean(signatureV2);
  const provided = useV2 ? signatureV2 : signatureV1;
  if (!ts || !provided || !req.rawBody) return false;
  const prefix = useV2
    ? `${ts}.${req.headers["x-webhook-event"]}.${req.headers["x-webhook-event-id"]}.`
    : `${ts}.`;
  const expected = crypto
    .createHmac("sha256", secret)
    .update(Buffer.concat([Buffer.from(prefix), req.rawBody]))
    .digest("hex");
  return timingSafeHexEqual(provided, expected);
}
```
```python Python
import hashlib, hmac
def verify_webhook(headers, raw_body: bytes, secret: str) -> bool:
    ts = headers["X-Webhook-Timestamp"]
    sig_v2 = headers.get("X-Webhook-Signature-V2", "").strip()
    if sig_v2:
        event_type = headers["X-Webhook-Event"]
        event_id = headers["X-Webhook-Event-ID"]
        signed = b".".join(
            (ts.encode(), event_type.encode(), event_id.encode(), raw_body)
        )
        signature = sig_v2
    else:
        signed = ts.encode() + b"." + raw_body
        signature = headers.get("X-Webhook-Signature", "").strip()
    expected = hmac.new(secret.encode(), signed, hashlib.sha256).hexdigest()
    return bool(signature) and hmac.compare_digest(signature.lower(), expected)
```
> **Important**
Compute the HMAC over the **raw body** (bytes as received), not over
re-serialized JSON. Reject old timestamps (> 5 minutes) to prevent replay.
## Retries and idempotency
- Your endpoint must respond **2xx** within the timeout; anything else is
  retried.
- Up to **5 attempts** with incremental backoff:
| Attempt | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| Approx. wait | immediate | ~5s | ~20s | ~45s | ~80s |
- Use `X-Webhook-Event-ID` to deduplicate: the same event can arrive more
  than once (at-least-once delivery).
- If all 5 attempts fail the event is not resent — recover the state with
  the resource's `GET` (which is why no flow should depend ONLY on the
  webhook).
- Each delivery connects only to the public addresses your domain resolves to at that moment. If the domain stops resolving to a public address, the attempt fails and is retried like any other error.
- Redirects are not followed: a `3xx` answer counts as a failed attempt. Register the final URL.
### Your idempotency key comes back in the payload
When the event comes from an operation you created with an
`idempotency_key` (a payout, a card payin, a crypto withdrawal, a
segregated-wallet send, a refund…), the payload carries it back as
`idempotency_key` — reconcile the notification against your own reference
without an extra GET.
- It is **optional**: present only when the original request carried a
  non-empty key, and omitted otherwise. Operations created by the platform
  itself never expose an internal key.
- Covered events: `payout_status_changed`, `payin_credited`,
  `payin_settlement_scheduled`, `payin_expired`, `payin_refunded`,
  `crypto_withdrawal_status_changed` and `wallet_send_status_changed`.
  `transfer_received` does not carry it.
- The payin resource also returns it on `GET /v1/payins/{id}`.
## Best practices
- Respond `200` immediately and process in the background.
- Log the `X-Webhook-Delivery-ID` for traceability.
- Don't rely solely on webhooks for critical states: you can always query
  the object by API (`GET /v1/payouts/{id}`, etc.).
## `banking_virtual_iban_inbound`
This event reports an inbound EUR transfer received by an owned virtual IBAN.
The event is normalized before delivery; consumers should deduplicate by the
event ID and fetch the banking operation or virtual account when they need the
latest state. The event does not expose an upstream provider identity.
## `admin_announcement`
This account-scoped event is emitted when an organization administrator's
approved broadcast reaches the account notification channel. It is plain
localized text, never HTML:
```json
{
  "broadcast_id": "4f8a1b2c-3d4e-5f60-7a8b-9c0d1e2f3a4b",
  "subject": "Scheduled maintenance",
  "body": "Some services will be read-only on 2026-09-20 from 02:00 UTC."
}
```
The event is delivered only to the account selected by the campaign. It can
be received through an account webhook subscription and the account event
stream; deduplicate deliveries by `X-Webhook-Event-ID`.
## `dispute_status_changed`
See the [disputes guide](https://docs.cbpayapp.com/en/guides/disputes) for the signed payload and transitions.
Local-fiat payins use the existing webhook family: `payin_credited` carries `credit_asset`/`fiat_credited`; `payin_refunded` carries `debited_asset`/`debited_amount`.
## Support ticket events
The following events are delivered to both account and organization audiences. Payloads contain identifiers and state only; message bodies, internal notes and attachment bytes never travel in an event. Verify the signature and deduplicate by event ID.
| Event | Payload additions |
|---|---|
| `support_ticket_created` | `ticket_id`, `number`, `status`, `account_id`, `category`, `priority`, `kind`, `resource_id`, `subject` |
| `support_ticket_message` | The ticket identifiers plus `from: account` or `from: admin` |
| `support_ticket_updated` | The ticket identifiers plus `change: status`, `priority`, `assigned` or `attachment`, plus `assigned_admin_id` |
```json
{
  "ticket_id": "11111111-1111-4111-8111-111111111111",
  "number": "SUP-2026-000123",
  "status": "open",
  "account_id": "22222222-2222-4222-8222-222222222222",
  "category": "delay",
  "priority": "high",
  "kind": "payout",
  "resource_id": "33333333-3333-4333-8333-333333333333",
  "subject": "Payout is delayed"
}
```

## `warroom_outreach` payload
This account-scoped event is a plain-text security notice sent by a named platform god. It contains the subject, the body after the fixed anti-phishing warning, the sender label and the UTC emission time:

```json
{
  "subject": "Security notice",
  "body": "Security notice from your platform team. We will never ask for passwords, codes or transfers in a message.\n\nPlease review the sign-in activity.",
  "from": "platform security team",
  "at": "2026-11-07T16:11:54Z"
}
```
The body is text-only; HTML is rejected before delivery. Verify the webhook signature and deduplicate by `X-Webhook-Event-ID`.

---
title: "Transaction reviews"
description: "Query and respond to transactional firewall reviews on your money operations"
slug: en/guides/transaction-reviews
lang: en
source_url: https://docs.cbpayapp.com/en/guides/transaction-reviews
---
When your organization has the **transactional firewall** enabled, some money operations (payouts, crypto withdrawals, payins or banking transfers) may be **held for manual review** before they execute — and if your organization also enabled **application review**, creating a banking profile, registering a banking third party or issuing a card can be held the same way. This guide shows you how to query those reviews and respond when information is requested.

> **Note**
Integration testing? In the test environment (`https://cryptobank.qbank.cl/platform`, `pk_test_` keys) the firewall behaves exactly like production once your org enables it. Details in [Environments and testing](https://docs.cbpayapp.com/en/environment-testing).
## What you'll see

When one of your operations is held:

1. **Its status changes to `in_review`** — the operation does not execute yet. The `POST` that created it responds **`202 Accepted`** with a `review_id`.
2. **You receive a webhook** `txn_review_status_changed` with the new status.
3. **If information is requested**, you receive an email with the reason and a link to upload documents.

> **Note**
**This is normal.** The transactional firewall is a control layer your organization enabled to meet compliance policies. Most reviews resolve within minutes or hours.
## List your reviews

List your operations that are or were under review:

```bash
curl "https://api.qbank.cl/platform/v1/me/txn-reviews?from=2026-07-01&to=2026-08-06" \
  -H "Authorization: Bearer pk_..."
```

Response:

```json
{
  "reviews": [
    {
      "id": "7a3f2b1c-0000-4000-8000-000000000001",
      "kind": "payout",
      "resource_id": "8b4c3d2e-1111-4111-8111-111111111111",
      "status": "info_requested",
      "amount_label": "1500.00",
      "asset": "USD",
      "country": "MX",
      "method": "spei",
      "counterparty": "Juan Pérez",
      "info_request": "Please upload the invoice that justifies this payment",
      "info_requested_at": "2026-08-06T15:20:00Z",
      "created_at": "2026-08-06T14:32:00Z",
      "updated_at": "2026-08-06T15:20:00Z"
    }
  ],
  "page": 1,
  "page_size": 50,
  "total": 1
}
```

When `status` is `info_requested`, the portal shows the request date from
`info_requested_at` in the review card. The remediation window is 24 hours
from that timestamp: the card shows the remaining time while it is open and
marks it as expired after the deadline. If no information request is active,
`info_requested_at` is omitted rather than reported with a fabricated date.

### Filters

- `?status=` — `in_review`, `info_requested`, `pending_provider`, `released`, `rejected`, `dispatch_failed` or `all` (empty = open: `in_review` + `info_requested`). `pending_provider` means a banking application was submitted to the banking provider and is waiting on that provider; it is not actionable. `dispatch_failed` lists released reviews whose post-approval dispatch failed while the underlying resource remains actionable. For account-scoped requests without `kind`, it applies only to `banking_application` and `card_application`. Any other value ⇒ `400 invalid_status`.
- A released payout, payin or crypto withdrawal whose underlying resource is already terminal (`completed`, `failed`, `credited`, `rejected` or `expired`) is not actionable: it is excluded from the default queue, `dispatch_failed` results and queue counts, with `needs_action` and `dispatch_failed` set to `false`. Use `status=all` to keep the full history. Banking and application reviews remain actionable.
- `?from=` / `?to=` — date range (`YYYY-MM-DD`, organization timezone, both inclusive). Invalid date ⇒ `400 invalid_range`.
- `?page=` / `?page_size=` — pagination (default 50, max 200).

The account inbox includes `pending_provider` so the account can follow the
submission. The organization queue excludes it by default because the next
step belongs to the banking provider. Use `status=pending_provider` on either
surface, or on the export endpoint, when you need the waiting cases. Actions
on a `pending_provider` review return `409`; do not resubmit the application.

## Review detail

```bash
curl https://api.qbank.cl/platform/v1/me/txn-reviews/7a3f2b1c-0000-4000-8000-000000000001 \
  -H "Authorization: Bearer pk_..."
```

Response:

```json
{
  "review": {
    "id": "7a3f2b1c-0000-4000-8000-000000000001",
    "kind": "payout",
    "resource_id": "8b4c3d2e-1111-4111-8111-111111111111",
    "status": "info_requested",
    "amount_label": "1500.00",
    "asset": "USD",
    "country": "MX",
    "method": "spei",
    "counterparty": "Juan Pérez",
    "info_request": "Please upload the invoice that justifies this payment",
    "info_requested_at": "2026-08-06T15:20:00Z",
    "files": [
      {
        "id": "f1e2d3c4-0000-4000-8000-0000000000aa",
        "review_id": "7a3f2b1c-0000-4000-8000-000000000001",
        "file_name": "invoice-221.pdf",
        "content_type": "application/pdf",
        "size_bytes": 482110,
        "uploaded_by": "account",
        "created_at": "2026-08-06T15:40:00Z"
      }
    ],
    "created_at": "2026-08-06T14:32:00Z",
    "updated_at": "2026-08-06T15:40:00Z"
  }
}
```

The detail uses the same `info_requested_at` timestamp shown in the review
list. It is an RFC 3339 timestamp for the latest information request and is
absent when there is no active request. A new request resets the 24-hour
remediation window; uploading evidence returns the review to `in_review`.

A review belonging to another account answers `404 not_found` (never `403`, so existence is not leaked). When the review was rejected, the detail includes `decision_note` (the same text as the rejection email) and `decided_at`.

> **Important**
**The internal reason is never exposed.** For security and to avoid compromising compliance investigations, the end-user view only shows the status and the information request message — never the internal hold reason or team notes.
## Review statuses

| Status | Meaning | What to do |
|---|---|---|
| `in_review` | The operation is being reviewed by the compliance team | Wait — no action needed |
| `info_requested` | You were asked for additional information | Upload the requested documents as soon as possible |
| `pending_provider` | A banking application was submitted to the banking provider and is waiting for its result | Wait for the provider result; no action is required |
| `released` | The review approved the operation | The operation already executed (or is on its way) — for an application, the banking profile or card was created |
| `rejected` | The review rejected the operation | The operation was cancelled; any held funds were returned to your balance — and a rejected application refunds its fee |
| `dispatch_failed` | An application was approved, but its activation dispatch failed | Do not submit a new application. Inspect `dispatch_error`, then retry the same approve operation with the original idempotency key |

> **Note**
**Automatic rejection by deadline.** If your organization configured a review deadline, a review nobody decides within that window (counted from its last status change — uploading evidence resets the clock) is **automatically rejected** by an hourly sweep: the operation is cancelled, held funds return to your balance, and you receive the same email and `txn_review_status_changed` webhook as with a manual rejection. On the detail, the `decision_note` carries the standard deadline notice. **Application reviews are never auto-rejected**: a held banking or card application always waits for a human decision, with no deadline.
## Held applications (banking and cards)

If your organization enabled **application review** (two separate toggles, one for banking and one for cards), these requests can also be held before they are processed:

- `POST /v1/banking/customer` — opening your own banking profile
- `POST /v1/banking/third-parties` — registering a third party for banking
- `POST /v1/cards` — issuing a card (virtual or physical)

A held application answers **`202 Accepted`** instead of `201`:

```json
{
  "status": "in_review",
  "kind": "card_application",
  "review_id": "7a3f2b1c-0000-4000-8000-000000000001",
  "message": "application received; it is pending review by our compliance team"
}
```

A retry with the same `idempotency_key` returns the same `202` payload with `idempotency_hit: true` — it never opens a second review.

- **The application fee is charged when the application is held.** If the review is rejected, the fee is **automatically refunded**; if it is approved, the profile or card is created at that moment.
- **Follow the result** with the webhook `txn_review_status_changed` (`kind` will be `banking_application` or `card_application`) or by polling `GET /v1/me/txn-reviews`.
- The review can also request information (`info_requested`) — upload documents exactly like with a transactional review.

## Upload documents when asked

If your review is in `info_requested`, upload the supporting files. The body is the **raw file binary**, the filename travels in the `name` query param and the type in the `Content-Type` header:

```bash
curl -X POST "https://api.qbank.cl/platform/v1/me/txn-reviews/7a3f2b1c-0000-4000-8000-000000000001/files?name=invoice-221.pdf" \
  -H "Authorization: Bearer pk_..." \
  -H "Content-Type: application/pdf" \
  --data-binary "@invoice-221.pdf"
```

`201` response — uploading a file moves the review **back to `in_review`** so the team re-evaluates it:

```json
{
  "file": {
    "id": "f1e2d3c4-0000-4000-8000-0000000000aa",
    "review_id": "7a3f2b1c-0000-4000-8000-000000000001",
    "file_name": "invoice-221.pdf",
    "content_type": "application/pdf",
    "size_bytes": 482110,
    "uploaded_by": "account",
    "created_at": "2026-08-06T15:40:00Z"
  },
  "status": "in_review"
}
```

**Limits:**
- Allowed types: PDF, PNG, JPEG, WEBP, TXT, CSV, DOC(X), XLS(X) — validated by the `Content-Type` header.
- Max size: **50 MB** per file.
- Max **20 files** per review.

### Directed document requests

When the review detail includes `requested_documents`, those are the documents
still pending from the account. Upload with the matching `category` query
parameter:

```bash
curl -X POST "https://api.qbank.cl/platform/v1/me/txn-reviews/7a3f2b1c-0000-4000-8000-000000000001/files?name=bank-statement.pdf&category=bankStatement" \
  -H "Authorization: Bearer pk_..." \
  -H "Content-Type: application/pdf" \
  --data-binary "@bank-statement.pdf"
```

While any requested category is still pending, omitting `category` or sending
a category that is not pending returns `400 invalid_category` with
`category must be one of the requested documents for this review: ...`.
The server returns the current pending list in that message. Once every
requested category has been covered, additional files with any valid banking
category are accepted. `bankStatement` means a bank statement (extracto
bancario); it is not relabeled.

## Submit requested data

For a banking or card application, an administrator can request typed data in
addition to documents. The review detail returns the closed
`requested_fields` list. Complete only those keys; the portal validates each
value before sending it:

```bash
curl -X POST "https://api.qbank.cl/platform/v1/me/txn-reviews/7a3f2b1c-0000-4000-8000-000000000001/fields" \
  -H "Authorization: Bearer pk_..." \
  -H "Content-Type: application/json" \
  -d '{
    "fields": {
      "first_name": "Juan",
      "nationality": "CL",
      "address": {
        "line1": "Avenida Siempre Viva 123",
        "city": "Santiago",
        "country": "CL"
      }
    }
  }'
```

The response lists both `fields_submitted` and `fields_remaining`:

```json
{
  "fields_submitted": ["first_name", "nationality", "address"],
  "fields_remaining": [],
  "status": "in_review"
}
```

The first submission moves the review from `info_requested` back to
`in_review`; later submissions add evidence. The values are stored only on
this review and are merged into its application checklist and approval
request. They never modify the account's KYC/KYB record. A value outside
`requested_fields` returns `400 field_not_requested`; a value with the wrong
type returns `400 invalid_field_value`. Supported types include text, email,
phone, ISO country, `YYYY-MM-DD` date, positive USD amount, yes/no, address,
three-letter currency, vIBAN purpose, and card catalog codes. For cards,
`occupation` and `kind_of_business` must be catalog codes, not display labels.

You can submit data while the review is `info_requested`, or while it is
`in_review` after a previous request for information. If the review does not
belong to your account, the API returns `404 not_found`.

## Download your own files

```bash
curl "https://api.qbank.cl/platform/v1/me/txn-reviews/7a3f2b1c-0000-4000-8000-000000000001/files/f1e2d3c4-0000-4000-8000-0000000000aa" \
  -H "Authorization: Bearer pk_..." \
  -o invoice-221.pdf
```

Returns the raw binary with its original `Content-Type` (files from other accounts answer `404 not_found`).

## Webhook `txn_review_status_changed`

Whenever the status of one of your reviews changes, you receive this webhook.
For banking applications, `pending_provider` is also a possible status in the
account response and webhook payload: it means the case is with the banking
provider, not that the account must act.

```json
{
  "event": "txn_review_status_changed",
  "account_id": "ae8cf540-1234-5678-9abc-def012345678",
  "review_id": "7a3f2b1c-0000-4000-8000-000000000001",
  "kind": "payout",
  "resource_id": "8b4c3d2e-1111-4111-8111-111111111111",
  "status": "released",
  "previous_status": "in_review",
  "amount": "1500.00",
  "asset": "USD",
  "timestamp": "2026-08-06T16:30:00Z"
}
```

> **Note**
The webhook payload is **neutral** by design: it carries the status and the operation summary, but never the internal review reason or compliance notes.

For application reviews (`kind`: `banking_application` / `card_application`) the payload omits `amount` and `asset`; `method` carries the application flow (`self`/`third_party`) or the card type (`virtual`/`physical`).
## Own errors

| HTTP | Code | Solution |
|---|---|---|
| 400 | `invalid_status` | The `status` filter must be `in_review`, `info_requested`, `pending_provider`, `released`, `rejected` or `all` |
| 400 | `invalid_range` | Check the `YYYY-MM-DD` format of `from`/`to` |
| 400 | `invalid_name` | Send the filename in the `name` query param (max 200 chars, no path separators) |
| 400 | `empty_file` | The file body arrived empty |
| 404 | `not_found` | The review (or file) does not exist or does not belong to your account |
| 409 | `not_awaiting_info` | The review is not in `info_requested` — you can only upload files when information was requested |
| 413 | `file_too_large` | The file exceeds 50 MB |
| 415 | `unsupported_file_type` | Use PDF, PNG, JPEG, WEBP, TXT, CSV, DOC(X) or XLS(X) with its `Content-Type` |
| 422 | `file_limit_reached` | The review already has 20 files |
| 503 | `storage_unavailable` | Storage is unavailable; retry in a few seconds |

Full catalog in [Errors](https://docs.cbpayapp.com/en/errors).

## Approved but awaiting funds

A crypto withdrawal can reach `approved_unfunded` when compliance has already
approved it but the hot wallet does not yet cover the amount. This is not a
new compliance hold: coverage funds the shortfall and releases the withdrawal
without asking for approval again.

```bash
curl "https://api.qbank.cl/platform/v1/me/txn-reviews?status=approved_unfunded&from=2026-11-25&to=2026-11-25" \
  -H "Authorization: Bearer pk_..."
```

Treat `approved_unfunded` as open and keep polling the review or consuming
`txn_review_status_changed`. Once coverage succeeds, the review becomes
`released`. If coverage is rejected, the review does not receive another
automatic coverage proposal; contact the organization so it can fund the
wallet manually or reject the withdrawal.

| Status | Meaning | Integrator action |
|---|---|---|
| `in_review` | Compliance decision pending | Wait for the webhook or poll |
| `approved_unfunded` | Approved, but the hot wallet shortfall is being covered | Wait; do not re-approve or create a replacement withdrawal |
| `released` | The withdrawal was released | Reconcile the normal withdrawal status |
| `rejected` | The withdrawal was rejected | Stop processing and show the final outcome |

#### Do I need to approve or retry an approved-unfunded withdrawal?
No. Compliance is already approved. Coverage releases it automatically. If
you retry the original request, use the same idempotency key; never create a
replacement withdrawal while the original review is unresolved.
#### What does a 409 coverage response mean?
The withdrawal remains safely held while coverage is pending. Read the
`coverage_proposal` reference in the response and keep polling the review.
## Frequently asked questions

#### Why was my operation held?
Your organization enabled the transactional firewall, a control layer that holds certain operations for manual review before executing them. The exact criteria depend on your organization's compliance policy.
#### How long does a review take?
Most reviews resolve within minutes or hours. If your review stays unanswered for over 24 hours, your organization receives an automatic alert. If your organization configured a decision deadline, the review is automatically rejected when it expires — uploading the requested evidence resets that clock.
#### What happens if my operation is rejected?
The operation is cancelled. If funds were held (for example, in a payout), they are automatically returned to your available balance. You receive an email with the rejection reason.
#### Can I cancel an operation under review?
Not directly. If you need to cancel it, contact your organization's compliance team — they can reject it from their panel.
#### Why can't I see the hold reason?
For security and to avoid compromising compliance investigations, the internal reason is never exposed to the end user. You will only see the information request message when documents are asked of you.
#### What does `dispatch_failed` mean after card approval?
The application was approved, but activation failed after approval. The card or banking profile is not ready yet. Do not submit a new application: inspect `dispatch_error` and retry the original approve operation with the same idempotency key.
#### I created a banking profile or a card and got a 202 — what happened?
Your organization enabled application review: the request was held before processing. Nothing is created yet — when compliance approves the review, the profile or card is created automatically and you receive the webhook `txn_review_status_changed` with `status: released`. The application fee was charged at hold time; if the review is rejected, the fee is refunded to your balance automatically.
#### Why did I receive a request for data instead of only documents?
For some banking and card applications, the reviewer can ask for specific
typed fields as well as files. The review detail lists the exact
`requested_fields`; submit those fields from the portal with their expected
format. The data is used only for this application and does not overwrite
your KYC/KYB profile.
#### Why did my submission return to in_review?
Submitting requested data or uploading a requested file returns the review to
`in_review` so the reviewer can evaluate the new evidence. It does not create
a second application or restart the application fee.
#### What does `pending_provider` mean?
The banking application was submitted and is waiting for the banking provider.
It is not an instruction to upload documents or submit again. The account
inbox keeps it visible, the organization default queue omits it, and explicit
status filtering or export can retrieve it. Review actions return `409` until
the provider reports a result.

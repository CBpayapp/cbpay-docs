---
title: "Contacts"
description: "Build one reusable contact per person, with every CBPay, payout and crypto destination attached."
slug: en/guides/contacts
lang: en
source_url: https://docs.cbpayapp.com/en/guides/contacts
---
> **Environments:** Test `https://cryptobank.qbank.cl/platform` (`pk_test_...`) - Live `https://api.qbank.cl/platform` (`pk_...`).

A contact represents one person, not one destination. Each person can have many reusable destinations: a linked CBPay account, payout beneficiaries by corridor, and crypto addresses by chain. Contacts are created automatically by successful sends and can also be created or imported explicitly.

```mermaid
flowchart LR
  send["Successful send"] --> save["Save or update contact"]
  save --> book["One person + N destinations"]
  book --> profile["/contacts/{id} profile"]
  profile --> payout["/payouts/new?contact_id=&destination_id="]
  book --> dup["Duplicate suggestions"]
  dup --> preview["Preview merge"]
  preview --> merge["POST /v1/contacts/merge"]
```

## Unified agenda

The platform groups automatic saves by normalized display name when a send has no phone, email or linked account to identify the person. Normalization folds case, accents and repeated spaces. If more than one possible contact remains, the platform does not guess: the send continues with its existing destination behavior and the user can choose from the agenda later.

A contact can contain:

- a linked CBPay destination;
- one or more payout destinations, each with country, currency and method;
- one or more crypto destinations, each with chain and address.

The contact book is private to the account. Destination data is scoped to the owner and is never exposed across accounts.

## Payout destinations follow the beneficiary name

When a payout uses a saved bank destination, the destination follows the beneficiary name. If the saved IBAN or account is found under another contact and the new beneficiary name identifies one unambiguous contact, the platform re-homes the payout destination to that contact instead of refreshing the old contact. A resend under the same name keeps the existing destination, and ambiguous homonyms are never moved automatically.

This behavior applies only to payout destinations. CBPay-linked and crypto destinations are unchanged.

Payouts created with `compliance_pending` are saved to the beneficiary contact after compliance approval when `save_contact` is enabled; `save_contact` defaults to `true` for this flow. QR payouts are never auto-saved.

## Manage contacts in the portal

The portal's `/contacts` screen has a toolbar with search, source, CBPay-only, favorites, destination type, country and sort filters. It shows the server-side total and lets the user page through results. Search also matches destination data when the list is expanded, including labels, payout corridor fields and crypto chain/address text. Transfer-created contacts may omit the recipient email and phone; use the name or linked `to_contact_id`.

Each row opens `/contacts/{id}`. The profile has a toolbar with back navigation, edit and delete actions, favorite state, a destination count and grouped destination cards. From a card the user can rename its label, delete it, or use the contextual **Send** action. A destination send opens `/payouts/new?contact_id=<contact_id>&destination_id=<destination_id>` so the wizard can use that exact saved destination.

The profile's merge action opens a preview UI. It shows the contacts, destinations and the selected survivor before submitting; it never merges merely because a suggestion exists.

## List and filter contacts

Use `expand=destinations` when the client needs destinations in the same list response. This is a bulk expansion, not one request per contact. `dest_type` and `dest_country` require that expansion. The supported filters are `q`, `source`, `has_destinations`, `sort`, `has_cbpay`, `favorite`, `page` and `page_size`; `total` is returned with the page.

```bash
curl "https://api.qbank.cl/platform/v1/contacts?q=carlos&source=import&has_destinations=true&sort=recent&expand=destinations&dest_type=payout&dest_country=CL&page=1&page_size=50" \\
  -H "Authorization: Bearer <token>"
```

```json
{
  "page": 1,
  "page_size": 50,
  "total": 1,
  "contacts": [{
    "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
    "display_name": "Carlos Soto",
    "has_cbpay": true,
    "destinations": [{
      "destination_id": "bb22c3d4-5e6f-7a80-9b0c-1d2e3f4a5b6c",
      "type": "payout",
      "country": "CL",
      "currency": "CLP",
      "method": "bank_transfer",
      "label": "Cuenta principal"
    }]
  }]
}
```

Invalid boolean, sort, source or destination filters fail closed with `400 invalid_filter`. Unknown expansion values return `400 invalid_expand`.

## Choose an exact saved beneficiary account

One contact can have several payout accounts for the same country and method. To let a customer choose the exact account, first list the contact with `expand=destinations` and use the matching destination's `destination_id`:

```bash
curl "https://api.qbank.cl/platform/v1/contacts?expand=destinations" \
  -H "Authorization: Bearer <token>"
```

```json
{
  "contacts": [{
    "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
    "display_name": "Carlos Soto",
    "destinations": [{
      "destination_id": "bb22c3d4-5e6f-7a80-9b0c-1d2e3f4a5b6c",
      "type": "payout",
      "country": "CL",
      "currency": "CLP",
      "method": "bank_transfer"
    }]
  }]
}
```

Send that `destination_id` together with the contact on either payout endpoint:

```json
{
  "country": "CL",
  "currency": "CLP",
  "method": "bank_transfer",
  "amount": "2000",
  "beneficiary_contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
  "beneficiary_destination_id": "bb22c3d4-5e6f-7a80-9b0c-1d2e3f4a5b6c",
  "idempotency_key": "invoice-8841"
}
```

This field is supported by `POST /v1/payouts` and `POST /v1/banking/fiat-transfers`. An omitted or empty `beneficiary_destination_id` keeps the previous behavior and uses the most recent compatible destination. A blank value such as `"   "` is rejected with `400 invalid_request`; a missing, foreign, incompatible or otherwise unusable destination returns `422 no_saved_destination`. The field is ignored when `beneficiary_contact_id` is absent (a blank value is still rejected with `400`). An explicit `beneficiary` still takes precedence.

## Create, read and update a contact

Automatic saving is preferred for send flows, but an integrator can create a contact directly:

```bash
curl -X POST https://api.qbank.cl/platform/v1/contacts \\
  -H "Authorization: Bearer <token>" \\
  -H "Content-Type: application/json" \\
  -d '{"display_name":"Carlos Soto","phone":"+56987654321","favorite":true}'
```

```json
{
  "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
  "display_name": "Carlos Soto",
  "phone": "+56987654321",
  "has_cbpay": true,
  "source": "manual",
  "favorite": true,
  "destinations": [],
  "created_at": "2026-11-13T12:00:00Z",
  "updated_at": "2026-11-13T12:00:00Z"
}
```

Read the complete profile, including destinations, with `GET /v1/contacts/{contact_id}`. Update only the fields that changed with `PATCH /v1/contacts/{contact_id}`:

```bash
curl -X PATCH https://api.qbank.cl/platform/v1/contacts/3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b \\
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \\
  -d '{"display_name":"Carlos Soto","alias":"Carlitos","favorite":true}'
```

The response is the updated complete contact. A changed phone re-runs the CBPay match. `DELETE /v1/contacts/{contact_id}` deletes the contact and its saved destinations.

## Add and label destinations

Add a payout, crypto or linked CBPay destination with `POST /v1/contacts/{contact_id}/destinations`. Destinations are deduplicated by their fingerprint.

```bash
curl -X PATCH https://api.qbank.cl/platform/v1/contacts/3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b/destinations/bb22c3d4-5e6f-7a80-9b0c-1d2e3f4a5b6c \\
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \\
  -d '{"label":"Cuenta principal"}'
```

```json
{
  "destination_id": "bb22c3d4-5e6f-7a80-9b0c-1d2e3f4a5b6c",
  "type": "payout",
  "country": "CL",
  "currency": "CLP",
  "method": "bank_transfer",
  "label": "Cuenta principal",
  "last_used_at": "2026-11-13T12:05:00Z"
}
```

Use `DELETE /v1/contacts/{contact_id}/destinations/{destination_id}` to remove one destination without removing the person.

## Find duplicates and preview a merge

Suggestions are read-only and grouped by folded name. They are candidates, not an automatic merge:

```bash
curl https://api.qbank.cl/platform/v1/contacts/duplicates \\
  -H "Authorization: Bearer <token>"
```

```json
{
  "groups": [{
    "name": "juan perez",
    "contact_ids": ["3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b", "9c1d2e3f-4a5b-6c7d-8e9f-0a1b2c3d4e5f"],
    "display_names": ["Juan Pérez", "JUAN PEREZ"],
    "contacts_count": 2,
    "destinations_count": 3
  }]
}
```

The portal loads the full contact profiles and shows a preview. To confirm, send two to twenty distinct IDs and choose the survivor when needed:

```bash
curl -X POST https://api.qbank.cl/platform/v1/contacts/merge \\
  -H "Authorization: Bearer <token>" -H "Content-Type: application/json" \\
  -d '{"contact_ids":["3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b","9c1d2e3f-4a5b-6c7d-8e9f-0a1b2c3d4e5f"],"surviving_contact_id":"3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b"}'
```

The `200` response is the surviving complete contact and includes `merged_contact_ids`. Destinations move to the survivor in one transaction; a foreign or missing ID returns `404` and performs no partial merge.

> **Important**
`POST /v1/contacts/merge` is not idempotent. After a successful merge, source contacts are deleted, so blindly retrying the same request returns `404`. Do not resend it after an ambiguous timeout; query the contact and duplicate suggestions, then let the client decide whether a new operation is needed.
## Phone lookup limit

Creating, editing or importing a contact with a phone number tells you whether that phone belongs to a CBPay account (`has_cbpay`). Each account can check up to **5,000 new phone numbers per day** (UTC day).

- A phone that is already in your contact book does not count, so sending your whole address book again is free.
- Deleting contacts does not give allowance back.
- The allowance resets at 00:00 UTC.

**Import (`POST /v1/contacts/import`).** New phones are processed in the order you send them. Once the allowance is used up, the remaining new phones come back as skipped items with `reason: "daily_limit"`: they carry `name` and `phone` only (no `contact_id`, no `has_cbpay`), they are neither checked nor saved, and the response adds `daily_limit_reached: true`. Send them again the next day.

```json
{
  "imported": 2,
  "matched": 1,
  "total": 3,
  "daily_limit_reached": true,
  "contacts": [
    { "name": "Ana Rojas", "phone": "+56911112222", "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b", "has_cbpay": true },
    { "name": "Luis Soto", "phone": "+56933334444", "contact_id": "7c1d2e3f-4a5b-6c7d-8e9f-0a1b2c3d4e5f", "has_cbpay": false },
    { "name": "Marta Diaz", "phone": "+56955556666", "skipped": true, "reason": "daily_limit" }
  ]
}
```

**Create and edit (`POST /v1/contacts`, `PATCH /v1/contacts/{id}`).** With a new phone and no allowance left, the API answers `429 too_many_attempts` with a `Retry-After` header (seconds until 00:00 UTC). Requests without a phone, or with a phone that is already in your contact book, keep working.

```json
{
  "error": "too_many_attempts",
  "message": "daily limit of new phone numbers reached; try again tomorrow"
}
```

If the allowance cannot be read, the three endpoints answer `503 temporarily_unavailable` (message `the service is temporarily unavailable; try again`); nothing is checked or saved. Retry the same request.

## Errors and states

| HTTP | Error | What it means | What to do |
|---|---|---|---|
| 400 | `invalid_filter` / `invalid_expand` | A filter or expansion is unsupported | Use the documented values and require `expand=destinations` for destination filters |
| 400 | `batch_too_large` | More than 20 contacts were sent to merge | Split the user-reviewed operation |
| 404 | `not_found` | The contact or destination is absent or belongs to another account | Re-fetch the profile; never guess another ID |
| 409 | `duplicate` | A phone or email would collide with another contact | Edit the existing contact or review duplicates |
| 429 | `too_many_attempts` | The daily allowance of new phone numbers is used up | Wait for `Retry-After`, or save the contact without a new phone |
| 503 | `temporarily_unavailable` | The phone allowance could not be read; nothing was checked or saved | Retry the same request |

For the complete error catalog and retry guidance, see the [Errors](https://docs.cbpayapp.com/en/errors) reference.

Contact mutations are synchronous: a successful `200` or `201` is final, while `4xx` is rejected and made no partial change. There are no contact webhooks; money movement created from a contact keeps the normal payout, transfer or withdrawal status and idempotency rules of that operation.

## FAQ

#### Does one person need one contact even with several bank accounts?Yes. Keep one contact and attach one payout destination per country, currency and method as needed.#### Why did two people with the same name not merge automatically?Duplicate suggestions are deliberately conservative. If more than one candidate is possible, the platform does not infer identity; use the preview and select the survivor yourself.#### Can I retry a merge after a timeout?No blind retry. The merge is not idempotent. Read the contact and duplicate suggestions first; after success the source IDs no longer exist.#### How do I send from the profile?Select a destination's Send action. The portal opens `/payouts/new?contact_id=...&destination_id=...` and the wizard uses that destination context.#### Can another account read my destinations?No. Contact and destination reads and writes are scoped to the authenticated account.#### What happens if a destination is removed?Only that destination is deleted. The contact and its other destinations remain available.#### What happens when a saved payout destination is used with a new beneficiary name?If the name identifies one contact, the payout destination moves to that contact. Same-name resends keep the existing destination, while ambiguous homonyms are left unchanged.#### Are crypto or CBPay destinations re-homed?No. Re-homing applies only to payout destinations.#### When is a compliance-pending payout saved?After approval when `save_contact` is enabled. It defaults to `true`; QR payouts are never auto-saved.#### How do I choose one exact account when a contact has several?List contacts with `expand=destinations`, take the selected payout destination's `destination_id`, and send it as `beneficiary_destination_id` together with `beneficiary_contact_id`. Omitting it uses the most recent compatible account; a blank value is rejected with `400`, and an unavailable account returns `422 no_saved_destination`.## Transfer-created contacts and privacy

When `POST /v1/transfers` saves a contact, the contact keeps the recipient's
visible name and linked account. It includes `email` or `phone` only when that
same value identified the recipient in this request: `to_email`, `to_phone`, or
a `to_contact_id` whose own contact has a phone and no account link. If the
recipient was identified by `to_account_id`, alias, QR, a linked contact or a
checkout link, the saved contact can omit both fields even if the request
included them. The contact still works with `to_contact_id`.

This applies to `GET /v1/contacts`, `GET /v1/contacts/{contactID}` and
`GET /v1/me/search`: a transfer-created contact without `email` or `phone`
cannot be found by that recipient email or phone, but it remains searchable by
name and usable for another transfer.

Contacts created from transfers before this rule keep their name and account
link, but no longer expose the recipient's email or phone.

## Keep a linked contact linked

`PATCH /v1/contacts/{contactID}` keeps the account link created by a transfer
when you edit the contact. Sending a new phone can change the link when that
phone matches an account. A phone that is empty or matches no account does not
remove a link that is backed by the saved CBPay destination in that contact.

```bash
curl -X PATCH https://api.qbank.cl/platform/v1/contacts/3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"display_name":"Carlos Soto","favorite":true}'
```

```json
{
  "contact_id": "3f8a1b2c-4d5e-6f70-8a9b-0c1d2e3f4a5b",
  "display_name": "Carlos Soto",
  "has_cbpay": true,
  "cbpay_account_id": "389d34a3-6c61-4782-b822-95ac173068dc",
  "source": "transfer",
  "favorite": true
}
```

#### Can I use a contact without email or phone?
Yes. Use its linked `cbpay_account_id` through `to_contact_id`; the contact
does not need to reveal the recipient's email or phone.

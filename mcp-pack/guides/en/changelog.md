---
title: "Changelog"
description: "History of API and documentation changes"
slug: en/changelog
lang: en
source_url: https://docs.cbpayapp.com/en/changelog
---
## v2.366 · 1 version - December 30, 2026
### v2.366
**Changed**

- Crypto transaction history now supports status, chain, asset, text, section
  and CSV/XLSX export filters. Credited deposits also have a detail resource.
## v2.365 · 4 versions - December 29, 2026
### v2.365
**Changed**

- Creating a SEPA/FPS payout now immediately returns `400 invalid_payload` with
  a clear message when its description contains characters outside the wire
  charset. Descriptions allow letters, digits, spaces and `- . ' , ( )`.
  The API shape is unchanged. Previously, the payout was created and failed
  minutes later with `core_rejected` followed by a refund.
### v2.364
**Changed**
- Added a card-payment FAQ explaining 3-D Secure verification failures,
  supported international card brands and issuer countries, same-session
  retries, the three-attempt limit, the information button beside the error,
  and the new-link fallback.
### v2.363
**Changed**
- Announced `bank_transfer` payins can now be auto-credited when a declared
  payer document matches the announcing account's current verified tax ID,
  the amount matches and the document identifies one announcement.
  Reference matching remains first; ambiguous, missing, legacy or
  non-matching identity data remains manual. No API fields or matching labels
  changed.
### v2.362
**Added**
- `POST /v1/payouts` and `POST /v1/banking/fiat-transfers` accept an optional `beneficiary_destination_id` to pick an exact saved account within the contact (a contact can hold several accounts for the same country/method; use its `destination_id` from `GET /v1/contacts?expand=destinations`). Empty keeps the previous behavior (most recent). Blank is a `400`.
## v2.361 · 1 version - December 26, 2026
### v2.361
**Changed**

- Direct company-member creation now requires an active company with approved
  verification, applies the blocked-email-domain catalog, accepts only a plain
  well-formed email address, and is limited to 10 adds per company per hour.
## v2.359 · 2 versions - December 24, 2026
### v2.359
**Changed**
- Requesting your own KYB link without an account country now answers `409 country_required` instead of silently opening the US wizard. Set the country first via `PATCH /v1/me`.
### v2.358
**Fixed**
- Switching the portal from live to dev no longer fails for accounts whose test mirror predates their verification or 2FA enrollment: the test environment now syncs the stale mirror on switch instead of rejecting it.
## v2.357 · 1 version - December 20, 2026
### v2.357
**Changed**
- Transfer-created contacts now keep only the recipient data used for identification in that request; linked contacts remain usable without exposing an email or phone.
- Visible names cannot be an email address or a phone/document number (seven or more digits, with or without punctuation), and invitee inboxes show the inviter's visible name.
## v2.356 · 6 versions - December 18, 2026
### v2.356
**Changed**
- **Changed** — Account credentials now have a request-rate limit on the endpoints that create operations (`429 rate_limited` with `Retry-After`; see [Errors](https://docs.cbpayapp.com/en/errors#rate-limits-429)). `callback_url` for webhooks must be HTTPS, a domain name and port 443 or 8443, and deliveries do not follow redirects (see [Webhooks](https://docs.cbpayapp.com/en/webhooks)). The contact book checks up to 5,000 new phone numbers per account per UTC day (see [Contacts](https://docs.cbpayapp.com/en/guides/contacts)). `POST /v1/me/email/change` verifies the second factor before reporting whether the email is available.
### v2.355
**Changed**

- Information submitted for a banking or card review now automatically
  satisfies and clears system-known requested keys that the submission
  provides. Legacy requirement keys outside the supported grammar are left
  unchanged, and the cleared keys are recorded in the review event history.
- A transaction review now accepts up to 50 files.
- Approved verification submissions with stale or providerless liveness
  sessions now expose those sessions as completed and approved with reason
  `admin_decision`, without inventing provider scores or gate results.
### v2.354
**Added**

- Batch submissions now validate jurisdictional restrictions at submit time
  and return `422 prohibited_jurisdiction` when the submitted nationality is
  restricted for that Batch flow. The account review remains visible for the
  normal human rejection and refund workflow; this does not disable the
  platform for those nationalities.
- Added pre-commit client-side Batch limits with actionable
  `422 batch_limits` responses: 100 document references per row, 200 MiB
  total per row, 32 MiB manifests, 20 MP images, and 50 MiB per file.
### v2.353
**Added**

- When a banking review is reopened after a provider requests changes, the
  system can automatically ask the client for the still-missing information.
  The request reuses the fields and documents already emitted by the review,
  sends the notification in the account language (English, Spanish, or
  Chinese), and does not repeat the ask within 24 hours. Provider free-text
  reasons remain available only in the operational review history.
### v2.352
**Added**

- Added clearer documentation for crypto-withdrawal compliance outcomes. Organization administrators can inspect destination screening state, compliance holds, and terminal dispatch outcomes in the review surfaces; sensitive hold details remain restricted to `compliance:read`.
- Added the `screening_unavailable` error guidance for address-screening failures. Retry the same idempotent request after the screening service recovers.
### v2.351
**Changed**
- `POST /v1/transfers` now checks available funds before resolving a
  recipient. Unresolved destinations use `404 recipient_not_found`; the
  retired `recipient_unavailable` and `recipient_ambiguous` codes are no
  longer emitted. After several unresolved recipients in a short period,
  clients receive `429 too_many_attempts` and must respect `Retry-After`.
## v2.350 · 1 version - December 17, 2026
### v2.350
**Fixed**
- Qscore dispute reads are now isolated by account: an account lists and reads
  only disputes it opened. A dispute owned by another account returns the
  standard `404 not_found` response.
## v2.349 · 1 version - December 11, 2026
### v2.349
**Changed**

- Registration, email confirmation and new-account social login now accept the optional `turnstile_token` human-verification field. When the configured anti-farm gate is enforced, a missing or invalid token returns `400 turnstile_required`; retry the same operation with a fresh token.
## v2.348 · 1 version - December 9, 2026
### v2.348
**Changed**

- Classic OCR v2.28 adds the V228 triple-holder R1/R2 evidence upgrade:
  unique valid identity evidence plus account/address context can raise a
  holder to `0.8`, while company categories remain excluded. Tests 119–123.
- Classic OCR v2.29 adds the V229 symbol-to-ISO-code agreement rule: a
  currency mark with an amount and its matching code, without rivals, can
  raise currency evidence to `0.8`; ambiguous bare `$` remains conservative.
  Tests 124–128.
- Public endpoints, webhook names, outcomes and provider identity are
  unchanged; flags disable additive boosts only.
## v2.347 · 2 versions - December 8, 2026
### v2.347
**Changed**

- Classic OCR v2.26 rejects holder-surname plus seven-digit ZIP city false
  positives; v2.27 adds holder labels and the absent `full_name` alias.
- The v0 `wolfsberg` KYB schema requires `legal_name` and `issue_date`, with
  a bank-letterhead carve-out. Tests 113–118 cover the verified delta.
- OCV Unknown Watch remains the path for low-confidence, near-miss, human
  override, and single-blocker counts. F3 is **NO-MOVE** and holder work
  redirects to F2-holder. Public endpoints and webhooks are unchanged.
### v2.346
**Added**
- Added single-use firm payout quotes for the `BO`/`BOB` `bank_transfer` and `qr` methods. `POST /v1/quotes` freezes the execution price for three minutes; matching payouts and QR confirmations return `firm_quote_id` for reconciliation.
## v2.344 · 2 versions - December 6, 2026
### v2.344
**Changed**
- Direct card payment links (`POST /v1/payins` with `method: card`) now render with the company's checkout brand, matching universal checkout links. Previously they always rendered with default branding. Links already issued are unchanged; accounts without a brand see no difference.
### v2.343
**Added**
- Dynamic BACEN PIX QR support for COB and COBV: scan resolves the signed
  charge and confirm re-resolves it, preserves the `#txid`, and pays through
  the supported rail. Expired, paid, removed or invalidly signed charges are
  rejected; ambiguous post-insert outcomes reconcile to failed with refund.
## v2.342 · 1 version - December 4, 2026
### v2.342
**Changed**

- Classic OCR v2.24–v2.27 adds conservative date, city/ZIP, and holder
  evidence vetoes and aliases. Public endpoints, webhooks, outcomes, and
  provider identity are unchanged.
- OCV Unknown Watch now remains the observability path for low-confidence,
  near-miss, human override, and single-blocker counts. F3 is **NO-MOVE**;
  holder work redirects to F2-holder.
## v2.341 · 2 versions - December 3, 2026
### v2.341
**Fixed**
- Failed virtual IBAN requests now keep their real provider reason (e.g. the decline detail) instead of showing a misleading fee-refund error when no fee was charged. Rows already affected repair themselves the next time they are read.
### v2.340
**Changed**
- Hosted card checkout (`/pay/cards/`) now applies the full brand style: the three brand colors theme the header, pay button, focus states, timer, links and icons with readable contrast, and the card form (including Kushki hosted fields) inherits the checkout theme.
## v2.339 · 2 versions - December 2, 2026
### v2.339
**Added**
- Company owners can verify one custom subdomain for KYC/KYB links with TXT and DNS-only CNAME checks, automatic TLS provisioning, HTTPS probing, lifecycle states, and canonical-host fallback.
### v2.338
**Changed**
- Volatile swaps (BTC/GOLD/SILVER/PLATINUM) now use their own limits: 100,000 USDT equivalent per operation and 500,000 USDT rolling 24h volume per account. Payouts and card purchases keep their separate shared pool (10,000 / 50,000).
- The BTC pre-trade price guard now quotes the market at your operation's real size, so large conversions are no longer rejected by small-sample venue costs. The 1% divergence protection and the `422 guard_diverged` retry guidance are unchanged.
## v2.337 · 1 version - December 1, 2026
### v2.337
**Changed**

- Classic OCR v2.13–v2.23 improves bank-statement holder evidence, MRZ
  plausibility, financial label continuation, statement dates, balances, and
  conservative city/ZIP extraction.
- Date hardening rejects unsafe calendar and transactional-date boosts.
- Folio-like words, month tokens, and a documented surname-plus-seven-digits
  limitation are handled conservatively. No public endpoint, webhook, or
  provider identity changed.
## v2.336 · 1 version - November 29, 2026
### v2.336
**Added**
- Added the fee-aware settlement guide and the additive `details` context on `402 insufficient_funds`.
- Documented USD-canonical percentage/fixed pricing, standalone-only debit order (`default → USD → USDT → USDC`) and full-balance payout debits.
- Added examples for payout, crypto withdrawal, internal transfer, standalone fee and Banking fiat transfer shortfalls.

**Changed**
- Effective fee views now use USD for canonical fee rows; settlement spreads remain asset-specific.
## v2.335 · 3 versions - November 28, 2026
### v2.335
**Added**
- Added company-account product styles for Checkout and KYC/KYB through `PUT`/`GET /v1/account/branding`, including independent colors, themes, inheritance and effective values.
- Added optional `light` and `dark` palette overrides for each product, with read-modify-write preservation for omitted palettes and merged top-level/per-mode effective values.
- Added the owner-only portal tab at `/settings?tab=styles` with merged palette previews for Checkout and KYC/KYB. Checkout reads the current style when opened; KYC/KYB links keep the style snapshot from creation.
- Added theme inheritance for the wizard thanks, Terms and Privacy pages, failing closed to dark for unsupported values.
### v2.334
**Changed**
- Added organization-controlled deferred `wallet_creation` fees for payin-provisioned segregated wallets. With `segregated_creation_fee_defer` enabled, `get_or_create` and `new_per_payin` defer the fee (the wallet exposes `creation_fee_pending` until collected); the first on-chain funding must cover both funding and creation fees. Manual wallet creation remains upfront.
### v2.333
**Changed**

- Classic KYC/KYB OCR now extracts more proof-of-address layouts, including
  city/state/ZIP lines, number-first streets, continued address labels and
  conservative issuer attribution.
- Date extraction validates real calendar values, handles LATAM-first
  ambiguity and additional labeled date layouts, while avoiding false dates
  from identifiers.
- `utility_bill` and the measured company-document aliases now resolve to
  canonical categories; deliberately unsupported multi-person registries
  remain in review.
- Source-of-wealth letters now reuse the conservative address, holder and
  single-date rules, and month-name dates such as `Mar 15 2026` validate
  against the real calendar.
## v2.332 · 3 versions - November 27, 2026
### v2.332
**Changed**
- Banking fiat transfers now resolve the `payout` fee with `purpose: "banking"` for BO/BOB, MX/MXN, AR/ARS and CL/CLP. A Banking-specific row can have a different price from the generic payout row; without one, the generic row remains the fallback.
### v2.331
**Fixed**

- `GET /v1/payouts/banks?country=BO` returns the destination-bank catalog
  again, so the Bolivia transfer beneficiary step lists banks instead of
  showing the catalog-unavailable retry.
### v2.330
**Changed**
- Classic KYC/KYB OCR now documents canonical category aliases, TD1 MRZ
  normalization, structured MRZ `failed_checks`, and the v0 wealth/KYB
  document schemas. Liveness evidence remains fail-closed: failed antispoof
  evidence stays in human review.
## v2.329 · 5 versions - November 26, 2026
### v2.329
**Fixed**

- BO/BOB payouts and QR confirmations no longer debit the mother account in silence when `source_instrument_id` is sent without BOB settlement: the request is now rejected with `422 invalid_source_instrument` before any debit. With USD (or any non-BOB) settlement, omit the field — the payout debits your settlement balance from the mother account.
- `POST /v1/payouts/qr/confirm` now documents `source_instrument_id` and the corrected `settlement_asset` contract (fiat returns 400).

**Changed**

- Accounts with several active BO/BOB banking sources no longer need to send `source_instrument_id` for USD-settled payouts: ambiguity is only enforced when the source actually selects the origin (BOB settlement).
### v2.328
**Changed**
- Account review queues no longer mark a failed post-approval dispatch as actionable when the underlying payout, payin, or crypto withdrawal is already terminal. The review leaves the default queue and related counts, while `status=all` preserves history.
### v2.327
**Changed**

- `US/USD/bank_transfer` remains available as an announced-only manual
  fallback when automatic polling is disabled or in `ManualOnly` mode.
  Announcements freeze the domestic and SWIFT instructions plus the reference,
  and receipt confirmation uses maker-checker for both `EC/USD` and `US/USD`.
### v2.326
**Added**
- Banking funding payins now expose the receiving `virtual_iban_id` in the payin detail response and `payin_credited` webhook for customer-level attribution.
### v2.323
**Changed**
- Checkout links now show the owning company account's configured brand on
  the universal and hosted card pages, with account → organization → CBPay
  fallback and a fixed Powered by CBPay disclosure.
- The card page was refreshed with clearer payment cues, country search and
  flags, and optional Places API (New) address suggestions when enabled by
  the deployment.
## v2.325 · 6 versions - November 25, 2026
### v2.325
**Added**

- Information requests on banking and card applications now arrive as mapped
  fields and documents instead of free text: submit each item with
  `POST /v1/me/txn-reviews/{reviewID}/fields` (typed validation per item)
  or by uploading the requested file. Request emails arrive in your profile
  language, and the portal renders one input per requested item.
### v2.324
**Changed**

- Banking applications no longer ask companies outside financial sectors for
  license, AML/CFT, Wolfsberg or MLRO evidence. Person applications accept
  either a bank statement or source-of-wealth evidence for the same
  requirement, so one document is enough.
### v2.322
**Changed**

- Your default review list (`GET /v1/me/txn-reviews` with empty `status`)
  now also includes requests with a vigente dispatch failure, flagged
  `needs_action: true` with their `dispatch_error`: an approved card or
  banking request that could not be dispatched stays visible instead of
  disappearing from the list. Explicit filters keep their exact semantics.
### v2.321
**Changed**

- Bolivia payouts and QR collections run on a single fixed rail in BOB.
  `BO/USD` payouts and QR payins are no longer offered; send BOB for
  Bolivia.
- Ecuador payouts offer `bank_transfer` only. The `deuna`, `cash_pickup`
  and `cnb` methods were retired with their rail; stored contacts keep
  working for `bank_transfer`.
- Chile payouts batch automatically under the global payroll-batch flag.
  There is no per-organization dispatch mode anymore.
- `PUT /v1/corridor-variants` accepts only the neutral labeled aliases
  `rail_a`/`rail_b` for PY/PYG, EC/USD and BR/BRL. `BO/BOB` and `CL/CLP`
  are rejected with `400 invalid_rail_variant`.
### v2.320
**Added**

- Company owners can now invite an existing account of the organization as
  operator or viewer (`POST /v1/members/invite`, OTP-protected and
  idempotent). The invitee reviews pending invitations at
  `GET /v1/me/invites` and accepts with the email token
  (`POST /v1/me/invites/{inviteID}/accept`); on accept a linked login is
  created that signs in with the same credential and holds a
  company-scoped role.
- Account switcher for multi-account logins: `GET /v1/me/accounts` lists
  the live accounts of the login and `POST /v1/me/switch` issues a fresh
  audited session for another one.
- Member listings now expose `linked` for logins managed by a primary
  account; credentials (password, email, 2FA, passkeys, social links) are
  managed from the primary account only.
### v2.319
**Changed**

- Breaking: the native network-moves endpoints (`POST/GET /v1/crypto/network-moves*`) are retired and answer 410 `network_moves_removed`; use convert instead. Withdrawal history is untouched (funds always lived in withdrawals) and past moves keep working through it.
## v2.318 · 1 version - November 24, 2026
### v2.318
**Changed**

- The public status page now measures daily impact with incident counts,
  downtime/degraded minutes, affected-corridor count and the worst active
  severity; resolved periods render green.
- Platform-disabled corridors stay out of organization mirrors, alerts,
  announcements and the public page, while retired core rails can be excluded
  from health probes through the operator skip-list.

**Fixed**

- Open incidents now always expose an `updates` array, including when the
  incident has no completed recovery yet.
## v2.317 · 5 versions - November 23, 2026
### v2.317
**Changed**

- Nested SEPA sends no longer require a funding vIBAN: the ordering
  identity now comes from the verified KYC/KYB profile, with a fail-closed
  `422 registrant_incomplete` when the address is missing. Legacy sends are
  unchanged. The virtual-IBAN list now includes `nested_routing`, telling
  whether the account's SEPA sends route via nested.
### v2.316
**Changed**

- SEPA sends now route via nested for all accounts (verified-identity
  ordering, no funding vIBAN required). Accounts without a complete
  verified address get an honest `422 registrant_incomplete`.
### v2.315
**Changed**

- Fixed nested ordering country handling: text (`Chile`) and alpha-3
  (`CHL`) profile countries now normalize to alpha-2 with account
  fallback, instead of failing with `cj_ultimate_country must be a ISO
  alpha-2 country code`.
### v2.314
**Changed**

- `GET /v1/payouts/banks` accepts `currency` for a complete
  country/currency/method lookup. For labeled corridors, the platform returns
  the organization’s effective creation catalog without exposing an internal
  route identifier.
### v2.313
**Changed**

- Saved payout destinations now follow the beneficiary name: paying a saved IBAN or account under a different name moves the destination to the matching contact instead of refreshing the old entry. Re-sends under the same name, unnamed sends and ambiguous duplicate names keep the previous refresh behavior.
- Payouts created while compliance verification is deferred now save the beneficiary to contacts once approved (previously only payouts approved synchronously were saved). QR payouts are still never auto-saved.
## v2.312 · 4 versions - November 22, 2026
### v2.312
**Added**
- New `GET /v1/payouts/beneficiary-schema?country=&method=&lang=`: data-only field descriptors for the beneficiary form of any payout corridor (20 corridors plus global swift/sepa wildcards), in render order, with labels, placeholders, hints and errors in `en`/`es`/`zh`. Conditional fields (`show_if`, `required_if`, `validate_fn_when`) evaluate against the live form; `validator` names the closed client-side validator set.
### v2.311
**Changed**
- Signing the Grupo CB framework agreement no longer asks for a one-time code: `POST /v1/me/contracts/envelopes/{envelopeID}/sign` takes the signer name, explicit consent and the handwritten mark, with no `X-OTP-Token` header. The signer title is optional and falls back to the member role; new signatures return an empty `otp_channel`. Envelopes signed earlier keep their original channel and title.
### v2.310
**Added**

- Swap quote, detail and list responses now include `coverage_exempt` (true when the conversion quoted or executed under a BTC coverage-floor exemption), and `GET /v1/swaps` accepts a `coverage_exempt` filter. No behavior change for non-exempt accounts.
### v2.309
**Changed**

- Payout pre-insert validation now returns specific, provider-neutral errors across all supported payout corridors instead of opaque `400 invalid_payload`. Malformed beneficiary data returns `400 invalid_beneficiary` with the field to correct, while an amount outside a corridor limit returns `422 amount_below_minimum` or `422 amount_above_maximum`. Invalid currency and rail options return `400 invalid_currency` and `400 invalid_options`; acceptance decisions are unchanged.
- A server configuration failure is fail-closed as `500 internal_error` with a generic message. Do not retry a corrected request unchanged; after an ambiguous transport failure, retry with the same idempotency key.
## v2.308 · 2 versions - November 21, 2026
### v2.308
**Changed**
- Branded receipts for completed EC/USD manual payouts now include the bank order, bank approval, bank reference and settlement date when those real bank values are available. Payout rows without those values keep the existing receipt layout.
### v2.307
**Added**

- Added the optional `variant` query parameter to `GET /v1/payouts/banks`. It requires an explicit `method` and returns only the selected route variant's catalog, so creation selectors never combine incompatible catalogs. Requests without `variant` keep the historical response.
## v2.306 · 1 version - November 20, 2026
### v2.306
**Added**

- Added the `crypto_deposit_under_review` webhook event. It gives the account a redacted, provider-neutral notification when a crypto deposit enters compliance review, without exposing the risk verdict. Subscribe to it to react to held deposits while keeping account-facing data limited to the verified event contract.
## v2.305 · 5 versions - November 19, 2026
### v2.305
**Changed**
- Crypto deposit webhooks now identify each transfer in a batch with `tx_id` plus `event_index`, and include the sender, credited deposit, receipt URL and hold linkage needed for reconciliation. Use the exact `tx_id` filter for on-chain history; held deposits are recoverable through `GET /v1/events/history`.
### v2.304
**Changed**
- The segregated card payin wallet-provisioning limit is 50 wallets per account per day by default and can be raised for an organization by its operator. Requests over the configured limit return `too_many_segregated_wallets`.
### v2.303
**Added**
- Card payins can direct their net amount to an owned, existing, reusable, or per-payin segregated wallet, with on-chain funding status and transaction evidence.
### v2.302
**Fixed**
- Organization admins can now recover stuck `BO/BOB/bank_transfer` deposit-account claims via `POST /v1/org/payins/deposit-accounts/{instrumentID}/reconcile`: the core looks the merchant account up by reference instead of failing with `422 deposit_account_not_recoverable`. Ambiguous states still fail closed — retry with the same key only after the recovery completes.
### v2.301
**Changed**
- AML and verification reports now explain model-only risk decisions with the `model_breakdown` JSON key and the Risk model breakdown PDF section; legacy overall-only mirrors remain compatible.
## v2.300 · 3 versions - November 18, 2026
### v2.300
**Added**

- Added the trilingual wallet-screening detail guidance: risk verdicts,
  trigger ranges, direct and indirect reference exposures, normalized
  on-chain risk categories, and the recommended response for Low, Medium,
  High, Severe and Unknown results.
### v2.299
**Changed**
- The transaction-review portal now exposes the information-request date as the RFC 3339 `info_requested_at` field in both the review list and detail. The portal shows the 24-hour remediation countdown and marks the request as expired after the deadline; the field is omitted when there is no active request.
### v2.298
**Changed**
- Merchant verification requests now reject `idempotency_key` values with the case-sensitive `self:` prefix, reserved for admin self-links. The API returns `400 invalid_payload` with the message `reserved namespace`; `SELF:` and other prefixes remain valid.
## v2.297 · 2 versions - November 17, 2026
### v2.297
**Added**

- New `is_remittance` payout option (US/USD wire and SWIFT only): set it to the string `"true"` when the transfer goes on behalf of a third party. The operator picks the Ultimate Debtor from the live bank list before release; without a debtor the payout returns to the queue instead of releasing blind. Rejected on ACH.
### v2.296
**Fixed**
- QR payin replays now return `422 previous_attempt_failed` when the
  idempotency key points to a failed, expired or cancelled charge. The message
  is generalized; use the code, rotate the key and create a fresh QR.
## v2.295 · 5 versions - November 16, 2026
### v2.295
#### Added
- Internal RWA secondary RFQ offers with title locks, single-winner settlement, exact taker fees, expiry, and replay-safe idempotency.
- Approved monthly reports, automatic default pre-alerts, cure, and final redemption with exact remainder settlement.
### v2.294
**Added**
- RWA bridge-out now supports the lock/mint/burn/unlock lifecycle for
  allowlisted wallets, with idempotent replay, OTP, limits, travel-rule and
  KYT checks, plus completion or failure webhooks.
### v2.293
**Added**

- Public invoice verification (`GET /verify/invoices/{code}`) now returns
  the legal issuer (`issuer` object) alongside the brand, and the branded
  verification page shows the issuer block. `GET /v1/branding` and
  `GET /v1/org/branding` expose the same `issuer` object.

**Changed**

- The default CBPay document footer is now the Orlando fiscal address
  (GRUPO CB LLC, 7345 West Sand Lake Road STE 210 Office 1784, Orlando,
  FL 32819, USA).
### v2.292
**Improved**

- US/USD payout receipts now print the bank routing data when the bank
  reports it: ABA routing number (wire/ACH) or SWIFT BIC, the declared
  payment purpose, the IMAD/UETR bank tracking references, and — for
  transfers the operator marked as third-party — the remittance flag
  with the ultimate debtor name.
### v2.291
**Fixed**

- Framework agreement issuance works again for company accounts: the RWA product's pricing (subscription, distribution, bridge) is now part of the pricing schedule, starting from the current zero defaults. Envelopes issued on older templates also recover automatically at signing again instead of dead-ending.
## v2.290 · 4 versions - November 15, 2026
### v2.290
**Changed**
- BTC swaps now fail closed with 503 `coverage_unavailable` when the effective spread drops below the hedge coverage floor (the house never quotes at a loss).
### v2.289
**Added**
- RWA royalty tokens (ledger-first): browse projects via `GET /v1/rwa/projects`, subscribe with USDT (`POST /v1/rwa/subscriptions`), redeem at par (`POST /v1/rwa/redemptions`), track holdings and quarterly USDT distributions, move tokens between accounts of your org, and download signed PDF receipts. Webhooks `rwa_subscription_completed`, `rwa_distribution_credited` and `rwa_redeem_completed`.
### v2.288
**Added**
- Portal billing documents: list and retrieve the Chilean tax documents (DTE) billed to your account via `GET /v1/me/billing/docs` and `.../docs/{docID}`, including the signed DTE XML.
### v2.287
**Changed**
- The statement product breakdown now includes swaps, card transactions, banking operations and payin refunds with amounts in the summary asset (previously only counts in some views). Banking operations are counted but never summed here (they reconcile in their BANK_* asset sections).
## v2.286 · 4 versions - November 14, 2026
### v2.286
**Changed**
- Payouts now keep temporary channel or treasury shortfalls in the
  account-facing review flow when possible, instead of exposing an internal
  funds message or immediately returning a business error. The account sees
  neutral copy: the payout is under review, will complete automatically when
  released, or could not be completed and the funds were returned.
- If a reviewed payout cannot continue because its original dispatch key was
  consumed, approval returns `reissue_required`. The client creates a new
  payout with a new idempotency key; CBPay never re-issues the operation.
### v2.285
**Added**
- The account portal now documents 360 read-only search for operations,
  normalized bank-reference fragments, exact amounts and human-readable
  matches scoped to the authenticated account.
### v2.284
**Changed**
- USD is the principal default balance for new accounts. Legacy accounts keep an explicitly configured USDT default; omitted swap sides resolve to the account principal.
- Payouts, fees, transfers, swaps, POS charges and card selectors now document default-balance behavior, with USD-first examples and readable default-balance errors. Explicit asset overrides remain supported.
### v2.283
**Changed**
- The statement summary now reconciles the account principal balance (`summary_asset`: USD for new accounts, explicit legacy USDT) instead of always USDT. Breakdowns follow the same asset; legacy USDT accounts are unchanged.
- PDF and Excel exports now list only completed operations (no failed or in-process rows, no disputes section), like a bank statement. The JSON response and the web statement keep showing everything.
## v2.282 · 9 versions - November 13, 2026
### v2.282
**Changed**
- `GET /v1/rates` now returns the configured VE/VES rail's executable quote with `rate_source: rail` and `payin_rate_source: rail` when applicable. The response shape is unchanged.
### v2.281
**Changed**
- Documented executed rates in movements, checkout quotes, swaps, statements, and receipts; same-asset payments are explicitly shown as no-conversion cases.
### v2.280
**Changed**
- Account support tickets now treat `resolved` as terminal for client portal messages and attachment uploads, returning `409 ticket_resolved`; resolved email replies are ignored and direct the customer to open a new ticket.
### v2.279
**Added**
- Explicit network moves (`/v1/crypto/network-moves/*`): quote, execute, list and get for same-asset chain changes. A move is always a withdrawal with `from_chain` context — money lives once, with the same limits, Travel Rule, KYT, screening, firewall and dispatch as withdrawals.
- Crypto proof-of-reserves (`GET /v1/org/treasury/crypto-proof`, treasury:read): on-ledger liabilities vs on-chain hot inventory per asset, audited and fail-closed on unreadable hots.
### v2.278
**Changed**

- Signing a contract envelope issued on an older template no longer dead-ends: the server voids it and issues a fresh envelope automatically, answering `409 contract_reissued_fresh` with the replacement id in `X-Contract-Envelope-ID` (no OTP is consumed). The portal reloads the new document for review and signature.
- The KYB wizard now strips invisible characters (non-breaking spaces, zero-width) from free text before validating, and backend validation errors highlight the exact field instead of a generic message.
### v2.277
**Added**
- Unified contacts: one person can keep multiple CBPay, payout and crypto destinations.
- Added duplicate suggestions, previewed merges, professional list filters and destination labels.
- Added portal contact profiles with contextual payout links.
### v2.276
**Added**

- Account statements now include a client-safe `timeline[]` with localized
  titles, product context, asset amounts, balances and stamped execution rates.
- PDF statements add a “What happened?” overview, product/month charts, a
  Timeline table and a Disputes table. XLSX adds Movements and Disputes sheets.
### v2.275
**Changed**
- **Breaking:** BOB, MXN, ARS and CLP balances and `BANK_*` mirrors are Banking-only. Platform payouts, defaults, swaps, transfers, cards, checkout, POS and fees reject fiat settlement with HTTP `400`; existing fiat defaults migrate automatically to `USDT`. Use Banking for fiat operations.
### v2.274
**Added**
- The disputes portal now documents search, multi-status filtering and deadline-first ordering, plus the evidence-progress automation chip.
- Merchants can follow the `kontigo-std-v1` evidence checklist and understand what happens after all required blocks are complete.
**Changed**
- Dispute guidance explains that automatic ATC delivery starts only after a fresh pack and complete merchant evidence.
## v2.273 · 10 versions - November 12, 2026
### v2.273
**Changed**
- Verification responses now explain expired invites, same-submission remediation, `company_docs_pending`, and the post-cutoff `source_of_wealth_required` approval gate. Resurrected links refresh expiry without sending a duplicate notification.
### v2.272
**Changed**

- Clarified which verification links the November 4 remediation-expiry
  backfill left out: revoked links, links without a bound submission, and
  non-native or non-remediable cases kept their expiry. Opening one answers
  `410 invite_expired`: request a new link — companies can now reissue one
  for their own third-party cases with the new endpoint — instead of
  retrying the dead one. See the KYC remediation guide.
### v2.271
**Added**

- New self-serve link reissue for company third-party cases:
  `POST /v1/me/verifications/{kind}/third-party/{submissionID}/reissue-link`
  reuses the usable link of an own case without one (revoked, expired
  beyond resend, never issued) or mints a new link for the SAME file — the
  case is never duplicated — and emails it to the company account. The URL
  never travels in responses. Free, one reissue per case per day (`429`),
  `idempotency_key` required (body or `Idempotency-Key` header; a retry
  returns the prior result with `idempotency_hit` without re-minting).
  Decided cases answer `409 already_decided`; invited UBO/director cases
  stay one-way (`409 resend_only`, use resend-link).
### v2.270
**Changed**

- Changes-requested emails to invited UBO/director cases (which have no
  portal login) now carry the case link — reused or freshly issued for the
  same file — or plain remediation guidance when no link can be issued,
  instead of a portal login wall. The hourly remediation sweep now includes
  the reviewer's note and pending documents in rescued notifications when
  the core answers (it still degrades to the generic email when it does not).
### v2.269
**Added**

- Banking customer reads now include provider feedback with `raw_status`,
  `note`, and `note_source`. The `banking_customer_status_changed` webhook
  also carries the corresponding raw status and moderation note fields.
### v2.268
**Changed**
- Liveness profile sessions now expose additive face-match and antispoof forensic fields when measured, including the document category used, scorer revision, score timestamp and `scored` state. A bound identity pass can report `bound_pass` in `reasons[]`; the optional smile challenge is not by itself a failed identity check.
- The hosted wizard distinguishes identity document front/back categories (`identity_front`, `identity_back`) and UBO back documents (`uboIdentityBack`).
### v2.267
**Added**

- Public invoice verification now includes optional `wire_instructions`,
  `wire_instructions_swift` and `wire_reference` fields for unpaid USD
  invoices. The same details are available in the branded invoice PDF and
  email, with a QR payload per rail; they are omitted when no rail is
  configured and for `paid` or `void` invoices.
### v2.266
**Changed**

- Company framework agreements are now issued within seconds of KYB
  approval (previously up to 24h via the daily sweep). The approval
  response is unchanged and never waits for the document; if any required
  data is missing, issuance is skipped with an audit trace and retried by
  the daily sweep.
### v2.265
**Changed**
- Authentication operations now return `503 temporarily_unavailable` when the account store cannot be read; no authentication state is changed and the client retries the same request after recovery.
- After identity verification, blocked or closed accounts return branded `403 account_deactivated`; pre-auth failures remain uniform.
### v2.264
**Added**
- Dispute evidence uploads accept a `category` (kyc, kyb, screening, liveness, order, delivery, other) matching the 6-block checklist from the request email; every evidence entry reports its category so coverage is visible per case.
**Changed**
- Dispute list and detail now show the processor reason, lot, brand, masked card and deadline from the chargeback file.
## v2.263 · 5 versions - November 11, 2026
### v2.263
**Changed**
- Sunset assets USDC.e (`USDCE`) and UF are no longer advertised at zero:
  `GET /v1/balances`, `GET /v1/balances/history` (all-zero series and the
  `current` snapshot), `enabled_assets` in `GET /v1/settlement`, `assets` in
  the `settlement` block of `GET /v1/rates`, and the UF row in `rates` omit
  them when the balance is exactly zero. Any non-zero (or negative) balance
  is still returned — real money is never hidden. `PUT /v1/settlement` now
  rejects `USDCE` as `default_settlement_asset` and `default_payin_asset`
  with `400 invalid_settlement_asset` / `invalid_asset` (existing defaults
  keep working).
### v2.262
**Changed**
- Member notification bell is curated by default: `corridor_status_changed`
  (global rail health), `kyc_document_validated`, `kyb_document_validated`
  and `kyc_liveness_completed` (intermediate verification steps) no longer
  show up in `GET /v1/events/history`, `GET /v1/me/notifications` or the live
  event stream for the account channel. The summarized
  `kyc/kyb_verification_status_changed` stays. Request any hidden type
  explicitly with `event_type` / `?types=` to still receive it; webhooks,
  subscriptions and the org-admin channel are unaffected.
### v2.261
**Changed**
- Documented the transient `waiting_funds` processing state and RFC3339 `expected_funds_at`. Account-facing withdrawal and payout messages stay neutral and corporate; do not retry with a new idempotency key or create a replacement operation.
### v2.260
**Changed**
- `GET /v1/contacts` can now expand saved destinations with
  `expand=destinations`, optionally filtered by `dest_type` and
  `dest_country`. The destinations are loaded in one bulk query instead of
  one request per contact.
### v2.259
**Changed**
- Signing in with the correct password (or a verified second factor: login OTP, verified OAuth, passkey) to a deactivated account now returns `403 account_deactivated` — "Account Deactivated. If you have any questions, please reach out to \<brand compliance email\>." — instead of the generic error. Wrong passwords still return the generic error.
## v2.258 · 6 versions - November 10, 2026
### v2.258
**Changed**
- Convert quotes and swaps now expose per-leg fees, `fee_total_pct` and
  `fee_note: included_in_rate`; `/v1/rates` exposes the effective
  `swap_spread` rows. Account support responses use the anonymous CBPay
  Support label, and the portal documents browser-language startup before
  login and account locale precedence after login.
### v2.257
**Changed**
- Swap and conversion fee totals now add both fee legs exactly
  (`0.20 + 0.15 = 0.3500`), while the fee remains included in the quoted
  rate.
- The Convert portal now includes a **My Conversion Fees** view with fee
  details and history.
- Support history is anonymized and uses the public CBPay Support label.
### v2.256
**Changed**
- Polygon `polygon:usdce` (USDC.e) is globally disabled for new wallets and
  sends. Existing balances remain visible with a disabled-network badge,
  export remains available, and deposits to existing USDC.e addresses continue
  to credit the separate balance. Disabled controls return `409
  crypto_disabled`; unavailable control storage returns `503
  crypto_controls_unavailable`.
### v2.255
**Changed**
- Chile `CL/UF/card` and `CL/UF/cash` payins are temporarily disabled in production while the corridor approval is pending. The UF documentation and examples remain available for reference; current requests return `409 corridor_disabled` or `422 core_rejected`. Use `CLP` until the corridor is approved.
### v2.254
**Changed**
- OTP login now shows an honest wait while a challenge is pending.
### v2.253
**Changed**
- OTP challenge sending is now all-or-nothing across the member-wide
  budgets: a `429` never consumes another bucket, so retrying a blocked
  request does not extend the lockout. Fresh sends are limited to 10 per
  hour, 3 per 10 minutes, and 30 per 24 hours across actions and channels.
  Reusing a live challenge and TOTP remain exempt. `Retry-After` identifies
  the exceeded bucket: 600 seconds for burst, 3600 seconds for hourly, or
  86400 seconds for daily. OTP screens now show the actual wait time in the
  user's language.
## v2.252 · 7 versions - November 9, 2026
### v2.252
#### Added

- Added operator guidance for controlled card transaction replay and
  c11-first settlement matching, including the rule that `chain: "0"` means
  no chain data.
### v2.251
**Added**
- Added an optional Google Play Integrity flow for Android apps: fetch a single-use nonce, request the token, and report it with `POST /v1/me/device-integrity`.

**Changed**
- Member sessions with bound attestation history now need a fresh successful verdict for protected payouts. Re-attest and retry with the same idempotency key after `integrity_required`; API keys and sessions without bound history remain exempt.
- Added daily quota monitoring with 70% and 90% war-room alerts; alerts do not block requests.
### v2.250
**Changed**
- Manual confirmation now supports pending and expired push payins. The claim atomically reopens an expired payin to pending; `payin_expired` may precede `payin_credited`.
### v2.249
**Changed**
- The proof-of-work challenge endpoint now has its own limit of 200 requests
  per hour per IP, so challenge traffic does not consume the registration
  budget.
- Repeated OTP challenge requests short-circuit to the active challenge with
  `200` and do not send another code.
- Disposable-email feeds now normalize IDNA domains with UTS46-compatible
  processing, matching email normalization.
- Degraded anti-abuse monitoring now makes the attack-mode notice explain that
  its fallback signal triggered the latch.
### v2.248
**Security**
- Hardened sign-up against mailbox-variant abuse: Gmail dots/plus (and `+` sub-addresses on major providers) now resolve to the same mailbox for duplicate detection, so one inbox can no longer open several accounts. Responses are unchanged (`201 pending_verification`).
### v2.247
**Security**
- Passwords now reject the 10,000 most common choices (`weak_password`, same code): pick something less predictable on top of the 8-character minimum. Display names are capped at 120 characters. Login timing no longer reveals whether an account exists.
### v2.246
**Changed**
- Platform administrator credential changes now use double-god maker-checker. TOTP resets clear the secret without email dispatch after approval; email changes notify both mailboxes and retain a pending request on typed `409 duplicate`. Organization-scope administration remains direct.
## v2.245 · 3 versions - November 8, 2026
### v2.245
**Added**
- External links in portal support threads now show the anti-phishing interstitial before opening (same protection as the admin panel).
### v2.244
**Changed**
- Email OTP sends keep the tenant-level exemption and gain a per-destination cap of 6/hour (same anti-mailbox standard as card sessions): pumps to one address are cut without blocking legit logins. SMS/WhatsApp quotas unchanged (30/hour per tenant, 6/hour per destination).
### v2.243
**Added**
- Added documentation for card-review mirrors: core `review` signals become
  visible, reconcilable `in_review` payins, with a 24-hour triage SLA and
  charge-linked settlement safeguards.
## v2.242 · 8 versions - November 7, 2026
### v2.242
**Added**
- Added the `warroom_outreach` webhook payload with `subject`, plain-text `body`, `from` and UTC `at`.
### v2.241
**Changed**

- Transaction review lists now support `status=dispatch_failed` for approved
  banking and card applications whose activation dispatch failed. Account
  responses include `dispatch_failed` and `dispatch_error`; retry the original
  approval idempotently instead of creating a new application.
- Directed review uploads accept multiple files for each originally requested
  document category, including front and back images.
- Person card issuance enforces its one-card limit atomically; a losing
  concurrent request returns `409` and its application fee is refunded.
### v2.240
**Fixed**
- Support tickets with hostile markup, exfiltration links or farm signatures
  are now born `quarantined`: the thread stays hidden until an audited
  reveal (`POST /v1/org/support/tickets/{id}/reveal`, `409 not_quarantined`
  outside quarantine), and outbound notifications carry redacted content.
- Account `phone` must be valid E.164 and `tax_id` a closed charset on
  register, profile and admin writes (`400 invalid_phone` / `invalid_tax_id`).
  Support subjects/bodies with executable markup are rejected (`400
  invalid_characters`); sending quotas apply per account (10 tickets/day,
  30 messages/hour/ticket, `429 too_many_attempts`).
### v2.239
**Added**
- Remediation decision emails always arrive: a background sweep notifies
  `changes_requested` cases that missed their notification (bulk and
  automated decisions included), via the same audited channel.
- The case-link resend email now follows the account locale (EN/ES/ZH)
  and quotes the compliance guidance when the case has one.
### v2.238
**Changed**

- Push announcements for `bank_transfer` and cash payins now remain pending
  for 72 hours before the existing expiry flow emits `payin_expired`.
### v2.237
**Fixed**
- Email one-time codes are no longer subject to the hourly send quota, so sign-in and recovery emails are not blocked by SMS volume. SMS and WhatsApp keep their strict limits.
### v2.236
**Fixed**
- `POST /v1/otp/challenges` on a blocked or closed account now answers
  `403 account_blocked` without sending any code (previously a live
  session could keep requesting SMS inside its TTL window). The 403 gate
  (`gateOTPChallenge`) keeps answering its bare 403 as before.
- Registration rejects four more observed farm domains: `gmail10p.com`,
  `inboxes.com`, `rommiui.com` and `voewo.com` (`400 email_domain_blocked`).
### v2.235
**Changed**

- Payout validation for the PY/PYG, CO/COP, EC/USD and BR/BRL regional
  `bank_transfer`/local payout corridors now returns typed validation errors
  instead of the opaque `400 invalid_payload` response. `invalid_beneficiary`
  identifies the exact field to correct, `invalid_amount` covers malformed
  amounts, `amount_below_minimum` returns HTTP `422`, `invalid_currency`
  identifies an unsupported corridor currency, and `invalid_options` identifies
  invalid rail options. Acceptance and rejection decisions are unchanged.
## v2.234 · 7 versions - November 6, 2026
### v2.234
**Added**
- Polygon USDT, USDC and `USDC.e` (bridged USDC) are available as separate
  `polygon:usdt`, `polygon:usdc` and `polygon:usdce` assets for wallets,
  deposits, withdrawals, transfers, segregated balances, history and balance
  views. All use six decimals; the USDT/USDC.e contracts and native USDC
  contract are documented in the crypto guide.
- Polygon deposits credit after 128 confirmations (~4–5 minutes) and
  withdrawals reconcile asynchronously by `tx_id`; Polygon gas uses POL.
- Settlement, limits, Travel Rule, KYT and analytics value USDC.e at 1:1.
**Changed**
- Automatic conversions into USDC.e that cannot complete remain
  `pending_retry`.
**Not available in v1**
- Swaps, cards, checkout/QR PoS and OTC do not support `polygon:usdce`
  (USDC.e) in v1.
### v2.233
**Added**

- Company accounts can list invited UBOs and directors while KYB is in
  progress, including submission and declaration state.
- Added a tenant-scoped action to resend the same child invite link by email
  without creating a duplicate link or verification.
### v2.232
**Added**
- Company accounts can manage human members with `owner`, `operator` and
  `viewer` roles from the portal or Account API. Owners can add members,
  change roles, block or unblock logins, and reset another member's password.
  These actions require the `member_add` OTP; viewers remain read-only.
### v2.231
**Added**
- Companies can read their own third-party KYC/KYB cases before approval through
  account-scoped, read-only list and detail endpoints, including remediation
  documents and guidance when available.
**Changed**
- Remediation requests preserve a structured document checklist. Identical
  decision content is deduplicated; new requested content can notify again.
### v2.230
**Added**
- Public registration now exposes `POST /v1/auth/pow-challenge` for a
  short-lived Hashcash challenge. When attack mode is active, include the
  solved `pow: {challenge, suffix}` field in registration and email
  confirmation requests. Normal traffic remains compatible with clients that
  omit it.
**Changed**
- Registration abuse controls now apply global velocity limits, a daily OTP
  ceiling and a larger disposable-email domain feed.
**Fixed**
- Registration attempts for blocked email domains return the documented
  `400 email_domain_blocked` response.
**Errors**
- Attack-mode registration without a valid proof of work returns
  `400 pow_required`.
### v2.229
**Added**
- Companies can resend the same remediation link for their own third-party
  cases to the company account email, once per case per day, without a Bearer
  token.
### v2.228
**Added**
- `GET /v1/me/txn-reviews` accepts `?kind=` (payout, payin,
  crypto_withdrawal, banking, crypto_deposit, banking_application,
  card_application) so clients can track open reviews per flow.
- Account WebPush: `GET /v1/me/push/vapid-public-key`, subscribe/list/
  unsubscribe under `/v1/me/push/subscriptions`, and push on review
  transitions (`review_info_requested`, `review_released`,
  `review_rejected`) with a deep-link and no PII.
- Verification request-changes now emails the submission holder
  (account or third party) automatically, deduplicated; manual Remind
  stays as explicit re-send.
## v2.227 · 11 versions - November 5, 2026
### v2.227
**Fixed**
- Verification forms now reject HTML/script content server-side with a
  clear error, so hostile markup can no longer be stored in applications.
  No API contract changes.
### v2.226
**Added**
- Registration enrollment by phone now accepts WhatsApp: `POST
  /v1/auth/register/2fa/sms/begin` takes an optional `channel` (`sms` by
  default, `whatsapp` on request) and answers `400 invalid_channel` for
  anything else. Confirmation is channel-agnostic and future sign-ins ask
  for an SMS code to the verified number.
**Fixed**
- The `invalid_phone` message in transfers and contacts now explains the
  required E.164 format with a concrete example instead of the generic
  provider error.
### v2.225
**Fixed**
- KYB links with legacy alpha-3 country slugs (such as `/on/usa/...`) no
  longer return 404: they redirect to the canonical slug preserving the
  invite, and newly issued links always use canonical slugs. No API changes.
### v2.224
**Added**
- Card payins can open a pre-authorization (hold) with `capture_method: "manual"`: the payer authorizes on the hosted page and the payin stays `pending` until you capture (full amount via `POST /v1/payins/{payinID}/captures`) or void (`POST /v1/payins/{payinID}/voids`, releases without moving money), with paginated history on both `GET` routes. Un-captured holds release automatically (7 days debit, 28 credit) with notification.
**Changed**
- Capture/void replies are idempotent by key (`200` + `idempotency_hit` on replay, `409` on closed holds, `202` while reconciling — same-key retry only, never a new key). Manual requires an interactive full payment (no stored cards, no installments) and needs no OTP.
### v2.223
**Added**
- Chilean card payins accept `currency: "UF"`. The card rail charges the UF amount natively (up to two decimals, e.g. `"1.50"`) and converts it internally; webhooks and receipts preserve `currency: "UF"`. UF combines with issuer installments (`months` 2–48) and is also accepted for announced cash payins (`CL/UF`). The `uf` rate key (OXR `CLF` source) is available for conversion context.
**Changed**
- Decimal violations now surface as 422 `core_rejected` ("amount has too many decimals for this currency"): CLP stays integer-only and UF allows at most two decimals. UF is payin-only — it is rejected as checkout `settlement_asset` and has no balance, swaps, or payouts.
### v2.222
**Added**
- Chilean CLP card payins can request issuer installments with integer `months` from `2` to `48` during `complete`. The hosted checkout shows issuer-reported, curated terms, and an approved payment returns `months` in the receipt.
**Changed**
- `months` omitted, `0`, or `1` means a single payment. Values below `0` or above `48` return `400 invalid_payload` before the payment claim. Stored-card MIT charges and Commerce Installments Beta are excluded.
### v2.221
**Changed**
- Card payins accept optional payer `document_type` and `document_number` in `bill_to`; Chile validates modulo-11 RUTs and returns `400 invalid_payload` for invalid values. Approved completes report `card_saved` when saving was offered and consented, so integrators can tell the payer whether the card was stored.
### v2.220
**Fixed**
- Account and contact names and labels (`display_name`, contact `alias`,
  destination and deposit `label`, API key `label`) now reject HTML/script
  content server-side with `400 invalid_characters`, so hostile markup can
  no longer be stored. Send plain text.
### v2.219
**Added**
- `GET /v1/cards/summary` exposes `has_holder`: whether the account already
  has a cardholder created, so the request wizard only asks issuer data
  when needed. Read-only, account-scoped; the internal id is never exposed.
### v2.218
**Added**
- Colombia Bre-B payouts in whole COP pesos, with supported phone, alias,
  email and user-ID keys, required address and E.164 phone, and P2P-only
  validation.
- Brazil PIX QR confirmation now reports the scanned key type and tells
  integrators when a CPF/CNPJ document is required for email, phone or EVP
  keys. Brazil's portal payout card exposes TED and PIX, including the PIX
  key/QR toggle.
### v2.217
**Added**
- `GET /v1/banking/operations` accepts `?scope=eur`: with no USD banking
  profile it answers `200` with empty lists (`banking_customer: none`)
  instead of `409 no_banking_customer`, so the EUR activity view no longer
  fails for EUR-only accounts. Without `scope` the behavior is unchanged.
- `POST /v1/banking/virtual-ibans` accepts `document_no_expiry` (person)
  and `ubo_{i}_no_expiry` (companies): documents without an expiry date
  (Spanish NIE, permanent IDs) no longer 422 — declare the flag and the
  rail receives a far-future date, audited in the request payload. A valid
  expiry from the verified profile or the request always wins over the flag.
**Fixed**
- The EUR registrant now reads `id_expiry_date` / `id_issued_country` from
  the native KYC profile (previously only provider `govId*` keys), so
  approved profiles with an expiry no longer ask for the date again.
## v2.216 · 7 versions - November 4, 2026
### v2.216
**Added**
- Company accounts can configure account-level branding for hosted KYC/KYB
  links from the portal, with preview, account → organization → CBPay
  fallback, and a fixed “Powered by CBPay” footer pill.
- Added `GET` and `PUT /v1/account/branding` examples to the KYC/KYB guide.
  A link freezes a sanitized brand snapshot when it is created.
### v2.215
**Added**
- Added SMS as a second-factor option during mandatory registration
  enrollment: `POST /v1/auth/register/2fa/sms/begin` sends the code and
  `POST /v1/auth/register/2fa/sms/confirm` verifies the phone, activates
  SMS two-factor and issues the first session. Future sign-ins ask for an
  SMS code, and `GET`/`DELETE /v1/me/sms-2fa` show or remove the factor
  (removal requires proof of possession of the number).
**Changed**
- Registration enrollment now offers the authenticator app or SMS. The
  passkey enrollment endpoints answer `410 passkey_not_offered`; passkey
  login and `/v1/me/passkeys` are unaffected.
**Fixed**
- Fixed the `invalid_phone` response message (PR #1774): it now explains the
  required E.164 format and includes a concrete example.
### v2.214
**Added**
- New `referral_credited` webhook: fires once when a referrer closing pays
  out to the payout account balance.
### v2.213
**Added**
- Added the read-only Referrer Portal guide for profiles, assigned clients,
  accrued commissions and JSON/PDF/XLSX statements.
- Documented account-scoped access, net-profit calculation, pagination,
  localization and safe handling of read-only retries.
### v2.212
**Changed**
- Remediation-capable KYC/KYB links that expire while their submission is
  `changes_requested` or `more_info_required` reopen automatically for 90 days
  when opened; terminal and revoked links remain closed. The response reports
  `opened`, `changes_requested`, and `next_step: resubmit`. A backfill extended
  135 existing eligible cases (108 links in production).
- Invited UBO/director review cards now allow the missing sworn declaration to
  be signed inline without leaving review. Expired-link screens distinguish the
  saved progress and request a new link. No API contract changes.
### v2.211
**Added**
- Added the provider-neutral Chile card payin guide for integer CLP, hosted 3-D Secure checkout, idempotent retries, stored-card consent, voids, refunds, disputes, and signed webhooks.
### v2.210
**Changed**
- Added the final crypto withdrawal detail summary with status, amounts, destination address, network, transaction ID, receipt and tracking actions.
## v2.209 · 3 versions - November 3, 2026
### v2.209
**Changed**
- Support emails now include a ticket badge, quoted reply and portal deep link.
  Replies through the short-lived opaque `support+<token>` Reply-To address
  enter the existing thread (tokens valid 90 days); invalid or expired tokens
  fail closed.
- Account ticket lists support bounded `q` search. Support
  assignment details document a primary administrator plus up to ten extras,
  clickable portal notifications and inline image previews.
### v2.208
**Changed**
- `PATCH /v1/me` now returns `409 verification_in_progress` when the
  account's own verification submission is open. If only an open hosted link
  exists, changing country revokes that link and reissues a free link for the
  new country.
### v2.207
**Changed**
- Directed transaction-review requests now expose the requested document
  categories. Account uploads must send a pending category while any requested
  document remains outstanding; after all requested categories are covered,
  additional valid categories are accepted. Invalid directed uploads return
  the existing `400 invalid_category` error.
## v2.206 · 1 version - November 2, 2026
### v2.206
**Changed**
- Checkout now omits disabled payment corridors from the catalog and quote,
  instead of offering an option that would fail later with HTTP `409`.
- The hosted checkout page restores the pull/collect form. For supported
  wallet pull methods, the payer enters their details; bank and OTP fields
  appear only when the selected method requires them.
- Colombian COP quotes use whole units only.
**Fixed**
- Checkout materialization retries are capped, and final `409` responses are
  reported honestly instead of being retried as if the option were still
  preparing.
## v2.205 · 2 versions - November 1, 2026
### v2.205
**Changed**
- OTP challenge requests now reuse the same live member/action/channel/destination challenge and return `200` without sending another code; fresh sends are limited to 10 per member per hour (`429 too_many_attempts`, `Retry-After: 3600`). Edge logging now records the real client IP.
**Fixed**
- Resubmitting a verification after changes were requested now always resumes the same case (previously a reopened invite could spawn an empty duplicate). No API changes.
### v2.204
**Fixed**
- Corrected the public payroll and balance-expense documentation to use direct treasury credits with no customer funding account.
### v2.203
**Fixed**
- Corrected payroll and balance-expense documentation to use direct treasury credits, `payroll_credit:`/`org_expense_credit:` references, account events, and no customer funding account.
- Verification detail without an explicit required-documents list now reports an empty `pending_documents` instead of re-asking for attached documents; follow `documents_gate` and the reviewer's comments. No API changes.
### v2.202
**Fixed**
- Remediation uploads now land on the verification immediately and reopen review when the requested set is complete. No API changes.
### v2.201
**Fixed**
- Requesting changes on a verification now extends the invite link by 90 days (reviving it if it just expired), so applicants can always complete remediation. No API changes.
## v2.200 · 2 versions - October 31, 2026
- **Card acquiring verticals**: card payin fees and the public payin response now carry the applicable `highrisk` or `servicios7372` dimension when present; issuing card products remain unscoped.
### v2.199
**Added**
- Added optional `customer.document` (plain text, max 50) and top-level `service_type` (plain text, max 120) to card payins for the shipped MDD 7372 acquiring profile.
- Documented account-facing support automations: acknowledgement and verified data messages, progress reminders, 72-hour auto-close, resolution survey, reassignment notice and agent-controlled per-ticket opt-out.
- Documented native OCR document states (`pending`/`running`/`completed`/`failed`), field-level evidence, score and summary fields, and fail-closed behavior when the self-hosted sidecar is unavailable.

### v2.200
**Added**
- Added the authenticated pay-slip portal guide: list by period, open a detail, and download the branded PDF.
- Documented payroll and recurring organization expense flows in the linked API reference.
- Added privacy-first Product analytics guidance: opt-in consent, allowlisted event bands, HMAC identities, portal-only masked replay, first-party `/a` proxy and configuration endpoints.`n

## v2.198 · 2 versions - October 30, 2026
### Documentation terminology
**Changed**
- Renamed visible AML references to AML/CFT across guides and API descriptions; API routes, fields and operation IDs are unchanged.

### v2.198
**Changed**
- Clarified `403 compliance_hold`: the operation was held for review, was not
  processed, and moved no funds. The response now points support requests to
  the `X-Request-ID`; the portal shows a copyable UTC timestamp, error code and
  short request reference.
- Aligned the crypto withdrawal and QR payout guides with the same contract:
  no funds move, the `idempotency_key` is not consumed, and the exact
  compliance reason is not disclosed.

### v2.197
**Changed**
- Raised the EC/USD `bank_transfer` payout corridor limit to USD 100,000 per operation; amounts remain USD 1 minimum with up to two decimal places.
- Documented the invited UBO/director sworn-funds signature step, the existing `409 declaration_required` gate, and automatic `swornDeclaration` dossier item in the hosted KYB flow.
## v2.196 · 3 versions - October 29, 2026
### v2.196
**Changed**
- Native KYC/KYB invite links, liveness links and related UBO/director invites now default to 90 days and accept an explicit `expires_in_days` from 1 to 90. Replays preserve the original expiration. The simulator remains separate: omitted expiry means no expiration.

### v2.195
**Added**
- Support tickets v2: one ticket can start with an optional transaction and can be linked, changed or unlinked later. Added the 11-category vocabulary, `money_stuck`, automatic first-match priority, transaction search, duplicate prevention, attachment SHA-256 deduplication, customer-visible first-response SLA, three-step follow-up and CSAT after resolution or closure.
- Your own self-onboarding submission can be read and remediated before
  approval while it is `pending_review`, `in_review`, `changes_requested`,
  `more_info_required` or `escalated`; third-party, product and money routes
  keep their gates, and terminal `rejected` still returns `403`.
- Pending QR payins now support a shareable public payment link. `GET
  /v1/track-link?kind=payin&id=...` returns `{track_url, code}`; the public
  tracker exposes the payer-facing `pay` block with QR data, conversion and
  expiry. The link is signed and not listable, and the `pay` block is omitted
  outside pending QR payins.

### v2.194
**Added**
- QR payin responses now expose the public numeric `reference`, the complete
  sanitized `charge` on detail reads, and a lightweight `charge` in listings.
  Brazil QR responses include the payer-facing `conversion.amount` as the
  source of truth, `requested_expires_in`, and `ttl_notice` when the rail
  returns a shorter lifetime. Expired QR charges with an image are
  automatically re-materialized by checkout.

## v2.193 · 1 version - October 28, 2026
### v2.193
**Changed**
- EUR virtual IBAN and company-wallet requests now accept optional
  `address_street`, `address_city` and `address_country` overrides alongside
  `address_zip` (snake_case and camelCase aliases). Explicit values override
  the approved KYC/KYB profile, including migrated profiles with an empty
  address; invalid or missing values retain the same `registrant_incomplete`
  path. Corporate `business_activity` now falls back to the account industry
  label when no verified activity label exists.
## v2.192 · 4 versions - October 26, 2026
### v2.192
**Changed**
- KYB hosted links now cover the dedicated `uk`, `es` and `vg` profiles. Unknown link countries use the generic profile with that ISO country; explicit `country: generic` requires `generic_country`. Native KYC/KYB submissions now document complete required identity and business fields.

### v2.191
**Added**
- Added `GET /v1/me/search` for account-scoped search across operations, ledger entries and saved contacts. Queries accept IDs, exact numeric amounts, names/emails, partial references, transaction hashes and idempotency keys; results include `matched_by`, `matched_value` and type-specific detail. Account records and other accounts are never returned.

### v2.190
**Changed**
- Trust Center signing now moves envelopes to compliance review instead of opening downloads: sign responses and status reads carry `review_status` (`pending`/`approved`/`rejected`), `documents` lists granted ids only once released, and downloads on unreleased envelopes answer `409 review_pending`. Clients are emailed on release (with the granted list), rejection (with the reason), and revocation.
### v2.190
**Added**
- Added enriched card listings, aggregate card summaries, and an organization-wide card transaction feed. Card reads now support free-text, physical-card, cardholder-kind, spending-asset, account, status, date, and pagination filters; card details expose current daily and monthly usage.

### v2.189
**Fixed**
- Fixed login 2FA code email spam: back-to-back logins now reuse the pending code instead of sending a new email every time, and sends stop after 5 uncompleted codes in 24 hours (completing a code or resetting the password re-enables them). The `otp_required` response is unchanged.

## v2.188 · 2 versions - October 24, 2026
### v2.188
**Added**
- Added the transaction-linked support ticket account flow, organization queue, SLA controls, internal notes, quick replies, CSAT and signed identifier-only events.

### v2.187
**Added**
- Added announced `push` cash payins for 13 live country/currency corridors. The response preserves `payer_name` and uses the exact cash note; confirmation is maker-checker, the announcement expires after 24 hours with `payin_expired`, and the maker request has no system TTL.

## v2.186 · 5 versions - October 23, 2026
### v2.186
**Changed**
- Documented CLP as a zero-decimal fiat-ledger asset: same-asset transfers,
  Banking hold and derived instrument balances, same-currency identity payout
  settlement with zero spreads, feed-based valuation with `unpriced` fallback,
  and fail-closed swaps, conversion, cards, checkout/POS and
  `default_payin_asset` gates.

**Changed**
- Added `CL/CLP/fintoc` to the company additional-account and person
  second-virtual Banking documentation. Banking receives, retains and exposes
  a derived CLP balance for the instrument; CL payouts always originate
  from the root account, with no physical sweep-exempt behavior. Company
  Banking accounts remain capped at 50 per corridor and use idempotency keys.

### v2.185
**Changed**
- Treasury for the Chilean CLP deposit source now renders settled movement
  rows with credit/debit direction, minor-unit settled amount, counterparty
  name and account number, comment, and reversal flag when available. The balance remains
  `unsupported` because no current-balance endpoint exists.
**Added**
- Checkout links now quote Brazil QR in both BRL (for payers) and BOB
  (direct). BRL selections convert to BOB at materialization with the same
  mid rate and auditable `platform_quote` snapshot as direct payins; the
  frozen view stays in BRL. With two currencies, materialize sends
  `?currency=BRL` (or `BOB`); both options require the payer CPF
  (`payer_required`).

### v2.184
**Added**
- The `403 otp_required` response of protected actions may now carry
  `challenge_id`, `phone` (masked destination) and `expires_at`: the gate
  reuses a live challenge or creates one for you. Verify the code directly
  and retry with `X-OTP-Token`, skipping the explicit
  `POST /v1/otp/challenges` (still available as a fallback).

### v2.183
**Changed**
- `GET /v1/payouts/banks` accepts the display-only `include_variants` query
  parameter (`true`, `1` or `yes`) to include internal rail-variant bank
  catalogs. The default catalog stays first and wins duplicate codes; omit
  the flag for the historical response. Creation selectors must continue
  using the default catalog.
- Clarified that the holder of a dedicated `CL/CLP/fintoc` account is the
  company that owns the CPF used for the account, not the payer or end user.

### v2.182
**Added**
- Payin list and detail responses now expose the optional top-level `payer_bank`
  catalog code for VE/VES collect and checkout charges completed through a pull
  method. The code comes from the persisted collect request; resolve its display
  name with `GET /v1/payouts/banks`. It is omitted when no valid snapshot exists.

## v2.181 · 6 versions - October 22, 2026
### v2.181
**Fixed**
- Brazil QR payins left unpaid now close automatically: when the rail
  cancels the QR, the pending payin transitions to `expired` with a visible
  `failure` object and emits `payin_expired`, instead of staying `pending`.

### v2.180
**Added**
- Brazil QR payins now accept BRL as the recommended input in addition to
  direct BOB. BRL inputs are converted at the mid rate without quote spread,
  rounded half-up to cents, and returned with `bob_charged` and an auditable
  `platform_quote`; the original quote is preserved on replay.

### v2.179
**Changed**
- Announced `bank_transfer` payins now fail fast with the reused
  `amount_below_minimum` code when the amount cannot cover the account's fixed
  fee at its current rate. Matched inbound deposits below that fee minimum
  terminalize as `failed` with a visible `failure` object; unmatched deposits
  remain `unassigned` for manual routing. No futile retry or new webhook event
  is emitted.
- Clarified the `expires_in` contract for QR payins: the server selects the
  rail, the effective maximum is 86,399 seconds on the legacy rail or 604,800
  seconds on the 7-day QR rail, and values above the selected maximum are capped
  rather than rejected.

### v2.178
**Fixed**
- Automatic US/USD wire payouts now complete bank beneficiary setup with the
  required routing number and account type. If the bank rejects a payout,
  `GET /v1/payouts/{payout_id}` and `payout_status_changed` now expose the
  actionable `status_message`, so integrators can distinguish a compliance
  review from missing required fields without retrying blindly.

### v2.177
**Added**
- Mandatory 2FA enrollment now gates new registrations, invited members and new OAuth accounts: email confirmation returns `pending_2fa_enrollment` with a 30-minute token, and TOTP or passkey enrollment is required before the first session.
- Login, refresh and environment handoff remain blocked for members whose first factor is not enrolled.
**Changed**
- Brazil QR payins are denominated in BOB. The response now documents the
  payer-facing BRL conversion (`conversion.amount`, `conversion.currency`,
  `conversion.rate`) and the rail-provided `expires_at`; the CPF and optional
  payer contact fields remain unchanged.
- Added the Chile `CL`/`CLP` `fintoc` Business Accounts guide for reusable
  virtual deposit accounts, holder details, inbound matching and integer-peso
  payouts. The existing hosted `fintoc` checkout and `bank_transfer` corridor
  remain separate.

### v2.176
**Fixed**
- EC/USD `bank_transfer` payouts now validate the USD 1–10,000 corridor
  range and required beneficiary fields before creation or debit. Requests
  outside the range return `amount_below_minimum` or `amount_above_maximum`;
  incomplete beneficiaries return `invalid_beneficiary` with the exact field.

**Changed**
- Added provider-agnostic timing guidance for US ACH, Fedwire/wire and SWIFT
  banking withdrawals and payouts: approximately 24–48 business hours for
  ACH, the same business day (up to 24 hours) for Fedwire/wire, and 24–48
  business hours for SWIFT, which may take longer depending on the receiving
  bank. No API contract changed.

**Added**
- **KYC/KYB remediation:** self onboarding now documents the
  `self_verification_in_progress` 409 and re-serving the current open link.
  The current case remains authoritative after later duplicate rejection;
  native details expose remediable `pending_documents`,
  `documents_received`, and `changes_requested_comments`, and completing
  the requested documents reopens the same submission as `pending_review`.
- Company onboarding now includes the Wolfsberg CBDDQ v1.4 questionnaire
  with draft persistence, conditional questions, branded PDF generation and
  `wolfsberg` document attachment.
- Brazil QR payins now accept `method: "qr"` with `BR`/`BRL` and require the
  payer CPF in `payer_document`. Optional payer phone and email fields are
  documented, together with webhook-first confirmation, safe delayed
  reconciliation, expiration and idempotent replay behavior.
## v2.175 · 6 versions - October 20, 2026
### v2.175
**Changed**
- **Breaking:** the Trust Center NDA room now requires a CBPay account with approved KYC/KYB. `POST /v1/trust/nda-requests` requires a logged-in member session (API keys cannot request or sign); identity fields must match the verified account. New member endpoints: list/get my requests, in-portal signing with drawn signature, per-request downloads, and review/signed PDFs. The anonymous token flow is closed for new envelopes; existing signed entitlements were revoked.
### v2.174
**Added**
- Trust Center NDA room now serves 31 documents: 7 vendor certificates joined (Sophos ISO 27001, TX-RAMP Cloud/MDR, NIST/CIS/PCI cards; Cloudflare ISO 27001). Every vendor PDF is now requestable under NDA from the Trust Center.
### v2.173
**Added**
- Trust Center NDA room now serves 24 documents: 10 PCI DSS/SAQ-A and ASV scan reports (Aperia, September 2026) joined the room. Requests accept an optional `document_ids` selection (omitted means all; explicitly empty is rejected); downloads, status, and the completion email honor the selection.
- NDA signing captures a drawn or typed signature, printed on the signed NDA and attached to the completion email. The pre-signature branded PDF can be viewed and downloaded from the signing page (`GET /v1/trust/nda/sign/{token}/review.pdf`, signed copy at `.../signed.pdf`).
### v2.172
**Fixed**
- Verification reads on migrated legacy tombstones now return the live case data
  with `status: migrated`, migration trace fields and `migrated_to`; writes
  against the frozen ID return `409 superseded` with the live ID to operate.

### v2.171
**Changed**
- Verification document uploads (`POST /v1/kyc|kyb/submissions/{id}/documents/upload`) now cap the file at 15 MiB (+64 KiB envelope overhead), matching the core limit; the `file_too_large` message reads "file exceeds 15 MiB". Uploads stream through the proxy without buffering the file in memory.

**Added**
- UK KYB company numbers are now shape-validated and normalized in the business form (8-character Companies House format, e.g. `12345678`, `SC123456`).

**Fixed**
- Typed signatures reject `typed_name` over 120 characters with `422 invalid_signer` (same cap as `signer_name`).
- Re-signing a declaration with a different signature mode (drawn vs typed) now creates a new version instead of returning the previous one; the mode is part of the signed document hash.
### v2.170
**Changed**
- Trust Center NDA room now holds 14 documents: Canada's FINTRAC and PSP registrations went fully public (direct download on the site), and 7 vendor audit reports (Sophos C5, SOC 2, PCI AOC, healthcare risk; Cloudflare C5, SOC 2, PCI AOC) joined the gated room. Guide: [Trust Center & NDA room](https://docs.cbpayapp.com/en/guides/trust-center-nda).

## v2.169 · 3 versions - October 19, 2026
### v2.169
**Changed**
- All money numbers now display in US format (thousands with comma, decimals with point: `1,234,567.89`) across the portal, receipts, trackers and statements, for fiat and crypto in every country. API, CSV and XLSX values are unchanged (machine format, no thousands separators).

**Added**
- Added the provider-agnostic Trust Center & NDA room: public metadata, idempotent access requests, emailed tokenized signing, five-year gated downloads, status reads and actionable error codes. The public guide is [Trust Center & NDA room](https://docs.cbpayapp.com/en/guides/trust-center-nda).

### v2.168
**Added**
- Added the read-only Argentine bank-alias resolution endpoint
  `GET /v1/payouts/ar-alias/resolve`. Resolve the alias, confirm the
  verified holder, then create the normal payout with `account_number` set to
  the original alias plus the returned `tax_id` and optional holder name;
  dispatch re-resolves the alias and records `destination_alias`. Account lookups are
  limited to 10 per minute and return stable validation, verification,
  not-found, throttling and temporary lookup errors.

### v2.167
**Fixed**
- Banking deposit-account movements accept optional `from`/`to` date bounds; omitting both lists all available movements with pagination. Invalid date formats or ranges still return `400 invalid_range`.

## v2.166 · 4 versions - October 16, 2026
### v2.166
**Added**
- US/USD `ach`, `wire` and `swift` payouts now require an explicit payment-purpose catalog value, with `purpose_detail` only for `Other`; wire also requires `beneficiary.account_type`. Added actionable pre-debit validation codes and documented the breaking removal of the create-time purpose default.
- Organization expense payments accept the purpose at pay time, and expense exports support audited, organization-branded XLSX downloads with the same filters as the list.
**Fixed**
- Replaced opaque `invalid_payload` responses for known beneficiary, amount, minimum, country and purpose failures with stable codes and field-specific messages.
### v2.165
**Changed**
- `BO/BOB/bank_transfer` payin detection is now push-first: bank transfer
  notifications confirm credits as they arrive, with statement polling kept
  as an idempotent backstop. `GET /v1/payins/methods` reports
  `delivery: "push+polling"` for this corridor. No endpoint, field, error
  or webhook contract changed — integrations keep receiving the same
  `payin_credited` event.
### v2.164
**Changed**
- vIBAN and company-wallet reads now retain an actionable, provider-agnostic
  `last_error` detail when an upstream authorization failure is safely
  available. HTTP status, error code, response shape and retry/reconciliation
  rules are unchanged.
### v2.163
**Added**
- Company multi-banking deposit accounts for BO/BOB, MX/MXN and AR/ARS,
  including labels, the 50-per-corridor soft cap, exact balance and movement
  reads, and third-party KYC/KYB banking intents.
- Explicit `source_instrument_id` selection for BO/BOB payouts and QR
  confirmations, with fail-closed ownership and ambiguity errors.
**Changed**
- Company AR CVUs can defer bank-alias selection; operating reads remain
  blocked with `alias_pending` until the alias is set.
## v2.162 · 1 version - October 14, 2026
### v2.162
**Changed**
- BTC swaps at or above USD 1,000 now use a pre-trade market-price guard.
  Divergence returns `422 guard_diverged`; unavailable market data proceeds with
  an operational alert and the existing execution-price safeguards.
- Added the provider-agnostic explanation of the guard to the swaps guide and
  error catalog. Internal checkout/payin conversions and OTC flows are outside
  this guard.
## v2.161 · 1 version - October 13, 2026
### v2.161
**Changed**
- Added the administrator-initiated member password recovery link flow:
  `POST /v1/auth/password/reset-link` redeems a single-use 60-minute link,
  verifies the member email, clears pending registration and revokes all
  sessions. Member admin triggers now return `link_sent` when the portal is
  configured, with an honest `code_sent` fallback when it is not.
- Registration now returns `pending_verification` without a session; confirm the email with `POST /v1/auth/register/confirm` to receive the first session. Duplicate registrations use the same response.
- Added account-scoped login, password-recovery and reset-attempt limits.

## v2.160 · 1 version - October 12, 2026
### v2.160
**Added**
- Added Brazil regional coverage: provider-agnostic BRL payouts via `pix` and `bank_transfer`, plus hosted `BR/BRL/pix` payins with a 1 BRL minimum and required payer name/document.
- Documented BRL two-decimal amounts, PIX key formats, TED beneficiary fields, and the neutral organization rail selector.
- Added provider-agnostic PY/PYG, CO/COP and EC/USD regional payout and payin
  guidance. The catalog now documents `wallet`, hosted checkout and collect
  behavior, including integer-only COP and payer identity fields.

- Contract envelope PDF downloads accept `?lang=es|en`; details expose `available_langs`, counterparts render from the frozen snapshot without a separate hash, English requires counsel, and language-aware filenames and fail-closed storage errors are documented.
## v2.159 · 2 versions - October 10, 2026
### v2.159
**Added**
- Manual EC/USD push `bank_transfer` receipt confirmation is now a two-step maker-checker: `POST /v1/payins/{payinID}/confirm-received` opens a pending request without crediting, `POST /v1/payins/{payinID}/confirm-approve` approves it (a god different from the maker) and credits, and `POST /v1/payins/{payinID}/confirm-cancel` discards it; new `confirm_request_conflict` and `confirm_account_mismatch` codes (HTTP 409).
### v2.158
**Added**

- `POST /v1/otp/challenges` accepts an optional `channel` field (`sms`, `whatsapp`, `email` or `totp`). When omitted, the server resolves the channel from your OTP preference, the organization default, or SMS. The response returns the resolved `channel` plus the destination in masked `phone` form (email challenges mask the address; TOTP challenges return the literal `authenticator_app`).
- Challenge creation can now answer `400 invalid_channel` for unknown values and `403 channel_locked_by_org` when the explicit channel is weaker than the org floor for the action (the floor only raises the channel, never lowers it). Picking `channel` explicitly also disables the automatic fallback to another channel.
## v2.157 · 1 version - October 7, 2026
### v2.157
**Added**

- Added support for manual `EC/USD/bank_transfer` payouts. Eligible payouts are created in `processing` with `status_code=manual_dispatch`; operators confirm bank settlement through `POST /v1/org/treasury/manual-payouts/{payoutID}/confirm-manual-paid` with `bank_reference`, `paid_amount`, `reason`, and `idempotency_key`. The paid amount must match exactly, and a replay with the same key is safe.
- Added support for announced `EC/USD/bank_transfer` payins. Operations can confirm receipt through `POST /v1/payins/{payinID}/confirm-received` with the bank reference and received amount; only eligible announced pending payins can be confirmed, and a matching replay returns `idempotency_hit: true`.
## v2.156 · 3 versions - October 5, 2026
### v2.156
**Added**

- Added provider-agnostic destination rejection protection to payouts: a recent bank rejection returns `422 destination_recently_rejected` before creation or debit; an intentional retry uses a new idempotency key and `options.destination_retry_ack`.

- Public contract verification: `GET /verify/contracts/{code}` returns a signed authenticity statement for a Grupo CB framework contract (JSON by default, human HTML page with `Accept: text/html`). No credentials; invalid codes answer a generic 404; rate-limited per IP. See `/en/guides/contract-agreement`.
- Contract envelope JSON (account and org detail) now exposes `verify_code`: the public code printed in the verification block of the final PDF (QR + caption with the short document hash).
### v2.154
**Added**

- New Funding hub: one guide for every funding account by currency (ARS, BOB, MXN, EUR), with the funding-vs-banking split, creation and reading.
**Changed**

- Merged the BO virtual-accounts deposit content into the Funding hub; the BOB payout section moved to the payouts guide. Removed the standalone BO and company-wallet guides; redirects point to the new homes. Docs-only: no API behavior changed.
## v2.153 · 1 version - October 4, 2026
### v2.153
**Changed**

- Restructured the Banking guide around the two kinds of local-fiat destinations: funding accounts (purpose `fondeo`, auto-converted to your principal balance) versus Banking accounts (purpose `banking`, which keep BOB, MXN and ARS balances locally for payouts), followed by one section per currency (USD, EUR, BOB, MXN, ARS) with cross-links to payins, payouts, SEPA, vIBANs and the account views. USD is documented everywhere as the principal balance, changeable any time with `PUT /v1/settlement`. Docs-only: no API behavior changed.
- Corrected related guides and specs against the implemented behavior: the statement is requested only with the `format` parameter (no `Accept` header support); a failed conversion keeps funds in the received asset; approved card collections settle in USD; and the card-session open cap is 10,000. Docs-only: no API behavior changed.
## v2.152 · 3 versions - October 3, 2026
### v2.152
**Changed**

- Rewrote the money model and related guides around the USD principal currency: new accounts settle in USD, legacy accounts keep USDT, and all ten ledger assets (USD, USDT, USDC, BTC, GOLD, SILVER, PLATINUM, BOB, MXN, ARS) are listed in canonical order with their real decimal places. Transfers, payins, checkout, refunds, swaps, statements, banking funding, analytics and the FAQ now describe the same behavior the API implements. Docs-only: no API behavior changed.
- Consolidated every euro topic into one Banking EUR section: funding (`funding_usdt`) and banking (`banking_eur`) virtual IBANs, requesting and reading them, third-party requests, the `BANK_EUR` balance, SEPA sending and receiving, errors, and FAQ. The SEPA payout page and the company-wallet balance section now point to that single source instead of repeating it. Docs-only: no API behavior changed.
### v2.151
**Added**

- Expanded the public error index to cover environment handoffs
  (`invalid_handoff`, `handoff_replayed`), 2FA and passkeys
  (`channel_locked_by_org`, `passkey_exists`, `totp_already_enrolled`)
  and checkout/payout documents (`materializing`, `invalid_file_name`,
  `unsupported_media_type`), each with its HTTP status and fix. Docs-only:
  no API behavior changed.
### v2.150
**Added**

- Added handwritten client signatures to contract envelopes. The signing
  endpoint accepts the required Base64 PNG `signature_png` value, including an
  optional `data:image/png;base64,` prefix, and returns
  `422 invalid_signature_image` for invalid or blank images and for violations
  of the size, dimension or ink-pixel limits. Valid signatures are embedded in
  the Client block of the final PDF; envelope details expose only the boolean
  `has_client_signature`, and legacy envelopes keep their text rendering.
## v2.149 · 6 versions - October 2, 2026
### v2.149
**Added**

- Added the Grupo CB framework agreement template `v13.4` to the account
  contract flow. The Spanish version is the current version; the English
  version remains a draft pending external review.
- Contract details expose the frozen `template_version` and append-only
  lifecycle `events`. Signing now fails closed with `422
  contract_template_superseded` when the envelope was issued from an older
  template; void the envelope and issue a new one instead of signing it.

**Changed**

- The Spanish legal agreement now removes Colombia, adds the PIX row, documents
  API instruction-receipt latency at p95/p99, and states the daily cutoff as
  `00:00 UTC` for the following day.

### v2.148
**Changed**

- CL/CLP bank-transfer payouts now reject non-whole amounts with HTTP `400`
  `invalid_amount` and the message `amount must be a whole number of CLP
  (this currency has no minor unit)` before any debit, hold, payout resource
  or dispatch. Whole-number inputs such as `30000` and `30000.00` remain
  accepted. This replaces the previous post-debit `core_rejected` /
  `invalid payload` outcome for this validation case.

### v2.147
**Added**

- Added organization-admin banking intent updates for KYC/KYB submissions.
- Added public errors `unsupported_document_type` and
  `invalid_document_file` for banking customer document uploads.
### v2.146
**Added**

- Added optional idempotency for QR payins: the same key and equivalent payload
  replay the original charge with `idempotency_hit: true`, while a conflicting
  payload returns `409 idempotency_conflict`.
- Documented `400 invalid_idempotency_key`, the body/header key precedence, and
  live-status lookup for replayed charges.

### v2.145
**Added**

- Added the verified-company contract view in the account portal: envelope
  lists use the existing `items` collection, while details expose the
  append-only `events` collection and each event's `event` name.
- Contract notification emails now include a **Review and sign** button and
  the plain-text portal link `/contracts/{envelopeID}`; the pre-signed PDF
  remains attached.

**Changed**

- Redesigned contract PDFs with organization branding, a full-bleed cover,
  status badge and page footers.
- Updated the Grupo CB framework agreement to template `v13.3`. The agreement
  body no longer presents a flat fixed-price table; Appendix A points to the
  current Client Fee Schedule/Program and groups applicable entries with
  localized labels matching the pricing dashboard, including Fiat payments,
  Compliance, Cards, Banking, Wallets and Other.
- No API paths, response keys, error codes or webhook types changed.

### v2.144
**Changed**

- Updated the Grupo CB framework agreement to template `v13.2`. Organization
  issuance now fails closed with `422 contract_unfillable` and a `missing`
  array when effective pricing coverage is absent; account-facing snapshots
  and PDF pricing appendices omit internal spreads, while the organization
  admin snapshot retains them. Completing the client ceremony also records
  the `contract_signed` journey milestone automatically.
## v2.143 · 1 version - October 1, 2026
### v2.143
**Added**

- Added the Grupo CB framework agreement ceremony for verified company
  accounts: member envelope list/detail/PDF/sign routes, human-session
  signing with consent and a single-use `X-OTP-Token`, the
  `contract_envelope_completed` event, and actionable contract errors.
## v2.142 · 3 versions - September 30, 2026
### v2.142
**Added**

- Added dedicated deposit instrument metadata (`instrument_id` and `instrument`)
  to payin list/detail responses, the `instrument_id` list filter, and
  `payin_credited` webhooks. New credited pushes can also expose bank-reported
  `payer` identity; omitted fields remain honest. Dedicated-account payer
  identity is screened through the existing payin flow and may enter review.

### v2.141
**Added**

- Documented the user-chosen Argentine `bank_alias` required for AR/ARS
  deposit-account creation at the platform layer, the
  `PUT /v1/payins/deposit-accounts/bank-alias` core route,
  its format and actionable `422 alias_taken` response, and the separate
  verified-name-derived profile alias behavior.

### v2.140
**Added**

- Documented `direct` and `batched` as the organization-scoped dispatch
  variants for the `CL/CLP/bank_transfer` corridor in the public corridor
  variants schema. `direct` remains the effective default when no selector
  row exists; `batched` is subject to the global environment gate.

## v2.139 · 3 versions - September 29, 2026

### v2.139

**Changed**

- Documented that a paid Bolivia QR payin may expose bank-reported payer identity in `GET /v1/payins/{payinID}` through `payer_source: bank_event` and the optional `payer` fields. No endpoints, error codes or webhooks were added.

### v2.138

**Added**

- ARS and USD bank payouts accept a bank alias in `beneficiary.account_number`;
  the platform resolves it before dispatch and keeps USD CBU-only.
- AR/ARS deposit-account responses may include the optional
  `details.bank_alias` alongside the 22-digit CVU.

### v2.137

**Changed**

- Card issuance now documents optional `cardholder.first_name` and
  `cardholder.last_name` overrides for the printed name. When omitted, the
  approved KYC/KYB profile supplies them; explicit values win, and their
  combined UTF-8 length is limited to 22 bytes.

## v2.136 · 4 versions - September 28, 2026

### v2.136

**Changed**

- Updated the public fee configuration schema to include `banking_monthly`
  and remove the obsolete `compliance_transaction` service value. Detailed
  organization pricing behavior remains documented in the private admin API.
- The admin pricing model now charges `banking_return` after successful
  reconciliation, idempotently per operation.

No public endpoint, error code or database migration was added.
### v2.135

**Added**

- Clarified that Client Journey operations belong to the private
  organization-admin documentation; this public API release adds no Journey
  endpoints or account-facing flow.
### v2.134

**Fixed**

- SEPA payouts and EUR Banking withdrawals now debit from the selected
  customer's vIBAN; the treasury account is no longer used as the source.
### v2.133

**Added**

- EUR Banking now uses the direct virtual-IBAN flow. Accounts can request a
  `banking_eur` virtual IBAN without creating a generic Banking customer first.
- Generic Banking customer onboarding is USD-only; sending `currency: "EUR"`
  returns `banking_eur_requires_viban` and points the integrator to Operar EUR.

## v2.132 · 1 version - September 27, 2026

### v2.132

**Changed**

- New accounts are USD-principal: `settlement_asset` and
  `payin_settlement_asset` default to `USD`. Legacy accounts with an explicit
  `USDT` setting remain unchanged, and in-flight operations are never
  re-quoted.
- Added `USD` to the supported settlement, payin, swap, checkout/POS and
  card asset surfaces where accepted. USD ledger amounts use two decimal
  places, and USD↔USDT swaps use 1:1 pricing.
- Controversy responses now distinguish the hold asset from its normalized
  USD-equivalent fields through `hold_asset`, `disputed`, `held`,
  `disputed_usdt`, and `held_usdt`.

Every change to the CBPay API and this documentation, most recent first.
Breaking changes are announced in advance and flagged as **Breaking**.

## v2.131 · 2 versions - September 26, 2026

### v2.131

**Added**

- Added public documentation for the Argentina payout validation errors
  `invalid_cuit` and `invalid_cbu` (HTTP 400). Send an 11-digit CUIT/CUIL in
  `beneficiary.tax_id`; send a 22-digit CBU/CVU in
  `beneficiary.account_number`, with CBU required for USD. See the
  [payout errors](https://docs.cbpayapp.com/en/errors).

### v2.130

**Changed**

- EUR SEPA Banking withdrawals now accept the structured top-level
  `beneficiary_type`, `beneficiary_given_name`, `beneficiary_first_surname`,
  optional `beneficiary_middle_name`, and corporate `beneficiary_name` fields.
  The platform forwards them as part of the operation request so the beneficiary
  identity can be resolved before dispatch; other banking rails may omit them.

## v2.129 · 1 version - September 25, 2026

### v2.129

**Added**

- Deposit destinations now expose `purpose`: `fondeo` (default, converts
  incoming fiat to USDT) or `banking` (retains local fiat for payouts).
  Banking is limited to BO/BOB, MX/MXN and AR/ARS `bank_transfer`; invalid
  values return `invalid_purpose`.

## v2.128 · 4 versions - September 24, 2026

### v2.128

**Changed**

- Fiat BOB, MXN and ARS payouts can now debit the same local-fiat balance.
  Same-currency settlement uses rate `1` with zero settlement spread. Cross-fiat
  settlement returns `pricing_unavailable`, and amounts above two fiat decimals
  return `invalid_amount`. `GET /v1/rates` marks these assets with
  `same_currency_only: true`.

### v2.127

**Changed**

- Added public error documentation for configurable money-out limits: `amount_below_minimum`, `amount_above_maximum` and `velocity_limit_exceeded`. Organizations configure these controls; missing limits remain unrestricted.

### v2.126

**Added**

- Added account-level local-fiat payin holds for BOB, MXN and ARS, with asset-aware payin/refund payloads.

### v2.125

**Added**

- Added BOB, MXN and ARS as two-decimal ledger assets. Balances, history and analytics now expose them; same-asset transfers remain supported, while swaps, cards, checkout and POS keep explicit v1 rejection gates.

## v2.124 · 3 versions - September 23, 2026

### v2.124

**Changed**

- Organizations can now enable a new internal BOB QR collection route through
  their platform operator. The public `POST /v1/payins` request, opaque
  `charge` response and existing `payin_received` webhook remain unchanged;
  availability is controlled by the organization and is not selected by the
  integrator.

### v2.123

**Changed**

- Clarified that this OTC Desk follow-up is organization-admin-only. No public
  customer integration guide, endpoint contract or customer-facing webhook
  behavior changed; the public OTC Desk guide remains **N/A**.

### v2.122

**Added**

- Added the API Reference entry for the Telegram OTC Desk callback
  (`POST /v1/public/telegram/otc-desk/{orgID}/webhook`). Telegram calls this
  endpoint; it is not a customer integration webhook and no new webhook event
  is emitted by the Desk.

## v2.121 · 3 versions - September 22, 2026

### v2.121

**Changed**

- Corrected the SEPA source gate: customer payouts require an allocated,
  active `funding_usdt` virtual IBAN, while EUR Banking withdrawals use
  `banking_eur`.
- Documented deterministic source selection, server-side ordering identity
  from the vIBAN registrant, legacy profile fallback, and the
  `funding_account_unavailable` / `registrant_incomplete` outcomes.
### v2.120

**Changed**

- Payin rate documentation now exposes `payin_rate_source` (`lot` or
  `spot`) and the optional payin `rate_source` in create/detail responses.
  USDT payin FIFO inventory is consumed at credit time; a shortage falls back
  to spot without changing the quoted credit.

### v2.119

**Changed**

- SEPA Instant payouts now require an allocated and active `funding_usdt`
  virtual IBAN for customer accounts. Use the optional
  `source_virtual_iban_id` when several active EUR funding accounts exist;
  the ordering identity is derived from the selected vIBAN registrant.
- Added the documented `funding_account_required`,
  `ambiguous_source_viban` and `funding_account_unavailable` outcomes.

## v2.118 · 2 versions - September 21, 2026

### v2.118

**Changed**

- **Deposit-first portal flow**: On `/payins/new`, Bolivia (`BO`) and Mexico
  (`MX`) now always show the account's dedicated receiving account, matching
  My accounts. If no dedicated instrument exists, the portal shows an honest
  empty state with guidance to create the account or complete verification;
  it no longer offers announced-transfer payer options for these corridors.
  API routes and response shapes are unchanged, and integrators can still use
  announced `POST /v1/payins`.
### v2.117

**Changed**

- US/USD bank-rail payout guidance now requires a **PDF** supporting document
  for the `ach`, `wire` and `swift` flows. The operator-only manual release
  action is not part of the public integrator API; payout creation and the
  existing status/webhook lifecycle are unchanged.

## v2.116 · 1 version - September 20, 2026

### v2.116

**Changed**

- Clarified the contents of organization-generated dispute evidence packs:
  card-operation details for card payins, FIFO spend destinations and the
  merchant's full verified KYB/KYC identity are included; payer data remains
  masked and raw payin payloads/PAN-adjacent fields are excluded.

## v2.115 · 6 versions - September 19, 2026

### v2.115

**Changed**

- **My accounts labels and guidance**: the Fiat tab is now labeled **Fiat to
  crypto**; its URL slug remains `?tab=fiat`. The Crypto, Fiat to crypto and
  Banking tabs now include short introductions and a note that receiving
  accounts are unique to the account and not shared. Where an icon denotes a
  network, TRON and Ethereum now use their network icons instead of asset
  icons. No API route or response shape changed.
### v2.114

**Changed**

- **Administrator-controlled verification recovery**: `POST /v1/me/verification/link`
  now returns `403 account_blocked` when an administrator has deactivated or
  closed the account, and `403 verification_rejected_requires_admin` when an
  administrator rejected its KYC/KYB. The account holder must contact an
  administrator to restore the account or reopen verification; accounts still
  awaiting verification (`none` or `pending`) are unaffected, while approved
  accounts still return `409 already_verified`.
### v2.113

**Changed**

- The QR payout guide now documents the synchronized two-step contract:
  debit-free scan, idempotent confirm, optional `settlement_asset` and
  reconciliation through the existing payout when the status is transient.

### v2.112

**Changed**

- **Credited-only dispute operations**: single-case opening and manual
  import-row binding now return `409 payin_not_credited` when the payin is not
  `credited`; no hold is created. Batch and import flows report the condition
  per item or row.

### v2.111

**Added**

- Organization administrators can preview and confirm dispute opening from a
  pasted list of payin identifiers. The flow resolves exact matches,
  exposes ambiguities before any hold, opens credited payins only and returns
  idempotent per-item results.

### v2.110

**Added**

- Added the fraud and disputes panel: account read-only case/evidence routes,
  org-admin operations, preventive holds, maker-checker closes, processor
  spreadsheet imports, immutable evidence packs and `dispute_status_changed`.
- Added `disputes` analytics, `disputed` balance visibility and `disputes[]`
  statement coverage. The deadline worker emits T-7/T-3/expired alerts
  without moving money on expiration.

## v2.109 · 8 versions - September 18, 2026

### v2.109

**Changed**

- **My accounts F2**: the `/accounts` page now uses visual pickers for
  Crypto (asset → network), Fiat (country → transfer-details sheet) and
  Banking (country → account). US Banking accounts are grouped under ACH,
  Wire and SWIFT sub-tabs.
- The account hero shows the owner's photo/name when available, the alias and
  the account QR. Crypto and Banking cards can show a QR with the
  organization's branding symbol; Fiat transfer sheets intentionally have no
  QR.
- Fiat transfer sheets expose the returned holder, bank, BO merchant NIT and
  receiving number fields, with individual copy actions and **Copy all**.
  The selected tab and destination can be deep-linked with `?tab=&sel=`.

**API**

- Deposit-account responses add optional `alias`, `merchant_nit` and
  `bank_name` fields. They are returned only when the receiving rail provides
  them; clients must not infer missing values.

### v2.108

**Added**

- Account integrations now expose `GET /v1/integration-status` and gate
  account API-key and webhook creation by approved company KYB or an active
  person grant. Human sessions and the relevant OTP action are documented.
- Registration, verified-email OAuth account creation and email changes now
  document the global `email_domain_blocked` policy.

### v2.107

**Added**

- Payout responses, `payout_status_changed`, CSV exports and receipts now
  expose additive `uetr` and `imad` bank-tracking fields when available.
- The payout guide explains how these identifiers relate to bank confirmation
  and the public transaction tracker.

### v2.106

**Changed**

- **My accounts navigation**: the CBPAY hero now leads to three deep-linkable
  tabs: **Crypto** for deposit wallets, **Fiat** for MX/CLABE, BO/BOB and EUR
  funding instruments, and **Banking** for USD/EUR bank accounts, Banking
  virtual IBANs and company wallets. The selected tab is available through
  `?tab=`.

### v2.105
**Added**

- **My accounts**: the portal now has a single `/accounts` page for the
  account's QR and alias, local receiving destinations, USD Banking accounts,
  EUR virtual IBANs and company wallets, and crypto deposit wallets. Each
  section supports the existing QR, copy and share actions and shows an
  honest empty or pending state.

**Changed**

- The portal label **My wallets** is now **Wallets**. Wallet IDs, addresses,
  assets and receive-only behavior are unchanged.
- MX/CLABE and BO/BOB deposit destinations are provisioned only after the
  account's KYC/KYB verification is approved. Existing API routes and response
  shapes are unchanged.

### v2.104
**Changed**

- **Card issuance issuer data**: `POST /v1/cards` now validates person
  `occupation` catalog codes, `place_of_work` and non-negative `salary_usd`;
  company `kind_of_business` catalog codes; and designated-person
  `occupation`, `place_of_work`, `salary_usd` plus explicit `pep`.
  Account-holder PEP is derived from AML screening, company contact/legal
  representation and document URLs can be completed from KYB, and the
  occupation/business-activity catalogs support `?q=` search.

**Errors**

- Added `422 issuer_data_incomplete`, `422 screening_required` and
  `422 cardholder_name_too_long` coverage. The last error applies when a
  person's printed first and last names exceed 22 combined characters.
### v2.103

**Changed**

- **Self-service verification security**: new KYC/KYB onboarding-link requests require a confirmed TOTP or a registered passkey. Existing open links are re-served before the gate, and API-key automation remains exempt. An enrolled TOTP also forces the normal login OTP flow even when the organization has not enabled OTP for `login`.

**Errors**

- Added `403 verification_requires_2fa` with the enrollment steps for TOTP or passkeys.
### v2.102

**Changed**

- **Chile CLP bank transfers** may now be dispatched in short grouped windows
  of approximately five minutes. The `POST /v1/payouts` response remains
  `202` with `status: "processing"`, and each payout keeps its own
  `payout_status_changed` webhook and final status.

## v2.101 · 8 versions - September 17, 2026

### v2.101

**Changed**

- **Client statement breaking change**: `GET /v1/reports/statement` no longer returns the raw ledger `movements`, per-asset `assets[].movements`, or `summary.counts.movements`. Client PDF/XLSX downloads no longer include the Movements section or sheet. Reconcile with product sections and `balance_after`; org admins retain the full statement and `GET /v1/movements` remains the deep-audit path. Charges now include their `asset`, `period.timezone` reports the organization IANA timezone, and XLSX sheet names follow `lang`.

### v2.100

**Added**

- BOB deposit accounts are available through `BO/BOB/bank_transfer`.

**Changed**

- Person accounts receive one receiving destination per corridor. Company accounts can create additional destinations with a distinct `idempotency_key`; replaying the same key is idempotent.
- Deposit-account provisioning starts only after the account's KYC/KYB verification is approved. Receiving-account display fields are optional and are not inferred; AR/ARS bank transfers use the caller-chosen `bank_alias`, and receiving-account routing remains separate from payout routing.

### v2.99

**Changed**

- Account transaction-review uploads now accept an optional closed
  `category` query parameter and can receive additional evidence after a
  previous `request-info` while the review remains `in_review`. Each upload
  is visible in the review and resets the first maker-checker approval;
  unknown categories return `400 invalid_category`. Request-info emails link
  directly to `/reviews/{reviewID}` when a portal base is available.

### v2.98

**Added**
- EUR company wallets for verified businesses: durable reservation, account and org-admin reads, live wallet balance and dated operations.
- Core company-wallet reservation/status/wallet/statement routes and the Europe `EU`/`EUR`/`sepa` OTC catalog.

**Changed**
- Banking EUR virtual-IBAN balance now returns `received_total`, not a fabricated per-IBAN `available`; companies may create additional virtual IBANs while people remain capped per purpose.
- Organization expenses accept EUR and treasury exposes the operational EUR wallet source.

**Errors**
- Added `wallet_not_ready`, `wallet_reservation_failed`, `wallet_reservation_status_failed`, `wallet_read_failed`, `wallet_statement_failed` and `virtual_iban_limit_reached` coverage.

### v2.97

**Changed**

- **Metal settlement safeguards**: XPT/PLATINUM execution references now use
  a second independent public reference when available. A divergence above
  2% marks the quote as not eligible for settlement; if the secondary
  reference is unavailable, the existing reference freshness guard remains in
  force. Existing API paths and response shapes are unchanged.
- **More truthful rate freshness**: reference-backed rate timestamps now reflect the
  source payload, and payloads older than the seven-day default tolerance are
  rejected before publication.
- **Card metal defaults**: the default SILVER cushion and degraded haircut
  are 3%; BTC remains 5%, GOLD 2% and PLATINUM 2%. Organization overrides
  remain supported.

### v2.96

**Changed**

- **SEPA Instant simplified to one Europe corridor**: `sepa` now uses the
  single `EU`/`EUR` routing row. The beneficiary's actual country is read from
  the IBAN; GB IBANs fail fast with HTTP 400 before dispatch. Configure the
  payout pricing row with `country: "EU"`.

### v2.95

**Added**

- **Silver and platinum ledger assets**: accounts now support `SILVER` and `PLATINUM` as six-decimal fine-metal gram balances, alongside USDT, USDC, BTC and GOLD. Existing swap, settlement, card-spending, checkout, statement and analytics surfaces expose the expanded vocabulary. `asset_prices` reports XAG/XPT per troy ounce and SILVER/PLATINUM per gram. No new endpoint or on-chain metal rail is introduced.

### v2.94

**Changed**

- **Venezuela C2P collections**: `VE/VES/c2p` is available through the
  existing collect endpoints. The payer supplies the bank-generated
  `claveDinamica` in `otp`; do not call `/v1/payins/collect/otp` for C2P.
  Request and response shapes remain unchanged. `debito_inmediato` remains
  unavailable.

### v2.93

**Changed**

- **Digital-only card issuance during a temporary physical cutoff**:
  `POST /v1/cards` now returns `400 physical_temporarily_unavailable` for new
  requests with `physical: true`. Physical cards already issued continue to
  operate. For person accounts, `409 card_limit_reached` now means the
  account already has one live card or one open card application.

## v2.92 · 4 versions - September 16, 2026

### v2.92

**Changed**

- **SEPA Instant beneficiary and description validation**: SEPA descriptions are
  folded to the provider charset, rejected with `400 invalid_payload` when
  unsupported characters remain, and capped at 140 runes on the wire.
  Beneficiary names apply the documented European fold map, and individual
  beneficiaries require both a first and last name; mononyms are not payable
  in V1.

### v2.91

**Added**

- **SEPA Instant payouts in EUR**: the `sepa` method is now available through
  the live payout catalog for 35 countries (AT, BE, BG, HR, CY, CZ, DK, EE,
  FI, FR, DE, GR, HU, IE, IT, LV, LT, LU, MT, NL, PL, PT, RO, SK, SI, ES,
  SE, IS, LI, NO, CH, MC, SM, AD and VA). Requests require a valid SEPA IBAN
  and `beneficiary_type`; BIC is optional. Great Britain is excluded from V1.
  The method is EUR-only and uses the existing `payout_status_changed`
  webhook.

### v2.90

**Changed**

- **Card checkout minimum lifetime**: card materialization now accepts checkout
  links with at least 5 minutes remaining. Links with less time return
  `422 checkout_expiring_soon` with instructions to request a new link, instead
  of failing later with a generic card-session validation error.

### v2.89

**Changed**

- **Executable payout quote source**: each country in `GET /v1/rates` now
  includes `rate_source` with `rate`. `lot` means the payout-side quote is
  backed by the oldest open FIFO lot; `spot` means it uses spot. `payin_rate`
  remains spot-based, and the optional amount-specific `lot_quote` is
  unchanged and indicative.

## v2.88 · 3 versions - September 15, 2026

### v2.88

**Added**

- **Organization announcements**: account webhook subscriptions can receive
  the new account-scoped `admin_announcement` event with the plain-text
  localized payload `{broadcast_id, subject, body}`.

### v2.87

**Added**

- **FIFO rate provenance**: payout responses can expose `rate_source`, and
  `GET /v1/rates?currency=&amount=` can return an indicative `lot_quote`
  showing whether the quote uses lot inventory, spot or a blend.

### v2.86

**Fixed**

- **3DS authentication failures return `failed_attempt`**: when the bank
  rejects authentication, the session answers `failed_attempt` with
  `failure_code: authentication_failed` (previously: generic 500). The
  hosted page shows the friendly message with attempts left.

## v2.85 · 5 versions - September 14, 2026

### v2.85

**Changed**

- **Hosted card failure classification**: card payment pages now expose the
  stable `failure_code` enum (`declined`, `authentication_failed`,
  `provider_unavailable`, `invalid_data`, `card_unavailable`, `expired`,
  `needs_review`, `unknown`) and translate it for payers in EN/ES/ZH.
  The legacy `failure_reason` remains compatible; ambiguous
  `needs_review` results must not be retried with a new payment.

### v2.84

**Added**

- **Payout and payin list filters**: payout lists now accept `method` and
  `search`; payin lists now accept `method`, `kind`, `refund_status`, and
  `search`.

### v2.83

**Changed**

- **Public status page lifecycle filtering**: corridors disabled by your
  operator's administrative controls no longer appear in status rows or
  incident history, and no longer affect the overall state. Enabled corridors
  that are down remain visible.
- **KYC/KYB severe signals now route to human review**: the automatic decision engine no longer emits `rejected` for severe AML sanctions (including KYB parties), prohibited jurisdictions or explicit document-fraud/provider-rejection signals. It preserves the original codes in `auto_decision_reasons`; a provider-closed `rejected` decision remains authoritative.
- **Self-verification status detail**: `GET /v1/me/verification` now exposes optional `pending_documents`, `changes_requested_comments`, `documents_received` and `documents_gate` fields inside `submission`.

### v2.82

**Breaking**

- **Approved identity required for account-authenticated payin creation**:
  person accounts must have approved KYC and company accounts approved KYB
  before creating a payin or using account-level collection. `POST
  /v1/payins` (QR, card, checkout, bank_transfer and fintoc), collect
  OTP/collect, dedicated deposit-account creation, stored-card charges and
  subscriptions now return `403 verification_required` until approval.
  Existing public payment links, passive deposits already received, org-admin
  operational assignment and system-created deposit instruments remain
  available.

**Changed**

- Virtual IBAN account requests now document the optional document and incorporation overrides (snake_case and camelCase), KYC/KYB autofill, and the `registrant_incomplete` (422) response.

### v2.81

**Changed**

- **Card payin settlement timing**: `payin_card` settlement now accepts `0` or
  multiples of `24` hours. Positive values represent US business days in the
  organization’s timezone, excluding federal holidays. For example, `48`
  schedules two business days later; `27` is rejected with `400
  invalid_settlement_hours`. Existing `settle_at` values and legacy
  non-multiple configurations keep their calendar-hour behavior. This rule is
  provider-agnostic.

## v2.80 · 3 versions - September 13, 2026

### v2.80
**Added**

- **Expired checkout-link matching reason**: payins received against an
  expired checkout link remain visible as `unassigned` with
  `match_reason=checkout_link_expired`; the payment mirror is closed instead
  of remaining in a retrying error state.

### v2.79
**Changed**

- **Member security events**: account-scoped webhook deliveries redact
  `ip` and `user_agent`; organization-wide administrative views retain
  forensic `user_agent` and actor provenance fields.
- **Webhook signature V2 documentation**: the webhook guide now documents
  `X-Webhook-Signature-V2`, which signs
  `timestamp.event_type.event_id.raw_body` with HMAC-SHA256 alongside the
  legacy V1 `timestamp.raw_body` signature. V1 remains valid and continues
  to be sent.

### v2.78

**Changed**

- **Pre-debit screening failures are explicit**: a payout that fails during
  beneficiary screening before the debit path can finish as `failed` with
  `predebit_failure: true` and `funds_debited: false`. Its response and
  `payout_status_changed` payload omit `receipt_url`; this is distinct from a
  post-debit failure whose exact debit is refunded.
- **Payout status revisions remain durable**: the existing payout can emit
  `compliance_dispatch_pending`, `compliance_dispatching` and
  `core_unreachable` revisions while `pending`, with
  `funds_debited: true`. Keep the original idempotency key and deduplicate
  each webhook delivery by its event ID.
- **Receipt availability is explicit for pre-debit payouts**:
  `GET /v1/payouts/{payoutID}/receipt` returns `409 receipt_not_available`
  while technical screening is pending or after a pre-debit screening failure;
  no financial receipt exists in those states.
- **Card payin confirmations complete normally again**: terminal
  `payin_charge_status_changed` notifications now close the associated card
  payin correctly, so confirmed card payments can proceed through the normal
  credit flow.
- **Expired announced payins emit `payin_expired` reliably**: expiry processing
  now handles announcements that do not yet have an account association,
  allowing integrations to close unpaid collections without polling.

## v2.77 · 3 versions - September 12, 2026

### v2.77

**Changed**

- **Payout compliance transitions are durable and explicit**: after technical
  screening returns `process`, the same payout can remain `pending` with
  `compliance_dispatch_pending`, `compliance_dispatching` or `core_unreachable`
  while `funds_debited: true`. Before screening passes, `funds_debited` remains
  `false`; keep the original idempotency key and wait for
  `payout_status_changed` instead of creating a second payout.

### v2.76

**Changed**

- **Payout technical screening queue**: when beneficiary screening is
  temporarily unavailable but the queue is available, `POST /v1/payouts`
  returns `202` with `status: pending`, `status_code: compliance_pending`,
  `compliance_pending: true` and `funds_debited: false`. No hold, ledger entry,
  core dispatch or `receipt_url` is created while it waits. Replaying the same
  idempotency key returns the same payout. `process` continues normally, a
  valid `hold` enters the firewall, and `rejected` ends the queued payout as
  `failed` without a debit.

### v2.75

**Changed**

- **Payout status webhooks** now include the optional `status_message`
  alongside `status` and `status_code`. The value is normalized and scrubbed,
  may be empty when no additional detail is available, and never exposes an
  upstream provider identity.

## v2.74 · 1 version - September 11, 2026

### v2.74

**Changed**

- **Collect and hosted checkout compliance holds** now happen before the
  payer charge. Approval releases the review only; retry the same collect
  request with the same idempotency context. Ambiguous timeout/5xx results
  remain pending for webhook reconciliation and are never resent automatically.
  Added the `checkout_not_pending` conflict and documented separate
  document-only payer screening (`document_value`/`idNumber`, not `name`).
- **Transactional screening now distinguishes recognized AML categories from
  fuzzy candidates**: a recognized category remains actionable with either
  `target=true` or `target=false`. When `target=false` and the AML category is
  unrecognized, the result is non-actionable and does not create a false hold
  or error. Legacy responses without `target`, as well as incomplete or
  malformed responses, remain fail-closed.

## v2.73 · 1 version - September 10, 2026

### v2.73

**Added**

- **EUR virtual IBANs**: account clients can request a durable
  `funding_usdt` or `banking_eur` virtual IBAN with idempotency, manual
  approval, status polling, date-filtered listing and ownership checks.
  Terminal inbound events now enter the purpose-specific financial path.
- **Returns and recalls**: `returned`, `recalled` and `reversed` events are
  reconciled idempotently. Funding chargebacks/refunds and Banking EUR reverse
  entries are append-only; a later completion cannot resurrect a returned
  operation.

## v2.72 · 1 version - September 9, 2026

### v2.72

- **Recovery contract**: added the durable core idempotency status route and
  the org-ops reconciliation path for ambiguous deposit-account claims.
  Platform recovery is fail-closed with
  `deposit_account_not_recoverable`, `idempotency_conflict`, and a recovery
  lease fence. Platform-admin adoption is a separate last-resort action, not
  an idempotent replay; use reconciliation for a verified core-fence replay.

**Changed**

- **Multiple company CLABEs**: company accounts can create multiple
  `MX`/`MXN`/`bank_transfer` deposit destinations. Each destination
  stays bound to the same account and credits by destination

  instrument. Company creation requires an idempotency key: a new key
  returns `201`, a completed replay returns `200` with

instrument. Company creation is idempotent: a new key returns
  `201`, a completed replay returns `200` with
  `idempotency_hit: true`, and an in-flight replay can return
  `409 idempotency_conflict`. Person accounts and legacy corridors
  keep the one-per-corridor rule; deposit-account listing is now
  paginated.

**BOB virtual deposit accounts**: the payin catalog now documents the
  `BO/BOB/bank_transfer` dedicated receiving-account flow, including account
  creation/listing, polling-based reconciliation, `payin_credited`, errors and
  the provider-agnostic BOB payout contract.

## v2.71 · 3 versions - September 6, 2026

### v2.71

**Changed**

- **Fraud and identity bureau coverage is explicit**: a report can be ready
  with `THIN_FILE` when no bureau evidence is available, including the
  explicit no-source case. The PDF now declares source freshness (`live` or
  `unavailable`) and record counts. Transport, authentication, storage,
  invalid-contract and non-empty `sources_failed` failures remain fail-closed
  and follow the existing recovery/refund path.

### v2.70

**Added**

- **Final banking recovery semantics**: documented `400 idempotency_key_mismatch`, non-terminal provider `401`/`403`, `ProviderID` ownership checks, provider-free completed replays, stable recovery locks, and the non-forwarded public/platform body key.

- **Fraud and identity reports**: `POST/GET /v1/qscore/fraud/reports`, authenticated detail and PDF downloads, the four closed purposes, idempotent charging with automatic refund on generation failure, signed `risk_fraud_score_ready` webhook, best-effort email and public authenticity verification at `/verify/qscore-fraud/{code}`.
- **Qscore Index**: public and authenticated quarterly snapshots at `/v1/qscore/index` and `/v1/qscore/index/account`, with country/industry filters and anonymous buckets of at least five subjects.

### v2.69

**Added**

- **Your `idempotency_key` comes back in the webhooks**. The account
  webhooks of money operations you created with an idempotency key now
  carry it back as `idempotency_key` in the payload — reconcile the
  notification against your own reference without an extra GET. Covered
  events: `payout_status_changed`, `payin_credited`,
  `payin_settlement_scheduled`, `payin_expired`, `payin_refunded`,
  `crypto_withdrawal_status_changed` and `wallet_send_status_changed`. The
  field is optional: it is omitted when the operation was created without
  a key, and platform-internal keys are never exposed.
  `transfer_received` does not carry it. The payin resource also returns
  it on `GET /v1/payins/{id}`. See
  [webhooks](https://docs.cbpayapp.com/en/webhooks#your-idempotency-key-comes-back-in-the-payload)
  and [idempotency](https://docs.cbpayapp.com/en/concepts/idempotency).

## v2.68 - September 4, 2026

### v2.68

**Breaking**

- **Venezuela pull collection (`c2p` / `debito_inmediato`) is no longer
  available**. Creating a pull collection on the VE/VES corridor now
  responds that the corridor is not supported, and the checkout quote no
  longer lists any `collect: true` option. The collect endpoints stay in
  the API marked as deprecated. Outgoing payments to Venezuela
  (`pago_movil`, `bank_transfer`) are unchanged — and `pago_movil` still
  requires `beneficiary.name` (unchanged since v2.66). See
  [payins](https://docs.cbpayapp.com/en/guides/payins) and [checkout](https://docs.cbpayapp.com/en/guides/checkout).

## v2.67 · 2 releases - September 3, 2026

### v2.67

**Fixed**

- **Checkout and POS charges paid by card now follow the card settlement
  delay**. When your `payin_card` fee configures `settlement_hours` above
  zero, a hosted checkout link or POS charge paid **by card** now behaves
  exactly like a direct card payin: it confirms as `credited` and closes as
  paid right away, but the **balance** lands at `settle_at`
  (`settlement_pending: true` until then, releasable early by your org
  admin). Previously those charges were billed the card fee but credited
  immediately. Charges paid over QR, crypto, the CBPay app or fintoc still
  credit immediately. No API or webhook shape changed. See
  [fees — card payin settlement delay](https://docs.cbpayapp.com/en/concepts/fees#card-payin-settlement-delay).

### v2.66

**Changed**

- **Venezuela `pago_movil` payouts now require `beneficiary.name`**. The rail
  requires the beneficiary's given name + first family name (as on the ID) —
  a single token is rejected. The [payouts guide](https://docs.cbpayapp.com/en/guides/payouts-overview) and the
  API reference examples now list `name` first among the required fields.
  Venezuela `bank_transfer` already documented `name`; no change there.

## v2.65 - September 2, 2026

### v2.65

**Fixed**

- **Venezuela payouts: the rail's failure reason (`ERR-XXX`) now reaches the
  `GET` even when the payout was already born `failed`**. When a VE
  `pago_movil` / `bank_transfer` payout is marked `failed` synchronously at
  creation and the rail later reports the reason via webhook, the platform
  persists it: the payout `GET` shows `status_code` / `status_message` with
  the rail's real `ERR-XXX` code (previously the webhook was dropped because
  the payout was already `failed`). This is a metadata-only enrichment: no
  second refund and no status change.

## v2.64 - August 21, 2026

### v2.64

**Added**

- **Signature proofs — message signing with wallets (EIP-191 / TIP-191).** Prove control of a wallet with a cryptographic signature over a structured anti-phishing envelope (domain, purpose, account, nonce and a 10-minute validity window — never a free-form message). Two flows: server-side signing of a **segregated wallet** with `POST /v1/segregated-wallets/{walletID}/signatures` (OTP-gated for member sessions), and **wallet linking** of an external wallet (MetaMask, TronLink) by signed challenge with `POST /v1/wallet-links/challenges` + `POST /v1/wallet-links/verify`. Guide: [Signature proofs](https://docs.cbpayapp.com/en/guides/signature-proofs).
- **Proof management.** `GET /v1/signature-proofs` (paginated, `from`/`to`/`status`/`purpose` filters), `GET /v1/signature-proofs/{proofID}` and `POST /v1/signature-proofs/{proofID}/revoke`. Linked wallets are listed with `GET /v1/wallet-links` and revoked with `DELETE /v1/wallet-links/{linkID}`.
- **Public verification.** Every proof carries a `proof_code` and a `verify_url`; anyone can verify it without authentication at `GET /v1/public/signature-proofs/{code}` — status, validity window, chain, address and (when signed) the signature and message hash.
- **Webhooks `wallet_signature_created` and `wallet_linked`.** Emitted when a proof is created and when an external wallet is linked. Reference: [Webhooks](https://docs.cbpayapp.com/en/webhooks).
- **Security email on every server-side signature.** The account holder receives a branded email with the wallet, chain, purpose and timestamp of each signature.

## v2.63 - August 20, 2026

### v2.63

**Fixed**

- **The `verifications_unavailable` error no longer claims a fee was refunded.** A 503 from identity verification does not imply any refund: the verification documents endpoint never charges a fee and self-onboarding carries no fee. The copy now only asks you to retry later. Reference: [Errors](https://docs.cbpayapp.com/en/errors) and the [KYC guide](https://docs.cbpayapp.com/en/guides/kyc).

## v2.62 - August 19, 2026

### v2.62

**Changed**

- **Billing state/region is now required on the hosted card payment page when the billing country requires it.** Countries whose ISO 3166-2 subdivisions are mandatory to capture a card charge (e.g. the United States, Canada, Brazil) now show the payer a required **State / Region** field fed by the subdivision catalog; the value travels as `administrative_area` of the billing address. In countries without mandatory subdivisions the field stays optional. Guide: [Card payments](https://docs.cbpayapp.com/en/guides/payins).
- **Stored-card (MIT) charges validate the billing address before the charge is dispatched.** A card saved with a complete billing address keeps working unchanged. If the stored card has no usable billing address on file, the charge is rejected with `422 core_rejected` and a message asking the payer to save the card again with `save_card: true` — no money moves. Guide: [Stored cards & subscriptions](https://docs.cbpayapp.com/en/guides/stored-cards-subscriptions).

**Fixed**

- **Authorized-but-never-captured card transactions caused by a missing billing state/region can no longer occur.** The billing address is validated up front — on the hosted page for the payer, and before dispatch for stored-card charges — and subdivision names are normalized to the ISO 3166-2 code the rail expects (e.g. "California" → `CA`).

## v2.61 - August 17, 2026

### v2.61

**Added**

- **Account locale `en` / `es` / `zh`.** `GET /v1/me` now returns `locale`. `PATCH /v1/me` with `{ "locale": "en" | "es" | "zh" }` persists it; an empty string stores English; any other non-empty value returns `400 invalid_locale` (`"locale must be en, es or zh"`). New accounts pick locale at birth (body, then `Accept-Language`, then the org `default_locale`, then English). Guide: [Locale and language](https://docs.cbpayapp.com/en/guides/locale).

**Changed**

- **Human surfaces default to English.** Hosted pages (checkout, public tracker, receipts, status, Qscore seal, verification report), PDF receipts/statements and CSV **headers** resolve `en` unless a valid `?lang=` / `?locale=`, the account profile, the org default or `Accept-Language` says otherwise. Invalid query locale is ignored (never `400`). API JSON bodies and webhooks stay in English.
- **Payer cookie `cbpay_pay_locale`** (30 days, `Secure`, `SameSite=Lax`) on public pages; it does not translate JSON.
- **Existing accounts keep Spanish.** A one-shot deploy step stamps `locale=es` on accounts that had no locale so live Hispanic clients do not flip to English. New accounts still default to English.

## v2.60 - August 12, 2026

### v2.60

**Changed**

- **US ACH, wire and SWIFT return `bank_reference` immediately.** The create response stays `processing` and already carries the CBF reference the beneficiary (and you) can match with the bank. The payout completes when the bank confirms — listen to `payout_status_changed`. Other corridors still leave `bank_reference` empty until the rail reports it.

## v2.59 - August 11, 2026

### v2.59

**Changed**

- **USD bank-rail payouts: the beneficiary may live in any country**
  ([payouts guide](https://docs.cbpayapp.com/en/guides/payouts-overview)): for `ach`, `wire` and `swift`
  transfers the beneficiary's `country_code` is no longer fixed to `US` —
  for example, an ACH to a US bank account for someone living in Germany.
  The receiving bank stays in the US for `ach`/`wire`
  (`bank_country: "US"` — domestic rails do not pay banks abroad); for
  `swift` the bank may be in any country. `state` is required only when
  the beneficiary lives in the US. Annex-B jurisdictions (CU/IR/KP/SY)
  stay blocked for both the beneficiary and the bank country.
- **Supporting document required on every USD bank-rail transfer**: USD
  payouts via `ach`, `wire` and `swift` always require a supporting
  document (invoice/receipt) uploaded first via
  `POST /v1/payouts/documents`, regardless of the beneficiary's country —
  previously the requirement depended on the country. A missing document
  returns `400 supporting_document_required`.

## v2.58 · 3 releases - August 10, 2026

### v2.58

**Changed**

- **Card payins with a settlement delay confirm as `credited` right away**
  ([fees](https://docs.cbpayapp.com/en/concepts/fees#card-payin-settlement-delay)): with
  `settlement_hours > 0`, a paid card payin now flips to `status: credited`
  **at payment time** — the `payin_credited` webhook fires immediately and a
  card-paid checkout link closes as paid. What waits is only the **balance**:
  it lands in your ledger at `settle_at` (the settlement worker runs every
  minute) or earlier if your org admin releases it manually. Previously the
  payin stayed `pending` and `payin_credited` only fired at settlement.
- **New payin fields**: while the balance is scheduled, the create/GET/list
  responses carry `settle_at` (RFC 3339) and `settlement_pending: true`;
  once the balance lands they carry `settled_at` instead.
- **`payin_settlement_scheduled` payload**: the webhook now reports
  `status: "credited"` (was `pending`), matching the immediate
  confirmation.

**Added**

- **New error `settlement_pending`** (`422`): refunding a card payin whose
  balance is still scheduled for settlement is declined until the funds are
  released (at `settle_at`, or earlier by an org-admin release). Details in
  [refunds](https://docs.cbpayapp.com/en/guides/refunds).

### v2.57

**Added**

- **New webhook event `payin_settlement_scheduled`**: when your organization
  has a settlement delay configured for card payins (`settlement_hours > 0`),
  a paid card payin stays `pending` with a future `settle_at` until the
  settlement worker releases the funds. From today, the moment the payment is
  confirmed you receive `payin_settlement_scheduled` exactly once
  (idempotent — a retry never re-emits it) with the full quote: `usdt_gross`,
  `fee`, `usdt_net` (the amount that will be credited at maturity),
  `settle_at` and `receipt_url`. Previously the only signal was the payin
  sitting in `pending` with no confirmation. At maturity the worker credits
  the balance and emits `payin_credited` as usual. Subscribe with
  `event_type: "payin_settlement_scheduled"` like any account event.

### v2.56

**Changed**

- **Neutral balance summary on banking balances**: `GET
  /v1/banking/accounts/{bankAccountID}/balance` and `GET
  /v1/banking/third-parties/{thirdPartyID}/accounts/{bankAccountID}/balance`
  now return three optional top-level fields next to the (unchanged)
  `balance` object: `available` and `held` as flat decimal strings (e.g.
  `"1250.00"`, `"0.00"`) and `currency` (ISO 4217, e.g. `"USD"`). They are
  the recommended way to read the amount — previously the amount only
  existed nested inside the rail-native `balance` object, whose shape
  varies per rail. The `balance` object keeps the full account detail
  (display name, requisites to receive money).

## v2.55 · 6 releases - August 9, 2026

### v2.55

**Added**

- **Configurable card payin settlement** ([fees](https://docs.cbpayapp.com/en/concepts/fees#card-payin-settlement-delay)):
  the `payin_card` fee configuration now accepts `settlement_hours`
  (integer ≥ 0, default `0` = immediate credit, exactly as before). With a
  delay configured, an approved card charge leaves the payin `pending` with
  a new `settle_at` timestamp (RFC 3339) in the create, detail and list
  responses — the balance credit, the `payin_credited` webhook, the
  checkout link closing and the auto-conversion all happen at `settle_at`
  (a worker settles due payins every minute). A payin whose deadline
  already passed when it gets approved or assigned credits immediately.
  Sending `settlement_hours` for any other service (or a negative value)
  answers `400 invalid_settlement_hours`.
- **Banking rail fees** ([fees](https://docs.cbpayapp.com/en/concepts/fees#banking-rail-fees)): five
  new transactional fee services — `banking_deposit`,
  `banking_transfer_ach`, `banking_transfer_swift`, `banking_transfer_wire`
  and `banking_transfer_sepa` — percent + fixed, charged in the operation
  currency (`BANK_USD` / `BANK_EUR`). Deposits are charged when credited
  (capped at the deposit amount, so a small deposit never goes negative);
  outbound transfers are charged at dispatch with a fail-closed
  `balance >= amount + fee` check and the fee is refunded if the transfer
  is definitively rejected. A rail with no specific configuration falls
  back to the legacy `banking_operation` service; a rail configured at 0% +
  0 fixed is explicitly free and never falls back.

### v2.54

**Changed**

- **Date filters now use your organization's timezone**: every `from`/`to`
  date filter (`YYYY-MM-DD`) on platform listings (payouts, payins, crypto
  withdrawals, banking transfers, expenses, statement, analytics, revenue)
  now interprets the day in your organization's timezone instead of UTC.
  `from` is midnight of that day in your zone (inclusive) and `to` is
  midnight of the next day in your zone (exclusive). The timezone is an
  organization setting (`timezone`, IANA name) managed by the platform —
  the default is `America/New_York` — and the current value is exposed in
  `GET /v1/branding` as `timezone`. Daily buckets of analytics and revenue
  also group by your organization's civil day. No request shape changed:
  only the calendar day a `YYYY-MM-DD` filter covers.

### v2.53

**Added**

- **Verifiable public Qscore seal** ([seal guide](https://docs.cbpayapp.com/en/guides/qscore-seal)):
  company accounts with band A or B and a fresh evaluation (no older than 90
  days) can activate a public, verifiable seal — `POST /v1/qscore/my-seal`
  (idempotent by design: a replay answers 200 with the current seal), check it
  with `GET /v1/qscore/my-seal`, then share the public page or embed the live
  SVG badge (`badge_url`). The page and the badge re-evaluate eligibility on
  every view: if the score drops below band B or the evaluation ages past 90
  days, the seal switches to "not current" — it never reveals the reason or
  the numeric score (anti-oracle). The holder can revoke at any time with
  `DELETE /v1/qscore/my-seal`; revocation is permanent for that seal and a new
  one can be activated right away. New public endpoints: `GET
  /platform/verify/qscore/seal/{code}` (JSON, or a branded HTML page for
  browsers) and `GET /platform/verify/qscore/seal/{code}/badge.svg`
  (embeddable live badge). New error codes: `seal_companies_only`,
  `seal_not_eligible` and `no_active_seal`. No new webhooks.

### v2.52

**Added**

- **Qscore consent links (holder authorization)** ([consent links guide](https://docs.cbpayapp.com/en/guides/qscore-consents)):
  ask a subject to authorize read access to their banking data with a shareable
  link — `POST /v1/qscore/consents` (idempotent, optionally emailed to the
  holder with your branding), then track with `GET /v1/qscore/consents` and
  `GET /v1/qscore/consents/{id}`, or cancel with `POST
  /v1/qscore/consents/{id}/revoke`. The holder decides on a public page (no
  login): they connect their bank through the secure widget and the verified
  holder identity must match the subject's document exactly (an account under
  a different document never grants consent). Once granted, CBPay derives
  positive banking facts (accounts, balances, 90-day income/expense activity)
  into the subject's credit file — Qscore reports re-derive them on every
  generation so the data stays fresh. New webhooks: `risk_consent_granted`
  and `risk_consent_revoked`. New error codes: `purpose_required`,
  `invalid_purpose`, `invalid_doc_id`, `invalid_subject_type`,
  `invalid_email`, `already_decided`, `link_inactive` and `holder_mismatch`.

### v2.51

**Added**

- **Qscore batch scoring (portfolio scoring)** ([Batch scoring guide](https://docs.cbpayapp.com/en/guides/qscore-batch)):
  upload a batch of subjects with `POST /v1/qscore/batches` — a JSON array or a
  CSV string, up to 5,000 subjects per batch — and the platform issues one full
  Qscore report per subject asynchronously. Rows are validated upfront (invalid
  document ids, unsupported subject types and in-batch duplicates are reported
  in `rejected_items` and never processed); each item is billed the standalone
  report fee when processed and automatically refunded if it fails terminally.
  When the batch finishes you receive one `risk_batch_completed` webhook and one
  email with the counters — the individual reports do not emit their own webhook
  or email. Read the per-item results with `GET
  /v1/qscore/batches/{batchID}/items` or download them with `GET
  /v1/qscore/batches/{batchID}/results.csv`. New error codes: `no_valid_items`
  and `too_many_items`.

### v2.50

**Added**

- Qscore company reports may now include a `peer_benchmark` block: the score's position within its industry segment (same country, same ISIC industry). It reports the segment code and label (`segment_code`/`segment_label`), the number of comparable companies (`peers`), the `percentile` (share of peers with a lower score) and the segment's `median_score`. The block is published only when at least 5 comparable companies exist, and only for company reports.

## v2.49 · 9 releases - August 8, 2026

### v2.49

**Added**

- **Qscore — your own credit report, free** ([Qscore guide](https://docs.cbpayapp.com/en/guides/qscore)):
  the holder of a verified account can now pull THEIR OWN Qscore credit
  report — the ARCO / data-protection right of access — with `POST
  /v1/qscore/my-report` (optionally `{"lang":"es"|"en"|"zh"}`), read the
  latest one with `GET /v1/qscore/my-report` and download the branded PDF
  with `GET /v1/qscore/my-report/pdf`. Unlike a purchased report, the self
  report is **free** (no fee), the subject identity comes from the verified
  `tax_id` of the account (the request never accepts a `doc_id` — pulling a
  third party's report through these endpoints is impossible by design), one
  NEW report can be generated every 30 days (within the window the existing
  one is returned with `idempotency_hit: true`), and self reports are
  excluded from the subject's query count, so checking your own report never
  penalizes your score. The `risk_report_ready` webhook of a self report
  carries `purpose: "self_access"`. The commercial endpoint `POST
  /v1/qscore/reports` now rejects `purpose: "self_access"` with `400
  invalid_purpose`. New error codes: `kyc_required`, `no_tax_id`,
  `invalid_tax_id` ([errors](https://docs.cbpayapp.com/en/errors)).

### v2.48

**Changed**

- **Banking and card applications can now be held for review** ([banking guide](https://docs.cbpayapp.com/en/guides/banking), [cards guide](https://docs.cbpayapp.com/en/guides/cards), [transaction reviews](https://docs.cbpayapp.com/en/guides/transaction-reviews)): if your organization enabled application review, `POST /v1/banking/customer`, `POST /v1/banking/third-parties` and `POST /v1/cards` can answer **`202 Accepted`** with `{"status":"in_review","kind":"...","review_id":"..."}` instead of creating the resource right away — nothing is sent for processing until compliance approves the review. The opening/issuance fee is charged when the application is held and **refunded automatically** if it is rejected. A retry with the same `idempotency_key` returns the same review (`idempotency_hit: true`) and never double-charges. Track the outcome with the `txn_review_status_changed` webhook or in [Transaction reviews](https://docs.cbpayapp.com/en/guides/transaction-reviews) (kinds `banking_application` / `card_application`).

### v2.47

**Added**

- **Qscore — continuous subject monitoring** ([Qscore guide](https://docs.cbpayapp.com/en/guides/qscore)):
  once you own a `ready` report for a subject, subscribe with `PUT
  /v1/qscore/subjects/{docID}/monitoring` and the platform re-evaluates the
  subject every ~5 minutes, emitting the new webhook
  `risk_monitoring_alert` when the score drops below your
  `monitor_since_score` threshold (`score_drop_below`), when new bureau
  records appear (`new_records`) or when records are removed
  (`records_removed`) — with `only_material: true` only the material
  triggers fire. Manage subscriptions with `GET
  /v1/qscore/subjects/{docID}/monitoring`, `GET /v1/qscore/monitoring`
  (every monitored subject of the account) and `DELETE
  /v1/qscore/subjects/{docID}/monitoring` (deactivates with `active:
  false` — the history is never deleted). Monitoring is free but requires
  a purchased report for the subject: without one the API answers `403
  report_required`, the same response a non-existent subject gets (by
  design, so subject existence cannot be probed). New error code:
  `report_required` ([errors](https://docs.cbpayapp.com/en/errors)).

### v2.46

**Added**

- **Bank reference of a payout, now visible on every surface**
  ([payouts guide](https://docs.cbpayapp.com/en/guides/payouts-overview)): every payout exposes
  `bank_reference` — the transaction id assigned by the destination
  bank/rail — in the responses of `POST /v1/payouts`, `GET /v1/payouts` and
  `GET /v1/payouts/{payoutID}`, in the `payout_status_changed` webhook
  payload, on the PDF receipt, in the payouts CSV export and in the
  statement (JSON and Excel). The field is empty (`""`) while the payout is
  in flight and populated once it is `completed` — it is the reference the
  beneficiary can use to cross-check the payment with their bank.

### v2.45

**Added**

- **Qscore — API-first credit bureau** ([Qscore guide](https://docs.cbpayapp.com/en/guides/qscore)): buy
  credit reports on people and companies (`POST /v1/qscore/reports`), Chile
  first. Each report aggregates negative records, labor and pension background,
  unpaid leaves and official gazette publications into a 0–1000 score with
  bands A–E (`SC` when there is no data), reason codes, a branded PDF and a
  public verification code. `GET /v1/qscore/subjects/{docID}/score` reads the
  current score of a subject you already reported on, `GET
  /v1/qscore/reports/{reportID}/pdf` downloads the PDF, and the ARCO
  rectification flow runs through `POST /v1/qscore/subjects/{docID}/disputes` +
  `GET /v1/qscore/disputes/{disputeID}`. Reports are billed per document type
  (`risk_report_person` / `risk_report_company`) and require the declared
  `purpose` under data protection law. New webhooks: `risk_report_ready` and
  `risk_score_changed`. Requires the `risk` service flag.
- **Public report verification**: `GET /v1/verify/qscore/{code}` validates the
  code printed on a Qscore report and returns the non-sensitive facts (subject
  class, band, issue date) — no PII.
- New error codes: `purpose_required`, `invalid_purpose`, `invalid_doc_id`,
  `invalid_subject_type`, `no_score`, `pdf_not_ready`
  ([errors](https://docs.cbpayapp.com/en/errors)).

### v2.44

**Fixed**

- `payin_received` events are no longer generated for internal bank
  reversals of the operator's treasury account (the reversal of an own
  outbound transfer was never a customer payment).

### v2.43

**Changed**

- **Cities catalog quality pass** ([AML catalogs guide](https://docs.cbpayapp.com/en/guides/aml)): the
  cities served by `GET /v1/aml/catalogs/cities?country=<CC>` were
  regenerated for correctness and coverage. Names keep their local spelling
  (accents, `ñ`, `ü` — "Alhué", "Coyoacán", "São Paulo"), local names
  replace English exonyms ("Ciudad de México", not "Mexico City"), and urban
  divisions are now complete — every comuna of Santiago, the districts of
  Lima, the alcaldías of Mexico City, municipalities across the region.
  Source noise was removed (US census suffixes like "Abanda CDP", residual
  administrative prefixes, duplicate spellings). Same response shape and
  error codes — no integration change.

### v2.42

**Added**

- **Tracking link from the API** ([tracking guide](https://docs.cbpayapp.com/en/guides/tracking)): the new authenticated
  `GET /v1/track-link?kind=<kind>&id=<id>` returns the shareable public tracking link of any
  transaction in your read scope — `{ "track_url", "code" }` — without downloading the receipt
  PDF. It is the building block for a "Share link" button in your UI. The `code` is the same
  deterministic HMAC code printed on every receipt, so the link is always the same for a given
  transaction. Available to the account itself, to org admins and to platform admins; a
  transaction outside your scope answers a uniform `404 not_found`.

### v2.41

**Added**

- **Public tracking link for every transaction** ([tracking guide](https://docs.cbpayapp.com/en/guides/tracking)): every
  receipt (payout, payin, refund, internal transfer, swap, crypto withdrawal or deposit, banking
  operation, card purchase) now carries a shareable public link —
  `https://business.cbpayapp.com/t/{code}`, with the same signed code printed on the receipt —
  that opens a Wise-style tracking page with the live timeline, the receipt PDF download and
  language selection (EN/ES/ZH). The page is `noindex`, never cached, and shows review-type
  states as `processing` (no tipping-off).
- **Public tracking endpoints**: `GET /v1/public/track/{code}?lang=` returns the public JSON
  state of a transaction and `GET /v1/public/track/{code}/receipt.pdf?lang=` regenerates the
  receipt PDF on the fly. Both are unauthenticated, rate-limited per IP and answer a uniform
  `404 not_found` to invalid or tampered codes.
- **Receipts in Chinese**: receipt PDFs and the tracking page now fully support `lang=zh`.

**Changed**

- **Receipt `verify_url`s open the tracker**: the `verify_url` of new receipts and of receipt
  emails now points to the tracking page. The legacy `GET /v1/verify/receipts/{code}` stays live —
  browsers are redirected (302) to the tracker while API clients keep receiving the same JSON
  verdict as before.

## v2.40 · 4 releases - August 7, 2026

### v2.40

**Added**

- **Bank directory lookup** ([payouts guide](https://docs.cbpayapp.com/en/guides/payouts-overview)): the new
  `GET /v1/payouts/bank-directory/lookup` autocompletes the beneficiary
  bank from an embedded public bank directory — pass exactly one of
  `routing_number` (9 digits, US only) or `swift` (8 or 11 characters; an
  `XXX` suffix is normalized to the head office) and it resolves the bank
  name, city, state and address block, so payout and counterparty forms can
  prefill `bank_name` and the optional `bank_*` fields while the sender
  types. A `404 bank_not_found` simply means the code is not in the
  directory: keep the form manual. Static data with `Cache-Control: public,
  max-age=86400`.
- **Postal code lookup** ([AML guide](https://docs.cbpayapp.com/en/guides/aml)): the new
  `GET /v1/aml/catalogs/postal-code?country=US&code=33130` resolves a US
  ZIP code to its `city` and `state`, so address forms can autofill both
  fields while the user types the ZIP. Only US has a dataset today; a `404
  postal_code_not_found` means the ZIP is unknown (or the country has no
  dataset) and the fields stay manual.

**Fixed**

- **Cities catalog quality cleanup**: `GET /v1/aml/catalogs/cities` now
  dedupes cities by their folded form (diacritic-free, case-insensitive),
  unifies the Hawaiian ʻokina, drops two corrupted glued entries, collapses
  internal whitespace, and serves `Content-Type: application/json;
  charset=utf-8`.

### v2.39

**Added**

- **Cities catalog per country** ([AML guide](https://docs.cbpayapp.com/en/guides/aml)): the new
  `GET /v1/aml/catalogs/cities?country=US` returns the cities of one ISO
  3166-1 alpha-2 country grouped by subdivision — `states` keys are the
  same ISO 3166-2 codes as `country_subdivisions` in the main catalog, and
  `country_cities` lists the cities whose region could not be mapped
  (neither field is ever `null`). A country without coverage answers `200`
  with empty lists (fall back to a free-text city field); a malformed code
  gets `400 invalid_country` and an unknown one `404 country_not_found`.
  Static data with `Cache-Control: public, max-age=86400` — one call per
  country, then filter by state on the client.
- **US/USD payins now publish two deposit rails** ([payins
  guide](https://docs.cbpayapp.com/en/guides/payins)): the announced `bank_transfer` corridor
  serves a **domestic wire** instruction (ABA `routing_number`) and an
  **international SWIFT** instruction (BIC + correspondent bank) side by
  side — the announcement, the payin reads and the
  `GET /v1/payins/deposit-instructions` preview all expose
  `deposit_instructions` (domestic) and `deposit_instructions_swift`
  (international), each with its own copy-paste QR, so the payer picks the
  rail their bank supports. Both blocks carry the new `holder_address` and
  `notes` fields when configured (the QR prints them as "Holder address"
  and "Note" lines). Fail-closed: a US/USD corridor missing its SWIFT
  variant answers `422 deposit_instructions_unavailable` at announcement
  time.

### v2.38

**Added**

- **Automatic rejection by review deadline** ([transaction reviews guide](https://docs.cbpayapp.com/en/guides/transaction-reviews)) —
  if your organization configured a review deadline for the transactional
  firewall, a review nobody decides within that window (counted from its
  last status change — uploading evidence resets the clock) is
  **automatically rejected** by an hourly sweep: the operation is cancelled,
  any held funds return to your balance, and you receive the same email and
  `txn_review_status_changed` webhook (`status: "rejected"`) as with a
  manual rejection. The review detail carries the standard deadline notice
  in `decision_note`.

### v2.37

**Added**

- **New payin corridor: United States (USD) via announced bank transfer
  (ACH / wire)**. The account announces the deposit with `POST /v1/payins`
  `{method: "bank_transfer", country: "US", currency: "USD", amount,
  idempotency_key, payer_name?}` and the response carries the unique `CB…`
  reference, `status: "pending"` and the complete `deposit_instructions`
  block — which now supports the US banking fields `routing_number` (ABA),
  `swift` (BIC), `bank_address`, `intermediary_bank_name` and
  `intermediary_bank_swift`. The client transfers from their bank with the
  `CB…` reference in the transfer memo; when the deposit reaches the
  collection account it is matched by reference and credited in USDT
  (`status: "credited"` with `usdt_credited` and `fx_rate`). A bank credit
  with no announcement or reference stays `unassigned` — fail-closed, it is
  never auto-credited. You can preview the destination account without
  announcing via `GET /v1/payins/deposit-instructions?country=US&currency=
  USD&method=bank_transfer`. The United States joins the corridors that
  require the organization to have deposit instructions configured:
  announcing without them fails with `422 deposit_instructions_unavailable`.
  US tab with full request/response examples, status table, errors and FAQ
  in the [Payins guide](https://docs.cbpayapp.com/en/guides/payins); the `deposit_instructions`
  block and the preview endpoint are updated in the API reference.

## v2.36 · 3 releases - August 6, 2026

### v2.36

**Added**

- **Transactional firewall**: when your organization has the transactional
  firewall enabled, money operations (payouts, crypto withdrawals, payins
  and banking transfers) can be held `in_review` awaiting a human decision —
  the API answers `202 Accepted` with a `review_id`. New account endpoints
  `GET /v1/me/txn-reviews` (list and
  detail), `POST /v1/me/txn-reviews/{reviewID}/files` (upload the requested
  documents) and `GET .../files/{fileID}/download` (download your own files), plus
  the new `txn_review_status_changed` webhook (neutral payload — internal
  reasons never travel). New guide:
  [Transaction reviews](https://docs.cbpayapp.com/en/guides/transaction-reviews).

### v2.35

**Added**

- **New payout corridor: United States (USD)** with three methods —
  `ach` (next-day ACH to checking or savings accounts), `wire` (domestic
  wire) and `swift` (international USD wire via SWIFT). The rail requires
  the beneficiary's **complete identity and postal address on every
  transfer** (`name`, `email`, `account_number`, `country_code`,
  `address`, `city`, `postal_code`, `bank_name` and `bank_code` — ABA
  routing number for `ach`/`wire`, SWIFT BIC for `swift`; `account_type`
  `CHECKING`/`SAVING` for `ach`), with the receiving bank's address block
  and `bank_phone` as recommended optionals. `wire` and `swift` have a
  **USD 25.00 minimum**. The first payout to a brand-new beneficiary may
  stay `processing` with `status_code: "pending_aml"` while the rail
  reviews the beneficiary, and executes automatically on approval; a rail
  rejection ends the payout `failed` with
  `status_code: "counterparty_rejected"` and an automatic refund. Per
  operation you can override the rail's payment-purpose declarations in
  `options` (`purpose`, `crypto_activity`, `payment_gateway`). Corridor
  table, per-method field table, real examples and FAQ in
  [Payouts](https://docs.cbpayapp.com/en/guides/payouts-overview); named request examples `us_ach`,
  `us_wire` and `us_swift` in the API reference.

### v2.34

**Added**

- The [MCP Server](https://docs.cbpayapp.com/en/mcp) page now mentions the dedicated MCP server for
  the **organization administration** documentation
  (`mcp-admin.cbpayapp.com`, being deployed), so organization
  administrators know there is an equivalent assistant feed for the
  org-admin API — this public server keeps covering the account-level API.

## v2.33 · 2 releases - August 5, 2026

### v2.33

**Added**

- **More transparency in document validations**: the document list of a
  submission (`GET /v1/{kyc,kyb}/submissions/{id}/documents`) now exposes on
  each validation its `id`, the `effective_outcome` (the verdict currently in
  force, which may come from a manual review by the operator) and the
  `manual_review` block with `outcome` and `reviewed_at` when a validation was
  reviewed by hand. The submission detail also carries `documents_gate`, a
  summary of the validation status (`ok`, `matched`, `total` and the
  categories still unresolved). No flow changes: these are additive,
  read-only fields.

### v2.32

**Added**

- **Automatic KYC/KYB decisions**: verification submissions are now decided
  by an automatic engine before reaching a human reviewer. A **100% clean**
  file (documents verified, liveness passed, no sanctions or PEP hits,
  low-risk geography) is **approved in minutes** with no manual queue.
  Grey areas (homonym AML matches, PEP signals, partial document reads,
  medium risk, high-risk countries) always go to a **human reviewer**,
  and clearly invalid files (confirmed severe sanctions, false or expired
  documents) are **automatically rejected**. Final decisions now carry
  `decision_source` (`auto` or `admin`) in the
  `kyc_verification_status_changed` and `kyb_verification_status_changed`
  webhooks so you can tell how each file was decided. Details in
  [KYC and KYB](https://docs.cbpayapp.com/en/guides/kyc).
- **New `HOLDREVIEW` magic value in the testing environment**: a KYC/KYB
  submission whose subject name contains `HOLDREVIEW` stays in human
  review instead of being auto-decided, so you can exercise the manual
  queue end to end. The companion magic `MANUALREVIEW` keeps every signal
  clean but never settles the submission on its own, so the automatic
  approve/reject paths of the decision engine can be tested
  deterministically. See [testing environment](https://docs.cbpayapp.com/en/environment-testing).

## v2.31 · 4 releases - August 4, 2026

### v2.31

**Added**

- **Enriched banking operation fields**: `GET /v1/banking/operations` and
  `GET /v1/banking/operations/{id}` now expose optional `direction`
  (`in` / `out`), net `amount`, `currency`, `counterparty` and `reference`
  fields whenever the bank reports them — including inbound deposits and
  bank fees discovered automatically in the operations list. The
  `banking_operation_status_changed` webhook is unchanged by design
  (lightweight + fetch detail). Details in
  [banking](https://docs.cbpayapp.com/en/guides/banking).

### v2.30

**Changed**

- **Sanitized error messages across the API.** An error `message` never exposes provider names, infrastructure details, URLs, raw upstream bodies (JSON/HTML), or internal configuration — not in API responses, webhooks, or stored status fields. Business rejections from the payment processor keep their actionable reason (for example, why a document or account was rejected); infrastructure failures are replaced by the fixed generic message `"the payment provider could not process the request"` — retry those operations with the same `idempotency_key`. No shape changes: only message contents changed.

### v2.29

**Added**

- **Per-purchase card fees**: card transactions can now carry a
  transactional fee (percent + fixed) configured per account through two
  new services — `card_purchase_virtual` and `card_purchase_physical`.
  The fee is **estimated at authorization** (included in the balance
  hold), **recalculated at settlement** with the configuration in force
  at that moment, and **refunded pro-rata** on partial or total
  reversals and adjustments. Card transactions now expose `fee_asset`,
  `fee_amount` and `fee_refunded_amount` (omitted when no fee is
  configured — accounts without configuration see no change), the
  purchase receipt shows the fee line, and the ledger records the
  movements as `card_fee` / `card_fee_refund`. Details in
  [cards](https://docs.cbpayapp.com/en/guides/cards#per-purchase-fee-lifecycle).

### v2.28

**Added**

- **Saved cards with payer verification on the payment page**: every card
  payment page (the `payment_url` of a `card` payin and the card option of
  the universal checkout) now asks for the **payer's email as the first
  field** and, when that email has saved cards with you, emails a
  **verification code** before showing them — the list is never revealed
  without verification. With **"Remember this device"** (checked by
  default) the payer skips the code for **30 days** on that browser.
  Picking a card pays with 3-D Secure without re-typing it. Details in
  [stored cards](https://docs.cbpayapp.com/en/guides/stored-cards-subscriptions#the-payer-discovers-their-cards-on-the-payment-page).

**Changed**

- **The universal checkout no longer asks for the payer's email**: the card
  option materializes and redirects straight to the payment page, where the
  saved-cards discovery now lives. The public endpoint
  `GET /pay/{token}/saved-cards` was **removed** (it answers 404) — the
  card list no longer leaves any surface without verification. **No
  contract changes**: `POST /v1/payins` (`card` and `checkout`) is
  unchanged, and server-to-server `stored_card_id` needs no code (you
  already know your customer).

## v2.27 · 2 releases - August 3, 2026

### v2.27

**Added**

- **Disable and reactivate webhook subscriptions**: new
  `PATCH /v1/webhooks/subscriptions/{subscriptionID}` with
  `{ "status": "active" | "disabled" }` — a `disabled` subscription stops
  receiving new events without being deleted (deliveries already queued are
  still sent) and you can reactivate it at any time. Idempotent: repeating
  the current status is a no-op `200`. See the
  [webhooks guide](https://docs.cbpayapp.com/en/webhooks#disabling-and-reactivating-a-subscription).

### v2.26

**Fixed**

- **Verification status protected against late events from older
  attempts**: when an account retries identity verification (for example,
  after a rejection), a late status event from an earlier attempt can no
  longer change the account's verification status or trigger the decision
  email — only the most recent attempt decides it. Every attempt keeps its
  full history in the admin panel.

## v2.25 · 3 releases - August 2, 2026

### v2.25

**Changed**

- **Administration error codes documented**: added the `global_treasury_access_disabled`
  and `invalid_value` error codes to the [error catalog](https://docs.cbpayapp.com/en/errors). These come
  from organization administration surfaces (the CBPay Admin panel), not from
  the account-level API — see the new "Organization admin panel" section.

### v2.24

**Added**

- **Deposit instructions for announced bank transfers**
  ([payins guide](https://docs.cbpayapp.com/en/guides/payins)): creating a payin with
  `method: "bank_transfer"` on supported corridors now returns a
  `deposit_instructions` block with the exact destination account —
  `bank_name`, `account_number`, `account_type`, `holder_name`,
  `holder_tax_id`, `holder_email`, `reference_required`, a copy-paste
  `qr_payload` (multi-line text with the account, the holder and your
  reference/amount) and a branded `qr_png_base64`. The same block is
  echoed back on the payin's detail and list responses. The new
  `GET /v1/payins/deposit-instructions?country=&currency=&method=`
  previews the destination account before you create the payin. See the
  guide's FAQ for why the bank QR is scan-to-copy, not auto-fill.

### v2.23

**Added**

- **Automatic KYC/KYB decision emails** (self onboarding): when your
  verification lands on approved, rejected, or changes requested, you get a
  branded email with the organization letting you know the outcome. Does not
  apply to third-party verifications (for example, your company verifying a
  customer or vendor) — that flow keeps using the
  `kyc_status_changed`/`kyb_status_changed` webhook you already integrated.
  The email never includes the detailed reason for a rejection, for security
  and privacy reasons.

## v2.22 · 1 release - August 1, 2026

### v2.22

**Changed**

- **Liveness now supports multiple sessions per subject**
  ([identity verification](https://docs.cbpayapp.com/en/guides/kyc)): the verification report's
  `liveness[]` array can carry more than one entry per person — the
  onboarding `gate` check plus one or more later evidence
  `media_recapture`s. Each session now carries its own `session_id` and
  `purpose` (`gate` or `media_recapture`). In a KYB, `parties[].liveness`
  (singular) is kept for compatibility and always points to that party's
  `gate` session, while the new `parties[].liveness_sessions[]` carries
  every session for that party. Media metadata stays URL-free
  (`has_selfie`, `has_video`, `frame_gestures`, hashes) — no contract
  change there.

## v2.21 · 1 release - July 30, 2026

### v2.21

**Changed**

- **Verification report with a navigable cover**
  ([identity verification](https://docs.cbpayapp.com/en/guides/kyc)): the PDF opens with an index of
  **clickable** cards (icon, title and page number) that jump to their
  section. Every section carries its icon and accent bar, matching the visual
  language of the AML report.
- **Clickable links**: adverse media entries in the AML annex carry a “view
  source” chip and the public verification URL in the closing block is
  clickable. For safety, **only `http` and `https` links are embedded** — any
  other scheme is dropped and the text stays unlinked.
- **Photos keep their real aspect ratio**: identity document and liveness
  photos are rendered without stretching, with their caption underneath.
- **No blank pages, no orphan headings**: each section header reserves the
  height of its first block, so it never sits alone at the bottom of a page.
- The aggregated adverse media status now reads **“Review”** (was “In
  review”).

## v2.20 · 2 releases - July 28, 2026

### v2.20

**Added**

- **Visual evidence in the verification report**
  ([identity verification](https://docs.cbpayapp.com/en/guides/kyc)): when the provider publishes
  liveness media (selfie / frames) or identity document photos, the **PDF
  embeds the photos** best-effort. If media is missing or the link expired,
  the photo section is omitted. The report JSON only declares metadata
  (`has_selfie`, gestures, `has_video`, hashes) — **never signed URLs**.
- **Full AML annex at the PDF closing**: when a screening exists, the report
  reuses the same closing as the standalone AML report (attribution,
  coverage stats, source blocks and legal notice). Without a screening it
  keeps the generic disclaimer.

### v2.19

**Added**

- **Complete verification report, nothing discarded**
  ([identity verification](https://docs.cbpayapp.com/en/guides/kyc)): the KYC/KYB report went from
  summary to full file. On top of what it already carried, the JSON and the
  PDF now include the **declared economic profile** (source of funds,
  purpose of the relationship, expected volumes and income, expected
  chains), the **risk attestations** (money services, third-party funds,
  high-risk activities, prohibited countries), the **bank account masked at
  the source** (the full number never enters the report), the extended
  company identity (incorporation, jurisdiction, ISIC industry, website,
  countries of operation, registered address) and the **remainder of the
  file**: every verified field that does not fit a structured section is
  still emitted in the fields block.
- **Related parties with their own AML screening (KYB)**: every UBO,
  control person and signer in the file is emitted as a `parties[]` entry
  with its identity, its ownership, the documents and liveness proof that
  belong to it, and **its own AML screening with continuous monitoring
  enabled**. No charge: this is diligence, not a billable product. The
  `(source, index)` pair is the stable identity of the party, so its
  screening is always the same no matter how many times you download the
  report. If a party has no screening yet at download time, the report
  comes back with `"partial": ["party_aml_unavailable"]` and the missing
  one runs in the background.
- **AML screening with per-match detail**: the AML section of the full
  report (third parties and admin reads) now carries indicators, aliases,
  sanctions lists with source and validity, PEP positions, RCA links and
  adverse media — the same level of detail as the AML report. On your own
  onboarding report the section stays **aggregated** (`clear` /
  `under_review`, no matches), and the same applies to the screening of
  your related parties.
- **Document validation in the document detail**: every document in the
  report exposes `validated_at` and, when applicable, the rejection reason,
  alongside category, filename, status, outcome and score.

## v2.18 · 3 releases - July 27, 2026

### v2.18

**Fixed**

- **Amounts always as plain decimals** ([payins](https://docs.cbpayapp.com/en/guides/payins)): the
  `local_amount` field on payins (and the `amount` on charge events) is always
  returned as decimal text — for example `"5000000"` — never in scientific
  notation. On large deposits in zero-decimal currencies (CLP, PYG, COP) a
  credit could be recorded as `"5e+06"`: the amount was unreadable for your
  integration and the deposit failed to match its announced transfer, so it
  was never credited. The fix also covers historical records: reading them
  through the API now returns them normalized, without altering any accounting
  data.

### v2.17

**Added**

- **Downloadable KYC/KYB verification report**
  ([identity verification](https://docs.cbpayapp.com/en/guides/kyc)): every KYC/KYB submission now
  has a platform-generated verification report, with `?format=pdf|json`
  and `?lang=en|es|zh`. Third parties: `GET
  /v1/kyc/submissions/{submissionID}/verification-report` and `GET
  /v1/kyb/submissions/{submissionID}/verification-report` (company
  account, full report: verified identity, lifecycle, documents + OCR,
  liveness and AML screening with matches). Own onboarding: `GET
  /v1/me/verification/report` (same structure with an aggregated AML
  section). Free of charge — it reads the verification already paid for.
- **Public report verification code**: the PDF prints an HMAC code + QR
  and anyone can validate the document at `GET /verify/reports/{code}`
  (JSON or HTML page, no personal data: only kind, current decision
  status, issue date and issuing organization).
- **New error codes**: `invalid_format` (400, `format` other than
  `pdf`/`json`) and `verification_not_found` (404, the account has not
  submitted any verification yet); `invalid_language` also applies to
  this report.

### v2.16

**Fixed**

- **QR collections now always credit on their own**
  ([payins](https://docs.cbpayapp.com/en/guides/payins)): a paid QR could stay `pending` while the
  money arrived as an unassigned deposit, because the bank transfer does not
  carry the collection's reference and amount-based reconciliation is
  reserved for announced transfers. The deposit that settles a collection
  (QR, checkout link or card) now travels with the link to the paid charge
  and is routed one-to-one to its payin — no heuristics. The credited payin
  declares it with `match_method: charge_link`, the strongest reconciliation
  signal of all.
- **`match_method` documented enum**: the reference listed
  `single_candidate` and `dedicated_instrument`, which do not exist in the
  API. The real values are `amount_single_candidate` and `dedicated_clabe`;
  `charge_link` and `manual_assign` (an admin routed the deposit by hand)
  were added to the spec.

## v2.15 · 1 release - July 26, 2026

### v2.15

**Fixed**

- **Announced transfers now honour idempotency** ([payins](https://docs.cbpayapp.com/en/guides/payins)):
  `POST /v1/payins` with `method: "bank_transfer"` accepted `idempotency_key`
  and ignored it, so a retry (timeout, double click) opened a second
  announcement. Two live announcements with the same amount are exactly the
  case matching refuses to resolve, so the real deposit landed `unassigned`.
  A retry with the same key — body field or `Idempotency-Key` header — now
  replays the original announcement (same `reference`, HTTP `200` with
  `idempotency_hit: true`). A POST without a key reuses a live identical
  announcement (same account, currency, amount and payer) instead of
  duplicating it. To collect two real payments of the same amount from the
  same payer, send a different key for each announcement. Reusing a key
  that was already used with ANOTHER payin method (QR, checkout, card)
  now replies `409 idempotency_conflict` instead of returning an object
  that does not match the request.

## v2.14 · 6 releases - July 25, 2026

### v2.14

**Added**

- **Payer identification on announced transfers** ([payins](https://docs.cbpayapp.com/en/guides/payins)):
  `POST /v1/payins` with `method: "bank_transfer"` accepts the optional
  `payer_name`, `payer_document` and `payer_account`. If you do not send
  `payer_document` and the account is a verified individual, the holder's
  document is used by default, so a deposit that arrives without a reference is
  still matched by the payer the bank reports. The response says which identity
  is in play with `payer_source` (`declared`, `account_identity` or `none`).
- **Matching audit on the payin**: `GET /v1/payins/{id}` exposes `match_method`
  (`reference`, `payer_document`, `payer_account`, `payer_name`,
  `single_candidate`…) and the `payer` block the rail reported, so you can see
  exactly why a deposit landed in that account.

**Changed**

- **Announced transfers no longer match "the oldest one" by amount**: if two or
  more pending announcements share amount and currency and nothing identifies
  the payer, the deposit stays `unassigned` instead of crediting the wrong
  account (fail-closed). The amount-only match survives only when there is
  exactly ONE candidate. Documented in the new
  [How an announced transfer is matched](https://docs.cbpayapp.com/en/guides/payins) section.

### v2.13

**Added**

- **Handshake quota on the event stream** ([errors](https://docs.cbpayapp.com/en/errors)): opening
  `GET /v1/events` too many times in a row now answers `429 rate_limited`. It is
  a different limit from `too_many_streams`: `rate_limited` counts connection
  *attempts* per IP (600 per hour, plenty for reconnects), while
  `too_many_streams` caps how many streams you keep *open* at the same time
  (5 per account). Both retry the same way: wait and reconnect with your
  `Last-Event-ID`, nothing is lost.

### v2.12

**Added**

- **Real-time event stream** ([guide](https://docs.cbpayapp.com/en/realtime-events)):
  `GET /v1/events` opens a Server-Sent Events connection with everything that
  happens in your account — the same events as the webhooks, delivered to the
  browser without waiting for a poll. Reconnect with the `Last-Event-ID`
  header and the server replays what you missed, filter with `?types=` and ask
  for the absolute current state with `?snapshot=true`.
- **Queryable event history**: `GET /v1/events/history` (with `from`/`to`,
  pagination and filters by type) and `GET /v1/events/{eventID}` read the same
  log that feeds the stream, kept for 90 days.
- **Three new events** ([webhooks](https://docs.cbpayapp.com/en/webhooks)): `balance_adjusted` (an
  admin credited or debited your balance), `account_status_changed` (your
  account was suspended or reactivated) and `member_security_event` (logins,
  password or 2FA changes, revoked sessions). They arrive both by webhook and
  through the stream.
- **New error codes** ([errors](https://docs.cbpayapp.com/en/errors)): `too_many_streams`,
  `stream_unavailable` and `streaming_unsupported`.

### v2.11

**Added**

- **Card payin refunds** ([guide](https://docs.cbpayapp.com/en/guides/refunds)):
  `POST /v1/payins/{payinID}/refunds` refunds a card payin in full or in part
  and debits the amount from your balance right away. Refunds require an
  idempotency key (retrying with the same key never refunds twice) and an OTP
  code when requested with your session. `GET /v1/payin-refunds` lists your
  refunds with filters by account, status, kind and date range,
  `GET /v1/payin-refunds/{id}` returns the detail and
  `GET /v1/payin-refunds/{id}/receipt` generates the PDF receipt with a
  verifiable code.
- **Refund state on the payin**: refunded payins expose `refund_status`
  (`partial` or `full`), `refunded_amount` (accumulated USDT debited) and
  `refunded_local` (accumulated amount returned to the cardholder).
- **`payin_refunded` webhook** ([webhooks](https://docs.cbpayapp.com/en/webhooks)): notifies every
  refund, void and chargeback with its kind, status, amounts and the
  resulting balance.

**Changed**

- **Fees and FX margin are not refunded**: refunding a payin debits the gross
  amount credited; what we charged to process the payment stays. A chargeback
  notified by the issuer is applied automatically and may leave your balance
  negative until you fund it.
- **New error codes** ([errors](https://docs.cbpayapp.com/en/errors)): `payin_not_refundable`,
  `refund_not_supported`, `refund_exceeds_payin` and `invalid_amount`.

### v2.10

**Changed**

- **Public service status page redesigned**
  ([guide](https://docs.cbpayapp.com/en/service-status)): the page returned by
  `status_page_url` now shows a country flag, a payment-method icon, a
  day-by-day availability bar for the last 90 days, a summary card with the
  overall state and average uptime, and an incident timeline with reasons
  written in plain language. It picks up your organization's logo, colors
  and website, still ships with no JavaScript and no external resources (so
  you can embed it or share it with your customers), and the JSON at
  `/v1/status/{token}` is unchanged.

### v2.09

**Added**

- **International cards in US dollars** ([guide](https://docs.cbpayapp.com/en/guides/payins)):
  `POST /v1/payins` with `country: "US"`, `currency: "USD"` and
  `method: "card"` returns a hosted checkout `payment_url` with 3-D Secure
  branded with your organization, to charge Visa, Mastercard, American
  Express, Discover and Diners cards issued anywhere. The contract is the
  same as the Bolivian card page (optional `customer`,
  `success_url`/`failure_url`, `expires_at`, limited attempts and an
  idempotent retry returning the same URL), and so is card storage:
  `save_card` plus `payer_reference` store the card with the payer's consent
  for [later charges and subscriptions](https://docs.cbpayapp.com/en/guides/stored-cards-subscriptions).
  3-D Secure runs inside the page (if the issuer asks for a challenge the
  payer completes it right there) and card data is typed into the
  processor's secure fields: it never touches your integration. The corridor
  is enabled per account — `GET /v1/payins/methods` is the source of truth
  for what you can collect today.

## v2.08 · 6 releases - July 24, 2026

### v2.08

**Added**

- **Real-time service status** ([guide](https://docs.cbpayapp.com/en/service-status)): every method
  in `GET /v1/payouts/methods` and `GET /v1/payins/methods` now carries an
  additive `availability` field (`operational` / `degraded` / `down`), a
  new broadcast webhook `corridor_status_changed` notifies every
  availability transition, and each organization gets a public,
  brand-themed status page (HTML + JSON at `/status/{orgToken}` and
  `/v1/status/{orgToken}`) with 90-day uptime and incident history. The
  status page URL is exposed in `GET /v1/branding` as `status_page_url`.

### v2.07

**Added**

- **Docs Knowledge Pack for AI/MCP**: this documentation is now also
  published as a structured, versioned pack at
  [`/mcp-pack/manifest.json`](https://docs.cbpayapp.com/mcp-pack/manifest.json)
  (OpenAPI specs in 3 languages, per-page guides in pure Markdown, error
  and webhook catalogs, testing guide with the simulator magic values,
  end-to-end recipes and RAG-ready chunks). It is the official source
  feeding the documentation [MCP server](https://docs.cbpayapp.com/en/mcp).

**Removed**

- **Compiled Markdown `CBPAY_DOCUMENTACION.md` retired**: the single
  Spanish-only document is obsolete — its replacement is the Docs
  Knowledge Pack (trilingual, with complete specs) and the MCP server.

### v2.06

**Added**

- **Anchor FAQ on every product guide**: payouts, payins, checkout,
  transfers, crypto, banking, cards, statement, QR payout and stored cards
  + subscriptions now close with frequently asked questions and a direct
  link to the [error catalog](https://docs.cbpayapp.com/en/errors).
- **Error and webhook catalogs completed**: error codes and webhook event
  types that existed in the API but were missing from the reference pages
  are now documented. No contract changes.

### v2.05

**Changed**

- **Docs overhaul, phase 5 (API reference only, no code change)**: the API
  reference now groups operations under three new tags — **Checkout**
  (public `/pay/{token}` pages and quotes), **Stored cards**
  (`/v1/stored-cards` and saved-card lookups) and **Subscriptions**
  (`/v1/subscriptions`). These operations were previously stacked under
  the generic **Payins** tag; every path and contract is unchanged.

### v2.04

**Added**

- **Dedicated product guides**, extracted from the payins/payouts monoliths:
  [Checkout](https://docs.cbpayapp.com/en/guides/checkout),
  [Stored cards & subscriptions](https://docs.cbpayapp.com/en/guides/stored-cards-subscriptions) and
  [QR payout](https://docs.cbpayapp.com/en/guides/qr-payout). The original sections keep their
  headings and link to the new guides, so historical anchors still resolve.
- **New end-to-end flows** in [Integration flows](https://docs.cbpayapp.com/en/flows): checkout,
  saved cards and subscriptions, QR POS charges and balance swaps, each
  with its sequence diagram.

**Changed**

- **Products navigation reorganized by product family**: Money in, Money
  out, Balances & account, Identity & compliance, and Experience — instead
  of a flat 17-page list.
- [Profile & security](https://docs.cbpayapp.com/en/guides/profile) and
  [Security and 2FA (OTP)](https://docs.cbpayapp.com/en/security-2fa) now cross-link and state their
  roles: the profile guide owns the user's 2FA factors; the OTP page owns
  the per-action challenge flow.

### v2.03

**Added**

- **Test environment surfaced across the whole site**: every product guide
  now opens with the test and live base URLs (shared snippet), and the
  [FAQ](https://docs.cbpayapp.com/en/faq), [quickstart](https://docs.cbpayapp.com/en/quickstart) and
  [introduction](https://docs.cbpayapp.com/en/introduction) correctly describe the test environment
  (`https://cryptobank.qbank.cl/platform`, `pk_test_` keys) — earlier
  copies incorrectly said no sandbox existed. Full details in
  [Environments and testing](https://docs.cbpayapp.com/en/environment-testing).

**Changed**

- **Introduction product catalog completed**: checkout, cards and
  subscriptions, QR POS, swaps, segregated wallets, Bitcoin and analytics
  are now listed with their guides.

**Fixed**

- Spec descriptions that predated multi-asset balances: tag descriptions
  realigned (Swaps, AML screening, Cards) and legacy wording like
  "credited to the USDT balance" corrected to the settlement-asset
  semantics (`default_payin_asset`, `settlement_asset`).

## v2.02 · 6 releases - July 23, 2026

### v2.02

**Changed**

- **Auto-conversion into `default_payin_asset` now executes at the real
  price, with no swap spread** ([money model](https://docs.cbpayapp.com/en/concepts/money-model)):
  the payin already paid its fee and rate when it credited, so the
  automatic conversion into your configured balance adds no extra cost —
  there is no double conversion. The per-operation/24h limits of volatile
  assets (BTC/GOLD) still apply. Manual swaps (`POST /v1/swaps`) keep
  their regular spread.

### v2.01

**Added**

- **New error code `reserved_idempotency_key` (400)** on `POST /v1/swaps`
  ([errors](https://docs.cbpayapp.com/en/errors)): idempotency keys prefixed `payin-convert:` or
  `checkout-swap:` are reserved for system auto-conversions (payin
  default balance and checkout) and are rejected. Use any other key for
  your swaps.

### v2.00

**Added**

- **Default balance for payins (`default_payin_asset`)**
  ([money model](https://docs.cbpayapp.com/en/concepts/money-model)): choose which balance your
  incoming payments end up in. `PUT /v1/settlement` now accepts
  `default_payin_asset` (USDT, USDC, BTC or GOLD) and `GET
  /v1/settlement` exposes it. The payin still credits in USDT (pricing
  and fees untouched) and the net amount auto-converts into your asset
  through the swap engine (same spread and limits as a swap). If the
  conversion fails it stays `conversion_status: pending_retry` and
  retries automatically. `GET /v1/payins`, the detail and the
  `payin_credited` webhook expose `settlement_asset` and
  `conversion_status` when a conversion applies.

**Changed**

- A checkout link created **without** `settlement_asset` now uses the
  account's `default_payin_asset` (previously always USDT).

### v1.99

**Added**

- **Dedicated fee for card payments (`payin_card`)**
  ([fees](https://docs.cbpayapp.com/en/concepts/fees)): payments credited via card (direct payin
  with `method: card`, checkout links paid with card, and recurring
  charges on stored cards) can carry their own percentage fee,
  configurable **per currency** (e.g. one rate for BOB and another for
  USD). If your account has no `payin_card` configured, the regular
  `payin` fee keeps applying — nothing changes without explicit
  configuration. Check your effective fees in `GET /v1/fees` (rows now
  include the `currency` field).

### v1.98

**Added**

- **`GET /v1/banking/accounts/{bankAccountID}`** ([banking guide](https://docs.cbpayapp.com/en/guides/banking)):
  live details of one of your bank accounts — name, currency, status and
  the receiving requisites (wire and local rails) under `data`. Use it to
  render the deposit instructions of a specific account without walking
  the list.

**Changed**

- **Bank account listing**: the API now exposes only the accounts enabled
  for your operation per the corridor configuration. Accounts that are
  not enabled no longer appear in `GET /v1/banking/accounts` and their
  by-id lookups return `404`.

### v1.97

**Fixed**

- **Checkout page — saved card by default**: when the entered email has
  saved cards, the primary button now pays with the saved card (its label
  changes to "Pay with VISA ···· 1234") instead of starting a new-card
  payment. Using a different card is now an explicit action ("Use another
  card"). Previously, pressing the primary button while a saved card was
  listed led to the payment page asking for all card details again.

## v1.96 · 3 releases - July 22, 2026

### v1.96

**Added**

- **New corridor: Argentina** 🇦🇷 ([payouts guide](https://docs.cbpayapp.com/en/guides/payouts-overview) · [payins guide](https://docs.cbpayapp.com/en/guides/payins)):
  - **Payouts** in **ARS** and **USD** via `bank_transfer` to any 22-digit **CBU or CVU** (bank accounts and virtual wallets; USD is CBU-to-CBU only). Beneficiary takes `name`, `tax_id` (CUIT/CUIL) and `account_number` — no `bank_code` needed.
  - **Payins** in **ARS** with a **dedicated CVU account** per account (`POST /v1/payins/deposit-accounts` with `country: "AR"`): every incoming transfer is credited automatically, no references needed. CVUs are receive-only: direct debit attempts are rejected automatically.
  - Available now in the **test environment** (staging) with the simulator; production activation will be announced once bank certification completes — the catalog (`GET /v1/payouts/methods` and `GET /v1/payins/methods`) is always the source of truth.

### v1.95

**Added**

- **Billing on file with the saved card** ([payins guide](https://docs.cbpayapp.com/en/guides/stored-cards-subscriptions)): the billing details the payer enters when saving their card (name, address, city, email, phone) are stored alongside the credential. When paying again with that card, the secure page applies them automatically — the payer retypes nothing — and shows only a **masked summary** (name, partial email and city) with a "use different details" link in case they want to change them. The full details never reach the browser: the server applies them at authorization time.

**Changed**

- **Cardholder email required with a saved card**: on the public checkout page, paying with a saved card now requires presenting the same cardholder email it was saved with — a mismatch responds `404` (anti-enumeration protection for personal data).

### v1.94

**Fixed**

- **Checkout page — 1-click card payment** ([payins guide](https://docs.cbpayapp.com/en/guides/checkout)): continuing with a card on the public page now redirects straight to the secure payment page — the intermediate button that required a second click was removed. Picking a saved card from the list starts the payment immediately.
- **Saved card on checkout**: picking a saved card now always reaches the secure page with the credential applied (it shows brand and last 4 digits and never asks for the number again). Previously, the email re-validation could silently drop the selection and the page asked for every field again. Also, switching the choice on the same link (saved ↔ new card) regenerates the right payment session instead of reusing the previous one.

## v1.93 · 3 releases - July 21, 2026

### v1.93

**Fixed**

- **Banking webhooks for third parties** ([webhooks](https://docs.cbpayapp.com/en/webhooks), [banking guide](https://docs.cbpayapp.com/en/guides/banking)): the `banking_customer_status_changed` webhook now also fires when a **third party** registered by your account changes verification state (previously only your own profile's events arrived). The payload adds `customer_kind` (`self` | `third_party`) and, for third parties, `third_party_id` (the same id as `GET /v1/banking/third-parties/{id}`).

### v1.92

**Fixed**

- **Checkout charge amounts in the payin history** ([payins guide](https://docs.cbpayapp.com/en/guides/checkout)): `GET /v1/payins` and `GET /v1/payins/{payin_id}` now always include the denomination of checkout and QR POS payins — `settlement_asset` + `asset_amount` (plus `conversion_status` when applicable) — in every status, including pending and expired. Previously the amount only appeared once credited, so pending rows showed no amount. Additionally, a charge settled in crypto or via the CBPay app now exposes its `usdt_credited` even without an `fx_rate`. CSV/XLSX exports add the `settlement_asset` and `asset_amount` columns.

### v1.91

**Added**

- **Subscriptions (scheduled recurring charges)** ([payins guide](https://docs.cbpayapp.com/en/guides/stored-cards-subscriptions#subscriptions-scheduled-recurring-charges)): the platform runs the schedule for charges on a saved card. `POST /v1/subscriptions` (`interval` daily/weekly/monthly/yearly, optional `start_at` for a trial, required `idempotency_key`) charges the first period on creation and fires the rest automatically. Full resource `GET /v1/subscriptions` (+`/{id}`, filters status/stored_card_id/payer_reference) and lifecycle `POST .../pause` · `/resume` · `/cancel`. Dunning on declines (daily retry ×3 ⇒ `past_due`), no catch-up on resume, and automatic cancellation when the card is revoked. Each successful charge credits like a card payin (`payin_credited` with `subscription_id`). New webhook `subscription_status_changed`.

## v1.90 - July 20, 2026

**Added**

- **Saved cards and recurring charges** ([payins guide](https://docs.cbpayapp.com/en/guides/stored-cards-subscriptions)): the `card` method now supports stored credentials (the card brands' COF mandate). `POST /v1/payins` accepts `save_card` (consent checkbox on the hosted page), `payer_reference` (your customer ID) and `stored_card_id` (pay with a saved card without re-typing the number; 3-D Secure still runs). New resource `GET /v1/stored-cards` (+`/{id}`, `DELETE` to revoke) and **merchant-initiated charges** without the payer present: `POST /v1/stored-cards/{id}/charges` (`recurring` for subscriptions; `idempotency_key` required — a retry never charges twice). The card number never exists on the platform: display data only (brand, last 4, expiry). New webhooks `card_stored` and `stored_card_revoked`; new error `422 stored_card_revoked` ([errors](https://docs.cbpayapp.com/en/errors)).

## v1.89 · 2 releases - July 18, 2026

### v1.89

**Added**

- **Compliance controls on outgoing payments** ([payouts guide](https://docs.cbpayapp.com/en/guides/payouts-overview), [errors](https://docs.cbpayapp.com/en/errors)): payouts, crypto withdrawals with a beneficiary name and collect charges now go through additional compliance controls **before money moves**. Documented errors: `403 compliance_hold` (the operation was held and NOT created — no debit; by policy the exact reason is not disclosed, contact support with the timestamp) and `503 compliance_check_unavailable` (the check could not be evaluated; the operation was NOT created — retry with the **same** `idempotency_key`).

### v1.88

**Fixed**

- **AML screening person shapes** ([guide](https://docs.cbpayapp.com/en/guides/aml)): the screening
  engine requires `date_of_birth` as a `{year, month, day}` object (the
  plain `"YYYY-MM-DD"` string returns `422`), `nationality` as an **array**
  of ISO-3166 codes and `personal_identification[]` as
  `{ "issuing_country", "number" }` without a `type` field. Guide and spec
  examples updated with the live-verified shapes.

## v1.87 · 4 releases - July 17, 2026

### v1.87

**Added**

- **QR Crypto POS — amount-bearing crypto QR charges for processors** ([guide](https://docs.cbpayapp.com/en/guides/qr-pos)):
  company accounts operating physical POS terminals register their
  merchants as verified merchants (approved third-party KYB/KYC) and
  generate crypto charges (USDT, USDC, BTC) with an exclusive address and
  QR per sale. Early payment detection for the POS (`confirming` within
  seconds), credit with automatic conversion to the settlement asset,
  per-merchant attribution on charges/webhooks, a reconciliation summary
  (`GET /v1/pos/summary`) with the informative per-merchant commission and
  the net to distribute, and refunds over the crypto withdrawal rail with
  a hard cap (never more than received). New routes under `/v1/pos/*`
  (QR Crypto POS tag in the API Reference); partial payments accumulate and late
  payments into an expired charge are still credited.

### v1.86

**Fixed**

- **Bitcoin crypto QR**: the checkout QR now carries the raw bech32
  address (same as TRON/ETH). Exchange apps like Binance rejected the
  BIP-21 URI (`bitcoin:…?amount=…`) as "invalid QR"; the exact amount
  remains shown next to it with a copy button.
- **Checkout page**: white-label favicon (org symbol) and panel copy no
  longer splits Spanish words mid-word ("momento" → "moment"/"o") — the
  aggressive `word-break` now applies only to monospace addresses.

### v1.85

**Added**

- **Dedicated CLABE per checkout link (Mexico)**: materializing
  `bank_transfer` MX on a universal checkout link now issues (or takes
  from a recyclable pool) a CLABE **exclusive to that link**. The payer
  transfers the exact amount **with no reference**: the deposit is
  detected and routed to the link automatically by destination account.
  The materialization payload carries `destination` with
  `dedicated: true`; if the dedicated account cannot be issued, it
  degrades to the classic path (merchant account + mandatory `reference`
  in the transfer description). CLABEs are recycled with a cooldown once
  the link resolves (paid or expired).

### v1.84

**Added**

- **Pull collections on the universal checkout link (Venezuela)**: the
  checkout page now offers methods that charge the payer's account
  directly (`c2p` and `debito_inmediato` in VE). The payer fills in bank,
  document, phone or account and the OTP on the same page; the amount is
  always the one frozen at quote time. New public endpoints:
  `POST /pay/{token}/collect/otp` (requests the key when the rail sends
  it on demand) and `POST /pay/{token}/collect` (runs the charge; if the
  rail confirms synchronously the link is settled in the same call).
  These methods arrive with `collect: true` in the
  `GET /pay/{token}/quote` catalog.
- **Multi-currency fiat per country**: each country in the quote lists
  its corridors in `options[]` — one row per method+currency (e.g.
  Bolivia with QR in BOB **and** USD) with its `local_amount` in
  `country_quote`. Materializing a method offered in several currencies
  requires `&currency=YYY` (the `400 currency_required` error now applies
  to any method, not just cards).
- **Destination account on bank transfers**: when the corridor uses a
  dedicated deposit account (the CLABE in Mexico), the `bank_transfer`
  materialization includes `destination` (type, account number and
  beneficiary) besides the reference — the payer knows where to send the
  transfer without leaving the page.

**Changed**

- **SVG flags on the payment page**: country and currency flags are now
  SVG images (consistent across Windows, macOS and mobile; some systems
  used to render the country code as plain text). On the Card tab the
  flag is derived from the **charge currency** (USD → United States
  flag, even when the acquirer sits in another country).

**Fixed**

- The checkout page no longer replies `429 too_many_attempts` just for
  being open: the read, materialization, OTP and collect traffic limits
  are now independent from each other.

## v1.83 · 10 releases - July 16, 2026

### v1.83

**Added**

- **Card tab on the universal payment link**: card payments move out of
  the Fiat tab into their own tab, listed **by charge currency** (today
  BOB and USD; currencies from future acquirers show up on their own).
  `GET /pay/{token}/quote` returns the new `cards[]` catalog (country,
  currency and `local_amount` per option) and `countries[]` no longer
  lists `card` among the methods. Materializing a card requires the
  currency: `POST /pay/{token}/methods/card?country=XX&currency=YYY` —
  without it the new `400 currency_required` error is returned. Each
  currency is an independent materialization with its own hosted payment
  page.

**Changed**

- **Payment page with a stronger visual identity**: asset logos (USDT,
  USDC, BTC, GOLD) next to the amount and on the crypto groups, country
  flags on the Fiat selector and the card rows, per-method icons, and a
  **prominent expiry timer** (clock pill; under 1 hour it shows a
  countdown and under 10 minutes it turns red).

**Fixed**

- The checkout page no longer scrolls by itself to the active panel
  every few seconds: the automatic refresh re-renders only when the data
  changed and never moves the scroll (only manually selecting a method
  brings the detail into view).

### v1.82

**Changed**

- **Universal checkout payment page redesigned**: the options are now
  organized into three tabs — **CBPay** (merchant QR + alias, with a copy
  button), **Crypto** (coins grouped by network; new networks show up on
  their own once enabled) and **Fiat** (country selector + methods with
  the quoted local amount). Copy buttons on the alias, addresses, amounts
  and references. No API changes: the URL, the creation contract and the
  public endpoints (`/state`, `/quote`, `/methods/{method}`) are the same.

### v1.81

**Fixed**

- **QR payout — validation before the payout is created**: a
  `POST /v1/payouts/qr/scan` with an unreadable or dynamic QR now answers
  `400 invalid_qr_payload` with the concrete reason (it used to return a
  generic `502`). On the Brazilian confirm, an amount that does not match
  a fixed-amount PIX QR answers `422` with the payout `failed` and the
  **refund already applied** — and the QR stays intact so you can retry
  with the right amount and a new key.
- **Static PIX QR is reusable**: the "one QR = one payment" guard no longer
  applies to Brazilian static PIX QRs (they are paid many times by
  design); the per-payment protection is your `idempotency_key`, which is
  mandatory on every Brazilian confirm.

### v1.80

**Added**

- **PIX QR payout in Brazil (BR/BRL)**: the two-step flow
  `POST /v1/payouts/qr/scan` → `POST /v1/payouts/qr/confirm` now accepts
  **static** Brazilian PIX QRs (including the "copia e cola" code) — send
  `country: "BR"` and `currency: "BRL"`. The scan decodes the BR Code
  locally (free of charge) and returns the merchant name, PIX key and
  amount; the confirm pays through PIX with the same pricing as a regular
  payout. `amount` is always required: fixed-amount QRs demand an exact
  match (a mismatch answers `422` with the payout `failed` and an automatic
  refund — the QR is **not** burned). A static PIX QR is **reusable**: each
  payment carries its own `idempotency_key`. Dynamic or corrupt QRs answer
  `400 invalid_qr_payload` — use the `pix` method with the beneficiary's key.
  Available in the
  test environment with sample QRs and magic values (`.99` amounts fail) —
  see [Environment & testing](https://docs.cbpayapp.com/en/environment-testing#sample-pix-qrs).
  Details in the [payouts guide](https://docs.cbpayapp.com/en/guides/qr-payout).

### v1.79

**Changed**

- **Universal checkout link v2 — multi-country + settlement in the asset
  you choose** (**Breaking** over yesterday's v1 shape): the charge is now
  denominated in any of your 4 virtual balances via `settlement_asset`
  (`USDT` default, `USDC`, `BTC`, `GOLD`) with `amount` IN that asset
  ("50" USDT, "0.001" BTC, "2" g of gold); sending `currency` returns
  `400` (existing v1 links keep working). The payer sees **every country
  with a live pay-in corridor** (pick a country → its methods with the
  local amount quoted and frozen at materialization), the 4 crypto options
  with a **scannable QR** (`qr_payload` + `qr_png_base64`; BIP-21 for BTC,
  raw address for TRON/ETH tokens — readable by Trust Wallet, MetaMask,
  Binance and external wallets), and the merchant's **CBPay QR + alias**
  to pay instantly from the app (deeplink `cbpay:pay?to=…&checkout=…`;
  `POST /v1/transfers` accepts `checkout_token` and validates the due
  server-side). Every payment **auto-converts** into the
  `settlement_asset` on credit (same asset skips conversion);
  `conversion_status` is visible on `/state`. New public endpoint
  `GET {checkout_url}/quote` with the country catalog, crypto dues and
  CBPay dues. New errors `country_required`, `country_unavailable`,
  `settlement_asset_disabled` and `checkout_amount_mismatch`. Details in
  the [payins guide](https://docs.cbpayapp.com/en/guides/checkout).

### v1.78

**Added**

- **Rejection detail on failed active collections**: when an active
  collection (`collect`, C2P or immediate debit) ends up `failed`, the
  payin now includes a `failure` object with where the rejection
  originated (`provider` = the payer's bank, `core` = pre-charge
  validation), plus the concrete code and message — visible in the
  synchronous `POST` response, in `GET /v1/payins/{id}` and in the
  webhook. Previously only the generic `failed` status was exposed. See
  the [payins guide](https://docs.cbpayapp.com/en/guides/payins).

### v1.77

**Added**

- **Universal checkout link (`checkout`)**: `POST /v1/payins` accepts
  `method: "checkout"` and returns `checkout_url` — a branded public page
  where the payer picks how to pay: QR, card, bank transfer or **crypto**
  (USDT on TRON, USDT/USDC on Ethereum and BTC) with a deposit address
  exclusive to that charge and accumulation of partial payments. One link
  = one charge: the first method that completes the payment wins. State
  queryable without auth at `GET {checkout_url}/state`; the
  `payin_credited` of a crypto payment adds `settled_via` and
  `crypto_amount`. Supports `success_url`, `failure_url`, `expires_in`
  (10 minutes to 7 days) and idempotency (a retry returns the same link).
  New errors `already_paid`, `checkout_expired` and `method_unavailable`.
  Details in the
  [payins guide](https://docs.cbpayapp.com/en/guides/checkout).

### v1.76

**Changed**

- **Pre-capture authentication filter on card payments**: card charges are
  only sent to the processor when the 3-D Secure verification ended with a
  successful or attempted authentication and complete authentication data;
  an attempt without real authentication is rejected before any funds move
  and the payer can retry. The payment page also extended device data
  collection (~11 s) to improve issuer approval rates. In the test
  environment, an amount ending in `.44` simulates an attempt rejected by
  this filter (full table in
  [Test environment](https://docs.cbpayapp.com/en/environment-testing)).

### v1.75

**Added**

- **Card payments (`card`) on payins**: `POST /v1/payins` accepts
  `method: "card"` (Bolivia, BOB or USD) and returns `payment_url` — a
  hosted payment page with your organization's branding where the payer
  enters their card in secure fields and completes their bank's 3-D Secure
  verification. Optional fields `customer`, `success_url`, `failure_url`
  and `expires_at`. A confirmed payment arrives via the `payin_received`
  webhook and credits the balance like any payin; if nobody pays,
  `payin_expired` closes the charge. Details in the
  [payins guide](https://docs.cbpayapp.com/en/guides/payins).

### v1.74

**Added**

- **`account_id` on swaps and address screenings**: the responses of
  `POST/GET /v1/swaps` and `POST/GET /v1/screenings/addresses` now include
  `account_id` (the account that owns the operation). Informational for
  single-account integrations; admin views use it to attribute each record.

## v1.73 · 5 releases - July 15, 2026

### v1.73

**Added**

- **Bitcoin on-chain (`btc`/`btc`)**: fourth supported network of the
  crypto product. Every account is now born with **four deposit wallets**
  (Bitcoin joins, bech32 address `bc1q…`); BTC deposits credit the BTC
  balance (~30 min confirmation, 3 blocks) and on-chain withdrawals accept
  `chain: "btc"` (bech32, taproot and legacy destinations; the network fee
  is covered by the operation — the recipient receives the exact amount).
  [Segregated wallets](https://docs.cbpayapp.com/en/guides/segregated-wallets) also support the
  `btc`/`btc` pair (no gas: the fee comes out of the wallet's balance).
  Travel Rule applies as on the other networks, valuing the amount in USD.
  Details in the [crypto guide](https://docs.cbpayapp.com/en/guides/crypto).

### v1.72

**Changed**

- **Two-step login also honors the phone binding cooldown**: with login
  2FA over SMS/WhatsApp and a recently linked, unverified number, the
  login code is issued over a stronger factor (authenticator app, then
  login email) instead of the phone — the effective `channel` comes back
  in the login response. Without an alternative factor the login responds
  `403 phone_binding_cooldown` until the cooldown expires. The code is
  never sent to a number linked from the session itself. Details in the
  [security and 2FA guide](https://docs.cbpayapp.com/en/security-2fa).

### v1.71

**Changed**

- **OTP challenges with the phone in cooldown fall back to a stronger
  factor**: with a recently linked number (24 h cooldown),
  `POST /v1/otp/challenges` no longer blocks if you have the authenticator
  app enrolled or a verified email — the challenge is issued automatically
  over that channel (hierarchy totp > email) and the response reports the
  effective channel. The `403 phone_binding_cooldown` remains only for
  accounts with no alternative factor. Previously the cooldown blocked
  every 2FA relaxation (even disabling the email channel) even when
  stronger factors were available. Details in the
  [security and 2FA guide](https://docs.cbpayapp.com/en/security-2fa).

### v1.70

**Added**

- **Verified identity as the profile's source of truth**: when your
  KYC/KYB onboarding is approved, `display_name` (person = first + last
  name; company = legal name), `tax_id` and `country` are backfilled
  automatically from the verified identity. Documented in the
  [KYC guide](https://docs.cbpayapp.com/en/guides/kyc) and the [profile guide](https://docs.cbpayapp.com/en/guides/profile).

**Changed**

- **`PATCH /v1/me` locks identity fields once verified**: with
  `kyc_status: approved`, changing `display_name`, `tax_id` or `country`
  answers `409 identity_locked` (new code on the [errors](https://docs.cbpayapp.com/en/errors)
  page). `phone` stays editable with its own verification flow.

### v1.69

**Added**

- **AML screening PDF report**:
  `GET /v1/aml/screenings/{screeningID}/report` downloads any screening in
  your history as an executive PDF report with your branding — a cover
  page with the decision and its risk traffic light, indicators
  (sanctions, watchlists, PEP, adverse media...), consolidated matches,
  aliases, a glossary and a final backing section with the international
  data sources consulted. Trilingual via `lang=en|es|zh` (default
  English). Pure read, no fee. New section in the
  [AML guide](https://docs.cbpayapp.com/en/guides/aml#screening-pdf-report).
- **New error code `invalid_language`** (HTTP 400): the PDF report `lang`
  is not `en`, `es` or `zh`. Documented on the [errors](https://docs.cbpayapp.com/en/errors) page.

**Fixed**

- **Company fields in the AML screening**: examples and the spec documented
  `tax_id`/`registration_number`/`country_of_incorporation` as flat fields
  of `customer.company`, but the screening engine rejects them with `422`.
  The identifier goes in `registration_authority_identification`, the
  country in `place_of_registration` and `incorporation_date` is a
  `{year, month, day}` object. Guide and spec corrected (verified in
  production).

## v1.68 · 7 releases - July 14, 2026

### v1.68

**Added**

- **New corridor: Ecuador (USD)** with four payout methods —
  `bank_transfer`, `deuna` (DeUna wallet), `cash_pickup` (over-the-counter
  withdrawal, no account needed) and `cnb` (non-bank correspondent). The
  beneficiary accepts structured names (`given_name`/`first_surname`/...)
  or automatic splitting from `name`, plus an optional sender block
  (`sender_name` or its structured fields). Per-method examples in the
  [payouts guide](https://docs.cbpayapp.com/en/guides/payouts-overview) and the spec.
- **New error code `channel_unavailable`** (HTTP 503): the corridor's
  payment channel is temporarily unavailable. Retry later with the same
  `idempotency_key`. Documented on the [errors](https://docs.cbpayapp.com/en/errors) page.

### v1.67

**Added**

- **Test accounts are born populated**: every new account in the test
  environment starts with ~6 months of realistic demo history across all
  products (payouts, payins, transfers, crypto, swaps, cards, banking,
  contacts...), with play balances, a reconciled statement and analytics
  ready to explore. Applies to every creation path (registration, social
  login, admin creation and the dashboard's test/live switch).

**Changed**

- **Fully independent environments**: test data is no longer refreshed from
  a production snapshot — nothing is copied between environments. Updated
  [environments and testing](https://docs.cbpayapp.com/en/environment-testing) guide.

### v1.66

**Added**

- **Official MCP server** at `https://mcp.cbpayapp.com`: connect your AI
  editor or assistant (Cursor, VS Code, Claude, ChatGPT and any MCP client)
  to this documentation — search, endpoints with real examples and the error
  catalog, without leaving your editor. Read-only, no authentication. New
  [MCP Server](https://docs.cbpayapp.com/en/mcp) page with one-click install and per-client setup.

### v1.65

**Changed**

- **Test environment**: new accounts are now born with
  `kyc_status: approved` — you can exercise every product immediately,
  with no onboarding gate. This applies to every creation path (register,
  social login, admin creation and the dashboard test/live switch);
  existing test accounts were approved retroactively. **Live** is
  unchanged: accounts are born unverified and KYC/KYB remains mandatory
  before money can leave. To test the verification flow in test mode, use
  third-party KYC/KYB verifications.

### v1.64

**Changed**

- `PUT /v1/otp/preferences`: enabling 2FA for the `login` action over a
  phone channel (`sms`/`whatsapp`) now requires the account phone number
  already **verified** (complete any SMS/WhatsApp OTP challenge first).
  If the number is not verified the API responds
  `409 phone_verification_required`. This safeguard prevents a mistyped
  number from locking you out of your account when enabling login 2FA.

### v1.63

**Fixed**

- `POST /v1/me/passkeys/register/begin` and
  `DELETE /v1/me/passkeys/{passkeyID}` now accept a request without a
  body, as the spec documents (optional body). They previously returned
  `400 invalid_json`. The current password is still required for
  accounts that have one (`403 invalid_password` if missing or wrong);
  social-login-only accounts pass with their session.

### v1.62

**Fixed**

- `POST /v1/me/totp/enroll` now accepts a request without a body, as the
  spec documents (optional body). It previously returned
  `400 invalid_json`. The current password is still required for
  accounts that have one (`403 invalid_password` if missing or wrong);
  social-login-only accounts pass with their session.
- `PUT /v1/otp/preferences` with channel `email` or `totp` returned a
  500 error; fixed — all four channels (`sms`, `whatsapp`, `email`,
  `totp`) now save correctly.

**Changed**

- PDF statement: operation statuses are now color-coded (green
  completed, amber pending, red failed) for quick scanning.

## v1.61 · 6 releases - July 13, 2026

### v1.61

**Added — CSV / Excel export on listings**

- The `movements`, `payouts`, `payins` and `transfers` listings now accept
  the `format=csv` or `format=xlsx` parameter to download the rows as an
  accounting-ready file (up to 10,000 rows per download; the `from`/`to`,
  `status` and other filters apply the same).

```bash
curl -o movements.xlsx "https://api.qbank.cl/platform/v1/movements?from=2026-07-01&to=2026-07-13&format=xlsx" \
  -H "Authorization: Bearer pk_…"
```

- Without `format` the response is still the usual paginated JSON — no
  compatibility changes.

### v1.60

**Breaking — Segregated wallets move to `/v1/segregated-wallets`**

- Every segregated-wallet route is renamed from `/v1/wallets*` to
  `/v1/segregated-wallets*`. Same methods, parameters, response shapes,
  fees and webhooks — only the path prefix changes. There is **no
  compatibility alias**: the old `/v1/wallets*` routes now respond `404`.
- Mapping (the 15 routes follow the same pattern):

| Before | Now |
|---|---|
| `POST/GET /v1/wallets` | `POST/GET /v1/segregated-wallets` |
| `POST /v1/wallets/import` | `POST /v1/segregated-wallets/import` |
| `GET /v1/wallets/{id}` (+ `/balance`, `/deposits`, `/transactions`) | `GET /v1/segregated-wallets/{id}` (+ same subroutes) |
| `POST/GET /v1/wallets/{id}/sends` (+ `/{sendID}`, `/receipt`) | `POST/GET /v1/segregated-wallets/{id}/sends` (+ same subroutes) |
| `GET /v1/wallets/{id}/deposits/{depositID}/receipt` | `GET /v1/segregated-wallets/{id}/deposits/{depositID}/receipt` |
| `POST /v1/wallets/{id}/export` · `GET/POST .../auto-forward` | `POST /v1/segregated-wallets/{id}/export` · `GET/POST .../auto-forward` |

- The `receipt_url` in responses, webhooks and receipt emails of wallet
  sends/deposits now points to the new path.
- Why: the generic `/v1/wallets` prefix was constantly confused with the
  **deposit wallets** of the [crypto](https://docs.cbpayapp.com/en/guides/crypto) product. Those are
  untouched and keep living under `/v1/crypto/wallets`.

**Added — `type` discriminator on every wallet response**

- Deposit wallets (`/v1/crypto/wallets`) now include `type: "deposit"` and
  `receive_only: true`.
- Segregated wallets include `type: "segregated"`.
- Use it to tell the two products apart defensively — never by route alone.

### v1.59

**Added — `payin_expired` webhook: automatic closure of unpaid collections**

- When an active charge (QR or hosted checkout) expires or fails without
  receiving the payment, the payin now moves automatically from `pending`
  to `expired` (or `failed`) — previously it could stay pending forever.
- New **`payin_expired`** webhook event carrying the `payin_id`, the final
  status, the corridor and the reference, so you can close the collection
  on your side without polling. Subscribable via
  `POST /v1/webhooks/subscriptions`.
- No funds move in any case: to retry the collection, create a new payin.

### v1.58

**Changed — Redesigned receipts, statement and emails**

- Every PDF receipt (`GET .../receipt`) ships a banking-grade redesign:
  header with logo and receipt number, product icon, hero amount,
  two-column details, a "Verifiable document" strip with the QR code and an
  institutional footer. The brand symbol appears as a subtle watermark;
  non-final operations keep the status watermark.
- The statement PDF (`GET /v1/reports/statement?format=pdf`) adds summary
  cards with icons, a verified-reconciliation badge and per-section icons;
  the Excel export keeps its structure.
- Emails (receipts, verification codes and security notices) now share a
  branded template with your organization's institutional header and
  footer.
- On fiat payout receipts the beneficiary bank is ALWAYS shown by name: if
  the operation was created with the catalog `bank_code`, it is resolved to
  the bank's display name automatically.
- No API changes: same routes, same shapes. Only the documents and emails
  look different.

### v1.57

**Added — Refresh tokens for user sessions**

- Every login (password, OTP, social, passkey, handoff and register) now
  returns, alongside the 24-hour `access_token`, a single-use
  **`refresh_token`** (`rt_…`) to renew the session without re-login:
  `POST /v1/auth/refresh` issues a fresh pair and rotates the token (30 days
  per rotation, absolute cap of 90 days from the original login). Details
  and security rules in
  [Authentication → Session renewal](https://docs.cbpayapp.com/en/authentication#session-renewal-refresh-tokens).
- **Strict rotation and theft detection**: exchanging revokes the device's
  previous access token; presenting an already-exchanged refresh token
  revokes the entire chain and records a `refresh_token_reuse` event in
  `GET /v1/me/security/events`. Signing out, revoking sessions or changing
  the password also invalidates refresh tokens.
- New error code: `401 invalid_refresh_token`. API keys `pk_` are
  unchanged: they never expire and don't use refresh.

### v1.56

**Added — Test environment (sandbox) with simulated money**

- New **test** environment at `https://cryptobank.qbank.cl/platform`: the
  same API, with every corridor served by a deterministic internal
  simulator — always available, no third-party dependency. Operations
  complete on their own within seconds and **magic values** (`.99`/`.77`
  amounts, `REJECT` beneficiary, OTP `000000`, etc.) force every other
  outcome. Full guide in
  [Environments and testing](https://docs.cbpayapp.com/en/environment-testing).
- **Per-environment API keys**: test issues and accepts only `pk_test_`
  keys; live only `pk_`. A key from the other environment returns `401` —
  impossible to cross environments by mistake.
- Every response carries the **`CBPay-Environment`** header
  (`test` | `live`) and `GET /healthz` exposes `livemode`.
- **One-click test/live switch**: `POST /v1/auth/environment-handoff`
  (live) issues a single-use 60-second token exchanged at
  `POST /v1/auth/handoff` (test) for a test-environment session, with
  automatic mirror-account provisioning.

## v1.55 · 9 releases - July 12, 2026

### v1.55

**Added — AML screening audit history**

- `GET /v1/aml/screenings` and `GET /v1/aml/screenings/{screeningID}` list and
  retrieve every AML screening (person, company and rescreen) stored locally for
  audit — subject, risk, fee and full result.
- `POST /v1/aml/screenings` and `POST /v1/aml/rescreen` now require
  `idempotency_key` (the operations charge a fee). Replaying with the same key
  returns the original record with `idempotency_hit: true` and never double-charges.
- `PATCH /v1/aml/monitoring` stores each enable/disable toggle in the same
  history (`kind: monitoring`); `idempotency_key` is required when the state
  changes (enable charges a fee).

### v1.54

**Added — Travel Rule on on-chain withdrawals (FATF R.16)**

- Crypto withdrawals above the configured threshold (default 1,000 USD)
  now require declaring the beneficiary before moving funds:
  `wallet_type: "self_hosted"` + `beneficiary_name` for own wallets, or
  `travel_address` + `beneficiary_name` for destinations at another
  institution (the data exchange happens inline and the payment address
  is provided by the receiving institution). Below the threshold nothing
  changes.
- The withdrawal response includes `travel_rule_status`
  (`not_required` / `self_hosted_attested` / `approved`).
- New error codes: `travel_rule_required`,
  `travel_rule_beneficiary_required`, `travel_rule_address_mismatch`,
  `travel_rule_rejected`, `travel_rule_pending`,
  `travel_rule_incomplete_approval`, `travel_rule_unavailable`. Details in
  the [crypto guide](https://docs.cbpayapp.com/en/guides/crypto) and the
  [errors page](https://docs.cbpayapp.com/en/errors).

### v1.53

**Added — Banking series in the balance history**

- `GET /v1/balances/history` now includes in `assets` the daily series of
  the banking accounts (`BANK_USD`, `BANK_EUR`), each in its own currency
  (2 decimals), ready to chart as one more filter next to
  USDT/USDC/BTC/GOLD. They remain outside the `total_usd` aggregate, which
  only covers the operational balances.
  [Analytics](https://docs.cbpayapp.com/en/guides/analytics) guide updated.

### v1.52

**Added — Country filter on payouts and payins**

- `GET /v1/payouts` and `GET /v1/payins` accept the `country` filter
  (ISO 3166-1 alpha-2, e.g. `?country=MX`), combinable with `status`,
  `from`/`to` and pagination. [Payouts](https://docs.cbpayapp.com/en/guides/payouts-overview) and
  [payins](https://docs.cbpayapp.com/en/guides/payins) guides updated.
- The `fees` block of `GET /v1/rates` now returns the **effective**
  fee configuration (organization defaults resolved against your
  account's overrides). Accounts without overrides used to see
  `fees: []` even when operations had a cost; use this block to quote
  the exact fee before creating an operation.

### v1.51

**Changed — Wallet limits per account type**

- **Deposit wallets**: every account — person and company — holds exactly
  **one deposit wallet per supported pair** (`tron`/`usdt`, `eth`/`usdt`,
  `eth`/`usdc`), provisioned free of charge on registration. `POST
  /v1/crypto/wallets` now exists only to restore a missing pair; with the
  pair already provisioned it responds `422 wallet_limit_reached` for every
  account type (previously companies could create more).
- **Segregated wallets**: now also available to person accounts, capped at
  **1 per network/asset pair** (the second attempt responds `422
  wallet_limit_reached`). Company accounts remain unlimited. The `403
  company_required` error no longer applies to segregated wallets.
- [Crypto](https://docs.cbpayapp.com/en/guides/crypto) and [segregated
  wallets](https://docs.cbpayapp.com/en/guides/segregated-wallets) guides, the [persons and
  companies](https://docs.cbpayapp.com/en/concepts/persons-companies) page and
  [errors](https://docs.cbpayapp.com/en/errors) updated.

### v1.50

**Added — Continuous transaction monitoring (compliance controls)**

- The platform now monitors every operation in real time with bank-grade
  compliance controls. For the vast majority of clients this is invisible:
  no flow changes and no perceptible latency.
- New error codes documented in [errors](https://docs.cbpayapp.com/en/errors): `403 compliance_hold`
  (operation held by compliance), `403 geo_restricted` (unsupported
  jurisdiction) and `503 compliance_check_unavailable` (check temporarily
  unavailable — the operation did not go out; retry with the same
  idempotency key).

### v1.49

**Added — Documentation in 3 languages (English by default)**

- This documentation is now fully available in **English** (default
  language), **Spanish** and **Simplified Chinese**. Switch languages with
  the selector at the top of the site.
- The API Reference is also available in all three languages (same
  endpoints and examples; only the descriptions change).
- The Postman collection and the compiled Markdown guide stay up to date
  from any language of the site.

### v1.48

**Added — Wallet screening (AML risk for blockchain addresses)**

- New product: `POST /v1/screenings/addresses` evaluates any blockchain
  address against global on-chain intelligence — sanctions, exposure to
  illicit funds — and returns a `Low`/`Medium`/`High`/`Severe` risk level
  with the full evidence. Fixed fee per scan (`address_screening`, with
  automatic refund on failure) and mandatory idempotency. History via
  `GET /v1/screenings/addresses` (+`/{id}`).
- **Free automatic protection**: on-chain withdrawals evaluate the
  destination before signing (severe risk ⇒ rejected with a full refund)
  and incoming deposits evaluate the sender before crediting (severe ⇒
  held for compliance review; high ⇒ credited with an alert).
- New webhooks: `crypto_deposit_held` and `crypto_deposit_alert`.
- New guide: [Wallet screening](https://docs.cbpayapp.com/en/guides/screenings).

### v1.47

**Added — Public assets over CDN (avatars, branding, charge QR codes)**

- **Avatars over CDN**: `avatar_url` (in `PUT /v1/me/avatar`,
  `GET /v1/resolve` and contacts) is now an **absolute public URL** that
  loads without authentication once the image is published to the CDN;
  `GET /v1/avatars/{accountID}` answers with a `302` redirect to that URL
  (legacy avatars are still served directly).
- **Branding URLs**: `GET /v1/branding` adds `logo_url` and `symbol_url` —
  public CDN URLs for the logos, so the front end can theme itself without
  decoding base64 (the `*_png_base64` fields remain).
- **Payin QR codes**: QR charges (`POST /v1/payins`, method `qr`) expose
  `qr_image_url`, the QR PNG published to the CDN, alongside the usual
  base64 `qr_image`. Perfect for a direct `` tag.

Nothing breaks: every existing field is preserved; the URLs are additive.
Guides: [Profile](https://docs.cbpayapp.com/en/guides/profile) and [Payins](https://docs.cbpayapp.com/en/guides/payins).

## v1.46 · 7 releases - July 11, 2026

### v1.46

**Added — Compliance catalogs**

- New `GET /v1/aml/catalogs`: every catalog you need to build compliance
  and verification forms (genders, legal entity forms per country,
  income/wealth sources, industry standards, ISO-3166 countries and
  subdivisions). This data was previously unavailable through the API.

**Changed**

- The `asset_prices` block of `GET /v1/rates` and `GET /v1/rates/history`
  no longer includes the internal `source` field; use `settlement_grade`
  and `updated_at` to know whether a price is executable and how fresh it is.

Guide: [AML screening](https://docs.cbpayapp.com/en/guides/aml).

### v1.45

**Added — Every account is born with its deposit wallets**

- When an account is created (person or company), its three crypto deposit
  wallets are provisioned automatically and **free of charge**:
  `tron`/`usdt`, `eth`/`usdt` and `eth`/`usdc`. Right after registration,
  `GET /v1/crypto/wallets` already returns the three addresses
  (provisioning runs in the background; querying at the very second of
  registration may take a few moments).
- `POST /v1/crypto/wallets` is now for **additional** wallets (companies);
  persons already hold each combination's slot since registration.
  Accounts created before this change were backfilled with any missing
  wallets.

**Changed**

- Public account registration is now rate limited per IP
  (`429 too_many_attempts`).

Guide: [crypto](https://docs.cbpayapp.com/en/guides/crypto).

### v1.44

**Added — Full traceability: banking in the statement, itemized fees and wallet custody**

- **Richer statement**: new `card_transactions` (card purchases), `swaps`
  (balance conversions) and `banking_operations` sections. If you use
  Banking, your bank accounts reconcile as `BANK_USD`/`BANK_EUR` mirror
  balances inside the `assets` section.
- **Itemized fees**: payouts, payins and crypto withdrawals now split the
  fee into `fee_percent` and `fee_fixed` (they add up exactly to `fee`);
  standalone charges carry `fee_model: "fixed"` and are labeled
  **Fixed Com** in the PDF/Excel.
- **New receipts**: `GET /v1/banking/operations/{id}/receipt`,
  `GET /v1/wallets/{walletID}/sends/{sendID}/receipt` and
  `GET /v1/wallets/{walletID}/deposits/{depositID}/receipt`. The
  `banking_operation_status_changed` webhook now includes `receipt_url`.
- **Segregated wallet custody**: `custody` field (`cbpay` | `client`) on
  every wallet; the platform syncs the complete on-chain activity and emits
  the `wallet_external_movement` webhook (movement signed outside, expected
  under `client` custody) and `wallet_key_compromise_suspected` (critical
  alarm).
- **Analytics**: `sections.banking.volume` (money moved through your bank
  accounts, which also adds to `gross_volume`),
  `sections.verifications.fees_by_kind` (KYC vs KYB spending, separately),
  `sections.adjustments` and `deposits.wallet_fees_usd`.
- **Guaranteed per-wallet accounting** (`cbpay` custody): lifetime
  reconciliation in the statement and `funding_sources` (deposit→send FIFO
  attribution) on each send's detail. `BANK_*` mirror balances also show up
  in `GET /v1/balances` with `custody: "banking"`.

Guides: [statement](https://docs.cbpayapp.com/en/guides/statement), [banking](https://docs.cbpayapp.com/en/guides/banking),
[segregated wallets](https://docs.cbpayapp.com/en/guides/segregated-wallets),
[receipts](https://docs.cbpayapp.com/en/guides/receipts) and [analytics](https://docs.cbpayapp.com/en/guides/analytics).

### v1.43

**Added — Historical series for your dashboard**

- **`GET /v1/rates/history`**: the evolution of your account's FX rates
  (payout and payin side per point), with `day` or `hour` granularity and
  a signed `change_pct` per currency — ready for the rate chart with its
  "+3.4% / −3.0%" badge. Includes the USD reference series for BTC and
  GOLD.
- **`GET /v1/balances/history`**: the daily evolution of your balances —
  one series per asset with each day's closing balance (no gaps), the
  aggregated USD series valued at each day's historical price, the
  period's inflows/outflows and the current snapshot — everything needed
  for the balance card with a chart.
- Rate history starts with a ~90-day backfill of daily rates and is
  recorded continuously going forward.

Full examples in [analytics](https://docs.cbpayapp.com/en/guides/analytics).

### v1.42

**Added — PDF receipts with authenticity verification**

- Every transactional product has its **branded PDF receipt**:
  `GET .../receipt` on payouts, payins, transfers, crypto withdrawals and
  deposits (new `deposit_id` in `GET /v1/crypto/transactions`), swaps and
  card purchases. Languages `?lang=es|en`.
- **`receipt_url`** on every response of those products and on final-state
  webhooks: the front end never builds the URL by hand.
- **Public authenticity verification**: every PDF carries a signed code with
  a QR that opens `GET /verify/receipts/{code}` (no credentials) — JSON for
  APIs and a branded web page for browsers, always showing the **real,
  current** status and amount, never the beneficiary's personal data.
- Receipts of **non-completed** operations carry a diagonal watermark
  ("PROCESSING" / "FAILED"): an in-flight PDF can never pass as proof of
  payment.
- **Automatic email** with the PDF attached when the operation reaches a
  final state, with per-account opt-out (`PATCH /v1/me` with
  `receipt_emails: false`).

**Added — Branding**

- `GET /v1/branding`: the platform's effective branding (logo, colors,
  name) so a white-label front end can theme itself from the API.

**Changed**

- The PDF [statement](https://docs.cbpayapp.com/en/guides/statement) now renders with the brand's
  **real logo** and the Inter typeface (previously a typographic wordmark),
  and the Excel includes the logo on the summary sheet.

Full guide in [receipts](https://docs.cbpayapp.com/en/guides/receipts).

### v1.41

**Added — Segregated wallets (company accounts only)**

- On-chain wallets with **their own balance** (outside the ledger): create
  (`POST /v1/wallets`), list and get, **import** an external wallet with its
  key (`POST /v1/wallets/import`), **export** the private key
  (`POST /v1/wallets/{id}/export`, shared custody) and **send** crypto
  directly from the wallet (`POST /v1/wallets/{id}/sends`).
- Live on-chain queries: `GET .../balance` (includes gas), `.../deposits`
  and `.../transactions`; configurable **auto-forward** (`GET`/`POST
  .../auto-forward`).
- Send **gas** is on the client: without gas the send returns
  `422 insufficient_gas`. Import and export require a signed-in user session
  with 2FA.
- New fees: `wallet_import`, `wallet_export`, `wallet_send`.
- New webhooks: `wallet_deposit_received`, `wallet_send_status_changed`,
  `wallet_key_exported`. New service flag: `wallets`.
- The [statement](https://docs.cbpayapp.com/en/guides/statement) and [dashboard](https://docs.cbpayapp.com/en/guides/analytics)
  include a segregated wallets section.

Full guide at [segregated wallets](https://docs.cbpayapp.com/en/guides/segregated-wallets).

### v1.40

**Added — Account profile, credentials and security**

- **Password**: self-service change (`POST /v1/me/password`, revokes all
  other sessions) and code-based recovery (`POST /v1/auth/password/forgot` →
  `POST /v1/auth/password/reset`) via email or verified phone. Forgot always
  returns 200 (never reveals whether the account exists).
- **Login email**: verified change (`POST /v1/me/email/change` → `confirm`
  with the code sent to the **new** email) and verification of the current
  one (`POST /v1/me/email/verify`).
- **Permanent alias** (`PUT /v1/me/alias`) and **profile QR**
  (`GET /v1/me/qr`): identify your account to **receive** transfers.
  Transfers accept `to_alias` and `to_qr_token`; `GET /v1/resolve` previews
  the recipient before sending.
- **Profile photo**: `PUT`/`DELETE /v1/me/avatar` and `GET /v1/avatars/{id}`.
- **Self-service 2FA** (`GET`/`PUT /v1/otp/preferences`): enable and pick the
  channel per action — now also **email** and **authenticator app (TOTP)** in
  addition to SMS/WhatsApp. Harden freely; weakening requires verification.
- **Authenticator app (TOTP)**: `POST /v1/me/totp/enroll` (QR) → `confirm`
  (returns 10 one-time backup codes), `DELETE`, and
  `POST /v1/me/totp/recovery-codes` to regenerate them.
- **Passkeys (WebAuthn)**: passwordless sign-in with the device's biometrics
  (Face ID, Touch ID, Windows Hello, security keys). Registration
  (`/v1/me/passkeys/register/begin|finish`), management (`GET`, `DELETE`) and
  login (`/v1/auth/passkey/login/begin|finish`).
- **Sessions and activity**: `GET /v1/me/sessions` + revoke one or all, and
  `GET /v1/me/security/events` (account security history).
- Email alerts on sensitive events (password or email change, factor
  added/removed).

## v1.39 · 7 releases - July 10, 2026

### v1.39

**Added — Reusable verified identity (unified KYC/KYB)**

- A customer's approved KYC/KYB verification becomes their **single
  identity** inside CBPay: their data and documents are reused across the
  other products without re-typing or re-uploading. Guide:
  [reusable identity](https://docs.cbpayapp.com/en/guides/kyc#one-verification-for-everything-reusable-identity).
- **Cards**: your account's first issuance auto-fills the cardholder's
  identity and documents **from your approved verification** — you only
  send `occupation` and `salary_usd`. Explicit fields still win.
- **Compliance report (KYB)**: `GET /v1/kyb/submissions/{id}/report`
  downloads the verification's signed compliance report (PDF).

**Changed — Breaking**

- **`POST /v1/banking/third-parties`** now requires the `verification_id`
  of an **approved** verification of the third party. The `type` comes
  from the kind (KYC ⇒ INDIVIDUAL, KYB ⇒ COMPANY), identity auto-fills and
  the already-validated documents are re-delivered to the banking provider
  (`documents_synced`). Existing third parties keep operating.
- **`POST /v1/cards`** for designated persons (company accounts) now
  requires `cardholder.verification_id` of that person's **approved** KYC;
  their identity and documents come from the verification.
- New errors: `422 verification_required`,
  `422 verification_not_approved`, `422 verification_kind_mismatch`,
  `422 verification_invalid`.

### v1.38

**Added — Account summary (analytics) + third-party banking users**

- **`GET /v1/analytics/summary`**: in a single call, every series and
  statistic of your account to build your dashboard — gross volume
  (in/out), transactions and new users per period (day/week/month, with
  comparison vs the previous period), global per-country view, and a
  section for EVERY service (payouts, payins, deposits, withdrawals,
  transfers, swaps, cards, banking, KYC/KYB, AML, contacts) with their
  dimensions (country, currency, method, status, chain, merchant). Plus
  `spending` (what you consumed in fees per service) and USD-valued
  `balances`. New guide: [Your account summary](https://docs.cbpayapp.com/en/guides/analytics).
- **Third-party banking users (companies only)**: `POST/GET
  /v1/banking/third-parties` (+documents, submit, accounts, balance) to
  register your end clients as separate banking users, with their own
  identity/KYC and accounts in their name. Isolated per account.
- **New limit**: person accounts can hold at most 1 bank account
  (`409 banking_account_limit`).

### v1.37

**Changed — Bolivia and Venezuela rates**

- The USD→BOB and USD→VES rates in `GET /v1/rates` now reflect the market
  we actually operate your payments with (previously a reference rate was
  published that did not match the applied value).
- If one of those rates is temporarily unavailable, the country is omitted
  from `GET /v1/rates` and operations in that currency return
  `422 currency_not_supported` until it is back — we never quote with an
  incorrect rate. We recommend checking `GET /v1/rates` (or subscribing to
  the rates webhook) before quoting payments in `BOB` or `VES`.

### v1.36

**Added — Swaps: convert between your balances**

- New `swaps` product: convert between `USDT`, `USDC`, `BTC` and `GOLD`
  instantly, without the money leaving your account — any pair, including
  direct `BTC` ↔ `GOLD`. `POST /v1/swaps` (synchronous, with
  `idempotency_key`), `GET /v1/swaps/quote` (free indicative quote) and
  `GET /v1/swaps` (+`/{id}`) for history.
- The quoted rate is your account's execution rate: quoted = received, no
  separate fees. Live BTC/GOLD prices (if the price is not fresh the swap
  is rejected with `503 pricing_unavailable`).
- Conversions touching BTC/GOLD share the per-operation and 24h volume
  limits with payouts and card purchases (`GET /v1/settlement`). New
  guide: [Swaps](https://docs.cbpayapp.com/en/guides/swaps).

### v1.35

**Added — Contacts and sending by phone number**

- **Contact book** (`/v1/contacts`): full CRUD with search and favorites.
  Every send (transfer, payout, crypto withdrawal) **saves its destination
  as a contact automatically** — deduplicated; opt out with
  `"save_contact": false`.
- **Phone address book import** (`POST /v1/contacts/import`, up to 1,000
  per request): normalizes phones to E.164 and tells you which contacts
  **already have CBPay** (`has_cbpay`, matching only within your operator).
- **Transfer by phone**: `POST /v1/transfers` accepts `to_phone` (only
  accounts with an **OTP-verified** phone; ambiguity answers
  `422 recipient_ambiguous`) and `to_contact_id`.
- **Quick send to contacts**: `beneficiary_contact_id` on payouts (uses the
  contact's saved beneficiary) and `to_contact_id` on crypto withdrawals
  (uses its saved address). New guide:
  [Contacts](https://docs.cbpayapp.com/en/guides/contacts).

### v1.34

**Added — KYC/KYB identity verification (hosted wizard, OCR documents and video liveness)**

- **Mandatory onboarding**: every new account must approve its identity
  verification (person ⇒ KYC, company ⇒ KYB) before operating. Until then
  it can only **fund** (payins, crypto deposits, incoming transfers) and
  read; everything else answers `403 verification_required`. Request your
  link with `POST /v1/me/verification/link` and check your state with
  `GET /v1/me/verification` — approval updates your `kyc_status`
  automatically. Existing accounts were grandfathered as approved.
- **Third-party verification (company accounts only)**: generate hosted
  links (`POST /v1/kyc/links`, `POST /v1/kyb/links`) or send data through
  the API (`POST /v1/{kyc,kyb}/submissions`), upload documents with
  presign + OCR and close the liveness check with liveness links. New
  fixed fees `kyc_verification` / `kyb_verification` billed at creation
  (mandatory `idempotency_key`, automatic refund on failure).
- 7 new webhooks: `kyc/kyb_verification_status_changed`,
  `kyc/kyb_link_completed`, `kyc/kyb_document_validated`,
  `kyc_liveness_completed`. Full guide at
  [KYC and KYB verification](https://docs.cbpayapp.com/en/guides/kyc).

**Changed (BREAKING) — Screening becomes AML**

- `POST /v1/kyc`, `POST /v1/kyc/rescreen` and `PATCH /v1/kyc/monitoring`
  were **removed**: list screening now lives at
  `POST /v1/aml/screenings`, `POST /v1/aml/rescreen` and
  `PATCH /v1/aml/monitoring` (same semantics, same `compliance_*` fees).
  The `no_kyc` error becomes `no_screening` and screening no longer
  touches your `kyc_status`. New `aml_screening_updated` webhook and new
  `aml` service flag (the `kyc` flag now gates identity verification).
  Guide: [AML screening](https://docs.cbpayapp.com/en/guides/aml).

### v1.33

**Fixed — Banks catalog without `method` in countries with several methods**

- `GET /v1/payouts/banks?country=VE` answered `400` asking for `method`,
  and `?country=BO` answered `400 payout_corridor_unsupported`. The catalog
  **without `method` now returns the union of every payout method's banks
  for the country** (deduplicated by code), as this documentation promises;
  passing `method` scopes it to a single channel (parameter now documented
  in the reference).

## v1.32 · 7 releases - July 9, 2026

### v1.32

**Added — Card purchases from BTC and GOLD (at-the-moment conversion)**

- `spending_asset` now also accepts **BTC and GOLD**: purchases convert at
  the **effective price of the moment of each event** (the same one in the
  `settlement` block of `GET /v1/rates`).
- **Authorization**: the equivalent is reserved plus a small cushion (not a
  charge; returned at settlement). If the execution price is unavailable,
  the purchase is declined with `pricing_unavailable` — your balance is
  never converted with an untrustworthy price.
- **Settlement**: the final amount is re-quoted at the capture moment's
  price and the cushion's excess returns automatically. **Reversal** of an
  authorization: exact amount returned, no conversion.
  **Refunds/adjustments** after capture: re-converted at the price of the
  event's moment (your balance takes the price variation).
- BTC/GOLD purchases share the account's volatile-asset limits with
  payouts: per operation (`settlement_limit_exceeded`) and 24h volume
  (`settlement_daily_limit_exceeded`).

### v1.31

**Added — Choose which balance your cards spend from (USDT or USDC)**

- Each card now has a **spending asset** (`spending_asset`): its purchases
  debit the account's USDT or USDC balance, 1:1 with the USD and with no
  conversion fee. USDT by default (identical to the historical behavior).
- Set it when creating the card (`spending_asset` in `POST /v1/cards`) or
  change it any time with `PATCH /v1/cards/{cardID}`. The change only
  applies to future purchases: in-flight authorizations keep (and refund
  to) the asset they debited.
- Card transactions now expose `spend_asset` and `spend_amount` (the
  balance and amount actually debited); `amount_usd` / `amount_usdt`
  remain the USD reference value. Per-card limits are still measured in
  USD.
- New errors: `400 spending_asset_unavailable` (BTC/GOLD are not available
  for card purchases) and `spending_asset_disabled` authorization declines
  if your operator disables the asset.

### v1.30

**Changed — Multi-asset settlement hardening**

- Payments from BTC/GOLD now have, on top of the per-operation limit, a
  **rolling 24h per-account volume cap** (`422
  settlement_daily_limit_exceeded`). It shows in `GET /v1/settlement` as
  `volatile_daily_limit_usdt`.
- **Card** fees (issuance, cancellation and the monthly fee) are now also
  debited from your default settlement balance, like every other service.
  Card **purchases** still settle in USDT.

### v1.29

**Added — Pay payouts and services from any balance (multi-asset settlement)**

- Payouts and service fees (KYC, wallet creation, banking) can now be
  debited from **any of your four balances** (USDT, USDC, BTC, GOLD).
  Pricing is still quoted in USDT; the total translates to the chosen
  asset at the effective settlement price of the moment. Details in the
  [money model](https://docs.cbpayapp.com/en/concepts/money-model#choose-which-balance-pays).
- New `GET/PUT /v1/settlement`: set your account's **default balance**
  (`default_settlement_asset`). Per-operation override with
  `settlement_asset` in `POST /v1/payouts` and in the QR confirm.
- The payout response now records `settlement_asset`, `settlement_amount`
  (the exact amount debited — also the amount refunded on failure, never
  re-quoted) and `settlement_rate`.
- `GET /v1/rates` adds a `settlement` block with the effective price per
  enabled asset, and `asset_prices` now carries `source`, `updated_at` and
  `settlement_grade` (whether the price is fit to execute).
- New errors: `503 pricing_unavailable` (BTC/GOLD execution price
  unavailable), `400 settlement_asset_disabled`,
  `400 invalid_settlement_asset` and `422 settlement_limit_exceeded`
  (per-operation limit for volatile assets).

### v1.28

**Changed — Short reference for announced bank transfers**

- `POST /v1/payins` with `method: "bank_transfer"` now returns a **short
  12-character alphanumeric `reference`** (e.g. `CBW4N8R2T6P9`) instead of
  the UUID: bank concept fields have hard limits (Paraguay/SIPAP caps them
  at 20 characters with no special characters) and the UUID never fit.
- Automatic matching accepts the new reference **and** keeps accepting the
  UUID from old announcements — existing `pending` payins are unaffected.
  The amount+currency fallback is unchanged.
- `GET /v1/payins` and the detail expose the announce reference in
  `reference` while the payin is `pending`.

### v1.27

**Added — Payins in Paraguay (announced bank transfer)**

- New collection corridor `PY`/`PYG`/`bank_transfer`: announce the deposit
  with `POST /v1/payins`, your payer transfers (SIPAP or an internal
  transfer at the receiving bank) with the `reference` in the concept, and
  the credit arrives automatically in USDT at your `payin_rate`, like in
  every country. Guide in [payins](https://docs.cbpayapp.com/en/guides/payins).
- Guaraníes use no decimals: announce the **exact integer amount**
  (e.g. `"596000"`). The amount+currency fallback match applies as usual.
- The corridor shows up in `GET /v1/payins/methods` with
  `delivery: polling`.

### v1.26

**Added — Multi-currency virtual balances (USDT, USDC, BTC, GOLD)**

- Every account now holds **four independent virtual balances**: `USDT`
  (the operating currency), `USDC`, `BTC` (8 decimals, satoshis) and
  `GOLD` (grams of fine gold, 6 decimals, custodian-backed). They never
  mix and are never converted automatically. Details in
  [money model](https://docs.cbpayapp.com/en/concepts/money-model).
- **`GET /v1/balances`** always returns all four balances (zeros if you
  have not used that currency) and `GET /v1/movements` filters by currency
  with `?asset=`.
- **Multi-currency internal transfers**: `POST /v1/transfers` accepts
  `asset` (`USDT` default, `USDC`, `BTC`, `GOLD`) — always between
  balances of the **same currency**, with no conversion and no fee.
- **On-chain USDC**: create `eth`/`usdc` wallets, deposit and withdraw
  USDC over Ethereum. Every deposit credits its own asset's balance. Guide
  in [crypto](https://docs.cbpayapp.com/en/guides/crypto).
- **Reference prices**: `GET /v1/rates` includes `asset_prices` with each
  currency's USD reference price (BTC per unit, GOLD per gram) — for
  valuation only, no conversion and no spread.
- **Multi-currency statement**: new `assets` section with each non-USDT
  balance reconciled independently (opening/inflows/outflows/closing and
  its own `balanced` flag), also in the PDF and Excel exports.
- Payouts, payins, cards and service fees keep operating **exclusively
  against the USDT balance**.

## v1.25 · 8 releases - July 8, 2026

### v1.25

**Added — Social login (Google, Apple, Microsoft, Meta)**

- **Passwordless sign up and sign in** with Google, Apple, Microsoft and
  Facebook via token exchange: your front end gets the credential with the
  provider SDK and exchanges it at `POST /v1/auth/oauth` for the CBPay
  session. Full guide in [social login](https://docs.cbpayapp.com/en/guides/social-login).
- **New endpoints**: `POST /v1/auth/oauth` (unified login + registration),
  `GET /v1/auth/oauth/providers` (enabled providers, public),
  `GET/POST /v1/me/identities` and `DELETE /v1/me/identities/{provider}`
  (link/unlink providers from the session).
- **Integrates 2FA**: if the account enforces OTP on login, social login
  also returns `otp_required` + `pending_token`.
- **Multi-method**: one account can have a password and several providers;
  auto-linking by email only happens if the provider returns it verified.
- New error codes in the [catalog](https://docs.cbpayapp.com/en/errors): `invalid_provider`,
  `provider_not_configured`, `invalid_credential`, `email_conflict`,
  `identity_taken`, `last_login_method`.

**Fixed**

- The "Collection updated" stamp on the Postman page now correctly shows how
  long ago it was updated (it previously left an empty indicator).

### v1.24

**Added — OTP/2FA over SMS and WhatsApp**

- **Two-step verification for sensitive actions**: your operator can
  require a one-time code (over SMS or WhatsApp) before login, payouts,
  crypto withdrawals, transfers, banking operations, revealing a card,
  issuing API keys, adding members or changing the phone. Full guide in
  [security and 2FA](https://docs.cbpayapp.com/en/security-2fa).
- **New endpoints**: `POST /v1/otp/challenges` (sends the code),
  `POST /v1/otp/challenges/{id}/verify` (returns the single-use `otp_token`
  for the `X-OTP-Token` header), `GET /v1/otp/challenges` (+ detail) and
  `GET /v1/otp/settings` (your effective policy).
- **Two-step login**: with OTP active on `login`, `POST /v1/auth/login`
  returns `otp_required: true` + `pending_token`, and the session is issued
  at `POST /v1/auth/login/otp`.
- **User sessions only**: `pk_` API keys are exempt — your
  server-to-server integrations do not change.
- New error codes in the [catalog](https://docs.cbpayapp.com/en/errors): `otp_required`,
  `otp_invalid`, `phone_required`, `phone_binding_cooldown`,
  `too_many_attempts` and more.

### v1.23

**Documentation — person vs company and unified guides**

- **New [persons and companies](https://docs.cbpayapp.com/en/concepts/persons-companies) page**:
  ALL the differences between the two account types (wallets, cards,
  members, KYC/KYB) in a single table, with the errors each limit
  produces.
- **Cards guide reorganized by account type**: "Person account" and
  "Company account" tabs, each with its complete flow (first card,
  subsequent ones, and for companies both corporate and employee
  issuance) — no more assembling the flow from scattered notes.
- **Country examples back in their guides**: the per-corridor
  requests/responses for payouts and payins live INSIDE each product's
  guide again (one page per product, no jumping to a separate reference).
  Old URLs redirect.
- **Postman with live freshness**: the Postman page now shows how long ago
  the collection was updated (seconds/minutes/days), on top of the date
  and version.
- The compiled MD now includes the full endpoint reference and the
  documentation version.

### v1.22

**Documentation — full site redesign**

- **New navigation**: Getting started → Concepts → Integration flows →
  Products → Integration → Resources, with per-page icons and breadcrumbs.
- **New pages**: [environment and testing](https://docs.cbpayapp.com/en/environment-testing)
  (webhook tunnel for local dev + go-live checklist),
  [enabled services](https://docs.cbpayapp.com/en/concepts/services),
  [statuses and lifecycle](https://docs.cbpayapp.com/en/concepts/statuses) (including the failed
  payout `status_code` catalog),
  [movements and reconciliation](https://docs.cbpayapp.com/en/concepts/movements-reconciliation)
  and [integration flows](https://docs.cbpayapp.com/en/flows) with end-to-end diagrams.
- **Payouts and payins split**: general guide + country reference with the
  real request and response of every corridor.
- **Expanded guides**: quickstart closes the loop with webhooks; profile
  (`PATCH /v1/me`) and members with roles; complete idempotency endpoint
  table; webhook retry schedule; on-chain confirmation times; EUR banking
  accounts; banking errors in the catalog; FAQ with limits, cancellations
  and reconciliation.
- **Cards: when to send `cardholder`, clarified.** The guide and spec now
  explain that an account's **first issuance** creates and verifies the
  holder (full data + mandatory documents) and that **subsequent** cards
  reuse it with no data — the minimal example previously implied data was
  never required.

### v1.21

**Added**

- **`payin_rate` in `GET /v1/rates`**: each country now carries your two
  rates — `rate` for payouts (dispersals) and `payin_rate` for payins
  (fiat collections/deposits). Quoted = credited, always.

**Changed**

- **Payin pricing now works like payouts**: a payin's FX pricing lives in
  your `payin_rate` (the credit converts at exactly that rate) and the
  payin fee becomes a **fixed amount per operation** — no separate
  percentages. Each payin's `fx_rate` field records the rate applied. See
  [fees](https://docs.cbpayapp.com/en/concepts/fees) and the [payins guide](https://docs.cbpayapp.com/en/guides/payins).
- Credit conversions round down to the micro-USDT (debits keep rounding
  up), with at most 1 micro-USDT of difference.

**Documentation**

- **KYC/KYB: full identity field reference.** The `customer` object has
  always accepted many more optional fields than the examples showed
  (date of birth, nationalities, documents with issuing country, aliases,
  residences, company registry data…) and sending them makes the screening
  more precise. The [KYC guide](https://docs.cbpayapp.com/en/guides/kyc) now documents every field,
  with full-identity examples and the deduplication rule.

### v1.20

**Added**

- **Card catalogs**: `GET /v1/cards/catalog/occupations` and
  `GET /v1/cards/catalog/business-activities` (searchable with `?q=`) to
  populate pickers. When designating a person, `occupation` must be a
  catalog **code**; for a company, so must `kind_of_business`. An
  out-of-catalog value is rejected with `400 invalid_occupation` /
  `400 invalid_kind_of_business` before reaching the issuer. See the
  [cards guide](https://docs.cbpayapp.com/en/guides/cards).

### v1.19

**Added**

- **`GET /v1/services`**: effective map of the services enabled for your
  account (`payouts`, `payins`, `transfers`, `crypto`, `banking`, `kyc`,
  `cards`) — use it to decide what to show in your UI. Services are enabled
  per account according to your commercial agreement; when one is off, its
  actions answer the new `403 service_disabled` error (reads and money in
  flight are never blocked).

### v1.18

**Added**

- **Virtual and physical cards** that spend straight from the account's
  USDT balance, with no prefunding: every purchase is authorized in real
  time against the available balance and the card's limits. Persons: 1
  virtual + 1 physical; companies: unlimited, for the company or for
  designated persons (e.g. employees). New endpoints `POST/GET /v1/cards`,
  `GET/PATCH /v1/cards/{id}` (limits and freeze/unfreeze),
  `POST /v1/cards/{id}/activate|cancel|reveal` and
  `GET /v1/cards/{id}/transactions`. See the
  [cards guide](https://docs.cbpayapp.com/en/guides/cards).
- **New billable services** (fixed, configurable, can be 0):
  `card_creation_virtual`, `card_creation_physical`, `card_monthly` (with
  no balance the card is frozen — no debt) and `card_cancellation`.
- **New webhooks** `card_transaction` (authorized/annulled/adjusted) and
  `card_status_changed` (state changes, including automatic freezes).
- **New ledger movement types**: `card_debit`, `card_refund`, `card_fee`,
  `card_fee_refund`.

## v1.17 · 16 releases - July 7, 2026

### v1.17

**Added**

- **Chile: hosted payment page (`method: "fintoc"`)** on
  `POST /v1/payins`. The response carries a `payment_url` the payer opens
  to transfer from **any Chilean bank or wallet** (Banco Estado, Santander,
  Mach, Tenpo, Mercado Pago, among others); the deposit is detected,
  validated and credited automatically in USDT with the usual
  `payin_credited` webhook. Supports an optional `idempotency_key`: a retry
  returns the same payin and the same URL without opening a second payment
  session. See the [payins guide](https://docs.cbpayapp.com/en/guides/payins).

### v1.16

**Added**

- **`from`/`to` date filters on every list endpoint**: `/v1/movements`,
  `/v1/payouts`, `/v1/payins` and `/v1/crypto/transactions` now accept
  `from`/`to` (YYYY-MM-DD, UTC, inclusive), on top of the usual pagination
  (`page`, `page_size` up to 200). Invalid dates return
  `400 invalid_range`.
- **Query transfers**: `GET /v1/transfers` (list with pagination and date
  filters) and `GET /v1/transfers/{id}` — previously they could only be
  created.
- **List webhook subscriptions**: `GET /v1/webhooks/subscriptions`.
- **Idempotency on active collections**: `POST /v1/payins/collect` now
  requires `idempotency_key` (it executes a real charge; a retry never
  re-charges the payer). Same hardening for wallet creation (no double fee
  on retries) and admin adjustments.
- Uniform pagination added to `members`, `crypto/wallets`,
  `deposit-accounts` and (admin) `orgs`.

- **Account statement** (`GET /v1/reports/statement`): consolidates every
  movement of the period — payouts, payins, crypto, transfers and fees —
  into one auditable document with an exact accounting reconciliation
  (`opening + inflows − outflows = closing`, verified against the
  ledger). Three formats from the same endpoint: **JSON** for your web,
  **PDF** with CBPay branding and a multi-sheet **Excel** with numeric
  cells, filters and a movements sheet for auditors
  (`format=json|pdf|xlsx`, `lang=es|en`). The org admin can generate any
  of its accounts' statements. See the [guide](https://docs.cbpayapp.com/en/guides/statement).

### v1.15

**Improved**

- **Visual flow diagrams across the documentation**: the money map in the
  introduction (everything entering and leaving the USDT balance), the
  payout lifecycle with debit/hold/refund, the two-step QR flow, the four
  payin modes converging into the credit, crypto deposit and withdrawal,
  the full banking lifecycle, KYC states, webhook delivery and retries,
  and the idempotency decision rule ("which key do I retry with?").

### v1.14

**Changed**

- **New base URL: `https://api.qbank.cl/platform`** (previously
  `exchange.qbank.cl/platform`). The old domain keeps working as an
  alias, so no existing integration breaks — but use `api.qbank.cl` for
  everything new. All documentation, the spec and the Postman collection
  already point to the new URL.

### v1.13

**Added**

- **Banking**: real bank accounts for your account — receive, hold and
  send money over international banking rails (SEPA, SWIFT, ACH depending
  on the currency). 14 new endpoints under `/v1/banking/*`:
  - Banking profile: create, fetch, upload documents and submit for
    verification.
  - Accounts: open per currency, list and check live balances.
  - Beneficiaries: register, list and attach destination accounts.
  - Payments: quote (`prepare`, free) and execute `TRANSFER`/`WITHDRAW`
    with idempotency.
- New webhooks: `banking_customer_status_changed` and
  `banking_operation_status_changed`.
- New fees (fixed, configurable, refunded if the operation fails):
  `banking_customer`, `banking_account`, `banking_operation` — the
  `banking_fee` field on each response shows what was charged.
- Full [Banking guide](https://docs.cbpayapp.com/en/guides/banking) with the end-to-end flow and
  examples for every operation.

### v1.12

**Improved**

- **Fully localized API Reference**: titles, descriptions, fields and
  sidebar groups are now translated when browsing the documentation in
  Spanish (previously only the UI chrome switched languages).
- Payouts guide reorganized: Brazil PIX now lives only under
  "Examples by country" (the duplicated section was removed); QR stays as
  the single separate flow section since it is a distinct flow (scan +
  confirm).
- Webhooks: sample payload for **each of the 5 events**.
- Quickstart: registration examples for both person **and** company.
- **Postman collection expanded to 53 requests**: endpoints with several
  use cases now ship one request per case (a payout per country and
  method, payins per mode, person/company KYC, etc.), each with a
  ready-to-send body.
- **Payins guide restructured by country**, matching payouts: a corridor
  matrix with each country's mode plus Chile / Peru / Mexico / Venezuela /
  Bolivia / Brazil tabs with their complete examples.
- **New [FAQ page](https://docs.cbpayapp.com/en/faq)**: sandbox, initial funding, pre-payout cost
  estimation, rate guarantees, arrival times, safe retries, deposits
  without a reference and more — day-one questions answered inside the
  docs.
- Quickstart opens with the **key facts** table (base URL, auth header,
  slug, amount format, environment) and the `GET /v1/rates` response
  example with the cost-estimation formula.
- Payouts: response examples for the methods and banks catalogs, plus a
  status table with the effect on your balance. Payins: catalog response
  example with the meaning of `delivery`.

### v1.11

**Improved**

- **Complete per-use-case examples across the documentation**:
  - Payouts: an example for every country and method with its real
    `beneficiary` and response (Chile, Peru CCI + Yape, Mexico CLABE +
    debit card, Venezuela Pago Móvil + bank transfer, Bolivia ACH, Brazil
    PIX, Paraguay).
  - Payins: Bolivia and Brazil QR side by side, active collection `c2p`
    and `debito_inmediato` with the OTP response, dedicated deposit
    account.
  - KYC/KYB: person, company and minimal autofilled requests, with the
    screening, rescreening and monitoring (enable/disable) responses.
  - Transfers: by email, by `account_id`, company→person (payroll) and
    idempotent replay.
  - Crypto: person vs company wallet creation, and the
    `wallet_limit_reached` error.
  - API Reference: selectable named examples on every endpoint (10 payout
    corridors, 3 payin modes, person/company KYC…).

### v1.10

**Added**

- **Brazil (BRL) with PIX** documented for payouts and payins:
  - `pix` payout by key (CPF/CNPJ, phone, email or `evp` random key) via
    `POST /v1/payouts`.
  - Payout to a PIX QR (static or "copia e cola") via the
    `qr/scan` + `qr/confirm` flow with `country: "BR"`.
  - Payin with a dynamic PIX QR via `POST /v1/payins` (`method: "qr"`,
    `country: "BR"`), carrying the QR image and the "copia e cola" code.
  - Payin by announced bank transfer (`method: "bank_transfer"`).

Corridor enablement is gradual; the catalog (`GET /v1/payouts/methods`,
`GET /v1/payins/methods`) reflects availability at any given time.

### v1.9

**Added**

- **Every collection (payin) method now available through the API**:
  - `POST /v1/payins` now accepts `method`: `qr` (QR charge, as before) or
    `bank_transfer` (announce an incoming deposit and get the reference the
    transfer must include to be credited automatically).
  - `POST /v1/payins/collect` — active pull collection in corridors that
    support it (e.g. Venezuela `c2p` / `debito_inmediato`), with
    synchronous crediting; `POST /v1/payins/collect/otp` for the prior OTP
    when the method requires it.
  - `POST /v1/payins/deposit-accounts` — fixed dedicated deposit account
    (e.g. a Mexican CLABE) bound to your account: everything arriving to it
    is credited automatically. `GET /v1/payins/deposit-accounts` to list
    them.
- Full corridor and method matrix for payouts in the guide (Chile, Peru
  with `yape`, Mexico SPEI, Venezuela with `pago_movil`, Bolivia with `qr`,
  Paraguay).
- Venezuela (VES) joined the `GET /v1/rates` quotes.

### v1.8

**Added**

- **Bolivia QR payout**: pay any Bolivian collection QR in two steps —
  `POST /v1/payouts/qr/scan` (free, returns the recipient's data) and
  `POST /v1/payouts/qr/confirm` (charged like a regular payout: your rate +
  fixed fee, with a synchronous final result and automatic refund on
  failure).
- Bolivia (BOB) joined the `GET /v1/rates` quotes.

### v1.7

**Added**

- New **[Postman](https://docs.cbpayapp.com/en/postman)** page: official downloadable collection
  with all 25 endpoints, example bodies and pre-configured authentication.
  Regenerated with every API version.

**Changed**

- The Fees page and payout examples now reflect the current pricing model:
  payouts are charged **at your rate + a fixed fee per operation** (no
  separate percentage). Dispersing the equivalent of 100 USDT debits
  100 USDT plus your configured fixed fee.

### v1.6

**Improved**

- `GET /v1/rates` now returns **your account's own exchange rate** per
  country: the same rate your operations execute at
  (`local_amount / rate = USDT`), with no difference between what is quoted
  and what is charged.

### v1.5

**Removed (Breaking)**

- `GET /v1/crypto/deposit-address` (the alias deprecated in v1.4) was
  removed for good. Use `POST /v1/crypto/wallets` to create wallets and
  `GET /v1/crypto/wallets` to list them.

### v1.4

**Added**

- **Multiple wallets for companies**: company accounts can now create
  **unlimited wallets per network** (persons keep 1 per network).
- New endpoints: `POST /v1/crypto/wallets` (create a wallet, with an
  optional `label` to tell them apart) and `GET /v1/crypto/wallets` (list my
  wallets). Every creation bills the fixed `wallet_creation` fee when
  configured.
- New `422 wallet_limit_reached` error when a person tries to create a
  second wallet on the same network.
- Wallet responses now include `wallet_id` and `label`.

**Changed**

- The Crypto guide was reorganized into: **create wallet, view my wallets,
  deposit, transfer and movements**.
- `GET /v1/crypto/deposit-address` remains as a deprecated legacy alias:
  use the wallet endpoints instead.

**Fixed**

- Copy and translation polish in both languages; the movements table now
  includes the `wallet_creation_fee` and `wallet_creation_refund` entry
  types.

### v1.3

**Improved**

- Professional-grade API Reference: all 25 endpoints now include request and
  response examples for **every case** (success, idempotency replay, and
  each possible error with its real body), ready to try from the docs
  playground.
- The 5 webhooks are now documented inside the API Reference itself
  (standard OpenAPI Webhooks section), with schema and example payload for
  each event.
- Methods and banks catalogs documented with the system's real response
  shapes.
- `GET /healthz` endpoint documented (service status).
- The Crypto guide adds **"Wallet balance and activity"**: how to check your
  balance, on-chain activity with `tx_id`, and the accounting history.
- Brand-voice copy: the whole documentation now speaks as **CBPay** (it
  previously used generic wording like "your operator" or "the
  organization").
- Identity verification is now named **KYC/KYB** across the documentation
  (KYC for persons, KYB for companies).
- Internal transfers: explicitly documented that they work between **any
  combination** of accounts (person↔person, person↔company,
  company↔company) and are **always free**.

### v1.2

**Added**

- New `wallet_creation` fee service: the first creation of a deposit address
  on each chain may carry a fixed charge configured by CBPay
  (0 = free, the default). The `GET /v1/crypto/deposit-address` response now
  includes `creation_fee`, and the movements history adds the
  `wallet_creation_fee` and `wallet_creation_refund` entry types. Fetching
  an existing address remains always free; if creation fails, the charge is
  refunded automatically.
- New **Changelog** page (this page) with the version history of the API
  and documentation.

**Changed**

- The Crypto guide now has an explicit **"Create your wallet"** section
  explaining per-network creation (201 on first call with `creation_fee`,
  free 200 afterwards), and the API Reference renames the endpoint to
  "Create or get my wallet (deposit address)".

## v1.1 · 2 releases - July 6, 2026

### v1.1

**Added**

- Per-operation compliance fees: `compliance_person`, `compliance_company`,
  `compliance_rescreen` and `compliance_monitoring` (fixed per-call charge;
  0 = free). KYC responses now include `compliance_service` and
  `compliance_fee`.
- `POST /v1/kyc/rescreen` and `PATCH /v1/kyc/monitoring` endpoints
  (disabling monitoring is free). Both require a prior KYC (`409 no_kyc`).

**Changed**

- Official CBPay brand identity applied across the documentation.
- Administration documentation moved to CBPay's internal portal; this site
  now covers the account API only.

### v1.0

**Initial release**

- Public CBPay API documentation, bilingual (Spanish and English):
  authentication (JWT sessions and `pk_` API keys), USDT money model, fees,
  idempotency, multi-country fiat payouts, payins, internal transfers,
  crypto (on-chain funding and withdrawals), KYC, signed webhooks and the
  full error catalog.
- Interactive API Reference generated from OpenAPI 3.1.

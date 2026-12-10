# Open Questions & Deferred Decisions

Items below are **not** settled decisions. They are recorded so they are not
lost, and so that "known gap" is distinguished from "decided and accepted".
This file follows the distinction: known requirement / assumption /
recommendation / open decision.

## Resolved (kept for context)

These were open earlier and are now settled. They remain here so the history is
clear and so nobody re-opens them by accident.

- **VTiger endpoint correctness** — resolved: all calls use
  `env_config.vtiger_base_url`; create at `/create`, product lookup at `/query`,
  update at `/revise`. (See ADR-0005.)
- **Hardcoded CRM constants** — resolved: account and assigned user come from
  `api_customers` / `env_config`; bill/ship addresses come from the order
  payload. (See ADR-0005.)
- **`student_count` in the confirmation** — resolved: it is derived and the test
  order returned the correct count.
- **Dead code / paste artifacts in `Build SalesOrder`** — resolved in the code
  rewrite.
- **VTiger hold/paid status values** — resolved by ADR-0006: the order stays
  `sostatus: Created`; payment is tracked in `cf_1311`.
- **Card-on-file mapping** — resolved: `api_customers.stripe_customer_id` /
  `stripe_payment_method_id` are populated and a test-mode charge succeeded.
- **Production activation / stale published version** — resolved as a process
  rule by ADR-0007: Save → Publish → verify the version match.

## Open decisions

1. **Rejected-key behaviour (idempotency).** If a submission is rejected
   (validation failure), does its idempotency key stay claimed, or is it freed so
   the customer can resubmit the same `customerReferenceNumber` after fixing the
   order?
   - *Recommendation:* free the key on rejection but keep the rejection
     recorded for audit.

2. **Is `customerReferenceNumber` a trustworthy dedupe key?** It is
   client-supplied. If two genuinely different orders could share it, they would
   be collapsed into one.
   - *Recommendation:* also accept an explicit client `Idempotency-Key`, and/or
     add a CRM-side dedupe backstop.

3. **VTiger-side dedupe (backstop).** Put a deterministic external key on the
   SalesOrder and search-before-create, so VTiger (not n8n) enforces uniqueness.
   Makes the ADR-0002 race moot. Not decided.

## Known gaps

4. **Webhook authentication.** `POST /webhook/orders` is unauthenticated, as are
   `catalog.upsert` and `catalog.retrieve`. Only `catalog.admin` uses
   `headerAuth`. Must be addressed before any non-local exposure (header key
   and/or HMAC signature).

5. **Query escaping.** `Lookup Products` interpolates `productNumber` into the
   VTiger query. The value is regex-validated (`^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$`)
   but not escaped/parameterized. Low risk, still worth hardening.

6. **Price snapshot.** Prices are recomputed from the catalog on every attempt;
   no snapshot is stored. If the catalog changes between attempts, the same
   logical order prices differently, and nothing records the agreed price.

7. **Catalog/config storage.** `catalog_json` and `env_config` live in n8n Data
   Tables. Durable, schema-versioned storage with price effective-dates may be
   warranted later.

8. **`catalog.admin` CORS.** `allowedOrigins: '*'` on authenticated endpoints.

9. **Async payment outcome.** With `capture_method=automatic`, a payment can
   still return `processing`. A Stripe webhook
   (`payment_intent.succeeded` / `payment_intent.payment_failed`) is needed to
   record the final outcome and to reconcile.

10. **Stripe idempotency window.** Stripe idempotency keys expire (~24h).
    Retries beyond that window rely on the ADR-0002 marker; confirm the marker
    outlives the retry horizon.

11. **`customerno` does not persist.** `Build SalesOrder` sends
    `customerno: order_id`, but VTiger stores `""`. The external order id is
    recoverable only from `subject` and `vtiger_purchaseorder`. Decide whether
    to fix the field/API usage, use another field, or document the workaround.

12. **Payment-field ownership / dual writers.** A legacy Zapier/VTiger
    automation writes payment comments (e.g. "payment collected by online
    store") on older orders. Decide whether it must exclude
    `cf_843 = "API Order"`, so it cannot overwrite payment fields set by
    `Mark SO Paid`.

13. **`cf_1448` has no Stripe option.** The Customer Payment Method picklist
    contains PayPal/Wire/ACH/Quickbooks/Shopify Payments/etc. Add a
    `Stripe (CC)` (or `FBT API`) value, or leave the field blank for API orders.

14. **Per-line Job Name completeness.** The input JSON may omit `jobName` on
    some lines (observed on lines 2–3 of the test), yielding only the product
    short description. Decide whether `jobName` is required per line or define a
    fallback. The header-level `cf_salesorder_jobname` is currently not set.

15. **API delete permission.** The integration user cannot delete SalesOrders
    (HTTP 412/403). Use the VTiger UI / Recycle Bin, or `revise` to `Cancelled`.
    If programmatic deletion is required, grant Delete on SalesOrder (and its
    line items) to the API user.

16. **`revise` clears `cf_salesorder_usecustomershippingaccount`.** Always
    include it in the revise element when updating a paid order. (Recorded in
    ADR-0005.)

17. **Stripe live rollout.** Testing used a restricted test key (`rk_test_`).
    Before production: switch to live credentials, verify webhooks, and decide
    live-charge handling (declines, `authentication_required`).

## To-do

- **Operational alert channels — blocked on business input (2026-11-17).**
  The workflows record failures in `order_ledger` (`last_error_code`, `status`)
  but do not send human notifications yet. Business needs to provide the alert
  recipients and channel(s): email addresses (SMTP), Slack channel/webhook, or
  an incident API.

  Alert points to wire once available:

  - `Mark SO Paid` failure (`CRM_MARK_PAID_FAILED`) after
    `Respond Created (CRM Pending)`.
  - `Build Confirmation` failure after a successful charge
    (`Response Created (Fallback)`).
  - Unknown ledger status (`Respond Ledger Unknown`).
  - Stale claim reclaim / repeated claim loss.
  - CRM in-doubt (`CRM_UNKNOWN`) and CRM transient-retry exhaustion.
  - Payment `PAYMENT_UNKNOWN` / `PAYMENT_PENDING` reconciliation.
  - Upload failures (`upload_status = FAILED`).

  Requirements: one channel is enough; wire the alert after the webhook
  responder so it cannot block the HTTP response; set
  `On Error → Continue`; include execution ID, `order_id`,
  `customer_reference_number`, `salesorder_no`, `last_error_code`, and
  `requestId`; dedupe per `idem_key`/`order_id`. Optionally implement a
  `notify.ops` sub-workflow so the channel can be changed in one place.

  Until configured, someone must monitor `order_ledger.last_error_code` and
  non-terminal statuses; otherwise these failures are silent.

# Pilot Readiness — letting 1–2 customers test

Dec 2, 2026 · companion to `FBT-API-n8n-Remediation-Plan.md`

- **Goal:** a customer can submit orders through the API for a bounded trial, safely, and
  you can see and fix anything that goes wrong.
- **Not the goal:** the remediation plan's architecture work. No Postgres, no ledger
  migration, no responder refactor, no outbox. Those are a later project.
- **Stack frozen:** SQLite + Data Tables, current workflow topology, `order.stale_reclaim`
  stays (it is your only crash recovery).
- **Status:** draft — nothing changed yet.

---

## 1. What I found in the current instance

This is not generic advice; it is your data as of today.

**Customers configured: 2**

| Customer | Active | Stripe customer | Card on file | VTiger account | VTiger contact | Upload dest |
| --- | --- | --- | --- | --- | --- | --- |
| `BUSR-380668` Busright | yes | **missing** | **missing** | yes | **missing** | yes |
| `TEST-906907` Test Only Org | yes | yes | yes | yes | yes | yes |

The real customer **cannot pay today** — the first order returns `402
PAYMENT_METHOD_MISSING`. Busright is also missing `vtiger_contact_id`, and
`vtiger_assigned_user_id` only works because it falls back to `env_config`.

**Ledger: 28 rows, 7 not terminal**

| Order | Status | VTiger SO | PI | Last error | Age |
| --- | --- | --- | --- | --- | --- |
| TS-20261119-Y1IR88 | PAYMENT_UNKNOWN | SO5368 | none | `http_400` | Nov 19 |
| TS-20261119-T4BT5E | PAYMENT_UNKNOWN | SO5366 | none | `parameter_missing` | Nov 19 |
| TS-20261119-DHAC2J | PAID | SO5369 | yes | `CRM_MARK_PAID_FAILED` | Nov 19 |
| TS-20261119-BLJR71 | PAID | SO5370 | yes | *(empty)* | Nov 19 |
| TS-20261119-AMZ8QG | FAILED_CRM | none | none | `CRM_ERROR` | Nov 19 |
| TS-20261202-E5DQMH | PAID | SO5415 | yes | *(empty)* | today |
| TS-20261202-IHW27M | SO_CREATED | SO5413 | none | *(empty)* | today |

Three things follow from this:

1. **Charged-but-not-completed is already happening.** Two orders from today are `PAID`,
   have a real SalesOrder and a PaymentIntent, and never reached `COMPLETED`. Their
   executions report **success** and the ledger records **no error**. So the ledger is not
   a trustworthy mirror of the execution, and nothing reconciles the two. That is a
   pilot blocker in itself: a customer can be charged and get no terminal state.
2. **`PAYMENT_UNKNOWN` is a dead end.** Routing sends it to `202 pending` forever. Both
   existing rows have **no PaymentIntent id**, so they cannot be reconciled. Without an
   admin action, that `customerReferenceNumber` is permanently burned.
3. **The pilot is closer than it looks** — `TEST-906907` is fully configured and the happy
   path works (21 completed orders). What is missing is failure handling and one
   customer's config.

---

## 2. Blockers — must clear before a customer touches it

### B1. Drain the ledger (and decide what to do with the 7 rows)

You cannot tell a customer "this order is fine" while the ledger has charged orders in
limbo. Triage each row first (§6). Decide before the pilot: `PAID` and `SO_CREATED` rows
get resolved or explicitly marked abandoned; the two unreconcilable `PAYMENT_UNKNOWN`
rows get closed out.

### B2. Close the "charged but never completed" hole

Two changes, both small:

- When `Mark SO Paid`, `Call 'order.files'` or `Build Confirmation` fails, **write
  `last_error_code` and keep the row recoverable** — today `Response Created (Fallback)`
  returns a response but records nothing, so the row sits `PAID` with an empty error.
- Make the fallback response say what actually happened (`crm_status`, `files_status`) so
  the customer is not told "paid" and left waiting.

### B3. Give `PAYMENT_UNKNOWN` an exit

Add a tiny `order.admin.resolve` workflow (manual trigger, auth'd) that moves a row to
`PAYMENT_FAILED` (so the customer can retry with a new attempt) or `COMPLETED`, and logs
who did it. Without this, any bad request burns a reference number permanently.

### B4. Error workflow with somewhere to look

`settings.errorWorkflow` is unset, so a throw returns n8n's generic 500 and a row can sit
`PROCESSING`. Add an Error Trigger workflow that marks the row by `execution_id` and
writes an alert row. There is no SMTP configured — for a pilot, a `pilot_alerts` Data
Table plus a daily check is enough. Do not block on the business alert-channel decision.

### B5. Bound the outbound calls

`Create Payment` and `Lookup Products` have **no timeout**; n8n defaults to 300 s. A slow
Stripe call hangs the request for five minutes, the client gives up and retries, and the
first run eventually finishes — which is exactly the confusion that produced the
`PAYMENT_UNKNOWN` rows. Set Stripe ~25 s, lookup ~20 s, and `maxTries=1` on `Create
Payment` (three retries on a decline just delays the 402).

### B6. Config: the pilot customer must be able to pay

For Busright (or whichever customer goes first):

- Stripe customer + payment method on file → populate `stripe_customer_id`,
  `stripe_payment_method_id`.
- `vtiger_contact_id` set or confirmed optional; `vtiger_assigned_user_id` set explicitly
  rather than relying on the global fallback.
- Catalog covering the SKUs they will test with; `upload_destination` pointing at a
  **test** Drive folder.
- An API key issued, with the hash provisioned per `docs/how-to/test-api-key.md`.

### B7. Decide the exposure path

Customers cannot reach `localhost:5678`. Pick one: Zuplo (the setup doc already exists),
a Cloudflare tunnel, or a VPN for the trial. This is the item most likely to be
underestimated — TLS + key handling + a stable URL is a half-day, and it is non-negotiable
once the API is off your machine.

---

## 3. The Stripe-mode decision drives everything

| | **Test mode** (recommended for the trial) | **Live mode** |
| --- | --- | --- |
| Money at risk | none | real charges |
| 7.25% CA tax | tolerable; note it to the customer | **must be confirmed** before the first order |
| Amount reconciliation (SO total vs charge) | skip | **required** |
| Lost-update fencing | skip (see §4) | should add |
| Effort | ~3 days | ~5–6 days |

Recommended: run the trial on Stripe **test** keys. The customer can exercise the full
integration without money moving, and the tax/pricing questions stop being financial.
If the business insists on real orders, the two "required" rows above come back into
scope and the estimate grows.

Note: Stripe credentials are per-instance in n8n, not per-customer. You cannot mix test
and live for different customers in one instance. Pick one for the trial.

---

## 4. Explicitly deferred (and why that is safe at this volume)

| Deferred | Why it is acceptable for a trial |
| --- | --- |
| Postgres / Data Table → Postgres | Separate project. No unique constraint means the claim race remains, which ADR-0002 already accepts at < 50 orders/day. Retries seconds apart are handled by the marker. |
| Fencing terminal writes (F1) | The realistic lost-update outcome is a downgrade to `PENDING`/`UNKNOWN`, which routes to `202` — no charge. The dangerous case (overwriting `PAID` with `PAYMENT_FAILED` to trigger a new attempt) needs a decline on a PaymentIntent that succeeded, which Stripe will not produce. Documented risk, closed by the Stripe idempotency key. |
| One responder / stage contract | Cosmetic. Fix the one broken responder (B5/§5) and leave the rest. |
| Outbox for Drive/CSV | Keep the current inline behaviour; file failures will be visible in `upload_status` once B2 lands. |
| `GET /orders/{id}` | **The retry is the status endpoint.** A repeat with the same `customerReferenceNumber` returns the stored response (`replayed: true`). Tell customers to poll that way. |
| Merge auth / validate / build | Refactor. No pilot value. |
| Amount reconciliation | Deferred only if test mode. Becomes a blocker in live mode. |

---

## 5. Small fixes worth doing anyway (cheap, ~half a day)

1. `Respond Payment Pending` — `status: 'PAYMENT_UNKNOWN' ? … : …` always returns
   `payment_unknown`. Use `$json.status`.
2. `maxTries=1` on `Create Payment`; timeouts per B5.
3. Delete the 5 unreachable nodes (`Students`, `Create CSV Data File`, `Build Uploads`,
   `Upload to Drive`, `Anything to upload?`) so nobody debugs dead code during the trial.
4. Pin `Hash API Key` / `Hash Request` to `SHA256` / `hex` so a node-version change cannot
   silently break auth mid-trial.
5. Mark all workflows' `settings.errorWorkflow` (B4).

---

## 6. Runbook: triage a non-terminal row

Look up the row by `customer_reference_number` or `order_id` in `order_ledger`, then:

| Status | Meaning | Action |
| --- | --- | --- |
| `COMPLETED` | done, response stored | none |
| `PAID` | charged, post-payment path did not finish | Ask the customer to retry the **same** reference — routing resumes post-payment. If it sticks, check `Mark SO Paid` / `order.files`. Record the reason. |
| `SO_CREATED` | SO exists, no payment attempt finished | Check the card config (B6), then retry the same reference. |
| `PAYMENT_FAILED` | decline recorded | Customer retries after fixing the card; attempt increments automatically. |
| `PAYMENT_UNKNOWN` | no trustworthy outcome | Look up Stripe by `metadata[order_id]`. If a PI exists: reconcile. If none (the two rows today): use `order.admin.resolve` to move to `PAYMENT_FAILED` so the reference is usable again. |
| `FAILED_CRM` | VTiger rejected | Fix the field/config, then retry the same payload. |
| `CRM_UNKNOWN` | VTiger outcome unknown | Query VTiger for the SO. Adopt it or cancel it; do not create a second one. |
| `PROCESSING` > 10 min | execution died | `order.stale_reclaim` will take over on the next retry; if not, resolve manually. |

**Retiring test SalesOrders:** the API user cannot delete. Use `revise` to
`sostatus: "Cancelled"`, or delete in the VTiger UI (soft delete). Tell the customer which
SOs were test orders, or point them at a test account.

---

## 7. Customer test script

Give this to the pilot customer; it doubles as your acceptance run.

1. **Happy path** — one line, no artwork. Expect `201`, `order_id`, `salesorder_no`.
   Verify one SO in VTiger and one folder/CSV in the test Drive folder.
2. **Idempotent retry** — resend the identical body with the same
   `customerReferenceNumber`. Expect `200` with `replayed: true` and the **same**
   `order_id`; verify **no second SO** in VTiger.
3. **Key reuse** — same reference, different line items. Expect `409
   IDEMPOTENCY_KEY_REUSED`.
4. **Validation** — omit `shipping.state`. Expect `422` with a `details` array.
5. **Unknown SKU** — expect a `422`/pricing error, not a 500.
6. **Decline** — test card `4000000000000002`. Expect `402`; the SO stays `Created`; retry
   after switching the card resumes payment without a second SO.
7. **Artwork** — `multipart/form-data` with the `artWork` part. Expect `201` and the file
   in Drive.
8. **Concurrency** — fire two identical requests at once. Expect one `201`, the other
   `202`/`200` in-progress or replay; still exactly one SO and one charge.

---

## 8. Effort

Your time, assuming test mode and one customer:

| Work | Days |
| --- | --- |
| B1 drain the 7 rows + runbook | 0.5 |
| B2 close the "paid but not completed" hole | 1.0 |
| B3 `order.admin.resolve` | 0.5 |
| B4 error workflow + `pilot_alerts` | 0.5 |
| §5 cheap fixes (ternary, timeouts, dead nodes, pin crypto) | 0.5 |
| B6 customer config (Stripe + VTiger + catalog + key) | 0.5 + external waits |
| B7 exposure (Zuplo/tunnel + TLS) | 1.0 |
| Test script authoring + one full pass | 0.5 |
| **Total** | **~5 days** |

If you start with `TEST-906907` only (already configured), B6 and B7 can slip and the
engineering work is **~3 days**. Add **1–2 days** if the trial must run in live mode
(amount reconciliation + tax confirmation).

External dependencies that can stall you: Stripe customer/payment-method setup, VTiger
contact/assigned-user config, a test Drive folder, and DNS/TLS for the exposure path.

---

## 9. Definition of ready

- [ ] Ledger has zero unexplained non-terminal rows from before the trial
- [ ] Every pilot customer has card, VTiger account + contact, upload destination, catalog, API key
- [ ] A forced failure produces an error-workflow alert and a marked row
- [ ] Stripe and lookup calls have timeouts; a simulated hang yields `PAYMENT_UNKNOWN` in < 30 s
- [ ] `PAYMENT_UNKNOWN` has a working exit (`order.admin.resolve`)
- [ ] Test script §7 passes end-to-end on the pilot customer
- [ ] Customer has the API docs, their key, and the test script
- [ ] Someone is on point to check `order_ledger` and `pilot_alerts` daily
- [ ] The customer has been told the tax caveat (CA 7.25% only) if they ship outside CA

---

## 10. Summary

Do not start the remediation plan. Do five days of work instead: drain the ledger, close
the charged-but-not-completed hole, give `PAYMENT_UNKNOWN` an exit, add an error workflow,
bound the timeouts, and finish the pilot customer's Stripe/VTiger/exposure config. Run the
trial on Stripe test mode. Everything else in the remediation plan — Postgres, fencing,
one responder, outbox — stays deferred and is not needed to let a customer test.

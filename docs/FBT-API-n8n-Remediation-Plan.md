# FBT Order API — Remediation Plan

Dec 2, 2026 · response to `FBT-API-n8n-Implementation-Review.md`

- **Status:** Draft for review — no workflow changes made
- **Sequencing note:** the customer-trial milestone is carved out in
  `Pilot-Readiness.md`. That document supersedes the phases below until the trial is
  over; this plan resumes afterwards.
- **Scope:** the 8 published workflows (`order.submit_v2`, `order.process`, `order.pay`,
  `order.files`, `order.stale_reclaim`, `csv.write_line_item`, `api.auth.gate`,
  `api.authorize`), the ledger, and the go-live gates
- **Complements:** ADR-0002 (idempotency store), ADR-0004 / ADR-0006 (charge-last),
  ADR-0005 (SalesOrder contract), `salesorder-migration-recommendations.md` §7–8
- **Supersedes nothing.** Two recommendations here would become new ADRs (0008 ledger,
  0009 tax) before implementation.

---

## 1. Verdict

**I agree with the review's diagnosis. Of its seven bugs I confirm four outright (1, 2, 6,
7), accept the defect but not the fix on one (5), and reject two — one is factually wrong
(3) and one is a settled ADR rather than a bug (4). Of its six prescriptions I agree with
five, two of them with meaningful refinements, and one only in part.** The disagreements
matter because two of them would, if implemented as written, leave (or introduce)
correctness bugs.

The review is strongest where it is concrete: the node counts, the dead branches, the
duplicated validation and the responder proliferation are all real and all verified
below. It is weakest on *severity ordering*: it leads with node count, but the two most
dangerous defects in the workflow are in the ledger and the money path, and the review
either under-rates them or misses them entirely (§3).

| Review item | My position | Why |
| --- | --- | --- |
| Bug 1 — `Respond Payment Pending` ternary | **Agree, confirmed** | Literal string is always truthy |
| Bug 2 — no error workflow | **Agree, confirmed** | `settings.errorWorkflow` absent; add detail in §4.3 |
| Bug 3 — "hash defaults to MD5" | **Disagree — factually wrong** | n8n 2.41.4 Crypto v2 defaults to **SHA-256**, and the provisioning doc already hashes with `openssl -sha256`. Keep the hardening, drop the bug claim |
| Bug 4 — SO created before charge | **Disagree with framing** | This is ADR-0004 (Accepted) + ADR-0006, with a costed rationale. It is a *trade-off*, not a bug. The real gap is the missing operational closure (§5.2) |
| Bug 5 — CA tax hard-coded | **Agree on the defect, disagree on the fix** | Tax is a function of ship-to jurisdiction and nexus, not of customer |
| Bug 6 — dead nodes / old workflows | **Agree, confirmed** | 5 unreachable nodes in v2; 4 dead legacy workflows + `catalog.admin` (inactive, keep) + 1 unrelated |
| Bug 7 — duplicated validation | **Agree, mostly confirmed** | Empty-body guard runs twice and address validation twice; there is no empty `if` node |
| Plan 1 — Postgres ledger | **Agree, stronger reason** | Not for node count: the invariants cannot be expressed on Data Tables |
| Plan 2 — drop `order.stale_reclaim` | **Agree at this volume, refine** | Replace with a reconciler that *resolves*, not just reports |
| Plan 3 — respond before files finish | **Agree on the boundary, not the mechanism** | "n8n keeps running after Respond" is not durable. Use an outbox |
| Plan 4 — one error + one success responder | **Agree, go further** | One Respond node, domain outcomes not `http_status` |
| Plan 5 — merge auth subworkflows | **Agree** | 17 nodes → ~5 |
| Plan 6 — merge validate/build/pricing | **Agree, with a test harness** | Consolidating untested JS makes the untested surface bigger, not smaller |

### The five things to do first (if nothing else)

1. **Fence the ledger writes.** Terminal updates match on `idem_key` only, so a late
   execution can overwrite `PAID`/`COMPLETED`. This defeats the whole claim design (§3 F1).
2. **Implement the amount reconciliation or delete the `AMOUNT_MISMATCH` state.** Today
   it is advertised in the response contract and can never occur, while tax is computed
   independently in two nodes (§3 F2).
3. **Bound every outbound timeout** so "unknown" is a real, reachable outcome, and stop
   `retryOnFail=3` on the Stripe decline path (§3 F3).
4. **Add the error workflow** (review bug 2) and a stopgap alert sink so failures are not
   silent while the channel decision is blocked.
5. **Fix the `Respond Payment Pending` ternary** (review bug 1) — one-line change.

---

## 2. What I verified

Claims in the review were checked against the exported JSON in `workflows/` and the
running n8n 2.41.4 container, not taken on trust.

| Claim | Result | Evidence |
| --- | --- | --- |
| 8 published workflows, 202 nodes | **True** | Active workflows sum to exactly 202 nodes |
| `order.submit_v2` = 101 nodes | **True** | 30 Respond, 20 Code, 17 If, 16 Data Table, 5 Execute Workflow, 4 Switch |
| Switches with 12 / 8 / 8 outputs | **Close** | Actually 11 / 8 / 7 (`Route Ledger`, `Payment Outcome`, `Stale Outcome`); plus a 2-output `File Outcome` |
| `Respond Payment Pending` always returns `payment_unknown` | **True** | `status: 'PAYMENT_UNKNOWN' ? … : …` — the condition is a string literal |
| No error workflow | **True** | `settings` = `{executionOrder, binaryMode}` only |
| `order.stale_reclaim` = 24 nodes | **True** | 24 nodes, 7 switch outputs |
| CA tax 7.25% in two Code nodes | **True** | `Compute Tax` (`TAX_RATE = 0.0725`) and `Build SalesOrder` (`tax4: '7.25000'`) |
| Dead nodes `Students`, `Create CSV Data File → Build Uploads → Upload to Drive` | **True** | 5 nodes unreachable from `Webhook` |
| Empty-body and address checks run twice | **True** | `Validate Input` *and* `Build Context`; `Validate Input` *and* `Build SalesOrder` (`REQUIRED`) |
| "Empty validation `if` in Build Context" | **No such node** | No If node has empty conditions; the duplicate is a `throw` in code |
| Crypto hash defaults to MD5 | **False** | Crypto v2: `action=hash`, `type=SHA256`, `encoding=hex`. `docs/how-to/test-api-key.md` hashes with `openssl dgst -sha256`, so stored hashes already match |
| Identity overrides body `customerId` | **True** | `Build Context`: `b.customerId = cust.customer_id` |
| Claim happens before CRM, after validation | **True** | `Route Ledger → new → Check Upload Destination → … → Claim Ledger → Create SalesOrder` |
| Stripe idempotency key includes attempt | **True, and the attempt does increment** | `Prepare Payment Context` increments only on `PAYMENT_FAILED` |

---

## 3. What the review missed

Ordered by severity. F1 and F2 are the two I would block a production go-live on.

### F1 — Terminal ledger writes are unguarded (lost update) · **High**

Every terminal writer in `order.pay` and `order.submit_v2` matches on `idem_key`
alone:

```
Record Paid / Record Payment Failed / Record Payment Pending / Record Unknown /
Record Error / Record Transport Unknown / Record Completed   → filters: [idem_key]
```

The heartbeat + owner check protects only the window **before** payment. Once
`order.pay` starts, two executions can both hold the same key, and the last write
wins. Concrete failure:

1. Execution A claims, creates the SO, charges, writes `PAID`.
2. n8n is slow; a retry arrives, sees `PROCESSING`, and (if the reclaim path fires)
   takes over.
3. A's HTTP call finally returns `PAYMENT_UNKNOWN` and writes it — **overwriting `PAID`.**
   The customer is charged, and the ledger says the outcome is unknown.

The same shape lets a stale execution overwrite `COMPLETED`. This is the exact class of
bug ADR-0002's claim-first design exists to prevent, and the hand-rolled
race/heartbeat/re-read machinery does not close it.

**Fix:** a **fencing token**. `Claim`/reclaim returns a `claim_token`; every subsequent
update carries `WHERE idem_key = $1 AND claim_token = $2 AND <expected state>` and
checks the affected row count. A loser gets 0 rows and must re-read. This is ~1 column
and ~6 `WHERE` clauses, and it is what makes the "exclusive consumer" story true. It
should be in the Postgres migration, not deferred with it.

**Caveat on Data Tables.** The n8n row-update node *looks* like it can do this: it accepts
multiple filter conditions and emits one item per updated row. But on SQLite
(`DB_TYPE=sqlite`, the current setup) the implementation pre-selects the matching rows,
runs the `UPDATE`, then re-selects by the pre-read ids — the returned rows are **not** the
rows the `UPDATE` actually changed. On Postgres the repository uses
`UPDATE … WHERE … RETURNING`, which is exact. So a conditional update is a real CAS only
once n8n itself runs on Postgres. That is a ~1.5-day infra change with no workflow edits,
and it is the cheapest route to a trustworthy F1 fix (§10).

### F2 — `AMOUNT_MISMATCH` is a dead state, and nothing reconciles the amount · **High**

`AMOUNT_MISMATCH` is read in `Route Ledger` and handled in `Respond Order Failed`, but
**no node ever writes it.** There is no code anywhere that reads the created
SalesOrder's total and compares it to the amount that will be charged. The response
contract advertises a safety net that does not exist.

This matters because the amount is computed **twice, independently**:

- `Compute Tax` → `total_with_tax_cents` → stored on the ledger → charged via Stripe.
- `Build SalesOrder` → `hdnTaxType: 'group'`, `tax4: '7.25000'` → VTiger computes its own
  total.

`Compute Tax` applies the rate per line and rounds **the sum**; VTiger group tax rounds
**per line** (verify via `/describe` and a live order). If those disagree by a cent, the
customer is charged an amount that does not match the SO — and nothing detects it.

**Fix, two parts:**

1. **One tax source.** Compute once, store the breakdown, and send VTiger the *computed*
   tax amounts, not a rate it recomputes. Prefer explicit `hdnTaxType` values plus
   line tax fields over letting two systems do arithmetic.
2. **Actually reconcile.** After `Create SalesOrder`, `retrieve` the SO total, compare to
   `amount_cents`; on mismatch set `AMOUNT_MISMATCH`, **do not charge**, return `409`
   with `order_id`. This is a ~5-node addition and it protects you from every future tax/
   pricing mistake, not just this one.

### F3 — Outbound calls have no bounded timeout; Stripe is retried on decline · **Medium-High**

| Node | Timeout | Retry |
| --- | --- | --- |
| `Lookup Products` | none | none |
| `Create Payment` | **none** | `retryOnFail=true, maxTries=3` |
| `Create SalesOrder` | 60 s | none |
| `Mark SO Paid` | 15 s | `retryOnFail=true` |

Two problems:

- **No timeout ≠ unknown.** AGENTS.md is explicit: a timeout must never be read as
  failure. But without a *bounded* timeout the workflow cannot reach its own
  `PAYMENT_UNKNOWN` branch — it just hangs, holding the HTTP request and a `PROCESSING`
  row. n8n's default HTTP timeout is 300 s, far beyond any client's patience. Set Stripe
  to ~20–30 s and VTiger to ~15–30 s so the documented unknown→retry path actually runs.
- **Three retries on a card decline** replays the same failed PaymentIntent (safe,
  because the key is stable) and triples the latency before the customer sees `402`. Set
  `maxTries=1` on `Create Payment`; the *caller-facing* retry is the idempotent one.

### F4 — Price snapshot: the charge is frozen, the response is not · **Medium**

`Claim Ledger` stores `amount_cents = total_with_tax_cents`, and `Prepare Payment Context`
charges from the **stored** amount — good. But on a `PAYMENT_FAILED` resume, `Process
Order` re-runs against the **live catalog**, and `Build Confirmation` builds the response
from those live prices. A catalog edit between the first attempt and the retry produces a
response whose line items do not sum to the amount charged. The request hash does not
catch it, because pricing is server-side and not in the hash.

**Fix:** snapshot the priced lines on the claim row (`pricing_json`), and use the snapshot
for the charge, the VTiger element, the response — and any later replay. This also
closes `OPEN-QUESTIONS §6`.

### F5 — "Respond, then keep working" is not durable · **Medium (design)**

The review's plan 3 relies on n8n continuing to execute after `Respond`. That is true
while the process lives; it is not true across a restart, a deploy, an execution
timeout, or a worker crash. Drive folder creation, one CSV per line and artwork upload
would then be silently lost — with no redelivery, because `order.stale_reclaim` is being
deleted at the same time.

**Fix:** an **outbox**. On `COMPLETED`, set `files_status = 'PENDING'`; a scheduled
worker drains pending rows with its own idempotency (search-by-name before create,
store `drive_folder_id` before uploading). The response carries `files_status`, and the
three "Created (… Pending)" variants collapse into one shape. This is the same design
the review wants, made recoverable.

Note the synergy: F1's fencing token and the outbox give you exactly the "exclusive
consumer with redelivery" the review mentions — built on Postgres, not on a spreadsheet.

### F6 — Dedupe has a single point of failure · **Medium-High**

The ledger is the *only* dedupe mechanism, and the VTiger-side backstop is unavailable
because `customerno` does not persist (`OPEN-QUESTIONS §11`). So if the ledger is lost,
restored from an old backup, or a migration drops a key, the system will happily create a
second SalesOrder for the same reference. Moving to Postgres improves durability but does
not remove the single point of failure — and the **migration itself is the riskiest
moment** (see §8, Phase 1).

**Fix:** make the SO externally identifiable and search-before-create: verify the external
key field via `/describe`, then query VTiger for `account_id + external key` before
`/create`. Cheap, and it makes VTiger enforce uniqueness the way `salesorder-migration-
recommendations.md §7.5` already recommends. Until then, treat the ledger as
*correctness-critical* data: back it up, and test the restore.

### F7 — Auth hardening beyond the hash type · **Low-Medium**

- The hash type is implicit. It happens to be correct today; a node-version change could
  change it silently and break every customer at once. Pin `type: SHA256`,
  `encoding: hex`.
- Plain SHA-256 is unsalted. With 32-byte random keys that is acceptable; with any
  human-chosen or low-entropy key it is not. `key_prefix` is computed but unused — look
  up by prefix first, then compare, so rotation is possible without scanning every row.
- `OPEN-QUESTIONS §4` (unauthenticated `catalog.*`), §8 (`allowedOrigins: '*'`) and the
  absence of TLS in front of `:5678` are go-live gates. A simplification push must not
  let these slip.

### F8 — The audit trail disappears · **Medium**

n8n's execution history is pruned by default; there is no `order_events` table. The
ledger keeps only the *current* status, so you cannot answer "what happened to this
order". `requestId` is generated but not propagated to Stripe metadata (only `order_id`
is) or VTiger, which makes reconciling `PAYMENT_UNKNOWN` harder than it needs to be.

**Fix:** append-only `order_events` (transition, external call, outcome), add
`request_id` to Stripe metadata, and expose an authenticated
`GET /orders/{order_id}` so clients can poll instead of re-submitting. The read endpoint
is the cheapest way to remove pressure from the retry path.

### F9 — Housekeeping and blast radius · **Low**

- 5 unreachable nodes in v2 (confirmed), 4 legacy workflows, plus an **unrelated**
  workflow (`NFC News Summary`) living in the same project and sharing credentials. That
  is a blast-radius problem, not just clutter.
- `order.submit_v2_backup` (54 nodes) duplicates the old ledger logic and could be
  activated by mistake.
- `docs/` and `re3.json` are untracked; `re3.json` contains a `credentials` block. Decide
  what is committed. The ADRs and this plan should be in git.
- There are **no tests** — `salesorder-migration-recommendations.md §8.7` already calls
  the golden fixture "the piece the POC lacks entirely". Consolidating four Code nodes
  into one (plan 6) without a fixture makes the untested surface bigger.

---

## 4. Adopted changes, refined

### 4.1 One responder, one envelope

The review says "one error responder and one success responder" and has each stage return
`{ok, http_status, code, message, retryable}`. Two refinements:

- **One Respond node, not two.** With `responseMode: responseNode`, a second responder
  firing in the same execution is an error. Wire every terminal branch into one
  `Build Response` → one Respond. Mutually-exclusive branches make it safe; two nodes
  make it fragile.
- **Stages must not emit `http_status`.** That is an API concern leaking into
  orchestration (AGENTS.md: *separate API concerns from workflow orchestration*). Stages
  return a domain outcome; the edge maps outcome → status in **one table**.

Outcome → status map (the single source of truth):

| Outcome | HTTP | `error.code` | Retryable |
| --- | --- | --- | --- |
| `created` | 201 | — | — |
| `replayed` | 200 | — | — |
| `validation_failed` | 422 | `INVALID_ORDER` | no |
| `unauthorized` | 401/403 | `UNAUTHORIZED` | no |
| `no_payment_method` | 402 | `PAYMENT_METHOD_MISSING` | no |
| `payment_declined` | 402 | `PAYMENT_DECLINED` | no |
| `payment_pending` | 202 | `PAYMENT_PENDING` | yes (`retry_after`) |
| `payment_unknown` | 202 | `PAYMENT_UNKNOWN` | yes (`retry_after`) |
| `crm_rejected` | 502 | `CRM_REJECTED` | no |
| `crm_unavailable` | 503 | `CRM_UNAVAILABLE` | yes |
| `crm_unknown` | 202 | `CRM_UNKNOWN` | yes (reconciliation) |
| `amount_mismatch` | 409 | `AMOUNT_MISMATCH` | no |
| `in_progress` | 409 | `ORDER_IN_PROGRESS` | yes (`retry_after`) |
| `key_reused` | 409 | `IDEMPOTENCY_KEY_REUSED` | no |
| `internal` | 500 | `INTERNAL` | yes (if claimed) |

### 4.2 Ledger: separate lifecycles, explicit transitions

The current single `status` enum mixes order lifecycle and payment outcome
(`PROCESSING / SO_CREATED / PAID / PAYMENT_FAILED / PAYMENT_UNKNOWN / COMPLETED`). That
conflation is why routing has oddities like `PAID → resume_post_payment`, and it
contradicts `AGENTS.md` and ADR-0006. Split the columns:

| Column | Values |
| --- | --- |
| `order_status` | `CLAIMED → SO_CREATED → COMPLETED` · `FAILED` · `CANCELLED` |
| `payment_status` | `NONE → PENDING → CAPTURED` · `DECLINED` · `UNKNOWN` · `REFUNDED` |
| `crm_status` | `NONE → PENDING → MARKED` · `FAILED` |
| `files_status` | `NONE → PENDING → DONE` · `FAILED` |

Routing becomes a pure function of `(order_status, payment_status)`, which is testable
outside n8n. Every transition is a guarded CAS that includes the fencing token.

### 4.3 Error workflow (review bug 2) — the implementable version

An Error Trigger workflow cannot look the row up by `idem_key` (it is not in the error
payload). The ledger already stores `execution_id`, so:

1. `Error Trigger`
2. Extract `execution.id`, `workflow.name`, `execution.error`, `execution.url`
3. `UPDATE orders SET order_status='FAILED', last_error_code=… WHERE execution_id = $1
   AND claim_token = <token if recoverable> AND order_status IN ('CLAIMED','SO_CREATED')`
4. Append `order_events`
5. Alert (see §6.6 — use a table + digest until the channel is decided)

Three caveats to record:

- It fires for **unhandled** errors only. Branches wired to `onError: continueErrorOutput`
  never throw, so the explicit error branches remain necessary — the error workflow is a
  backstop, not a replacement.
- Errors **before** the claim (e.g. in `Build Context`) have no row. Alert-only.
- Set `settings.errorWorkflow` on **every** workflow, including the sub-workflows.

### 4.4 Drop `order.stale_reclaim`, replace with a reconciler

Agree with the review at this volume. But "a report" is not enough — the endpoint needs a
defined answer while a row is stuck. Specify:

- `order_status = 'CLAIMED'` (today `PROCESSING`) older than 10 min → the request returns
  `409 ORDER_IN_PROGRESS` with `retry_after`; the row appears in the stuck report.
- A scheduled reconciler (every 15 min) that *resolves where it can*:
  - `payment_status = UNKNOWN` → query Stripe by `metadata[order_id]` / PI id; set
    `CAPTURED` or `DECLINED`.
  - `crm_status = PENDING`/`FAILED` → re-assert the payment fields via `revise`
    (idempotent).
  - `SO_CREATED` with no payment after N days → unpaid-SO report (§6.2).
  - anything it cannot resolve → alert with a runbook link.
- Reclaim is **manual** at this volume: an operator issues a new `claim_token` (one
  command, logged in `order_events`). No automatic redelivery until volume justifies it.

### 4.5 Merge auth and validate/build

- **Auth:** `api.auth.gate` (3 nodes) + `api.authorize` (14) → one ~5-node subworkflow
  returning the trusted customer object. Keep scope parsing fail-closed, keep the identity
  override, add prefix+hash lookup and `key_expires_at`.
- **Validate/build:** merge `Normalize Order`, `Validate Input`, `Build Context`,
  `Build Canonical Request` and the address check into one "Validate & Build" step with
  **one** empty-body check, **one** address check, and one canonical payload. Merge
  `Process Order` + `Compute Tax`.
- Do this **after** the golden fixture exists. Extract the JS to `lib/` with
  `node --test` fixtures (order + catalog → expected VTiger element), and keep the
  workflow JSON as a build artifact injected by `save.sh`/`load.sh`. Otherwise the
  31K characters of untested Code-node JS just move.

### 4.6 Delete the dead weight (review bug 6)

Delete from **n8n** (not just the JSON) so the next `save.sh` does not resurrect it:

- `Students`, `Create CSV Data File`, `Build Uploads`, `Upload to Drive`,
  `Anything to upload?` (5 unreachable nodes)
- `order.submit`, `order.submit_v2_backup`, `catalog.upsert`, `catalog.retrieve`
  (per ADR-0001) — or archive with a documented restore path
- Review `catalog.admin` separately: it is inactive but authenticated, and it is the
  catalog maintenance path. Keep it, but confirm it is not needed at runtime.
- Move `NFC News Summary` out of the order project

---

## 5. Where I disagree, and what to do instead

### 5.1 Bug 3: it is already SHA-256

Verified in the container: Crypto v2 defaults to `type: SHA256`, `encoding: hex`, and
`docs/how-to/test-api-key.md` provisions keys with
`openssl dgst -sha256`. There is nothing to re-hash. The valid residual action is to
**pin the defaults explicitly** and add rotation (`key_prefix` + `api_key_hash_prev`) —
see F7. Recommending a re-hash would have taken working auth offline.

### 5.2 Bug 4: charge-last is a decision, not a defect

ADR-0004 chose charge-after-SO for a stated reason — *reversible work before irreversible
money* — and accepted the residual risk (an unpaid `Created` SO) in its Consequences.
ADR-0006 then removed the status transition. Reversing this without a new ADR re-opens a
costed decision. The review is right that the residual risk is **unclosed**, but the fix
is closure, not re-sequencing:

- Unpaid `Created` SOs are invisible unless you read `cf_1311`. Add an **aging report**
  (`Created` + `payment_status != CAPTURED`) at 1/7/30 days.
- Decide an explicit policy (§6.2): report, or `revise` to `Cancelled` after N days.
  Do **not** auto-cancel at MVP — the customer may be about to retry.

If you do want to revisit sequencing, that is a new ADR with the refund-cost argument
written out, not a bug fix.

### 5.3 Bug 5: tax is per jurisdiction, not per customer

"Move to per-customer config" models the wrong dimension. Two customers shipping to the
same California address owe the same tax; one customer shipping to Oregon owes none.
Per-customer config would also silently mis-tax a multi-location customer.

Correct model: a `tax_rates` table keyed by **jurisdiction** (state now; ZIP/district
later) with `effective_from` / `effective_to`, plus an explicit nexus policy:

- Ship-to CA → the configured CA rate.
- Any other state → `0` **with an explicit `tax_policy: 'not_registered'`** recorded on
  the order, so a zero is a decision, not an accident.
- Unconfigured jurisdiction → **fail the order** (`TAX_NOT_CONFIGURED`), do not default
  to zero.

This is a business/tax-advisor question; record it as a decision (§6.1), do not let a
code node answer it. And implement F2's amount reconciliation regardless — it is the
safety net for whatever the rate turns out to be.

### 5.4 The 202 → 40 target is the wrong metric

Node count is a symptom. Reducing to 40 while keeping 12 response shapes, several
unguarded status writers and one unbounded Stripe call would be *worse*, because it would
look simplified. Measure instead:

- Number of nodes that can write `order_status` (target: **1**, the transition function).
- Number of Respond nodes (target: **1**).
- Number of distinct terminal outcomes (target: the 15 in §4.1, each documented).
- Number of outbound calls without a timeout (target: **0**).
- Number of failure modes with no recorded outcome (target: **0**).
- Time to reconcile an `UNKNOWN` (target: < 1 business day, with a runbook).

Node count will land near 40 as a by-product. If it does not, that is a signal, not a goal.

### 5.5 A note on the review's "is it just n8n?"

The review concedes that n8n draws every branch, which is fair. But the deeper issue is
not the canvas: it is that **two of the three root causes are ordinary distributed-systems
problems** (a lock without a unique constraint, and a long-running process modelled as
request/reply). They look like n8n problems because n8n is where they are implemented.
Moving the ledger to Postgres and the files to an outbox fixes them *in n8n*, which is
the right answer — the tool is not the constraint, the missing primitives were.

---

## 6. Decisions required

| # | Decision | Default if undecided | Owner |
| --- | --- | --- | --- |
| 6.1 | Tax: nexus states, rate source, who owns the table | CA-only at the configured rate; all other states `0` with `tax_policy` recorded; unconfigured → fail | Business + tax advisor |
| 6.2 | Unpaid `Created` SO policy | 7-day aging **report**; no auto-cancel at MVP | Business |
| 6.3 | Rejected-key behaviour (`OPEN-QUESTIONS §1`) | Validation rejects **before** claim (already true); `FAILED_CRM` stays retryable with the same payload; changed payload → `IDEMPOTENCY_KEY_REUSED` (already true) | Daniel |
| 6.4 | CRM-side dedupe backstop | Implement search-before-create on a verified external key field | Daniel |
| 6.5 | Postgres hosting | New `fbt_orders` database + role in the existing Postgres; **not** n8n's own schema | Daniel |
| 6.6 | Alert channel (`OPEN-QUESTIONS` to-do, blocked) | `ops_alerts` table + daily digest + a dead-man's-switch ping; swap to Slack/email later | Business |
| 6.7 | Client-facing read endpoint | `GET /orders/{order_id}`, scoped to the authenticated customer | Daniel |
| 6.8 | Async payment (Stripe webhook) | Defer; reconciler polls by PI id | Daniel |

---

## 7. Target design

```mermaid
flowchart LR
    subgraph edge [API edge]
      GW["Gateway / TLS\nkey auth, rate limit"] --> WH["Webhook\nPOST /orders"]
    end
    WH --> VB["Validate & build\n(one pass)"]
    VB --> PR["Price + tax\n(one source, snapshot)"]
    PR --> CL["Claim\nINSERT ON CONFLICT\nRETURNING claim_token"]
    CL -->|new| SO["Create SO\n(VTiger)"]
    CL -->|replay| RESP
    CL -->|in progress| RESP
    SO --> AMT{"SO total ==\namount?"}
    AMT -->|no| MM["AMOUNT_MISMATCH\nno charge"]
    AMT -->|yes| PAY["Charge\n(Stripe, bounded timeout)"]
    PAY --> MARK["Mark SO paid\n(revise, fenced)"]
    MARK --> RESP["One Build Response\n→ one Respond"]
    MM --> RESP
    RESP -->|COMPLETED| OB[("files_status = PENDING")]
    OB -.-> FW["Scheduled\nfiles worker"]
    FW --> DONE[("files_status = DONE")]
    RC["Scheduled reconciler"] -.-> STRIPE[("Stripe")]
    RC -.-> VT[("VTiger")]
    RC -.-> OB
```

**Synchronous path (inside the request):** auth → validate → price → claim → create SO →
reconcile amount → charge → mark paid → respond. Target p99 under ~5 s excluding Stripe;
hard ceiling set by the gateway timeout.

**Asynchronous (outbox + reconciler):** files, stuck orders, unknown payments, unpaid SOs.
Everything durable lives in `orders` + `order_events`.

### 7.1 Schema sketch

```sql
CREATE TABLE orders (
  idem_key                  text PRIMARY KEY,
  request_hash              text NOT NULL,
  order_id                  text NOT NULL UNIQUE,
  customer_id               text NOT NULL,
  customer_reference_number text NOT NULL,
  order_status              text NOT NULL DEFAULT 'CLAIMED'
                            CHECK (order_status IN ('CLAIMED','SO_CREATED','COMPLETED','FAILED','CANCELLED')),
  payment_status            text NOT NULL DEFAULT 'NONE'
                            CHECK (payment_status IN ('NONE','PENDING','CAPTURED','DECLINED','UNKNOWN','REFUNDED')),
  crm_status                text NOT NULL DEFAULT 'NONE'
                            CHECK (crm_status IN ('NONE','PENDING','MARKED','FAILED')),
  files_status              text NOT NULL DEFAULT 'NONE'
                            CHECK (files_status IN ('NONE','PENDING','DONE','FAILED')),
  claim_token               uuid NOT NULL,
  execution_id              text,
  heartbeat_at              timestamptz NOT NULL DEFAULT now(),
  pricing_json              jsonb NOT NULL,          -- snapshot: lines, subtotal, tax, total
  amount_cents              bigint NOT NULL,         -- frozen charge amount
  currency                  text NOT NULL DEFAULT 'usd',
  vtiger_so_id              text,
  vtiger_so_number          text,
  so_total_cents            bigint,
  stripe_pi_id              text,
  payment_attempt           int NOT NULL DEFAULT 1,
  files_json                jsonb,
  response_json             jsonb,
  last_error_code           text,
  error_detail              text,
  created_at                timestamptz NOT NULL DEFAULT now(),
  updated_at                timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE order_events (
  id        bigserial PRIMARY KEY,
  idem_key  text NOT NULL,
  at        timestamptz NOT NULL DEFAULT now(),
  kind      text NOT NULL,
  detail    jsonb
);

CREATE INDEX ON orders (order_status, heartbeat_at);
CREATE INDEX ON orders (payment_status) WHERE payment_status IN ('PENDING','UNKNOWN');
CREATE INDEX ON orders (files_status)  WHERE files_status = 'PENDING';
```

Claim and a guarded transition:

```sql
-- claim
INSERT INTO orders (idem_key, request_hash, order_id, customer_id,
                    customer_reference_number, pricing_json, amount_cents,
                    claim_token, execution_id)
VALUES ($1,$2,$3,$4,$5,$6,$7,gen_random_uuid(),$8)
ON CONFLICT (idem_key) DO NOTHING
RETURNING *;

-- guarded transition (every write looks like this)
UPDATE orders
   SET payment_status = 'CAPTURED', stripe_pi_id = $4, payment_attempt = $5
 WHERE idem_key = $1 AND claim_token = $2 AND payment_status = 'PENDING'
RETURNING *;
-- 0 rows ⇒ you lost the claim or the state moved on. Re-read; never blind-overwrite.
```

### 7.2 VTiger-side idempotency

Before `POST /create`, query for an existing SO by the verified external key and account;
if one exists, adopt its id. Combined with a working external key (F6), this means a lost
ledger cannot produce a duplicate SO. Verify the field name against `/describe` — do not
assume `customerno`.

### 7.3 What stays the same

- The idempotency key `customerId|customerReferenceNumber` and the request hash.
- Identity override from auth.
- Catalog-derived pricing; caller prices ignored; `productNumber` ↔ catalog check.
- Charge-last (ADR-0004) and `sostatus: Created` (ADR-0006).
- `Lookup Products` server-side resolution (ADR-0005).
- The 402/409/422 split, just produced by one responder.

---

## 8. Phased plan

### Phase 0 — Stop the bleeding (1–2 days, no architecture change)

| Task | Files / nodes | Done when |
| --- | --- | --- |
| Move n8n to Postgres (`DB_TYPE=postgresdb`) | `docker-compose.yml`, n8n volume | All workflows/credentials/executions intact; Data Table row updates now use `RETURNING`; old SQLite volume retained |
| Fix `Respond Payment Pending` ternary | `Respond Payment Pending` | `status` reflects `$json.status`; test returns `payment_pending` |
| Fence terminal writes | all `Record *` writers | A forced concurrent duplicate cannot overwrite `PAID`/`COMPLETED`; loser re-reads |
| Delete dead nodes and legacy workflows | §4.6 | 5 nodes gone; `active` set correct; only v2 owns `/webhook/orders` |
| Add error workflow + alert sink | new `ops.error`; `settings.errorWorkflow` on all | A forced throw pre- and post-claim produces one alert and one `order_events` row |
| Bound all timeouts | `Lookup Products`, `Create Payment`, `Create SalesOrder`, `Mark SO Paid` | Simulated hang yields `PAYMENT_UNKNOWN` in ≤ 30 s |
| `maxTries=1` on `Create Payment` | `order.pay` | Decline path returns once, fast |
| Implement amount reconciliation (or delete the state) | `Create SalesOrder` → new check | SO total ≠ charge ⇒ `409 AMOUNT_MISMATCH`, no charge |
| Pin crypto defaults | `Hash API Key`, `Hash Request` | `type=SHA256`, `encoding=hex` explicit |
| Golden fixture + `node --test` | `lib/`, `tests/` | Fixture order → expected VTiger element passes |

Rollback: each is a localized revert; no data migration.

### Phase 1 — Durable ledger + fenced transitions

1. Provision `fbt_orders` DB/role; apply schema (§7.1).
2. Implement the transition function; replace every `Record *` node with a guarded call.
3. Add `claim_token` to claim/reclaim and every update (**this fixes F1**).
4. **Migrate existing keys.** Export `order_ledger` → `orders`, preserving `idem_key`,
   `status` (map old enum → new column pair), `response_json`, timestamps. A client that
   retries an old reference must still replay; dropping keys here *creates duplicates*.
   Validate: row count match, spot-check 10 keys through the replay path.
5. Cut over in a maintenance window (target 30 min); keep the Data Table read-only for one
   replay window as a fallback.
6. Remove `order.stale_reclaim`; add the reconciler (§4.4).
7. Snapshot `pricing_json` at claim; use it everywhere (F4).

**Acceptance tests (must pass before Phase 2):**

- 50 concurrent identical submissions → 1 SO, 1 PaymentIntent, 1 `COMPLETED`, 49 replays.
- Kill after claim, before SO → retry creates exactly 1 SO.
- Kill after charge success, before ledger update → retry does **not** double-charge and
  converges to `CAPTURED`.
- A late "loser" execution cannot change `COMPLETED`/`CAPTURED` (fencing test).
- Same key, different payload → `409 IDEMPOTENCY_KEY_REUSED`, no new SO.

Rollback: dual-read from the old table for one window; documented.

### Phase 2 — Boundary cleanup

- One Respond node + the §4.1 outcome map; delete the other 29 responders.
- Stage contract: domain outcome, not `http_status`.
- Merge auth (17 → ~5 nodes); merge Validate/Build; merge price+tax.
- Merge `order.pay`/`order.files` writers into the transition function.

**Acceptance:** one Respond node; one status writer; every §4.1 outcome reachable and
covered by a test; node count ~40 (by-product).

### Phase 3 — Outbox, reconciler, observability

- `files_status` outbox + scheduled worker (§3 F5).
- Reconciler (§4.4) + unpaid-SO aging report (§5.2).
- `GET /orders/{order_id}`; `request_id` in Stripe metadata; `order_events` populated.
- Alert channel swap-in when the business decision lands (§6.6).

---

## 9. Risks of *this* plan

| Risk | Mitigation |
| --- | --- |
| Ledger migration drops keys → duplicates | Migrate *all* keys; validate count + replay spot-check; keep old table read-only for one window |
| Postgres becomes a second source of truth alongside n8n | Single `fbt_orders` DB; n8n nodes only call the transition function; no business logic in SQL beyond the CAS |
| "One responder" hides the branch count | The canvas still shows branches; that is fine — the invariant is one *write* of each state |
| Outbox worker races the main path | `files_status` transitions are fenced like every other write |
| Tax decision stalls Phase 0 | F2's amount reconciliation is independent of the rate decision — ship it first |
| Simplification before tests | Golden fixture is a Phase 0 gate, not Phase 2 |

**Tripwires that would change this plan:**

- Order volume moves materially above ~50/day, or a second n8n instance is needed → queue
  mode; revisit automatic reclaim and per-workflow concurrency.
- VTiger grants delete permission, or a real external-key field is confirmed → strengthen
  search-before-create into full CRM-side dedupe.
- Stripe introduces a hold/authorize requirement → revisit ADR-0004 with a new ADR.

---

## 10. Effort estimate

Assumptions: one senior developer who already knows these workflows; agent assistance for
authoring and review; no CI today; changes go through the UI save → publish → verify cycle
(ADR-0007); Stripe test mode and VTiger test orders available. Business decisions (tax,
alert channel, unpaid-SO policy) are **outside** the estimate but on the critical path.

One finding changes the cost structure: **n8n's Data Table row-update is only a real CAS
on Postgres** (it uses `UPDATE … RETURNING`; on SQLite it returns the pre-read rows). So
there is a cheap intermediate step — move n8n's own database to Postgres, which enables
`RETURNING` for the existing Data Table nodes with **no workflow rewiring** — before the
full ledger migration. That fixes the lost-update class (F1) for ~1.5 days of infra plus
~1.5 days of adding `execution_id`/status filters to the writers. The unique-constraint
claim race still needs Phase 1, but ADR-0002 already accepts that race at this volume.

| Phase | Work | Person-days |
| --- | --- | --- |
| **0 — Correctness** | Move n8n to Postgres (enables atomic row updates) | 1.5 |
| | Fence terminal writes (F1) | 1.5 |
| | Amount reconciliation (F2) | 1.5 |
| | Error workflow + alert sink (bug 2) | 1.5 |
| | Golden fixture harness + `node --test` | 1.5 |
| | Dead nodes / legacy workflows / pin crypto / ternary / timeouts | 1.0 |
| | **Subtotal** | **8.5** |
| **1 — Durable ledger** | Ledger schema + role (Postgres already present) | 0.5 |
| | Key migration + validation | 1.5 |
| | Rewire 38 Data Table nodes + fencing plumbing | 5.0 |
| | Pricing snapshot (F4) | 1.0 |
| | Reconciler replacing `order.stale_reclaim` | 2.0 |
| | Concurrency + crash-injection acceptance tests | 3.0 |
| | **Subtotal** | **13** |
| **2 — Boundary cleanup** | One responder + outcome map (30 → 1) | 3.0 |
| | Domain-outcome stage contract | 1.5 |
| | Merge auth (17 → ~5 nodes) | 1.5 |
| | Merge validate/build + price/tax | 3.0 |
| | **Subtotal** | **9** |
| **3 — Outbox & observability** | Outbox + scheduled files worker (F5) | 3.0 |
| | `GET /orders`, `order_events`, Stripe metadata | 2.0 |
| | Alert channel swap-in | 0.5 |
| | **Subtotal** | **5.5** |

Add ~20% for verification slippage → **~44 person-days** for the full plan.

### Three ways to buy it

| Scope | Effort | Elapsed (4 productive days/wk) | Buys you |
| --- | --- | --- | --- |
| **Phase 0 only** | ~10 days | **~3 weeks** | No lost updates, no silent wrong charge, failures stop being silent, tests exist, n8n on Postgres |
| **Phases 0–1** | ~26 days | **~7 weeks** | Above + unique-constraint claim, fenced ledger, reconciler, replay proven under concurrency and crashes |
| **Full plan** | ~44 days | **~11 weeks** | Above + one responder, merged stages, outbox, read endpoint — i.e. the 40-node canvas |

### What actually drives variance (±40%)

- **The 101-node refactor is the risky line item, not the biggest one.** You either finish
  it in four days or find a branch that no test covers. The golden harness is the
  insurance; that is why it is Phase 0 and not Phase 2.
- **The n8n database move is riskier than it looks.** It is a well-trodden path, but it
  migrates the thing that holds every workflow, credential and execution. Back up
  `database.sqlite`, rehearse the import, and keep the old volume for a week. Export the
  three Data Tables (`api_customers`, `env_config`, `order_ledger`) to CSV and re-import
  explicitly — do not assume `export:entities` carries them.
- **Migration validation cannot be compressed.** A dropped key recreates the duplicates
  the system exists to prevent. Budget the full 1.5 days and check row counts plus replay
  spot-checks.
- **External round trips.** Every VTiger `/describe`, old-order inspection and Stripe
  scenario is a wait, not a work item.
- **Agent assistance compresses authoring, not verification.** Expect ~15% off the total,
  not half; the bottleneck is executing and proving behaviour in n8n.

### Not included

Go-live gates from `OPEN-QUESTIONS` (§4 unauthenticated `catalog.*`, §8 CORS, TLS in front
of `:5678`): **~3–5 days** if done via Zuplo or a reverse proxy, and they are launch
blockers independent of this cleanup.

### Recommendation

Do Phase 0 now — about three weeks buys correctness, tests and a Postgres-backed n8n.
Then decide between Phase 1 on its own merit (durability and replay proof) and Phases 2–3,
which are maintainability and can wait until the canvas is actually slowing you down. The
40-node target is not worth two months on its own.

---

## 11. Summary

The review's instinct is right: 202 nodes for 1–2 customers is too much, and the three
root causes it names are the real ones. I would adopt its Postgres ledger, its responder
consolidation, its auth merge and its removal of automatic stale reclaim.

I would not adopt its `http_status` stage contract, its per-customer tax model, its
"respond then keep working" mechanism, or its framing of charge-last as a bug — and its
MD5 claim is wrong.

More importantly, the review's severity order is inverted. The most dangerous defects are
not the 30 responders; they are that **terminal ledger writes can be overwritten** (F1)
and that **nothing reconciles the amount charged against the amount ordered** (F2). Fix
those two, add the error workflow and bounded timeouts, and the system is safe to run at
this scale — regardless of whether it has 202 nodes or 40.

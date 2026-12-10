# Pilot Closeout Runbook — step by step

Dec 2, 2026 · executes `Pilot-Readiness.md` · stack frozen (SQLite + Data Tables, no Postgres)

Work top to bottom. Each step has **Do / Verify / Rollback**. Do not start Phase 6 until
Phases 1–5 pass — you do not want a customer's first order landing in a ledger you have not
cleaned.

Estimated: **~1 day engineering + ~2 days onboarding/exposure**. Phase 1 is already done and
Phase 2 is optional hardening, so the critical path is now Phases 0 → 3 → 4 → 5 → 6 → 7 → 8 → 9.
Fast path with `TEST-906907` only: **~1.5–2 days** (skip Phases 6–7).

---

## Phase 0 — Pre-flight (30 min)

### 0.1 Snapshot before touching anything

**Do**

```bash
cd ~/Projects/FBT_API_POC
docker compose stop n8n
mkdir -p backups
docker cp n8n:/home/node/.n8n/database.sqlite "backups/n8n-$(date +%F-%H%M).sqlite"
docker compose start n8n
./save.sh            # export workflows into ./workflows (source for git)
git add -A && git commit -m "wip: pre-pilot snapshot" || true
```

**Verify** — the backup file exists and is ~38 MB.

**Rollback** — restore by stopping n8n, copying the file back over
`/home/node/.n8n/database.sqlite`, starting n8n.

> Copying while stopped avoids a torn WAL copy. Keep this file until the pilot ends.

### 0.2 Write down three decisions

| Decision | Default | Why it matters |
| --- | --- | --- |
| Stripe **test** or **live** | test | Live adds amount-reconciliation and tax confirmation as blockers |
| First customer | `TEST-906907` | Already fully configured; Busright is not |
| Who checks `order_ledger` + `pilot_alerts` daily | you | There is no alert channel yet |

### 0.3 Baseline the ledger

```bash
docker exec n8n node -e "
const s=require('/usr/local/lib/node_modules/n8n/node_modules/sqlite3');
const db=new s.Database('/home/node/.n8n/database.sqlite', s.OPEN_READONLY);
db.all(\"SELECT status,COUNT(*) n FROM data_table_user_fFLEyaujBHxKLmri GROUP BY status\",(e,r)=>{
  console.log(JSON.stringify(r)); db.close();});
"
```

Expect: `COMPLETED 21, PAID 3, PAYMENT_UNKNOWN 2, SO_CREATED 1, FAILED_CRM 1`.
Record the numbers — Phase 5 must end with **0 non-terminal**.

---

## Phase 1 — Diagnose the two charged-but-not-completed rows (**done**)

I decoded the execution data. You do not need to hunt the UI.

**Finding**

- **`TS-20261202-E5DQMH`** (execution 646, 21:14 UTC): the **published** `Build Confirmation`
  referenced `$('Call order.files')`, but the node is named `Call 'order.files'`. The Code node
  threw `Referenced node doesn't exist`, took its error output to `Response Created
  (Fallback)`, and **nothing was written to the ledger** — so the row stayed `PAID` with an
  empty error. `Attach Artwork` had the same broken reference.
- **`TS-20261119-BLJR71`** (execution 480, Nov 19): ran an older published topology and ended
  at the now-dead `Anything to upload?` node. Stale-version artifact.
- **The bug is already fixed in production.** The current published version matches the draft
  (version ids agree), and four orders created at 21:18–21:20 — `SDPHC8`, `M884OP`, `K7XW3F`,
  `S4YR1A` — reached `COMPLETED`. The two rows above predate the fix.

So Phase 2's failure-recording changes are **hardening, not a fix**. The active bug is gone;
what remains is stale data and the missing visibility that made this hard to see.

### 1.1 What you still need to do

1. **Stripe check (5 min).** Confirm `TS-20261119-T4BT5E` and `TS-20261119-Y1IR88` have **no**
   PaymentIntent (their `stripe_pi_id` is empty, so this is expected). If a PI does exist,
   reconcile it instead of moving the row to `PAYMENT_FAILED` in Phase 5.
2. **Record the finding.** Add one line to `OPEN-QUESTIONS.md` or the ADR log: *"A published
   snapshot referenced a renamed node; the draft was correct. Fixed and published 2026-12-02
   ~21:16 UTC."* This is the ADR-0007 failure mode, and it now has a real incident attached.
3. **Note the tell for next time:** `executionStatus: success` with a row stuck `PAID` and no
   `last_error_code` means a node took a `continueErrorOutput` branch. Search the execution for
   the node whose normal output is empty and error output has an item.

---

## Phase 2 — Add completion-failure recording (hardening, 2–3 h; optional for the pilot)

The active bug is already fixed (§1). These changes make a **future** post-payment failure
visible instead of silent — they are what would have turned the E5DQMH incident into one
ledger row instead of a decoding exercise. Worth doing before the trial; not a blocker.

Do all edits on the **draft**. Test on the test URL before publishing.

### 2.1 Fix the always-`payment_unknown` response

**Do** — open node **`Respond Payment Pending`**, replace the body expression with:

```js
={{
{
  status: $json.status === 'PAYMENT_UNKNOWN' ? 'payment_unknown' : 'payment_pending',
  order_id: $json.order_id ?? null,
  salesorder_no: $json.salesorder_no ?? $json.vtiger_so_number ?? null,
  payment_status: $json.status === 'PAYMENT_UNKNOWN' ? 'unknown' : 'pending',
  payment_intent_id: $json.stripe_pi_id ?? null,
  requestId: $('Request ID').first().json.requestId,
  retry_after: 5
}
}}
```

The only change is the first `status` field: the original tested a string literal, so it was
always true. `$json.status` is the ledger row (the switch passes `{route, ...row}`).

**Verify** — a retry of a `PAYMENT_PENDING` order returns `status: "payment_pending"`.

### 2.2a Record `Build Confirmation` failures (do this regardless of 1.1)

Today `Build Confirmation`'s error output goes straight to `Response Created (Fallback)`, so
the row stays `PAID` with an empty error.

**Do**

1. Add a Data Table node **`Record Build Failure`** — resource *row*, operation *Update*,
   table `order_ledger`:
   - Filter: `idem_key` = `={{ $('Build Context').first().json.idem_key }}`
   - Set: `last_error_code` = `BUILD_CONFIRMATION_FAILED`,
     `error_message` = `={{ $json.error?.message ?? $json.error ?? $json.message ?? 'unknown' }}`
   - Settings → **On Error → Continue (using regular output)**
2. Rewire: `Build Confirmation` **error output (out1)** → `Record Build Failure` →
   `Response Created (Fallback)`.

### 2.2b Stop `Record Completed` from swallowing its own failure

**Do**

1. Open **`Record Completed`** → Settings → change **On Error** from *Continue (using regular
   output)* to **Continue (using error output)**. Keep "Always Output Data" as-is.
2. Add a Data Table node **`Record Completion Failure`** (same shape as 2.2a):
   filter `idem_key` = `={{ $('Build Context').first().json.idem_key }}`,
   set `last_error_code` = `RECORD_COMPLETED_FAILED`,
   `error_message` = `={{ $json.error?.message ?? $json.error ?? 'unknown' }}`,
   On Error → Continue (regular output).
3. Rewire: `Record Completed` **error output** → `Record Completion Failure` →
   `Response Created (Fallback)`.
   `Record Completed` **normal output** → `Respond Created` (unchanged).

> If the Data Table itself is what failed, the failure-record node will fail too. That is why
> Phase 4 adds the alert table and the error workflow — belt and braces.

### 2.3 Make replay safe when `response_json` is empty

Any row completed manually would crash `Respond Replay` on `JSON.parse(null)`.

**Do** — open **`Respond Replay`**, replace the body expression with:

```js
={{
(() => {
  const r = $json;
  let o = {};
  try { o = JSON.parse(r.response_json ?? '{}'); } catch { o = {}; }
  return {
    ...o,
    order_id: o.order_id ?? r.order_id ?? null,
    salesorder_id: o.salesorder_id ?? r.vtiger_so_id ?? null,
    salesorder_no: o.salesorder_no ?? r.vtiger_so_number ?? null,
    replayed: true,
    message: 'Order already processed; returning the original response',
    requestId: $('Request ID').first().json.requestId
  };
})()
}}
```

### 2.4 Verify and publish

**Do** — Save → **Publish** → run the publish check:

```bash
docker exec n8n node -e "
const s=require('/usr/local/lib/node_modules/n8n/node_modules/sqlite3');
const db=new s.Database('/home/node/.n8n/database.sqlite', s.OPEN_READONLY);
db.all(\"SELECT w.name,w.versionId,w.activeVersionId,(SELECT publishedVersionId FROM workflow_published_version p WHERE p.workflowId=w.id) pub FROM workflow_entity w WHERE w.active=1\",(e,r)=>{
  for(const x of r) console.log((x.versionId===x.activeVersionId&&x.versionId===x.pub?'OK  ':'BAD '),x.name);
  db.close();});
"
```

**Expect** all `OK`. Per ADR-0007, a status-200 on the test URL proves nothing about
production — always check this.

**Rollback** — re-import the pre-edit JSON from `./workflows` via `./load.sh`, or revert the
nodes in the UI.

---

## Phase 3 — Fix `order.pay` (30 min)

### 3.1 Bound the Stripe call

**Do** — open workflow `order.pay` → node **`Create Payment`**:

- Parameters → Options → **Timeout** = `25000`
- Settings → **Retry On Fail** = off (or **Max Tries** = `1`)

### 3.2 Bound the CRM product lookup

**Do** — workflow `order.submit_v2` → node **`Lookup Products`** → Options → **Timeout** =
`20000`.

`Create SalesOrder` already has 60 s; `Mark SO Paid` already has 15 s. Leave them.

**Verify** — a Stripe call that hangs now returns the `PAYMENT_UNKNOWN` path in < 30 s
instead of 5 minutes. (Simulate by pointing the node at a blackhole port on a copy if you
want a real test; otherwise accept the config change.)

**Publish both workflows** and re-run 2.4.

---

## Phase 4 — New workflows: alerting and admin resolve (3–4 h)

> **Artifacts generated and imported (2026-12-03).** `ops.error`
> (`Qudg3DetKlhXLbM5`) and `order.admin.resolve` (`OfADfB0Cai0fFesN`) are in
> `workflows/` and already imported as **inactive**. See
> `Pilot-Phase4-Artifacts.md` for create-table → activate → wire → test. §4.2 and §4.4
> below are the design record; do not rebuild them by hand.

### 4.1 Create the alert table

**Do** — n8n → **Data Tables** → New table **`pilot_alerts`** with columns:

| Column | Type |
| --- | --- |
| `at` | String (ISO timestamp) |
| `kind` | String |
| `order_id` | String |
| `idem_key` | String |
| `execution_id` | String |
| `detail` | String |

### 4.2 Build `ops.error`

**Do** — new workflow **`ops.error`**, then:

1. **Error Trigger**
2. **Code** `Build Alert`:

```js
const e = $json.execution ?? {};
const w = $json.workflow ?? {};
return [{ json: {
  at: new Date().toISOString(),
  kind: 'EXECUTION_FAILED',
  execution_id: String(e.id ?? ''),
  workflow: String(w.name ?? ''),
  last_node: String(e.lastNodeExecuted ?? ''),
  message: String(e.error?.message ?? e.error ?? 'unknown')
} }];
```

3. **Data Table** `Mark Ledger` — row *Update*, table `order_ledger`:
   - Filter: `execution_id` = `={{ $('Build Alert').first().json.execution_id }}`
   - Set: `last_error_code` = `EXECUTION_FAILED`,
     `error_message` = `={{ $('Build Alert').first().json.last_node + ': ' + $('Build Alert').first().json.message }}`
   - On Error → Continue (regular output)
4. **Data Table** `Write Alert` — row *Insert*, table `pilot_alerts`, map every field from
   `Build Alert` (`detail` = `workflow + ' / ' + last_node + ': ' + message`).
5. **NoOp** `Done` (so the workflow has a single clean end)

Set **Settings → On Error** on nodes 3 and 4 to *Continue*. Save → Publish.

**Limitation to record:** the ledger stores the **main** execution id, so `Mark Ledger` only
matches errors raised in the same workflow. A failing sub-workflow propagates to the parent,
and the parent's error workflow will carry the matching id — which is why step 4.3 sets it
everywhere.

### 4.3 Attach the error workflow everywhere

**Do** — for each active workflow (`order.submit_v2`, `order.pay`, `order.files`,
`order.process`, `order.stale_reclaim`, `csv.write_line_item`, `api.auth.gate`,
`api.authorize`): **Workflow Settings → Error Workflow → `ops.error`** → Save → Publish.

Do **not** point `ops.error` at itself — a failing error workflow must not recurse. Give its
own nodes `On Error → Continue` instead (already set in 4.2).

Expect occasional **duplicate alerts**: a sub-workflow error and the parent's failed
`executeWorkflow` node can both fire. Harmless at pilot volume; dedupe later by
`execution_id` if it becomes noisy.

**Verify (forced failure)** — in `order.submit_v2`, temporarily add a Code node that throws
right after `Build Context`; run the test URL; then:

```bash
docker exec n8n node -e "
const s=require('/usr/local/lib/node_modules/n8n/node_modules/sqlite3');
const db=new s.Database('/home/node/.n8n/database.sqlite', s.OPEN_READONLY);
db.all(\"SELECT id FROM data_table WHERE name='pilot_alerts'\",(e,r)=>{
  const t='data_table_user_'+r[0].id;
  db.all('SELECT at,kind,order_id,detail FROM '+t+' ORDER BY at DESC LIMIT 3',(e2,r2)=>{
    console.log(JSON.stringify(r2,null,1)); db.close();});
});
"
```

Expect at least one row with `kind = EXECUTION_FAILED` and the failing node named in
`detail`. Then **remove the throwing node** and republish. Also confirm the ledger row was
marked `EXECUTION_FAILED` — that only works when the error happened in `order.submit_v2`
itself (see the limitation above).

### 4.4 Build `order.admin.resolve`

**Do** — new workflow, webhook `POST /webhook/admin/orders/resolve` with **Header Auth**
(reuse the credential style from `catalog.admin`).

1. **Webhook** (Header Auth) → 2. **Code** `Validate`:

```js
const b = $json.body ?? {};
const target = String(b.target ?? '').toUpperCase();
const reason = String(b.reason ?? '').trim();
const allowed = ['PAYMENT_FAILED'];               // pilot: this one only
const errors = [];
if (!b.order_id) errors.push('order_id is required (see order_ledger)');
if (!allowed.includes(target)) errors.push('target must be one of: ' + allowed.join(', '));
if (reason.length < 5) errors.push('reason is required (>= 5 chars)');
return [{ json: { ...b, target, reason, ok: errors.length === 0, errors } }];
```

3. **IF** `ok` is true → continue; false → **Respond** 422 `{ok:false,errors}`.
4. **Data Table** `Get Row` — get `order_ledger`, filter `order_id` = `={{ $json.order_id }}`,
   limit 1. (Deliberately requires `order_id`; a conditional `idem_key` filter is awkward in
   this node and not worth the complexity for one operator.)
5. **IF** row exists and `status` is `PAYMENT_UNKNOWN` or `PAYMENT_PENDING` → continue;
   else **Respond** 409 `{ok:false, error:'ROW_NOT_RESOLVABLE', status}`.
6. **Data Table** `Resolve Row` — update `order_ledger`:
   - Filter: `idem_key` = `={{ $('Get Row').first().json.idem_key }}`
   - Set: `status` = `={{ $('Validate').first().json.target }}`,
     `last_error_code` = `MANUAL_RESOLVE`,
     `error_message` = `={{ $('Validate').first().json.reason }}`
7. **Respond** 200: `{ok:true, order_id, from: <previous status>, to: 'PAYMENT_FAILED'}`

Save → Publish. **Test** on a scratch row you create yourself, not on a real order.

**Why only `PAYMENT_FAILED`:** it re-enables the customer's reference — the next retry routes
to `resume_payment` and `Prepare Payment Context` increments the attempt, producing a new
Stripe idempotency key. Do **not** add a "→ COMPLETED" transition: a `COMPLETED` row must
have a valid `response_json`, and forcing one by hand is how you corrupt replay.

---

## Phase 5 — Drain the ledger to zero non-terminal (1–2 h)

> **The original bodies are recovered for all 7 current rows** into
> `scratchFiles/replay/<order_id>.json`, pulled from each order's creating execution before
> n8n prunes it. The ledger stores only `request_hash`, never the payload — for future rows
> either the customer resends, or you add a body/pricing-snapshot column.
>
> **Order matters for `PAYMENT_UNKNOWN`:** `order.admin.resolve` first, then replay. Replaying
> while the row is still `PAYMENT_UNKNOWN` returns `202 pending` and changes nothing.
>
> Five of the seven rows predate the request hash (`request_hash` is null), so their replay is
> not hash-checked. The two Dec 2 rows are hash-checked, and their recovered bodies match.

Work each row:

| Order | Status | Action |
| --- | --- | --- |
| `TS-20261119-T4BT5E` | PAYMENT_UNKNOWN, no PI | `order.admin.resolve` → PAYMENT_FAILED. Then replay the original body. |
| `TS-20261119-Y1IR88` | PAYMENT_UNKNOWN, no PI | same as above |
| `TS-20261119-AMZ8QG` | FAILED_CRM, no SO | replay the original body (routes to `retry_crm`). If VTiger still rejects, fix the field and replay. |
| `TS-20261119-DHAC2J` | PAID, `CRM_MARK_PAID_FAILED` | replay the original body — resumes at `Mark SO Paid`. |
| `TS-20261119-BLJR71` | PAID, empty error | replay the original body. |
| `TS-20261202-E5DQMH` | PAID, empty error | replay the original body. |
| `TS-20261202-IHW27M` | SO_CREATED | replay; if no card is the cause, fix the card first (Phase 6). |

**Rules**

- Replay is safe: same body + same `customerReferenceNumber` returns the stored result or
  resumes. Never use a new reference for an order that already has a SalesOrder.
- If a row cannot be completed (customer unreachable, test data junk): cancel the SalesOrder
  in VTiger (`revise` to `sostatus: "Cancelled"`, or delete in the UI) and record why. Do not
  leave it `PAID`/`SO_CREATED` while the pilot runs.
- After each fix, re-check the count.

**Verify**

```bash
docker exec n8n node -e "
const s=require('/usr/local/lib/node_modules/n8n/node_modules/sqlite3');
const db=new s.Database('/home/node/.n8n/database.sqlite', s.OPEN_READONLY);
db.all(\"SELECT status,COUNT(*) n FROM data_table_user_fFLEyaujBHxKLmri GROUP BY status\",(e,r)=>{
  console.log('non-terminal:', (r||[]).filter(x=>x.status!=='COMPLETED').reduce((a,b)=>a+b.n,0));
  console.log(JSON.stringify(r)); db.close();});
"
```

**Gate:** `non-terminal: 0` before Phase 6.

---

## Phase 6 — Pilot customer configuration (0.5 day + external waits)

Skip if the trial is `TEST-906907` only.

### 6.1 Stripe: customer + card on file

**Do** — Stripe dashboard (test mode): create/locate a Customer for the pilot account, attach
a payment method, copy `cus_…` and `pm_…`. Then set on the `api_customers` row:

- `stripe_customer_id` = `cus_…`
- `stripe_payment_method_id` = `pm_…`

**Verify** — the row displays both; the next order does **not** return
`PAYMENT_METHOD_MISSING`.

### 6.2 VTiger: contact and assigned user

**Do** — call `GET {vtiger_base_url}/describe?elementType=SalesOrder` and check whether
`contact_id` is mandatory. Then:

- If mandatory: create/associate a Contact for the customer and set `vtiger_contact_id`
  (`4x…`).
- Set `vtiger_assigned_user_id` explicitly on the customer row rather than relying on the
  `env_config` fallback.

**Verify** — `Build SalesOrder` no longer throws `Customer … has no vtiger_assigned_user_id`
and the SO is created with the right Account, Contact and owner.

### 6.3 Catalog and Drive

**Do**

- Confirm the customer's catalog covers every SKU they will test, with correct
  `productNumber` and price. A bad `productNumber` fails loudly at `Validate Product Lookup`
  (by design) but looks like a bug to the customer.
- Point `upload_destination` at a **test** Drive folder, not production.

### 6.4 API key

**Do** — follow `docs/how-to/test-api-key.md` §1–3. Store only the SHA-256 hash, set
`key_prefix`, `key_issued_at`, `allowed_scopes` = `["orders:create"]`, `is_active` = true.

**Verify** — §4 of that doc (no key → 401, wrong key → 401, good key → 200).

---

## Phase 7 — Exposure (0.5–1 day)

**Do** — pick one path; both have existing docs:

- `docs/how-to/zuplo-setup.md` — gateway, signing/HMAC, stable URL. Preferred.
- `docs/how-to/n8n-direct-exposure.md` — key auth + TLS directly on n8n. Only if the
  instance is not otherwise exposed.

**Verify from outside your network:**

```bash
curl -s -o /dev/null -w '%{http_code}\n' -X POST 'https://<public-url>/webhook/orders' \
  -H 'content-type: application/json' -d '{}'
```

Expect `401` (auth first), not a timeout and not `200`. Then a valid key with an empty body
should give `422`, proving auth passed and validation ran.

**Gate:** `401` unauthenticated, `422` with a key. If auth is not in front of the endpoint,
stop — do not hand out keys.

---

## Phase 8 — Acceptance run (0.5 day)

Run `Pilot-Readiness.md` §7 against the pilot customer, in this order:

| # | Case | Expected |
| --- | --- | --- |
| 1 | happy path | 201, one SO, one folder/CSV |
| 2 | identical retry | 200 `replayed:true`, same order_id, no 2nd SO |
| 3 | same ref, different lines | 409 `IDEMPOTENCY_KEY_REUSED` |
| 4 | missing `shipping.state` | 422 + `details` |
| 5 | unknown SKU | 4xx, not 500 |
| 6 | decline `4000000000000002` (test mode only) | 402, SO stays `Created`, retry resumes |
| 7 | multipart artwork | 201, file in Drive |
| 8 | two simultaneous identical | one 201, one 202/200, one SO |

**Record** the response code, `order_id`, and ledger status after each case. Case 2 and 8 are
the ones that catch duplicate orders; case 6 is the one that catches a double charge.

**Gate:** all 8 pass, and the ledger ends with 0 non-terminal rows.

---

## Phase 9 — Handover (0.5 day)

1. **Customer pack:** API docs, their key (sent securely, not email plaintext), the §8 test
   script, and the tax caveat (CA 7.25% only) if they ship outside CA.
2. **Daily check (5 min):** open `order_ledger`, filter `status != COMPLETED`; open
   `pilot_alerts`. Triage using `Pilot-Readiness.md` §6.
3. **Escalation:** any `PAID` older than 1 day, or any `PAYMENT_UNKNOWN`, gets resolved the
   same day — those are the states where a customer has been charged and cannot tell.
4. **Freeze:** no workflow edits during the trial without the Phase 2.4 publish check.

### Go/no-go checklist

- [ ] `non-terminal = 0` at pilot start
- [ ] Publish check all `OK` after the last edit
- [ ] Forced failure produced a `pilot_alerts` row and a marked ledger row
- [ ] Stripe + lookup timeouts set; `Create Payment` retries off
- [ ] `order.admin.resolve` tested on a scratch row
- [ ] Pilot customer has card, VTiger account + contact, test Drive folder, catalog, key
- [ ] Endpoint returns 401 unauthenticated from outside
- [ ] 8-case acceptance run passed
- [ ] Daily checker named and knows the triage table

---

## If something goes wrong mid-run

| Symptom | Do this |
| --- | --- |
| An edit breaks production | `./load.sh` the last committed JSON, publish, re-run the 2.4 check |
| A customer gets a 202 `payment_unknown` | Do **not** ask them to change the reference. Check Stripe by `metadata[order_id]`, then `order.admin.resolve` |
| A duplicate SO appears | Stop the trial. Query VTiger for both SOs, cancel one, and record the request bodies — this is the failure the whole design exists to prevent |
| A customer was charged but sees no order | `PAID` row → replay the same reference; verify `Mark SO Paid` and the Drive work |
| You cannot reproduce a failure | The execution is in n8n → Executions; the ledger has `execution_id` to correlate |

---

## What you are deliberately **not** doing

Postgres, ledger migration, fencing, one-responder refactor, outbox, `GET /orders`, node
merges. They are all in `FBT-API-n8n-Remediation-Plan.md` and none of them is required to let
a customer test. Revisit only if the trial surfaces a duplicate order, a double charge, or a
failure you cannot diagnose from the ledger.

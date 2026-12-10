# Phase 4 artifacts — `ops.error` and `order.admin.resolve`

Dec 3, 2026 · companion to `Pilot-Closeout-Runbook.md` §4

Both workflows are **generated, validated, and already imported into n8n as inactive**.

| Workflow | ID | File | Nodes | Trigger |
| --- | --- | --- | --- | --- |
| `ops.error` | `Qudg3DetKlhXLbM5` | `workflows/ops.error.json` | 5 | Error Trigger |
| `order.admin.resolve` | `OfADfB0Cai0fFesN` | `workflows/order.admin.resolve.json` | 10 | `POST /webhook/admin/orders/resolve` (Header Auth) |

Validated: JSON parses, n8n import succeeds, all node types/versions match this instance, the
Header Auth credential resolves, and both Code nodes were unit-run against real, empty,
malformed and string-body inputs.

---

## 1. Before you activate: create `pilot_alerts`

`Write Alert` inserts into this table; if it is missing the node fails but is set to continue,
so nothing breaks — you just get no alert rows.

**n8n → Data Tables → New table → `pilot_alerts`**, all columns **String**:

| Column |
| --- |
| `at` |
| `kind` |
| `order_id` |
| `idem_key` |
| `execution_id` |
| `detail` |

> Use String for `at` (the node writes an ISO timestamp string). Do not use the Date type.

---

## 2. Activate both

In the UI: open each workflow → **Save** → **Activate / Publish**.

- `ops.error` must be published before it appears in the **Error Workflow** dropdown.
- `order.admin.resolve` must be active before its webhook answers.

Do **not** use `load.sh` for these: it re-publishes everything marked `"active": true` and
restarts n8n. Use the UI, per ADR-0007.

Verify:

```bash
docker exec n8n node -e "
const s=require('/usr/local/lib/node_modules/n8n/node_modules/sqlite3');
const db=new s.Database('/home/node/.n8n/database.sqlite', s.OPEN_READONLY);
db.all(\"SELECT name,active,activeVersionId FROM workflow_entity WHERE name IN ('ops.error','order.admin.resolve')\",(e,r)=>{console.log(JSON.stringify(r));db.close();});
"
```

Expect `active: 1` and a non-null `activeVersionId` for both.

---

## 3. Wire the error workflow

For each of: `order.submit_v2`, `order.pay`, `order.files`, `order.process`,
`order.stale_reclaim`, `csv.write_line_item`, `api.auth.gate`, `api.authorize`:

**Workflow → Settings → Error Workflow → `ops.error`** → Save → Publish.

Do **not** set it on `ops.error` itself (no recursion). Duplicate alerts are possible when a
sub-workflow and its parent both fail — acceptable at pilot volume.

---

## 4. Test

### 4.1 `ops.error` (forced failure)

1. In `order.submit_v2`, add a temporary Code node that throws, after `Build Context`.
2. Run the **test** URL once.
3. Check:

```bash
docker exec n8n node -e "
const s=require('/usr/local/lib/node_modules/n8n/node_modules/sqlite3');
const db=new s.Database('/home/node/.n8n/database.sqlite', s.OPEN_READONLY);
db.all(\"SELECT id FROM data_table WHERE name='pilot_alerts'\",(e,r)=>{
  db.all('SELECT at,kind,execution_id,detail FROM data_table_user_'+r[0].id+' ORDER BY at DESC LIMIT 3',(e2,r2)=>{
    console.log(JSON.stringify(r2,null,1)); db.close();});
});
"
```

Expect one row with `kind = EXECUTION_FAILED`. Also confirm the matching `order_ledger` row has
`last_error_code = EXECUTION_FAILED` — that only works when the error happened in
`order.submit_v2` itself (the ledger stores the parent execution id).

4. **Remove the throwing node and republish.**

### 4.2 `order.admin.resolve`

Use the header name/value stored in the `Header Auth account` credential (the one
`catalog/admin` uses).

```bash
curl -s -X POST http://localhost:5678/webhook/admin/orders/resolve \
  -H 'content-type: application/json' \
  -H '<header-name>: <header-value>' \
  -d '{"order_id":"TS-XXXXXXXX-XXXXXX","target":"PAYMENT_FAILED","reason":"no payment intent; re-enabling reference"}'
```

Expected:

| Case | Response |
| --- | --- |
| valid, row `PAYMENT_UNKNOWN` | `200 {ok:true, from:"PAYMENT_UNKNOWN", to:"PAYMENT_FAILED"}` |
| row not found | `409 {error:"ROW_NOT_RESOLVABLE", status:"NOT_FOUND"}` |
| row already `COMPLETED`/`PAID` | `409 {error:"ROW_NOT_RESOLVABLE", status:"..."}` |
| missing `order_id` | `422 {errors:["order_id is required …"]}` |
| `target:"COMPLETED"` | `422` (only `PAYMENT_FAILED` is allowed) |
| bad header | `403` |

Test on a scratch row first. Do **not** run it on a real customer order until the Phase 1
Stripe check confirms there is no PaymentIntent.

**Why only `PAYMENT_FAILED`:** it re-enables the customer's reference — the next retry routes
to `resume_payment` and increments the Stripe attempt, producing a new idempotency key. A
`COMPLETED` row must carry a valid `response_json`; forcing one by hand corrupts replay.

---

## 5. What each workflow does

**`ops.error`**

1. `Error Trigger` → `Build Alert` normalises `{execution, workflow}` into a flat alert.
2. `Mark Ledger` updates `order_ledger` **by `execution_id`**: `last_error_code =
   EXECUTION_FAILED`, `error_message = "<lastNode>: <message>"`. `onError: continue`.
3. `Write Alert` inserts into `pilot_alerts` with `order_id`/`idem_key` pulled from the updated
   row when it matched. `onError: continue`.
4. `Done`.

**`order.admin.resolve`**

1. `Webhook` (Header Auth) → `Validate` (whitelists target, requires `order_id` + reason ≥ 5).
2. `Get Row` from `order_ledger` by `order_id` (`alwaysOutputData`, so a miss still responds).
3. `Resolvable?` requires a row and `status ∈ {PAYMENT_UNKNOWN, PAYMENT_PENDING}`.
4. `Resolve Row` updates `status`, `last_error_code = MANUAL_RESOLVE`, `error_message = reason`,
   filtered on **both** `idem_key` and the current `status` so it cannot clobber a row that
   moved on.
5. Responds `200` / `409` / `422` / `500`.

---

## 6. Rollback

Delete both workflows in the UI. Then run `./save.sh` so the repo reflects reality (otherwise
the next `load.sh` re-imports them from `workflows/`).

If you keep them, `save.sh` will rename the files to `<workflow-id>.json` — that is expected;
`load.sh` reads every `*.json` in `workflows/`.

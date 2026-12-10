# Generate a Test API Key for Local n8n

**Purpose:** create a key you can use to exercise the `Authenticate` node and the auth branches of `order.submit_v2` on your own machine — no tunnel, no external caller, no cloud instance.

**Applies to:** local n8n in Docker (the dev environment). The same procedure works against Cloud staging; only the host and table ID change.

**Time:** about 10 minutes.

---

## 0. What you need

| Item | Where |
|---|---|
| Local n8n running | `curl -s -o /dev/null -w '%{http_code}' http://localhost:5678/healthz` → `200` |
| `order.submit_v2` imported and **active** | Otherwise the production webhook returns 404 (§6) |
| `api_customers` Data Table | Workflow → `Lookup Customer` → its `cachedResultName` |
| n8n API key (optional) | Settings → **n8n API** → *Create an API key* |
| `jq`, `openssl` | Standard on macOS/Linux |

Two facts that make the whole thing work:

- The key is **never stored**. Only its SHA-256 hash is.
- The hash must be computed over the **exact key string**, with no trailing newline. `printf '%s'` (not `echo`) is essential.

### ⚠️ What a test request actually touches

Authentication runs first, so most of this document is free of side effects. A request that *passes validation* is not.

| Side effect | Real on a local instance? |
|---|---|
| Stripe charge | Only if the credential is a live key. Test mode (`4242…`) is harmless. |
| **VTiger SalesOrder** | **Yes** — `env_config.vtiger_base_url` points at a real instance |
| Google Drive upload | **Yes** — but only for `multipart` requests carrying an `artWork` file |
| `order_ledger` row | Local Data Table only |

Check two things before sending a payload that will validate:

1. The Stripe credential is `sk_test_` / `rk_test_`, not live.
2. You are willing to cancel the SalesOrder afterwards — the API user **cannot delete** one (OPEN-QUESTIONS #15; see §4.1).

The auth ladder in §4 deliberately uses an invalid body so nothing is created.

---

## 1. Generate the key, hash and prefix

Note the leading space before each command — with `HISTCONTROL=ignorespace` it keeps the secret out of `~/.bash_history`.

```bash
 HISTCONTROL=ignorespace
KEY="fbt_test_$(openssl rand -hex 32)"
HASH=$(printf '%s' "$KEY" | openssl dgst -sha256 -r | cut -d' ' -f1)
PREFIX=${KEY:0:12}

echo "key:    $KEY"
echo "hash:   $HASH"
echo "prefix: $PREFIX"
```

You get three values:

| Value | Example | Goes where |
|---|---|---|
| key | `fbt_test_9f2c…` (73 chars) | `X-API-Key` header, `.env`, password manager |
| hash | `3a7f…` (64 hex) | `api_customers.api_key_hash` |
| prefix | `fbt_test_9f2` | `api_customers.key_prefix`, safe to log |

**Why the hash is enough:** the `Authenticate` node hashes whatever key arrives and the Data Table lookup matches on that hash. Nobody — including you — needs the plaintext to validate a request.

> Use `fbt_test_` locally and on staging, `fbt_live_` for production. A leaked key should announce which environment it belongs to.

---

## 2. Make sure the columns exist

In the local UI: **Data tables → api_customers**. Add any that are missing:

| Column | Type | Notes |
|---|---|---|
| `api_key_hash` | String | 64 hex chars |
| `key_prefix` | String | first 12 chars |
| `key_issued_at` | Date | rotation bookkeeping |
| `is_active` | Boolean or String | **match the existing type** — send `true` if boolean, `"true"` if string |

If the type is wrong the lookup silently misses and every request returns 401.

---

## 3. Insert the test customer row

### Option A — the UI (fastest)

**Add row** in `api_customers`:

| Field | Value |
|---|---|
| `customer_id` | `TEST01` |
| `api_key_hash` | the `hash` from step 1 |
| `key_prefix` | the `prefix` from step 1 |
| `is_active` | true |
| other fields | leave blank for auth-only tests |

> **Reusing an existing customer?** If a row is already wired to the CRM and Stripe (e.g. `TEST-906907`, which has `vtiger_account_id`, `stripe_customer_id`, `stripe_payment_method_id` and a catalog), change **only** `api_key_hash`, `key_prefix` and `key_issued_at`. Don't create a duplicate row — and note that such a row will complete a real order, so read the warning in §0 and the cleanup steps in §4.1 first.

### Option B — the Public API (scriptable, reusable on staging)

```bash
export N8N_API_KEY='paste from Settings → n8n API'

# find the table id — it is instance-specific, do not copy it between environments
curl -s http://localhost:5678/api/v1/data-tables \
  -H "X-N8N-API-KEY: $N8N_API_KEY" \
  | jq -r '.[] | select(.name=="api_customers") | .id'
```

```bash
TABLE_ID='...'

curl -s -X POST "http://localhost:5678/api/v1/data-tables/$TABLE_ID/rows" \
  -H "X-N8N-API-KEY: $N8N_API_KEY" \
  -H 'Content-Type: application/json' \
  -d "{\"data\":[{\"customer_id\":\"TEST01\",
                  \"api_key_hash\":\"$HASH\",
                  \"key_prefix\":\"$PREFIX\",
                  \"is_active\":true}],
       \"returnType\":\"all\"}"
```

### Confirm the row landed correctly

```bash
curl -s -G "http://localhost:5678/api/v1/data-tables/$TABLE_ID/rows" \
  -H "X-N8N-API-KEY: $N8N_API_KEY" \
  --data-urlencode 'filter={"type":"and","filters":[{"columnName":"customer_id","condition":"eq","value":"TEST01"}]}' \
  | jq '.[0] | {customer_id, api_key_hash, key_prefix, is_active}'
```

`api_key_hash` must equal `$HASH` exactly. If it differs, the key will never match — regenerate and reinsert.

---

## 4. Exercise the auth ladder

The body deliberately has **empty `lineItems`**: it fails validation *after* authentication and *before* `Claim Ledger`, so no CRM record, no charge, and no ledger row are created. That makes it the right probe for "is the key wired up".

```bash
U=http://localhost:5678/webhook/orders
B='{"customerId":"TEST01","customerReferenceNumber":"ORD-AUTH-001","lineItems":[]}'
```

```bash
# 1. no key
curl -s -o /dev/null -w '%{http_code}\n' -X POST $U \
  -H 'Content-Type: application/json' -d "$B"

# 2. wrong key
curl -s -o /dev/null -w '%{http_code}\n' -X POST $U \
  -H 'X-API-Key: fbt_test_wrong' -H 'Content-Type: application/json' -d "$B"

# 3. correct key, correct customer
curl -s -o /dev/null -w '%{http_code}\n' -X POST $U \
  -H "X-API-Key: $KEY" -H 'Content-Type: application/json' -d "$B"

# 4. correct key, someone else's customerId  (needs Identity Matches? wired)
curl -s -o /dev/null -w '%{http_code}\n' -X POST $U \
  -H "X-API-Key: $KEY" -H 'Content-Type: application/json' \
  -d '{"customerId":"SOMEONE_ELSE","customerReferenceNumber":"ORD-AUTH-002","lineItems":[]}'
```

| Test | Expected |
|---|---|
| 1 | `401` |
| 2 | `401` (identical body to #1 — no enumeration signal) |
| 3 | **`422`** — validation rejected it, which means authentication succeeded |
| 4 | `403 IDENTITY_MISMATCH` |

A `401` on test 3 means the key is wrong or the lookup missed; a `500` means a node threw — check **Executions** and look at which node failed (see §6).

### 4.1 Happy path — deliberately, and once

To prove the whole pipeline, send a payload that validates. Expect `201`, a real SalesOrder, a test-mode charge, and `status = COMPLETED` in `order_ledger`.

- Mark it for cleanup: `"customerReferenceNumber": "ORD-TST-0001"` — search VTiger for `ORD-TST` to find everything you created.
- Send **JSON only**. A `multipart` request with an `artWork` file also uploads to Google Drive for real.
- Cleanup: `revise` the SalesOrder to `Cancelled`, or use the VTiger UI Recycle Bin. If you use `revise`, include `cf_salesorder_usecustomershippingaccount` in the element — omitting it clears the field (OPEN-QUESTIONS #16).

Then send the same `customerReferenceNumber` again: expect `201` with the **stored** response and no second SalesOrder. That exercises `If Ledger Row Exists → Has Stored Response? → Respond Replay`, the most important behaviour in the system — and it is safe to repeat because the charge is test-mode.

---

## 5. Read the result in the ledger

After a `201` or a CRM failure, check `order_ledger`:

```bash
curl -s -G "http://localhost:5678/api/v1/data-tables/$LEDGER_ID/rows" \
  -H "X-N8N-API-KEY: $N8N_API_KEY" \
  --data-urlencode 'filter={"type":"and","filters":[{"columnName":"customer_id","condition":"eq","value":"TEST01"}]}'
```

Confirm `customer_id` is `TEST01` **and** that `idem_key` starts with `TEST01|`. If it reads `undefined|ORD-AUTH-001`, the `Build Context` identity binding is missing — a retry would then collide across customers.

---

## 6. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `404` on the webhook | Workflow not active, or wrong path | Activate it, or use `/webhook-test/orders` after *Test workflow* |
| `401` with a key you know is right | Hash mismatch | Re-run step 3's confirmation query; check for a trailing newline |
| `401` only for some formats | `is_active` stored as string vs boolean | Match the column type exactly; `"false"` is truthy in some comparisons |
| `401` after adding the key but before rewiring | `Lookup Customer` still matches on `customer_id` | Finish the lookup rewiring — until then the key is ignored |
| Row not updated, no error | Filter expression didn't resolve | Use `$('Build Context').first().json.idem_key` (not `.item`) |
| `403` for the correct customer | `presented_customer_id` type mismatch (`42` vs `"42"`) | Compare with `String()` on both sides |
| `500` "Error in workflow" on a valid key | A node threw — not an auth failure | Open **Executions**, find `lastNodeExecuted`. A `ReferenceError`/`Cannot read properties of undefined` in `Authenticate` usually means it still contains WebCrypto (`globalThis.crypto` is unavailable in the Code node sandbox) — hash in a **Crypto** node instead |
| `500` with no key | Should be `401` | The `If Key Present` condition is comparing types — operator must be *Boolean → is true* |
| `[ERROR: Referenced node doesn't exist]` | `$('Name')` doesn't match the actual node name | Check the node's title; n8n names a new node `Crypto` by default, not `Hash API Key` |

---

## 7. Cleanup and rotation

```bash
# revoke without deleting history
curl -s -X PATCH "http://localhost:5678/api/v1/data-tables/$TABLE_ID/rows/update" \
  -H "X-N8N-API-KEY: $N8N_API_KEY" -H 'Content-Type: application/json' \
  -d '{"filter":{"type":"and","filters":[{"columnName":"customer_id","condition":"eq","value":"TEST01"}]},
       "data":{"is_active":false}}'
```

- **Revocation** is `is_active = false` — effective on the next request, no restart, no deploy.
- **Rotation** is: new hash into `api_key_hash`, old value into `api_key_hash_prev`, confirm the client switched, then blank the previous column.
- **Deleting** the row removes the customer entirely; prefer `is_active = false` so the record survives for audit.
- **Revoking a key does not clean up VTiger.** Test SalesOrders created in §4.1 still exist; cancel them with `revise` → `Cancelled` (including `cf_salesorder_usecustomershippingaccount`) or remove them in the VTiger UI. The API user cannot delete them.

---

## 8. Same procedure on staging, with three differences

1. Host: `https://<instance>.app.n8n.cloud` instead of `localhost:5678`.
2. **Table IDs differ per instance** — look yours up; never reuse the local ID.
3. Use a distinct key per environment. A staging hash must never exist in production.

---

*Related: `n8n-direct-exposure.md` §4 (schema), §5.1 (Authenticate node), §6 (key management and delivery), §7 (deployment traps).*

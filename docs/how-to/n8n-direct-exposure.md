# How To: Secure `order.submit_v2` Without a Gateway (Direct n8n Exposure)

**Status:** Draft — implement on staging first, then promote.
**Scope:** Exposing the n8n webhook `POST /webhook/orders` directly to the internet, authenticated per customer, with no API gateway in front.
**Out of scope:** Async order processing (`202` + status endpoint), the gateway option (see `zuplo-setup.md`), VTiger staging strategy.
**Estimated effort:** 3–4 hours on staging, including tests.

---

## 0. Should you do this at all?

**Yes, if:** you have a small number of known B2B customers (roughly 1–3), they can be onboarded with a key delivered out of band, and you accept that the n8n webhook URL is your public API contract.

**No, if:** you need per-customer quotas, a branded domain, self-serve onboarding, WAF/DDoS protection, or an audit trail. Those are gateway features — see `zuplo-setup.md`.

This document is a legitimate Phase 1, not a hack. What makes it legitimate is that **authentication happens in the workflow**, which you need even after you add a gateway — n8n Cloud cannot be network-restricted, so in-workflow authentication is permanent.

---

## 1. What you are actually defending against

| Threat | Covered here? | How |
|---|---|---|
| Anyone on the internet submitting orders | **Yes** | Per-customer API key, checked before any business logic |
| Customer A placing orders as customer B | **Yes** | Identity derived from the key; body-supplied `customerId` must match or is overwritten |
| Key guessing | **Yes** | 256-bit random keys, hashed at rest, no enumeration signal |
| Retry storms creating duplicate orders | **Yes** | Existing idempotency ledger (ADR-0002) |
| Replay of a captured request | Partly | TLS in transit + idempotency; no signature timestamp. Acceptable — see §9 |
| One customer starving the instance | **No** (optional §5.5) | No native per-key rate limiting |
| DDoS / volumetric attack | **No** | Nothing you can control on n8n Cloud |
| Credential theft from a leaked key | Partly | Hashed at rest, per-customer revocation, rotation |
| Information disclosure in error responses | Partly | Depends on every throwing node being handled (§5.4) |

The rows marked **No** are the honest cost of skipping the gateway.

---

## 2. What the workflow does today

Verified against `workflows/IdpCrN3cdER8bh16.json`:

```
Webhook (path: orders, authentication: None, responseMode: responseNode)
  → Has Order File? → Read Order File → Normalize Order
  → Lookup Customer   (filters: customer_id = {{ $json.body.customerId }})
  → Customer Found?
  → Load Config → Build Context → ...
```

Two facts that matter:

1. **`customerId` is client-asserted.** It arrives in the request body and is used to look up `api_customers`. Possession of a customer id is currently the only credential, and customer ids are guessable (`cust_0042` style).
2. **`api_customers` already has `is_active`**, and `Build Context` already rejects inactive customers. So half the authorisation model exists; it is missing the authentication half.

Also note: the endpoint accepts **both** `application/json` and `multipart/form-data` (an `order` part plus an optional `artWork` image), and `rawBody` is **off**. Any authentication step must therefore preserve binary data — see §5.1.

---

## 3. Target design

```
 customer
   │  POST /webhook/orders
   │  X-API-Key: fbt_live_<32 bytes>
   ▼
 Webhook ──► Authenticate (hash the key) ──► Key present?
                                              │ no  → 401
                                              ▼ yes
                                          Lookup Customer
                                          (api_key_hash, is_active)
                                              │ no row → 401
                                              ▼ row
                                          Body customerId matches key owner?
                                              │ no  → 403
                                              ▼ yes
                                          Bind identity → existing pipeline
```

Three rules:

- **The key is the identity.** Everything downstream uses `customer_id` from the matched row, never from the body.
- **Fail closed.** A missing, unknown, or inactive key stops at a `Respond to Webhook` node. No branch proceeds "just in case".
- **One error shape.** 401 for authentication failures, 403 for identity mismatch, 422 for validation. Never reveal whether a customer exists.

---

## 4. Data model change

Add three columns to the `api_customers` Data Table:

| Column | Type | Purpose |
|---|---|---|
| `api_key_hash` | String | SHA-256 hex of the issued key. Never the key itself. |
| `key_prefix` | String | First 12 chars, e.g. `fbt_live_a1b2`. For logs and support. |
| `key_issued_at` | Date | Rotation bookkeeping. |

Optional, for rotation without downtime:

| Column | Type | Purpose |
|---|---|---|
| `api_key_hash_prev` | String | Previous key, accepted during a rotation window. |

**Why SHA-256 and not bcrypt/argon2.** API keys are 256 bits of randomness, not human-chosen passwords. There is no dictionary to attack, so a slow KDF buys nothing and costs you the ability to look the key up by index. Unsalted SHA-256 is the correct choice here — and it lets `Lookup Customer` filter on the hash directly.

**Do not** reuse `api_key_hash` for anything displayable. `key_prefix` exists for that.

---

## 5. Implementation

> **Do this on staging first.** Create the `api_customers` columns by hand in the staging instance — Data Table schemas are not migrated by importing workflow JSON.

### 5.1 New node: `Authenticate` (Code)

Insert **immediately after the `Webhook` node**, before `Has Order File?`. It only *parses* the key — hashing happens in a Crypto node (§5.2), because the Code node sandbox has no WebCrypto.

```js
// Parses the presented API key. Hashing happens in the Crypto node (§5.2).
// Binary is passed through so multipart/artWork still works.
const out = [];

for (const item of $input.all()) {
  const h = item.json.headers ?? {};
  // n8n lower-cases header names.
  const raw =
    h["x-api-key"] ??
    (typeof h["authorization"] === "string"
      ? h["authorization"].replace(/^Bearer\s+/i, "")
      : undefined);

  const key = typeof raw === "string" ? raw.trim() : "";
  const ok = key.length >= 20;

  out.push({
    json: {
      ...item.json,
      auth: {
        ok,
        reason: ok ? undefined : "MISSING_OR_SHORT_KEY",
        key_to_hash: key,
        key_prefix: key.slice(0, 12),          // safe to log
        presented_customer_id: item.json.body?.customerId ?? null,
      },
    },
    binary: item.binary,                      // REQUIRED for multipart orders
  });
}

return out;
```

**Why `binary: item.binary` matters.** `Has Order File?` checks `$binary.order` and `Read Order File` extracts it. Drop binary here and every multipart order silently loses its payload.

**Why not WebCrypto.** `globalThis.crypto` is **undefined** in the Code node sandbox (n8n 2.x task runner) — `crypto.subtle.digest(...)` throws `Cannot read properties of undefined`, and the webhook returns a 500 instead of 401. `require('crypto')` is no better: it needs `NODE_FUNCTION_ALLOW_BUILTIN`, which you cannot set on n8n Cloud. The built-in **Crypto** node has neither problem.

### 5.2 New nodes: `Key Present?` (IF) and `Hash API Key` (Crypto)

Hash **after** the gate, so junk requests never reach the crypto node:

```
Authenticate → Key Present?
                 │ true  → Hash API Key → Has Order File?
                 └ false → Respond Unauthorized (401)
```

**`Key Present?`** — IF, condition Boolean **is true** on `{{ $json.auth.ok }}`. It must be a *Boolean* operator: comparing a boolean to the string `"true"` under strict type validation throws `Wrong type … expecting a string`, which surfaces as a 500 on every request.

**`Hash API Key`** — Crypto node (`n8n-nodes-base.crypto`):

| Field | Value |
|---|---|
| Action | **Hash** |
| Type | `SHA256` (default) |
| Encoding | `HEX` (default) |
| Value | `{{ $json.auth.key_to_hash }}` |
| Property Name | `api_key_hash` |

The node copies the incoming item and writes the hash into `api_key_hash`, **preserving `binary`** — so multipart orders still work. Name it `Hash API Key` rather than accepting n8n's default `Crypto`; expressions resolve node names by exact string, and a mismatch fails with `Referenced node doesn't exist`.

### 5.3 Rewire `Lookup Customer`

Replace the filter:

| | Before | After |
|---|---|---|
| Key | `customer_id` | `api_key_hash` |
| Value | `{{ String($json.body.customerId) }}` | `{{ $('Hash API Key').first().json.api_key_hash }}` |
| Additional | — | `is_active` with condition **is true** |

Keep `matchType: allConditions`, `limit: 1`.

**Use the node reference, not `$json`.** The Data Table node replaces its input with the matched row, so anything you need from the request should be referenced explicitly: `$('Authenticate').first().json...`, `$('Webhook').first().json...`.

### 5.4 Response nodes

`Customer Found?` now means "does this key map to an active customer". Rewire it:

- **True** → `Load Config` (unchanged).
- **False** → **`Respond Unauthorized`**, status `401`, body `{"error":"UNAUTHORIZED"}`.

Rename/repurpose the existing `Respond Unknown Customer` (currently `422` and it echoes the supplied `customerId` back, which both leaks input and hints at customer existence). A neutral 401 is strictly better.

Add one more check — **`Body Customer Mismatch?`** (IF), after `Customer Found?`:

```
{{ $('Authenticate').first().json.auth.presented_customer_id !== null
   && $('Authenticate').first().json.auth.presented_customer_id !== $json.customer_id }}
```

**True → `Respond Identity Mismatch`**, status `403`, body `{"error":"IDENTITY_MISMATCH"}`.

If your clients may omit `customerId` entirely, also **bind** the authenticated identity so downstream code never sees a null. In `Build Context`, `customerId` currently feeds the idempotency key:

```js
const idem_key = `${b.customerId}|${customer_ref}`;
```

Move the customer lookup above that line and overwrite the body value:

```js
const cust = $('Lookup Customer').all().map((i) => i.json)[0] ?? {};
if (cust.customer_id) b.customerId = cust.customer_id;   // authenticated identity wins
const idem_key = `${b.customerId}|${customer_ref}`;
```

This keeps the idempotency key trustworthy and leaves the rest of `Build Context` untouched.

### 5.5 Error handling — and a correction

An **Error Trigger workflow cannot respond to the original webhook request.** By the time it runs, n8n has already decided the HTTP response, and it returns its own error body (which can include node names and stack traces). Setting `settings.errorWorkflow` gives you an alert, not a clean response contract.

To guarantee your documented error shape, handle errors at the node that can throw:

1. For every HTTP Request node reaching VTiger or Stripe, set **On Error → Continue (using error output)** and wire that output to a `Respond to Webhook` node.
2. Keep the existing `neverError: true` pattern on `Create SalesOrder` — it is the same idea.
3. Add an error output to `Read Order File` (malformed upload) and to the Data Table nodes (storage failure).
4. Still set `settings.errorWorkflow` to an alerting workflow, so unhandled exceptions page you — just don't expect it to shape the response.

Unhandled exceptions will still produce n8n's default 500 with a message. That is the residual leak you accept by not having a gateway; keep the number of throwing nodes small and handled.

---

## 6. Key management

### 6.1 Issue a key

```bash
KEY="fbt_$(openssl rand -hex 32)"          # 64 hex chars, 256 bits
echo "Key (give to customer, show once): $KEY"
printf '%s' "$KEY" | openssl dgst -sha256 -r | cut -d' ' -f1   # api_key_hash
echo "${KEY:0:12}"                                              # key_prefix
```

Store only `api_key_hash`, `key_prefix`, `key_issued_at`. The plaintext key goes into a password manager and the customer's secret store. It is never committed, never emailed in a thread, and never logged.

Prefix keys by environment (`fbt_test_`, `fbt_live_`) so a staging key in production is obvious.

### 6.2 Rotate without downtime

1. Generate the new key; write its hash to `api_key_hash_prev`.
2. Tell the customer to switch; accept **either** column during the window. Add a second filter using `matchType: anyCondition` on `api_key_hash` / `api_key_hash_prev`.
3. After the customer confirms, move the new hash into `api_key_hash`, blank `api_key_hash_prev`.

Rotation with no overlap window is an outage. Decide the overlap length now (7 days is reasonable).

### 6.3 Revoke

Set `is_active = false`. Takes effect on the next request — no deploy, no restart. This is the main reason to authenticate against the table rather than using n8n's Header Auth credential, which holds a single shared value.

---

## 7. Deploying the change across environments

Three traps, all specific to versioned n8n deployments:

1. **Data Table IDs are instance-scoped.** Your workflow JSON references literal ids like `{"value":"R5qrBqVvgf8IB7uS","cachedResultName":"api_customers"}`. That id does not exist on another instance. After importing into staging or Cloud production, **open each Data Table node and re-point it**; otherwise the workflow imports cleanly and fails at runtime.
2. **Schemas are not migrated by workflow import.** Add `api_key_hash`, `key_prefix`, `api_key_issued_at` by hand in each instance, and seed one row per customer per environment with a *different* key.
3. **Publish ≠ save (ADR-0007).** After editing: Save → Publish → confirm `versionId === activeVersionId` → only then test the **production** webhook. A passing test-URL run proves nothing.

Keep staging and production keys distinct. A staging key must never authenticate against production.

---

## 8. Test matrix

Run on staging before promoting.

| # | Test | Expected |
|---|---|---|
| 1 | Valid key, valid order | `201` + `order_id`; ledger row `RECEIVED/ACCEPTED` |
| 2 | No `X-API-Key` | `401`, no customer lookup, no VTiger call |
| 3 | Wrong key | `401`, identical body to #2 (no enumeration signal) |
| 4 | Valid key, `is_active = false` | `401` |
| 5 | Key for customer A, body says customer B | `403 IDENTITY_MISMATCH`, nothing created |
| 6 | Key for customer A, body omits `customerId` | `201`, order attributed to A |
| 7 | Valid key, multipart with `artWork` JPEG | `201`; artwork uploaded; **binary survived `Authenticate`** |
| 8 | Malformed upload | clean 4xx, not an n8n stack trace |
| 9 | Same `Idempotency` key twice | second returns replay (`201`), one SalesOrder |
| 10 | In-flight duplicate | `409` |
| 11 | Key rotated (old key still valid) | `201` during overlap window |
| 12 | Key revoked | `401` immediately |
| 13 | VTiger 429 | retryable status, no duplicate order |
| 14 | Oversized payload | rejected before any CRM call |

Test 7 is the regression that catches the binary-passthrough mistake. Test 3 and #5 are the security assertions.

---

## 9. Response contract

| Condition | Status | Body |
|---|---|---|
| Accepted | `201` | `{ order_id, status }` |
| Idempotent replay | `201` | stored response |
| In progress | `409` | `{ error: "IN_PROGRESS" }` |
| Missing/invalid/revoked key | `401` | `{ error: "UNAUTHORIZED" }` |
| Body identity ≠ key identity | `403` | `{ error: "IDENTITY_MISMATCH" }` |
| Validation failure | `422` | `{ error: "VALIDATION_FAILED", details }` |
| No card on file | `402` | existing behaviour |
| VTiger transient (429/5xx) | `503` + `Retry-After` | retryable |
| VTiger permanent | `502` | `{ error: "CRM_REJECTED" }` |

Distinguishing `503` from `502` matters: ADR-0003 says a 429 is retryable, and a client that sees `502` will not retry.

---

## 10. About the URL — decide once

`POST https://<instance>.app.n8n.cloud/webhook/orders`

- **Path is trivially guessable.** Obscurity is not a control; the key is.
- **You do not control this domain.** Every customer hard-codes it. Moving to `api.yourdomain.com` later is a breaking change for all of them.
- **Cloud does not give you a custom domain** on the instance itself.

Two cheap mitigations, worth doing before the first customer integrates:

1. **Version the path now:** serve `POST /webhook/v1/orders` (and keep `orders` as an alias during transition). Free today, painful later.
2. **Record the URL decision in the ADR** as an explicit accepted risk, with the trigger for revisiting (second customer, branded domain requirement, or quota need).

---

## 11. Hardening checklist

- [ ] `api_key_hash`, `key_prefix`, `key_issued_at` added in **every** environment
- [ ] Every customer row hashed; no plaintext keys anywhere
- [ ] `Authenticate` passes `binary` through
- [ ] `Lookup Customer` filters on `api_key_hash`, not `customer_id`
- [ ] `Build Context` idempotency key uses the authenticated `customer_id`
- [ ] 401 path returns an identical body for missing vs unknown key
- [ ] 403 path tested with a cross-customer body
- [ ] Every VTiger/Stripe HTTP node has an error output wired to a Respond node
- [ ] `settings.errorWorkflow` set (alert only, not response shaping)
- [ ] Production `versionId === activeVersionId` verified after publish
- [ ] Editor not publicly reachable; no shared logins
- [ ] Key rotation overlap window documented and rehearsed once
- [ ] Staging keys differ from production keys
- [ ] Uptime check on `POST /webhook/orders` with a canary key

---

## 12. When this stops being enough

Add a gateway (see `zuplo-setup.md`) when any of these is true:

- You need **per-customer rate limits** — §5.5 is optional and node-heavy, because Code nodes cannot read Data Tables.
- You need a **domain you control**, or a fourth customer.
- You need **schema validation before execution** (each rejected request costs an execution).
- You need **request-level audit logs** beyond n8n's 7/30-day retention.
- An abuse incident shows you have no lever short of disabling a customer.

Note what does **not** change when you add the gateway: this authentication stays. The gateway adds throttling, validation, and a stable front door — it does not make n8n Cloud private.

---

## 13. Decision log

| Decision | Rationale | Revisit if |
|---|---|---|
| Per-customer key in `api_customers`, not n8n Header Auth | Header Auth holds one shared value: no per-customer revocation | You consolidate onto JWT |
| SHA-256 at rest, not bcrypt | 256-bit random keys; enables indexed lookup | Keys ever become human-chosen |
| Identity from key, body `customerId` validated then overwritten | Removes client-asserted identity | Never |
| No HMAC signature | TLS + key + idempotency covers the threat model; HMAC over the body conflicts with multipart (`rawBody: false`) | A third party sits in the path |
| `401` reused for unknown customer | Prevents customer enumeration | Support needs to distinguish (then log, don't respond) |
| No gateway yet | 1–3 known customers; gateway adds a vendor and a second codebase | Second customer, or any row in §12 |

---

*Cross-references: ADR-0002 (idempotency store), ADR-0003 (VTiger retryability), ADR-0005 (SalesOrder contract), ADR-0007 (publish ≠ save), OPEN-QUESTIONS #4 (webhook auth), #9 (async payment webhook), `zuplo-setup.md` (gateway option).*

# How To: Put Zuplo in Front of the FBT Order API

**Status:** Draft — validate the three "spike" items in §9 before building on it.
**Scope:** Standing up a Zuplo gateway in front of n8n for `order.submit_v2`, the Stripe webhook, and the catalog webhooks.
**Out of scope:** The VTiger staging strategy, building the async order-status workflow, and workflow promotion itself (see ADR-0007 and the deployment roadmap).
**Estimated effort:** 3–4 hours for a working gateway in front of **staging**; roughly a day for the n8n-side changes.

---

## 0. What you are building

```
 customer / Stripe
        │  HTTPS, API key
        ▼
 ┌─────────────────────────┐
 │  Zuplo (edge)           │   auth, key validation, rate limit, size limit,
 │  api.example.com        │   schema validation, Stripe signature check,
 └───────────┬─────────────┘   HMAC-sign the forward, logging
             │  HMAC-signed, shared secret
             ▼
 ┌─────────────────────────┐
 │  n8n (Cloud)            │   verify HMAC ✓ → business logic → idempotency
 │  /webhook/orders        │   (nothing else moves here)
 └─────────────────────────┘
```

**The boundary rule.** Zuplo owns *API concerns*: authentication, authorisation, rate limiting, request shape, transport signatures. n8n owns *order semantics*: the canonical order model, the idempotency marker, VTiger, Stripe, state transitions. If you find yourself writing order mapping in a Zuplo policy, stop — it belongs in n8n.

**Why the gateway must sign.** n8n Cloud has no firewall, no IP allowlist, and no way to make its webhooks private. Anyone who learns the `*.app.n8n.cloud` webhook path can reach it directly. So the gateway cannot be the only door — it has to be the only door that *can produce a valid signature*. That is what makes this architecture safe on Cloud.

---

## 1. Prerequisites

| Item | Notes |
|---|---|
| Zuplo account | Free tier is enough (100K req/mo, 100 API keys, 5 environments). Custom domain needs Builder, $25/mo. |
| n8n staging instance | Cloud **Starter** is fine. The n8n Public API is included on Starter/Pro (not on the free trial). |
| n8n production instance | Cloud **Pro**. Do not point Zuplo at production until staging passes §9. |
| Stripe | Test keys and a test webhook secret for staging; live for production. |
| GitHub repo | Zuplo deploys from Git (GitOps). Use a repo you control. |
| Secrets | Generate once per environment (see below). Store in a password manager **and** the respective platform's secret store. |

Generate the shared gateway secret (32 random bytes, hex or base64):

```bash
openssl rand -hex 32
```

You need three per environment:

| Secret | Where it lives | Used for |
|---|---|---|
| `GATEWAY_HMAC_SECRET` | Zuplo env var + n8n credential | Signing/verifying forwarded requests |
| `STRIPE_WEBHOOK_SECRET` | Zuplo env var | Stripe signature verification at the edge |
| Customer API keys | Zuplo API key service | Issued per customer, never shared |

> **Never reuse the staging secret in production.** A leaked staging secret must not let anyone sign requests that production n8n will accept.

---

## 2. Create the Zuplo project

1. Sign up at `portal.zuplo.com`.
2. **Create Project** → name it `fbt-order-api`.
3. Choose **GitHub** as the source of truth and point it at your repo (Zuplo writes `zuplo.jsonc`, `config/policies.json`, `config/routes.oas.json`, and `modules/`).
4. Create the environments: **Development**, **Staging**, **Production**. Free tier allows 5.
5. For each environment, add environment variables (Settings → Environment Variables):

| Variable | Development | Staging | Production |
|---|---|---|---|
| `N8N_BASE_URL` | `http://localhost:5678` | `https://<staging>.app.n8n.cloud` | `https://<prod>.app.n8n.cloud` |
| `GATEWAY_HMAC_SECRET` | dev secret | staging secret | production secret |
| `STRIPE_WEBHOOK_SECRET` | `whsec_...` (test) | `whsec_...` (test) | `whsec_...` (live) |

> Free/Builder allows 50 env vars per environment and ~5 KB per value. Plenty.

---

## 3. Define the API surface

Zuplo is OpenAPI-first: the spec you commit is both the contract and the source of validation. Create four routes.

| Method | Path | Upstream (n8n) | Auth | Notes |
|---|---|---|---|---|
| `POST` | `/v1/orders` | `/webhook/orders` | Customer API key | The order submission endpoint |
| `GET` | `/v1/orders/{orderId}` | `/webhook/orders/status` | Customer API key | **To build** — status/state read |
| `POST` | `/v1/hooks/stripe` | `/webhook/stripe` | Stripe signature | No API key; high rate limit |
| `POST` | `/v1/catalog` | `/webhook/catalog` | Admin API key | Consumed by `load.sh` |

Two contract decisions to lock before you write the spec:

1. **`POST /v1/orders` returns `202 Accepted`**, not `200`, with a body like:
   ```json
   { "order_id": "TS-20261028-A1B2C3", "status": "RECEIVED",
     "status_url": "https://api.example.com/v1/orders/TS-20261028-A1B2C3" }
   ```
2. **Idempotency is expressed at the edge, enforced in n8n.** Accept an `Idempotency-Key` header (and keep `customerReferenceNumber` inside the body). Zuplo forwards it; n8n's `order_idempotency` table remains the single source of truth. Do **not** implement idempotency in a Zuplo policy.

**Why 202.** Zuplo's free tier caps a request at **30 seconds**; paid tiers raise that, but a buffered origin response still hits a **180-second read timeout** (HTTP 524). n8n Cloud Starter *also* has a 180-second execution timeout. A synchronous VTiger-create + Stripe-charge path with 429 retries will eventually exceed both, and the customer will retry — which is exactly the duplicate-order scenario your ADRs exist to prevent. Accept fast, process slowly, expose the state.

---

## 4. Route policies

Configure per route:

**`POST /v1/orders`** (inbound, in order):
1. `request-size-limit-inbound` — cap the body (e.g. 64 KB; the largest test payload is well under this).
2. `api-key-inbound` — validates the customer key against Zuplo's key service; `allowUnauthenticatedRequests: false`.
3. `rate-limit-inbound` — per key. Start conservative: 60 requests/minute. Remember n8n Cloud Starter allows only **5 concurrent executions**; the gateway should absorb bursts before they become n8n queue depth.
4. `request-validation-inbound` — validates against the OpenAPI schema, so malformed orders never consume an n8n execution.
5. `custom-code-inbound` — the signing policy from §5 (must run **last**, after everything that can reject the request).

**`GET /v1/orders/{orderId}`** — same auth, higher rate limit, no size limit.

**`POST /v1/hooks/stripe`** (inbound):
1. `stripe-webhook-verification-inbound` with `signingSecret: $env(STRIPE_WEBHOOK_SECRET)` and `tolerance: 300`.
2. `custom-code-inbound` — signing policy (so n8n has exactly one verification path).
3. **No API key**, no per-key rate limit. Stripe retries on failure; rate-limiting Stripe will cause retry storms. Use a high global limit only.

**`POST /v1/catalog`** (inbound):
1. `request-size-limit-inbound` (the catalog JSON can be large — measure it first; 1 MB is a reasonable cap).
2. `api-key-inbound` with an **admin** consumer.
3. `custom-code-inbound` — signing policy.

> Zuplo does not ship a dedicated CORS policy in the standard set. If `catalog.admin` needs browser access, handle preflight with `custom-code-inbound` and restrict the origin explicitly. Do not use `*` on authenticated routes (OPEN-QUESTIONS #8).

---

## 5. The signing policy

This is the only custom code you need. Create `modules/fbt-signature.ts`.

```ts
import { ZuploContext, ZuploRequest } from "@zuplo/runtime";

const enc = new TextEncoder();

function toHex(buf: ArrayBuffer): string {
  return [...new Uint8Array(buf)]
    .map((b) => b.toString(16).padStart(2, "0"))
    .join("");
}

async function hmacHex(secret: string, message: string): Promise<string> {
  const key = await crypto.subtle.importKey(
    "raw",
    enc.encode(secret),
    { name: "HMAC", hash: "SHA-256" },
    false,
    ["sign"],
  );
  return toHex(await crypto.subtle.sign("HMAC", key, enc.encode(message)));
}

export default async function (
  request: ZuploRequest,
  context: ZuploContext,
  options: { secret: string },
) {
  const t = Math.floor(Date.now() / 1000).toString();
  const path = new URL(request.url).pathname;
  const canonical = `${t}.${request.method.toUpperCase()}.${path}`;

  request.headers.set("x-fbt-timestamp", t);
  request.headers.set("x-fbt-signature", `v1=${await hmacHex(options.secret, canonical)}`);

  // Zuplo resolves the consumer from the API key; pass identity downstream.
  if (request.user?.sub) {
    request.headers.set("x-fbt-consumer", String(request.user.sub));
  }

  // Never trust a client-supplied value for these.
  request.headers.delete("x-fbt-gateway");
  request.headers.set("x-fbt-gateway", "zuplo");

  context.log.info({ msg: "signed forward", path, consumer: request.user?.sub });
  return request;
}
```

Register it once in `config/policies.json`:

```json
{
  "name": "fbt-signature",
  "policyType": "custom-code-inbound",
  "handler": {
    "export": "default",
    "module": "$import(./modules/fbt-signature)",
    "options": { "secret": "$env(GATEWAY_HMAC_SECRET)" }
  }
}
```

**Canonical string:** `timestamp.method.path`.

> `crypto.subtle` is fine **here** — this code runs on Zuplo's Workers runtime, where WebCrypto is a first-class global. The restriction in §6 applies only to n8n's Code-node sandbox.

**No body hash, deliberately.** The order endpoint accepts `multipart/form-data` (an `order` part plus an optional `artWork` image), so the n8n Webhook node must leave **Raw Body off** — enabling it stops n8n from parsing multipart at all, and the artwork path breaks. Without raw bytes there is nothing stable to hash, so the signature covers `timestamp.method.path` only.

That is sufficient for the threat model: TLS already guarantees body integrity in transit, and the signature's job is to prove the request traversed Zuplo (so nobody can bypass the gateway by calling the n8n webhook directly). If the API ever becomes JSON-only, add the body hash back.

---

## 6. Verify in n8n

**Do not do the HMAC inside a Code node.** `globalThis.crypto` is **undefined** in n8n's Code-node sandbox (the 2.x task runner) — `crypto.subtle.*` throws `Cannot read properties of undefined`, and the webhook returns a 500 instead of 401. `require('crypto')` is no better: it needs `NODE_FUNCTION_ALLOW_BUILTIN`, which you cannot set on n8n Cloud.

Use the built-in **Crypto** node for the HMAC, then a small Code node for the clock-skew and signature comparison.

### 6.1 Webhook node settings

- **HTTP Method:** POST
- **Path:** `orders`
- **Authentication:** None (the HMAC is the authentication)
- **Respond:** `Using 'Respond to Webhook' Node`
- **Options → Raw Body:** **leave OFF**

Raw Body must stay off. The same webhook accepts `multipart/form-data` with an `artWork` file, and enabling raw body stops n8n parsing multipart at all — the artwork path silently breaks. The signature covers `timestamp.method.path`, not the body, so the raw bytes are not needed.

### 6.2 Crypto node: the expected signature

Insert after the Webhook node and name it `Sign Gateway Request`:

| Field | Value |
|---|---|
| Action | **Hmac** |
| Type | `SHA256` |
| Encoding | `HEX` |
| Value | `{{ $('Webhook').first().json.headers['x-fbt-timestamp'] + '.POST./v1/orders' }}` |
| Property Name | `signature_expected` |
| Credentials | a **Crypto** credential whose *HMAC Secret* is `GATEWAY_HMAC_SECRET` |

Two details that bite:

- The path in the Value expression must be the path **Zuplo signed** (`/v1/orders`), not the n8n path (`/webhook/orders`). Add a node per proxied route if you expose more than one.
- The secret lives in the Crypto credential's **HMAC Secret** field, so it is encrypted at rest and never appears in the workflow JSON. Do not put it in a node parameter — that JSON is committed to git.

### 6.3 Code node: skew and constant-time compare

Named `Verify Gateway Signature`, placed after the Crypto node. It performs **no** cryptography:

```js
const MAX_SKEW_SECONDS = 300;
const item = $input.first();
const headers = item.json.headers ?? {};
const t = headers["x-fbt-timestamp"];
const sigHeader = headers["x-fbt-signature"] ?? "";

if (!t || !sigHeader.startsWith("v1=")) {
  throw new Error("Missing gateway signature");
}

const skew = Math.abs(Math.floor(Date.now() / 1000) - Number(t));
if (!Number.isFinite(skew) || skew > MAX_SKEW_SECONDS) {
  throw new Error(`Signature timestamp outside ${MAX_SKEW_SECONDS}s window`);
}

const expected = String(item.json.signature_expected ?? "").toLowerCase();
const provided = sigHeader.slice(3).toLowerCase();

if (expected.length !== provided.length) throw new Error("Invalid gateway signature");

let diff = 0;
for (let i = 0; i < expected.length; i++) {
  diff |= expected.charCodeAt(i) ^ provided.charCodeAt(i);
}
if (diff !== 0) throw new Error("Invalid gateway signature");

return [{ json: item.json, binary: item.binary }];
```

`binary: item.binary` is required — without it, multipart orders lose their payload before `Has Order File?` and the `artWork` upload silently stops working.

### 6.4 Response

Use a `Respond to Webhook` node for **every** terminal path:

| Outcome | Status | Body |
|---|---|---|
| Accepted (sync) | `202` | `{ order_id, status: "RECEIVED", status_url }` |
| Duplicate replay | `200` | stored response from the idempotency row |
| Validation failure | `400` | `{ error: "VALIDATION_FAILED", details }` |
| Auth failure | `401` | `{ error: "UNAUTHORIZED" }` |
| VTiger transient failure | `503` + `Retry-After` | do **not** return `502` for a 429/5xx |
| VTiger permanent failure | `502` | `{ error: "CRM_REJECTED" }` |

An n8n webhook that is left on "Respond Immediately" returns **200 even when the workflow crashes**. The client then believes the order was accepted. Never leave it on the default.

---

## 7. Wire up local development

```bash
git clone <your-repo> && cd <your-repo>
npx zuplo@latest link          # link the local checkout to the Zuplo project
npx zuplo@latest dev           # runs the gateway locally on http://localhost:9000
```

Point the Development environment's `N8N_BASE_URL` at your local n8n (`http://localhost:5678`). This is where you iterate — do not debug the signing policy against production.

Deploy:

```bash
npx zuplo@latest deploy        # or push to GitHub for GitOps
```

---

## 8. Test matrix

Run every row against **staging** before touching production.

| # | Test | Command / action | Expected |
|---|---|---|---|
| 1 | Happy path | `curl -X POST .../v1/orders -H "Authorization: Bearer <key>" -d @order.json` | `202` + `order_id`; execution visible in n8n |
| 2 | Missing key | same, no header | `401` |
| 3 | Wrong key | bogus bearer token | `401` |
| 4 | Oversize body | 100 KB junk | `413` |
| 5 | Malformed order | valid JSON, missing required field | `400`, **no** n8n execution |
| 6 | Forged direct hit | POST the n8n webhook URL directly, no signature | `401` from n8n (proves the gateway is not bypassable) |
| 7 | Replay | same body, `x-fbt-timestamp` 10 min old | `401` (skew) |
| 8 | Rate limit | 70 requests in a minute | `429` after the configured cap |
| 9 | Duplicate order | same `Idempotency-Key` twice | second returns the stored response, one SalesOrder |
| 10 | Stripe webhook | `stripe trigger payment_intent.succeeded` | `200`, execution recorded; bad signature → `400` |
| 11 | Catalog publish | `./load.sh` with the new admin key | catalog updated |
| 12 | Status poll | `GET /v1/orders/{id}` | `200` + current state |

Rows 5, 6, and 9 are the ones that justify the architecture. If 5 or 6 fail, stop.

---

## 9. Spike these three things first

Do these *before* building the rest. Each one can force a redesign.

1. **HMAC verification end to end.** Send a signed request through `zuplo dev` and confirm the Crypto node's `signature_expected` matches `x-fbt-signature`. The canonical string must be identical on both sides — a path mismatch (`/v1/orders` vs `/webhook/orders`) is the failure you are looking for.
2. **202 + async status path.** Confirm you can return `202` from the order webhook and that a separate status workflow or node can read the idempotency row. Without this, the 30-second free-tier limit and the proxy's buffered-response ceiling will eventually return `524`/`522` while the order keeps processing.
3. **Stripe verification at the edge.** Confirm the `stripe-webhook-verification-inbound` policy accepts a real `stripe trigger` payload with your test secret, *and* that the re-signed request passes n8n verification.

---

## 10. Go-live checklist

Order matters. This is the sequence that prevents the ADR-0007 failure mode.

1. Workflows committed, imported, **and published** on the target n8n instance.
2. `GET /api/v1/workflows/{id}` confirms `active: true` and the expected `versionId`.
3. Environment variables set in Zuplo Production; secrets differ from staging.
4. API keys issued **per customer** in Zuplo; delivered out-of-band, never in email threads.
5. `load.sh` updated: `CATALOG_AUTH_HEADER=Authorization`, value `Bearer <admin key>`, `CATALOG_WEBHOOK_PATH=/v1/catalog`, `N8N_URL=https://api.example.com`.
6. Stripe live webhook endpoint registered at `https://api.example.com/v1/hooks/stripe` with the live signing secret.
7. Canary order through the public endpoint → 202 → poll to `ACCEPTED` → SalesOrder visible in VTiger → charge visible in Stripe.
8. Replay the same `Idempotency-Key` → stored response, **no second SalesOrder**.
9. Alarms: gateway 5xx rate, 429 rate, n8n 5xx rate, canary failure.
10. Direct-hit test (#6) repeated against **production**.

---

## 11. Operations

**Failure modes to expect**

| Symptom | Cause | Action |
|---|---|---|
| `522` from Zuplo | TCP connect to n8n took >19s | n8n cold start or platform incident; check n8n status page |
| `524` from Zuplo | n8n produced no response within 180s | Order is probably still processing — do **not** retry blindly; check the idempotency row |
| `429` from Zuplo | Per-key limit hit | Customer issue; check for retry loops on their side |
| `401` from n8n but `200` from Zuplo | Secret mismatch between environments | Rotate/realign `GATEWAY_HMAC_SECRET` |
| Gateway outage | Zuplo incident | Order intake is down. Break-glass: ops can sign manually with the shared secret (§11.1) |

**11.1 Break-glass.** Keep a small `sign-and-post.js` script outside the repo that signs a request with `GATEWAY_HMAC_SECRET` and posts directly to the n8n webhook. It is the only way to submit an order if Zuplo is down. Keep the secret in the password manager, restrict who holds it, and log every use.

**11.2 Key rotation.** Rotate `GATEWAY_HMAC_SECRET` by adding the new value to n8n as a second accepted secret, cutting Zuplo over, verifying, then removing the old one. Rotation without an overlap window is an outage.

**11.3 What it costs.** Free tier (100K req/mo) covers ~1,500 orders/month comfortably. Builder at $25/mo adds custom domains (listed as $25/mo for 2 domains) — you do not otherwise need it. Enterprise starts at $1,000/mo for SSO/SLA/VPC: not justified here.

**11.4 What the gateway does not fix.** It does not make n8n state durable, does not replace the idempotency table, and does not give you order-level observability in n8n. Those remain open items in `OPEN-QUESTIONS.md` and ADR-0002.

---

## 12. Decision log for this document

| Decision | Rationale | Revisit if |
|---|---|---|
| Zuplo signs; n8n verifies | Cloud has no private webhooks; signature is the only way to prevent bypass | You move to self-hosted and can use a private network |
| `202` + status endpoint | 30s free-tier cap, 180s origin read timeout, 180s Cloud execution timeout | You have a proven sub-second CRM+payment path |
| Idempotency stays in n8n | Single source of truth; gateway must not own order semantics | You migrate to a Postgres ledger (ADR-0002 tripwire) |
| API keys per customer in Zuplo | Replaces ad-hoc `headerAuth`; enables per-customer limits | Customer count outgrows the free tier's 100 |
| No business logic in policies | Avoids a second codebase and split-brain semantics | Never |

---

*Cross-references: ADR-0002 (idempotency store), ADR-0003 (VTiger retryability), ADR-0005 (SalesOrder contract), ADR-0007 (publish ≠ save), OPEN-QUESTIONS #4 (webhook auth), #8 (CORS), #9 (async payment webhook).*

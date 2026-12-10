# FBT API – n8n Implementation Review

Dec 2, 2026 · Daniel Shen

## Verdict

The error-handling logic is unusually careful, but there is far too much machinery for an MVP serving 1–2 customers. Most of that comes from design choices, not from n8n itself. The review covered the 8 published workflows on localhost:5678, 202 nodes in total.

## What's good

- **Correctness thinking.** The idempotency key is `customerId|customerReferenceNumber`, and a request hash catches the same key reused with a different payload. The Stripe `Idempotency-Key` includes the payment attempt. Writes that time out are marked "unknown" rather than guessed. The design follows the error-handling spreadsheet closely.
- **Pricing safety.** `order.process` checks each line's `productNumber` against the catalog entry for its SKU, so a caller can't pair a cheap SKU with a different product. The same check blocks injection into the VTiger query.
- **Identity.** Authentication overrides any `customerId` sent in the body.

## Why it feels complicated

`order.submit_v2` alone has 101 nodes: 30 Respond nodes, 20 Code nodes holding about 31K characters of JS, 16 Data Table operations, and three switches with 12, 8 and 8 outputs. Three root causes drive that count.

1. **A lock manager built on a spreadsheet.** n8n Data Tables have no unique constraints and no transactions. So the workflow does its own claim, re-reads the row to detect a race, deletes the loser's row, runs heartbeats and owner checks, and calls a 24-node `order.stale_reclaim` to recover from crashes. About 35–40 nodes exist only to fake what one `INSERT … ON CONFLICT DO NOTHING` does in Postgres. In broker terms, it is an exclusive consumer with redelivery, hand-built on a shared folder.
2. **Everything runs inside the HTTP request.** Creating the VTiger order, charging Stripe, marking it paid, finding or creating the Drive folder, writing a CSV per line item and uploading artwork all happen before the response. Every partial outcome then needs its own response: "Created (Upload Pending)", "Created (CRM Pending)", "Created (Fallback)". It is a long-running process modelled as synchronous request/reply.
3. **Each branch shapes its own response.** The strategy calls for one error envelope (principle 6), but 30 nodes each build JSON by hand. There should be one error responder and one success responder.

**Is it just n8n?** Partly. n8n has no block-scoped try/catch and draws every branch on the canvas, so a saga always looks busier than the same code would. But the three causes above account for most of the node count, and they are choices that can be reversed.

## Bugs and flaws found

Two are outright bugs (1, 2); the rest are design risks or clean-up.

| # | Where | Issue | Fix |
| --- | --- | --- | --- |
| 1 | Respond Payment Pending | `status: 'PAYMENT_UNKNOWN' ? 'payment_unknown' : 'payment_pending'` tests a fixed string, so callers always get `payment_unknown` | Compare against the row's `status` |
| 2 | Workflow settings | No error workflow is set (strategy principle 5). A throw outside an error branch, such as in Build Context or Prepare Payment Input, returns n8n's generic 500; after the claim, the ledger row stays `PROCESSING` until a stale reclaim | Add an Error Trigger workflow that logs, alerts and marks the row |
| 3 | api.authorize / Hash API Key | No hash type is set, so it appears to use n8n's default, MD5 | Switch to SHA-256 and re-hash stored keys |
| 4 | Order sequence | The SalesOrder is created before the card is charged. A decline leaves an unpaid SO in VTiger; a retry resumes payment, but nothing cleans up if the customer never retries | Decide explicitly: charge first, or treat "unpaid SO" as a valid VTiger state |
| 5 | Compute Tax, Build SalesOrder | California tax hard-coded at 7.25% in two Code nodes; California rates vary by district | Move to per-customer config; confirm with whoever handles tax |
| 6 | order.submit_v2 and workflow list | Dead nodes (`Students`; `Create CSV Data File → Build Uploads → Upload to Drive`), an empty validation `if` in Build Context, and old workflows `order.submit`, `order.submit_v2_backup`, `catalog.*` | Delete or archive |
| 7 | Validate Input, Build Context, Build SalesOrder | Empty-body check runs twice; address check runs twice | Validate once, up front |

## Simplification plan

These six changes take the build from 202 nodes to roughly 40 while keeping the idempotency guarantees.

| Change | Removes |
| --- | --- |
| Move the ledger to Postgres with `UNIQUE(idem_key)`, claiming with `INSERT … ON CONFLICT DO NOTHING RETURNING *` | The race, heartbeat and owner-check nodes |
| Drop `order.stale_reclaim` for now. Add a scheduled "stuck orders" report (rows left in PROCESSING or `*_UNKNOWN`) that alerts you, and resolve those by hand. At 1–2 customers, a person reading a dead-letter queue beats automatic redelivery. | 24 nodes, plus 8 switch outputs |
| Respond once payment and the sales order are done. n8n keeps running nodes after a Respond node, so do the Drive folder, CSV and artwork work afterwards and record the result in the ledger. | All the "Created (… Pending)" variants |
| Each stage returns `{ok, http_status, code, message, retryable}`, feeding one error responder and one success responder | About 28 Respond nodes |
| Merge `api.auth.gate` and `api.authorize` into one subworkflow of about 4 nodes | About 13 nodes |
| Merge Normalize, Validate, Build Context and Canonical into one "Validate & Build" Code node; merge pricing and tax | About 8 nodes |

```mermaid
flowchart LR
    A[Webhook] --> B[Auth] --> C[Validate and build] --> D[Price + tax] --> E["Claim ledger<br/>(Postgres upsert)"]
    E --> F["Create SO<br/>(VTiger)"] --> G["Charge card<br/>(Stripe)"] --> H[Mark SO paid] --> I[Respond 201]
    I -.-> J["Drive files<br/>(after response)"]
    F -. on failure .-> X["One error responder<br/>ok, http_status, code, message"]
    G -. on failure .-> X
    H -. on failure .-> X
```

Everything up to the 201 runs inside the request; Drive work happens afterwards, and any failure goes to the one error responder.

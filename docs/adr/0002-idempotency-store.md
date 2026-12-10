# ADR-0002: Use an n8n Data Table as the idempotency store (claim-first), with Postgres as the migration path

- **Status:** Accepted
- **Date:** 2026-10-08
- **Deciders:** Daniel Shen

## Context

`order.submit_v2` must be safe to retry. Clients and integrations retry on
network failures, timeouts, and gateway errors. The dangerous outcome is the
classic one:

```
customer submits order → API times out → customer retries → two orders created
```

The workflow already computes an idempotency key in `Build Context`:

```
idem_key = `${customer_id}|${customer_reference_number}`
```

but nothing uses it — there is no lookup, no store, and no uniqueness check.
`order_id` is generated randomly per request (`TS-YYYYMMDD-XXXXXX`), so a retry
produces a different order identity.

Constraints and system facts:

- **Expected volume is low** — roughly < 50 orders/day, offered to a small
  number of customers.
- **VTiger API calls are rate-limited**, which increases the chance of a
  transient failure on `Create SalesOrder` and therefore of a client retry.
- A lost or timed-out response is **indistinguishable from a failure**: the
  remote operation may have succeeded even when the caller sees an error.
- n8n's own documentation lists *"storing markers to prevent duplicate runs or
  control workflow triggers"* as an intended use of Data Tables.
- n8n Data Tables are **project-scoped**, limited to **200 MiB by default**
  (`N8N_DATA_TABLES_MAX_SIZE_BYTES`), and expose row operations including
  `If Row Exists`, `If Row Does Not Exist`, `Insert`, `Update`, `Upsert`,
  `Delete`, and `Get`.

## Decision

For the POC, use a dedicated **n8n Data Table (`order_idempotency`)** as the
idempotency store. Two things must hold:

1. **Claim-first.** Insert the idempotency row *before* calling VTiger — not
   after. This is the part that matters regardless of volume: if the CRM call
   times out or is rate-limited, the claim is already recorded, so the retry
   replays instead of creating a second SalesOrder.
2. **Store enough to replay.** The row must hold at least: `idem_key`,
   `order_id`, `status`, `vtiger_salesorder_id`, `response_json`,
   `created_at`, `updated_at`. A duplicate submission returns the stored result
   rather than re-processing.

Proposed row shape:

| Column | Type | Purpose |
| --- | --- | --- |
| `idem_key` | String | `${customer_id}|${customer_reference_number}` |
| `order_id` | String | `TS-…` id assigned to the first submission |
| `status` | String | `RECEIVED` / `ACCEPTED` / `REJECTED` / `FAILED_CRM` |
| `vtiger_salesorder_id` | String | set after CRM success |
| `response_json` | String | stored response for idempotent replay |
| `created_at` / `updated_at` | Date | cleanup + audit |

**Postgres is the documented migration target** when this stops being
sufficient.

## Consequences

Accepted, knowingly:

- **No unique constraint / no atomic claim.** Data Table `Upsert` matches on
  conditions, and n8n documents no atomic insert-if-absent. Two *simultaneous*
  identical submissions could both pass the existence check and both proceed.
  At the expected volume this is considered acceptable; the realistic duplicate
  source (retries seconds apart) is handled by the marker.
- **No TTL.** Rows accumulate. A scheduled `Delete` (e.g. by age) is required,
  but only once the replay window is decided.
- **Single instance, project-scoped.** The store does not span instances or
  projects.
- **No Code-node access.** Data Table values cannot be read from a Code node;
  the check must remain a Data Table node.

Tripwires that should trigger the move to Postgres:

- Order volume grows materially beyond the low-volume assumption.
- The system needs more than one n8n instance, or queue-mode horizontal workers.
- The 200 MiB Data Table cap (or its warning threshold) is approached.
- A duplicate order is attributed to the concurrency race.

## Alternatives considered

- **Postgres ledger** — the correct production answer, and the agreed migration
  target. Deferred because it adds infrastructure (a database container, schema,
  migrations, connection config) that is not justified at < 50 orders/day.
- **VTiger as the system of record + a local ledger** — viable and stronger
  against duplicates: make the SalesOrder's external key deterministic
  (e.g. `customerno` derived from the business identity) and search VTiger for
  an existing order before creating. Not chosen now; worth layering in later as
  belt-and-braces because it makes the CRM, not n8n, enforce uniqueness.
- **Aggressive concurrency serialization** — rejected as heavy-handed: n8n has
  no *per-workflow* concurrency setting, so `N8N_CONCURRENCY_PRODUCTION_LIMIT`
  would serialize **all** production executions instance-wide.

## Follow-up

- Decide the rejected-key behaviour (see OPEN-QUESTIONS).
- Add the scheduled cleanup job when the replay window is chosen.
- Record the migration trigger in this ADR when Postgres work begins.

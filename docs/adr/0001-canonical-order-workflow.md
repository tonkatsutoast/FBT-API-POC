# ADR-0001: Adopt `order.submit_v2` as the canonical order-submission workflow

- **Status:** Accepted
- **Date:** 2026-10-08
- **Deciders:** Daniel Shen

## Context

The repository contains two variants of the public order-submission workflow:

- `order.submit` (id `UgqyUvQvqmuwt8ki`)
- `order.submit_v2` (id `IdpCrN3cdER8bh16`)

They share the same trigger — `POST /webhook/orders`, `responseMode: responseNode`.

A review of both exports established a material difference in wiring:

- In **`order.submit`**, the "Create CRM sales order" cluster
  (`Lookup Products → Build SalesOrder → Create SalesOrder → SO Created`) is
  **disconnected** from the trigger path. Nothing connects *into* `Lookup
  Products`, and `SO Created` has no outgoing connections. As exported, v1
  never creates a VTiger SalesOrder. v1 also has a Google Drive upload node in
  the accepted-order path.
- In **`order.submit_v2`**, the CRM cluster is connected:
  `Is Valid(true) → Lookup Products → Build SalesOrder → Create SalesOrder →
  SO Created`, with `SO Created(true) → Students → … → Respond Created` and
  `SO Created(false) → Respond CRM Error (502)`. The Google Drive upload was
  removed.

Both share the pricing/validation logic in the `order.process` sub-workflow
(id `7hDIIu8oiTCAo2TY`).

Maintaining two near-duplicate workflows risks divergence and makes it unclear
which one is production.

## Decision

`order.submit_v2` is the **canonical** order-submission workflow going forward.
`order.submit` (v1) is deprecated and will not receive further changes.

## Consequences

- Future work (idempotency, auth, CRM config) targets `order.submit_v2` only.
- v1 must be retired deliberately to avoid both workflows being published on the
  same webhook path. Only one workflow may own `POST /webhook/orders`.
- `load.sh` publishes only workflows whose JSON has `"active": true`. Cutover
  requires setting `active` on v2 and clearing it on v1; otherwise nothing is
  published, or the wrong one is.
- Until v1 is deleted or deactivated, the two workflows must not both be marked
  active. A duplicate webhook registration is itself a duplicate-order risk.

## Alternatives considered

- **Keep both** — rejected: ambiguous ownership of the live endpoint, and the
  divergence risk is exactly what caused v1 to be broken in the first place.
- **Adopt v1 and repair it** — rejected: v2 already contains the correct wiring
  and the CRM error path; repairing v1 would recreate what v2 already is.

## Follow-up

- Delete or archive v1 in n8n, and remove its export from `workflows/` at the
  same time (the next `save.sh` will drop it once it is gone from n8n).

# ADR-0004: Charge the card after the sales order is created (charge last)

- **Status:** Accepted (order-status transition superseded by ADR-0006)
- **Date:** 2026-10-09
- **Deciders:** Daniel Shen

## Context

`order.submit_v2` charges the customer's card on file via Stripe (card-on-file
pattern; see the Stripe payment step introduced for this workflow). The first
design placed the charge **before** `Create SalesOrder` (on the `Is Valid` true
branch, ahead of `Lookup Products`).

Charging before the sales order means: if anything after the charge fails
(VTiger rejects the order, a rate limit, a transient error), the customer has
been charged for an order that does not exist. Recovering from that requires a
refund/reversal.

Observed constraints:

- The platform has **direct control of VTiger**, so an incorrectly created or
  unpaid sales order can be inspected and corrected manually.
- Reversals (refunds) cost money, time, and create customer-statement noise.
  Cancelling/voiding a VTiger sales order is free and fully under our control.
- Expected volume is low (< 50 orders/day, a small customer set).
- Payment is card-on-file and merchant-initiated (`off_session`), so a failure
  is typically a decline, not a customer interaction.

General principle: perform **reversible work first and the irreversible
financial action last**, to minimize the window in which a charge exists without
a corresponding order.

## Decision

Sequence payment **after** sales-order creation:

```
Validate
  -> Create SalesOrder (created in a NON-FULFILLABLE hold state)
  -> Get Stripe Customer -> Has Card on File?
       true  -> Create Payment -> Payment OK?
                  true  -> Mark SalesOrder paid -> Students -> ... -> Respond 201
                  false -> Respond 402 (order left on hold)
       false -> Respond 402 (order left on hold)
```

Specifics:

1. **`Build SalesOrder` creates the order in a hold state** (e.g. a
   `Pending Payment`-style status), so an unpaid order cannot be fulfilled.
2. **The charge runs on the `SO Created(true)` branch.** On success, a
   `Mark SO Paid` step updates the VTiger order status to the paid/approved
   value. On failure, the order **remains on hold** and the caller receives
   `402`.
3. **Idempotency remains a prerequisite** (ADR-0002): the order marker is
   claimed *before* `Create SalesOrder`, and the Stripe charge carries an
   `Idempotency-Key` derived from `idem_key`. These are what make a lost
   response safe; ordering alone does not.

## Consequences

- **Residual risk shifts to an unpaid sales order.** A charge failure leaves an
  order on hold. This is accepted because it is cheap to correct in VTiger and
  does not involve money movement. It must not be fulfillable until paid.
- **A real "hold" status is required.** The exact VTiger `sostatus` value must
  exist in the VTiger picklist (possibly a custom value). Values must not be
  invented in the workflow.
- **The charge must still complete before success is returned**, since the
  caller has to know whether payment was taken. The only work after a
  successful charge is the VTiger status update and the HTTP response.
- If the status update fails after a successful charge, the order is paid but
  still marked on-hold — recoverable, and the inverse of the reversal problem.
- The refund/reversal path is now rare, but is not eliminated by sequencing;
  it is eliminated by idempotency plus the hold-state gating.

## Precondition to validate

This decision assumes **creating a SalesOrder is inert** — that it does not by
itself trigger production, fulfillment, or shipment. If it does, the hold
status must actively prevent those downstream actions, or authorization must be
captured only after those actions are safe. (These are custom-printed products,
so this must be confirmed, not assumed.)

## Alternatives considered

- **Charge first (original design).** Simpler failure story, but any
  post-charge failure requires a reversal — the outcome this ADR exists to
  avoid.
- **Authorize now, capture later (manual capture).** Reduces refund exposure to
  a void, at the cost of an extra step and a pending authorization. Not chosen;
  reconsider if capture timing needs to align with fulfillment.

## Related

- ADR-0002 — idempotency store and the claim-first order marker.
- ADR-0003 — treating VTiger rate-limit responses as retryable.

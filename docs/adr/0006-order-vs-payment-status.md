# ADR-0006: Order status stays `Created`; payment status is tracked separately

- **Status:** Accepted (supersedes the order-status transition in ADR-0004)
- **Date:** 2026-10-22
- **Deciders:** Daniel Shen

## Context

ADR-0004 placed the card charge **after** SalesOrder creation ("charge last")
and assumed the order would then be advanced to a paid/approved status. In
practice `Mark SO Paid` was setting `sostatus: "Approved"` after the charge.

Business feedback: the SalesOrder should **remain in `Created`** after payment.
Payment is a distinct fact and is already recorded in its own fields.

## Decision

`Mark SO Paid` updates **payment fields only**:

- `cf_1311` → `Payment Received in Full`
- `cf_1283` → charge date
- `cf_1315` → payment comment (Stripe PaymentIntent reference)
- `cf_salesorder_usecustomershippingaccount` → `Yes` (re-asserted; `revise`
  clears it otherwise)

It does **not** advance `sostatus`. New orders stay at `sostatus: "Created"`
(set by `Build SalesOrder`) after payment.

## Consequences

- **Order lifecycle and payment lifecycle are separate** (consistent with the
  `AGENTS.md` principle that payment state must not be folded into order state).
- A SalesOrder can be `Created` **and** paid. Downstream fulfillment/reporting
  must consider `cf_1311` as well as `sostatus`.
- The charge-last sequencing (ADR-0004) is unchanged; only the post-charge
  status transition is removed.
- If the business later wants a paid/approved `sostatus`, that is a new decision
  and a new ADR.

## Alternatives considered

- Keep `sostatus: "Approved"` after payment — rejected: business wants the order
  to remain `Created`.
- Omit `sostatus` from the revise element entirely — works, but an explicit
  `Created` (or leaving the field untouched by design) is clearer; the chosen
  implementation simply does not send it.

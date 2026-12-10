# Architecture Decision Records

This directory records significant architectural decisions for the FBT order
platform. Each record captures **why** a choice was made, what was considered,
and what the consequences are — so that future changes can be made with context
rather than guesswork.

## Format

Each ADR uses a lightweight Nygard-style structure:

- **Title** — short, imperative ("Use X for Y")
- **Status** — `Proposed`, `Accepted`, `Deprecated`, `Superseded by ADR-NNNN`
- **Date** — date the decision was recorded
- **Context** — the forces at play, constraints, and relevant system facts
- **Decision** — what was decided
- **Consequences** — what follows, including the tripwires that should trigger revisit
- **Alternatives considered** — options rejected and why

Statuses matter: only `Accepted` records are in force. `Proposed` records are
under discussion and must not be treated as settled.

## Index

| ADR | Title | Status |
| --- | ----- | ------ |
| [0001](0001-canonical-order-workflow.md) | Adopt `order.submit_v2` as the canonical order-submission workflow | Accepted |
| [0002](0002-idempotency-store.md) | Use an n8n Data Table as the idempotency store (claim-first), with Postgres as the migration path | Accepted |
| [0003](0003-vtiger-rate-limit-handling.md) | Treat VTiger rate-limit responses as retryable | Proposed |
| [0004](0004-charge-after-order-creation.md) | Charge the card after the sales order is created (charge last) | Accepted (status transition superseded by ADR-0006) |
| [0005](0005-vtiger-salesorder-integration.md) | VTiger SalesOrder integration contract (server-side product lookup, field mapping, API operations) | Accepted |
| [0006](0006-order-vs-payment-status.md) | Order status stays `Created`; payment status is tracked separately | Accepted |
| [0007](0007-n8n-publish-vs-save.md) | Production webhooks run the published workflow version (Save ≠ Publish) | Accepted |

Open questions and explicitly deferred decisions are tracked in
[OPEN-QUESTIONS.md](OPEN-QUESTIONS.md).

## How to add a record

1. Copy the structure above into a new `NNNN-short-title.md`, incrementing `NNNN`.
2. Set the status honestly — do not mark something `Accepted` until it is.
3. Add the row to the index table.
4. Never edit an accepted ADR's decision in place; supersede it with a new ADR.

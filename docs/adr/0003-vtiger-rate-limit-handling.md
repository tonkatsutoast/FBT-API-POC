# ADR-0003: Treat VTiger rate-limit responses as retryable

- **Status:** Proposed
- **Date:** 2026-10-08
- **Deciders:** Daniel Shen

> **Proposed — not yet in force.** This records a recommendation raised during
> review. It requires an explicit decision before being treated as settled.

## Context

VTiger API calls are rate-limited. In `order.submit_v2`, `Create SalesOrder`
sets `neverError: true` and returns the full response; `SO Created` then checks
`statusCode === 200 && body.success === true`.

A rate-limit response (HTTP `429`) therefore does **not** raise an n8n error.
It falls through to `SO Created(false) → Respond CRM Error (502)`. The caller
sees a generic "could not be created" error, but the workflow has no notion
that the failure was transient and therefore retryable.

This interacts with idempotency (ADR-0002): if the caller retries a rate-limited
submission, the claim-first marker must already exist so the retry does not
create a second SalesOrder.

## Decision (proposed)

Differentiate transient CRM failures from permanent ones:

- Treat `429` (and `5xx`/timeout) as **retryable**: retry with backoff, and do
  not report a terminal failure to the caller while retries remain.
- Treat validation/authorization failures as **permanent**: return the existing
  `502`/`4xx` path and do not blind-retry.
- Preserve the claim-first idempotency marker throughout, so any retry —
  whether by n8n or by the caller — replays rather than duplicates.

## Consequences

- The `SO Created` condition alone is insufficient to distinguish transient
  from permanent errors; explicit status handling is required.
- Retries must be bounded and observable (logged / recorded on the idempotency
  row), not silent.

## Alternatives considered

- **Leave as-is** — rejected if rate limits are expected to occur in practice:
  conflating a transient throttle with a permanent rejection produces confusing
  client behaviour and unnecessary duplicates.

# ADR-0007: Production webhooks run the published workflow version (Save ≠ Publish)

- **Status:** Accepted
- **Date:** 2026-10-22
- **Deciders:** Daniel Shen

## Context

n8n 2.x keeps a **draft** (and a version history) separate from the **published
version**. Editing and saving in the UI updates the draft. Production webhooks
execute the **published** snapshot.

During testing, this caused a silent mismatch:

- The editor/draft contained the current code (`cf_843`, `contact_id`, new
  fields, address/state handling).
- The production `/webhook/orders` executed a published snapshot from an earlier
  date and failed with `MANDATORY_FIELDS_MISSING: Order Type does not have a
  value`.
- Manual executions and the **test URL** use the draft, so they passed while
  production failed.

The published state is stored in `workflow_entity.activeVersionId` and
`workflow_published_version.publishedVersionId`.

## Decision

Treat **Publish** as part of the release process. After any workflow change:

1. **Save**.
2. **Publish** the current version.
3. Verify:
   ```
   workflow_entity.versionId === workflow_entity.activeVersionId
   workflow_published_version.publishedVersionId === workflow_entity.versionId
   ```
4. Only then test the **production** webhook.

Prefer the UI **Publish** action. The CLI `n8n publish:workflow` + restart has
been flaky about leaving the production webhook registered.

## Consequences

- **A passing test-URL run does not prove production works.** They execute
  different versions.
- A stale published version can silently run old code and fail in confusing
  ways (e.g., a missing mandatory field that is present in the editor).
- Publishing is distinct from the "active" toggle; both must be correct.
- Release checklist must include the publish + version-match check.

## Alternatives considered

- Rely on the Active toggle alone — rejected: it does not update the published
  snapshot.
- Use the CLI publish path — possible, but observed to be unreliable for webhook
  registration; the UI is the supported path.

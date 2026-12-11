# Review: Fulfilled By Tagstand – Orders API Guide (personalization)

- **Date:** 2026-12-09 · **Reviewer:** Claude Code
- **Scope:** `docs/Fulfilled By Tagstand – Orders API Guide.md` (Dec 2, 2026), checked against
  `workflows/IdpCrN3cdER8bh16.json` (order.submit_v2), `workflows/FiMNSeQb4zvDF7sv.json`
  (order.files, node *Prepare CSV Files*), `workflows/mHLMoh9BIVaCpcUr.json` (csv.write_line_item)
  and the catalog rows for `TEST-906907` / `BUSR-380668` (`deploy/seed/catalog_json.json`).
- **Question asked:** can a partner build a personalized order from this guide alone?
- **Verdict:** **Confirm with changes.** Auth, idempotency, retries and errors are clear and
  unusually good. The personalization contract is under-specified: a partner can send a valid
  request, but can't know whether it will produce the right tags.
- **Example produced:** `docs/examples/order-personalized-100.json` (one possible data shape:
  100 fictional students on the personalized line, plus a line with no personalization,
  `21-2735-CSB-PRINT`, quantity = row count). The quantity = rows choice is an assumption; see M1.

## What the code actually does with `personalizationData` (verified)

From *Prepare CSV Files* in order.files:

1. One CSV file per **line item index** (`…CustomerVariableDataFile<n>-<jobName>.csv`), even when two
   lines share a sku (pricing combines them; files do not).
2. Columns = the **union of keys** across rows, in first-seen order. A missing key becomes an
   empty cell. Nothing is rejected for inconsistent keys.
3. Rows that are not objects, or whose values are all empty, are **silently dropped**
   (`csv_row_count` reflects the rows kept).
4. No check ties row count to `quantity`, no limit on rows or columns, no required keys.
5. The CSV is written by n8n's *Convert to File* node (comma delimiter, header row).

## Findings

### Major

- **M1. Relationship between `quantity` and `personalizationData` rows is undefined.** This
  still matters with free-form data, because it decides how many items get personalized. The
  guide says "one object per tag", which implies quantity = rows. But its own example sends quantity 500
  with 2 rows, and the sample response reports `csv_row_count: 25`. The code doesn't validate
  either way. Partners need a rule: must they match, may rows be fewer (blank/spare tags), and
  what happens with more rows than quantity?
- **M2. The conversion rules are the contract, and they are only partly written down.**
  *Owner decision (2026-12-09): personalization data is free-form by design. Tagstand gives it no
  meaning or rules; it could be students for one customer and store locations for another, and
  the partner owns its meaning.* So no per-product field list is needed. What the guide must
  state instead is the exact JSON → CSV conversion, because that is everything a partner can
  rely on:
  - one CSV per line item; file name pattern;
  - columns = union of keys, in first-seen order; missing key → empty cell;
  - empty or non-object rows are dropped (and `csv_row_count` counts only the rows kept);
  - value handling: strings and numbers as written; nested objects/arrays (not specified today,
    so decide: reject, or JSON-encode into the cell); UTF-8; commas and quotes are CSV-quoted;
  - Tagstand does not interpret, validate, sort or reorder the data.

  Say plainly in the guide that the data is opaque to Tagstand, so partners don't look for
  semantics that aren't there.
- **M3. No data-handling statement.** Because the content is free-form, it will sometimes be
  personal data (the pilot partner sends student names and IDs). One generic paragraph covers
  every customer: where the files are stored (a Google Drive folder per customer), who can
  access them, how long they're kept, and how to ask for deletion.
- **M4. The guide's JSON and curl examples can't be copied as-is.** The Markdown came from a
  Google Docs export: `\[`, `\_`, `\-`, `https\://` and unfenced code blocks. Pasting the example
  gives invalid JSON. Put every example in fenced ```json / ```bash blocks without escapes.

### Minor

- **m1. Minimum order quantities aren't mentioned.** Each catalog product has `minimumOrder`
  (500 for `Online Tag Builder (21-2733)`, 100 for `21-2735-CSB-PRINT`), but the order path
  doesn't enforce it (only `catalog.admin` validates the field's shape). Either enforce and
  document it, or remove it from the catalog to avoid implying a rule.
- **m2. `sku` vs `productNumber` is confusing.** SKUs like `Online Tag Builder (21-2733)` look like
  names, and several SKUs share one productNumber (`21-2735` is used by five). Explain that sku
  picks the product and productNumber is a cross-check, and link the catalog with both values.
- **m3. `workLocation` vs SKU location.** SKUs already encode location (`-CSB` = USA, "Overseas
  Factory" = FAC). The guide doesn't say what wins if they disagree, or the default when it's
  omitted. Also, the code's error text says `expected OTB or CSB` while it accepts `FAC`/`CSB`
  (order.submit_v2, workLocation validation): fix the message.
- **m4. Maximum value length** isn't stated (the other row-handling rules moved into M2).
- **m5. No size limits.** Maximum rows per line item, maximum request size, and maximum artwork
  file size aren't stated. A 5,000-student district order should know if it fits in one call.
- **m6. One artwork file per order, many line items.** Say which line items the artwork applies to.
- **m7. Response wording.** `status: "in process"` next to `crm_status: "paid"` and
  `payment_status: "paid"` reads as contradictory; define each status field's values. The errors
  table lists `202 PAYMENT_UNKNOWN`, but 202 responses don't use the error envelope.

### Questions

- **Q1.** ~~Are `group` values meaningful to production?~~ Answered: no. Data is free-form and
  opaque to Tagstand (see M2).
- **Q2.** `personalizationData` is optional per line item: many products need none (owner,
  2026-12-09), and the code skips line items without rows. The catalog has no flag saying which
  products *require* data, though, so a personalized SKU sent without rows goes through silently
  and nothing gets printed. Should the catalog mark products that need personalization, so the API
  can reject those with a 422?
  **Answered (owner, 2026-12-09): no, keep it optional.** No catalog flag or 422. Accepted risk: a
  personalized SKU ordered without rows is charged and produces no CSV. The guide should tell
  partners to always send `personalizationData` for personalized products.
- **Q3.** Non-US addresses: `country` defaults to US. Are other countries accepted, and how is tax handled?

## Not checked

- I didn't send the example to the live API. The CSV quoting of commas, quotes and accented
  characters was read from the node configuration, not observed in an output file.
- `order.process` pricing logic and tax calculation were not reviewed here.

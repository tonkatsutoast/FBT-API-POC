# ADR-0005: VTiger SalesOrder integration contract

- **Status:** Accepted
- **Date:** 2026-10-22
- **Deciders:** Daniel Shen

## Context

`order.submit_v2` creates SalesOrders in VTiger (9.26.10.1) through the REST API
at `env_config.vtiger_base_url`. Product master data (CRM record id, product
name, short description) lives in VTiger `Products`; the catalog is the pricing
authority (`sku`, `productNumber`, `title`, pricing).

Two options were considered for getting product data onto a SalesOrder:

1. **Caller supplies it** — the order JSON includes the VTiger `productid`,
   product name, and short description, so the workflow can skip the product
   lookup.
2. **Resolve it server-side** — the order carries the canonical business keys
   (`sku`, `productNumber`, quantity) and the workflow resolves the CRM data.

## Decision

### 1. Resolve product data server-side, per order

Keep the canonical order contract (`sku`, `productNumber`, quantity). Resolve
`productid` and `cf_products_shortdescriptionnew` in `Lookup Products` with a
**single batched query** per order:

```sql
SELECT id, productname, cf_products_shortdescriptionnew
FROM Products WHERE productname IN (…)
```

`Validate Product Lookup` must fail loudly on any lookup problem (non-200,
non-JSON, empty result, missing column, unresolved product number) rather than
building a SalesOrder with unresolved lines.

**Rejected:** accepting `productid` / product name / short description from the
caller. Reasons:

- **Pricing guard.** `order.process` validates that a line's `productNumber`
  matches the catalog entry for its `sku`. Accepting a caller-supplied
  `productid` would let a cheap SKU be paired with a different product.
- **Authority.** Product master data is ours, not the caller's; caller copies
  drift (renames, description edits, deactivations).
- **ERP leakage.** VTiger crmids (`6x…`) would leak into the public API contract
  and couple it to the ERP.
- **Cross-customer risk.** A caller could reference a product outside their
  catalog.

**Cost:** one batched call per order — negligible at the current volume
(<50 orders/day against a 72,000/day limit).

### 2. SalesOrder field mapping

| Business field | VTiger API field | Type | Value / source |
| --- | --- | --- | --- |
| Order Type | `cf_843` | picklist | `API Order` |
| Contact Name | `contact_id` | related (Contacts) | `4x…` from `api_customers.vtiger_contact_id` |
| Account | `account_id` | related (Accounts) | `3x…` from `api_customers.vtiger_account_id` |
| Assigned To | `assigned_user_id` | related (Users) | config / `api_customers` |
| Uses Datastand | `cf_salesorder_datamanagementrequired` | picklist | `Yes` |
| Use Customer Shipping Account | `cf_salesorder_usecustomershippingaccount` | picklist | `Yes` |
| Job Name (order) | `cf_salesorder_jobname` | text | not set (business reviewing) |
| Job Name (line) | `cf_salesorder_jobname` inside each `LineItems[]` | text | `<jobName> <product short description>` |
| Item | `productid` | related (Products) | `6x…` resolved from `productNumber` |
| Product short description | `cf_products_shortdescriptionnew` | text | from Products (the only "Short Description" field; `description` is "Long Description") |
| Billing / shipping | `bill_*` / `ship_*` | — | from the order payload; `state` uses full names (`California`), `country` uses ISO codes (`US`) |
| Purchase Order | `vtiger_purchaseorder` | text | `customer_reference_number` |
| External order id | `customerno` | text | intended `order_id` — **does not persist** (see OPEN-QUESTIONS) |
| Payment Status | `cf_1311` | picklist | `Payment Received in Full` |
| Payment Received Date | `cf_1283` | date | charge date |
| Payment Comments | `cf_1315` | free text | Stripe PaymentIntent reference |
| Customer Payment Method | `cf_1448` | picklist | no Stripe option yet (see OPEN-QUESTIONS) |

### 3. VTiger REST API operations

| Operation | Call |
| --- | --- |
| Create | `POST /create` (`elementType`, `element`) |
| Retrieve | `GET /retrieve?elementType=…&id=…` |
| Query | `GET /query?query=…` |
| Describe | `GET /describe?elementType=…` |
| **Update** | **`POST /revise`** — `/update` returns HTTP 400 |
| Delete | not available to the integration user (HTTP 412/403) |

Notes:

- `revise` is **partial**, but it clears
  `cf_salesorder_usecustomershippingaccount` unless that field is included in
  the element sent. Always include it when revising a paid order.
- VTiger deletion is a soft delete (Recycle Bin). Because the API user cannot
  delete, retire test/incorrect orders in the VTiger UI, or `revise` them to
  `sostatus: "Cancelled"` (auditable, non-destructive).
- VTiger returns `""` for a **non-existent column** instead of failing, and may
  serve responses as `text/html`; the lookup validator accounts for both.

## Consequences

- Product names/descriptions are always current at order time.
- One VTiger query per order; well within rate limits.
- The public API contract is independent of VTiger ids and schema.
- The catalog remains pricing-only and needs no CRM re-sync when VTiger product
  data changes.
- Any product rename/deactivation is reflected on the next order (a deliberate
  trade: freshness over a cached snapshot).

## Alternatives considered

- **Caller-supplied product id/name/description** — rejected (see above).
- **Enrich the catalog with VTiger ids + short descriptions at publish time** —
  viable future optimization (zero per-order VTiger calls), but adds catalog
  maintenance and staleness. Revisit if order volume or latency warrants it.

## Related

- ADR-0001 — canonical `order.submit_v2`.
- ADR-0006 — order status stays `Created`; payment status is separate.
- ADR-0007 — production runs the published workflow version.

# Migrating the Zapier VTiger SalesOrder step onto the headless API

- **Status:** Draft for review — no code changes made
- **Date:** 2026-10-15
- **Scope:** Replace `scratchFiles/zapier_create_vtiger_so_safe.js` (FBT_API_POC) with logic
  in the headless order API / n8n `order.submit_v2` workflow
  (`workflows/IdpCrN3cdER8bh16.json`), specifically the `Build SalesOrder` node.
- **References:**
  - Zapier source: `~/Projects/FBT_API_POC/scratchFiles/zapier_create_vtiger_so_safe.js`
  - Canonical workflow: `order.submit_v2` (`IdpCrN3cdER8bh16`)
  - Pricing sub-workflow: `order.process` (`7hDIIu8oiTCAo2TY`)
  - ADR-0001 (canonical workflow), ADR-0002 (idempotency), ADR-0003 (rate limits),
    ADR-0004 (charge after order creation)
  - `docs/adr/OPEN-QUESTIONS.md`

> This document records **recommendations for review**. It deliberately contains no
> code edits. Nothing here is applied to the workflows yet.

---

## 1. Purpose

The Zapier script is the incumbent production path that creates a VTiger SalesOrder
from WooCommerce + ShipStation data. The headless API replaces WooCommerce, and the
current `Build SalesOrder` node implements only a small pilot subset of the Zapier
element. This document inventories what the Zapier step does, contrasts it with the
current node, and lays out what must be added and where each value should come from.

This document lives alongside the ADRs in `docs/` and complements them; it records
the field-level migration work, while the ADRs record the higher-level decisions.

---

## 2. What the Zapier script actually does

`zapier_create_vtiger_so_safe.js` is a single Code step performing four independent jobs:

1. **Input normalization** — parses Woo shipping info (`wcOrderShippingInfo`),
   ShipStation line items (`ssOrderRecord.items`), and order-level flags.
2. **Product resolution** — resolves each line to a VTiger `Products` id, via
   product-number lookup (`queryProductByPn`) or an attribute-tuple lookup that
   **creates a VTiger product as a side effect when missing** (`queryProductByAtt`),
   with a hardcoded "workflow error" fallback product (`6x890120`).
3. **Business-rule derivation** — service bureau / working location / transshipment
   from the ShipStation order-number suffix (`-FAC` → OTB/China, `-CSB` → CSB/USA),
   destination text, artwork and data-management flags, job names, item splitting.
4. **CRM transport** — assembles the `SalesOrder` `element` and POSTs it to VTiger
   (with hardcoded credentials, addressed separately).

The `wcXXX` inputs are the only Woo surface it touches: order number/id, note,
customer ref number, artwork flag, datastand flag, and the billing/shipping address
block. All per-line detail (SKU, options, job name, quantity, price) comes from
**ShipStation**, not Woo.

**Zapier inputs consumed:**

| Input | Meaning |
|---|---|
| `wcOrderShippingInfo` | JSON: Woo billing + shipping customer/address fields |
| `ssOrderRecord.items[]` | ShipStation line items (`sku`, `name`, `quantity`, `unitPrice`, `lineItemKey`, `options[]`) |
| `ssOrderNum` | ShipStation order number (carries `-FAC` / `-CSB`) |
| `wcOrderHasArtwork` | `'true'`/`'false'` |
| `wcOrderNeedsDatastand` | `'true'`/`'false'` |
| `hasItemSplitting` | `'true'`/`'false'` |
| `vtigerAccountId`, `vtigerContactId`, `vtigerContactAssignedUser` | CRM identity |
| `wcOrderNum`, `wcOrderId` | Woo order references |
| `wcCustomerNote`, `wcCustomerRefNum` | Order note / PO |
| `billingState`, `shippingState`, `shippingCountryAlpha2` | Address components |

---

## 3. What the current `Build SalesOrder` does

`order.submit_v2` → `Build SalesOrder` produces only:

```
subject, account_id, assigned_user_id, sostatus:'Created',
purchaseorder, customerno, bill_street:'TBD', ship_street:'TBD',
hdnTaxType:'group',
LineItems: [{ productid, quantity, listprice }]
```

- Product ids come from `Validate Product Lookup` (`product_number` → VTiger id,
  **fails loudly if unresolved**).
- Prices come from `order.process` (catalog tiers); **caller-supplied prices are ignored**.
- CRM identity comes from `api_customers` (`vtiger_account_id`) and `env_config`
  (`vtiger_assigned_user_id`), not constants.

This is roughly **15%** of the Zapier element, and only for pre-existing products keyed
by product number.

---

## 4. Gap analysis (field by field)

| Zapier `element` field | Source in Zapier | Current node | What it needs | Decision |
|---|---|---|---|---|
| `subject` w/ serviceName + destination | derived | Yes (different format) | decide canonical subject format | |
| `cf_843` `'Online Order'` | constant | No | add | will be a new value called API Order |
| `cf_salesorder_linktoonlineorder` | Woo wp-admin URL | No | replace with API/order reference URL | |
| `cf_salesorder_onlineordernumber` | `wcOrderNum` | No | map from external order ref | |
| `cf_salesorder_artworkandtagspecstatus` | `wcOrderHasArtwork` | No | API flag | add to API spec |
| `cf_1884` proof needed | `wcOrderHasArtwork` | No | API flag | - Make optional, customer will have to contact us separately |
| `cf_salesorder_datamanagementrequired` | `wcOrderNeedsDatastand` | No | API flag | for BusRight, always yes. Generic, no. revisit for Generic |
| `cf_2030` working location | `-FAC`/`-CSB` suffix | No | order type / catalog attribute | should be "FAC" or "CSB" |
| `cf_salesorder_transshipmentneeded` | same | No | same | for non-US customers, No, US customer: Yes |
| `cf_salesorder_customerprovidednote` | `wcCustomerNote` | No | API field | skip |
| `contact_id` | `vtigerContactId` | No | decide (B2B may be account-only) | ask customer to assign a person (registered in our system) |
| `assigned_user_id` | contact owner, group→`20x28` | Global `env_config` | per-customer in `api_customers` | we will assign when onboarding a new API customer |
| `vtiger_purchaseorder` | `wcCustomerRefNum` | Uses `purchaseorder` | **verify field name via `/describe`** | |
| billing block (`bill_*`, `billtocompanynew`, `cf_1497`) | Woo billing | `'TBD'` | API `billing` object | |
| shipping block (`ship_*`, `shiptocompanynew`, `cf_1499`) | Woo shipping | `'TBD'` | API `shipping` object | |
| `cf_2167` EXW / `cf_2169` San Francisco | constant | No | policy/config | no applicable for US customers. hard code to EXW for US. |
| payment terms/status (`cf_1311`, `cf_1315`) | "collected by online store" | No | **must not copy** — see §6 | use the term "100% Payment in Advance", status: "Payment Received in Full" |
| `shipping`, `description` | constants | No | policy decision | |
| line `comment` | product desc + order + destination | No | add | |
| line `cf_salesorder_csb` | `sku.includes('-CSB')` | No | catalog attribute | |
| line `cf_salesorder_jobname` | ShipStation option / `wciid {lineItemKey}` | No | API or catalog | |
| line `listprice` | ShipStation `unitPrice` | Yes (catalog-derived) | keep catalog pricing | |
| dynamic product creation | `queryProductByAtt` | No (hard-fails by design) | **major decision** | not needed |
| `cookSku` | SKU mangling | No (exact product-number match) | catalog-driven mapping | not needed |

---

## 5. Where each Woo/ShipStation value should now come from

The headless API is the "Woo replacement", so the `wcXXX` inputs become part of the
**canonical order payload** (`Build Context` already spreads `...b`):

| Woo/ShipStation input | New canonical source |
|---|---|
| `wcOrderNum` / `wcOrderId` | API `referenceNumber` / generated `order_id` + `reference_url` |
| `wcCustomerRefNum` | API `po_number` → `purchaseorder` (already wired) |
| `wcCustomerNote` | API `note` → `cf_salesorder_customerprovidednote` |
| `wcOrderHasArtwork`, `wcOrderNeedsDatastand` | API order flags (add to contract) |
| `wcShippingInfo.*` billing/shipping | API `billing` / `shipping` canonical address objects (name, org, phone, street, pobox, city, state/alpha-2, country/alpha-2) |
| ShipStation `sku`, `quantity` | API `lineItems[].sku` + `quantity` (already) |
| ShipStation `unitPrice` | **not** carried — price from catalog tiers (better than Woo) |
| ShipStation `options[]` (Form Factor, Chip, Material, Size, Adhesive, Clear Dome, Metal Isolation Layer, Option, Accessory) | **catalog entry `vtiger` attribute block** (preferred) or API `lineItems[].attributes` |
| ShipStation `jobName` / `lineItemKey` | API `lineItems[].jobName` (already used by v1) |
| students | API `lineItems[].personalizationData[]` |
| `-FAC` / `-CSB` suffix | catalog entry `serviceBureau` (`OTB`/`CSB`) → working location + transshipment |

**Architectural principle:** do **not** add Woo-shaped fields to the API. Extend the
catalog entry (which already owns `sku → productNumber → price`) to also own the VTiger
mapping (`productNumber` or attribute tuple, `serviceBureau`, `jobNameTemplate`,
short/long description). Then `Build SalesOrder` stays a pure mapping from
canonical order + catalog → VTiger element, and per-customer quirks stay in
catalog/config rather than core business logic.

---

## 6. Things we must NOT copy from the Zapier script

- **Payment fields.** `cf_1311`/`cf_1315` ("Payment Received in Full" / "payment
  collected by online store") are true only because Woo charged upfront. ADR-0004 now
  charges **after** the SO is created, in a hold state. Copying them would mark unpaid
  orders as paid.
- **`sostatus: 'Created'`.** ADR-0004 requires a non-fulfillable hold status; the
  picklist value is an open question — do not invent it.
- **The wp-admin link.** Must become the API order reference.
- **Per-customer `assigned_user_id` collapse to a global env value.** The Zapier
  contact-owner / group→`20x28` routing is real; a single global owner is a regression.
- **Field-name guesses.** `vtiger_purchaseorder` (Zapier, in production) vs
  `purchaseorder` (current POC) is a concrete discrepancy; the current node also omits
  `contact_id`, `cf_843`, etc. Reconcile every field against a live VTiger `/describe`
  before extending.
- **Hardcoded credentials.** Already handled in n8n via credentials — keep it that way.

---

## 7. Failure modes / risks

1. **Dynamic product creation is the sharpest edge.** `queryProductByAtt` does
   lookup-then-create with no idempotency: a VTiger timeout can create the product while
   the retry creates a duplicate, and the two calls are not atomic. This also conflicts
   with the spirit of ADR-0002.
   *Recommendation:* **pre-provision** VTiger products for "Online Tag Builder" SKUs and
   map them in the catalog. If on-demand creation is truly required, make it a separate,
   idempotent provisioning step with a deterministic search key — never inside the order path.
2. **Fallback product `6x890120`** silently books revenue against "workflow error". The
   current node's fail-loud invariant is correct; keep it (return a business error, not a
   phantom line).
3. **`cookSku` is implicit business logic** spread across string munging. Replacing it
   with explicit catalog entries is more maintainable and testable, but the catalog must
   cover every SKU shape (`Online Tag Builder (21-xxxx)`, `-DEMO`, `-CSB`, `[...]`).
4. **Address completeness.** VTiger bill/ship needs state *and* country alpha-2 plus
   company/phone. The `'TBD'` placeholders and Zapier's split sources
   (`billingState` vs `wcShippingInfo.bill_state`) hint at inconsistent upstream data.
   The canonical address object should be validated (all VTiger-required fields present)
   before the SO call, not discovered at create time.
5. **Idempotency of the mapping.** `customerno: ctx.order_id` is internal and random per
   request; ADR-0002 relies on the claim-first marker. Consider a deterministic external
   key so VTiger itself can enforce uniqueness (OPEN-QUESTIONS §3 backstop).

---

## 8. Proposed work plan

1. **Confirm VTiger schema** via `/describe` on `SalesOrder` and `Products`: reconcile
   every field name/ID from the Zapier element, obtain the real hold + paid `sostatus`
   picklist values, confirm required address fields.
2. **Extend the canonical order contract** with: order flags (`artworkRequired`,
   `dataManagementRequired`), `note`, canonical `billing`/`shipping` objects (alpha-2
   state/country), per-line `attributes`/`jobName` (only if not catalog-derived), and a
   service-bureau signal.
3. **Extend the catalog schema**: per product add a `vtiger` block — `serviceBureau`
   (`OTB`/`CSB`), `productNumber` or attribute tuple, `shortDescription`/`longDescription`,
   `jobNameTemplate`. Keep price/tiers where they are.
4. **Extend customer config (`api_customers`)**: `vtiger_assigned_user_id` (and
   optionally `vtiger_contact_id`, service-bureau override); stop sourcing the owner from
   a single `env_config` value.
5. **Rewrite `Build SalesOrder`** to emit the full element: subject/destination, artwork +
   datamanagement fields, working location, transshipment, purchaseorder, note, full
   bill/ship blocks, and line `comment` + `cf_salesorder_csb` + `cf_salesorder_jobname` —
   but **not** the payment fields, and with a hold `sostatus`.
6. **Decide the dynamic-product question** (pre-provision vs idempotent provisioning step)
   before wiring any create-product call.
7. **Add a VTiger-field golden test** (fixture order + catalog → expected element) so the
   Woo-parity mapping is verifiable. This is the piece the POC currently lacks entirely.

---

## 9. Decisions needed before implementation

- Dynamic "Online Tag Builder" products: pre-provision in catalog, or build an idempotent
  provisioning step?
- Is per-line attribute data (Chip/Material/Size/…) supplied by the headless caller, or
  derived from the SKU/catalog?
- `cf_salesorder_onlineordernumber` = our `order_id` or the customer's `referenceNumber`?
- Does B2B require `contact_id`, or is `account_id` sufficient?
- Incoterms/shipping policy fields (`cf_2167`/`cf_2169`, `shipping`, `description`) —
  still EXW / San Francisco / "prepaid online"?

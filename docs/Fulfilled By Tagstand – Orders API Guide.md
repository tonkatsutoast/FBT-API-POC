# Fulfilled By Tagstand – Orders API Guide

Dec 2, 2026 · @Daniel (revised Dec 11, 2026)

## Overview

One endpoint creates, prices and pays for an order in a single call: `POST /webhook/orders`. The call charges the card on file for your account and returns the order confirmation, including the total charged. If a back-office step is still finishing, the response carries a `warning`, but the amount fields are present either way.

| Item | Value |
| :---- | :---- |
| Endpoint | `POST https://<api-host>/webhook/orders` |
| Request formats | `application/json`, or `multipart/form-data` when attaching artwork |
| Response format | `application/json` |
| Currency | USD |

Your Tagstand contact will give you the API host, the exact order path, and your API key.

## Authentication

Every request must carry your API key in one of these two headers:

```http
X-API-Key: <your-api-key>
```

```http
Authorization: Bearer <your-api-key>
```

* The key identifies your account. It must have the `orders:create` permission, which Tagstand grants when the key is issued.
* If you send `customerId` in the order, it must match the account the key belongs to. A mismatch returns `403 CUSTOMER_ID_MISMATCH`. You can leave `customerId` out; the key decides which account the order belongs to.
* Keep the key secret and call the API only from your servers, never from a browser or mobile app. If a key leaks, ask Tagstand to revoke it and issue a new one.

## Submitting an order

Send the order as plain JSON. To attach artwork, send the same JSON as one part of a `multipart/form-data` request and add the image as a second part.

### Without artwork: JSON

```bash
curl -X POST "https://<api-host>/webhook/orders" \
  -H "X-API-Key: $FBT_API_KEY" \
  -H "Content-Type: application/json" \
  --data @order.json
```

### With artwork: multipart/form-data

| Part name | Required | Content |
| :---- | :---- | :---- |
| `order` | Yes | The order JSON, sent either as a text field or as an uploaded `.json` file |
| `artWork` | No | One image file, PNG (`.png`, `image/png`) or JPEG (`.jpg`/`.jpeg`, `image/jpeg`) |

Order JSON uploaded as a file:

```bash
curl -X POST "https://<api-host>/webhook/orders" \
  -H "X-API-Key: $FBT_API_KEY" \
  -F "order=@order.json;type=application/json" \
  -F "artWork=@logo.png;type=image/png"
```

Order JSON sent as a text field:

```bash
curl -X POST "https://<api-host>/webhook/orders" \
  -H "X-API-Key: $FBT_API_KEY" \
  -F "order=$(cat order.json)" \
  -F "artWork=@logo.png;type=image/png"
```

Things to know about artwork:

* The part name is case-sensitive: it must be exactly `artWork`. Files sent under any other name are ignored.
* A file under `artWork` that is not a PNG or JPEG is ignored, and the order still goes through without artwork. Check `art_work_provided` in the response to confirm the image was accepted.
* Send only one artwork file per order.
* Let your HTTP client set the `Content-Type: multipart/form-data` header so it includes the boundary; don't set it by hand.

## Order fields

An order needs a reference number, billing and shipping addresses, and at least one line item. Tagstand prices it from your account's catalog, so you never send prices.

### Example

```json
{
  "customerReferenceNumber": "SP-501",
  "referenceNumber": "https://linear.app/busright/issue/SP-501",
  "customerId": "ACME-1001",
  "billing": {
    "firstName": "Rick", "lastName": "Grimes", "company": "Test Only Org",
    "email": "rickgrimes@test.com", "address1": "1234 Main St",
    "city": "San Francisco", "state": "CA", "postcode": "94112", "phone": "415-555-1212"
  },
  "shipping": {
    "firstName": "Jane", "lastName": "Doe", "company": "Top Rated Unified School District",
    "address1": "5678 Grand Ave", "city": "Cupertino", "state": "CA",
    "postcode": "94012", "phone": "408-555-1212"
  },
  "lineItems": [
    {
      "sku": "Online Tag Builder (21-2733)",
      "productNumber": "21-2733",
      "quantity": 500,
      "jobName": "Top Rated School District",
      "personalizationData": [
        { "firstName": "Liam", "lastName": "Anderson", "studentId": "1042", "group": "School-1" },
        { "firstName": "Sophia", "lastName": "Martinez", "studentId": "1185", "group": "School-1" }
      ]
    }
  ]
}
```

### Order

| Field | Type | Required | Rules |
| :---- | :---- | :---- | :---- |
| `customerReferenceNumber` | string | Yes | Your order or PO number, up to 64 characters. Must be unique per order; it is also the idempotency key (see [Idempotency and retries](#idempotency-and-retries)) |
| `referenceNumber` | string | No | Any reference of yours, such as a ticket URL. Stored with the order |
| `customerId` | string | No | Your account ID. If sent, it must match your API key's account |
| `billing` | object | Yes | Address, see below |
| `shipping` | object | Yes | Address, see below. Sales tax is determined by the ship-to address |
| `lineItems` | array | Yes | At least one line item, see below |

Fields not listed here, such as `hasArtwork`, `contactId` and `workLocation`, are accepted but ignored. Artwork is detected from the uploaded file itself; the production location is derived from your line items (see below).

### Production location

You don't send the production location; it is derived from your line items, and each order
must be produced in one place:

* **CSB** — SKUs containing `CSB` (for example `21-2735-CSB`). These ship from the USA
  service bureau.
* **FAC** — the `Online Tag Builder` (OTB) overseas items. These ship from the China factory.

An order that mixes CSB and FAC line items is rejected with `422 INVALID_ORDER`. Split a
mixed basket into separate orders.

### Address (billing and shipping)

| Field | Required | Rules |
| :---- | :---- | :---- |
| `firstName`, `lastName` | Yes |  |
| `address1` | Yes | Street address |
| `address2` | No | Suite, unit or PO box |
| `city` | Yes |  |
| `state` | Yes | Two-letter code (`CA`) or full name (`California`) |
| `postcode` | Yes |  |
| `country` | No | Defaults to `US` |
| `company`, `phone` | No |  |
| `email` | No | Accepted; not currently used |

### Line item

| Field | Type | Required | Rules |
| :---- | :---- | :---- | :---- |
| `sku` | string | Yes | Must exist in your account's catalog |
| `productNumber` | string | Yes | Must match the catalog's product number for that `sku`. Must start with a letter or digit; then letters, digits, `.`, `_` and `-`, up to 64 characters |
| `quantity` | integer | Yes | 1 or more. Lines with the same `sku` are combined, so volume pricing applies to the total |
| `jobName` | string | No | Name of the job; used to label the order and its data file |
| `personalizationData` | array of objects | No | Rows of data for this line item, turned into one CSV file. See [Personalization data](#personalization-data) |

Your catalog — each product's `sku`, `productNumber` and price tiers — is supplied by Tagstand during onboarding.

### Personalization data

`personalizationData` holds whatever per-item data your products need: a list of students for one order, a list of store locations for another. Tagstand does not interpret it. Each line item's rows are converted to a CSV file exactly as described below and filed with your order.

**Personalization is optional per line item.** Products that need no data, such as UID-only stickers, can leave `personalizationData` out. An order can mix both kinds of line item.

> **Important:** Tagstand does not check whether a product needs personalization data. If you order a personalized product and leave out `personalizationData`, the order is still accepted and charged, but there is nothing to print. Always send `personalizationData` for personalized products, and check `csv_file_count` and `csv_row_count` in the response.

How rows become a CSV:

* **One file per line item** that has at least one row. A line item without `personalizationData`, or with an empty array, produces no file.
* **Each object is one row.** Rows that are not objects, or whose values are all empty, are skipped.
* **Columns are the keys** of your objects. If rows have different keys, the file has every key that appears, in the order each key is first seen. A row missing a key gets an empty cell for it.
* **The first line is a header row** of the key names; values are comma-separated.
* **Use flat values:** strings, numbers or booleans. Nested objects and arrays are not supported.
* The file name includes the SalesOrder number (or your `customerReferenceNumber` before one exists) and the line item's `jobName`, so set a `jobName` that tells the files apart.

For example, the two rows in the example order above become this file:

```csv
firstName,lastName,studentId,group
Liam,Anderson,1042,School-1
Sophia,Martinez,1185,School-1
```

## Responses

A 201 or 200 means the order was paid and accepted. A 201 with a `warning` means payment succeeded but a back-office step is still finishing; the amount fields are still present. A 202 means the outcome is not final yet: retry the same request for a bounded period (see below), then contact Tagstand.

| Status | Meaning | What to do |
| :---- | :---- | :---- |
| 201 Created | Order placed and card charged | Store `order_id` and `order_number` |
| 200 OK | You resent an order that was already completed; the original confirmation is returned with `"replayed": true` | Nothing; no second charge was made |
| 202 Accepted | Payment or order creation is still being confirmed | Retry the identical request after `retry_after` seconds, for up to 15 minutes |

### 201 Created

Amounts are for the example order above: 500 personalized cards shipped to California. Sales tax is determined solely by the shipping destination: California ship-to addresses are charged **7.25%**; other destinations are not taxed. The IDs are illustrative.

```json
{
  "order_id": "TS-20261202-K7Q2ZP",
  "salesorder_id": "15x81234",
  "salesorder_no": "SO12345",
  "order_number": "SO12345",
  "customerReferenceNumber": "SP-501",
  "customer_id": "ACME-1001",
  "status": "in process",
  "payment_status": "paid",
  "crm_status": "paid",
  "upload_status": "DONE",
  "requestId": "req_1796255203524_a1b2c3",
  "created_at": "2026-12-02T23:46:43.524Z",
  "currency": "USD",
  "line_items": [
    {
      "sku": "Online Tag Builder (21-2733)",
      "title": "Cards - Personalized with Student Info - Overseas Factory",
      "quantity": 500,
      "unit_price": "0.15",
      "line_total": "75.00",
      "lead_time": "4 weeks or less"
    }
  ],
  "csv_file_count": 1,
  "csv_row_count": 2,
  "art_work_provided": false,
  "subtotal_amount": "75.00",
  "tax_amount": "5.44",
  "tax_rate": 0.0725,
  "total_amount": "80.44"
}
```

| Field | Meaning |
| :---- | :---- |
| `order_id` | Tagstand's order ID. Quote it, or `requestId`, when contacting support |
| `order_number`, `salesorder_no` | Tagstand's sales order number, shown on invoices and shipping documents |
| `payment_status` | `paid` once the card has been charged |
| `upload_status` | Whether your personalization data and artwork have been filed. `DONE` or `SKIPPED` means nothing is pending; `FAILED` is handled by Tagstand — don't resubmit |
| `csv_file_count`, `csv_row_count` | CSV files created from `personalizationData`, and the total rows across them. `0` means no personalization data was received |
| `art_work_provided` | `true` if an `artWork` PNG or JPEG was received |
| `unit_price`, `line_total`, `subtotal_amount`, `tax_amount`, `total_amount` | Strings in dollars with two decimals. `total_amount` is what was charged |
| `warning` | Present only when the order is paid but a back-office step is still finishing. The amount fields are present; `line_items` and CSV counts may be omitted on that response. No action is needed |

### 202 Accepted

A 202 is **not** an error and does not use the error envelope. There are two shapes.

Payment still being confirmed (`status`: `payment_pending` or `payment_unknown`):

```json
{
  "status": "payment_pending",
  "order_id": "TS-20261202-K7Q2ZP",
  "salesorder_no": "SO12345",
  "payment_status": "pending",
  "payment_intent_id": "pi_3N...",
  "retry_after": 5,
  "requestId": "req_1796255203524_a1b2c3"
}
```

Order creation being confirmed (`status`: `reconciliation_pending`):

```json
{
  "status": "reconciliation_pending",
  "order_status": "CRM_UNKNOWN",
  "order_id": "TS-20261202-K7Q2ZP",
  "customer_reference_number": "SP-501",
  "payment_status": "not_attempted",
  "retryable": true,
  "retry_after": 15,
  "requestId": "req_1796255203524_a1b2c3"
}
```

Retry with exactly the same body and `customerReferenceNumber`. Never submit it as a new order.

**202 is bounded.** Retry for at most 15 minutes. After that the same request returns
`409 ORDER_FAILED`; stop retrying and contact Tagstand with `order_id`. A 202 that never
resolves needs a human to reconcile it — retrying cannot.

## Errors

Every **4xx and 5xx** error uses the same envelope. (`202` is not an error and has its own shape above.) Decide whether to retry from the `retryable` flag, not the status code alone — with one exception: a card decline is `retryable: false`, but once the card is fixed you may resend the same `customerReferenceNumber` to start a new payment attempt.

```json
{
  "error": {
    "code": "INVALID_ORDER",
    "message": "The order contains invalid fields.",
    "retryable": false,
    "requestId": "req_1796255203524_a1b2c3",
    "details": [
      { "issue": "Line 1: unknown sku 'Online Tag Builder (21-9999)'" }
    ]
  }
}
```

| Status | `code` | Cause | Retry? |
| :---- | :---- | :---- | :---- |
| 400 | `INVALID_JSON` | Body (or the `order` part) is not valid JSON | No, fix the request |
| 400 | `EMPTY_BODY` | No order was sent | No, fix the request |
| 401 | `UNAUTHORIZED` | API key missing or malformed | No, send a valid key |
| 401 | `CUSTOMER_NOT_FOUND` | API key unknown or revoked | No, contact Tagstand |
| 403 | `FORBIDDEN` | Key lacks the `orders:create` permission | No, contact Tagstand |
| 403 | `CUSTOMER_ID_MISMATCH` | `customerId` does not match the key's account | No, fix or remove `customerId` |
| 422 | `INVALID_REFERENCE` | `customerReferenceNumber` missing or over 64 characters | No, fix the request |
| 422 | `INVALID_ADDRESS` | Required address fields missing; `details` lists each one | No, fix the request |
| 422 | `INVALID_ORDER` | Unknown `sku`, mismatched `productNumber`, bad `quantity`, mixed CSB/FAC line items, or no line items; `details` lists each issue | No, fix the request |
| 402 | `PAYMENT_METHOD_MISSING` | No card on file for your account | No, contact Tagstand |
| 402 | `PAYMENT_FAILED` or a card-network code | Card declined; `details` may include `decline_code`. `retryable` is false | After fixing the card, resend the same `customerReferenceNumber` to start a new payment attempt |
| 202 | `PAYMENT_UNKNOWN` or a payment-provider code | Payment outcome not yet known | Yes, same request, for up to 15 minutes; then `409 ORDER_FAILED` |
| 409 | `ORDER_IN_PROGRESS` | The same order is already being processed | Yes, after a short wait |
| 409 | `IDEMPOTENCY_KEY_REUSED` | `customerReferenceNumber` was already used for a different order | No, use a new reference number |
| 409 | `ORDER_FAILED` or `DUPLICATE_SO` | Order is on hold for manual review, or the retry window expired | No, contact Tagstand with `order_id` |
| 502 | `PRODUCT_LOOKUP_FAILED` | Could not retrieve product data; nothing was created or charged | Yes, same request |
| 502 | `CRM_REJECTED` | Tagstand's order system rejected the order | No, contact Tagstand |
| 503 | `CRM_UNAVAILABLE` | Tagstand's order system is temporarily down; nothing was charged | Yes, same request, after a short wait |
| 500 | `PAYMENT_INTERNAL_ERROR`, `UPLOAD_DESTINATION_MISSING`, others | Problem on Tagstand's side | No, contact Tagstand with `order_id` or `requestId` |

A 202 with `"status": "reconciliation_pending"` means order creation is being confirmed. Retry the same request after `retry_after` seconds, within the 15-minute window above.

## Idempotency and retries

It is always safe to resend an order with the same `customerReferenceNumber` while the system can identify it: you are charged at most once per reference number. The one case that needs care is a `202 PAYMENT_UNKNOWN` that later turns terminal — contact Tagstand before retrying, because the system could not confirm whether the first attempt charged.

* **One reference number per order.** Your account plus `customerReferenceNumber` identifies the order. Generate it once, store it, and reuse it for every retry of that order.
* **Resending a completed order** returns 200 with the original confirmation and `"replayed": true`.
* **Resending while it is still processing** returns `409 ORDER_IN_PROGRESS` or a 202. Wait `retry_after` seconds and try again.
* **Changing the order under the same reference number** returns `409 IDEMPOTENCY_KEY_REUSED`. To change an order, contact Tagstand; to place a different order, use a new reference number. Changes to `referenceNumber` or `customerId` alone don't count as a different order.
* **Timeouts and dropped connections:** the order may or may not have gone through, so resend the identical request instead of creating a new one. Allow at least 60 seconds before timing out; the call charges your card and may file data before it responds. If your client still times out, resend the identical request — do not create a new reference.
* **Suggested back-off:** retry only when `retryable` is true or the status is 202, honour `retry_after` when present, and otherwise wait 5, 15, then 60 seconds. Stop after 15 minutes and contact Tagstand.

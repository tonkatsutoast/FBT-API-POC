# **Fulfilled By Tagstand – Orders API Guide**

Dec 2, 2026 · @Daniel

## **Overview**

One endpoint creates, prices and pays for an order in a single call: POST /webhook/orders. The call charges the card on file for your account and returns the order confirmation, including the total charged.

| Item | Value |
| :---- | :---- |
| Endpoint | POST https\://\<api-host\>/webhook/orders |
| Request formats | application/json, or multipart/form-data when attaching artwork |
| Response format | application/json |
| Currency | USD |

Your Tagstand contact will give you the API host and your API key.

## **Authentication**

Every request must carry your API key in one of these two headers:

X-API-Key: \<your-api-key\>

Authorization: Bearer \<your-api-key\>

* The key identifies your account. It must have the orders:create permission, which Tagstand grants when the key is issued.  
* If you send customerId in the order, it must match the account the key belongs to. A mismatch returns 403 CUSTOMER\_ID\_MISMATCH. You can leave customerId out; the key decides which account the order belongs to.  
* Keep the key secret and call the API only from your servers, never from a browser or mobile app. If a key leaks, ask Tagstand to revoke it and issue a new one.

## **Submitting an order**

Send the order as plain JSON. To attach artwork, send the same JSON as one part of a multipart/form-data request and add the image as a second part.

### **Without artwork: JSON**

curl \-X POST "https\://\<api-host\>/webhook/orders" \\  
  \-H "X-API-Key: \$FBT\_API\_KEY" \\  
  \-H "Content-Type: application/json" \\  
  \--data @order.json

### **With artwork: multipart/form-data**

| Part name | Required | Content |
| :---- | :---- | :---- |
| order | Yes | The order JSON, sent either as a text field or as an uploaded .json file |
| artWork | No | One image file, PNG (.png, image/png) or JPEG (.jpg/.jpeg, image/jpeg) |

Order JSON uploaded as a file:

curl \-X POST "https\://\<api-host\>/webhook/orders" \\  
  \-H "X-API-Key: \$FBT\_API\_KEY" \\  
  \-F "order=@order.json;type=application/json" \\  
  \-F "artWork=@logo.png;type=image/png"  
Order JSON sent as a text field:

curl \-X POST "https\://\<api-host\>/webhook/orders" \\  
  \-H "X-API-Key: \$FBT\_API\_KEY" \\  
  \-F "order=\$(cat order.json)" \\  
  \-F "artWork=@logo.png;type=image/png"  
Things to know about artwork:

* The part name is case-sensitive: it must be exactly artWork. Files sent under any other name are ignored.  
* A file under artWork that is not a PNG or JPEG is ignored, and the order still goes through without artwork. Check art\_work\_provided in the response to confirm the image was accepted.  
* Send only one artwork file per order.  
* Let your HTTP client set the Content-Type: multipart/form-data header so it includes the boundary; don't set it by hand.

## **Order fields**

An order needs a reference number, billing and shipping addresses, and at least one line item. Tagstand prices it from your account's catalog, so you never send prices.

### **Example**

{  
  "customerReferenceNumber": "SP-501",  
  "referenceNumber": "https\://linear.app/busright/issue/SP-501",  
  "customerId": "TEST-906907",  
  "workLocation": "FAC",  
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
  "lineItems": \[  
    {  
      "sku": "Online Tag Builder (21-2733)",  
      "productNumber": "21-2733",  
      "quantity": 500,  
      "jobName": "Top Rated School District",  
      "personalizationData": \[  
        { "firstName": "Liam", "lastName": "Anderson", "studentId": "1042", "group": "School-1" },  
        { "firstName": "Sophia", "lastName": "Martinez", "studentId": "1185", "group": "School-1" }  
      \]  
    }  
  \]  
}

### **Order**

| Field | Type | Required | Rules |
| :---- | :---- | :---- | :---- |
| customerReferenceNumber | string | Yes | Your order or PO number, up to 64 characters. Must be unique per order; it is also the idempotency key (see Idempotency and retries) |
| referenceNumber | string | No | Any reference of yours, such as a ticket URL. Stored with the order |
| customerId | string | No | Your account ID. If sent, it must match your API key's account |
| workLocation | string | No | FAC (China factory) or CSB (USA service bureau), case-insensitive. Any other value is rejected |
| billing | object | Yes | Address, see below |
| shipping | object | Yes | Address, see below. A California ship-to address adds sales tax |
| lineItems | array | Yes | At least one line item, see below |

Fields not listed here, such as hasArtwork and contactId, are accepted but ignored. Artwork is detected from the uploaded file itself.

### **Address (billing and shipping)**

| Field | Required | Rules |
| :---- | :---- | :---- |
| firstName, lastName | Yes |  |
| address1 | Yes | Street address |
| address2 | No | Suite, unit or PO box |
| city | Yes |  |
| state | Yes | Two-letter code (CA) or full name (California) |
| postcode | Yes |  |
| country | No | Defaults to US |
| company, phone | No |  |
| email | No | Accepted; not currently used |

### **Line item**

| Field | Type | Required | Rules |
| :---- | :---- | :---- | :---- |
| sku | string | Yes | Must exist in your account's catalog |
| productNumber | string | Yes | Must match the catalog's product number for that sku. Letters, digits, ., \_ and \-, up to 64 characters |
| quantity | integer | Yes | 1 or more. Lines with the same sku are combined, so volume pricing applies to the total |
| jobName | string | No | Name of the job; used to label the order and its data file |
| personalizationData | array of objects | No | One object per tag to personalize, such as a student. Keys are your choice but must be consistent; each line item's rows become one data file whose columns are the keys |

Your products, with their sku, productNumber and price tiers: BusRight catalog

## **Responses**

A 201 or 200 means the order was placed and paid. A 202 means it was received but its outcome is not final yet: retry the same request later.

| Status | Meaning | What to do |
| :---- | :---- | :---- |
| 201 Created | Order placed and card charged | Store order\_id and order\_number |
| 200 OK | You resent an order that was already completed; the original confirmation is returned with "replayed": true | Nothing; no second charge was made |
| 202 Accepted | Payment or order creation is still being confirmed | Retry the identical request after retry\_after seconds |

### **201 Created**

Amounts are for the example order above: 500 personalized cards shipped to California, so 7.25% tax applies. The IDs are illustrative.

{  
  "order\_id": "TS-20261202-K7Q2ZP",  
  "salesorder\_id": "6x81234",  
  "salesorder\_no": "SO12345",  
  "order\_number": "SO12345",  
  "customerReferenceNumber": "SP-501",  
  "customer\_id": "TEST-906907",  
  "status": "in process",  
  "payment\_status": "paid",  
  "crm\_status": "paid",  
  "upload\_status": "DONE",  
  "requestId": "req\_1796255203524\_a1b2c3",  
  "created\_at": "2026-12-02T23:46:43.524Z",  
  "currency": "USD",  
  "line\_items": \[  
    {  
      "sku": "Online Tag Builder (21-2733)",  
      "title": "Cards \- Personalized with Student Info \- Overseas Factory",  
      "quantity": 500,  
      "unit\_price": "0.15",  
      "line\_total": "75.00",  
      "lead\_time": "4 weeks or less"  
    }  
  \],  
  "csv\_file\_count": 1,  
  "csv\_row\_count": 25,  
  "art\_work\_provided": true,  
  "subtotal\_amount": "75.00",  
  "tax\_amount": "5.44",  
  "tax\_rate": 0.0725,  
  "total\_amount": "80.44"  
}

| Field | Meaning |
| :---- | :---- |
| order\_id | Tagstand's order ID. Quote it, or requestId, when contacting support |
| order\_number, salesorder\_no | Tagstand's sales order number, shown on invoices and shipping documents |
| payment\_status | paid once the card has been charged |
| upload\_status | Whether your personalization data and artwork have been filed. Anything other than DONE is handled by Tagstand; don't resubmit |
| csv\_file\_count, csv\_row\_count | Data files created from personalizationData, and the total rows across them |
| art\_work\_provided | true if an artWork PNG or JPEG was received |
| unit\_price, line\_total, subtotal\_amount, tax\_amount, total\_amount | Strings in dollars with two decimals. total\_amount is what was charged |
| warning | Present only when the order is paid but a back-office step is still finishing. No action is needed |

### **202 Accepted**

{  
  "order\_id": "TS-20261202-K7Q2ZP",  
  "payment\_status": "pending",  
  "retry\_after": 5,  
  "requestId": "req\_1796255203524\_a1b2c3"  
}  
Retry with exactly the same body and customerReferenceNumber. Never submit it as a new order: retrying is safe, and a new reference number could charge you twice.

## **Errors**

Every error uses the same envelope. Decide whether to retry from the retryable flag, not the status code alone.

{  
  "error": {  
    "code": "INVALID\_ORDER",  
    "message": "The order contains invalid fields.",  
    "retryable": false,  
    "requestId": "req\_1796255203524\_a1b2c3",  
    "details": \[  
      { "issue": "Line 1: unknown sku 'Online Tag Builder (21-9999)'" }  
    \]  
  }  
}

| Status | code | Cause | Retry? |
| :---- | :---- | :---- | :---- |
| 400 | INVALID\_JSON | Body (or the order part) is not valid JSON | No, fix the request |
| 400 | EMPTY\_BODY | No order was sent | No, fix the request |
| 401 | UNAUTHORIZED | API key missing or malformed | No, send a valid key |
| 401 | CUSTOMER\_NOT\_FOUND | API key unknown or revoked | No, contact Tagstand |
| 403 | FORBIDDEN | Key lacks the orders:create permission | No, contact Tagstand |
| 403 | CUSTOMER\_ID\_MISMATCH | customerId does not match the key's account | No, fix or remove customerId |
| 422 | INVALID\_REFERENCE | customerReferenceNumber missing or over 64 characters | No, fix the request |
| 422 | INVALID\_ADDRESS | Required address fields missing; details lists each one | No, fix the request |
| 422 | INVALID\_ORDER | Unknown sku, mismatched productNumber, bad quantity, unknown workLocation, or no line items; details lists each issue | No, fix the request |
| 402 | PAYMENT\_METHOD\_MISSING | No card on file for your account | No, contact Tagstand |
| 402 | PAYMENT\_FAILED or a card-network code | Card declined; details may include decline\_code | Only after the card is fixed, with the same customerReferenceNumber |
| 202 | PAYMENT\_UNKNOWN | Payment outcome not yet known | Yes, same request |
| 409 | ORDER\_IN\_PROGRESS | The same order is already being processed | Yes, after retry\_after seconds |
| 409 | IDEMPOTENCY\_KEY\_REUSED | customerReferenceNumber was already used for a different order | No, use a new reference number |
| 409 | ORDER\_FAILED, AMOUNT\_MISMATCH, DUPLICATE\_SO | Order is on hold for manual review | No, contact Tagstand with order\_id |
| 502 | PRODUCT\_LOOKUP\_FAILED, CRM\_REJECTED | Tagstand's order system rejected or could not process the order | No, contact Tagstand |
| 503 | CRM\_UNAVAILABLE | Tagstand's order system is temporarily down; nothing was charged | Yes, same request, after a short wait |
| 500 | PAYMENT\_INTERNAL\_ERROR, UPLOAD\_DESTINATION\_MISSING, others | Problem on Tagstand's side | No, contact Tagstand with order\_id or requestId |

A 202 with "status": "reconciliation\_pending" means order creation is being confirmed. Retry the same request after retry\_after seconds.

## **Idempotency and retries**

It is always safe to resend an order with the same customerReferenceNumber: you are charged at most once per reference number.

* **One reference number per order.** Your account plus customerReferenceNumber identifies the order. Generate it once, store it, and reuse it for every retry of that order.  
* **Resending a completed order** returns 200 with the original confirmation and "replayed": true.  
* **Resending while it is still processing** returns 409 ORDER\_IN\_PROGRESS or a 202. Wait retry\_after seconds and try again.  
* **Changing the order under the same reference number** returns 409 IDEMPOTENCY\_KEY\_REUSED. To change an order, contact Tagstand; to place a different order, use a new reference number. Changes to referenceNumber or customerId alone don't count as a different order.  
* **Timeouts and dropped connections:** the order may or may not have gone through, so resend the identical request instead of creating a new one. Allow at least 60 seconds before timing out, because the call charges your card and files your data before it responds.  
* **Suggested back-off:** retry only when retryable is true or the status is 202, honour retry\_after when present, and otherwise wait 5, 15, then 60 seconds before contacting Tagstand.
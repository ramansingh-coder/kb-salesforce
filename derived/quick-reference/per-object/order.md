# Order -- Quick Reference Card

| Property | Value |
|----------|-------|
| **Object Name** | Order |
| **API Name** | Order |
| **Key Prefix** | 801 |
| **Label** | Order |
| **Plural Label** | Orders |

---

## Required Fields

- **AccountId** (Reference) -- the associated account
- **EffectiveDate** (Date) -- the order start date
- **Status** (Picklist) -- order status (defaults to "Draft")

---

## Key Fields

| Field | API Name | Type | Description |
|-------|----------|------|-------------|
| Order ID | Id | id | Unique 18-char identifier |
| Order Number | OrderNumber | auto number | System-generated number (read-only) |
| Account | AccountId | reference | Associated account (required) |
| Contract | ContractId | reference | Associated contract |
| Effective Date | EffectiveDate | date | Order start date (required) |
| End Date | EndDate | date | Order end date |
| Status | Status | picklist | Current order status (required) |
| Total Amount | TotalAmount | currency | Sum of all order items (read-only) |
| Description | Description | textarea | Free-text description |
| Owner | OwnerId | reference | Assigned user |
| Pricebook | Pricebook2Id | reference | Associated price book |
| Is Reduction Order | IsReductionOrder | boolean | Whether this is a reduction order |
| Original Order | OriginalOrderId | reference | Original order (for reduction orders) |
| Billing Address | BillingStreet, BillingCity, BillingState, BillingPostalCode, BillingCountry | address | Billing address |
| Shipping Address | ShippingStreet, ShippingCity, ShippingState, ShippingPostalCode, ShippingCountry | address | Shipping address |
| Activated Date | ActivatedDate | datetime | When the order was activated |
| Activated By | ActivatedById | reference | User who activated the order |
| Order Reference Number | OrderReferenceNumber | string | External reference number |
| Po Number | PoNumber | string | Purchase order number |
| Po Date | PoDate | date | Purchase order date |

---

## Key Relationships

### Parent Relationships (Order looks up to)
- **Account** (AccountId) -- required
- **Contract** (ContractId) -- optional
- **Pricebook2** (Pricebook2Id) -- optional
- **Original Order** (OriginalOrderId) -- for reduction orders

### Child Relationships
| Child Object | Relationship Name | Foreign Key |
|-------------|-------------------|-------------|
| OrderItem | OrderItems | OrderId |
| OrderHistory | Histories | OrderId |
| Task | Tasks | WhatId |
| Event | Events | WhatId |
| Note | Notes | ParentId |
| Attachment | Attachments | ParentId |

---

## Common SOQL Queries

```sql
-- Active orders
SELECT Id, OrderNumber, Account.Name, Status, TotalAmount, EffectiveDate
FROM Order
WHERE Status = 'Activated'
ORDER BY EffectiveDate DESC

-- Orders with line items
SELECT Id, OrderNumber, TotalAmount,
  (SELECT Id, PricebookEntry.Product2.Name, Quantity, UnitPrice, TotalPrice FROM OrderItems)
FROM Order
WHERE Id = '801xx000001ABCDEF'

-- Orders by account
SELECT Id, OrderNumber, Status, TotalAmount, EffectiveDate, EndDate
FROM Order
WHERE AccountId = '001xx000003ABCDEF'
ORDER BY EffectiveDate DESC

-- Monthly order totals
SELECT CALENDAR_MONTH(EffectiveDate) mnth, CALENDAR_YEAR(EffectiveDate) yr,
  COUNT(Id) cnt, SUM(TotalAmount) total
FROM Order
WHERE Status = 'Activated'
GROUP BY CALENDAR_YEAR(EffectiveDate), CALENDAR_MONTH(EffectiveDate)
ORDER BY CALENDAR_YEAR(EffectiveDate) DESC, CALENDAR_MONTH(EffectiveDate) DESC

-- Draft orders (pending activation)
SELECT Id, OrderNumber, Account.Name, TotalAmount, CreatedDate
FROM Order
WHERE Status = 'Draft'
ORDER BY CreatedDate DESC
```

---

## API Examples

### Create an Order

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Order/ \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "AccountId": "001xx000003ABCDEF",
    "EffectiveDate": "2025-01-15",
    "Status": "Draft",
    "Pricebook2Id": "01sxx000001STANDARD",
    "Description": "Q1 software order"
  }'
```

### Read an Order

```bash
curl https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Order/801xx000001ABCDEF \
  -H "Authorization: Bearer {token}"
```

### Update an Order (Activate)

```bash
curl -X PATCH https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Order/801xx000001ABCDEF \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Status": "Activated"
  }'
```

---

## Common Picklist Values

### Status
`Draft`, `Activated`

> **Note:** Custom statuses can be added. The default statuses are Draft and Activated. Once activated, an order generally cannot be returned to Draft (configurable via status picklist settings).

---

## Tips and Gotchas

- **Status lifecycle:** Orders start as Draft. Activate to begin fulfillment. Custom statuses can be configured.
- **TotalAmount is read-only:** It is automatically calculated from the sum of OrderItem TotalPrice values. You cannot set it directly.
- **OrderNumber is auto-generated:** Cannot be set or modified.
- **Price Book required for items:** Set Pricebook2Id on the Order before adding OrderItems. The PricebookEntry on each OrderItem must belong to the same Price Book.
- **Reduction Orders:** Enable the Reduction Orders feature to allow negative-quantity order items for returns/credits. Set IsReductionOrder = true.
- **Contract linkage:** ContractId is optional. If set, the Order is associated with the Contract. Useful for tracking which orders fulfill a contract.
- **Billing/Shipping addresses:** These default from the Account but can be overridden per order.
- **Cannot delete activated orders:** Activated orders cannot be deleted. You must change the status first (if your config allows) or use Reduction Orders.
- **OrderItem (Order Products):** Orders need at least one OrderItem to be meaningful. Add OrderItems after creating the Order.
- **Activated Date:** Automatically populated when the order is activated. ActivatedById is set to the user who triggered the activation.

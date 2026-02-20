# PricebookEntry -- Quick Reference Card

| Property | Value |
|----------|-------|
| **Object Name** | PricebookEntry |
| **API Name** | PricebookEntry |
| **Key Prefix** | 01u |
| **Label** | Price Book Entry |
| **Plural Label** | Price Book Entries |

---

## Required Fields

- **Pricebook2Id** (Reference) -- the price book this entry belongs to
- **Product2Id** (Reference) -- the product this entry prices
- **UnitPrice** (Currency) -- the list price

---

## Key Fields

| Field | API Name | Type | Description |
|-------|----------|------|-------------|
| PricebookEntry ID | Id | id | Unique 18-char identifier |
| Price Book | Pricebook2Id | reference | Lookup to Price Book (required) |
| Product | Product2Id | reference | Lookup to Product (required) |
| Unit Price | UnitPrice | currency | List price (required) |
| Is Active | IsActive | boolean | Whether this entry is active |
| Use Standard Price | UseStandardPrice | boolean | Whether to inherit standard price book price |
| Name | Name | string | Product name (read-only, inherited from Product2) |
| Product Code | ProductCode | string | Product code (read-only, inherited from Product2) |
| Currency ISO Code | CurrencyIsoCode | picklist | Currency (multi-currency orgs only) |
| Created Date | CreatedDate | datetime | Record creation timestamp |
| Last Modified Date | LastModifiedDate | datetime | Last modification timestamp |
| Is Deleted | IsDeleted | boolean | Whether the record is in the Recycle Bin |

---

## Key Relationships

### Parent Relationships (PricebookEntry looks up to)
- **Pricebook2** (Pricebook2Id) -- the parent price book
- **Product2** (Product2Id) -- the associated product

### Child Relationships
| Child Object | Relationship Name | Foreign Key |
|-------------|-------------------|-------------|
| OpportunityLineItem | OpportunityLineItems | PricebookEntryId |
| OrderItem | OrderItems | PricebookEntryId |

---

## Common SOQL Queries

```sql
-- Standard price book entries
SELECT Id, Product2.Name, Product2.ProductCode, UnitPrice, IsActive
FROM PricebookEntry
WHERE Pricebook2.IsStandard = true AND IsActive = true
ORDER BY Product2.Name ASC

-- Entries for a specific product across all price books
SELECT Id, Pricebook2.Name, UnitPrice, IsActive, CurrencyIsoCode
FROM PricebookEntry
WHERE Product2Id = '01txx000001ABCDEF'

-- Entries in a specific custom price book
SELECT Id, Product2.Name, Product2.ProductCode, UnitPrice
FROM PricebookEntry
WHERE Pricebook2Id = '01sxx000001GHIJKL' AND IsActive = true
ORDER BY UnitPrice ASC

-- Price comparison across price books for one product
SELECT Pricebook2.Name, UnitPrice, IsActive
FROM PricebookEntry
WHERE Product2.Name = 'Enterprise License'
ORDER BY UnitPrice ASC

-- Inactive entries (may need cleanup)
SELECT Id, Product2.Name, Pricebook2.Name, UnitPrice
FROM PricebookEntry
WHERE IsActive = false
```

---

## API Examples

### Create a PricebookEntry (Standard Price Book)

First, get the Standard Price Book ID:

```bash
curl "https://yourInstance.salesforce.com/services/data/v59.0/query/?q=SELECT+Id+FROM+Pricebook2+WHERE+IsStandard=true" \
  -H "Authorization: Bearer {token}"
```

Then create the entry:

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/sobjects/PricebookEntry/ \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Pricebook2Id": "01sxx000001STANDARD",
    "Product2Id": "01txx000001ABCDEF",
    "UnitPrice": 99.99,
    "IsActive": true
  }'
```

### Create a PricebookEntry (Custom Price Book)

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/sobjects/PricebookEntry/ \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Pricebook2Id": "01sxx000001CUSTOM",
    "Product2Id": "01txx000001ABCDEF",
    "UnitPrice": 89.99,
    "IsActive": true
  }'
```

### Read a PricebookEntry

```bash
curl https://yourInstance.salesforce.com/services/data/v59.0/sobjects/PricebookEntry/01uxx000001ABCDEF \
  -H "Authorization: Bearer {token}"
```

### Update a PricebookEntry

```bash
curl -X PATCH https://yourInstance.salesforce.com/services/data/v59.0/sobjects/PricebookEntry/01uxx000001ABCDEF \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "UnitPrice": 109.99,
    "IsActive": true
  }'
```

---

## Common Picklist Values

### CurrencyIsoCode (Multi-Currency Orgs)
`USD`, `EUR`, `GBP`, `JPY`, `CAD`, `AUD`, `CHF`, `CNY`, `INR`, etc.

---

## Tips and Gotchas

- **Standard Price Book first:** You MUST create an entry in the Standard Price Book before creating entries in any custom Price Book for the same product. This is enforced by Salesforce.
- **One entry per product per price book:** Each Product2 can have only one PricebookEntry per Pricebook2 (per currency in multi-currency orgs). Attempting to create a duplicate will fail.
- **UseStandardPrice:** In custom price books, set `UseStandardPrice = true` to inherit the price from the Standard Price Book. When true, UnitPrice becomes read-only.
- **Cannot change Product2Id or Pricebook2Id:** Once created, you cannot modify the product or price book association. Delete and recreate instead.
- **IsActive cascading:** If the parent Product2 or Pricebook2 is inactive, the PricebookEntry is effectively inactive even if IsActive = true.
- **Opportunity Line Items:** OpportunityLineItem references PricebookEntry, not Product2 directly. The Opportunity must have a Pricebook2Id set before adding line items.
- **Deleting entries:** If a PricebookEntry is referenced by any OpportunityLineItem or OrderItem, you cannot delete it. Deactivate it instead.
- **Multi-currency:** In multi-currency orgs, you can have multiple PricebookEntries for the same product in the same price book, one per currency.
- **Bulk loading:** When bulk loading PricebookEntries, load Standard Price Book entries first, then custom Price Book entries.
- **Standard Price Book ID in test:** In Apex tests, use `Test.getStandardPricebookId()` to get the Standard Price Book ID.

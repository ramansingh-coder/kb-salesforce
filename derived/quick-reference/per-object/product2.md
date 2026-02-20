# Product2 -- Quick Reference Card

| Property | Value |
|----------|-------|
| **Object Name** | Product2 |
| **API Name** | Product2 |
| **Key Prefix** | 01t |
| **Label** | Product |
| **Plural Label** | Products |

---

## Required Fields

- **Name** (Text, 255 chars) -- the product name

---

## Key Fields

| Field | API Name | Type | Description |
|-------|----------|------|-------------|
| Product ID | Id | id | Unique 18-char identifier |
| Product Name | Name | string | Product name (required) |
| Product Code | ProductCode | string | SKU or product code |
| Description | Description | textarea | Product description |
| Is Active | IsActive | boolean | Whether the product is currently active |
| Family | Family | picklist | Product family/category |
| External ID | ExternalId | string | External system identifier (if configured) |
| Quantity Unit of Measure | QuantityUnitOfMeasure | picklist | Unit of measure |
| Created Date | CreatedDate | datetime | Record creation timestamp |
| Last Modified Date | LastModifiedDate | datetime | Last modification timestamp |
| Stock Keeping Unit | StockKeepingUnit | string | SKU identifier |
| Display URL | DisplayUrl | url | External URL for product display |
| External Data Source | ExternalDataSourceId | reference | Link to external data source |

---

## Key Relationships

### Parent Relationships
- None (Product2 is a top-level object)

### Child Relationships
| Child Object | Relationship Name | Foreign Key |
|-------------|-------------------|-------------|
| PricebookEntry | PricebookEntries | Product2Id |
| OpportunityLineItem | OpportunityLineItems | Product2Id |
| OrderItem | OrderItems | Product2Id (via PricebookEntry) |
| Asset | Assets | Product2Id |

---

## Common SOQL Queries

```sql
-- Active products with details
SELECT Id, Name, ProductCode, Family, IsActive, Description
FROM Product2
WHERE IsActive = true
ORDER BY Name ASC

-- Products by family
SELECT Family, COUNT(Id) cnt
FROM Product2
WHERE IsActive = true AND Family != null
GROUP BY Family

-- Products with standard prices
SELECT Id, Name, ProductCode,
  (SELECT Id, UnitPrice, IsActive, Pricebook2.Name FROM PricebookEntries)
FROM Product2
WHERE IsActive = true

-- Products not in any price book
SELECT Id, Name, ProductCode
FROM Product2
WHERE Id NOT IN (SELECT Product2Id FROM PricebookEntry)

-- Search products by name
SELECT Id, Name, ProductCode, Description, Family
FROM Product2
WHERE Name LIKE '%Enterprise%' AND IsActive = true
```

---

## API Examples

### Create a Product

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Product2/ \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Enterprise License",
    "ProductCode": "ENT-LIC-001",
    "Description": "Annual enterprise software license",
    "IsActive": true,
    "Family": "Software"
  }'
```

### Read a Product

```bash
curl https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Product2/01txx000001ABCDEF \
  -H "Authorization: Bearer {token}"
```

### Update a Product

```bash
curl -X PATCH https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Product2/01txx000001ABCDEF \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Description": "Annual enterprise software license - updated terms",
    "IsActive": true
  }'
```

---

## Common Picklist Values

### Family
`None`, `Hardware`, `Software`, `Support`, `Services`, `Training`

### Quantity Unit of Measure
`Each`, `Hours`, `Days`, `Months`, `Years`, `Licenses`, `Users`

---

## Tips and Gotchas

- **Product2 vs. Product:** The API name is `Product2` (not `Product`). The original `Product` object was deprecated; `Product2` is the current version.
- **Products need PricebookEntries:** A Product2 record alone cannot be added to an Opportunity. You must create a PricebookEntry (price) in at least one Price Book first.
- **Standard Price Book first:** Before adding a product to any custom Price Book, you must first add it to the Standard Price Book.
- **IsActive flag:** Inactive products cannot be added to new Opportunities but remain on existing records.
- **Product Families:** Use the Family picklist to categorize products. Customize the picklist values in Setup > Object Manager > Product > Fields > Family.
- **No direct price field:** Product2 does not have a price field. Prices are stored on PricebookEntry records.
- **Product Schedules:** Enable Revenue and Quantity schedules to spread product amounts over time (useful for subscriptions).
- **Archiving:** Instead of deleting products, set IsActive = false. This preserves historical data on existing opportunities and orders.
- **Multi-currency:** In multi-currency orgs, PricebookEntry handles currency-specific pricing. Product2 itself is currency-agnostic.

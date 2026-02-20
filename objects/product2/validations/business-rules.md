# Product2 Business Rules and Validation

This document describes the business rules, validation constraints, and behavioral guidelines for the Salesforce Product2 object.

---

## Required Fields

### Name (Product Name)

- **Requirement:** The `Name` field is the only field required by the Salesforce platform for Product2 creation.
- **Enforcement:** Enforced at the API level. Omitting `Name` or setting it to `null` results in `REQUIRED_FIELD_MISSING`.
- **Max Length:** 255 characters. Exceeding this length results in `STRING_TOO_LONG`.
- **Best Practice:** Use a clear, descriptive name that uniquely identifies the product. Include version numbers or editions when relevant (e.g., "Enterprise Analytics Platform v2" rather than just "Analytics").

### Custom Required Fields

- Organizations may configure additional required fields via:
  - **Custom validation rules** that enforce conditions at the record level.
  - **Page layout required fields** (UI-only; not enforced by the API).
  - **Custom field properties** where a custom field is marked as required.
- When building integrations, query the Describe API to detect org-specific requirements: `GET /services/data/v59.0/sobjects/Product2/describe` and check each field's `nillable` and `createable` properties.

---

## IsActive Controls Visibility and Availability

The `IsActive` boolean field is the primary mechanism for controlling product availability:

| Scenario | IsActive | Result |
|----------|----------|--------|
| Product available for sale | `true` | Product appears in product selection dialogs. Can be added to opportunities, quotes, and orders. |
| Product temporarily unavailable | `false` | Product is hidden from product selection. Cannot be added to new line items. Existing line items are unaffected. |
| Product reactivated | `false` -> `true` | Product immediately becomes available again. |

### Key Behaviors

1. **No cascade to line items:** Deactivating a product does not remove or modify existing OpportunityLineItem, QuoteLineItem, or OrderItem records that reference it.
2. **No cascade to PricebookEntry:** Deactivating a product does not automatically deactivate its PricebookEntry records. For complete deactivation, update both the Product2 and all associated PricebookEntry records.
3. **Both must be active:** For a product to appear in product selection, both `Product2.IsActive` and `PricebookEntry.IsActive` must be `true`.
4. **Reports and queries:** Inactive products still appear in SOQL queries and reports unless explicitly filtered with `WHERE IsActive = true`.

---

## Standard PricebookEntry Requirement

A critical business rule governs the relationship between products and price books:

### Rule

A Product2 record **must have an entry in the Standard Price Book** before it can be added to any custom price book.

### Enforcement

- Attempting to create a PricebookEntry in a custom Pricebook2 without a corresponding Standard Price Book entry results in: `FIELD_INTEGRITY_EXCEPTION: No standard price defined for this product`.
- This rule is enforced at the platform level and cannot be bypassed.

### Correct Workflow

1. Create the Product2 record.
2. Query the Standard Pricebook2 ID: `SELECT Id FROM Pricebook2 WHERE IsStandard = true`.
3. Create a PricebookEntry in the Standard Price Book with the product's list price.
4. Create PricebookEntry records in custom price books as needed.

### Integration Implications

- When syncing products from an external system, always create the Standard Price Book entry immediately after creating the product.
- Bulk imports should create all Product2 records first, then all Standard PricebookEntry records, then custom PricebookEntry records.
- If a product has no price (e.g., a placeholder), create the Standard PricebookEntry with `UnitPrice = 0`.

---

## ProductCode Best Practices

While `ProductCode` is not enforced as unique by Salesforce, organizations should treat it as a unique identifier:

### Recommendations

1. **Enforce uniqueness:** Implement a custom validation rule or duplicate rule to prevent duplicate ProductCode values:
   ```
   // Example validation rule formula
   AND(
     NOT(ISBLANK(ProductCode)),
     ProductCode != PRIORVALUE(ProductCode),
     VLOOKUP($ObjectType.Product2.Fields.Id, $ObjectType.Product2.Fields.ProductCode, ProductCode) != null
   )
   ```
   Note: VLOOKUP-based validation has limitations. A duplicate rule is generally more reliable.

2. **Consistent format:** Establish a naming convention for product codes:
   - Prefix by category: `HW-` for hardware, `SW-` for software, `SVC-` for services.
   - Include version: `SW-EAP-2024` (Software, Enterprise Analytics Platform, year 2024).
   - Keep codes human-readable but concise.

3. **Integration key:** If ProductCode is used as an integration key with external systems, consider also populating `ExternalId` with the external system's identifier to support upsert operations.

4. **Do not use for SKU:** Use `StockKeepingUnit` for inventory identification. `ProductCode` is an internal catalog identifier; `StockKeepingUnit` is for fulfillment and inventory.

---

## Archiving vs Deactivating

Salesforce provides two mechanisms for retiring products. Choose based on the use case:

### Deactivating (IsActive = false)

- **When to use:** Product is temporarily unavailable or being phased out gradually.
- **Visibility:** Product still appears in list views (unless filtered), reports, and SOQL queries.
- **Reversibility:** Set `IsActive = true` to reactivate immediately.
- **Impact:** Cannot be added to new line items. Existing line items are preserved.

### Archiving (IsArchived = true)

- **When to use:** Product is permanently retired and should be hidden from all active contexts.
- **Visibility:** Product is excluded from search results, standard list views, and product selection dialogs.
- **Reversibility:** Set `IsArchived = false` to unarchive. Note that `IsArchived` is updateable but not createable.
- **Impact:** Same as deactivation, plus hidden from search. Historical references on existing line items are preserved.
- **Best Practice:** Also set `IsActive = false` when archiving to ensure consistent behavior.

### Comparison Table

| Criteria | Deactivate | Archive |
|----------|-----------|---------|
| Can be added to new opportunities | No | No |
| Visible in search | Yes | No |
| Visible in list views | Yes (unless filtered) | No |
| Visible in reports | Yes | Yes (if explicitly queried) |
| Existing line items preserved | Yes | Yes |
| Recommended for temporary retirement | Yes | No |
| Recommended for permanent retirement | No | Yes |

---

## Product Deletion Restrictions

Salesforce enforces referential integrity for Product2 records:

### Deletion Blocked When

A Product2 record **cannot be deleted** if any of the following child records exist:

| Blocking Object | Relationship | Resolution |
|----------------|-------------|------------|
| **PricebookEntry** | Direct child | Delete all PricebookEntry records for the product first. |
| **OpportunityLineItem** | Via PricebookEntry | Remove line items from opportunities, or archive the product instead of deleting. |
| **QuoteLineItem** | Via PricebookEntry | Remove line items from quotes, or archive the product instead. |
| **OrderItem** | Via PricebookEntry | Cannot remove items from activated orders. Must archive the product. |
| **Asset** | Direct child | Reassign or delete asset records, or archive the product. |

### Error on Blocked Delete

```
DELETE_FAILED: Your attempt to delete could not be completed because it is
associated with the following: Price Book Entries, Opportunity Products
```

### Recommended Approach

1. **Never delete products with usage history.** Archive instead.
2. If deletion is absolutely required:
   a. Delete all Asset records linked to the product.
   b. Delete all OpportunityLineItem records (or remove from opportunities).
   c. Delete all QuoteLineItem records (or remove from quotes).
   d. Delete all OrderItem records (only possible on draft orders).
   e. Delete all PricebookEntry records for the product.
   f. Delete the Product2 record.
3. This cascade must be performed in reverse dependency order.

---

## StockKeepingUnit (SKU) Uniqueness

The `StockKeepingUnit` field has platform-enforced uniqueness:

- **Case-insensitive uniqueness:** `SKU-001` and `sku-001` are treated as duplicates.
- **Error on duplicate:** `DUPLICATE_VALUE: duplicate value found: StockKeepingUnit duplicates value on record with id: 01t...`
- **Null is allowed:** Multiple records can have `StockKeepingUnit = null`. Uniqueness is only enforced on non-null values.
- **Max length:** 180 characters.

### Best Practices

- Use a consistent SKU format across all products (e.g., `SKU-{CATEGORY}-{CODE}-{VARIANT}`).
- When bulk-loading products, pre-validate SKU uniqueness in the source data before sending to Salesforce.
- If the external system uses a different SKU field, map it to `StockKeepingUnit` for inventory integration and to `ExternalId` for sync key purposes.

---

## ExternalId Usage

The `ExternalId` field is purpose-built for integration:

- **External ID flag:** Marked as an external ID, enabling upsert operations via the REST API.
- **Not enforced as unique:** Unlike `StockKeepingUnit`, Salesforce does not enforce uniqueness on `ExternalId`. If uniqueness is required, implement a custom duplicate rule or validation rule.
- **Upsert pattern:** `PATCH /services/data/v59.0/sobjects/Product2/ExternalId/{value}` - creates the record if the external ID is not found, updates it if found.
- **Recommended for:** Ongoing sync from ERP, PIM, or e-commerce systems where the external system's product ID should be the match key.

---

## Field-Level Security and Sharing

### Field-Level Security

- All standard Product2 fields respect field-level security (FLS) settings.
- If a field is not visible to the API user's profile, it will not appear in query results and cannot be set in create/update operations.
- Always check FLS when debugging missing field values in API responses.

### Sharing Model

- Product2 uses a **public read** sharing model by default. All users can view products.
- Product creation and editing require the "Create" and "Edit" permissions on the Product2 object, which are typically granted via the "Standard User" profile or higher.
- Price book assignment and management require additional permissions.

---

## Data Quality Recommendations

1. **Populate ProductCode and SKU consistently.** These fields are critical for integration and reporting.
2. **Always assign a Family.** Products without a Family value cannot be grouped in product family forecasting.
3. **Use Description effectively.** Include key specifications, features, and differentiators. This text is often displayed to sales reps during product selection.
4. **Maintain ExternalId for all integrated products.** This enables reliable upsert operations and cross-system traceability.
5. **Audit inactive and archived products periodically.** Review products that have been inactive for extended periods and archive them if they are no longer needed.
6. **Validate picklist values before API operations.** Query the Describe API to confirm active picklist values match your mapping tables, especially after Salesforce org configuration changes.

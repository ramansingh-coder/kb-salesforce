# PricebookEntry Mapping Notes

## Overview

This document captures important edge cases, constraints, and integration considerations for the PricebookEntry object. PricebookEntry is a critical junction object in Salesforce's product-pricing architecture, and its unique behavior requires careful handling during data integration.

---

## 1. Junction Object: Product2 and Pricebook2

PricebookEntry serves as the junction (associative) object between Product2 and Pricebook2. Each PricebookEntry record establishes a unique relationship between one product and one price book at a specific price point.

**Entity Relationship:**
```
Product2 (1) ---- (*) PricebookEntry (*) ---- (1) Pricebook2
```

- A single Product2 can have entries in multiple price books (one entry per price book).
- A single Pricebook2 can contain entries for multiple products (one entry per product).
- The combination of `Product2Id` + `Pricebook2Id` must be unique -- no duplicate entries are allowed.
- To move a product between price books, delete the existing entry and create a new one; you cannot update the foreign keys.

---

## 2. Standard Price Book Entry Prerequisite

Before a product can be added to any **custom** price book, it **must** first have an entry in the **standard price book**. This is enforced by Salesforce at the platform level.

**Implications for Integration:**
- When syncing products and prices, always create the standard price book entry first.
- If a standard price book entry does not exist for a product, attempting to create a custom price book entry will fail with the error: `FIELD_INTEGRITY_EXCEPTION: This product must have a standard price before it can be added to a custom pricebook.`
- The standard price book has a well-known attribute: `IsStandard = true`. Its ID can be queried via:
  ```sql
  SELECT Id FROM Pricebook2 WHERE IsStandard = true
  ```
- In test contexts (unit tests), use `Test.getStandardPricebookId()` to obtain the standard price book ID.

**Recommended Create Sequence:**
1. Ensure the Product2 record exists and is active.
2. Create or verify the PricebookEntry in the standard price book.
3. Create PricebookEntry records in custom price books as needed.

---

## 3. UnitPrice: Currency Handling

`UnitPrice` is a currency field with the following considerations:

- **Precision:** 18 digits total, 2 decimal places (scale).
- **Non-negative:** The value must be greater than or equal to zero. Negative prices are not allowed.
- **Zero price:** A UnitPrice of `0.00` is valid and commonly used for free products, bundled items, or promotional entries.
- **Read-only when UseStandardPrice is true:** If `UseStandardPrice` is set to true on a custom price book entry, the `UnitPrice` is automatically inherited from the standard price book entry and cannot be directly modified.

### Multi-Currency Considerations

In organizations with **multi-currency enabled**:

- Each Pricebook2 has a `CurrencyIsoCode` field specifying its currency (e.g., `USD`, `EUR`, `GBP`).
- The `UnitPrice` on a PricebookEntry is stored in the currency of its parent Pricebook2.
- When creating entries, the `UnitPrice` value must be in the price book's currency -- no automatic currency conversion is performed on write.
- Salesforce will convert prices to the Opportunity's currency using the organization's exchange rates when products are added to Opportunities.
- The `CurrencyIsoCode` field may appear on PricebookEntry in multi-currency orgs but is read-only and derived from the parent Pricebook2.

**Integration Tip:** Always verify the price book's currency before inserting prices. Mismatched currencies will not cause an API error but will result in incorrect pricing.

---

## 4. UseStandardPrice Flag

The `UseStandardPrice` boolean field controls price inheritance for custom price book entries:

| Scenario | UseStandardPrice | UnitPrice Behavior |
|---|---|---|
| Standard price book entry | Always `false` | Must be explicitly set. This is the source price. |
| Custom price book entry (independent) | `false` | Must be explicitly set. Independent of standard price. |
| Custom price book entry (inherited) | `true` | Read-only. Mirrors the standard price book entry's UnitPrice automatically. |

**Key behaviors:**
- Setting `UseStandardPrice = true` on a standard price book entry is ignored (it has no effect).
- Changing `UseStandardPrice` from `false` to `true` on a custom entry will overwrite the current `UnitPrice` with the standard price.
- Changing `UseStandardPrice` from `true` to `false` will retain the current inherited value in `UnitPrice`, which can then be modified independently.
- When the standard price is updated and `UseStandardPrice = true`, the custom price book entry's `UnitPrice` is updated automatically.

---

## 5. Name: Auto-Populated from Product2

The `Name` field on PricebookEntry is a **read-only, system-managed** field:

- It is automatically populated with the value of `Product2.Name` from the associated product.
- It cannot be set or overridden during create or update operations.
- If the parent `Product2.Name` changes, the `PricebookEntry.Name` is automatically updated to reflect the new name.
- Do **not** include `Name` in any create or update API payloads; including it will result in an error.

**Note:** The `ProductCode` field behaves similarly -- it is inherited from `Product2.ProductCode` and is also read-only on PricebookEntry.

---

## 6. Immutable Foreign Keys: Product2Id and Pricebook2Id

Both `Product2Id` and `Pricebook2Id` are **required on create** but **cannot be updated** after the record is created:

- **Createable:** Yes
- **Updateable:** No

**Implications:**
- Including `Product2Id` or `Pricebook2Id` in an update payload will result in an error: `INVALID_FIELD_FOR_INSERT_UPDATE`.
- To reassign a product to a different price book, delete the existing PricebookEntry and create a new one.
- Upsert operations using an external ID must ensure the correct `Product2Id` and `Pricebook2Id` values are provided on initial creation; subsequent upserts must not include these fields.

**Recommended pattern for upsert integrations:**
1. Check if the PricebookEntry already exists (query by Product2Id + Pricebook2Id).
2. If it exists, send only updateable fields (UnitPrice, IsActive, UseStandardPrice).
3. If it does not exist, send all required fields including Product2Id and Pricebook2Id.

---

## 7. IsActive: Cascade Effects and Availability

The `IsActive` flag on PricebookEntry controls whether the product-price combination is available for selection:

### Three-Level Active Check

For a product to appear in product selection on Opportunities, Quotes, and Orders, **all three** of the following must be true:

1. `Product2.IsActive = true`
2. `Pricebook2.IsActive = true`
3. `PricebookEntry.IsActive = true`

If any one of these is false, the product will not be selectable.

### Impact on Existing Records

- Deactivating a PricebookEntry does **not** remove it from existing Opportunity Line Items, Quote Line Items, or Order Products that already reference it.
- Deactivation only prevents the entry from being selected for **new** line items.
- Reactivating a previously deactivated entry restores its availability immediately.

### Bulk Operations

When deactivating products in bulk, consider the cascade:
- Deactivating a Product2 record effectively deactivates all of its PricebookEntry records (without changing their IsActive values).
- Deactivating a Pricebook2 record effectively deactivates all entries within that price book.
- Neither of these actions physically updates the PricebookEntry.IsActive field; they simply prevent selection through the UI and standard APIs.

---

## 8. Currency Considerations for Multi-Currency Organizations

### Standard Behavior

In single-currency organizations:
- UnitPrice is stored in the organization's default currency.
- No currency code fields are present on PricebookEntry.

### Multi-Currency Behavior

In multi-currency organizations:
- Each Pricebook2 can have a different `CurrencyIsoCode`.
- PricebookEntry inherits the `CurrencyIsoCode` from its parent Pricebook2.
- The `CurrencyIsoCode` on PricebookEntry is read-only.
- When a product is added to an Opportunity with a different currency than the price book, Salesforce converts the price using the organization's exchange rates.

### Advanced Currency Management (Dated Exchange Rates)

If the organization uses **dated exchange rates**:
- Conversions use the exchange rate effective on the Opportunity's CloseDate.
- Changes to exchange rates do not retroactively update existing line items unless the CloseDate changes.
- PricebookEntry itself is not affected by dated exchange rates; it always stores the price in the price book's currency.

---

## 9. Deletion Restrictions

PricebookEntry records have specific deletion constraints:

- A PricebookEntry **cannot** be deleted if it is referenced by any existing:
  - OpportunityLineItem (Opportunity Product)
  - QuoteLineItem (Quote Line Item)
  - OrderItem (Order Product)
- Attempting to delete a referenced PricebookEntry will result in: `DELETE_FAILED: This price book entry is in use.`
- The recommended approach is to **deactivate** (`IsActive = false`) rather than delete, especially in production environments.
- Deleting a standard price book entry will automatically delete all corresponding custom price book entries for the same product.
- Deleted entries go to the Recycle Bin and can be restored within 15 days.

---

## 10. Unique Combination Constraint

The combination of `Product2Id` and `Pricebook2Id` must be unique:

- Each product can appear at most once in each price book.
- Attempting to create a duplicate entry will result in: `DUPLICATE_VALUE: This entry already exists in this price book.`
- For upsert operations, query first to determine whether to insert or update.
- There is no standard external ID field on PricebookEntry; consider using a composite key (`Product2Id` + `Pricebook2Id`) for matching in integration scenarios.

---

## 11. API Behavior Summary

| Operation | Product2Id | Pricebook2Id | UnitPrice | IsActive | UseStandardPrice |
|---|---|---|---|---|---|
| **Create** | Required | Required | Required* | Optional | Optional |
| **Update** | Not allowed | Not allowed | Updateable** | Updateable | Updateable |
| **Upsert** | On insert only | On insert only | Required on insert* | Optional | Optional |
| **Delete** | N/A | N/A | N/A | N/A | N/A |

\* UnitPrice is not required on create if `UseStandardPrice = true` (custom price book entries only).
\** UnitPrice is read-only when `UseStandardPrice = true`.

---

## 12. Common Integration Errors

| Error Code | Message | Cause | Resolution |
|---|---|---|---|
| `FIELD_INTEGRITY_EXCEPTION` | Standard price not defined | No standard price book entry exists for the product | Create the standard price book entry first |
| `DUPLICATE_VALUE` | Entry already exists in this price book | Product2Id + Pricebook2Id combination already exists | Query and update the existing entry instead |
| `INVALID_FIELD_FOR_INSERT_UPDATE` | Cannot update Product2Id/Pricebook2Id | Attempted to change immutable foreign key fields | Remove these fields from update payloads |
| `FIELD_CUSTOM_VALIDATION_EXCEPTION` | Various | Organization-specific validation rule failure | Review org-specific validation rules |
| `DELETE_FAILED` | Entry is in use | PricebookEntry referenced by line items | Deactivate instead of delete |
| `INVALID_CROSS_REFERENCE_KEY` | Invalid Product2Id or Pricebook2Id | Referenced record does not exist or is inaccessible | Verify the referenced records exist and are accessible |

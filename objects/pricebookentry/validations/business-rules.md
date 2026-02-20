# PricebookEntry Business Rules

## Overview

This document defines the business rules, constraints, and validation logic that govern the PricebookEntry object in Salesforce. These rules are enforced at the platform level and must be accounted for in any integration or data migration involving price book entries.

---

## Rule 1: Standard Price Book Entry Prerequisite

**Severity:** Error (blocking)
**Applies to:** Create operations on custom price book entries

### Description

A Product2 must have an active entry in the **standard price book** before it can be added to any custom price book. This is a fundamental Salesforce platform constraint that cannot be bypassed.

### Enforcement

- Salesforce validates this on every PricebookEntry insert where the target Pricebook2 is a custom price book (i.e., `Pricebook2.IsStandard = false`).
- If no standard price book entry exists for the given Product2Id, the insert fails.

### Error Details

| Property | Value |
|---|---|
| Error Code | `FIELD_INTEGRITY_EXCEPTION` |
| Message | `This product must have a standard price before it can be added to a custom pricebook.` |
| Fields | `Product2Id` |

### Integration Guidance

1. Always create the standard price book entry **first** when adding a new product to the pricing system.
2. Use the Composite API to create both the standard and custom entries in a single transaction with `allOrNone: true` to ensure atomicity.
3. Query the standard price book ID using: `SELECT Id FROM Pricebook2 WHERE IsStandard = true`.
4. In Apex test contexts, use `Test.getStandardPricebookId()` to retrieve the standard price book ID.

---

## Rule 2: UnitPrice Must Be Non-Negative

**Severity:** Error (blocking)
**Applies to:** Create and update operations

### Description

The `UnitPrice` field must be greater than or equal to zero. Negative prices are not permitted on PricebookEntry records.

### Enforcement

- Salesforce validates the UnitPrice value on every insert and update operation.
- A value of `0.00` is valid and commonly used for free products, promotional items, or bundled services.

### Error Details

| Property | Value |
|---|---|
| Error Code | `FIELD_INTEGRITY_EXCEPTION` |
| Message | `UnitPrice must be non-negative.` |
| Fields | `UnitPrice` |

### Data Type Constraints

| Constraint | Value |
|---|---|
| Minimum | `0.00` |
| Maximum | `99999999999999.99` (16 digits total) |
| Precision | 18 |
| Scale | 2 decimal places |

---

## Rule 3: Unique Combination of Product2Id and Pricebook2Id

**Severity:** Error (blocking)
**Applies to:** Create operations

### Description

The combination of `Product2Id` and `Pricebook2Id` must be unique across all PricebookEntry records. A product can appear at most once in each price book.

### Enforcement

- Salesforce maintains a unique compound index on `(Product2Id, Pricebook2Id)`.
- Attempting to create a duplicate entry results in an immediate error.
- This applies to both the standard price book and all custom price books independently.

### Error Details

| Property | Value |
|---|---|
| Error Code | `DUPLICATE_VALUE` |
| Message | `This entry already exists in this price book.` |
| Fields | (empty) |

### Integration Guidance

1. Before inserting, query for existing entries: `SELECT Id FROM PricebookEntry WHERE Product2Id = :productId AND Pricebook2Id = :pricebookId`.
2. If an entry exists, perform an update instead of an insert.
3. For bulk operations, build a lookup map of existing `Product2Id + Pricebook2Id` combinations to separate inserts from updates before submitting to the API.

---

## Rule 4: Product2Id and Pricebook2Id Are Immutable After Creation

**Severity:** Error (blocking)
**Applies to:** Update operations

### Description

Once a PricebookEntry is created, the `Product2Id` and `Pricebook2Id` fields cannot be modified. These are create-only fields.

### Enforcement

- Including `Product2Id` or `Pricebook2Id` in an update (PATCH) request will cause the operation to fail.
- This applies to all update mechanisms: REST API, SOAP API, Bulk API, Apex DML, and the UI.

### Error Details

| Property | Value |
|---|---|
| Error Code | `INVALID_FIELD_FOR_INSERT_UPDATE` |
| Message | `Unable to create/update fields: Product2Id. Please check the security settings of this field and verify that it is read/write for your profile or permission set.` |
| Fields | `Product2Id` or `Pricebook2Id` |

### Integration Guidance

1. Never include `Product2Id` or `Pricebook2Id` in update payloads.
2. To reassign a product to a different price book, delete the existing PricebookEntry and create a new one.
3. For upsert operations, ensure these fields are only sent for new records and omitted for existing records.

---

## Rule 5: IsActive Cascade Effects

**Severity:** Warning (behavioral)
**Applies to:** Product selection on Opportunities, Quotes, and Orders

### Description

For a product to be available for selection on Opportunities, Quotes, and Orders, three active flags must all be true simultaneously:

1. **Product2.IsActive** = `true`
2. **Pricebook2.IsActive** = `true`
3. **PricebookEntry.IsActive** = `true`

If any one of these is `false`, the product will not appear in product selection interfaces.

### Behavioral Details

| Scenario | PricebookEntry.IsActive | Product2.IsActive | Pricebook2.IsActive | Product Selectable? |
|---|---|---|---|---|
| All active | true | true | true | Yes |
| Entry inactive | false | true | true | No |
| Product inactive | true | false | true | No |
| Price book inactive | true | true | false | No |
| Multiple inactive | false | false | false | No |

### Impact on Existing Records

- Deactivating a PricebookEntry does **not** remove it from existing line items (OpportunityLineItem, QuoteLineItem, OrderItem).
- Existing line items continue to reference the deactivated entry and retain their pricing.
- Only new product selection is blocked.
- Reactivating the entry immediately restores its availability.

### Integration Guidance

1. When deactivating products, consider whether to also deactivate the PricebookEntry explicitly or rely on the cascade effect from Product2.IsActive.
2. For reporting purposes, query all three active flags to determine effective availability.
3. Deactivation is preferred over deletion to preserve referential integrity with existing line items.

---

## Rule 6: Deletion Restrictions

**Severity:** Error (blocking)
**Applies to:** Delete operations

### Description

A PricebookEntry cannot be deleted if it is referenced by any existing child records. This prevents orphaning of line items that depend on the price book entry for their pricing data.

### Protected by References From

| Object | Field | Description |
|---|---|---|
| OpportunityLineItem | `PricebookEntryId` | Opportunity product line items |
| QuoteLineItem | `PricebookEntryId` | Quote line items |
| OrderItem | `PricebookEntryId` | Order product line items |

### Error Details

| Property | Value |
|---|---|
| Error Code | `DELETE_FAILED` |
| Message | `This price book entry is in use.` |

### Cascade Deletion

- Deleting a **standard price book entry** will automatically cascade-delete all corresponding **custom price book entries** for the same Product2Id.
- This cascade only applies to custom entries that are not themselves referenced by line items.
- If a custom entry is referenced by line items, the cascade delete will fail.

### Integration Guidance

1. **Prefer deactivation over deletion.** Set `IsActive = false` instead of deleting records.
2. Before attempting deletion, query for referencing line items:
   ```sql
   SELECT Id FROM OpportunityLineItem WHERE PricebookEntryId = :entryId
   UNION ALL
   SELECT Id FROM QuoteLineItem WHERE PricebookEntryId = :entryId
   UNION ALL
   SELECT Id FROM OrderItem WHERE PricebookEntryId = :entryId
   ```
3. If deletion is required, first remove or reassign all referencing line items.
4. Be aware that deleting a standard entry will cascade to custom entries.

---

## Rule 7: UseStandardPrice Behavior

**Severity:** Warning (behavioral)
**Applies to:** Custom price book entries

### Description

The `UseStandardPrice` flag controls whether a custom price book entry inherits its `UnitPrice` from the corresponding standard price book entry.

### Behavioral Rules

| Action | Result |
|---|---|
| Set `UseStandardPrice = true` on a custom entry | `UnitPrice` becomes read-only and mirrors the standard price. Any existing custom UnitPrice is overwritten. |
| Set `UseStandardPrice = false` on a custom entry | `UnitPrice` retains its current value (whether inherited or independently set) and becomes editable. |
| Set `UseStandardPrice = true` on a standard entry | No effect. The flag is always false for standard entries. |
| Update standard price when custom entry has `UseStandardPrice = true` | Custom entry's `UnitPrice` is automatically updated to match. |
| Attempt to update `UnitPrice` when `UseStandardPrice = true` | Error: `UnitPrice cannot be modified when UseStandardPrice is true.` |

### Integration Guidance

1. When creating custom entries that should track the standard price, set `UseStandardPrice = true` and omit `UnitPrice`.
2. When switching from `UseStandardPrice = true` to `false`, set both fields in the same request to establish the new independent price.
3. Be aware that changing the standard price will silently propagate to all custom entries with `UseStandardPrice = true`.

---

## Rule 8: Name and ProductCode Auto-Population

**Severity:** Informational
**Applies to:** All operations

### Description

The `Name` and `ProductCode` fields on PricebookEntry are automatically derived from the associated Product2 record and cannot be directly set or modified.

### Behavioral Rules

| Field | Source | Behavior |
|---|---|---|
| `Name` | `Product2.Name` | Automatically populated on create. Automatically updated when Product2.Name changes. |
| `ProductCode` | `Product2.ProductCode` | Automatically populated on create. Automatically updated when Product2.ProductCode changes. |

### Integration Guidance

1. Do **not** include `Name` or `ProductCode` in create or update payloads.
2. Including these fields in a write operation will result in an error.
3. To change the name or product code displayed on a PricebookEntry, update the parent Product2 record instead.

---

## Rule 9: Multi-Currency Considerations

**Severity:** Warning (behavioral)
**Applies to:** Organizations with multi-currency enabled

### Description

In multi-currency organizations, each Pricebook2 has a `CurrencyIsoCode`, and the PricebookEntry inherits this currency. Prices must be provided in the correct currency.

### Behavioral Rules

| Rule | Description |
|---|---|
| Currency inheritance | PricebookEntry.CurrencyIsoCode is inherited from Pricebook2.CurrencyIsoCode and is read-only. |
| No auto-conversion on write | UnitPrice must be provided in the price book's currency. Salesforce does not convert on insert/update. |
| Conversion on Opportunity | When a product is added to an Opportunity, Salesforce converts the price to the Opportunity's currency using the org's exchange rates. |
| Dated exchange rates | If enabled, conversions use the rate effective on the Opportunity's CloseDate. |

### Integration Guidance

1. Always verify the target price book's currency before inserting prices.
2. Maintain currency-aware price data in your source system.
3. If you need the same product at different prices in different currencies, create separate Pricebook2 records for each currency, each with its own PricebookEntry records.

---

## Rule 10: Record Accessibility and Sharing

**Severity:** Informational
**Applies to:** All operations

### Description

PricebookEntry access is controlled by the parent Pricebook2's sharing settings and the user's profile permissions.

### Access Rules

| Requirement | Description |
|---|---|
| Object-level access | User must have Read/Create/Edit/Delete permissions on PricebookEntry via their profile or permission set. |
| Price book access | User must have access to the parent Pricebook2 record. |
| Product access | User must have read access to the referenced Product2 record. |
| Standard price book | The standard price book is accessible to all users with PricebookEntry object access. |
| Custom price books | Access to custom price books can be restricted via sharing rules. |

---

## Validation Rule Summary

| # | Rule | Severity | Trigger | Error Code |
|---|---|---|---|---|
| 1 | Standard price book entry prerequisite | Error | Create (custom PB) | `FIELD_INTEGRITY_EXCEPTION` |
| 2 | UnitPrice non-negative | Error | Create, Update | `FIELD_INTEGRITY_EXCEPTION` |
| 3 | Unique Product2Id + Pricebook2Id | Error | Create | `DUPLICATE_VALUE` |
| 4 | Immutable Product2Id/Pricebook2Id | Error | Update | `INVALID_FIELD_FOR_INSERT_UPDATE` |
| 5 | IsActive cascade for selection | Behavioral | Product selection | N/A |
| 6 | Deletion restricted by child records | Error | Delete | `DELETE_FAILED` |
| 7 | UseStandardPrice inheritance | Behavioral | Create, Update | N/A |
| 8 | Name/ProductCode auto-population | Informational | All | N/A |
| 9 | Multi-currency price handling | Behavioral | Create, Update | N/A |
| 10 | Record accessibility and sharing | Informational | All | `INSUFFICIENT_ACCESS` |

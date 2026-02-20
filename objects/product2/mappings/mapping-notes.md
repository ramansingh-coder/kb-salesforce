# Product2 Mapping Notes

This document captures edge cases, integration considerations, and important behavioral details for mapping data to and from the Salesforce Product2 object.

---

## Product2 vs PricebookEntry Relationship

The Product2 and PricebookEntry objects work together to define a sellable product with pricing:

- **Product2** defines the product itself: its name, description, product code, SKU, family, and active status.
- **PricebookEntry** defines the price of a product within a specific price book. It links a Product2 record to a Pricebook2 record with a `UnitPrice`.

This separation enables:
- A single product to have different prices in different price books (e.g., regional pricing, partner pricing, promotional pricing).
- Product catalog management independent of pricing decisions.
- Multiple currencies per product when multi-currency is enabled.

### Key Rules

1. **Standard Price Book entry is mandatory.** Before a product can be added to any custom price book, it must first have an entry in the Standard Price Book. Attempting to create a PricebookEntry in a custom Pricebook2 without a corresponding Standard Price Book entry will fail with `FIELD_INTEGRITY_EXCEPTION`.
2. **Creating a product does not automatically create a PricebookEntry.** After creating a Product2 record, you must separately create at least one PricebookEntry record to make the product available for use on opportunities, quotes, and orders.
3. **PricebookEntry has its own IsActive flag.** A product can be active (`Product2.IsActive = true`) but its price book entry can be inactive (`PricebookEntry.IsActive = false`). Both must be active for the product to be selectable.

---

## IsActive Flag Behavior

The `IsActive` boolean field on Product2 controls the product's availability:

| IsActive | Behavior |
|----------|----------|
| `true` | Product appears in product selection lists. Can be added to opportunities, quotes, and orders. |
| `false` | Product is hidden from product selection lists. Cannot be added to new line items. Existing line items that reference the product are preserved and remain functional. |

### Integration Considerations

- When syncing from an external system, map the external system's "active" or "available" status to `IsActive`.
- Deactivating a product does not cascade to PricebookEntry records. If you want to fully remove a product from availability, deactivate both the Product2 and all related PricebookEntry records.
- Reactivating a product (`IsActive = false` to `true`) immediately makes it available again, assuming its PricebookEntry records are also active.

---

## ProductCode Uniqueness

Salesforce does **not enforce uniqueness** on the `ProductCode` field at the platform level. However:

- **Best Practice:** Treat ProductCode as unique within your organization. Duplicate ProductCode values lead to confusion in integrations, reports, and product selection.
- **Integration Pattern:** When upserting products from an external system, consider using `ExternalId` or `StockKeepingUnit` (which is enforced as unique) as the match key rather than `ProductCode`.
- **Validation Rule:** Organizations should consider implementing a custom validation rule or duplicate rule to enforce uniqueness on ProductCode if required by business processes.

---

## Family Picklist Customization

The `Family` picklist is fully customizable:

- **Default Values:** Salesforce provides no default picklist values for `Family` in a new org. The values listed in this knowledge base (None, Hardware, Software, Services, Subscription, Support, Training, Consulting) are typical but not guaranteed.
- **Restricted Picklist:** If `Family` is configured as a restricted picklist, API requests with values not in the active picklist will fail with `INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST`.
- **Impact on Forecasting:** The `Family` field is used as a dimension in opportunity product forecasting. Changes to picklist values affect forecast categories.
- **Mapping Strategy:** Before integration, query the active picklist values using the Describe API: `GET /services/data/v59.0/sobjects/Product2/describe` and extract the `Family` field's `picklistValues` array.

---

## ExternalId for Integration

The `ExternalId` field on Product2 is specifically designed for integration:

- **Marked as External ID:** The field has the `externalId` attribute set to `true`, enabling upsert operations.
- **Upsert Endpoint:** `PATCH /services/data/v59.0/sobjects/Product2/ExternalId/{value}`
- **Not Unique by Default:** Unlike `StockKeepingUnit`, the `ExternalId` field is not enforced as unique by Salesforce. If uniqueness is required, implement a custom unique index or validation rule.
- **Typical Usage:** Store the product's primary key from the source ERP/PIM system. This enables idempotent sync: the same payload can be sent repeatedly without creating duplicates.

---

## Relationship to OpportunityLineItem

Products do not link directly to OpportunityLineItem. The relationship chain is:

```
Product2 --> PricebookEntry --> OpportunityLineItem
                |
                +--> Pricebook2 --> Opportunity.Pricebook2Id
```

### How It Works

1. An Opportunity is associated with a Pricebook2 via `Opportunity.Pricebook2Id`.
2. When adding a product to an opportunity, an OpportunityLineItem is created referencing a `PricebookEntryId`.
3. The PricebookEntry must belong to the same Pricebook2 as the opportunity's price book.
4. The OpportunityLineItem stores `Product2Id` as a denormalized reference for convenience, but the authoritative link is through `PricebookEntryId`.

### Implications for Integration

- When creating OpportunityLineItems programmatically, you need the `PricebookEntryId`, not just the `Product2Id`.
- To find the correct PricebookEntry: `SELECT Id FROM PricebookEntry WHERE Product2Id = '01t...' AND Pricebook2Id = '01s...' AND IsActive = true`
- The same pattern applies to QuoteLineItem and OrderItem.

---

## Standard Price Book Entry Requirement

The Standard Price Book is a special, system-defined price book:

- Every Salesforce org has exactly one Standard Price Book.
- A product must have an active entry in the Standard Price Book before it can be added to any custom price book.
- The Standard Price Book cannot be deleted.

### Typical Integration Workflow for New Products

1. **Create the Product2 record.**
2. **Query the Standard Pricebook2 ID:** `SELECT Id FROM Pricebook2 WHERE IsStandard = true`
3. **Create a PricebookEntry** in the Standard Price Book with the product's list price.
4. **Optionally create PricebookEntry records** in custom price books with adjusted pricing.

### Common Error

```
FIELD_INTEGRITY_EXCEPTION: "No standard price defined for this product"
```

This error occurs when attempting to create a PricebookEntry in a custom price book without a Standard Price Book entry. Always create the standard entry first.

---

## Archiving vs Deactivating

| Action | IsActive | IsArchived | Effect |
|--------|----------|------------|--------|
| Active product | `true` | `false` | Product is fully available. |
| Deactivated product | `false` | `false` | Product cannot be added to new line items. Visible in product lists with filters. |
| Archived product | `false` | `true` | Product is hidden from search, list views, and selection. Preserved for historical data. |
| Unarchived product | `true` | `false` | Product is restored to full availability. |

### When to Archive vs Deactivate

- **Deactivate** when the product is temporarily unavailable or being phased out. Users can still find it in reports and lists.
- **Archive** when the product is permanently retired. It should not appear in any active context. Historical references on existing line items are preserved.
- **Delete** only if the product has never been used (no PricebookEntry, no line item references). Deletion is blocked if any references exist.

---

## Product Deletion Restrictions

A Product2 record **cannot be deleted** if any of the following references exist:

| Blocking Reference | Object | Resolution |
|-------------------|--------|------------|
| Price book entries | PricebookEntry | Delete all PricebookEntry records for the product first. |
| Opportunity line items | OpportunityLineItem | Remove or reassign line items, or archive the product instead. |
| Quote line items | QuoteLineItem | Remove or reassign line items, or archive the product instead. |
| Order items | OrderItem | Cannot remove order items from activated orders. Archive the product instead. |
| Assets | Asset | Reassign or delete assets, or archive the product instead. |

**Recommendation:** For products with any historical usage, always prefer archiving over deletion to maintain data integrity and audit trail.

---

## Multi-Currency Considerations

When multi-currency is enabled in the Salesforce org:

- The `UnitPrice` on PricebookEntry is currency-aware and respects the `CurrencyIsoCode` field.
- Product2 itself does not have a currency field; pricing currency is managed at the PricebookEntry level.
- A single product can have PricebookEntry records in multiple currencies within the same price book.
- When mapping from an external system that includes product-level pricing, ensure the price and currency are mapped to PricebookEntry, not Product2.

---

## Bulk Operation Considerations

- **Batch Size:** The recommended batch size for Product2 upsert is 200 records per API call (Salesforce default for Bulk API 2.0 and composite requests).
- **SKU Uniqueness:** When bulk-inserting products, duplicate `StockKeepingUnit` values within the same batch or across existing records will cause individual record failures. Use `allOrNone: false` to allow partial success.
- **ExternalId Upsert:** Bulk upsert via `ExternalId` is the recommended pattern for ongoing sync from external systems. Use Bulk API 2.0 for large volumes (> 2,000 records).
- **Order of Operations:** When creating products with pricing, create all Product2 records first, then create PricebookEntry records in a second operation. This avoids reference integrity errors.

# PricebookEntry Field Reference

## Overview

The **PricebookEntry** object represents a product entry (price) in a specific price book. It serves as the junction object between **Product2** and **Pricebook2**, defining the price at which a product is offered within a given price book. Each PricebookEntry record links exactly one Product2 to exactly one Pricebook2 with a specific UnitPrice.

**API Name:** `PricebookEntry`
**Key Prefix:** `01u`
**Label:** Price Book Entry
**Label (Plural):** Price Book Entries

---

## Key Relationships

| Relationship | Field | References | Description |
|---|---|---|---|
| Price Book | `Pricebook2Id` | `Pricebook2` | The price book this entry belongs to. Required on create; not updateable after creation. |
| Product | `Product2Id` | `Product2` | The product this entry provides pricing for. Required on create; not updateable after creation. |
| Created By | `CreatedById` | `User` | The user who created this record. System-managed. |
| Last Modified By | `LastModifiedById` | `User` | The user who last modified this record. System-managed. |

---

## Fields

### Id

| Property | Value |
|---|---|
| **Label** | Price Book Entry ID |
| **API Name** | `Id` |
| **Type** | `id` |
| **Length** | 18 |
| **Required** | Yes |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |

Unique identifier for the PricebookEntry record. 18-character case-insensitive Salesforce ID with key prefix `01u`. Automatically assigned by Salesforce on creation.

---

### Name

| Property | Value |
|---|---|
| **Label** | Price Book Entry Name |
| **API Name** | `Name` |
| **Type** | `string` |
| **Length** | 255 |
| **Required** | No (auto-populated) |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |

Auto-populated name derived from the associated Product2 record's Name field. This field is read-only and cannot be set directly. When the parent Product2.Name changes, this field is automatically updated to reflect the new value.

---

### Pricebook2Id

| Property | Value |
|---|---|
| **Label** | Price Book ID |
| **API Name** | `Pricebook2Id` |
| **Type** | `reference` |
| **Length** | 18 |
| **Required** | Yes |
| **Createable** | Yes |
| **Updateable** | No |
| **Nillable** | No |
| **References** | `Pricebook2` |
| **Relationship Name** | `Pricebook2` |

ID of the Pricebook2 (Price Book) that this entry belongs to. Required on create. **Cannot be updated after creation.** This field, combined with Product2Id, establishes the junction relationship between products and price books. The combination of Pricebook2Id and Product2Id must be unique across all PricebookEntry records.

---

### Product2Id

| Property | Value |
|---|---|
| **Label** | Product ID |
| **API Name** | `Product2Id` |
| **Type** | `reference` |
| **Length** | 18 |
| **Required** | Yes |
| **Createable** | Yes |
| **Updateable** | No |
| **Nillable** | No |
| **References** | `Product2` |
| **Relationship Name** | `Product2` |

ID of the Product2 record that this price book entry provides pricing for. Required on create. **Cannot be updated after creation.** A product must first have an entry in the standard price book before it can be added to any custom price book.

---

### UnitPrice

| Property | Value |
|---|---|
| **Label** | List Price |
| **API Name** | `UnitPrice` |
| **Type** | `currency` |
| **Precision** | 18 |
| **Scale** | 2 |
| **Required** | Yes |
| **Createable** | Yes |
| **Updateable** | Yes |
| **Nillable** | No |

Unit price (list price) of the product in this price book. This is a currency field that must be non-negative (>= 0). In multi-currency organizations, the value is stored in the currency of the associated price book. When UseStandardPrice is true on a custom price book entry, this field becomes read-only and mirrors the standard price book entry value.

---

### IsActive

| Property | Value |
|---|---|
| **Label** | Active |
| **API Name** | `IsActive` |
| **Type** | `boolean` |
| **Required** | No |
| **Createable** | Yes |
| **Updateable** | Yes |
| **Nillable** | No |
| **Default** | `false` |

Indicates whether this price book entry is active and available for use. Both the PricebookEntry and its parent Product2 must have IsActive set to true for the product-price combination to be selectable on Opportunities, Quotes, and Orders. Deactivating a PricebookEntry does not affect existing line items that reference it.

---

### UseStandardPrice

| Property | Value |
|---|---|
| **Label** | Use Standard Price |
| **API Name** | `UseStandardPrice` |
| **Type** | `boolean` |
| **Required** | No |
| **Createable** | Yes |
| **Updateable** | Yes |
| **Nillable** | No |
| **Default** | `false` |

Indicates whether this custom price book entry inherits its UnitPrice from the corresponding standard price book entry. This field is only meaningful for entries in custom price books; it is always false for standard price book entries. When set to true, UnitPrice becomes read-only and automatically stays in sync with the standard price.

---

### CreatedDate

| Property | Value |
|---|---|
| **Label** | Created Date |
| **API Name** | `CreatedDate` |
| **Type** | `datetime` |
| **Required** | No (system-managed) |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |

Date and time when the PricebookEntry record was created. Automatically set by Salesforce. Stored and returned in ISO 8601 format (e.g., `2026-01-15T09:30:00.000Z`).

---

### CreatedById

| Property | Value |
|---|---|
| **Label** | Created By ID |
| **API Name** | `CreatedById` |
| **Type** | `reference` |
| **Length** | 18 |
| **Required** | No (system-managed) |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |
| **References** | `User` |
| **Relationship Name** | `CreatedBy` |

ID of the User who created this PricebookEntry record. Automatically set by Salesforce and cannot be overridden.

---

### LastModifiedDate

| Property | Value |
|---|---|
| **Label** | Last Modified Date |
| **API Name** | `LastModifiedDate` |
| **Type** | `datetime` |
| **Required** | No (system-managed) |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |

Date and time when the PricebookEntry record was last modified by a user. Automatically updated by Salesforce. ISO 8601 format.

---

### LastModifiedById

| Property | Value |
|---|---|
| **Label** | Last Modified By ID |
| **API Name** | `LastModifiedById` |
| **Type** | `reference` |
| **Length** | 18 |
| **Required** | No (system-managed) |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |
| **References** | `User` |
| **Relationship Name** | `LastModifiedBy` |

ID of the User who last modified this PricebookEntry record. Automatically updated by Salesforce.

---

### SystemModstamp

| Property | Value |
|---|---|
| **Label** | System Modstamp |
| **API Name** | `SystemModstamp` |
| **Type** | `datetime` |
| **Required** | No (system-managed) |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |

System timestamp of the last modification, including modifications made by automated processes (workflows, triggers, system updates). Used for replication and sync operations. May differ from LastModifiedDate when system processes update the record without a user action.

---

### ProductCode

| Property | Value |
|---|---|
| **Label** | Product Code |
| **API Name** | `ProductCode` |
| **Type** | `string` |
| **Length** | 255 |
| **Required** | No |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | Yes |

Product code inherited from the associated Product2 record's ProductCode field. This field is read-only on PricebookEntry and is automatically kept in sync with Product2.ProductCode. Useful for filtering, searching, and identifying products without needing to perform a join to the Product2 table.

---

### IsDeleted

| Property | Value |
|---|---|
| **Label** | Deleted |
| **API Name** | `IsDeleted` |
| **Type** | `boolean` |
| **Required** | No (system-managed) |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |
| **Default** | `false` |

System flag indicating whether the record has been moved to the Recycle Bin. Only visible when querying with `queryAll` or the `IsDeleted` field is specifically included in the WHERE clause. Deleted records are recoverable from the Recycle Bin for 15 days.

---

### IsArchived

| Property | Value |
|---|---|
| **Label** | Archived |
| **API Name** | `IsArchived` |
| **Type** | `boolean` |
| **Required** | No (system-managed) |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |
| **Default** | `false` |

Indicates whether this price book entry has been archived. Archiving is controlled by the parent Product2 record's IsArchived status. Archived entries are hidden from most list views and product selection interfaces but are retained for historical reference on existing line items. Archived records are excluded from standard SOQL queries unless explicitly filtered for.

---

## Notes

- **Junction Object:** PricebookEntry is a junction object between Product2 and Pricebook2. Each record uniquely associates one product with one price book at a specific price.
- **Standard Price Book Prerequisite:** A product must have an active entry in the standard price book before entries can be created in any custom price book.
- **Name Auto-Population:** The Name field is automatically derived from Product2.Name and cannot be manually set or overridden.
- **Immutable Foreign Keys:** Both Pricebook2Id and Product2Id are set on creation and cannot be changed afterward. To associate a product with a different price book, a new PricebookEntry must be created.
- **Multi-Currency:** In organizations with multi-currency enabled, UnitPrice is stored in the currency of the parent Pricebook2. The CurrencyIsoCode field may also be present.
- **Cascading Active Status:** For a price book entry to be usable, both the Product2.IsActive and PricebookEntry.IsActive must be true, and the parent Pricebook2.IsActive must also be true.

# Product2 Field Reference

Complete field reference for the Salesforce **Product2** standard object.

The Product2 object represents a product that an organization sells. Products are defined independently of pricing; prices are managed through the **PricebookEntry** object, which associates a Product2 with a **Pricebook2** at a specific price.

---

## Standard Fields

### Id

| Property | Value |
|----------|-------|
| **Label** | Product ID |
| **API Name** | Id |
| **Type** | id |
| **Length** | 18 |
| **Required** | Yes (system-generated) |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |

Unique 18-character Salesforce identifier with key prefix `01t`. System-generated upon record creation. The 15-character case-sensitive version is also valid in many API contexts but the 18-character case-insensitive version is preferred.

---

### Name

| Property | Value |
|----------|-------|
| **Label** | Product Name |
| **API Name** | Name |
| **Type** | string |
| **Length** | 255 |
| **Required** | Yes |
| **Createable** | Yes |
| **Updateable** | Yes |
| **Nillable** | No |

The name of the product. This is the primary identifier displayed in the Salesforce UI. Maximum 255 characters. Required on both create and update operations (cannot be set to null).

---

### ProductCode

| Property | Value |
|----------|-------|
| **Label** | Product Code |
| **API Name** | ProductCode |
| **Type** | string |
| **Length** | 255 |
| **Required** | No |
| **Createable** | Yes |
| **Updateable** | Yes |
| **Nillable** | Yes |

An internal code or product number. Not enforced as unique by Salesforce, but it is best practice to maintain uniqueness, especially when used as a key for integrations. Maximum 255 characters.

---

### Description

| Property | Value |
|----------|-------|
| **Label** | Product Description |
| **API Name** | Description |
| **Type** | textarea |
| **Length** | 4000 |
| **Required** | No |
| **Createable** | Yes |
| **Updateable** | Yes |
| **Nillable** | Yes |

A text description of the product. Supports up to 4,000 characters. Plain text only; rich text is not supported on the standard field.

---

### IsActive

| Property | Value |
|----------|-------|
| **Label** | Active |
| **API Name** | IsActive |
| **Type** | boolean |
| **Length** | 0 |
| **Required** | No |
| **Createable** | Yes |
| **Updateable** | Yes |
| **Nillable** | No |
| **Default** | true |

Controls whether the product is available for selection. When set to `false`:
- The product cannot be added to new opportunities, quotes, or orders.
- Existing references on opportunity line items, quote line items, and order items are preserved.
- Associated PricebookEntry records should also be deactivated for a clean deactivation.

---

### Family

| Property | Value |
|----------|-------|
| **Label** | Product Family |
| **API Name** | Family |
| **Type** | picklist |
| **Length** | 255 |
| **Required** | No |
| **Createable** | Yes |
| **Updateable** | Yes |
| **Nillable** | Yes |

Product family or category used to group products for reporting and forecasting.

#### Standard Picklist Values

| Value | Active | Default | Description |
|-------|--------|---------|-------------|
| `None` | Yes | Yes | No product family assigned. Default value when no family is selected. |
| `Hardware` | Yes | No | Physical hardware products including devices, components, and equipment. |
| `Software` | Yes | No | Software licenses, applications, and digital products. |
| `Services` | Yes | No | Professional services, implementation, and custom work. |
| `Subscription` | Yes | No | Recurring subscription-based products and SaaS offerings. |
| `Support` | Yes | No | Support plans, maintenance agreements, and warranty extensions. |
| `Training` | Yes | No | Training programs, courses, certifications, and educational content. |
| `Consulting` | Yes | No | Advisory and consulting engagements. |

**Note:** These picklist values are customizable by the Salesforce administrator. Organizations commonly add, remove, or rename values to match their product catalog structure. The `Family` field is used as a grouping dimension in opportunity product forecasting and revenue reports.

---

### ExternalDataSourceId

| Property | Value |
|----------|-------|
| **Label** | External Data Source ID |
| **API Name** | ExternalDataSourceId |
| **Type** | reference |
| **Length** | 18 |
| **Required** | No |
| **Createable** | Yes |
| **Updateable** | No |
| **Nillable** | Yes |
| **References** | ExternalDataSource |

ID of the external data source associated with this product. Used with Salesforce Connect to indicate that this product record is backed by an external system. This field is set during record creation and cannot be changed afterward.

---

### ExternalId

| Property | Value |
|----------|-------|
| **Label** | External ID |
| **API Name** | ExternalId |
| **Type** | string |
| **Length** | 255 |
| **Required** | No |
| **Createable** | Yes |
| **Updateable** | Yes |
| **Nillable** | Yes |
| **External ID** | Yes |

An external identifier for the product, typically originating from an ERP system, product information management (PIM) system, or external catalog. Can be used as the external ID field in upsert operations via the Salesforce API, enabling idempotent create-or-update behavior based on the external system's identifier.

---

### DisplayUrl

| Property | Value |
|----------|-------|
| **Label** | Display URL |
| **API Name** | DisplayUrl |
| **Type** | url |
| **Length** | 1000 |
| **Required** | No |
| **Createable** | Yes |
| **Updateable** | Yes |
| **Nillable** | Yes |

URL pointing to the product record in an external system. Commonly used with Salesforce Connect to provide a link back to the product detail page in the originating external data source. Maximum 1,000 characters.

---

### QuantityUnitOfMeasure

| Property | Value |
|----------|-------|
| **Label** | Quantity Unit Of Measure |
| **API Name** | QuantityUnitOfMeasure |
| **Type** | picklist |
| **Length** | 255 |
| **Required** | No |
| **Createable** | Yes |
| **Updateable** | Yes |
| **Nillable** | Yes |

The default unit of measure for the product quantity. This value flows through to OpportunityLineItem and QuoteLineItem records when the product is added. Picklist values include: Each, Box, Case, Dozen, Hour, Day, Month, Year, Gallon, Kilogram, Liter, Meter, Pound, Unit. Values are customizable by the administrator.

---

### StockKeepingUnit

| Property | Value |
|----------|-------|
| **Label** | Product SKU |
| **API Name** | StockKeepingUnit |
| **Type** | string |
| **Length** | 180 |
| **Required** | No |
| **Createable** | Yes |
| **Updateable** | Yes |
| **Nillable** | Yes |
| **Unique** | Yes (case-insensitive) |

The Stock Keeping Unit identifier for inventory and fulfillment. This field is unique and case-insensitive, meaning `SKU-001` and `sku-001` are treated as the same value. Maximum 180 characters. Best practice is to populate this field from the organization's inventory or ERP system.

---

### IsDeleted

| Property | Value |
|----------|-------|
| **Label** | Deleted |
| **API Name** | IsDeleted |
| **Type** | boolean |
| **Length** | 0 |
| **Required** | No |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |
| **Default** | false |

Indicates whether the record has been moved to the Recycle Bin. Available only via `queryAll()` in SOQL. Records remain in the Recycle Bin for 15 days before permanent deletion.

---

### IsArchived

| Property | Value |
|----------|-------|
| **Label** | Archived |
| **API Name** | IsArchived |
| **Type** | boolean |
| **Length** | 0 |
| **Required** | No |
| **Createable** | No |
| **Updateable** | Yes |
| **Nillable** | No |
| **Default** | false |

Indicates whether the product has been archived. Archived products:
- Do not appear in search results by default.
- Do not appear in standard product list views.
- Are preserved for historical reporting and existing line item references.
- Can be unarchived by setting this field back to `false`.

Archiving is the recommended approach when a product is no longer sold but is still referenced by existing opportunity line items, quote line items, or order items.

---

### CreatedDate

| Property | Value |
|----------|-------|
| **Label** | Created Date |
| **API Name** | CreatedDate |
| **Type** | datetime |
| **Length** | 0 |
| **Required** | No |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |

System-generated timestamp (ISO 8601 format) indicating when the record was created. Read-only.

---

### CreatedById

| Property | Value |
|----------|-------|
| **Label** | Created By ID |
| **API Name** | CreatedById |
| **Type** | reference |
| **Length** | 18 |
| **Required** | No |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |
| **References** | User |

ID of the user who created this record. System-generated and read-only.

---

### LastModifiedDate

| Property | Value |
|----------|-------|
| **Label** | Last Modified Date |
| **API Name** | LastModifiedDate |
| **Type** | datetime |
| **Length** | 0 |
| **Required** | No |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |

System-generated timestamp (ISO 8601 format) indicating when the record was last modified by a user. Read-only.

---

### LastModifiedById

| Property | Value |
|----------|-------|
| **Label** | Last Modified By ID |
| **API Name** | LastModifiedById |
| **Type** | reference |
| **Length** | 18 |
| **Required** | No |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |
| **References** | User |

ID of the user who last modified this record. System-generated and read-only.

---

### SystemModstamp

| Property | Value |
|----------|-------|
| **Label** | System Modstamp |
| **API Name** | SystemModstamp |
| **Type** | datetime |
| **Length** | 0 |
| **Required** | No |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | No |

System-generated timestamp (ISO 8601 format) indicating when the record was last modified, including modifications by automated processes such as triggers, workflow rules, and process builder flows. This value may differ from `LastModifiedDate` when changes are made by system processes.

---

### LastViewedDate

| Property | Value |
|----------|-------|
| **Label** | Last Viewed Date |
| **API Name** | LastViewedDate |
| **Type** | datetime |
| **Length** | 0 |
| **Required** | No |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | Yes |

Timestamp for when the current user last viewed this record directly. A null value indicates the record may have been referenced but not directly viewed.

---

### LastReferencedDate

| Property | Value |
|----------|-------|
| **Label** | Last Referenced Date |
| **API Name** | LastReferencedDate |
| **Type** | datetime |
| **Length** | 0 |
| **Required** | No |
| **Createable** | No |
| **Updateable** | No |
| **Nillable** | Yes |

Timestamp for when the current user last viewed a record related to this product or last referenced this record in a lookup field.

---

## Key Relationships

| Relationship | Related Object | Description |
|-------------|----------------|-------------|
| PricebookEntries | PricebookEntry | Child relationship. Each PricebookEntry links a Product2 to a Pricebook2 with a specific UnitPrice. A product must have a Standard Price Book entry before it can be added to custom price books. |
| OpportunityLineItems | OpportunityLineItem | Indirect relationship via PricebookEntry. Represents the product as a line item on an opportunity. |
| QuoteLineItems | QuoteLineItem | Indirect relationship via PricebookEntry. Represents the product as a line item on a quote. |
| OrderItems | OrderItem | Indirect relationship via PricebookEntry. Represents the product as a line item on an order. |
| Assets | Asset | Child relationship. Assets track products that have been sold or installed at a customer site. |

---

## API Usage Notes

- **SOQL Query:** `SELECT Id, Name, ProductCode, Description, IsActive, Family, StockKeepingUnit FROM Product2 WHERE IsActive = true`
- **Upsert by ExternalId:** Use the `ExternalId` field for idempotent upsert operations from external systems.
- **Upsert by SKU:** The `StockKeepingUnit` field, being unique, can also serve as an external ID for upsert operations.
- **Deletion Restrictions:** A Product2 record cannot be deleted if it is referenced by any PricebookEntry, OpportunityLineItem, QuoteLineItem, or OrderItem records. Archive or deactivate instead.

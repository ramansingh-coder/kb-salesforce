# PricebookEntry: Salesforce to Common Data Model Mapping

## Overview

This document defines the field mapping from Salesforce PricebookEntry API field names to the Common Data Model (CDM) format using snake_case conventions. Use this mapping when reading PricebookEntry records from Salesforce and transforming them into the standardized CDM format for downstream consumption.

**Source:** Salesforce PricebookEntry API
**Target:** Common Data Model (snake_case)
**Version:** 1.0

---

## Field Mappings

| Salesforce Field | CDM Field | SF Type | CDM Type | Always Present | Nullable | Notes |
|---|---|---|---|---|---|---|
| `Id` | `id` | id | string | Yes | No | 18-character Salesforce ID. |
| `Name` | `name` | string | string | Yes | No | Auto-populated from Product2.Name. |
| `Pricebook2Id` | `price_book_id` | reference | string | Yes | No | References Pricebook2 object. |
| `Product2Id` | `product_id` | reference | string | Yes | No | References Product2 object. |
| `UnitPrice` | `unit_price` | currency | number | Yes | No | List price with up to 2 decimal places. |
| `IsActive` | `is_active` | boolean | boolean | Yes | No | Active status flag. |
| `UseStandardPrice` | `use_standard_price` | boolean | boolean | Yes | No | Standard price inheritance flag. |
| `ProductCode` | `product_code` | string | string | Yes | Yes | May be null if Product2.ProductCode is blank. |
| `IsArchived` | `is_archived` | boolean | boolean | Yes | No | Archived status from parent Product2. |
| `CreatedDate` | `created_at` | datetime | datetime | Yes | No | ISO 8601 format. |
| `LastModifiedDate` | `updated_at` | datetime | datetime | Yes | No | ISO 8601 format. |

---

## Salesforce Fields Not Mapped to CDM

The following Salesforce fields are available on PricebookEntry but are intentionally excluded from the CDM schema. They are system-level fields typically used only for administrative or audit purposes:

| Salesforce Field | Type | Reason for Exclusion |
|---|---|---|
| `CreatedById` | reference | Audit field. Include only if audit trail is needed. |
| `LastModifiedById` | reference | Audit field. Include only if audit trail is needed. |
| `SystemModstamp` | datetime | Internal system timestamp. LastModifiedDate is sufficient for most use cases. |
| `IsDeleted` | boolean | Soft-delete flag. Only relevant when using queryAll. |

---

## Data Type Transformations

| Transformation | From (Salesforce) | To (CDM) | Details |
|---|---|---|---|
| Currency to Number | `currency` (e.g., `4999.99`) | `number` | Direct numeric value. Preserve 2 decimal places. |
| Datetime to ISO 8601 | `datetime` (e.g., `2026-01-15T09:30:00.000+0000`) | `string` (ISO 8601) | Convert to UTC with `Z` suffix: `2026-01-15T09:30:00.000Z`. |
| Reference to String | `reference` (18-char ID) | `string` | Direct string mapping. Preserve full 18-character ID. |
| Boolean | `boolean` | `boolean` | Direct mapping. |
| String | `string` | `string` | Direct mapping. Null values map to `null` in CDM. |

---

## SOQL Query

Use the following SOQL query to retrieve all fields needed for CDM transformation:

```sql
SELECT
    Id,
    Name,
    Pricebook2Id,
    Product2Id,
    UnitPrice,
    IsActive,
    UseStandardPrice,
    ProductCode,
    IsArchived,
    CreatedDate,
    LastModifiedDate
FROM PricebookEntry
WHERE IsDeleted = false
ORDER BY LastModifiedDate DESC
```

### With Related Object Data

To include related product and price book details in a single query:

```sql
SELECT
    Id,
    Name,
    Pricebook2Id,
    Pricebook2.Name,
    Pricebook2.IsActive,
    Product2Id,
    Product2.Name,
    Product2.ProductCode,
    Product2.IsActive,
    Product2.Family,
    UnitPrice,
    IsActive,
    UseStandardPrice,
    ProductCode,
    IsArchived,
    CreatedDate,
    LastModifiedDate
FROM PricebookEntry
WHERE IsDeleted = false
    AND IsArchived = false
ORDER BY Product2.Name ASC
```

---

## Example: Salesforce Response to CDM

**Salesforce Input:**
```json
{
  "attributes": {
    "type": "PricebookEntry",
    "url": "/services/data/v59.0/sobjects/PricebookEntry/01uHn00001ABcDEFG"
  },
  "Id": "01uHn00001ABcDEFG",
  "Name": "GenWatt Diesel 1000kW",
  "Pricebook2Id": "01s5e000001AbCdEFG",
  "Product2Id": "01tHn00001XyZAbCD",
  "UnitPrice": 4999.99,
  "IsActive": true,
  "UseStandardPrice": false,
  "ProductCode": "GC1060",
  "IsArchived": false,
  "CreatedDate": "2026-01-15T09:30:00.000+0000",
  "LastModifiedDate": "2026-02-10T14:22:00.000+0000"
}
```

**CDM Output:**
```json
{
  "id": "01uHn00001ABcDEFG",
  "name": "GenWatt Diesel 1000kW",
  "price_book_id": "01s5e000001AbCdEFG",
  "product_id": "01tHn00001XyZAbCD",
  "unit_price": 4999.99,
  "is_active": true,
  "use_standard_price": false,
  "product_code": "GC1060",
  "is_archived": false,
  "created_at": "2026-01-15T09:30:00.000Z",
  "updated_at": "2026-02-10T14:22:00.000Z"
}
```

---

## Handling Null Values

| Scenario | CDM Behavior |
|---|---|
| `ProductCode` is null in Salesforce | Set `product_code` to `null` in CDM. |
| Any non-nillable field is unexpectedly null | Log a warning and reject the record for investigation. Non-nillable fields should never be null in valid Salesforce data. |

---

## Bulk Query Considerations

When retrieving large datasets for CDM transformation:

1. Use the Salesforce Bulk API 2.0 for datasets exceeding 2,000 records.
2. Filter by `LastModifiedDate` for incremental syncs to avoid re-processing unchanged records.
3. Be aware that `IsArchived = true` records are excluded from standard queries; include an explicit filter if archived records are needed.
4. The `SystemModstamp` field (not mapped to CDM) can be used for replication tracking if `LastModifiedDate` does not capture system-level updates.

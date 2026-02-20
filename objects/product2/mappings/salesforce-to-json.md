# Salesforce Product2 to CDM Product Mapping

This document describes the field mapping from the Salesforce Product2 object to the Common Data Model (CDM) product JSON format. Use this mapping when **reading** data from Salesforce and transforming it into a platform-agnostic representation.

---

## Field Mappings

| Salesforce Field (PascalCase) | CDM Field (snake_case) | Always Present | Notes |
|-------------------------------|------------------------|----------------|-------|
| `Id` | `id` | Yes | 18-character Salesforce ID. |
| `Name` | `product_name` | Yes | Always populated (required field). |
| `ProductCode` | `product_code` | No | May be `null`. |
| `Description` | `description` | No | May be `null`. Up to 4,000 characters. |
| `IsActive` | `is_active` | Yes | Boolean. Defaults to `true`. |
| `Family` | `product_family` | No | Picklist value or `null`. |
| `ExternalDataSourceId` | `external_data_source_id` | No | Reference ID or `null`. |
| `ExternalId` | `external_id` | No | External system identifier or `null`. |
| `DisplayUrl` | `display_url` | No | URL string or `null`. |
| `QuantityUnitOfMeasure` | `quantity_unit_of_measure` | No | Picklist value or `null`. |
| `StockKeepingUnit` | `sku` | No | Unique SKU value or `null`. |
| `IsArchived` | `is_archived` | Yes | Boolean. Defaults to `false`. |
| `CreatedDate` | `created_at` | Yes | ISO 8601 datetime. |
| `LastModifiedDate` | `updated_at` | Yes | ISO 8601 datetime. |

---

## Transformation Rules

1. **Id to id**: Direct mapping. The 18-character case-insensitive Salesforce ID is used as-is.
2. **Name to product_name**: Direct mapping. No transformation needed.
3. **IsActive to is_active**: Direct boolean mapping. Salesforce returns `true` or `false`.
4. **Family to product_family**: Direct string mapping. Pass through the picklist value. If `null`, set to `null` in the CDM.
5. **CreatedDate to created_at**: Salesforce returns ISO 8601 format (e.g., `2024-03-15T10:30:00.000+0000`). Pass through directly or normalize to UTC with `Z` suffix.
6. **LastModifiedDate to updated_at**: Same datetime handling as `created_at`.
7. **StockKeepingUnit to sku**: Direct mapping. Note the field name change from the full `StockKeepingUnit` to the abbreviated `sku`.

---

## Salesforce Fields Not Mapped to CDM

The following Salesforce fields are available on Product2 but are excluded from the standard CDM mapping. They can be included as additional fields if needed by the consuming system.

| Salesforce Field | Type | Reason for Exclusion |
|-----------------|------|---------------------|
| `CreatedById` | reference | Audit field. Include when audit trail tracking is required. Map to `created_by_id` if needed. |
| `LastModifiedById` | reference | Audit field. Include when audit trail tracking is required. Map to `updated_by_id` if needed. |
| `SystemModstamp` | datetime | Internal system timestamp. `LastModifiedDate` (mapped to `updated_at`) is the preferred user-facing timestamp. |
| `LastViewedDate` | datetime | Per-user field. Not meaningful in cross-system data transfers. |
| `LastReferencedDate` | datetime | Per-user field. Not meaningful in cross-system data transfers. |
| `IsDeleted` | boolean | Only available via `queryAll()`. Standard queries exclude deleted records. |

---

## SOQL Query for Full Extract

```sql
SELECT
    Id,
    Name,
    ProductCode,
    Description,
    IsActive,
    Family,
    ExternalDataSourceId,
    ExternalId,
    DisplayUrl,
    QuantityUnitOfMeasure,
    StockKeepingUnit,
    IsArchived,
    CreatedDate,
    LastModifiedDate
FROM Product2
WHERE IsActive = true
  AND IsArchived = false
ORDER BY Name ASC
```

For incremental sync, add a timestamp filter:

```sql
SELECT
    Id, Name, ProductCode, Description, IsActive, Family,
    ExternalDataSourceId, ExternalId, DisplayUrl,
    QuantityUnitOfMeasure, StockKeepingUnit, IsArchived,
    CreatedDate, LastModifiedDate
FROM Product2
WHERE SystemModstamp > 2024-01-01T00:00:00Z
ORDER BY SystemModstamp ASC
```

---

## Example Transformation

### Salesforce API Response

```json
{
  "Id": "01t5g00000BcQfPAAV",
  "Name": "Enterprise Analytics Platform",
  "ProductCode": "EAP-2024",
  "Description": "Cloud-based analytics platform with real-time dashboards and AI-powered insights.",
  "IsActive": true,
  "Family": "Software",
  "ExternalDataSourceId": null,
  "ExternalId": "ERP-PROD-00452",
  "DisplayUrl": null,
  "QuantityUnitOfMeasure": "Each",
  "StockKeepingUnit": "SKU-EAP-2024-ENT",
  "IsArchived": false,
  "CreatedDate": "2024-03-15T10:30:00.000+0000",
  "LastModifiedDate": "2024-06-20T14:45:00.000+0000"
}
```

### CDM JSON Output

```json
{
  "id": "01t5g00000BcQfPAAV",
  "product_name": "Enterprise Analytics Platform",
  "product_code": "EAP-2024",
  "description": "Cloud-based analytics platform with real-time dashboards and AI-powered insights.",
  "is_active": true,
  "product_family": "Software",
  "external_data_source_id": null,
  "external_id": "ERP-PROD-00452",
  "display_url": null,
  "quantity_unit_of_measure": "Each",
  "sku": "SKU-EAP-2024-ENT",
  "is_archived": false,
  "created_at": "2024-03-15T10:30:00.000+0000",
  "updated_at": "2024-06-20T14:45:00.000+0000"
}
```

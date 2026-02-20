# CDM Product to Salesforce Product2 Mapping

This document describes the field mapping from the Common Data Model (CDM) product JSON format to the Salesforce Product2 object. Use this mapping when **writing** data into Salesforce.

---

## Field Mappings

| CDM Field (snake_case) | Salesforce Field (PascalCase) | Required | Notes |
|------------------------|-------------------------------|----------|-------|
| `id` | `Id` | -- | Read-only. System-generated. Use for update/delete operations only. |
| `product_name` | `Name` | **Yes** | Maximum 255 characters. Primary product identifier. |
| `product_code` | `ProductCode` | No | Maximum 255 characters. Recommended to be unique. |
| `description` | `Description` | No | Maximum 4,000 characters. Plain text only. |
| `is_active` | `IsActive` | No | Boolean. Defaults to `true` when not provided. |
| `product_family` | `Family` | No | Must match an active picklist value (see below). |
| `external_data_source_id` | `ExternalDataSourceId` | No | Set on create only. Cannot be modified after creation. |
| `external_id` | `ExternalId` | No | Maximum 255 characters. Usable as external ID for upsert. |
| `display_url` | `DisplayUrl` | No | Maximum 1,000 characters. Valid URL format. |
| `quantity_unit_of_measure` | `QuantityUnitOfMeasure` | No | Must match an active picklist value. |
| `sku` | `StockKeepingUnit` | No | Maximum 180 characters. Must be unique (case-insensitive). |
| `is_archived` | `IsArchived` | No | Boolean. Update only; cannot be set on create. |
| `created_at` | `CreatedDate` | -- | Read-only. System-generated. |
| `updated_at` | `LastModifiedDate` | -- | Read-only. System-generated. |

---

## Picklist Value Reference

### Family

| CDM Value | Salesforce Value | Notes |
|-----------|-----------------|-------|
| `"None"` | `"None"` | Default value. |
| `"Hardware"` | `"Hardware"` | Physical products. |
| `"Software"` | `"Software"` | Software licenses and digital products. |
| `"Services"` | `"Services"` | Professional services. |
| `"Subscription"` | `"Subscription"` | Recurring subscriptions. |
| `"Support"` | `"Support"` | Support and maintenance plans. |
| `"Training"` | `"Training"` | Training and educational programs. |
| `"Consulting"` | `"Consulting"` | Advisory engagements. |
| `null` | `null` | No family assigned. |

### QuantityUnitOfMeasure

| CDM Value | Salesforce Value |
|-----------|-----------------|
| `"Each"` | `"Each"` |
| `"Box"` | `"Box"` |
| `"Case"` | `"Case"` |
| `"Dozen"` | `"Dozen"` |
| `"Hour"` | `"Hour"` |
| `"Day"` | `"Day"` |
| `"Month"` | `"Month"` |
| `"Year"` | `"Year"` |
| `"Gallon"` | `"Gallon"` |
| `"Kilogram"` | `"Kilogram"` |
| `"Liter"` | `"Liter"` |
| `"Meter"` | `"Meter"` |
| `"Pound"` | `"Pound"` |
| `"Unit"` | `"Unit"` |

---

## Transformation Rules

1. **product_name to Name**: Direct mapping. No transformation. Ensure the value is non-null and non-empty.
2. **is_active to IsActive**: Direct boolean mapping. If the source field is missing, Salesforce defaults to `true`.
3. **product_family to Family**: Direct string mapping. Validate against active picklist values before sending. Invalid values will cause a `INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST` error if the picklist is restricted.
4. **sku to StockKeepingUnit**: Direct mapping. A duplicate value will cause a `DUPLICATE_VALUE` error. Perform pre-validation or use upsert with error handling.
5. **external_id to ExternalId**: Can be used as the external ID field in PATCH upsert operations: `PATCH /services/data/v59.0/sobjects/Product2/ExternalId/{value}`.
6. **is_archived to IsArchived**: Only valid on update. Sending this field on a create request has no effect (Salesforce ignores it; the field is not createable).

---

## Example Request Body

```json
{
  "Name": "Enterprise Analytics Platform",
  "ProductCode": "EAP-2024",
  "Description": "Cloud-based analytics platform with real-time dashboards and AI-powered insights.",
  "IsActive": true,
  "Family": "Software",
  "ExternalId": "ERP-PROD-00452",
  "StockKeepingUnit": "SKU-EAP-2024-ENT",
  "QuantityUnitOfMeasure": "Each"
}
```

---

## Fields Not Mapped (Salesforce System Fields)

The following Salesforce fields are system-generated and are not included in the CDM-to-Salesforce mapping:

| Salesforce Field | Reason |
|-----------------|--------|
| `CreatedById` | Auto-set to the API user or running user. |
| `LastModifiedById` | Auto-set on each modification. |
| `SystemModstamp` | Auto-set by system processes. |
| `LastViewedDate` | Per-user tracking field. |
| `LastReferencedDate` | Per-user tracking field. |
| `IsDeleted` | Managed by Salesforce delete/undelete operations. |

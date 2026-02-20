# Salesforce Account to CDM - Mapping Guide

> Mapping reference for transforming Salesforce Account object records to Common Data Model (CDM) format.

---

## Overview

This guide describes how to convert a Salesforce Account record (as returned by the REST API) into the platform-agnostic CDM format with snake_case field names. Key transformations include nesting flat address fields into structured objects and normalizing datetime formats.

---

## Field Mappings

### Identity Fields

| Salesforce Field | CDM Field | Type Conversion | Notes |
|-----------------|-----------|-----------------|-------|
| `Id` | `id` | id -> string | Direct mapping. Preserves full 18-character Salesforce ID. |
| `Name` | `company_name` | string -> string | Direct mapping. Always populated (required field). |
| `IsDeleted` | `is_deleted` | boolean -> boolean | Direct mapping. Only available via `queryAll()`. |
| `MasterRecordId` | `master_record_id` | reference -> string | Direct mapping. Only populated for merged records. |
| `PhotoUrl` | `photo_url` | url -> string | Prepend Salesforce instance URL to create fully qualified URL. |

### Account Classification

| Salesforce Field | CDM Field | Type Conversion | Notes |
|-----------------|-----------|-----------------|-------|
| `Type` | `account_type` | picklist -> string | Direct mapping. Pass through value as string. Null if not set. |
| `Industry` | `industry` | picklist -> string | Direct mapping. |
| `Rating` | `rating` | picklist -> string | Direct mapping. |
| `Ownership` | `ownership_type` | picklist -> string | Direct mapping. |
| `AccountSource` | `account_source` | picklist -> string | Direct mapping. |
| `CleanStatus` | `clean_status` | picklist -> string | Direct mapping. Only populated if Data.com Clean is enabled. |

### Hierarchy and Location

| Salesforce Field | CDM Field | Type Conversion | Notes |
|-----------------|-----------|-----------------|-------|
| `ParentId` | `parent_account_id` | reference -> string | Direct mapping. Null if no parent account. |
| `Site` | `site` | string -> string | Direct mapping. |

### Billing Address (Nesting)

Salesforce flat billing fields are combined into a nested `billing_address` object. If ALL billing fields are null, set `billing_address` to null.

| Salesforce Field | CDM Field | Type Conversion | Notes |
|-----------------|-----------|-----------------|-------|
| `BillingStreet` | `billing_address.street` | textarea -> string | Nest as `street` property. |
| `BillingCity` | `billing_address.city` | string -> string | Nest as `city` property. |
| `BillingState` | `billing_address.state` | string -> string | Nest as `state` property. |
| `BillingPostalCode` | `billing_address.postal_code` | string -> string | Nest as `postal_code` property. |
| `BillingCountry` | `billing_address.country` | string -> string | Nest as `country` property. |
| `BillingLatitude` | `billing_address.latitude` | double -> number | Nest as `latitude` property. |
| `BillingLongitude` | `billing_address.longitude` | double -> number | Nest as `longitude` property. |

**Example - Nesting billing address:**

Salesforce Input:
```json
{
  "BillingStreet": "1 Market Street\nSuite 300",
  "BillingCity": "San Francisco",
  "BillingState": "CA",
  "BillingPostalCode": "94105",
  "BillingCountry": "US",
  "BillingLatitude": 37.7935,
  "BillingLongitude": -122.3953
}
```

CDM Output:
```json
{
  "billing_address": {
    "street": "1 Market Street\nSuite 300",
    "city": "San Francisco",
    "state": "CA",
    "postal_code": "94105",
    "country": "US",
    "latitude": 37.7935,
    "longitude": -122.3953
  }
}
```

**Example - All billing fields null:**

Salesforce Input:
```json
{
  "BillingStreet": null,
  "BillingCity": null,
  "BillingState": null,
  "BillingPostalCode": null,
  "BillingCountry": null,
  "BillingLatitude": null,
  "BillingLongitude": null
}
```

CDM Output:
```json
{
  "billing_address": null
}
```

### Shipping Address (Nesting)

Identical transformation pattern as billing address.

| Salesforce Field | CDM Field | Type Conversion | Notes |
|-----------------|-----------|-----------------|-------|
| `ShippingStreet` | `shipping_address.street` | textarea -> string | Nest as `street` property. |
| `ShippingCity` | `shipping_address.city` | string -> string | Nest as `city` property. |
| `ShippingState` | `shipping_address.state` | string -> string | Nest as `state` property. |
| `ShippingPostalCode` | `shipping_address.postal_code` | string -> string | Nest as `postal_code` property. |
| `ShippingCountry` | `shipping_address.country` | string -> string | Nest as `country` property. |
| `ShippingLatitude` | `shipping_address.latitude` | double -> number | Nest as `latitude` property. |
| `ShippingLongitude` | `shipping_address.longitude` | double -> number | Nest as `longitude` property. |

### Contact Information

| Salesforce Field | CDM Field | Type Conversion | Notes |
|-----------------|-----------|-----------------|-------|
| `Phone` | `phone` | phone -> string | Direct mapping. |
| `Fax` | `fax` | phone -> string | Direct mapping. |
| `Website` | `website_url` | url -> string | Direct mapping. |

### Business Information

| Salesforce Field | CDM Field | Type Conversion | Notes |
|-----------------|-----------|-----------------|-------|
| `AccountNumber` | `account_number` | string -> string | Direct mapping. |
| `AnnualRevenue` | `annual_revenue` | currency -> number | Direct mapping. Numeric value without currency symbol. |
| `NumberOfEmployees` | `employee_count` | int -> integer | Direct mapping. |
| `TickerSymbol` | `ticker_symbol` | string -> string | Direct mapping. |
| `Description` | `description` | textarea -> string | Direct mapping. |

### Industry Classification (Extended)

| Salesforce Field | CDM Field | Type Conversion | Notes |
|-----------------|-----------|-----------------|-------|
| `Sic` | `sic_code` | string -> string | Direct mapping. |
| `SicDesc` | `sic_description` | string -> string | Direct mapping. |
| `NaicsCode` | `naics_code` | string -> string | Direct mapping. |
| `NaicsDesc` | `naics_description` | string -> string | Direct mapping. |
| `YearStarted` | `year_started` | string -> string | Direct mapping. |
| `Tradestyle` | `tradestyle` | string -> string | Direct mapping. |

### Data Enrichment

| Salesforce Field | CDM Field | Type Conversion | Notes |
|-----------------|-----------|-----------------|-------|
| `Jigsaw` | `data_com_key` | string -> string | Direct mapping. |
| `DunsNumber` | `duns_number` | string -> string | Direct mapping. |
| `DandBCompanyId` | `dandb_company_id` | reference -> string | Direct mapping. Salesforce ID preserved as string. |

### Ownership and Assignment

| Salesforce Field | CDM Field | Type Conversion | Notes |
|-----------------|-----------|-----------------|-------|
| `OwnerId` | `owner_id` | reference -> string | Direct mapping. Salesforce User ID preserved as string. |
| `OperatingHoursId` | `operating_hours_id` | reference -> string | Direct mapping. |

### System / Audit Fields

| Salesforce Field | CDM Field | Type Conversion | Notes |
|-----------------|-----------|-----------------|-------|
| `CreatedDate` | `created_date` | datetime -> string | Format as ISO 8601 with timezone (e.g., `2024-01-15T10:30:00.000Z`). |
| `CreatedById` | `created_by_id` | reference -> string | Direct mapping. |
| `LastModifiedDate` | `last_modified_date` | datetime -> string | Format as ISO 8601 with timezone. |
| `LastModifiedById` | `last_modified_by_id` | reference -> string | Direct mapping. |
| `SystemModstamp` | `system_modstamp` | datetime -> string | Format as ISO 8601 with timezone. |
| `LastActivityDate` | `last_activity_date` | date -> string | Date-only format: `YYYY-MM-DD`. |
| `LastViewedDate` | `last_viewed_date` | datetime -> string | Format as ISO 8601. May be null. |
| `LastReferencedDate` | `last_referenced_date` | datetime -> string | Format as ISO 8601. May be null. |

---

## Salesforce Fields NOT Mapped

| Salesforce Field | Reason |
|-----------------|--------|
| `JigsawCompanyId` | Redundant. Derived from `Jigsaw` field which is already mapped to `data_com_key`. |

---

## Currency Handling

If multi-currency is enabled in the Salesforce org, the `CurrencyIsoCode` field will be present on the Account record. Map it to the CDM `annual_revenue_currency` field:

| Salesforce Field | CDM Field | Type Conversion | Notes |
|-----------------|-----------|-----------------|-------|
| `CurrencyIsoCode` | `annual_revenue_currency` | string -> string | ISO 4217 currency code. Only present in multi-currency orgs. |

If multi-currency is NOT enabled, set `annual_revenue_currency` to the organization's default currency code (typically `USD`).

---

## Null Handling

- Salesforce `null` values map to JSON `null` in the CDM output.
- For address nesting: if ALL address component fields are `null`, the entire address object should be set to `null` rather than creating an object with all-null properties.
- For address nesting: if at least one address component field has a value, create the address object with all properties (null or not).
- Boolean fields in Salesforce are never null; `IsDeleted` will always be `true` or `false`.

---

## Metadata Stripping

When converting from Salesforce API responses, strip the `attributes` metadata object that Salesforce includes:

Salesforce Response:
```json
{
  "attributes": {
    "type": "Account",
    "url": "/services/data/v59.0/sobjects/Account/001xx000003DGbYAAW"
  },
  "Id": "001xx000003DGbYAAW",
  "Name": "Acme Corporation"
}
```

CDM Output (attributes removed):
```json
{
  "id": "001xx000003DGbYAAW",
  "company_name": "Acme Corporation"
}
```

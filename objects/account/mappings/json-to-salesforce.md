# CDM to Salesforce Account - Mapping Guide

> Mapping reference for transforming Common Data Model (CDM) Account records to Salesforce Account object format.

---

## Overview

This guide describes how to convert an Account record from the platform-agnostic CDM (snake_case) format into the Salesforce Account object format for use with the Salesforce REST API. Key transformations include flattening nested address objects into individual fields and validating picklist values.

---

## Field Mappings

### Identity Fields

| CDM Field | Salesforce Field | Type Conversion | Notes |
|-----------|-----------------|-----------------|-------|
| `id` | `Id` | string -> id | Only include for update/upsert operations. Omit on create; Salesforce auto-generates the ID. |
| `company_name` | `Name` | string -> string | **Required.** Direct mapping. Truncate to 255 characters if needed. |

### Account Classification

| CDM Field | Salesforce Field | Type Conversion | Notes |
|-----------|-----------------|-----------------|-------|
| `account_type` | `Type` | string -> picklist | Must match valid picklist value. Standard values: Prospect, Customer - Direct, Customer - Channel, Channel Partner / Reseller, Installation Partner, Technology Partner, Other. |
| `industry` | `Industry` | string -> picklist | Must match valid picklist value. See field-reference.md for full list. |
| `rating` | `Rating` | string -> picklist | Must match: Hot, Warm, or Cold. |
| `ownership_type` | `Ownership` | string -> picklist | Must match: Public, Private, Subsidiary, or Other. |
| `account_source` | `AccountSource` | string -> picklist | Must match valid picklist value. Standard values: Web, Phone Inquiry, Partner Referral, Purchased List, Other. |
| `clean_status` | `CleanStatus` | string -> picklist | Must match valid picklist value. Requires Data.com Clean license. |

### Hierarchy and Location

| CDM Field | Salesforce Field | Type Conversion | Notes |
|-----------|-----------------|-----------------|-------|
| `parent_account_id` | `ParentId` | string -> reference | Must be a valid 18-character Salesforce Account ID. If CDM uses external IDs, resolve via SOQL lookup first. |
| `site` | `Site` | string -> string | Direct mapping. Truncate to 80 characters. |

### Billing Address (Object Flattening)

The CDM uses a nested `billing_address` object. Each property must be extracted and mapped to a separate Salesforce field.

| CDM Field | Salesforce Field | Type Conversion | Notes |
|-----------|-----------------|-----------------|-------|
| `billing_address.street` | `BillingStreet` | string -> textarea | Truncate to 255 characters. |
| `billing_address.city` | `BillingCity` | string -> string | Truncate to 40 characters. |
| `billing_address.state` | `BillingState` | string -> string | Use ISO 3166-2 codes if State/Country picklists enabled. Truncate to 80 characters. |
| `billing_address.postal_code` | `BillingPostalCode` | string -> string | Truncate to 20 characters. |
| `billing_address.country` | `BillingCountry` | string -> string | Use ISO 3166-1 codes if State/Country picklists enabled. Truncate to 80 characters. |
| `billing_address.latitude` | `BillingLatitude` | number -> double | Valid range: -90 to 90. |
| `billing_address.longitude` | `BillingLongitude` | number -> double | Valid range: -180 to 180. |

**Example - Flattening billing_address:**

CDM Input:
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

Salesforce Output:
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

### Shipping Address (Object Flattening)

Identical transformation pattern as billing address.

| CDM Field | Salesforce Field | Type Conversion | Notes |
|-----------|-----------------|-----------------|-------|
| `shipping_address.street` | `ShippingStreet` | string -> textarea | Truncate to 255 characters. |
| `shipping_address.city` | `ShippingCity` | string -> string | Truncate to 40 characters. |
| `shipping_address.state` | `ShippingState` | string -> string | Use ISO 3166-2 codes if State/Country picklists enabled. Truncate to 80 characters. |
| `shipping_address.postal_code` | `ShippingPostalCode` | string -> string | Truncate to 20 characters. |
| `shipping_address.country` | `ShippingCountry` | string -> string | Use ISO 3166-1 codes if State/Country picklists enabled. Truncate to 80 characters. |
| `shipping_address.latitude` | `ShippingLatitude` | number -> double | Valid range: -90 to 90. |
| `shipping_address.longitude` | `ShippingLongitude` | number -> double | Valid range: -180 to 180. |

### Contact Information

| CDM Field | Salesforce Field | Type Conversion | Notes |
|-----------|-----------------|-----------------|-------|
| `phone` | `Phone` | string -> phone | Direct mapping. No format enforced by Salesforce. Truncate to 40 characters. |
| `fax` | `Fax` | string -> phone | Direct mapping. Truncate to 40 characters. |
| `website_url` | `Website` | string (uri) -> url | Direct mapping. Should include protocol (https://). Truncate to 255 characters. |

### Business Information

| CDM Field | Salesforce Field | Type Conversion | Notes |
|-----------|-----------------|-----------------|-------|
| `account_number` | `AccountNumber` | string -> string | Direct mapping. Truncate to 40 characters. |
| `annual_revenue` | `AnnualRevenue` | number -> currency | Must be non-negative. Convert currency if `annual_revenue_currency` differs from org default. Precision 18, scale 0. |
| `employee_count` | `NumberOfEmployees` | integer -> int | Must be non-negative integer. |
| `ticker_symbol` | `TickerSymbol` | string -> string | Direct mapping. Truncate to 20 characters. |
| `description` | `Description` | string -> textarea | Direct mapping. Truncate to 32,000 characters. |

### Industry Classification (Extended)

| CDM Field | Salesforce Field | Type Conversion | Notes |
|-----------|-----------------|-----------------|-------|
| `sic_code` | `Sic` | string -> string | Direct mapping. Truncate to 20 characters. |
| `sic_description` | `SicDesc` | string -> string | Direct mapping. Truncate to 80 characters. |
| `naics_code` | `NaicsCode` | string -> string | Direct mapping. Truncate to 8 characters. |
| `naics_description` | `NaicsDesc` | string -> string | Direct mapping. Truncate to 120 characters. |
| `year_started` | `YearStarted` | string -> string | Four-digit year. |
| `tradestyle` | `Tradestyle` | string -> string | Direct mapping. Truncate to 255 characters. |

### Data Enrichment

| CDM Field | Salesforce Field | Type Conversion | Notes |
|-----------|-----------------|-----------------|-------|
| `data_com_key` | `Jigsaw` | string -> string | Direct mapping. Truncate to 20 characters. |
| `duns_number` | `DunsNumber` | string -> string | Must be exactly 9 numeric digits. |
| `dandb_company_id` | `DandBCompanyId` | string -> reference | Must resolve to valid DandBCompany record ID. |

### Ownership and Assignment

| CDM Field | Salesforce Field | Type Conversion | Notes |
|-----------|-----------------|-----------------|-------|
| `owner_id` | `OwnerId` | string -> reference | Must resolve to a valid, active Salesforce User ID. If omitted on create, defaults to the API user. |
| `operating_hours_id` | `OperatingHoursId` | string -> reference | Must resolve to valid OperatingHours record. Requires Field Service. |

---

## Fields NOT Mapped (CDM -> Salesforce)

These CDM fields have no writable Salesforce target (system-generated/read-only):

| CDM Field | Reason |
|-----------|--------|
| `is_deleted` | System-managed by Salesforce. Cannot be set via API. |
| `master_record_id` | System-managed. Set during merge operations only. |
| `photo_url` | System-generated. Cannot be set directly. |
| `created_date` | System-generated audit field. |
| `created_by_id` | System-generated audit field. |
| `last_modified_date` | System-generated audit field. |
| `last_modified_by_id` | System-generated audit field. |
| `system_modstamp` | System-generated audit field. |
| `last_activity_date` | System-calculated from related activities. |
| `last_viewed_date` | System-managed per-user tracking field. |
| `last_referenced_date` | System-managed per-user tracking field. |
| `annual_revenue_currency` | Map to CurrencyIsoCode field if multi-currency is enabled in the org. |

---

## Null Handling

- If a CDM field is `null`, the corresponding Salesforce field is set to `null` (clearing the existing value).
- If the `billing_address` or `shipping_address` object is `null`, all corresponding Salesforce address fields are set to `null`.
- If a CDM field is absent (not present in the payload), the corresponding Salesforce field is **not included** in the request body, leaving the existing value unchanged.
- For required fields (`company_name` / `Name`), null values must be rejected before sending to Salesforce.

# Salesforce to CDM Field Mapping - Contract

> Human-readable mapping reference from Salesforce Contract object fields to Common Data Model (CDM) JSON fields.

## Field Mapping Table

| Salesforce Field (PascalCase) | CDM Field (snake_case) | Type | Format | Notes |
|---|---|---|---|---|
| `Id` | `id` | string | - | Direct mapping. |
| `AccountId` | `account_id` | string | - | Direct mapping. |
| `ContractNumber` | `contract_number` | string | - | Auto-generated number. |
| `StatusCode` | `status` | string | - | Use StatusCode (not Status) to capture all states. |
| `StartDate` | `start_date` | date | YYYY-MM-DD | Null if not set. |
| `EndDate` | `end_date` | date | YYYY-MM-DD | Calculated field. Null if StartDate/ContractTerm not set. |
| `ContractTerm` | `contract_term_months` | integer | - | Value in months. Null if not set. |
| `BillingStreet` | `billing_address.street` | string | - | Nest into billing_address object. |
| `BillingCity` | `billing_address.city` | string | - | Nest into billing_address object. |
| `BillingState` | `billing_address.state` | string | - | Nest into billing_address object. |
| `BillingPostalCode` | `billing_address.postal_code` | string | - | Nest into billing_address object. |
| `BillingCountry` | `billing_address.country` | string | - | Nest into billing_address object. |
| `BillingLatitude` | `billing_address.latitude` | double | - | Nest into billing_address object. |
| `BillingLongitude` | `billing_address.longitude` | double | - | Nest into billing_address object. |
| `ShippingStreet` | `shipping_address.street` | string | - | Nest into shipping_address object. |
| `ShippingCity` | `shipping_address.city` | string | - | Nest into shipping_address object. |
| `ShippingState` | `shipping_address.state` | string | - | Nest into shipping_address object. |
| `ShippingPostalCode` | `shipping_address.postal_code` | string | - | Nest into shipping_address object. |
| `ShippingCountry` | `shipping_address.country` | string | - | Nest into shipping_address object. |
| `ShippingLatitude` | `shipping_address.latitude` | double | - | Nest into shipping_address object. |
| `ShippingLongitude` | `shipping_address.longitude` | double | - | Nest into shipping_address object. |
| `CompanySignedId` | `company_signer_id` | string | - | User ID. Null if not set. |
| `CompanySignedDate` | `company_signed_date` | date | YYYY-MM-DD | Null if not set. |
| `CustomerSignedId` | `customer_signer_id` | string | - | Contact ID. Null if not set. |
| `CustomerSignedTitle` | `customer_signer_title` | string | - | Null if not set. |
| `CustomerSignedDate` | `customer_signed_date` | date | YYYY-MM-DD | Null if not set. |
| `SpecialTerms` | `special_terms` | string | - | Null if not set. |
| `Description` | `description` | string | - | Null if not set. |
| `ActivatedById` | `activated_by_id` | string | - | User ID. Null until activated. |
| `ActivatedDate` | `activated_date` | datetime | ISO 8601 | Null until activated. |
| `OwnerExpirationNotice` | `owner_expiration_notice_days` | integer | - | Convert string to integer (e.g., `"30"` -> `30`). |
| `Pricebook2Id` | `price_book_id` | string | - | Null if not set. |
| `OwnerId` | `owner_id` | string | - | User ID. |
| `CreatedDate` | `created_at` | datetime | ISO 8601 | System timestamp. |
| `LastModifiedDate` | `updated_at` | datetime | ISO 8601 | System timestamp. |

## Transformation Notes

### Address Nesting
Salesforce returns flat address fields. The CDM groups these into nested objects. Assemble the address objects from individual fields:

```json
// Salesforce format (flat)
{
  "BillingStreet": "123 Main St",
  "BillingCity": "San Francisco",
  "BillingState": "CA",
  "BillingPostalCode": "94105",
  "BillingCountry": "United States",
  "BillingLatitude": 37.7749,
  "BillingLongitude": -122.4194
}

// CDM format (nested)
{
  "billing_address": {
    "street": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "postal_code": "94105",
    "country": "United States",
    "latitude": 37.7749,
    "longitude": -122.4194
  }
}
```

### Null Address Handling
If all address component fields are null in Salesforce, the CDM `billing_address` or `shipping_address` object should be set to `null` rather than an object with all null properties.

### StatusCode vs Status
When mapping from Salesforce to CDM, use `StatusCode` (not `Status`) as the source for the CDM `status` field. This ensures that `Terminated` and `Expired` states are captured, which are not available in the `Status` field.

### OwnerExpirationNotice Type Conversion
Salesforce stores this as a string picklist value (`"30"`), but the CDM uses an integer (`30`). Parse the string to an integer during mapping. If the value is null in Salesforce, map to `null` in CDM.

### Datetime Format
Salesforce returns datetimes in ISO 8601 format (`2025-01-15T14:30:00.000+0000`). Normalize to UTC with `Z` suffix for CDM (`2025-01-15T14:30:00.000Z`).

### Unmapped Salesforce Fields
The following Salesforce fields are intentionally not mapped to the CDM:
- `IsDeleted` -- internal system flag
- `LastApprovedDate` -- approval process metadata
- `SystemModstamp` -- internal system timestamp (use `LastModifiedDate` -> `updated_at` instead)
- `LastActivityDate` -- derived activity metadata
- `LastViewedDate` -- user-specific view tracking
- `LastReferencedDate` -- user-specific reference tracking
- `CreatedById` -- use `created_at` timestamp instead
- `LastModifiedById` -- use `updated_at` timestamp instead
- `Status` -- use `StatusCode` for the full set of status values

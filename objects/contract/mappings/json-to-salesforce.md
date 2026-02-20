# CDM to Salesforce Field Mapping - Contract

> Human-readable mapping reference from Common Data Model (CDM) JSON fields to Salesforce Contract object fields.

## Field Mapping Table

| CDM Field (snake_case) | Salesforce Field (PascalCase) | Type | Format | Writeable | Notes |
|---|---|---|---|---|---|
| `id` | `Id` | string | - | No | Used for update/upsert operations only. |
| `account_id` | `AccountId` | reference | - | Create only | Required. Cannot be changed after creation. |
| `contract_number` | `ContractNumber` | string | - | No | Auto-generated. Do not include in payloads. |
| `status` | `Status` | picklist | - | Yes | Only Draft, InApproval, Activated are valid for writes. |
| `start_date` | `StartDate` | date | YYYY-MM-DD | Yes | ISO 8601 date. |
| `end_date` | `EndDate` | date | YYYY-MM-DD | No | Calculated. Do not include in payloads. |
| `contract_term_months` | `ContractTerm` | integer | - | Yes | Positive integer representing months. |
| `billing_address.street` | `BillingStreet` | string | - | Yes | Max 255 chars. Flatten nested object for SF. |
| `billing_address.city` | `BillingCity` | string | - | Yes | Max 40 chars. |
| `billing_address.state` | `BillingState` | string | - | Yes | Max 80 chars. |
| `billing_address.postal_code` | `BillingPostalCode` | string | - | Yes | Max 20 chars. |
| `billing_address.country` | `BillingCountry` | string | - | Yes | Max 80 chars. |
| `billing_address.latitude` | `BillingLatitude` | double | - | Yes | Range: -90 to 90. |
| `billing_address.longitude` | `BillingLongitude` | double | - | Yes | Range: -180 to 180. |
| `shipping_address.street` | `ShippingStreet` | string | - | Yes | Max 255 chars. Flatten nested object for SF. |
| `shipping_address.city` | `ShippingCity` | string | - | Yes | Max 40 chars. |
| `shipping_address.state` | `ShippingState` | string | - | Yes | Max 80 chars. |
| `shipping_address.postal_code` | `ShippingPostalCode` | string | - | Yes | Max 20 chars. |
| `shipping_address.country` | `ShippingCountry` | string | - | Yes | Max 80 chars. |
| `shipping_address.latitude` | `ShippingLatitude` | double | - | Yes | Range: -90 to 90. |
| `shipping_address.longitude` | `ShippingLongitude` | double | - | Yes | Range: -180 to 180. |
| `company_signer_id` | `CompanySignedId` | reference | - | Yes | References User object. |
| `company_signed_date` | `CompanySignedDate` | date | YYYY-MM-DD | Yes | Should not be a future date. |
| `customer_signer_id` | `CustomerSignedId` | reference | - | Yes | References Contact object. |
| `customer_signer_title` | `CustomerSignedTitle` | string | - | Yes | Max 40 chars. |
| `customer_signed_date` | `CustomerSignedDate` | date | YYYY-MM-DD | Yes | Should not be a future date. |
| `special_terms` | `SpecialTerms` | string | - | Yes | Max 4000 chars. |
| `description` | `Description` | string | - | Yes | Max 32000 chars. |
| `activated_by_id` | `ActivatedById` | reference | - | No | System-set on activation. |
| `activated_date` | `ActivatedDate` | datetime | ISO 8601 | No | System-set on activation. |
| `owner_expiration_notice_days` | `OwnerExpirationNotice` | picklist | - | Yes | Convert integer to string (e.g., `30` -> `"30"`). |
| `price_book_id` | `Pricebook2Id` | reference | - | Yes | References Pricebook2 object. |
| `owner_id` | `OwnerId` | reference | - | Yes | References User object. Defaults to current user. |
| `created_at` | `CreatedDate` | datetime | ISO 8601 | No | System-generated. Do not include in payloads. |
| `updated_at` | `LastModifiedDate` | datetime | ISO 8601 | No | System-generated. Do not include in payloads. |

## Transformation Notes

### Address Flattening
The CDM uses nested address objects (`billing_address`, `shipping_address`), while Salesforce uses flat field names. When mapping CDM to Salesforce, flatten the nested properties:

```json
// CDM format (nested)
{
  "billing_address": {
    "street": "123 Main St",
    "city": "San Francisco",
    "state": "CA"
  }
}

// Salesforce format (flat)
{
  "BillingStreet": "123 Main St",
  "BillingCity": "San Francisco",
  "BillingState": "CA"
}
```

### OwnerExpirationNotice Type Conversion
The CDM stores this as an integer (`30`), but Salesforce expects a string picklist value (`"30"`). Ensure type conversion during mapping.

### Status Filtering
The CDM `status` field may contain `Terminated` or `Expired` values (sourced from `StatusCode`). These values are not valid for the Salesforce `Status` field. Filter out or handle these appropriately when writing to Salesforce.

### Read-Only Field Exclusion
When constructing Salesforce create/update payloads, exclude the following read-only CDM fields:
- `id` (on create only)
- `contract_number`
- `end_date`
- `activated_by_id`
- `activated_date`
- `created_at`
- `updated_at`

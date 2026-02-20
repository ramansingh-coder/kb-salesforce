# CDM JSON to Salesforce Order Mapping

This document describes how to map fields from the Common Data Model (CDM) Order JSON schema to the Salesforce Order object when creating or updating records via the Salesforce API.

---

## Field Mapping Table

| CDM Field (snake_case) | Salesforce Field (PascalCase) | Type | Direction | Notes |
|---|---|---|---|---|
| `id` | `Id` | string | Update only | Use for updates/upserts. Not settable on create. |
| `order_number` | `OrderNumber` | string | Read-only | Auto-generated. Do not send in payloads. |
| `order_name` | `Name` | string | Create/Update | Optional. Max 255 characters. |
| `account_id` | `AccountId` | reference | Create/Update | **Required on create.** Must reference a valid Account. |
| `contract_id` | `ContractId` | reference | Create/Update | Must share the same Account as the Order. |
| `opportunity_id` | `OpportunityId` | reference | Create/Update | Optional lookup. |
| `price_book_id` | `Pricebook2Id` | reference | Create/Update | **Required on create.** Must be active. |
| `original_order_id` | `OriginalOrderId` | reference | Create/Update | Required when `is_reduction_order` is true. |
| `effective_date` | `EffectiveDate` | date | Create/Update | **Required on create.** Format: YYYY-MM-DD. |
| `end_date` | `EndDate` | date | Create/Update | Must be >= EffectiveDate. |
| `status` | `Status` | picklist | Create/Update | **Required on create.** Defaults to `Draft`. |
| `status_code` | `StatusCode` | picklist | Read-only | System-managed. Do not send. |
| `order_type` | `Type` | picklist | Create/Update | Values: New, Renewal, Amendment. |
| `description` | `Description` | textarea | Create/Update | Max 32,000 characters. |
| `is_reduction_order` | `IsReductionOrder` | boolean | Create only | Immutable after creation. Defaults to false. |
| `billing_address.street` | `BillingStreet` | textarea | Create/Update | Max 255 characters. |
| `billing_address.city` | `BillingCity` | string | Create/Update | Max 40 characters. |
| `billing_address.state` | `BillingState` | string | Create/Update | Max 80 characters. |
| `billing_address.postal_code` | `BillingPostalCode` | string | Create/Update | Max 20 characters. |
| `billing_address.country` | `BillingCountry` | string | Create/Update | Max 80 characters. |
| `billing_address.latitude` | `BillingLatitude` | double | Create/Update | Range: -90 to 90. |
| `billing_address.longitude` | `BillingLongitude` | double | Create/Update | Range: -180 to 180. |
| `shipping_address.street` | `ShippingStreet` | textarea | Create/Update | Max 255 characters. |
| `shipping_address.city` | `ShippingCity` | string | Create/Update | Max 40 characters. |
| `shipping_address.state` | `ShippingState` | string | Create/Update | Max 80 characters. |
| `shipping_address.postal_code` | `ShippingPostalCode` | string | Create/Update | Max 20 characters. |
| `shipping_address.country` | `ShippingCountry` | string | Create/Update | Max 80 characters. |
| `shipping_address.latitude` | `ShippingLatitude` | double | Create/Update | Range: -90 to 90. |
| `shipping_address.longitude` | `ShippingLongitude` | double | Create/Update | Range: -180 to 180. |
| `bill_to_contact_id` | `BillToContactId` | reference | Create/Update | Must reference a valid Contact. |
| `ship_to_contact_id` | `ShipToContactId` | reference | Create/Update | Must reference a valid Contact. |
| `po_number` | `PoNumber` | string | Create/Update | Max 80 characters. |
| `po_date` | `PoDate` | date | Create/Update | Format: YYYY-MM-DD. |
| `order_reference_number` | `OrderReferenceNumber` | string | Create/Update | Max 80 characters. |
| `customer_authorized_by_id` | `CustomerAuthorizedById` | reference | Create/Update | Must reference a valid Contact. |
| `customer_authorized_date` | `CustomerAuthorizedDate` | date | Create/Update | Format: YYYY-MM-DD. |
| `company_authorized_by_id` | `CompanyAuthorizedById` | reference | Create/Update | Must reference a valid, active User. |
| `company_authorized_date` | `CompanyAuthorizedDate` | date | Create/Update | Format: YYYY-MM-DD. |
| `activated_date` | `ActivatedDate` | datetime | Read-only | System-set on activation. |
| `activated_by_id` | `ActivatedById` | reference | Read-only | System-set on activation. |
| `total_amount` | `TotalAmount` | currency | Read-only | Computed from OrderItems. |
| `owner_id` | `OwnerId` | reference | Create/Update | Defaults to creating user. |
| `created_at` | `CreatedDate` | datetime | Read-only | System-set. |
| `updated_at` | `LastModifiedDate` | datetime | Read-only | System-set. |

---

## Transformation Rules

### Address Flattening

The CDM uses nested address objects (`billing_address`, `shipping_address`) that must be flattened to individual Salesforce fields.

**CDM Input:**
```json
{
  "billing_address": {
    "street": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "postal_code": "94105",
    "country": "US"
  }
}
```

**Salesforce Output:**
```json
{
  "BillingStreet": "123 Main St",
  "BillingCity": "San Francisco",
  "BillingState": "CA",
  "BillingPostalCode": "94105",
  "BillingCountry": "US"
}
```

If `billing_address` is null or not provided, do not include any `Billing*` fields in the Salesforce payload (to avoid overwriting inherited values from the Account).

### Date Formatting

- CDM date fields (`effective_date`, `end_date`, `po_date`, etc.) use ISO 8601 date format (`YYYY-MM-DD`), which maps directly to Salesforce date fields with no conversion needed.
- CDM datetime fields (`created_at`, `updated_at`, `activated_date`) use full ISO 8601 datetime format (`YYYY-MM-DDTHH:mm:ss.sssZ`).

### Null Handling

- Send `null` explicitly to clear a field value in Salesforce.
- Omit fields from the payload to leave them unchanged during updates.
- Do not send empty strings for reference fields; use `null` instead.

---

## Create Payload Example

Minimum required fields for creating a new Order:

```json
{
  "AccountId": "001Hn00001XyZAbCD",
  "Pricebook2Id": "01s5e000001AbCdEF",
  "EffectiveDate": "2026-03-01",
  "Status": "Draft"
}
```

Full create payload with optional fields:

```json
{
  "AccountId": "001Hn00001XyZAbCD",
  "ContractId": "800Hn00000AbCdEFG",
  "OpportunityId": "006Hn00001ABcDEFG",
  "Pricebook2Id": "01s5e000001AbCdEF",
  "EffectiveDate": "2026-03-01",
  "EndDate": "2027-02-28",
  "Status": "Draft",
  "Type": "New",
  "Name": "Acme Corp - Annual License",
  "Description": "Annual enterprise license for 500 seats",
  "PoNumber": "PO-2026-00456",
  "PoDate": "2026-02-15",
  "OrderReferenceNumber": "REF-2026-00789",
  "BillingStreet": "123 Main St",
  "BillingCity": "San Francisco",
  "BillingState": "CA",
  "BillingPostalCode": "94105",
  "BillingCountry": "US",
  "ShippingStreet": "456 Oak Ave",
  "ShippingCity": "San Francisco",
  "ShippingState": "CA",
  "ShippingPostalCode": "94107",
  "ShippingCountry": "US",
  "BillToContactId": "003Hn00000AbCdEFG",
  "ShipToContactId": "003Hn00000XyZAbCD",
  "CustomerAuthorizedById": "003Hn00000QrStUVW",
  "CustomerAuthorizedDate": "2026-02-18",
  "CompanyAuthorizedById": "005Hn00000AbCdEFG",
  "CompanyAuthorizedDate": "2026-02-19",
  "OwnerId": "005Hn00000AbCdEFG"
}
```

---

## Activation Payload

To activate a Draft Order (must have at least one OrderItem):

```json
{
  "Status": "Activated"
}
```

**Important:** After activation, most fields become read-only. Plan to set all required field values before activating.

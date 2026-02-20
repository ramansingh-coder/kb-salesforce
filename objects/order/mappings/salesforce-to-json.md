# Salesforce Order to CDM JSON Mapping

This document describes how to map fields from the Salesforce Order object to the Common Data Model (CDM) Order JSON schema when reading records from Salesforce.

---

## Field Mapping Table

| Salesforce Field (PascalCase) | CDM Field (snake_case) | Type | Notes |
|---|---|---|---|
| `Id` | `id` | string | Always present. 18-character Salesforce ID. |
| `OrderNumber` | `order_number` | string | Always present. Auto-generated. |
| `Name` | `order_name` | string/null | Null if not set. |
| `AccountId` | `account_id` | string | Always present. Required field. |
| `ContractId` | `contract_id` | string/null | Null if not associated with a Contract. |
| `OpportunityId` | `opportunity_id` | string/null | Null if not associated with an Opportunity. |
| `Pricebook2Id` | `price_book_id` | string | Always present. Required field. |
| `OriginalOrderId` | `original_order_id` | string/null | Null for standard orders. |
| `EffectiveDate` | `effective_date` | date | Always present. Format: YYYY-MM-DD. |
| `EndDate` | `end_date` | date/null | Null if open-ended. |
| `Status` | `status` | string | Always present. |
| `StatusCode` | `status_code` | string | Always present. System category. |
| `Type` | `order_type` | string/null | Null if not set. |
| `Description` | `description` | string/null | Null if not set. |
| `IsReductionOrder` | `is_reduction_order` | boolean | Always present. |
| `BillingStreet` | `billing_address.street` | string/null | Compose into nested object. |
| `BillingCity` | `billing_address.city` | string/null | Compose into nested object. |
| `BillingState` | `billing_address.state` | string/null | Compose into nested object. |
| `BillingPostalCode` | `billing_address.postal_code` | string/null | Compose into nested object. |
| `BillingCountry` | `billing_address.country` | string/null | Compose into nested object. |
| `BillingLatitude` | `billing_address.latitude` | number/null | Compose into nested object. |
| `BillingLongitude` | `billing_address.longitude` | number/null | Compose into nested object. |
| `ShippingStreet` | `shipping_address.street` | string/null | Compose into nested object. |
| `ShippingCity` | `shipping_address.city` | string/null | Compose into nested object. |
| `ShippingState` | `shipping_address.state` | string/null | Compose into nested object. |
| `ShippingPostalCode` | `shipping_address.postal_code` | string/null | Compose into nested object. |
| `ShippingCountry` | `shipping_address.country` | string/null | Compose into nested object. |
| `ShippingLatitude` | `shipping_address.latitude` | number/null | Compose into nested object. |
| `ShippingLongitude` | `shipping_address.longitude` | number/null | Compose into nested object. |
| `BillToContactId` | `bill_to_contact_id` | string/null | Null if not set. |
| `ShipToContactId` | `ship_to_contact_id` | string/null | Null if not set. |
| `PoNumber` | `po_number` | string/null | Null if not set. |
| `PoDate` | `po_date` | date/null | Null if not set. |
| `OrderReferenceNumber` | `order_reference_number` | string/null | Null if not set. |
| `CustomerAuthorizedById` | `customer_authorized_by_id` | string/null | Null if not set. |
| `CustomerAuthorizedDate` | `customer_authorized_date` | date/null | Null if not set. |
| `CompanyAuthorizedById` | `company_authorized_by_id` | string/null | Null if not set. |
| `CompanyAuthorizedDate` | `company_authorized_date` | date/null | Null if not set. |
| `ActivatedDate` | `activated_date` | datetime/null | Null if not activated. ISO 8601. |
| `ActivatedById` | `activated_by_id` | string/null | Null if not activated. |
| `TotalAmount` | `total_amount` | number/null | Null if no OrderItems. |
| `OwnerId` | `owner_id` | string | Always present. |
| `CreatedDate` | `created_at` | datetime | Always present. ISO 8601. |
| `LastModifiedDate` | `updated_at` | datetime | Always present. ISO 8601. |

---

## Unmapped Salesforce Fields

The following Salesforce fields are not mapped to the CDM schema. They are available via the Salesforce API but excluded from the canonical representation:

| Salesforce Field | Reason for Exclusion |
|---|---|
| `CreatedById` | Audit/system field. Available in Salesforce if needed for reporting. |
| `LastModifiedById` | Audit/system field. Available in Salesforce if needed for reporting. |
| `SystemModstamp` | Internal replication timestamp. Not relevant for data interchange. |
| `IsDeleted` | Recycle Bin indicator. Should be filtered at the SOQL query level. |
| `LastViewedDate` | User-specific view tracking. Not relevant for data interchange. |
| `LastReferencedDate` | User-specific reference tracking. Not relevant for data interchange. |

---

## Transformation Rules

### Address Composition

Salesforce stores address components as flat fields. The CDM groups them into nested objects. Compose the address objects during transformation.

**Salesforce Input:**
```json
{
  "BillingStreet": "123 Main St",
  "BillingCity": "San Francisco",
  "BillingState": "CA",
  "BillingPostalCode": "94105",
  "BillingCountry": "US",
  "BillingLatitude": 37.7749,
  "BillingLongitude": -122.4194
}
```

**CDM Output:**
```json
{
  "billing_address": {
    "street": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "postal_code": "94105",
    "country": "US",
    "latitude": 37.7749,
    "longitude": -122.4194
  }
}
```

**Null address handling:** If ALL billing address fields are null in Salesforce, set `billing_address` to `null` in the CDM output (not an object with all null properties). The same rule applies to `shipping_address`.

### Date and Datetime Handling

- **Date fields** (`EffectiveDate`, `EndDate`, `PoDate`, `CustomerAuthorizedDate`, `CompanyAuthorizedDate`): Salesforce returns `YYYY-MM-DD` format. Map directly with no conversion.
- **Datetime fields** (`ActivatedDate`, `CreatedDate`, `LastModifiedDate`): Salesforce returns ISO 8601 format (`YYYY-MM-DDTHH:mm:ss.000+0000`). Normalize to UTC with `Z` suffix (`YYYY-MM-DDTHH:mm:ss.sssZ`) for consistency.

### Boolean Fields

- `IsReductionOrder`: Salesforce returns `true`/`false`. Map directly to CDM boolean `is_reduction_order`.

### Currency Fields

- `TotalAmount`: Salesforce returns a numeric value. Map directly. Note that Salesforce may return `null` if the Order has no associated OrderItems.

---

## SOQL Query for Full CDM Mapping

Use this SOQL query to retrieve all fields needed for the CDM transformation:

```sql
SELECT
  Id, OrderNumber, Name, AccountId, ContractId, OpportunityId,
  Pricebook2Id, OriginalOrderId, EffectiveDate, EndDate,
  Status, StatusCode, Type, Description, IsReductionOrder,
  BillingStreet, BillingCity, BillingState, BillingPostalCode,
  BillingCountry, BillingLatitude, BillingLongitude,
  ShippingStreet, ShippingCity, ShippingState, ShippingPostalCode,
  ShippingCountry, ShippingLatitude, ShippingLongitude,
  BillToContactId, ShipToContactId,
  PoNumber, PoDate, OrderReferenceNumber,
  CustomerAuthorizedById, CustomerAuthorizedDate,
  CompanyAuthorizedById, CompanyAuthorizedDate,
  ActivatedDate, ActivatedById, TotalAmount,
  OwnerId, CreatedDate, LastModifiedDate
FROM Order
WHERE IsDeleted = false
```

---

## Example: Full Salesforce-to-CDM Transformation

**Salesforce Record:**
```json
{
  "Id": "801Hn00000AbCdEFG",
  "OrderNumber": "00000123",
  "Name": "Acme Corp - Annual License",
  "AccountId": "001Hn00001XyZAbCD",
  "ContractId": "800Hn00000AbCdEFG",
  "OpportunityId": "006Hn00001ABcDEFG",
  "Pricebook2Id": "01s5e000001AbCdEF",
  "OriginalOrderId": null,
  "EffectiveDate": "2026-03-01",
  "EndDate": "2027-02-28",
  "Status": "Activated",
  "StatusCode": "Activated",
  "Type": "New",
  "Description": "Annual enterprise license for 500 seats",
  "IsReductionOrder": false,
  "BillingStreet": "123 Main St",
  "BillingCity": "San Francisco",
  "BillingState": "CA",
  "BillingPostalCode": "94105",
  "BillingCountry": "US",
  "BillingLatitude": 37.7749,
  "BillingLongitude": -122.4194,
  "ShippingStreet": "456 Oak Ave",
  "ShippingCity": "San Francisco",
  "ShippingState": "CA",
  "ShippingPostalCode": "94107",
  "ShippingCountry": "US",
  "ShippingLatitude": null,
  "ShippingLongitude": null,
  "BillToContactId": "003Hn00000AbCdEFG",
  "ShipToContactId": "003Hn00000XyZAbCD",
  "PoNumber": "PO-2026-00456",
  "PoDate": "2026-02-15",
  "OrderReferenceNumber": "REF-2026-00789",
  "CustomerAuthorizedById": "003Hn00000QrStUVW",
  "CustomerAuthorizedDate": "2026-02-18",
  "CompanyAuthorizedById": "005Hn00000AbCdEFG",
  "CompanyAuthorizedDate": "2026-02-19",
  "ActivatedDate": "2026-03-01T10:00:00.000+0000",
  "ActivatedById": "005Hn00000AbCdEFG",
  "TotalAmount": 75000.00,
  "OwnerId": "005Hn00000AbCdEFG",
  "CreatedDate": "2026-02-15T09:30:00.000+0000",
  "LastModifiedDate": "2026-03-01T10:00:00.000+0000"
}
```

**CDM Output:**
```json
{
  "id": "801Hn00000AbCdEFG",
  "order_number": "00000123",
  "order_name": "Acme Corp - Annual License",
  "account_id": "001Hn00001XyZAbCD",
  "contract_id": "800Hn00000AbCdEFG",
  "opportunity_id": "006Hn00001ABcDEFG",
  "price_book_id": "01s5e000001AbCdEF",
  "original_order_id": null,
  "effective_date": "2026-03-01",
  "end_date": "2027-02-28",
  "status": "Activated",
  "status_code": "Activated",
  "order_type": "New",
  "description": "Annual enterprise license for 500 seats",
  "is_reduction_order": false,
  "billing_address": {
    "street": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "postal_code": "94105",
    "country": "US",
    "latitude": 37.7749,
    "longitude": -122.4194
  },
  "shipping_address": {
    "street": "456 Oak Ave",
    "city": "San Francisco",
    "state": "CA",
    "postal_code": "94107",
    "country": "US",
    "latitude": null,
    "longitude": null
  },
  "bill_to_contact_id": "003Hn00000AbCdEFG",
  "ship_to_contact_id": "003Hn00000XyZAbCD",
  "po_number": "PO-2026-00456",
  "po_date": "2026-02-15",
  "order_reference_number": "REF-2026-00789",
  "customer_authorized_by_id": "003Hn00000QrStUVW",
  "customer_authorized_date": "2026-02-18",
  "company_authorized_by_id": "005Hn00000AbCdEFG",
  "company_authorized_date": "2026-02-19",
  "activated_date": "2026-03-01T10:00:00.000Z",
  "activated_by_id": "005Hn00000AbCdEFG",
  "total_amount": 75000.00,
  "owner_id": "005Hn00000AbCdEFG",
  "created_at": "2026-02-15T09:30:00.000Z",
  "updated_at": "2026-03-01T10:00:00.000Z"
}
```

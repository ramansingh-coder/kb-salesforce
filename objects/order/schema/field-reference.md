# Order Field Reference

Complete field reference for the Salesforce Order object (API Name: `Order`, Key Prefix: `801`).

---

## Identity Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Id` | Order ID | id | 18 | Yes | No | No | Unique 18-character Salesforce identifier with key prefix `801`. |
| `OrderNumber` | Order Number | string | 30 | No | No | No | Auto-generated unique number. System-managed, read-only. |
| `Name` | Order Name | string | 255 | No | Yes | Yes | Optional human-readable name for the Order. |

---

## Relationship Fields

| Field API Name | Label | Type | References | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `AccountId` | Account ID | reference | Account | Yes | Yes | Yes | Required lookup to the associated Account. Provides default address values. |
| `ContractId` | Contract ID | reference | Contract | No | Yes | Yes | Optional lookup to the associated Contract. Must share the same Account. |
| `OpportunityId` | Opportunity ID | reference | Opportunity | No | Yes | Yes | Optional lookup to the Opportunity that generated this Order. |
| `Pricebook2Id` | Price Book ID | reference | Pricebook2 | Yes | Yes | Yes | Required lookup to the Price Book. All OrderItems must use PricebookEntries from this Price Book. |
| `OriginalOrderId` | Original Order ID | reference | Order | No | Yes | Yes | Lookup to the original Order for reduction orders. Required when `IsReductionOrder` is true. |
| `OwnerId` | Owner ID | reference | User | Yes | Yes | Yes | Owner of the Order record. Defaults to the creating user. |
| `CustomerAuthorizedById` | Customer Authorized By ID | reference | Contact | No | Yes | Yes | Contact who authorized the Order on the customer's behalf. |
| `CompanyAuthorizedById` | Company Authorized By ID | reference | User | No | Yes | Yes | User who authorized the Order on the company's behalf. |
| `BillToContactId` | Bill To Contact ID | reference | Contact | No | Yes | Yes | Contact designated as the billing contact. |
| `ShipToContactId` | Ship To Contact ID | reference | Contact | No | Yes | Yes | Contact designated as the shipping contact. |
| `ActivatedById` | Activated By ID | reference | User | No | No | No | User who activated the Order. System-set, read-only. |

---

## Status Fields

| Field API Name | Label | Type | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|
| `Status` | Status | picklist | Yes | Yes | Yes | Current status of the Order. Defaults to `Draft`. |
| `StatusCode` | Status Category | picklist | No | No | No | Read-only system status category. Mirrors Status. |

### Status Picklist Values

| Value | Label | Default | Description |
|---|---|---|---|
| `Draft` | Draft | Yes | Initial status. Order is editable and has not been activated. |
| `Activated` | Activated | No | Order has been activated. Most fields become read-only. |

**Status Transitions:**
- `Draft` --> `Activated`: Valid. Requires at least one OrderItem. Sets ActivatedDate and ActivatedById.
- `Activated` --> `Draft`: **Not allowed.** Once activated, an Order cannot return to Draft.

### StatusCode Picklist Values

| Value | Label | Description |
|---|---|---|
| `Draft` | Draft | Maps to Draft status category. |
| `Activated` | Activated | Maps to Activated status category. |

Note: Custom status values defined by administrators are mapped to one of these standard StatusCode categories.

---

## Order Type

| Field API Name | Label | Type | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|
| `Type` | Order Type | picklist | No | Yes | Yes | Classification of the Order. |

### Type Picklist Values

| Value | Label | Description |
|---|---|---|
| `New` | New | A new order for products or services not previously ordered. |
| `Renewal` | Renewal | A renewal of an existing order or subscription. |
| `Amendment` | Amendment | A modification to an existing order, such as adding or removing products. |

Note: These are standard default values. Administrators can customize the picklist to add, remove, or rename values.

---

## Date Fields

| Field API Name | Label | Type | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|
| `EffectiveDate` | Order Start Date | date | Yes | Yes | Yes | Date when the Order becomes effective (YYYY-MM-DD). |
| `EndDate` | Order End Date | date | No | Yes | Yes | Date when the Order ends (YYYY-MM-DD). Must be >= EffectiveDate. |
| `CustomerAuthorizedDate` | Customer Authorized Date | date | No | Yes | Yes | Date when the customer authorized the Order. |
| `CompanyAuthorizedDate` | Company Authorized Date | date | No | Yes | Yes | Date when the company authorized the Order. |
| `PoDate` | PO Date | date | No | Yes | Yes | Date of the customer's purchase order. |
| `ActivatedDate` | Activated Date | datetime | No | No | No | Timestamp when the Order was activated. System-set, read-only. |

---

## Financial Fields

| Field API Name | Label | Type | Precision | Scale | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|---|
| `TotalAmount` | Order Amount | currency | 18 | 2 | No | No | No | Read-only. Sum of all OrderItem totals (Quantity * UnitPrice). Null if no OrderItems. |

---

## Reference Number Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `PoNumber` | PO Number | string | 80 | No | Yes | Yes | Customer's purchase order number. |
| `OrderReferenceNumber` | Order Reference Number | string | 80 | No | Yes | Yes | External reference number for the Order. |

---

## Reduction Order Fields

| Field API Name | Label | Type | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|
| `IsReductionOrder` | Reduction Order | boolean | No | Yes | No | Whether this is a reduction order. Set at creation, cannot be changed. |
| `OriginalOrderId` | Original Order ID | reference | No | Yes | Yes | The original activated Order being reduced. Required when IsReductionOrder is true. |

---

## Billing Address Fields

| Field API Name | Label | Type | Length | Description |
|---|---|---|---|---|
| `BillingStreet` | Billing Street | textarea | 255 | Street address. May inherit from Account on creation. |
| `BillingCity` | Billing City | string | 40 | City name. |
| `BillingState` | Billing State/Province | string | 80 | State or province. Uses ISO codes when State/Country picklists are enabled. |
| `BillingPostalCode` | Billing Zip/Postal Code | string | 20 | Postal or ZIP code. |
| `BillingCountry` | Billing Country | string | 80 | Country. Uses ISO 3166 codes when State/Country picklists are enabled. |
| `BillingLatitude` | Billing Latitude | double | - | Latitude coordinate (-90 to 90). Precision: 18, Scale: 15. |
| `BillingLongitude` | Billing Longitude | double | - | Longitude coordinate (-180 to 180). Precision: 18, Scale: 15. |

All billing address fields are optional, createable, and updateable. They may be inherited from the associated Account's billing address when the Order is created.

---

## Shipping Address Fields

| Field API Name | Label | Type | Length | Description |
|---|---|---|---|---|
| `ShippingStreet` | Shipping Street | textarea | 255 | Street address. May inherit from Account on creation. |
| `ShippingCity` | Shipping City | string | 40 | City name. |
| `ShippingState` | Shipping State/Province | string | 80 | State or province. Uses ISO codes when State/Country picklists are enabled. |
| `ShippingPostalCode` | Shipping Zip/Postal Code | string | 20 | Postal or ZIP code. |
| `ShippingCountry` | Shipping Country | string | 80 | Country. Uses ISO 3166 codes when State/Country picklists are enabled. |
| `ShippingLatitude` | Shipping Latitude | double | - | Latitude coordinate (-90 to 90). Precision: 18, Scale: 15. |
| `ShippingLongitude` | Shipping Longitude | double | - | Longitude coordinate (-180 to 180). Precision: 18, Scale: 15. |

All shipping address fields are optional, createable, and updateable. They may be inherited from the associated Account's shipping address when the Order is created.

---

## Description Field

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Description` | Description | textarea | 32000 | No | Yes | Yes | Free-text description of the Order. |

---

## System / Audit Fields

| Field API Name | Label | Type | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|
| `CreatedDate` | Created Date | datetime | No | No | No | Timestamp when the record was created. ISO 8601. |
| `CreatedById` | Created By ID | reference (User) | No | No | No | User who created the record. |
| `LastModifiedDate` | Last Modified Date | datetime | No | No | No | Timestamp of last user modification. ISO 8601. |
| `LastModifiedById` | Last Modified By ID | reference (User) | No | No | No | User who last modified the record. |
| `SystemModstamp` | System Modstamp | datetime | No | No | No | Timestamp of last modification including system processes. |
| `IsDeleted` | Deleted | boolean | No | No | No | Whether the record is in the Recycle Bin. Default: false. |
| `LastViewedDate` | Last Viewed Date | datetime | No | No | No | When the current user last viewed this record. Nullable. |
| `LastReferencedDate` | Last Referenced Date | datetime | No | No | No | When the current user last referenced this record. Nullable. |

---

## Related Objects

| Relationship | Object | Description |
|---|---|---|
| Child | `OrderItem` | Line items on the Order. Each OrderItem references a PricebookEntry. |
| Parent | `Account` | The customer account associated with the Order. |
| Parent | `Contract` | The contract governing the Order terms (optional). |
| Parent | `Opportunity` | The sales opportunity that generated the Order (optional). |
| Parent | `Pricebook2` | The price book defining available products and prices. |
| Parent | `Order` (via OriginalOrderId) | The original order being reduced (for reduction orders). |

---

## Notes

- **OrderNumber** is auto-generated and cannot be set via the API.
- **TotalAmount** is computed from OrderItems and is always read-only.
- **ActivatedDate** and **ActivatedById** are set automatically when Status changes to Activated.
- **IsReductionOrder** can only be set at creation time and is immutable thereafter.
- Billing and shipping addresses may default from the associated Account when the Order is first created.
- Once an Order is Activated, most fields become read-only. Only limited fields like Description and owner assignment can be modified.
- The Order must have at least one OrderItem before it can be activated.

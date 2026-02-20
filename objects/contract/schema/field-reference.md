# Salesforce Contract Object - Field Reference

> Complete reference for all standard fields on the Salesforce Contract object (API Name: `Contract`, Key Prefix: `800`).

---

## Identity Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Id` | Contract ID | id | 18 | Yes | No | No | Unique 18-character Salesforce identifier with key prefix `800`. |
| `ContractNumber` | Contract Number | string | 10 | No | No | No | Auto-generated unique contract number. Read-only. Format determined by org auto-number settings. |
| `IsDeleted` | Deleted | boolean | - | No | No | No | Indicates whether the record has been moved to the Recycle Bin (`true`) or not (`false`). |

---

## Account Relationship

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `AccountId` | Account ID | reference | 18 | Yes | Yes | No | Required lookup to the Account associated with this Contract. References the `Account` object. Cannot be changed after creation. |

---

## Dates and Term

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `StartDate` | Contract Start Date | date | - | No | Yes | Yes | Start date of the contract. Used with `ContractTerm` to calculate `EndDate`. |
| `EndDate` | Contract End Date | date | - | No | No | No | Auto-calculated end date. Derived from `StartDate` + `ContractTerm` (months). Read-only. |
| `ContractTerm` | Contract Term (months) | int | - | No | Yes | Yes | Duration of the contract in months. Must be a positive integer. Used with `StartDate` to calculate `EndDate`. |
| `ActivatedDate` | Activated Date | datetime | - | No | No | No | Timestamp when the contract was activated. System-set when Status changes to Activated. Read-only. |
| `LastApprovedDate` | Last Approved Date | datetime | - | No | No | No | Timestamp when the contract was last approved via an approval process. Read-only. |

---

## Billing Address

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `BillingStreet` | Billing Street | textarea | 255 | No | Yes | Yes | Street address for billing. May be inherited from the Account's billing address on creation. |
| `BillingCity` | Billing City | string | 40 | No | Yes | Yes | City for billing address. |
| `BillingState` | Billing State/Province | string | 80 | No | Yes | Yes | State or province for billing address. |
| `BillingPostalCode` | Billing Zip/Postal Code | string | 20 | No | Yes | Yes | Zip or postal code for billing address. |
| `BillingCountry` | Billing Country | string | 80 | No | Yes | Yes | Country for billing address. |
| `BillingLatitude` | Billing Latitude | double | - | No | Yes | Yes | Latitude coordinate for geolocation. Valid range: -90 to 90. |
| `BillingLongitude` | Billing Longitude | double | - | No | Yes | Yes | Longitude coordinate for geolocation. Valid range: -180 to 180. |

---

## Shipping Address

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `ShippingStreet` | Shipping Street | textarea | 255 | No | Yes | Yes | Street address for shipping. May be inherited from the Account's shipping address on creation. |
| `ShippingCity` | Shipping City | string | 40 | No | Yes | Yes | City for shipping address. |
| `ShippingState` | Shipping State/Province | string | 80 | No | Yes | Yes | State or province for shipping address. |
| `ShippingPostalCode` | Shipping Zip/Postal Code | string | 20 | No | Yes | Yes | Zip or postal code for shipping address. |
| `ShippingCountry` | Shipping Country | string | 80 | No | Yes | Yes | Country for shipping address. |
| `ShippingLatitude` | Shipping Latitude | double | - | No | Yes | Yes | Latitude coordinate for geolocation. Valid range: -90 to 90. |
| `ShippingLongitude` | Shipping Longitude | double | - | No | Yes | Yes | Longitude coordinate for geolocation. Valid range: -180 to 180. |

---

## Signatories

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `CompanySignedId` | Company Signed By | reference | 18 | No | Yes | Yes | Lookup to the `User` who signed the contract on behalf of the company. |
| `CompanySignedDate` | Company Signed Date | date | - | No | Yes | Yes | Date the company representative signed the contract. Should not be a future date. |
| `CustomerSignedId` | Customer Signed By | reference | 18 | No | Yes | Yes | Lookup to the `Contact` who signed the contract on behalf of the customer. |
| `CustomerSignedTitle` | Customer Signed Title | string | 40 | No | Yes | Yes | Title of the customer representative who signed (e.g., "VP of Operations"). |
| `CustomerSignedDate` | Customer Signed Date | date | - | No | Yes | Yes | Date the customer representative signed the contract. Should not be a future date. |
| `ActivatedById` | Activated By ID | reference | 18 | No | No | No | Lookup to the `User` who activated the contract. System-set on activation. Read-only. |

---

## Status Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Status` | Status | picklist | - | No | Yes | Yes | Current writeable status. Defaults to `Draft` on creation. See picklist values below. |
| `StatusCode` | Status Category | picklist | - | No | No | No | Read-only status category. Includes all states. Mirrors `Status` but adds system-managed states. |

### Status Picklist Values

The `Status` field is the writeable field used to control the contract lifecycle:

| Value | Label | Default | Description |
|---|---|---|---|
| `Draft` | Draft | Yes | Initial state. Contract is being prepared and has not been submitted for approval or activated. |
| `InApproval` | In Approval Process | No | Contract has been submitted for approval and is pending review. |
| `Activated` | Activated | No | Contract has been approved and is now active. Most fields become read-only after activation. |

### StatusCode Picklist Values

The `StatusCode` field is read-only and includes additional system-managed states:

| Value | Label | Description |
|---|---|---|
| `Draft` | Draft | Contract is in draft state. |
| `InApproval` | In Approval Process | Contract is pending approval. |
| `Activated` | Activated | Contract is active. |
| `Terminated` | Terminated | Contract has been manually terminated before its end date. |
| `Expired` | Expired | Contract has passed its end date and expired naturally. |

### OwnerExpirationNotice Picklist Values

| Value | Label | Description |
|---|---|---|
| `15` | 15 Days | Owner notified 15 days before contract end date. |
| `30` | 30 Days | Owner notified 30 days before contract end date. |
| `45` | 45 Days | Owner notified 45 days before contract end date. |
| `60` | 60 Days | Owner notified 60 days before contract end date. |
| `90` | 90 Days | Owner notified 90 days before contract end date. |
| `120` | 120 Days | Owner notified 120 days before contract end date. |

---

## Additional Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `OwnerId` | Owner ID | reference | 18 | Yes | Yes | Yes | Lookup to the `User` who owns the contract. Defaults to the creating user. |
| `SpecialTerms` | Special Terms | textarea | 4000 | No | Yes | Yes | Special terms or conditions applicable to the contract. |
| `Description` | Description | textarea | 32000 | No | Yes | Yes | Free-text description or notes about the contract. |
| `Pricebook2Id` | Price Book ID | reference | 18 | No | Yes | Yes | Lookup to the `Pricebook2` (Price Book) associated with this contract. |
| `OwnerExpirationNotice` | Owner Expiration Notice | picklist | - | No | Yes | Yes | Number of days before expiration to notify the owner. See picklist values above. |

---

## System Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `CreatedDate` | Created Date | datetime | - | Yes | No | No | Timestamp when the record was created. Read-only. |
| `CreatedById` | Created By ID | reference | 18 | Yes | No | No | User who created the record. Read-only. |
| `LastModifiedDate` | Last Modified Date | datetime | - | Yes | No | No | Timestamp of the last modification. Read-only. |
| `LastModifiedById` | Last Modified By ID | reference | 18 | Yes | No | No | User who last modified the record. Read-only. |
| `SystemModstamp` | System Modstamp | datetime | - | Yes | No | No | Timestamp of the last modification by any mechanism (including system). Read-only. |
| `LastActivityDate` | Last Activity Date | date | - | No | No | No | Date of the most recent activity (task/event) on this contract. Read-only. |
| `LastViewedDate` | Last Viewed Date | datetime | - | No | No | No | Timestamp when the record was last viewed by the current user. Read-only. |
| `LastReferencedDate` | Last Referenced Date | datetime | - | No | No | No | Timestamp when the record was last referenced by the current user. Read-only. |

---

## Notes

- **Key Prefix**: `800` -- all Contract record IDs begin with this prefix.
- **EndDate Calculation**: `EndDate = StartDate + ContractTerm (months)`. Both `StartDate` and `ContractTerm` must be set for `EndDate` to be populated.
- **Address Inheritance**: Billing and shipping address fields may be automatically populated from the associated Account's address fields when the Contract is created.
- **Activation Lock**: Once a Contract is activated, most fields become read-only. Only certain fields (such as `OwnerId`, `OwnerExpirationNotice`, `Description`, and `SpecialTerms`) can be modified on activated contracts.
- **StatusCode vs Status**: `Status` is the writeable field with values Draft, InApproval, and Activated. `StatusCode` is the read-only field that additionally includes Terminated and Expired states.

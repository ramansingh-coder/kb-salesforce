# Salesforce Lead to CDM - Field Mapping Reference

> Human-readable mapping from Salesforce Lead object fields to Common Data Model (CDM) fields.

---

## Core Field Mappings

| Salesforce Field | CDM Field | Type | Transform | Notes |
|---|---|---|---|---|
| `Id` | `id` | id / string | None | 18-character Salesforce record ID. |
| `FirstName` | `first_name` | string | None | |
| `LastName` | `last_name` | string | None | Always populated (required in Salesforce). |
| `Name` | `full_name` | string | None | Compound field; concatenation of FirstName and LastName. |
| `Salutation` | `salutation` | picklist / string | None | |
| `Title` | `title` | string | None | |
| `Company` | `company_name` | string | None | Always populated (required in Salesforce). |

## Contact Information Mappings

| Salesforce Field | CDM Field | Type | Transform | Notes |
|---|---|---|---|---|
| `Email` | `email` | email / string | None | |
| `Phone` | `phone` | phone / string | None | |
| `MobilePhone` | `mobile_phone` | phone / string | None | |
| `Fax` | `fax` | phone / string | None | |
| `Website` | `website_url` | url / string | None | |

## Address Mappings

> **Note:** Salesforce Lead has flat address fields. These are assembled into a nested `address` object in the CDM. If all address fields are null, the `address` object should be omitted or set to null.

| Salesforce Field | CDM Field | Type | Transform | Notes |
|---|---|---|---|---|
| `Street` | `address.street` | textarea / string | None | May contain newlines for multi-line addresses. |
| `City` | `address.city` | string | None | |
| `State` | `address.state` | string | None | |
| `PostalCode` | `address.postal_code` | string | None | |
| `Country` | `address.country` | string | None | |
| `Latitude` | `address.latitude` | double / number | `to_number` | |
| `Longitude` | `address.longitude` | double / number | `to_number` | |

## Lead Management Mappings

| Salesforce Field | CDM Field | Type | Transform | Notes |
|---|---|---|---|---|
| `Description` | `description` | textarea / string | None | |
| `LeadSource` | `lead_source` | picklist / string | None | |
| `Status` | `status` | picklist / string | None | |
| `Industry` | `industry` | picklist / string | None | |
| `Rating` | `rating` | picklist / string | None | |
| `AnnualRevenue` | `annual_revenue` | currency / number | `to_number` | Salesforce may return this with decimal places. |
| `NumberOfEmployees` | `employee_count` | int / integer | `to_integer` | |
| `OwnerId` | `owner_id` | reference / string | None | May reference a User or Queue. |

## Conversion Fields

| Salesforce Field | CDM Field | Type | Transform | Notes |
|---|---|---|---|---|
| `IsConverted` | `is_converted` | boolean | `to_boolean` | |
| `ConvertedDate` | `converted_date` | date / string | `to_iso_date` | Format: YYYY-MM-DD. Null if not converted. |
| `ConvertedAccountId` | `converted_account_id` | reference / string | None | Null if not converted. |
| `ConvertedContactId` | `converted_contact_id` | reference / string | None | Null if not converted. |
| `ConvertedOpportunityId` | `converted_opportunity_id` | reference / string | None | Null if not converted or if opportunity creation was skipped. |

## Timestamp Mappings

| Salesforce Field | CDM Field | Type | Transform | Notes |
|---|---|---|---|---|
| `CreatedDate` | `created_at` | datetime / string | `to_iso_datetime` | Convert to ISO 8601 format with timezone. |
| `LastModifiedDate` | `updated_at` | datetime / string | `to_iso_datetime` | Convert to ISO 8601 format with timezone. |

---

## Salesforce Fields Not Mapped to CDM

The following fields exist on the Salesforce Lead object but are not represented in the CDM:

| Salesforce Field | Label | Reason |
|---|---|---|
| `PhotoUrl` | Photo URL | System-generated; no universal CDM equivalent. |
| `IsUnreadByOwner` | Unread By Owner | Salesforce-specific UI state tracking. |
| `Jigsaw` | Data.com Key | Vendor-specific (Data.com) identifier. |
| `JigsawContactId` | Jigsaw Contact ID | Vendor-specific (Data.com) identifier. |
| `CleanStatus` | Clean Status | Vendor-specific (Data.com Clean) status. |
| `CompanyDunsNumber` | Company D-U-N-S Number | Vendor-specific (D&B) identifier. |
| `DandBCompanyId` | D&B Company ID | Vendor-specific (D&B) reference. |
| `EmailBouncedReason` | Email Bounced Reason | Platform-specific email delivery tracking. |
| `EmailBouncedDate` | Email Bounced Date | Platform-specific email delivery tracking. |
| `IndividualId` | Individual ID | Privacy/compliance feature reference. |
| `SystemModstamp` | System Modstamp | Internal system-level timestamp. |
| `LastActivityDate` | Last Activity | Computed activity rollup field. |
| `LastViewedDate` | Last Viewed Date | Per-user view tracking; not transferable. |
| `LastReferencedDate` | Last Referenced Date | Per-user reference tracking; not transferable. |
| `IsDeleted` | Deleted | Recycle Bin status; infrastructure-level flag. |
| `MasterRecordId` | Master Record ID | Merge history tracking; Salesforce-specific. |
| `CreatedById` | Created By ID | System audit field. |
| `LastModifiedById` | Last Modified By ID | System audit field. |

---

## Transform Functions

| Transform | Description | Example |
|---|---|---|
| `to_number` | Convert to a numeric (floating-point) value. | `1500000.00` -> `1500000` |
| `to_integer` | Convert to an integer value (strip decimals). | `250` -> `250` |
| `to_boolean` | Convert Salesforce boolean to native boolean. | `true` -> `true` |
| `to_iso_date` | Convert Salesforce date to ISO 8601 date string. | `2024-03-15` -> `"2024-03-15"` |
| `to_iso_datetime` | Convert Salesforce datetime to ISO 8601 datetime string. | `2024-03-15T14:30:00.000+0000` -> `"2024-03-15T14:30:00Z"` |

---

## Handling Null Values

When mapping from Salesforce to CDM:

- **Null strings:** Map to `null` in CDM (not empty string).
- **Null numbers:** Map to `null` in CDM (not zero).
- **Null booleans:** `IsConverted` defaults to `false` if null (should not occur for this field).
- **Null address:** If all address component fields (`Street`, `City`, `State`, `PostalCode`, `Country`, `Latitude`, `Longitude`) are null, the CDM `address` field should be `null` rather than an object with all null properties.
- **Null conversion fields:** If `IsConverted` is `false`, all conversion fields (`ConvertedDate`, `ConvertedAccountId`, `ConvertedContactId`, `ConvertedOpportunityId`) will be null.

## Handling Converted Leads

When a Lead has `IsConverted = true`:

1. The lead is effectively read-only in Salesforce.
2. All conversion fields will be populated (except `ConvertedOpportunityId` which may be null if opportunity creation was skipped).
3. The `Status` field will be set to a converted status value (typically "Closed - Converted").
4. Consider whether your system needs to track converted leads or only active (non-converted) leads.

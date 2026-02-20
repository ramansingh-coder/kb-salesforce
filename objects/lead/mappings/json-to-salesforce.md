# CDM to Salesforce Lead - Field Mapping Reference

> Human-readable mapping from Common Data Model (CDM) fields to Salesforce Lead object fields.

---

## Core Field Mappings

| CDM Field | Salesforce Field | Type | Transform | Required | Notes |
|---|---|---|---|---|---|
| `id` | `Id` | string / id | None | For updates | Salesforce ID is system-generated. Only used for update/upsert operations. |
| `first_name` | `FirstName` | string | None | No | |
| `last_name` | `LastName` | string | None | **Yes** | Required for Lead creation. |
| `full_name` | `Name` | string | N/A | N/A | **Read-only.** Do not include in create/update payloads. Salesforce auto-computes from FirstName + LastName. |
| `salutation` | `Salutation` | string / picklist | None | No | Must match org picklist values (Mr., Ms., Mrs., Dr., Prof.). |
| `title` | `Title` | string | None | No | |
| `company_name` | `Company` | string | None | **Yes** | Required for Lead creation. |

## Contact Information Mappings

| CDM Field | Salesforce Field | Type | Transform | Required | Notes |
|---|---|---|---|---|---|
| `email` | `Email` | string / email | None | No | Salesforce validates email format. |
| `phone` | `Phone` | string / phone | None | No | |
| `mobile_phone` | `MobilePhone` | string / phone | None | No | |
| `fax` | `Fax` | string / phone | None | No | |
| `website_url` | `Website` | string / url | None | No | |

## Address Mappings

> **Important:** Lead has a single address (no billing/shipping split). The CDM nested `address` object is flattened to individual Salesforce fields.

| CDM Field | Salesforce Field | Type | Transform | Required | Notes |
|---|---|---|---|---|---|
| `address.street` | `Street` | string / textarea | None | No | |
| `address.city` | `City` | string | None | No | |
| `address.state` | `State` | string | None | No | May use State/Country picklist if enabled. |
| `address.postal_code` | `PostalCode` | string | None | No | |
| `address.country` | `Country` | string | None | No | May use State/Country picklist if enabled. |
| `address.latitude` | `Latitude` | number / double | `to_double` | No | Must be between -90 and 90. |
| `address.longitude` | `Longitude` | number / double | `to_double` | No | Must be between -180 and 180. |

## Lead Management Mappings

| CDM Field | Salesforce Field | Type | Transform | Required | Notes |
|---|---|---|---|---|---|
| `description` | `Description` | string / textarea | None | No | Up to 32,000 characters. |
| `lead_source` | `LeadSource` | string / picklist | None | No | Must match org picklist values. |
| `status` | `Status` | string / picklist | None | No | Defaults to "Open - Not Contacted" if not provided. |
| `industry` | `Industry` | string / picklist | None | No | Must match org picklist values. |
| `rating` | `Rating` | string / picklist | None | No | Valid: Hot, Warm, Cold. |
| `annual_revenue` | `AnnualRevenue` | number / currency | `to_double` | No | Numeric value in org's default currency. |
| `employee_count` | `NumberOfEmployees` | integer / int | `to_integer` | No | |
| `owner_id` | `OwnerId` | string / reference | None | No | Must be a valid User or Queue ID. Defaults to API user. |

## Conversion Fields (Read-Only)

> These fields are populated by the Salesforce Lead Conversion process and **cannot** be set via the API directly.

| CDM Field | Salesforce Field | Type | Notes |
|---|---|---|---|
| `is_converted` | `IsConverted` | boolean | Read-only. Use the `convertLead()` API to trigger conversion. |
| `converted_date` | `ConvertedDate` | date | Read-only. System-set during conversion. |
| `converted_account_id` | `ConvertedAccountId` | reference | Read-only. ID of the resulting Account. |
| `converted_contact_id` | `ConvertedContactId` | reference | Read-only. ID of the resulting Contact. |
| `converted_opportunity_id` | `ConvertedOpportunityId` | reference | Read-only. May be null if opportunity creation was skipped. |

## Timestamp Mappings (Read-Only)

| CDM Field | Salesforce Field | Type | Transform | Notes |
|---|---|---|---|---|
| `created_at` | `CreatedDate` | datetime | `to_salesforce_datetime` | Read-only. System-generated. |
| `updated_at` | `LastModifiedDate` | datetime | `to_salesforce_datetime` | Read-only. System-generated. |

---

## Salesforce Fields Without CDM Equivalent

The following Salesforce Lead fields have no mapping in the CDM schema:

| Salesforce Field | Reason Not Mapped |
|---|---|
| `PhotoUrl` | System-generated URL; no CDM equivalent. |
| `IsUnreadByOwner` | Salesforce UI-specific tracking field. |
| `Jigsaw` | Data.com-specific identifier. |
| `JigsawContactId` | Data.com-specific read-only identifier. |
| `CleanStatus` | Data.com Clean feature-specific status. |
| `CompanyDunsNumber` | D&B-specific identifier. |
| `DandBCompanyId` | D&B-specific reference. |
| `EmailBouncedReason` | Email delivery tracking; platform-specific. |
| `EmailBouncedDate` | Email delivery tracking; platform-specific. |
| `IndividualId` | Privacy/compliance record reference. |
| `SystemModstamp` | Internal system timestamp. |
| `LastActivityDate` | Activity rollup; computed field. |
| `LastViewedDate` | User-specific view tracking. |
| `LastReferencedDate` | User-specific reference tracking. |
| `IsDeleted` | Recycle Bin state flag. |
| `MasterRecordId` | Merge tracking reference. |
| `CreatedById` | Audit trail reference. |
| `LastModifiedById` | Audit trail reference. |

---

## Transform Functions

| Transform | Description | Example |
|---|---|---|
| `to_double` | Convert numeric value to a double-precision float. | `1500000` -> `1500000.0` |
| `to_integer` | Convert numeric value to an integer (truncate decimals). | `150.7` -> `150` |
| `to_salesforce_datetime` | Convert ISO 8601 datetime to Salesforce format. | `2024-01-15T10:30:00Z` -> `2024-01-15T10:30:00.000+0000` |

---

## Usage Notes

1. **Required fields:** When creating a Lead, always include `last_name` (-> `LastName`) and `company_name` (-> `Company`).
2. **Picklist validation:** All picklist values (`Salutation`, `LeadSource`, `Status`, `Industry`, `Rating`) must match the values configured in the target Salesforce org. Custom picklist values may differ from defaults.
3. **Address flattening:** The CDM uses a nested `address` object, while Salesforce uses flat top-level fields. Your integration must handle this structural transformation.
4. **Conversion fields:** Never attempt to set conversion-related fields directly. Use the Salesforce `convertLead()` SOAP/REST API call instead.
5. **Owner assignment:** If `owner_id` is omitted, Salesforce assigns the lead to the API user or applies lead assignment rules if configured.

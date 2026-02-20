# Salesforce Account Object - Field Reference

> Comprehensive reference for all standard fields on the Salesforce Account object (API v59.0).

---

## Identity Fields

| API Name | Label | Data Type | Length | Required | Description | Picklist Values | Relationship |
|----------|-------|-----------|--------|----------|-------------|-----------------|--------------|
| Id | Account ID | id | 18 | Yes | Unique 18-character Salesforce identifier with key prefix `001`. System-generated. | -- | -- |
| Name | Account Name | string | 255 | Yes | Primary name of the account. Used as the main display identifier. | -- | -- |
| IsDeleted | Deleted | boolean | -- | No | Indicates if the record has been moved to the Recycle Bin. Available via `queryAll()`. | -- | -- |
| MasterRecordId | Master Record ID | reference | 18 | No | If merged, points to the surviving master record. Available via `queryAll()`. | -- | Account (MasterRecord) |
| PhotoUrl | Photo URL | url | 255 | No | System-generated path for the account's photo. Combine with instance URL to form full URL. Read-only. | -- | -- |

---

## Account Classification

| API Name | Label | Data Type | Length | Required | Description | Picklist Values | Relationship |
|----------|-------|-----------|--------|----------|-------------|-----------------|--------------|
| Type | Account Type | picklist | 255 | No | Classification of the account relationship. | Prospect, Customer - Direct, Customer - Channel, Channel Partner / Reseller, Installation Partner, Technology Partner, Other | -- |
| Industry | Industry | picklist | 255 | No | Industry sector of the account. | Agriculture, Apparel, Banking, Biotechnology, Chemicals, Communications, Construction, Consulting, Education, Electronics, Energy, Engineering, Entertainment, Environmental, Finance, Food & Beverage, Government, Healthcare, Hospitality, Insurance, Machinery, Manufacturing, Media, Not For Profit, Recreation, Retail, Shipping, Technology, Telecommunications, Transportation, Utilities, Other | -- |
| Rating | Account Rating | picklist | 255 | No | Priority or temperature rating for the account. | Hot, Warm, Cold | -- |
| Ownership | Ownership | picklist | 255 | No | Ownership type of the organization. | Public, Private, Subsidiary, Other | -- |
| AccountSource | Account Source | picklist | 255 | No | How the account was originally acquired or sourced. | Web, Phone Inquiry, Partner Referral, Purchased List, Other | -- |
| CleanStatus | Clean Status | picklist | 255 | No | Data.com Clean status. Requires Data.com Clean license. | Matched, Different, Acknowledged, NotFound, Inactive, Pending, SelectMatch, Skipped | -- |

---

## Account Hierarchy

| API Name | Label | Data Type | Length | Required | Description | Picklist Values | Relationship |
|----------|-------|-----------|--------|----------|-------------|-----------------|--------------|
| ParentId | Parent Account ID | reference | 18 | No | ID of the parent account. Establishes account hierarchy. Cannot reference itself. | -- | Account (Parent) |
| Site | Account Site | string | 80 | No | Location name to distinguish between branches of the same company (e.g., Headquarters, London). | -- | -- |

---

## Billing Address Fields

| API Name | Label | Data Type | Length | Required | Description | Picklist Values | Relationship |
|----------|-------|-----------|--------|----------|-------------|-----------------|--------------|
| BillingStreet | Billing Street | textarea | 255 | No | Street address for billing. Supports multi-line input. | -- | -- |
| BillingCity | Billing City | string | 40 | No | City portion of the billing address. | -- | -- |
| BillingState | Billing State/Province | string | 80 | No | State or province. Uses standardized values when State/Country picklists are enabled. | -- | -- |
| BillingPostalCode | Billing Zip/Postal Code | string | 20 | No | Zip or postal code for billing. | -- | -- |
| BillingCountry | Billing Country | string | 80 | No | Country for billing. Uses ISO 3166 codes when State/Country picklists are enabled. | -- | -- |
| BillingLatitude | Billing Latitude | double | -- | No | Latitude coordinate for billing address geolocation. Range: -90 to 90. | -- | -- |
| BillingLongitude | Billing Longitude | double | -- | No | Longitude coordinate for billing address geolocation. Range: -180 to 180. | -- | -- |

---

## Shipping Address Fields

| API Name | Label | Data Type | Length | Required | Description | Picklist Values | Relationship |
|----------|-------|-----------|--------|----------|-------------|-----------------|--------------|
| ShippingStreet | Shipping Street | textarea | 255 | No | Street address for shipping. Supports multi-line input. | -- | -- |
| ShippingCity | Shipping City | string | 40 | No | City portion of the shipping address. | -- | -- |
| ShippingState | Shipping State/Province | string | 80 | No | State or province for shipping. Uses standardized values when State/Country picklists are enabled. | -- | -- |
| ShippingPostalCode | Shipping Zip/Postal Code | string | 20 | No | Zip or postal code for shipping. | -- | -- |
| ShippingCountry | Shipping Country | string | 80 | No | Country for shipping. Uses ISO 3166 codes when State/Country picklists are enabled. | -- | -- |
| ShippingLatitude | Shipping Latitude | double | -- | No | Latitude coordinate for shipping address geolocation. Range: -90 to 90. | -- | -- |
| ShippingLongitude | Shipping Longitude | double | -- | No | Longitude coordinate for shipping address geolocation. Range: -180 to 180. | -- | -- |

---

## Contact Information

| API Name | Label | Data Type | Length | Required | Description | Picklist Values | Relationship |
|----------|-------|-----------|--------|----------|-------------|-----------------|--------------|
| Phone | Account Phone | phone | 40 | No | Primary phone number. No enforced format; E.164 recommended for integrations. | -- | -- |
| Fax | Account Fax | phone | 40 | No | Fax number for the account. | -- | -- |
| Website | Website | url | 255 | No | URL of the company's website. Should include protocol (https://). | -- | -- |

---

## Business Information

| API Name | Label | Data Type | Length | Required | Description | Picklist Values | Relationship |
|----------|-------|-----------|--------|----------|-------------|-----------------|--------------|
| AccountNumber | Account Number | string | 40 | No | Account number assigned to this account. Not auto-generated; manually entered or set by integration. | -- | -- |
| AnnualRevenue | Annual Revenue | currency | -- | No | Estimated annual revenue. Uses org's default currency or record currency in multi-currency orgs. Precision 18, scale 0. | -- | -- |
| NumberOfEmployees | Employees | int | 8 | No | Number of employees. Must be a non-negative integer. | -- | -- |
| TickerSymbol | Ticker Symbol | string | 20 | No | Stock ticker symbol for publicly traded companies. | -- | -- |
| Description | Account Description | textarea | 32000 | No | Free-text description of the account. | -- | -- |

---

## Industry Classification (Extended)

| API Name | Label | Data Type | Length | Required | Description | Picklist Values | Relationship |
|----------|-------|-----------|--------|----------|-------------|-----------------|--------------|
| Sic | SIC Code | string | 20 | No | Standard Industrial Classification code. | -- | -- |
| SicDesc | SIC Description | string | 80 | No | Description of the SIC code line of business. | -- | -- |
| NaicsCode | NAICS Code | string | 8 | No | North American Industry Classification System code. | -- | -- |
| NaicsDesc | NAICS Description | string | 120 | No | Description of the NAICS code. | -- | -- |
| YearStarted | Year Started | string | 4 | No | Year the company was established. Four-digit format. | -- | -- |
| Tradestyle | Tradestyle | string | 255 | No | Trade name or DBA (doing business as) name. | -- | -- |

---

## Data Enrichment Fields

| API Name | Label | Data Type | Length | Required | Description | Picklist Values | Relationship |
|----------|-------|-----------|--------|----------|-------------|-----------------|--------------|
| Jigsaw | Data.com Key | string | 20 | No | Data.com (Jigsaw) company key for data enrichment. | -- | -- |
| JigsawCompanyId | Jigsaw Company ID | string | 20 | No | Read-only Data.com company ID derived from the Jigsaw field. | -- | -- |
| DunsNumber | D-U-N-S Number | string | 9 | No | Dun & Bradstreet unique nine-digit business identifier. | -- | -- |
| DandBCompanyId | D&B Company ID | reference | 18 | No | Reference to a DandBCompany record for detailed firmographic data. | -- | DandBCompany (DandBCompany) |

---

## Ownership and Assignment

| API Name | Label | Data Type | Length | Required | Description | Picklist Values | Relationship |
|----------|-------|-----------|--------|----------|-------------|-----------------|--------------|
| OwnerId | Owner ID | reference | 18 | Yes | ID of the user who owns this account. Defaults to the creating user. Must reference an active User. | -- | User (Owner) |
| OperatingHoursId | Operating Hours ID | reference | 18 | No | Operating hours schedule for this account. Available when Field Service is enabled. | -- | OperatingHours (OperatingHours) |

---

## System / Audit Fields

| API Name | Label | Data Type | Length | Required | Description | Picklist Values | Relationship |
|----------|-------|-----------|--------|----------|-------------|-----------------|--------------|
| CreatedDate | Created Date | datetime | -- | No | Timestamp when the record was created. Read-only, system-generated. ISO 8601 format. | -- | -- |
| CreatedById | Created By ID | reference | 18 | No | ID of the user who created the record. Read-only. | -- | User (CreatedBy) |
| LastModifiedDate | Last Modified Date | datetime | -- | No | Timestamp of the last user-initiated modification. Read-only. | -- | -- |
| LastModifiedById | Last Modified By ID | reference | 18 | No | ID of the user who last modified the record. Read-only. | -- | User (LastModifiedBy) |
| SystemModstamp | System Modstamp | datetime | -- | No | Timestamp of the last modification including automated/system changes. Read-only. | -- | -- |
| LastActivityDate | Last Activity | date | -- | No | Date of the most recent activity (task or event) associated with this account. Read-only. | -- | -- |
| LastViewedDate | Last Viewed Date | datetime | -- | No | Timestamp when the current user last viewed this record. Read-only. Null if only referenced. | -- | -- |
| LastReferencedDate | Last Referenced Date | datetime | -- | No | Timestamp when the current user last referenced this record (e.g., in a lookup). Read-only. | -- | -- |

---

## Notes

### Picklist Value Details

**Type** - Standard values representing the account's relationship category:
- `Prospect` - Potential customer not yet converted
- `Customer - Direct` - Direct purchasing customer
- `Customer - Channel` - Customer purchasing through a channel
- `Channel Partner / Reseller` - Partner that resells products/services
- `Installation Partner` - Partner handling product installation
- `Technology Partner` - Technology alliance partner
- `Other` - Any other relationship type

**Industry** - Standard Salesforce industry classifications (32 values):
Agriculture, Apparel, Banking, Biotechnology, Chemicals, Communications, Construction, Consulting, Education, Electronics, Energy, Engineering, Entertainment, Environmental, Finance, Food & Beverage, Government, Healthcare, Hospitality, Insurance, Machinery, Manufacturing, Media, Not For Profit, Recreation, Retail, Shipping, Technology, Telecommunications, Transportation, Utilities, Other

**Rating** - Account priority indicators:
- `Hot` - High priority, immediate attention needed
- `Warm` - Moderate priority, engaged prospect
- `Cold` - Low priority, minimal engagement

**Ownership** - Organization ownership structure:
- `Public` - Publicly traded company
- `Private` - Privately held company
- `Subsidiary` - Subsidiary of a larger organization
- `Other` - Other ownership structure

**AccountSource** - Record acquisition channels:
- `Web` - Generated from web form or website
- `Phone Inquiry` - Inbound phone inquiry
- `Partner Referral` - Referred by a partner
- `Purchased List` - Acquired from a purchased list
- `Other` - Other acquisition source

**CleanStatus** - Data.com Clean matching states:
- `Matched` - Record matched to Data.com
- `Different` - Record differs from Data.com match
- `Acknowledged` - Differences acknowledged by user
- `NotFound` - No match found in Data.com
- `Inactive` - Matched company is inactive
- `Pending` - Clean operation pending
- `SelectMatch` - Multiple matches; user selection needed
- `Skipped` - Record skipped during clean operation

### Field Accessibility Notes

1. **Read-Only Fields**: `Id`, `IsDeleted`, `MasterRecordId`, `PhotoUrl`, `JigsawCompanyId`, `CreatedDate`, `CreatedById`, `LastModifiedDate`, `LastModifiedById`, `SystemModstamp`, `LastActivityDate`, `LastViewedDate`, `LastReferencedDate` are system-managed and cannot be set via API create/update.

2. **Person Accounts**: When Person Accounts are enabled, additional fields become available on the Account object (e.g., `FirstName`, `LastName`, `PersonEmail`, `PersonContactId`). These fields are not covered in this reference.

3. **Record Types**: If Record Types are configured, available picklist values may vary by record type. The values listed here represent the full standard set.

4. **State/Country Picklists**: When enabled, `BillingState`, `BillingCountry`, `ShippingState`, and `ShippingCountry` become restricted picklists using standardized ISO values. Additional fields `BillingStateCode`, `BillingCountryCode`, `ShippingStateCode`, and `ShippingCountryCode` become available.

5. **Multi-Currency**: When enabled, `AnnualRevenue` is stored in the record's currency. Additional fields `CurrencyIsoCode` becomes available.

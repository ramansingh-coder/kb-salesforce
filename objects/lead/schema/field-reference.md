# Salesforce Lead Object - Field Reference

> Complete reference for all standard fields on the Salesforce Lead object (API Name: `Lead`, Key Prefix: `00Q`).

---

## Identity Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Id` | Lead ID | id | 18 | Auto | No | No | Unique 18-character Salesforce record identifier. Key prefix `00Q`. |
| `Name` | Full Name | string | 121 | Auto | No | No | Read-only compound field. Concatenation of `FirstName` and `LastName`. |
| `FirstName` | First Name | string | 40 | No | Yes | Yes | The lead's first (given) name. |
| `LastName` | Last Name | string | 80 | **Yes** | Yes | Yes | The lead's last (family) name. One of two required fields for Lead creation. |
| `Salutation` | Salutation | picklist | 40 | No | Yes | Yes | Honorific prefix. See picklist values below. |

## Company & Professional Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Company` | Company | string | 255 | **Yes** | Yes | Yes | The lead's company or organization name. Required for Lead creation. Unlike Contact, Lead always requires a company name. |
| `Title` | Title | string | 128 | No | Yes | Yes | The lead's job title or role within their organization. |
| `Industry` | Industry | picklist | 40 | No | Yes | Yes | Primary business industry of the lead's company. See picklist values below. |
| `AnnualRevenue` | Annual Revenue | currency | 18,0 | No | Yes | Yes | Estimated annual revenue of the lead's company. Stored in the organization's default currency. |
| `NumberOfEmployees` | No. of Employees | int | 8 digits | No | Yes | Yes | Approximate number of employees at the lead's company. |
| `Website` | Website | url | 255 | No | Yes | Yes | The lead's company or personal website URL. |

## Contact Information Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Email` | Email | email | 80 | No | Yes | Yes | The lead's email address. Validated for proper email format. |
| `Phone` | Phone | phone | 40 | No | Yes | Yes | The lead's primary phone number. |
| `MobilePhone` | Mobile Phone | phone | 40 | No | Yes | Yes | The lead's mobile or cell phone number. |
| `Fax` | Fax | phone | 40 | No | Yes | Yes | The lead's fax number. |
| `PhotoUrl` | Photo URL | url | 255 | No | No | No | Read-only. URL path to the lead's profile photo (Chatter or social account). |

## Address Fields

> **Note:** Unlike Account and Contact objects, Lead has only a single address (no billing/shipping distinction). On conversion, the Lead address maps to the Contact's mailing address.

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Street` | Street | textarea | 255 | No | Yes | Yes | Street address including apartment/suite number. Supports multi-line text. |
| `City` | City | string | 40 | No | Yes | Yes | City portion of the address. |
| `State` | State/Province | string | 80 | No | Yes | Yes | State or province. May use State/Country picklists if enabled in the org. |
| `PostalCode` | Zip/Postal Code | string | 20 | No | Yes | Yes | Zip or postal code. |
| `Country` | Country | string | 80 | No | Yes | Yes | Country name or code. May use State/Country picklists if enabled in the org. |
| `Latitude` | Latitude | double | -- | No | Yes | Yes | Geographic latitude coordinate. Valid range: -90 to 90. |
| `Longitude` | Longitude | double | -- | No | Yes | Yes | Geographic longitude coordinate. Valid range: -180 to 180. |

## Lead Management Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Status` | Lead Status | picklist | 40 | **Yes** | Yes | Yes | Current position in the lead lifecycle. Has a default value, so effectively required. See picklist values below. |
| `LeadSource` | Lead Source | picklist | 40 | No | Yes | Yes | Channel or method through which the lead was acquired. See picklist values below. |
| `Rating` | Rating | picklist | 40 | No | Yes | Yes | Qualitative assessment of conversion likelihood. See picklist values below. |
| `OwnerId` | Owner ID | reference | 18 | No | Yes | Yes | References User or Queue. Defaults to creating user. Changing this sets `IsUnreadByOwner` to true. |
| `IsUnreadByOwner` | Unread By Owner | boolean | -- | No | Yes | Yes | Tracks whether current owner has viewed the lead. Automatically set to `true` on reassignment. |
| `Description` | Description | textarea | 32000 | No | Yes | Yes | Free-text notes or detailed description about the lead. |

## Conversion Fields

> **Important:** All conversion fields are **read-only**. They are populated by the system during the Lead Conversion process. See [mapping-notes.md](../mappings/mapping-notes.md) for conversion details.

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `IsConverted` | Converted | boolean | -- | No | No | No | `true` if the lead has been converted. Once converted, the lead becomes read-only. |
| `ConvertedDate` | Converted Date | date | -- | No | No | No | Date (not datetime) when the lead was converted. |
| `ConvertedAccountId` | Converted Account ID | reference | 18 | No | No | No | ID of the Account record created or matched during conversion. |
| `ConvertedContactId` | Converted Contact ID | reference | 18 | No | No | No | ID of the Contact record created or matched during conversion. |
| `ConvertedOpportunityId` | Converted Opportunity ID | reference | 18 | No | No | No | ID of the Opportunity record created during conversion. Null if opportunity creation was skipped. |

## Data Quality & Enrichment Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `CleanStatus` | Clean Status | picklist | 40 | No | Yes | Yes | Data cleanliness status from Data.com Clean. See picklist values below. |
| `Jigsaw` | Data.com Key | string | 20 | No | Yes | Yes | Identifier linking to a Data.com (formerly Jigsaw) company record. |
| `JigsawContactId` | Jigsaw Contact ID | string | 20 | No | No | No | Read-only. Data.com contact identifier, set by the system. |
| `CompanyDunsNumber` | Company D-U-N-S Number | string | 9 | No | Yes | Yes | Nine-digit Dun & Bradstreet D-U-N-S identifier for the company. |
| `DandBCompanyId` | D&B Company ID | reference | 18 | No | Yes | Yes | Reference to the DandBCompany object. Available when Data.com is enabled. |
| `EmailBouncedReason` | Email Bounced Reason | string | 255 | No | Yes | Yes | Reason text for why email to this lead bounced. |
| `EmailBouncedDate` | Email Bounced Date | datetime | -- | No | Yes | Yes | Timestamp of when the email bounce occurred. |

## Privacy & Compliance Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `IndividualId` | Individual ID | reference | 18 | No | Yes | Yes | Links to an Individual record for GDPR and data privacy compliance. |

## System / Audit Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `CreatedDate` | Created Date | datetime | -- | Auto | No | No | Timestamp when the record was created. |
| `CreatedById` | Created By ID | reference | 18 | Auto | No | No | User who created the record. |
| `LastModifiedDate` | Last Modified Date | datetime | -- | Auto | No | No | Timestamp of the most recent modification. |
| `LastModifiedById` | Last Modified By ID | reference | 18 | Auto | No | No | User who last modified the record. |
| `SystemModstamp` | System Modstamp | datetime | -- | Auto | No | No | System timestamp of last modification, including system-initiated changes. |
| `LastActivityDate` | Last Activity | date | -- | No | No | No | Date of the most recent completed task or event. Read-only. |
| `LastViewedDate` | Last Viewed Date | datetime | -- | No | No | No | When the current user last viewed this record. |
| `LastReferencedDate` | Last Referenced Date | datetime | -- | No | No | No | When the current user last viewed or looked up this record. |
| `IsDeleted` | Deleted | boolean | -- | No | No | No | `true` if the record is in the Recycle Bin. Available via queryAll(). |
| `MasterRecordId` | Master Record ID | reference | 18 | No | No | No | If this lead was merged, references the surviving master record. |

---

## Picklist Values

### Salutation

| Value | Active | Default |
|---|---|---|
| `Mr.` | Yes | No |
| `Ms.` | Yes | No |
| `Mrs.` | Yes | No |
| `Dr.` | Yes | No |
| `Prof.` | Yes | No |

### LeadSource

| Value | Active | Default |
|---|---|---|
| `Web` | Yes | No |
| `Phone Inquiry` | Yes | No |
| `Partner Referral` | Yes | No |
| `Purchased List` | Yes | No |
| `Other` | Yes | No |

### Status (Lead Status)

| Value | Active | Default | Converted |
|---|---|---|---|
| `Open - Not Contacted` | Yes | **Yes** | No |
| `Working - Contacted` | Yes | No | No |
| `Closed - Converted` | Yes | No | **Yes** |
| `Closed - Not Converted` | Yes | No | No |

> **Note:** The `Closed - Converted` status is automatically set during lead conversion. Only statuses marked as "Converted" in the Lead Status picklist metadata can be used with the convert operation.

### Industry

| Value | Active | Default |
|---|---|---|
| `Agriculture` | Yes | No |
| `Apparel` | Yes | No |
| `Banking` | Yes | No |
| `Biotechnology` | Yes | No |
| `Chemicals` | Yes | No |
| `Communications` | Yes | No |
| `Construction` | Yes | No |
| `Consulting` | Yes | No |
| `Education` | Yes | No |
| `Electronics` | Yes | No |
| `Energy` | Yes | No |
| `Engineering` | Yes | No |
| `Entertainment` | Yes | No |
| `Environmental` | Yes | No |
| `Finance` | Yes | No |
| `Food & Beverage` | Yes | No |
| `Government` | Yes | No |
| `Healthcare` | Yes | No |
| `Hospitality` | Yes | No |
| `Insurance` | Yes | No |
| `Machinery` | Yes | No |
| `Manufacturing` | Yes | No |
| `Media` | Yes | No |
| `Not For Profit` | Yes | No |
| `Other` | Yes | No |
| `Recreation` | Yes | No |
| `Retail` | Yes | No |
| `Shipping` | Yes | No |
| `Technology` | Yes | No |
| `Telecommunications` | Yes | No |
| `Transportation` | Yes | No |
| `Utilities` | Yes | No |

### Rating

| Value | Active | Default |
|---|---|---|
| `Hot` | Yes | No |
| `Warm` | Yes | No |
| `Cold` | Yes | No |

### CleanStatus

| Value | API Value | Active | Default | Description |
|---|---|---|---|---|
| Matched | `Matched` | Yes | No | Record matched a Data.com record. |
| Different | `Different` | Yes | No | Record matched but has differences from the Data.com record. |
| Acknowledged | `Acknowledged` | Yes | No | User acknowledged the differences and chose to keep current values. |
| Not Found | `NotFound` | Yes | No | No matching Data.com record was found. |
| Inactive | `Inactive` | Yes | No | The matching Data.com record is flagged as inactive. |
| Pending | `Pending` | Yes | No | Record is queued for Data.com clean processing. |
| Select Match | `SelectMatch` | Yes | No | Multiple potential matches found; user must select the correct one. |
| Skipped | `Skipped` | Yes | No | Record was skipped during the clean process. |

---

## Field Relationships

### Lookup / Reference Fields

| Field | References | Relationship Name |
|---|---|---|
| `OwnerId` | User, Group (Queue) | Owner |
| `ConvertedAccountId` | Account | ConvertedAccount |
| `ConvertedContactId` | Contact | ConvertedContact |
| `ConvertedOpportunityId` | Opportunity | ConvertedOpportunity |
| `DandBCompanyId` | DandBCompany | DandBCompany |
| `IndividualId` | Individual | Individual |
| `CreatedById` | User | CreatedBy |
| `LastModifiedById` | User | LastModifiedBy |
| `MasterRecordId` | Lead | MasterRecord |

### Child Relationships

The Lead object is the parent in several child relationships including:

- **Tasks** - Activities associated with the lead
- **Events** - Calendar events associated with the lead
- **CampaignMembers** - Campaign memberships for the lead
- **Notes** - Notes attached to the lead
- **Attachments** - Files attached to the lead
- **Histories** - Field history tracking records
- **Feeds** - Chatter feed items
- **Shares** - Sharing rules for the lead

---

## Notes

1. **Required Fields for Creation:** Only `LastName` and `Company` are required to create a Lead. The `Status` field has a default value so it does not need to be explicitly provided.
2. **Single Address:** Unlike Account (BillingAddress, ShippingAddress) and Contact (MailingAddress, OtherAddress), Lead has only one address.
3. **Read-Only After Conversion:** Once `IsConverted` is `true`, the Lead record becomes effectively read-only. Updates to converted leads will fail.
4. **Name Compound Field:** The `Name` field is a read-only concatenation. To set the name, populate `FirstName` and `LastName` separately.
5. **Owner Queues:** The `OwnerId` field can reference either a User or a Queue (Group), enabling lead queue assignment and routing.

# Salesforce Contact Object - Field Reference

## Overview

The **Contact** object represents an individual associated with an Account in Salesforce. Contacts are one of the most fundamental objects in Salesforce and serve as the primary record for person-level information. The Contact object uses the key prefix `003`.

**API Name:** `Contact`
**Key Prefix:** `003`
**Standard Object:** Yes
**Supports:** CRUD, Merge, Search, SOQL, SOSL, Streaming API, Bulk API, Metadata API

---

## Identity Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Id` | Contact ID | id | 18 | Yes | No | No | Unique 18-character Salesforce identifier for the record. |
| `LastName` | Last Name | string | 80 | **Yes** | Yes | Yes | Contact's last (family) name. The only required name component. |
| `FirstName` | First Name | string | 40 | No | Yes | Yes | Contact's first (given) name. |
| `Salutation` | Salutation | picklist | 40 | No | Yes | Yes | Honorific prefix. See picklist values below. |
| `Name` | Full Name | string | 121 | No | No | No | Read-only compound field. Auto-composed from Salutation, FirstName, and LastName. |
| `PhotoUrl` | Photo URL | url | 255 | No | No | No | URL path to the Contact's profile photo. Relative to the Salesforce instance. |

### Salutation Picklist Values

| Value | Active | Default |
|---|---|---|
| `Mr.` | Yes | No |
| `Ms.` | Yes | No |
| `Mrs.` | Yes | No |
| `Dr.` | Yes | No |
| `Prof.` | Yes | No |

> **Note:** Salutation picklist values can be customized per organization. The values listed above are the standard defaults.

---

## Account Relationship

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `AccountId` | Account ID | reference | 18 | No | Yes | Yes | Lookup to the associated Account record. Establishes the Contact-Account relationship. |
| `ReportsToId` | Reports To ID | reference | 18 | No | Yes | Yes | Self-referencing lookup to another Contact. Defines the reporting hierarchy. Cannot reference itself. |

> **Note:** When `AccountId` is null, the Contact is considered a "private" Contact visible only to the owner and administrators (unless sharing rules override this).

---

## Address Fields (Mailing)

The mailing address represents the Contact's primary postal address. These fields are components of the compound `MailingAddress` field.

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `MailingStreet` | Mailing Street | textarea | 255 | No | Yes | Yes | Street address. Supports multi-line text. |
| `MailingCity` | Mailing City | string | 40 | No | Yes | Yes | City name. |
| `MailingState` | Mailing State/Province | string | 80 | No | Yes | Yes | State or province. May use state/country picklists if enabled. |
| `MailingPostalCode` | Mailing Zip/Postal Code | string | 20 | No | Yes | Yes | Postal or ZIP code. |
| `MailingCountry` | Mailing Country | string | 80 | No | Yes | Yes | Country name or code. May use state/country picklists if enabled. |
| `MailingLatitude` | Mailing Latitude | double | - | No | Yes | Yes | Latitude coordinate (-90.0 to 90.0). Precision: 18, Scale: 15. |
| `MailingLongitude` | Mailing Longitude | double | - | No | Yes | Yes | Longitude coordinate (-180.0 to 180.0). Precision: 18, Scale: 15. |

---

## Address Fields (Other)

The other address represents the Contact's alternate or secondary postal address.

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `OtherStreet` | Other Street | textarea | 255 | No | Yes | Yes | Street address. Supports multi-line text. |
| `OtherCity` | Other City | string | 40 | No | Yes | Yes | City name. |
| `OtherState` | Other State/Province | string | 80 | No | Yes | Yes | State or province. |
| `OtherPostalCode` | Other Zip/Postal Code | string | 20 | No | Yes | Yes | Postal or ZIP code. |
| `OtherCountry` | Other Country | string | 80 | No | Yes | Yes | Country name or code. |
| `OtherLatitude` | Other Latitude | double | - | No | Yes | Yes | Latitude coordinate (-90.0 to 90.0). |
| `OtherLongitude` | Other Longitude | double | - | No | Yes | Yes | Longitude coordinate (-180.0 to 180.0). |

---

## Contact Information

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Email` | Email | email | 80 | No | Yes | Yes | Primary email address. Validated for proper email format by Salesforce. |
| `Phone` | Business Phone | phone | 40 | No | Yes | Yes | Primary business phone number. |
| `MobilePhone` | Mobile Phone | phone | 40 | No | Yes | Yes | Mobile or cellular phone number. |
| `HomePhone` | Home Phone | phone | 40 | No | Yes | Yes | Home phone number. |
| `OtherPhone` | Other Phone | phone | 40 | No | Yes | Yes | Other or alternate phone number. |
| `Fax` | Business Fax | phone | 40 | No | Yes | Yes | Business fax number. |
| `AssistantName` | Assistant's Name | string | 40 | No | Yes | Yes | Name of the Contact's assistant. |
| `AssistantPhone` | Asst. Phone | phone | 40 | No | Yes | Yes | Phone number of the Contact's assistant. |

---

## Professional Information

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Title` | Title | string | 128 | No | Yes | Yes | Job title or professional designation. |
| `Department` | Department | string | 80 | No | Yes | Yes | Department within the organization. |
| `LeadSource` | Lead Source | picklist | 40 | No | Yes | Yes | Source of the Contact/Lead. See picklist values below. |
| `Birthdate` | Birthdate | date | - | No | Yes | Yes | Date of birth. Format: YYYY-MM-DD. |
| `Description` | Contact Description | textarea | 32000 | No | Yes | Yes | Free-text notes or description. |

### LeadSource Picklist Values

| Value | Active | Default |
|---|---|---|
| `Web` | Yes | No |
| `Phone Inquiry` | Yes | No |
| `Partner Referral` | Yes | No |
| `Purchased List` | Yes | No |
| `Other` | Yes | No |

> **Note:** LeadSource values are shared across Lead and Contact objects. Custom values may be added per organization.

---

## Communication Preferences

| Field API Name | Label | Type | Default | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `HasOptedOutOfEmail` | Email Opt Out | boolean | `false` | No | Yes | Yes | When `true`, the Contact has opted out of email. Must be respected for CAN-SPAM and GDPR compliance. |
| `HasOptedOutOfFax` | Fax Opt Out | boolean | `false` | No | Yes | Yes | When `true`, the Contact has opted out of fax communications. |
| `DoNotCall` | Do Not Call | boolean | `false` | No | Yes | Yes | When `true`, the Contact must not be called. Must be respected for TCPA compliance. |
| `EmailBouncedReason` | Email Bounced Reason | string | - | No | Yes | Yes | Reason the Contact's email bounced. |
| `EmailBouncedDate` | Email Bounced Date | datetime | - | No | Yes | Yes | Date and time when the email bounce was detected. |
| `IsEmailBounced` | Is Email Bounced | boolean | `false` | No | No | No | Read-only. Computed from EmailBouncedDate and EmailBouncedReason. |

---

## Data Quality and Enrichment

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Jigsaw` | Data.com Key | string | 20 | No | Yes | Yes | Reference key for Data.com (formerly Jigsaw) matching. |
| `JigsawContactId` | Jigsaw Contact ID | string | 20 | No | No | No | Read-only. Data.com Contact identifier. |
| `CleanStatus` | Clean Status | picklist | 40 | No | Yes | Yes | Data.com Clean status. See picklist values below. |
| `IndividualId` | Individual ID | reference | 18 | No | Yes | Yes | Lookup to the Individual record for data privacy/protection features (GDPR, CCPA). |

### CleanStatus Picklist Values

| Value | Active | Description |
|---|---|---|
| `Matched` | Yes | Record matched to a Data.com record. |
| `Different` | Yes | Record matched but has different field values. |
| `Acknowledged` | Yes | User acknowledged the differences. |
| `NotFound` | Yes | No matching record found in Data.com. |
| `Inactive` | Yes | The matched Data.com record is inactive. |
| `Pending` | Yes | Record is pending clean comparison. |
| `SelectMatch` | Yes | Multiple potential matches found; user must select. |
| `Skipped` | Yes | Record was skipped during the clean process. |

---

## Custom Fields (Standard Org Defaults)

These custom fields are commonly found in default Salesforce orgs (e.g., Developer Edition, Trailhead Playgrounds).

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Level__c` | Level | picklist | 255 | No | Yes | Yes | Contact engagement or priority level. Values: Primary, Secondary, Tertiary. |
| `Languages__c` | Languages | string | 100 | No | Yes | Yes | Languages spoken by the Contact. Free-text, comma-separated. |

---

## System Fields

| Field API Name | Label | Type | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|
| `OwnerId` | Owner ID | reference | Yes | Yes | Yes | User or Queue that owns the record. Defaults to creating user. |
| `CreatedDate` | Created Date | datetime | Yes | No | No | Timestamp of record creation. ISO 8601. |
| `CreatedById` | Created By ID | reference | Yes | No | No | User who created the record. |
| `LastModifiedDate` | Last Modified Date | datetime | Yes | No | No | Timestamp of last modification. |
| `LastModifiedById` | Last Modified By ID | reference | Yes | No | No | User who last modified the record. |
| `SystemModstamp` | System Modstamp | datetime | Yes | No | No | System modification timestamp. May differ from LastModifiedDate for system-initiated changes. |
| `LastActivityDate` | Last Activity | date | No | No | No | Date of the last task or event on this record. |
| `LastCURequestDate` | Last Stay-in-Touch Request Date | datetime | No | No | No | When the last Stay-in-Touch request was sent. |
| `LastCUUpdateDate` | Last Stay-in-Touch Save Date | datetime | No | No | No | When the Contact last responded to a Stay-in-Touch request. |
| `LastViewedDate` | Last Viewed Date | datetime | No | No | No | When the current user last viewed this record. |
| `LastReferencedDate` | Last Referenced Date | datetime | No | No | No | When the current user last referenced this record. |

---

## Key Relationships

| Relationship | Related Object | Type | Description |
|---|---|---|---|
| `Account` | Account | Lookup (Many-to-One) | The organization the Contact belongs to. |
| `ReportsTo` | Contact | Self-Lookup | The Contact this person reports to. |
| `Owner` | User / Group | Lookup | The record owner. |
| `Individual` | Individual | Lookup | Data privacy record for consent management. |
| `CreatedBy` | User | Lookup | User who created the record. |
| `LastModifiedBy` | User | Lookup | User who last modified the record. |
| `Opportunities` | OpportunityContactRole | Child | Opportunities associated via Contact Roles. |
| `Cases` | Case | Child | Cases filed by or for this Contact. |
| `Tasks` | Task | Child | Activities (tasks) related to this Contact. |
| `Events` | Event | Child | Activities (events) related to this Contact. |
| `CampaignMembers` | CampaignMember | Child | Campaign memberships for this Contact. |

---

## SOQL Query Examples

### Basic Contact Query
```sql
SELECT Id, FirstName, LastName, Email, Phone, AccountId
FROM Contact
WHERE AccountId != null
ORDER BY LastName ASC
LIMIT 100
```

### Contact with Account Information
```sql
SELECT Id, Name, Email, Title, Department,
       Account.Name, Account.Industry
FROM Contact
WHERE Account.Industry = 'Technology'
```

### Contacts with Communication Preferences
```sql
SELECT Id, Name, Email, HasOptedOutOfEmail, DoNotCall, HasOptedOutOfFax
FROM Contact
WHERE HasOptedOutOfEmail = false AND DoNotCall = false
```

### Recently Modified Contacts
```sql
SELECT Id, Name, LastModifiedDate, LastModifiedBy.Name
FROM Contact
WHERE LastModifiedDate = LAST_N_DAYS:7
ORDER BY LastModifiedDate DESC
```

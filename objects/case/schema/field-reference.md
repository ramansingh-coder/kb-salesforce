# Salesforce Case Object - Field Reference

## Overview

The Case object represents a customer support issue or request. Cases are fundamental to Salesforce Service Cloud and are used to track and resolve customer inquiries, problems, and feedback. The Case object supports features such as escalation rules, assignment rules, auto-response rules, entitlement management, and SLA tracking.

**API Name:** `Case`
**Key Prefix:** `500`
**Label:** Case / Cases

---

## Identity Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Id` | Case ID | id | 18 | Yes | No | No | System-generated unique 18-character Salesforce ID with key prefix `500`. |
| `CaseNumber` | Case Number | string (autonumber) | 30 | No | No | No | Auto-generated unique case number. Read-only. Format is configurable by administrator. |

---

## Relationship Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | References | Description |
|---|---|---|---|---|---|---|---|---|
| `ContactId` | Contact ID | reference | 18 | No | Yes | Yes | Contact | Associated contact. When set, auto-populates ContactPhone, ContactMobile, ContactEmail, ContactFax. |
| `AccountId` | Account ID | reference | 18 | No | Yes | Yes | Account | Associated account. Can be auto-populated from Contact's AccountId. |
| `AssetId` | Asset ID | reference | 18 | No | Yes | Yes | Asset | Associated customer asset related to the support issue. |
| `BusinessHoursId` | Business Hours ID | reference | 18 | No | Yes | Yes | BusinessHours | Business hours used for escalation rules and milestones. Defaults to org default. |
| `ParentId` | Parent Case ID | reference | 18 | No | Yes | Yes | Case | Parent case for case hierarchy. Cannot reference itself. |
| `OwnerId` | Owner ID | reference | 18 | Yes | Yes | Yes | User, Group | User or queue that owns this case. Defaults to creating user. |
| `EntitlementId` | Entitlement ID | reference | 18 | No | Yes | Yes | Entitlement | Entitlement governing SLA milestones. Requires Entitlement Management. |
| `ServiceContractId` | Service Contract ID | reference | 18 | No | Yes | Yes | ServiceContract | Associated service contract. Requires Entitlement Management. |
| `MasterRecordId` | Master Record ID | reference | 18 | No | No | No | Case | Master record ID if this case was merged. Available via queryAll(). |

---

## Supplied Fields (Web-to-Case / Email-to-Case)

These fields capture information from external submitters who may not have a corresponding Contact record.

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `SuppliedName` | Name | string | 80 | No | Yes | Yes | Name of the person who submitted the case. |
| `SuppliedEmail` | Email Address | email | 80 | No | Yes | Yes | Email address of the case submitter. |
| `SuppliedPhone` | Phone | string | 40 | No | Yes | Yes | Phone number of the case submitter. |
| `SuppliedCompany` | Company | string | 80 | No | Yes | Yes | Company name of the case submitter. |

---

## Classification Fields

### Type
| Value | Active | Default |
|---|---|---|
| Mechanical | Yes | No |
| Electrical | Yes | No |
| Electronic | Yes | No |
| Structural | Yes | No |
| Other | Yes | No |

**Type:** picklist
**Max Length:** 255
**Required:** No
**Description:** Categorizes the nature of the support issue. Values are customizable by the administrator.

---

### Status
| Value | Active | Default | Closed Category |
|---|---|---|---|
| New | Yes | **Yes** | No |
| Working | Yes | No | No |
| Escalated | Yes | No | No |
| Closed | Yes | No | **Yes** |

**Type:** picklist
**Max Length:** 255
**Required:** No (defaults to "New")
**Description:** Current lifecycle state of the case. The `IsClosed` field is automatically derived from whether the status value belongs to the "Closed" category. When a status in the Closed category is selected, `ClosedDate` is automatically populated.

---

### Reason
| Value | Active | Default |
|---|---|---|
| Installation | Yes | No |
| Equipment Complexity | Yes | No |
| Performance | Yes | No |
| Breakdown | Yes | No |
| Equipment Design | Yes | No |
| Feedback | Yes | No |
| Other | Yes | No |

**Type:** picklist
**Max Length:** 255
**Required:** No
**Description:** Explains why the case was opened. Values are customizable by the administrator.

---

### Origin
| Value | Active | Default |
|---|---|---|
| Email | Yes | No |
| Phone | Yes | No |
| Web | Yes | No |

**Type:** picklist
**Max Length:** 255
**Required:** No
**Description:** Channel from which the case was created. Values are customizable by the administrator.

---

### Priority
| Value | Active | Default |
|---|---|---|
| High | Yes | No |
| Medium | Yes | **Yes** |
| Low | Yes | No |

**Type:** picklist
**Max Length:** 255
**Required:** No (defaults to "Medium")
**Description:** Urgency level of the case. Drives escalation rules and SLA response/resolution targets. Values are customizable by the administrator.

---

## Text Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Subject` | Subject | string | 255 | No | Yes | Yes | Brief title or summary of the case. Used as primary display text. |
| `Description` | Description | textarea | 32,000 | No | Yes | Yes | Full detailed description of the case issue. |
| `Comments` | Internal Comments | textarea | 4,000 | No | Yes | Yes | Internal-only comments. Not visible to portal users by default. |

---

## Contact-Derived Fields (Read-Only)

These fields are automatically populated from the associated Contact record when `ContactId` is set.

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `ContactPhone` | Contact Phone | phone | 40 | No | No | No | Phone number from the associated Contact. |
| `ContactMobile` | Contact Mobile | phone | 40 | No | No | No | Mobile number from the associated Contact. |
| `ContactEmail` | Contact Email | email | 80 | No | No | No | Email address from the associated Contact. |
| `ContactFax` | Contact Fax | phone | 40 | No | No | No | Fax number from the associated Contact. |

---

## Status / Boolean Fields

| Field API Name | Label | Type | Required | Createable | Updateable | Default | Description |
|---|---|---|---|---|---|---|---|
| `IsClosed` | Closed | boolean | No | No | No | false | Derived from Status picklist category mapping. Read-only. |
| `IsEscalated` | Escalated | boolean | No | Yes | Yes | false | Whether the case has been escalated. Set manually or via rules. |
| `IsDeleted` | Deleted | boolean | No | No | No | false | Whether the record is in the Recycle Bin. Available via queryAll(). |
| `IsStopped` | Stopped | boolean | No | Yes | Yes | false | Whether the entitlement milestone timer is paused. |

---

## Date / Time Fields

| Field API Name | Label | Type | Required | Createable | Updateable | Nullable | Description |
|---|---|---|---|---|---|---|---|
| `ClosedDate` | Closed Date | datetime | No | No | No | Yes | Timestamp when case was closed. Auto-set when Status enters Closed category. |
| `SlaStartDate` | SLA Start Date | datetime | No | Yes | Yes | Yes | When the SLA timer started. Can be manually overridden. |
| `SlaExitDate` | SLA Exit Date | datetime | No | No | No | Yes | When the case exited the entitlement process. Read-only. |
| `StopStartDate` | Stopped Since | datetime | No | No | No | Yes | When the milestone timer was paused. Set when IsStopped = true. Read-only. |
| `CreatedDate` | Created Date | datetime | No | No | No | No | Record creation timestamp. System-generated. |
| `LastModifiedDate` | Last Modified Date | datetime | No | No | No | No | Last user modification timestamp. System-generated. |
| `SystemModstamp` | System Modstamp | datetime | No | No | No | No | Last modification timestamp including automated processes. |
| `LastViewedDate` | Last Viewed Date | datetime | No | No | No | Yes | When current user last viewed this record. |
| `LastReferencedDate` | Last Referenced Date | datetime | No | No | No | Yes | When current user last referenced this record. |

---

## SLA / Entitlement Fields

### MilestoneStatus
| Value | Active | Default | Description |
|---|---|---|---|
| Compliant | Yes | No | All milestones have been met on time. |
| Open Violation | Yes | No | An active milestone is past its due date. |
| Closed Violation | Yes | No | A milestone was violated but has since been completed. |

**Type:** picklist (read-only)
**Max Length:** 30
**Description:** Status of the most urgent milestone on the case. Requires Entitlement Management to be enabled.

---

## Audit Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `CreatedDate` | Created Date | datetime | - | No | No | No | ISO 8601 timestamp when the record was created. |
| `CreatedById` | Created By ID | reference | 18 | No | No | No | User who created the record. References User. |
| `LastModifiedDate` | Last Modified Date | datetime | - | No | No | No | ISO 8601 timestamp of last user modification. |
| `LastModifiedById` | Last Modified By ID | reference | 18 | No | No | No | User who last modified the record. References User. |
| `SystemModstamp` | System Modstamp | datetime | - | No | No | No | ISO 8601 timestamp including automated modifications. |

---

## Notes

1. **CaseNumber** is auto-generated and cannot be set or updated via API. The format is configurable in Salesforce Setup.
2. **IsClosed** and **ClosedDate** are system-controlled based on the Status field's category mapping. Do not attempt to set these directly.
3. **Contact-derived fields** (ContactPhone, ContactMobile, ContactEmail, ContactFax) are automatically populated and updated when the ContactId changes. They cannot be set independently.
4. **Supplied* fields** are intended for Web-to-Case and Email-to-Case scenarios where the submitter may not be a known Contact.
5. **Entitlement/SLA fields** (EntitlementId, ServiceContractId, SlaStartDate, SlaExitDate, IsStopped, StopStartDate, MilestoneStatus) require Entitlement Management to be enabled in the organization.
6. **OwnerId** can reference either a User or a Queue (Group). Assignment rules may automatically change ownership upon case creation or update.
7. All picklist values shown are standard defaults. Administrators can add, remove, or rename values to match organizational requirements.

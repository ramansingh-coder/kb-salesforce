# CDM JSON to Salesforce Case - Field Mapping

## Overview

This document describes the field mapping from the Common Data Model (CDM) JSON format to the Salesforce Case object. This mapping is used when creating or updating Case records in Salesforce via the REST or Bulk API.

---

## Field Mapping Table

| CDM Field | Salesforce Field | Type | Writable | Default | Notes |
|---|---|---|---|---|---|
| `id` | `Id` | id | Update only | Auto-generated | Used for update/upsert operations. Omit on create. |
| `case_number` | `CaseNumber` | string | **Read-only** | Auto-generated | Cannot be set via API. Auto-generated autonumber. |
| `contact_id` | `ContactId` | reference | Yes | null | Must be a valid Contact ID. Auto-populates contact-derived fields. |
| `account_id` | `AccountId` | reference | Yes | null | Must be a valid Account ID. May auto-populate from Contact. |
| `asset_id` | `AssetId` | reference | Yes | null | Must be a valid Asset ID. |
| `parent_case_id` | `ParentId` | reference | Yes | null | Must be a valid Case ID. Cannot self-reference. |
| `supplied_name` | `SuppliedName` | string | Yes | null | Max 80 chars. For Web-to-Case / Email-to-Case. |
| `supplied_email` | `SuppliedEmail` | email | Yes | null | Max 80 chars. Must be valid email format. |
| `supplied_phone` | `SuppliedPhone` | string | Yes | null | Max 40 chars. |
| `supplied_company` | `SuppliedCompany` | string | Yes | null | Max 80 chars. |
| `case_type` | `Type` | picklist | Yes | null | Values: Mechanical, Electrical, Electronic, Structural, Other |
| `status` | `Status` | picklist | Yes | New | Values: New, Working, Escalated, Closed |
| `reason` | `Reason` | picklist | Yes | null | Values: Installation, Equipment Complexity, Performance, Breakdown, Equipment Design, Feedback, Other |
| `origin` | `Origin` | picklist | Yes | null | Values: Email, Phone, Web |
| `subject` | `Subject` | string | Yes | null | Max 255 chars. |
| `priority` | `Priority` | picklist | Yes | Medium | Values: High, Medium, Low |
| `description` | `Description` | textarea | Yes | null | Max 32,000 chars. |
| `is_closed` | `IsClosed` | boolean | **Read-only** | false | Derived from Status. Do not include in payloads. |
| `closed_date` | `ClosedDate` | datetime | **Read-only** | null | Auto-set when Status transitions to Closed category. |
| `is_escalated` | `IsEscalated` | boolean | Yes | false | Set to true to escalate. |
| `owner_id` | `OwnerId` | reference | Yes | Current user | Must be a valid User or Queue ID. |
| `comments` | `Comments` | textarea | Yes | null | Max 4,000 chars. Internal only. |
| `entitlement_id` | `EntitlementId` | reference | Yes | null | Must be a valid Entitlement ID. Requires Entitlement Management. |
| `service_contract_id` | `ServiceContractId` | reference | Yes | null | Must be a valid ServiceContract ID. Requires Entitlement Management. |
| `sla_start_date` | `SlaStartDate` | datetime | Yes | null | ISO 8601 format. Overrides automatic SLA start. |
| `sla_exit_date` | `SlaExitDate` | datetime | **Read-only** | null | Auto-set by entitlement process. Do not include in payloads. |
| `milestone_status` | `MilestoneStatus` | picklist | **Read-only** | null | System-calculated. Do not include in payloads. |
| `created_at` | `CreatedDate` | datetime | **Read-only** | Auto-generated | System-generated timestamp. |
| `updated_at` | `LastModifiedDate` | datetime | **Read-only** | Auto-generated | System-generated timestamp. |

---

## Fields Not Mapped (Salesforce Only)

The following Salesforce Case fields are not part of the CDM and are excluded from this mapping:

| Salesforce Field | Reason |
|---|---|
| `BusinessHoursId` | Operational configuration field. Set via org defaults or case-specific overrides. |
| `IsDeleted` | System Recycle Bin tracking. Not applicable to create/update operations. |
| `MasterRecordId` | Merge tracking field. Read-only, available via queryAll(). |
| `SystemModstamp` | Internal system timestamp. Read-only. |
| `ContactPhone` | Auto-populated from ContactId. Read-only. |
| `ContactMobile` | Auto-populated from ContactId. Read-only. |
| `ContactEmail` | Auto-populated from ContactId. Read-only. |
| `ContactFax` | Auto-populated from ContactId. Read-only. |
| `LastViewedDate` | User-specific UI tracking. Not relevant for integration. |
| `LastReferencedDate` | User-specific UI tracking. Not relevant for integration. |
| `IsStopped` | Entitlement pause control. Managed separately if needed. |
| `StopStartDate` | Entitlement pause timestamp. Read-only. |
| `CreatedById` | Audit field. Read-only. |
| `LastModifiedById` | Audit field. Read-only. |

---

## Transformation Rules

### Field Name Mapping
- CDM `case_type` maps to Salesforce `Type`. The rename avoids conflicts with reserved keywords in programming languages and databases.

### Data Type Conversions
- **Datetime fields**: CDM uses ISO 8601 format (`2024-03-15T14:30:00.000Z`). Salesforce accepts this format natively.
- **Boolean fields**: CDM uses `true`/`false`. Salesforce accepts these as-is.
- **Reference fields**: CDM uses 18-character Salesforce IDs. Both 15-character and 18-character IDs are accepted by Salesforce.

### Default Values
- `Status` defaults to `"New"` if not provided on create.
- `Priority` defaults to `"Medium"` if not provided on create.
- `OwnerId` defaults to the API user's ID if not provided on create.
- `IsEscalated` defaults to `false` if not provided.

### Read-Only Field Handling
- Read-only fields (`case_number`, `is_closed`, `closed_date`, `sla_exit_date`, `milestone_status`, `created_at`, `updated_at`) should be stripped from create and update payloads before sending to Salesforce.
- Sending read-only fields in a create or update request will result in an API error.

---

## Example: Create Payload Transformation

**CDM Input:**
```json
{
  "contact_id": "003B0000001oVx5IAE",
  "account_id": "001B0000003oHN2IAM",
  "case_type": "Electronic",
  "status": "New",
  "origin": "Email",
  "subject": "Intermittent power failure on Unit #4572",
  "priority": "High",
  "description": "Customer reports intermittent power failures during peak load."
}
```

**Salesforce Output:**
```json
{
  "ContactId": "003B0000001oVx5IAE",
  "AccountId": "001B0000003oHN2IAM",
  "Type": "Electronic",
  "Status": "New",
  "Origin": "Email",
  "Subject": "Intermittent power failure on Unit #4572",
  "Priority": "High",
  "Description": "Customer reports intermittent power failures during peak load."
}
```

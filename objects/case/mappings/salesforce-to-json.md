# Salesforce Case to CDM JSON - Field Mapping

## Overview

This document describes the field mapping from the Salesforce Case object to the Common Data Model (CDM) JSON format. This mapping is used when reading, exporting, or synchronizing Case records from Salesforce to external systems.

---

## Field Mapping Table

| Salesforce Field | CDM Field | Type | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `id` | id | No | 18-character Salesforce ID. Always present. |
| `CaseNumber` | `case_number` | string | No | Auto-generated. Always present. |
| `ContactId` | `contact_id` | reference | Yes | Null if no contact is associated. |
| `AccountId` | `account_id` | reference | Yes | Null if no account is associated. |
| `AssetId` | `asset_id` | reference | Yes | Null if no asset is associated. |
| `ParentId` | `parent_case_id` | reference | Yes | Null if no parent case (top-level case). |
| `SuppliedName` | `supplied_name` | string | Yes | Populated via Web-to-Case / Email-to-Case. |
| `SuppliedEmail` | `supplied_email` | email | Yes | Populated via Web-to-Case / Email-to-Case. |
| `SuppliedPhone` | `supplied_phone` | string | Yes | Populated via Web-to-Case. |
| `SuppliedCompany` | `supplied_company` | string | Yes | Populated via Web-to-Case. |
| `Type` | `case_type` | picklist | Yes | Renamed to avoid reserved keyword conflicts. |
| `Status` | `status` | picklist | Yes | Standard values: New, Working, Escalated, Closed. |
| `Reason` | `reason` | picklist | Yes | Standard values: Installation, Equipment Complexity, Performance, Breakdown, Equipment Design, Feedback, Other. |
| `Origin` | `origin` | picklist | Yes | Standard values: Email, Phone, Web. |
| `Subject` | `subject` | string | Yes | Brief case title. |
| `Priority` | `priority` | picklist | Yes | Standard values: High, Medium, Low. |
| `Description` | `description` | textarea | Yes | Full case description. Up to 32,000 chars. |
| `IsClosed` | `is_closed` | boolean | No | Derived from Status. Always present. |
| `ClosedDate` | `closed_date` | datetime | Yes | Null if case is open. ISO 8601 format. |
| `IsEscalated` | `is_escalated` | boolean | No | Always present. Defaults to false. |
| `OwnerId` | `owner_id` | reference | No | User or Queue ID. Always present. |
| `Comments` | `comments` | textarea | Yes | Internal comments. Up to 4,000 chars. |
| `EntitlementId` | `entitlement_id` | reference | Yes | Requires Entitlement Management. |
| `ServiceContractId` | `service_contract_id` | reference | Yes | Requires Entitlement Management. |
| `SlaStartDate` | `sla_start_date` | datetime | Yes | ISO 8601 format. |
| `SlaExitDate` | `sla_exit_date` | datetime | Yes | ISO 8601 format. |
| `MilestoneStatus` | `milestone_status` | picklist | Yes | Values: Compliant, Open Violation, Closed Violation. |
| `CreatedDate` | `created_at` | datetime | No | ISO 8601 format. Always present. |
| `LastModifiedDate` | `updated_at` | datetime | No | ISO 8601 format. Always present. |

---

## Excluded Salesforce Fields

The following Salesforce Case fields are intentionally excluded from the CDM mapping:

| Salesforce Field | Type | Reason for Exclusion |
|---|---|---|
| `BusinessHoursId` | reference | Operational configuration. Not relevant to data export. |
| `IsDeleted` | boolean | Recycle Bin indicator. Filtered out in standard SOQL queries. |
| `MasterRecordId` | reference | Merge tracking. Only available via queryAll(). |
| `SystemModstamp` | datetime | Internal system timestamp. `LastModifiedDate` mapped to `updated_at` instead. |
| `ContactPhone` | phone | Derived from Contact record. Retrieve via Contact mapping. |
| `ContactMobile` | phone | Derived from Contact record. Retrieve via Contact mapping. |
| `ContactEmail` | email | Derived from Contact record. Retrieve via Contact mapping. |
| `ContactFax` | phone | Derived from Contact record. Retrieve via Contact mapping. |
| `LastViewedDate` | datetime | User-specific UI tracking. Not relevant for data integration. |
| `LastReferencedDate` | datetime | User-specific UI tracking. Not relevant for data integration. |
| `IsStopped` | boolean | Entitlement operational control. Separate mapping if needed. |
| `StopStartDate` | datetime | Entitlement operational timestamp. Separate mapping if needed. |
| `CreatedById` | reference | Audit field. Include via extended audit mapping if required. |
| `LastModifiedById` | reference | Audit field. Include via extended audit mapping if required. |

---

## Transformation Rules

### Field Naming Convention
- Salesforce PascalCase fields are converted to snake_case in CDM.
- `Type` is renamed to `case_type` to avoid reserved keyword conflicts across programming languages and databases.

### Data Type Handling

| Salesforce Type | CDM Type | Conversion Notes |
|---|---|---|
| `id` | `string` | Preserved as 18-character string. |
| `string` | `string` | Direct mapping. |
| `textarea` | `string` | Direct mapping. Newlines preserved. |
| `email` | `string` | Direct mapping. Email format preserved. |
| `phone` | `string` | Direct mapping. No format normalization. |
| `boolean` | `boolean` | `true`/`false` values preserved. |
| `datetime` | `string` | ISO 8601 format: `YYYY-MM-DDTHH:mm:ss.sssZ`. |
| `picklist` | `string` | Picklist API value preserved as string. |
| `reference` | `string` | 18-character Salesforce ID preserved as string. |

### Null Handling
- Salesforce `null` values are preserved as `null` in CDM JSON output.
- Empty strings (`""`) in Salesforce may be returned as `null` depending on the field type.
- Boolean fields never return null; they always return `true` or `false`.

### DateTime Format
- All datetime fields use ISO 8601 format: `2024-03-15T14:30:00.000+0000`
- The timezone offset from Salesforce is preserved. For UTC normalization, consumers should convert on their end.

---

## SOQL Query for Full CDM Export

```sql
SELECT
    Id,
    CaseNumber,
    ContactId,
    AccountId,
    AssetId,
    ParentId,
    SuppliedName,
    SuppliedEmail,
    SuppliedPhone,
    SuppliedCompany,
    Type,
    Status,
    Reason,
    Origin,
    Subject,
    Priority,
    Description,
    IsClosed,
    ClosedDate,
    IsEscalated,
    OwnerId,
    Comments,
    EntitlementId,
    ServiceContractId,
    SlaStartDate,
    SlaExitDate,
    MilestoneStatus,
    CreatedDate,
    LastModifiedDate
FROM Case
WHERE IsDeleted = false
ORDER BY CaseNumber ASC
```

---

## Example: Salesforce to CDM Transformation

**Salesforce Record:**
```json
{
  "Id": "500B0000003lG1XIAU",
  "CaseNumber": "00001026",
  "ContactId": "003B0000001oVx5IAE",
  "AccountId": "001B0000003oHN2IAM",
  "AssetId": null,
  "ParentId": null,
  "SuppliedName": null,
  "SuppliedEmail": null,
  "SuppliedPhone": null,
  "SuppliedCompany": null,
  "Type": "Electronic",
  "Status": "Working",
  "Reason": "Performance",
  "Origin": "Email",
  "Subject": "Intermittent power failure on Unit #4572",
  "Priority": "High",
  "Description": "Customer reports intermittent power failures during peak load operations.",
  "IsClosed": false,
  "ClosedDate": null,
  "IsEscalated": false,
  "OwnerId": "005B0000003TOI4IAO",
  "Comments": "Firmware version confirmed. Scheduling on-site inspection.",
  "EntitlementId": "550B00000008gSYIAY",
  "ServiceContractId": null,
  "SlaStartDate": "2024-03-10T08:00:00.000+0000",
  "SlaExitDate": null,
  "MilestoneStatus": "Compliant",
  "CreatedDate": "2024-03-10T08:00:00.000+0000",
  "LastModifiedDate": "2024-03-12T16:45:00.000+0000"
}
```

**CDM Output:**
```json
{
  "id": "500B0000003lG1XIAU",
  "case_number": "00001026",
  "contact_id": "003B0000001oVx5IAE",
  "account_id": "001B0000003oHN2IAM",
  "asset_id": null,
  "parent_case_id": null,
  "supplied_name": null,
  "supplied_email": null,
  "supplied_phone": null,
  "supplied_company": null,
  "case_type": "Electronic",
  "status": "Working",
  "reason": "Performance",
  "origin": "Email",
  "subject": "Intermittent power failure on Unit #4572",
  "priority": "High",
  "description": "Customer reports intermittent power failures during peak load operations.",
  "is_closed": false,
  "closed_date": null,
  "is_escalated": false,
  "owner_id": "005B0000003TOI4IAO",
  "comments": "Firmware version confirmed. Scheduling on-site inspection.",
  "entitlement_id": "550B00000008gSYIAY",
  "service_contract_id": null,
  "sla_start_date": "2024-03-10T08:00:00.000+0000",
  "sla_exit_date": null,
  "milestone_status": "Compliant",
  "created_at": "2024-03-10T08:00:00.000+0000",
  "updated_at": "2024-03-12T16:45:00.000+0000"
}
```

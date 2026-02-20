# Contract Mapping Notes - Edge Cases and Special Considerations

> This document covers edge cases, special behaviors, and important considerations when mapping Contract data between Salesforce and the Common Data Model (CDM).

---

## 1. Status Lifecycle

The Contract object has a specific status lifecycle that must be respected during data mapping and synchronization.

### Status Transitions

```
Draft --> InApproval --> Activated --> Terminated
  |                        |
  |                        +--> Expired (automatic)
  |
  +--> Activated (direct, if approval not required)
```

### Key Rules

- **Default State**: All new contracts start in `Draft` status.
- **Draft to InApproval**: Occurs when a contract is submitted for approval. Requires an active approval process to be configured in the org.
- **InApproval to Activated**: Occurs when the approval is granted. The contract can also be rejected, returning it to `Draft`.
- **Draft to Activated**: Possible if no approval process is required. Can be done via a direct Status update.
- **Activated to Terminated**: Manual termination. Can only be done programmatically or through specific admin actions.
- **Activated to Expired**: Automatic system transition when the current date passes `EndDate`.
- **No Backward Transitions**: Once a contract is `Activated`, it cannot be moved back to `Draft` or `InApproval`.
- **Terminal States**: `Terminated` and `Expired` are terminal -- no further transitions are possible.

### Status vs StatusCode

| Scenario | `Status` Value | `StatusCode` Value |
|---|---|---|
| New contract | `Draft` | `Draft` |
| Submitted for approval | `InApproval` | `InApproval` |
| Approved and activated | `Activated` | `Activated` |
| Manually terminated | `Activated` (unchanged) | `Terminated` |
| Naturally expired | `Activated` (unchanged) | `Expired` |

**Critical Note**: When reading contract status for the CDM, always use `StatusCode` as the source of truth. The `Status` field remains `Activated` even after the contract is terminated or expired.

---

## 2. AccountId Requirement

- `AccountId` is **required** for contract creation and **cannot be changed** after the record is created.
- If a CDM record needs to be associated with a different account, the existing contract must be cloned to a new record with the correct `AccountId`. The original contract should then be terminated or deactivated.
- When syncing from external systems, validate that the `AccountId` exists in Salesforce before attempting to create a Contract.

---

## 3. ContractTerm and EndDate Calculation

- `ContractTerm` is specified in **months** (not days or years).
- `EndDate` is a calculated field: `EndDate = StartDate + ContractTerm months`.
- `EndDate` is read-only and cannot be set directly via the API.
- If either `StartDate` or `ContractTerm` is null, `EndDate` will be null.
- The calculation uses calendar months. For example:
  - `StartDate = 2025-01-15`, `ContractTerm = 12` results in `EndDate = 2026-01-15`.
  - `StartDate = 2025-01-31`, `ContractTerm = 1` results in `EndDate = 2025-02-28` (end of February).
- When mapping from external systems that provide an explicit end date, calculate `ContractTerm` as the number of months between start and end dates and set `StartDate` and `ContractTerm`. Do not attempt to set `EndDate`.

---

## 4. Address Inheritance from Account

- When a Contract is **created**, Salesforce may automatically populate billing and shipping address fields from the associated Account's corresponding address fields.
- This inheritance occurs **only at creation time**. Subsequent changes to the Account's address are **not** propagated to existing Contracts.
- If address fields are explicitly provided during Contract creation, the provided values override the Account's address.
- When syncing from the CDM, if address fields are null/empty, be aware that Salesforce may still populate them from the Account. To keep them empty, explicitly set them to empty strings or null.

---

## 5. CompanySignedId and CustomerSignedId References

### CompanySignedId
- References a **User** record (not a Contact).
- Represents the internal company representative who signed the contract.
- The referenced User must be active in the org.

### CustomerSignedId
- References a **Contact** record (not a User).
- Represents the customer's representative who signed the contract.
- Best practice: the referenced Contact should be associated with the same Account as the Contract, though Salesforce does not strictly enforce this.

### Common Pitfall
- These two fields reference **different object types** (User vs Contact). Ensure mapping logic handles this correctly and does not interchange them.

---

## 6. ActivatedById and ActivatedDate Auto-Setting

- Both `ActivatedById` and `ActivatedDate` are **read-only** system fields.
- They are automatically populated when the contract's `Status` is changed to `Activated`.
- `ActivatedById` is set to the ID of the User who performed the activation.
- `ActivatedDate` is set to the exact datetime of the activation.
- These fields cannot be manually set or overridden via the API.
- Once set, these values are permanent and do not change even if the contract is later terminated.
- When mapping from external systems, these fields should be treated as read-only in the CDM and never included in create/update payloads to Salesforce.

---

## 7. Activated Contract Field Locking

Once a Contract reaches `Activated` status, most fields become read-only. This is a critical consideration for data synchronization.

### Fields That Remain Editable After Activation

| Field | Notes |
|---|---|
| `OwnerId` | Contract ownership can be transferred. |
| `OwnerExpirationNotice` | Notification preference can be updated. |
| `Description` | General notes can be updated. |
| `SpecialTerms` | Additional terms can be appended. |
| `Pricebook2Id` | Price book can be reassigned. |

### Fields That Become Read-Only After Activation

All other fields, including but not limited to:
- `StartDate`, `ContractTerm`
- All billing and shipping address fields
- `CompanySignedId`, `CompanySignedDate`
- `CustomerSignedId`, `CustomerSignedTitle`, `CustomerSignedDate`
- `Status` (partially -- can only transition to specific states)

### Mapping Implication
When updating an activated contract from the CDM, the mapping layer should filter out locked fields to avoid API errors. Implement a field filter based on the contract's current status.

---

## 8. OwnerExpirationNotice Data Type

- In Salesforce, this is a **string picklist** with values: `"15"`, `"30"`, `"45"`, `"60"`, `"90"`, `"120"`.
- In the CDM, this is an **integer**: `15`, `30`, `45`, `60`, `90`, `120`.
- Conversion is required in both directions:
  - **CDM to Salesforce**: Convert integer to string (e.g., `30` -> `"30"`).
  - **Salesforce to CDM**: Parse string to integer (e.g., `"30"` -> `30`).
- Null handling: if the Salesforce value is null, map to `null` in CDM (not `0`).

---

## 9. Date vs Datetime Fields

| Salesforce Type | CDM Format | Example | Fields |
|---|---|---|---|
| `date` | `YYYY-MM-DD` | `2025-01-15` | StartDate, EndDate, CompanySignedDate, CustomerSignedDate, LastActivityDate |
| `datetime` | `YYYY-MM-DDTHH:mm:ss.SSSZ` | `2025-01-15T14:30:00.000Z` | ActivatedDate, CreatedDate, LastModifiedDate, LastApprovedDate, SystemModstamp, LastViewedDate, LastReferencedDate |

- Salesforce `date` fields do not include time components. Map them as ISO 8601 date strings in the CDM.
- Salesforce `datetime` fields include time and timezone. Normalize to UTC (Z suffix) for the CDM.

---

## 10. Bulk API Considerations

- When using the Bulk API 2.0 for contract operations, the `AccountId` is required for every record in a create job.
- The `Status` field defaults to `Draft` if omitted in bulk create operations.
- Calculated fields (`EndDate`, `ContractNumber`) should never be included in bulk operation payloads.
- For bulk upserts, use `ContractNumber` or an external ID field as the match criteria. `Id` can also be used but requires Salesforce IDs.
- Address fields should be provided as flat fields (not nested objects) in bulk CSV payloads.

---

## 11. Timezone Handling

- `StartDate`, `EndDate`, `CompanySignedDate`, and `CustomerSignedDate` are date-only fields with no timezone component. They represent calendar dates.
- `ActivatedDate`, `CreatedDate`, and `LastModifiedDate` are datetime fields stored in UTC.
- When mapping from systems in different timezones, ensure date-only fields are not shifted by timezone conversion. For example, `2025-01-15` should remain `2025-01-15` regardless of timezone.

---

## 12. Null vs Empty String

- In Salesforce, setting a field to `null` clears it. Setting a text field to `""` (empty string) may be treated differently depending on the field type.
- For address fields, setting to `null` clears the value. Setting to `""` may also work but `null` is preferred for consistency.
- When mapping from CDM to Salesforce, treat both `null` and missing fields as "do not update" (for PATCH operations) or "use default/inherit" (for POST operations).

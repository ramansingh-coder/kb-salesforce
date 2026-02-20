# Salesforce Case - Business Rules and Validation Logic

## Overview

This document defines the business rules, validation constraints, and behavioral logic for the Salesforce Case object. These rules apply to both UI and API interactions unless otherwise noted. Organizations may have additional custom validation rules, triggers, and process automation that supplement these standard rules.

---

## 1. Status Transitions

### Standard Status Lifecycle

```
┌─────────┐     ┌─────────┐     ┌───────────┐     ┌────────┐
│   New    │────>│ Working │────>│ Escalated │────>│ Closed │
└─────────┘     └─────────┘     └───────────┘     └────────┘
     │               │               │                  │
     │               │               │                  │
     └───────────────┴───────────────┴──── Closed ──────┘
                                                        │
                                          ┌─────────────┘
                                          │ (Reopen)
                                          v
                                     ┌─────────┐
                                     │ Working │
                                     └─────────┘
```

### Transition Rules

| From Status | Allowed Transitions | Notes |
|---|---|---|
| New | Working, Escalated, Closed | Standard forward transitions. |
| Working | Escalated, Closed, New | Can escalate, close, or reset to New. |
| Escalated | Working, Closed | Can de-escalate or close. |
| Closed | Working, New | Reopening a case. IsClosed resets to false, ClosedDate is cleared. |

### Key Behaviors

1. **Default Status**: New cases default to `Status = "New"` unless explicitly set otherwise during creation.
2. **IsClosed Derivation**: The `IsClosed` field is automatically set based on the Status field's category mapping:
   - Status in "New" or "Open" category: `IsClosed = false`
   - Status in "Closed" category: `IsClosed = true`
3. **ClosedDate Population**: When Status transitions to a "Closed" category value:
   - `ClosedDate` is automatically set to the current timestamp.
   - The timestamp reflects the server time, not the client time.
4. **ClosedDate Clearing**: When Status transitions from a "Closed" category back to a "New" or "Open" category:
   - `ClosedDate` is automatically cleared (set to null).
   - `IsClosed` reverts to false.
5. **Custom Statuses**: Administrators may add custom status values. Each custom status must be mapped to a category (New, Open, or Closed). Custom transition rules may be enforced via validation rules or Apex triggers.

### Validation Recommendations

```
RULE: Status values must match an active picklist value.
ERROR: INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST
MESSAGE: "Case Status: bad value for restricted picklist field: {value}"
```

---

## 2. Escalation Rules

### Automatic Escalation

Salesforce escalation rules automatically process cases based on configurable criteria. Rules are evaluated on a schedule (configurable interval, typically every 30 minutes).

### Standard Escalation Criteria

| Criteria | Description |
|---|---|
| Case Age | Time elapsed since case creation (CreatedDate). |
| Last Modified Age | Time elapsed since last modification (LastModifiedDate). |
| Priority | Cases with specific priority levels (e.g., High priority cases not resolved within SLA). |
| Status | Cases in specific statuses (e.g., cases still in "New" after a threshold). |
| Owner | Cases assigned to specific users or queues. |

### Escalation Actions

When escalation criteria are met, the following actions can be configured:

1. **Reassign Owner**: Change `OwnerId` to a specified User or Queue.
2. **Set IsEscalated**: Set `IsEscalated = true`.
3. **Send Notification**: Email notifications to the case owner, specified users, or distribution lists.

### Business Rules for Escalation

| Rule | Description |
|---|---|
| Escalation rules only fire for cases where `IsClosed = false`. | Closed cases are not evaluated by escalation rules. |
| Escalation rules respect Business Hours. | Case age is calculated based on the case's Business Hours, not wall-clock time. |
| Only one escalation rule can be active at a time. | Multiple rule entries within the active rule are evaluated in order. |
| API-created cases are subject to escalation rules. | Unless the case is immediately set to a status that bypasses the rule criteria. |
| `IsEscalated` does not automatically reset. | Once set to `true`, it remains `true` unless explicitly set back to `false`. |

---

## 3. SLA Compliance and Entitlement Management

### Entitlement Verification

| Rule | Description |
|---|---|
| Entitlement must be active. | An expired or inactive Entitlement cannot be associated with a case. |
| Entitlement must match the Account or Contact. | The Entitlement's Account must match the case's Account (or the Contact's Account). |
| Entitlement type determines milestones. | The associated Entitlement Process defines which milestones apply. |

### Milestone Processing

| Rule | Description |
|---|---|
| Milestones are calculated from `SlaStartDate`. | If SlaStartDate is not set, it defaults to the case's CreatedDate when an entitlement is applied. |
| Milestones respect Business Hours. | Elapsed time is calculated using the case's BusinessHoursId, excluding non-business hours. |
| `MilestoneStatus` is system-calculated. | Cannot be set via API. Reflects the most urgent milestone status on the case. |
| Milestone violations trigger actions. | Configurable actions include email notifications, field updates, and Apex triggers. |

### SLA Timer Control

| Rule | Description |
|---|---|
| Setting `IsStopped = true` pauses the milestone timer. | Used when waiting on the customer. `StopStartDate` is auto-set to the current timestamp. |
| Setting `IsStopped = false` resumes the timer. | `StopStartDate` is cleared. Paused time is excluded from SLA calculations. |
| `SlaExitDate` is auto-populated on case closure. | Set when the case exits the entitlement process (typically upon closure). |
| Changing `EntitlementId` may reset milestones. | The new entitlement's process replaces the previous one. Milestone history is preserved. |

### SLA Compliance Calculation

```
Effective SLA Time = (Current Time - SlaStartDate) - (Total Stopped Time)
                     (calculated within Business Hours only)

Compliance: Effective SLA Time <= Milestone Target Time
Violation:  Effective SLA Time > Milestone Target Time
```

---

## 4. Parent Case Rules

### Self-Reference Prevention

| Rule | Validation |
|---|---|
| A case cannot be its own parent. | `ParentId != Id` |
| Error Code | `INVALID_FIELD_FOR_INSERT_UPDATE` |
| Error Message | "A case cannot be its own parent." |

### Hierarchy Rules

| Rule | Description |
|---|---|
| No circular references. | Case A cannot reference Case B as parent if Case B (directly or indirectly) references Case A as parent. |
| Maximum hierarchy depth. | Configurable in Setup. Default is typically 5 levels. Exceeding the depth limit produces an error. |
| Parent must exist. | `ParentId` must reference a valid, existing Case record. |
| Deleting a parent does not cascade. | Child cases retain their `ParentId` value, which becomes an orphaned reference. |
| Closing a parent does not close children. | Child cases maintain their own independent lifecycle. |

### Hierarchy Best Practices

- Use parent-child relationships to group related cases (e.g., a master problem case with individual incident cases).
- Roll-up summary fields and reports can aggregate child case metrics to the parent.
- Consider using case hierarchy reports to monitor multi-level case structures.

---

## 5. Closed Case Restrictions

### Standard Restrictions

| Rule | Description |
|---|---|
| Closed cases cannot be edited (UI). | By default, the Salesforce UI prevents editing of closed cases unless the user's profile has the "Edit Closed Cases" permission. |
| Closed cases can be updated via API. | The API does not enforce the "closed case" edit restriction by default. Status can be changed back to an open value. |
| Closed cases are excluded from escalation. | Escalation rules do not evaluate cases with `IsClosed = true`. |
| Closed cases stop SLA timers. | When a case reaches a "Closed" status, the entitlement process exits and `SlaExitDate` is populated. |
| Closed cases can be reopened. | Setting Status to a non-Closed value reopens the case, clearing `ClosedDate` and resetting `IsClosed`. |

### Configurable Restrictions

Organizations may configure additional restrictions via:

1. **Validation Rules**: Prevent specific field changes on closed cases.
2. **Record-Triggered Flows**: Enforce business logic when a case is closed or reopened.
3. **Apex Triggers**: Custom code to enforce complex closure rules.
4. **Profile Permissions**: "Edit Closed Cases" permission controls UI editing of closed cases.

### Common Custom Validation Rules

```
// Prevent reopening cases older than 30 days
RULE: Cannot reopen cases closed more than 30 days ago
CONDITION: ISCHANGED(Status) && PRIORVALUE(IsClosed) = true &&
           (TODAY() - DATEVALUE(ClosedDate)) > 30
ERROR: "Cases closed for more than 30 days cannot be reopened."
```

```
// Require a resolution comment when closing
RULE: Resolution comment required on case closure
CONDITION: ISCHANGED(Status) && IsClosed = true &&
           ISBLANK(Comments)
ERROR: "Please provide a resolution comment before closing the case."
```

---

## 6. Web-to-Case Supplied Fields

### Field Population Rules

| Rule | Description |
|---|---|
| Supplied fields are independent of Contact fields. | Setting `ContactId` does not overwrite `SuppliedName`, `SuppliedEmail`, `SuppliedPhone`, or `SuppliedCompany`. |
| Supplied fields do not auto-create Contacts. | These fields store the raw submitter data. Contact matching and creation must be handled separately. |
| Supplied fields are writable via API. | Can be set on case creation or updated later. |
| SuppliedEmail format validation. | Must be a valid email format if provided. |

### Web-to-Case Processing Order

1. Web form submission received by Salesforce.
2. `SuppliedName`, `SuppliedEmail`, `SuppliedPhone`, `SuppliedCompany` populated from form data.
3. `Origin` set to "Web" (configurable).
4. Assignment rules evaluated (if enabled) to set `OwnerId`.
5. Auto-response rules evaluated (if enabled) to send confirmation email.
6. Case record created with auto-generated `CaseNumber`.

### Integration Pattern: Contact Matching

```
1. Case created with Supplied* fields (no ContactId).
2. Integration logic queries Contacts by SuppliedEmail:
   SELECT Id, AccountId FROM Contact WHERE Email = :suppliedEmail
3. If match found:
   - Update case: ContactId = matched Contact Id
   - Update case: AccountId = matched Contact's AccountId (if not already set)
4. If no match found:
   - Optionally create a new Contact from Supplied* fields.
   - Or leave the case unassociated for manual triage.
```

---

## 7. Case Teams

### Rules

| Rule | Description |
|---|---|
| Case team members are stored in `CaseTeamMember`. | Not on the Case record itself. |
| Case team roles define access levels. | Read Only, Read/Write, or custom roles. |
| Case team templates can be auto-applied. | Via assignment rules, triggers, or manual assignment. |
| Maximum team members per case. | Governed by organization limits (typically no hard limit, but performance considerations apply for very large teams). |
| Team members can receive case notifications. | Based on their notification preferences and the case's notification settings. |

### Case Team Integration Considerations

- When creating cases via API, case team members must be added via a separate API call to the `CaseTeamMember` object.
- Case team templates can be applied programmatically using Apex or Flow, but not directly via the REST API for the Case object.
- Deleting a case deletes all associated `CaseTeamMember` records.

---

## 8. Entitlement Verification

### Pre-Creation Verification

Before associating an entitlement with a case, verify:

| Check | Query | Description |
|---|---|---|
| Entitlement exists and is active | `SELECT Id FROM Entitlement WHERE Id = :entitlementId AND Status = 'Active'` | Inactive or expired entitlements cannot be used. |
| Entitlement covers the Account | `SELECT Id FROM Entitlement WHERE Id = :entitlementId AND AccountId = :accountId` | The entitlement must be associated with the case's account. |
| Entitlement is within date range | `SELECT Id FROM Entitlement WHERE Id = :entitlementId AND StartDate <= TODAY AND EndDate >= TODAY` | The current date must fall within the entitlement's validity period. |
| Remaining case count (if per-incident) | `SELECT RemainingCases FROM Entitlement WHERE Id = :entitlementId AND RemainingCases > 0` | For per-incident entitlements, verify that cases remain in the allotment. |

### Entitlement Auto-Assignment

Salesforce can automatically assign entitlements to cases based on:

1. **Entitlement Process**: Lookup rules match cases to entitlements by Account, Contact, or Asset.
2. **Default Entitlement**: An account or contact may have a default entitlement configured.
3. **Custom Logic**: Apex triggers or Flows can implement complex entitlement selection.

---

## 9. Assignment Rules

### Evaluation Order

1. Assignment rules are evaluated in the order defined by the administrator.
2. The first matching rule entry determines the case owner.
3. If no rule matches, the case retains the specified `OwnerId` (or defaults to the creating user).

### API Behavior

| Scenario | Behavior |
|---|---|
| `Sforce-Auto-Assign` header not set | Assignment rules do **not** fire. OwnerId is used as-is. |
| `Sforce-Auto-Assign: true` | The default active assignment rule is evaluated. |
| `Sforce-Auto-Assign: <ruleId>` | The specified assignment rule is evaluated. |
| OwnerId specified + assignment rule fires | The assignment rule **overrides** the specified OwnerId. |
| OwnerId not specified + assignment rule fires | The assignment rule sets the OwnerId. |
| OwnerId not specified + no matching rule | OwnerId defaults to the API user. |

### Assignment Rule Actions

- Set `OwnerId` to a User or Queue.
- Send notification email to the new owner.
- Apply a case team template.

---

## 10. Auto-Response Rules

### Behavior

| Rule | Description |
|---|---|
| Auto-response rules send automated emails when cases are created. | Evaluated only on case creation, not on updates. |
| Rules select an email template based on criteria. | First matching rule entry determines which template is used. |
| Recipient is the Contact or SuppliedEmail. | If ContactId is set, the Contact's email is used. Otherwise, SuppliedEmail is used. |
| No email sent if no recipient. | If neither ContactId nor SuppliedEmail is populated, no auto-response is sent. |

### API Behavior

- Auto-response rules are triggered by the same `Sforce-Auto-Assign` header as assignment rules.
- Set `Sforce-Auto-Assign: true` to trigger both assignment and auto-response rules.
- Be cautious about enabling auto-responses for API-created cases to avoid duplicate notifications.

---

## 11. Additional Business Rules

### Record Type Constraints

| Rule | Description |
|---|---|
| Picklist values may vary by Record Type. | Use the Describe API with `recordTypeId` parameter to get applicable values. |
| Page layouts vary by Record Type. | Determines which fields are visible and required in the UI (not enforced by API unless configured). |
| Business processes (support processes) vary by Record Type. | Each support process defines which Status values are available. |

### Sharing and Visibility

| Rule | Description |
|---|---|
| Organization-Wide Default (OWD) for Cases. | Determines base-level access (Private, Public Read Only, Public Read/Write). |
| Case ownership determines primary access. | The owner (User or Queue) always has full access. |
| Queue membership grants access. | Members of a Queue can view and claim cases assigned to that Queue. |
| Sharing rules extend access. | Criteria-based or ownership-based sharing rules can grant additional access. |
| Portal users have restricted access. | Experience Cloud (Portal) users see only cases related to their Contact or Account, based on sharing configuration. |

### Merge Rules

| Rule | Description |
|---|---|
| Cases can be merged in Salesforce. | The losing case's `MasterRecordId` is set to the winning case's `Id`. |
| Merged cases are soft-deleted. | `IsDeleted = true` on the losing record. Accessible via `queryAll()`. |
| Related records are transferred. | Case comments, attachments, and other child records are transferred to the winning case. |

### Data Integrity

| Rule | Description |
|---|---|
| Reference fields must point to existing records. | Invalid `ContactId`, `AccountId`, `AssetId`, `ParentId`, etc. cause API errors. |
| Picklist values must be active. | Inactive picklist values cannot be set via the API. |
| Field length limits are enforced. | Exceeding maximum length causes a `STRING_TOO_LONG` error. |
| Email format is validated. | `SuppliedEmail` must conform to email format standards. |
| DateTime fields must use ISO 8601 format. | Invalid datetime formats cause `INVALID_TYPE_ON_FIELD_IN_RECORD` errors. |

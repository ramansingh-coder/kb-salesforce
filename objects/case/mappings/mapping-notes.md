# Salesforce Case - Mapping Notes and Edge Cases

## Overview

This document details important edge cases, special behaviors, and integration considerations when mapping data to and from the Salesforce Case object. These notes are critical for building reliable integrations and avoiding common pitfalls.

---

## 1. CaseNumber - Auto-Generated Read-Only Field

- **CaseNumber** is an auto-number field that is automatically assigned by Salesforce upon case creation.
- It **cannot** be set, updated, or overridden via the API.
- The format is configurable in Salesforce Setup (e.g., `{00000000}` produces numbers like `00001001`).
- Including `CaseNumber` in a create or update payload will result in an API error.
- When mapping inbound data, always strip `case_number` / `CaseNumber` from the payload before sending to Salesforce.
- For external system correlation, use an external ID custom field instead of CaseNumber.

---

## 2. Status Lifecycle and IsClosed Derivation

### Status-to-IsClosed Mapping
- The **IsClosed** field is **not directly writable**. It is derived from the Status field's category mapping configured in Salesforce Setup.
- Each Status picklist value is assigned to a category: "New", "Open", or "Closed".
- When Status is set to a value in the "Closed" category, `IsClosed` is automatically set to `true` and `ClosedDate` is populated with the current timestamp.
- When Status is changed from a "Closed" category value back to an "Open" or "New" category value, `IsClosed` reverts to `false` and `ClosedDate` is cleared.

### Standard Status Category Assignments
| Status Value | Category | IsClosed |
|---|---|---|
| New | New | false |
| Working | Open | false |
| Escalated | Open | false |
| Closed | Closed | true |

### Integration Implications
- Never attempt to set `IsClosed` or `ClosedDate` directly. Always control case closure through the `Status` field.
- When syncing case status from an external system, map the external status to a valid Salesforce Status picklist value, not to `IsClosed`.
- Custom status values may exist in the target org. Always validate against the org's actual picklist configuration.

---

## 3. ParentId - Case Hierarchy

- **ParentId** establishes a parent-child relationship between cases.
- A case **cannot reference itself** as a parent. Setting `ParentId` to the same value as `Id` will result in a validation error.
- Circular references are not allowed (e.g., Case A -> Case B -> Case A).
- The maximum hierarchy depth is determined by organization settings (default is typically 5 levels).
- When creating child cases via the API, the parent case must already exist.
- Changing the ParentId of an existing case is allowed but may affect reporting hierarchies and roll-up calculations.
- Deleting a parent case does not automatically delete or update child cases. Child cases will have an orphaned `ParentId` reference.

---

## 4. Supplied* Fields - Web-to-Case and Email-to-Case

### Purpose
The `SuppliedName`, `SuppliedEmail`, `SuppliedPhone`, and `SuppliedCompany` fields are designed to capture information from external case submitters who may not correspond to a known Contact record.

### Behavior
- These fields are typically populated automatically by Web-to-Case or Email-to-Case features.
- They can also be set manually via the API for custom case creation channels (e.g., chatbots, third-party portals).
- If a `ContactId` is set on the case, the Supplied* fields remain independent -- they are **not** overwritten by Contact data.
- Conversely, setting Supplied* fields does **not** auto-populate ContactId. Contact matching must be handled separately (via assignment rules, triggers, or integration logic).

### Common Integration Pattern
1. External system submits case with `SuppliedName`, `SuppliedEmail`, `SuppliedPhone`, `SuppliedCompany`.
2. Integration logic or Salesforce automation attempts to match the supplied email to an existing Contact.
3. If a match is found, `ContactId` (and potentially `AccountId`) is populated on the case.
4. If no match is found, the Supplied* fields serve as the record of the submitter's identity.

---

## 5. Contact-Derived Fields (ContactPhone, ContactMobile, ContactEmail, ContactFax)

- These four fields are **read-only** and are **automatically populated** from the associated Contact record when `ContactId` is set.
- They update automatically when the Contact record changes or when `ContactId` is changed to a different Contact.
- They cannot be set or overridden via the API.
- If `ContactId` is cleared (set to null), these fields are also cleared.
- These fields are excluded from the CDM mapping because the contact information should be retrieved via the Contact object directly.
- In SOQL queries, these fields provide a convenient denormalized view of contact information without requiring a JOIN to the Contact object.

---

## 6. Entitlement and SLA Field Interactions

### Field Dependencies
The entitlement and SLA fields form an interconnected system:

```
EntitlementId  -->  Entitlement Process  -->  Milestones
     |                    |                       |
     v                    v                       v
SlaStartDate        SlaExitDate           MilestoneStatus
     |
     v
IsStopped  -->  StopStartDate
```

### EntitlementId
- When set, an entitlement process is applied to the case based on the Entitlement record's configuration.
- The Entitlement must be active and valid (not expired).
- Changing the EntitlementId on an existing case may reset or change the active entitlement process.
- The Account or Contact on the case should be associated with the referenced Entitlement for proper validation.

### ServiceContractId
- Links the case to a broader service agreement.
- Independent of EntitlementId, but often used in conjunction with it.
- The service contract should be active (not expired) for proper SLA enforcement.

### SlaStartDate
- Automatically set when an entitlement process is applied, but **can be manually overridden**.
- Changing this value affects all milestone calculations.
- Setting this to a past date may immediately trigger milestone violations.

### SlaExitDate
- **Read-only**. Automatically set when the case meets the exit criteria of the entitlement process (typically when the case is closed).
- Cannot be set or overridden via the API.

### IsStopped / StopStartDate
- `IsStopped` pauses the entitlement process milestone timer (e.g., when waiting on the customer).
- When `IsStopped` is set to `true`, `StopStartDate` is automatically populated with the current timestamp.
- When `IsStopped` is set back to `false`, `StopStartDate` is cleared and the milestone timer resumes.
- The paused time is excluded from SLA calculations.
- `StopStartDate` is **read-only** and cannot be set directly.

### MilestoneStatus
- **Read-only**. Calculated by the system based on the current state of active milestones.
- Possible values:
  - **Compliant**: All milestones are within their target timeframes.
  - **Open Violation**: One or more active milestones have exceeded their target time.
  - **Closed Violation**: A milestone was violated but has since been completed.
- Null when no entitlement process is active on the case.

---

## 7. Escalation Rules

### Automatic Escalation
- Salesforce escalation rules can automatically escalate cases based on criteria such as:
  - Case age (time since creation or last modification)
  - Priority level
  - Status value
  - Owner assignment
- When triggered, escalation rules can:
  - Set `IsEscalated` to `true`
  - Change the `OwnerId` (reassign to a user or queue)
  - Send email notifications
  - Change the `Status` (e.g., to "Escalated")

### Integration Considerations
- When syncing cases from an external system, be aware that Salesforce escalation rules may modify the case after creation/update.
- To prevent escalation rules from firing on API-created cases, use the `DMLOptions` header with `triggerAutoResponseRules` and `triggerAssignmentRules` settings.
- The `IsEscalated` field can be set manually via the API regardless of escalation rules.
- Once `IsEscalated` is set to `true`, it does not automatically reset to `false` when the case is resolved.

---

## 8. Assignment Rules

### Behavior
- Case assignment rules automatically assign case ownership based on defined criteria (e.g., case origin, type, priority).
- When creating a case via the API, assignment rules are **not triggered by default**.
- To trigger assignment rules, set the `AssignmentRuleHeader`:
  ```
  Sforce-Auto-Assign: true
  ```
  Or use a specific rule ID:
  ```
  Sforce-Auto-Assign: <ruleId>
  ```

### Integration Considerations
- If `OwnerId` is explicitly set in the payload AND assignment rules are triggered, the assignment rule will **override** the specified `OwnerId`.
- When using assignment rules, omit `OwnerId` from the payload to let the rule determine the owner.
- Assignment rules only fire on case creation and (optionally) on case updates if configured.

---

## 9. Auto-Response Rules

### Behavior
- Auto-response rules send automatic email responses to the case contact or supplied email when a case is created.
- Like assignment rules, auto-response rules are **not triggered by default** on API-created cases.
- To trigger auto-response rules, set the `AutoResponseRuleHeader`:
  ```
  Sforce-Auto-Assign: true
  ```
  (Note: The same header controls both assignment and auto-response rules.)

### Integration Considerations
- Be cautious when enabling auto-response rules for API-created cases to avoid duplicate notifications (e.g., if the external system already sends confirmations).
- Auto-response rules evaluate criteria to select which email template to use. Ensure the case data is complete before triggering the rule.

---

## 10. OwnerId - User vs. Queue Assignment

### Polymorphic Reference
- `OwnerId` can reference either a **User** (ID prefix `005`) or a **Queue/Group** (ID prefix `00G`).
- When assigned to a Queue, the case appears in the Queue's list view and can be claimed by any member of the Queue.
- When assigned to a User, the case appears in the User's case list.

### Validation
- The referenced User must be active. Assigning to an inactive User will fail.
- The referenced Queue must exist and be configured for the Case object.
- When changing ownership, the previous owner loses visibility unless they have broader access via sharing rules or profiles.

---

## 11. Bulk Operation Considerations

### Creating Cases in Bulk
- Use the Salesforce Bulk API or Composite API for large volumes.
- CaseNumber is auto-assigned and cannot be predicted in advance.
- Assignment rules and auto-response rules can be enabled/disabled per batch.
- Escalation rules are evaluated asynchronously and may fire after the bulk operation completes.

### Updating Cases in Bulk
- When updating Status in bulk, be aware that transitioning many cases to "Closed" simultaneously triggers ClosedDate population and may fire workflow rules, process builders, and flows.
- EntitlementId changes in bulk may cause significant recalculation of milestone timers.

### Error Handling
- Invalid picklist values cause record-level failures (not batch-level).
- Invalid reference IDs (ContactId, AccountId, etc.) cause record-level failures.
- Self-referencing ParentId causes record-level failures.
- Use allOrNone=false to allow partial success in bulk operations.

---

## 12. Additional Considerations

### Case Teams
- Case teams can be assigned to provide additional visibility and collaboration on cases.
- Case team members are stored in the `CaseTeamMember` object, not on the Case record itself.
- Case team templates can be automatically applied via assignment rules or triggers.
- When syncing cases, case team assignments may need to be handled as a separate integration concern.

### Case Comments vs. Comments Field
- The `Comments` field on the Case object holds the most recent internal comment.
- Historical comments are stored in the `CaseComment` related object.
- Updating the `Comments` field may or may not create a CaseComment record depending on organization settings.
- For full comment history, query the `CaseComment` object separately.

### Email-to-Case Threading
- Cases created via Email-to-Case use thread IDs in email subjects to match subsequent replies to the correct case.
- The thread ID format is configurable.
- When integrating with external email systems, preserve the thread ID to maintain case association.

### Record Types
- Cases may have Record Types that control available picklist values, page layouts, and business processes.
- When creating cases via the API, specify the `RecordTypeId` if multiple record types exist.
- Picklist values may vary by Record Type. Always validate against the specific Record Type's configuration.

### Sharing and Visibility
- Case visibility is controlled by Organization-Wide Defaults, Sharing Rules, and the Role Hierarchy.
- Cases assigned to Queues use the Queue's sharing settings.
- Portal users (Experience Cloud) have restricted access based on their portal profile and sharing configuration.

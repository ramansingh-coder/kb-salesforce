# System Fields in Salesforce

System fields are automatically managed by the Salesforce platform. They cannot be created or deleted by administrators, and most are read-only. These fields exist on all or most standard and custom objects and provide audit trail, identity, and metadata information.

---

## Id

- **API Name:** `Id`
- **Type:** ID (18-character case-insensitive, 15-character case-sensitive)
- **Createable:** No (system-generated)
- **Updateable:** No
- **Description:** The globally unique identifier for every record in Salesforce. Every record across all objects and all orgs has a unique Id.
- **Behavior:**
  - 18-character format is case-insensitive and safe for use in spreadsheets and external systems.
  - 15-character format is case-sensitive and is the original format used internally.
  - The last 3 characters of the 18-character Id are a checksum derived from the case of the 15-character Id.
  - The first 3 characters encode the object type (Key Prefix). For example, `001` = Account, `003` = Contact, `006` = Opportunity.
- **Formula Usage:** `Id` can be used in formulas. Use `CASESAFEID(Id)` to convert a 15-character Id to 18-character format.
- **Timezone Considerations:** Not applicable.

---

## IsDeleted

- **API Name:** `IsDeleted`
- **Type:** Boolean
- **Createable:** No
- **Updateable:** No
- **Description:** Indicates whether the record has been moved to the Recycle Bin.
- **Behavior:**
  - Set to `true` when a record is deleted but still in the Recycle Bin (soft delete).
  - Records remain in the Recycle Bin for 15 days before permanent deletion (hard delete).
  - Only visible via the `queryAll()` API call; standard SOQL queries exclude deleted records by default.
  - Undeleting a record sets `IsDeleted` back to `false`.
- **Formula Usage:** Not typically used in formulas; primarily used in API integrations and data replication.
- **Timezone Considerations:** Not applicable.

---

## CreatedDate

- **API Name:** `CreatedDate`
- **Type:** DateTime
- **Createable:** No (auto-populated on insert; can be set via API with "Set Audit Fields" permission)
- **Updateable:** No (can be updated via API with "Set Audit Fields" permission)
- **Description:** The date and time when the record was created.
- **Behavior:**
  - Stored in UTC internally.
  - Displayed in the current user's timezone in the UI.
  - Precision is to the second.
  - Can be set on insert via API if the "Set Audit Fields upon Record Creation" permission is enabled (commonly used for data migrations).
- **Formula Usage:** Available in formulas. Use `DATEVALUE(CreatedDate)` to extract the date portion. Use `CreatedDate` directly for datetime comparisons.
- **Timezone Considerations:** All DateTime fields are stored in UTC. When comparing in formulas, be aware that `TODAY()` returns the date in the running user's timezone, which may differ from the UTC date in `CreatedDate`. Use `NOW()` for consistent datetime comparisons.

---

## CreatedById

- **API Name:** `CreatedById`
- **Type:** Reference (User)
- **Createable:** No (auto-populated on insert; can be set via API with "Set Audit Fields" permission)
- **Updateable:** No
- **Description:** The Id of the user who created the record.
- **Behavior:**
  - References the User object.
  - For records created via automated processes (triggers, flows, process builder), this reflects the user whose action initiated the process, not a system user.
  - For records created via API integration users, this reflects the integration user.
  - Can be set on insert via API if the "Set Audit Fields upon Record Creation" permission is enabled.
- **Formula Usage:** Can be used in formulas to reference the creating user. Example: `CreatedBy.Name`, `CreatedBy.Profile.Name`.
- **Timezone Considerations:** Not applicable (this is a reference field, not a date).

---

## LastModifiedDate

- **API Name:** `LastModifiedDate`
- **Type:** DateTime
- **Createable:** No
- **Updateable:** No (can be updated via API with "Set Audit Fields" permission)
- **Description:** The date and time when the record was last modified by a user action.
- **Behavior:**
  - Updated whenever a user or user-initiated process modifies any field on the record.
  - Stored in UTC internally, displayed in the user's timezone.
  - Does NOT update for system-level changes (e.g., formula field recalculations, workflow field updates triggered by time-dependent actions in some cases).
  - On record creation, `LastModifiedDate` equals `CreatedDate`.
- **Formula Usage:** Available in formulas. Commonly used to calculate record age: `NOW() - LastModifiedDate`.
- **Timezone Considerations:** Same UTC storage behavior as `CreatedDate`. Be careful when comparing with `TODAY()` in validation rules and formulas.

---

## LastModifiedById

- **API Name:** `LastModifiedById`
- **Type:** Reference (User)
- **Createable:** No
- **Updateable:** No (can be updated via API with "Set Audit Fields" permission)
- **Description:** The Id of the user who last modified the record.
- **Behavior:**
  - References the User object.
  - Updated in conjunction with `LastModifiedDate`.
  - For automated processes, reflects the context user of the transaction.
  - On record creation, `LastModifiedById` equals `CreatedById`.
- **Formula Usage:** Can be used in formulas. Example: `LastModifiedBy.Name`.
- **Timezone Considerations:** Not applicable.

---

## SystemModstamp

- **API Name:** `SystemModstamp`
- **Type:** DateTime
- **Createable:** No
- **Updateable:** No
- **Description:** The date and time when the record was last modified, including system-level changes.
- **Behavior:**
  - Similar to `LastModifiedDate` but also updates for internal system changes that do not update `LastModifiedDate`.
  - Always greater than or equal to `LastModifiedDate`.
  - Used internally by Salesforce for replication, change data capture, and the `getUpdated()` API call.
  - Updates when: field values change, system recalculations occur, internal indexing happens.
  - Stored in UTC.
- **Formula Usage:** Available in formulas but rarely used directly. Prefer `LastModifiedDate` for business logic.
- **Timezone Considerations:** Stored in UTC. Same behavior as other DateTime fields.

---

## LastActivityDate

- **API Name:** `LastActivityDate`
- **Type:** Date
- **Createable:** No
- **Updateable:** No
- **Description:** The date of the most recent activity (Task or Event) associated with the record.
- **Behavior:**
  - Automatically calculated based on completed Tasks and Events related to the record.
  - For Tasks: uses the `ActivityDate` (due date) of the most recent closed task.
  - For Events: uses the `ActivityDate` of the most recent event.
  - Null if no activities exist for the record.
  - Updated asynchronously; may have a slight delay after activity creation.
  - Rolls up from related records in some cases (e.g., Account's `LastActivityDate` can reflect Contact activities).
- **Formula Usage:** Available in formulas. Commonly used to identify stale records: `TODAY() - LastActivityDate > 30`.
- **Timezone Considerations:** This is a Date field (not DateTime), so timezone conversion is not applicable. The date is based on the activity's due date, which is also a Date field.

---

## LastViewedDate

- **API Name:** `LastViewedDate`
- **Type:** DateTime
- **Createable:** No
- **Updateable:** No
- **Description:** The date and time when the current user last viewed the record.
- **Behavior:**
  - User-specific: each user has their own `LastViewedDate` for each record.
  - Updated when a user views the record detail page.
  - Not updated for list view appearances or report results.
  - Stored in UTC.
  - Used by "Recently Viewed" list views and the global search MRU (Most Recently Used) list.
  - Null if the current user has never viewed the record.
- **Formula Usage:** Not commonly used in formulas as it is user-specific. Available in SOQL for building custom recently viewed queries.
- **Timezone Considerations:** Stored in UTC; displayed in the current user's timezone.

---

## LastReferencedDate

- **API Name:** `LastReferencedDate`
- **Type:** DateTime
- **Createable:** No
- **Updateable:** No
- **Description:** The date and time when the current user last referenced (viewed or accessed) the record.
- **Behavior:**
  - User-specific, similar to `LastViewedDate`.
  - Updated when the record is viewed OR when the record appears in a lookup, search result, or related list that the user interacts with.
  - Broader than `LastViewedDate`: a record can be "referenced" without being "viewed" (e.g., appearing in a lookup dialog).
  - `LastReferencedDate` is always greater than or equal to `LastViewedDate`.
  - Stored in UTC.
- **Formula Usage:** Rarely used in formulas. Primarily used in SOQL queries.
- **Timezone Considerations:** Stored in UTC; displayed in the current user's timezone.

---

## MasterRecordId

- **API Name:** `MasterRecordId`
- **Type:** Reference (same object)
- **Createable:** No
- **Updateable:** No
- **Description:** If this record was merged into another record, this field contains the Id of the surviving (master) record.
- **Behavior:**
  - Only populated on deleted (merged) records. The surviving record does not have this field populated.
  - Only accessible via `queryAll()` API calls (since the merged record is soft-deleted).
  - Relevant for Account, Contact, Lead, and Case objects (these support standard merge operations).
  - When records are merged:
    - The losing records are soft-deleted and their `MasterRecordId` is set to the winning record's Id.
    - Related records (child relationships) are reparented to the master record.
    - The master record retains its original `Id`.
  - Not applicable to objects that do not support merge (Opportunity, Contract, Product2, PricebookEntry, Order, Campaign).
- **Formula Usage:** Not available in standard formulas (only on deleted records).
- **Timezone Considerations:** Not applicable.

---

## Record Locking Fields

### IsLocked (via Approval Process)

- **API Name:** Available via `Approval.isLocked(recordId)` in Apex; not a direct field.
- **Type:** Boolean (conceptual)
- **Createable:** No
- **Updateable:** No (managed by the Approval Process engine)
- **Description:** Indicates whether a record is locked due to an active approval process.
- **Behavior:**
  - When a record enters an approval process, it becomes locked.
  - Locked records cannot be edited by most users; only the assigned approver, administrators, and users with "Modify All" permission can edit locked records.
  - Lock status can be queried via `ProcessInstanceWorkitem` and checked in Apex via `Approval.isLocked()`.
  - Records can be manually locked/unlocked via `Approval.lock()` and `Approval.unlock()` in Apex.
  - The `FOR UPDATE` SOQL clause provides a different type of locking (row-level pessimistic locking) for preventing concurrent edits in Apex transactions.

### ProcessInstanceId (Related)

- **API Name:** Accessible via `ProcessInstance` child relationship
- **Type:** Reference
- **Description:** Links to the active approval process instance for the record.
- **Behavior:**
  - `ProcessInstance` records track the approval process history.
  - `ProcessInstanceStep` records track individual approval steps.
  - `ProcessInstanceWorkitem` records represent pending approval actions.
  - Query example: `SELECT Id, Status FROM ProcessInstance WHERE TargetObjectId = '<recordId>' AND Status = 'Pending'`

---

## Summary Table

| Field | Type | Createable | Updateable | Present On | Key Behavior |
|---|---|---|---|---|---|
| `Id` | ID (18-char) | No | No | All objects | Globally unique identifier, first 3 chars = key prefix |
| `IsDeleted` | Boolean | No | No | All objects | True when in Recycle Bin, only via queryAll() |
| `CreatedDate` | DateTime | No* | No* | All objects | UTC storage, set at record creation |
| `CreatedById` | Reference | No* | No | All objects | User who created the record |
| `LastModifiedDate` | DateTime | No | No* | All objects | UTC storage, user-initiated changes only |
| `LastModifiedById` | Reference | No | No* | All objects | User who last modified the record |
| `SystemModstamp` | DateTime | No | No | All objects | Includes system-level changes, used for replication |
| `LastActivityDate` | Date | No | No | Most objects | Date of most recent Task/Event |
| `LastViewedDate` | DateTime | No | No | Most objects | Per-user, record detail page views |
| `LastReferencedDate` | DateTime | No | No | Most objects | Per-user, broader than LastViewedDate |
| `MasterRecordId` | Reference | No | No | Account, Contact, Lead, Case | Points to surviving record after merge |

\* Can be set/updated via API with "Set Audit Fields upon Record Creation" and "Update Records with Inactive Owners" permissions enabled. These are special permissions typically used during data migrations.

---

## Important Notes

### UTC and Timezone Handling
- All DateTime system fields are stored in UTC in the Salesforce database.
- The UI automatically converts to the running user's timezone for display.
- In SOQL, DateTime literals use UTC (e.g., `WHERE CreatedDate > 2024-01-01T00:00:00Z`).
- In formulas, `NOW()` returns the current UTC datetime, and `TODAY()` returns the date in the running user's timezone. This discrepancy can cause unexpected results when mixing `TODAY()` with DateTime fields.
- Apex `DateTime` methods default to GMT. Use `format()` with a timezone parameter for localized display.

### Audit Fields and Data Migration
- The "Set Audit Fields upon Record Creation" permission (granted to the System Administrator profile or via permission set) allows setting `CreatedDate`, `CreatedById`, `LastModifiedDate`, and `LastModifiedById` via the API during data migration.
- This is critical for preserving historical timestamps when migrating data from legacy systems.
- Once enabled, these fields can be set on insert operations only (except `LastModifiedDate` and `LastModifiedById` which can also be updated).

### Field History Tracking
- System fields themselves are not tracked by Field History Tracking.
- Field History Tracking records changes to tracked fields and stores the old value, new value, field name, and the user who made the change in the `[Object]History` related object.
- Field History Tracking is limited to 20 fields per object (standard objects) or 20 fields per object (custom objects).

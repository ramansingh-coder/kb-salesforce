# Campaign Business Rules and Validation

Comprehensive business rules, validation constraints, and best practices for the Salesforce Campaign object.

---

## 1. Required Fields

### Name (Required)
- **Rule:** The `Name` field is the only field required to create a Campaign record.
- **Constraint:** Non-empty string, maximum 80 characters.
- **Error:** `REQUIRED_FIELD_MISSING: Required fields are missing: [Name]`
- **Best Practice:** Use a descriptive naming convention that includes the fiscal period, campaign type, and target audience (e.g., "FY2026 Q2 - Email - Enterprise Financial Services").

---

## 2. Campaign Hierarchy Depth Limits

### Maximum Depth
- **Rule:** Campaign hierarchies have a maximum depth of 5 levels.
- **Constraint:** When setting `ParentId`, Salesforce validates that the resulting hierarchy does not exceed 5 levels from the root campaign to the deepest child.
- **Error:** `MAX_HIERARCHY_DEPTH_REACHED` when attempting to create a hierarchy deeper than 5 levels.

### Circular Reference Prevention
- **Rule:** A campaign cannot be its own parent, and the hierarchy cannot form a cycle.
- **Constraint:** Setting `ParentId` to the current record's `Id` or to any descendant campaign's `Id` is rejected.
- **Error:** `CIRCULAR_DEPENDENCY`

### Hierarchy Processing Order
- **Best Practice:** When bulk-loading campaign hierarchies, process records level by level starting from the root (top-level) campaigns. This ensures parent records exist before their children reference them.

---

## 3. Rollup Fields Are Read-Only

### Aggregate Statistics Fields
- **Rule:** The following fields are read-only and auto-calculated by Salesforce:
  - `NumberOfLeads`
  - `NumberOfConvertedLeads`
  - `NumberOfContacts`
  - `NumberOfResponses`
  - `NumberOfWonOpportunities`
  - `NumberOfOpportunities`
  - `AmountAllOpportunities`
  - `AmountWonOpportunities`
- **Constraint:** Attempting to set these fields via the API results in an error.
- **Update Mechanism:** These fields update automatically when CampaignMember or Opportunity records are created, updated, or deleted.

### Hierarchy Rollup Fields
- **Rule:** All `Hierarchy*` fields are read-only and auto-calculated:
  - `HierarchyNumberOfLeads`, `HierarchyNumberOfConvertedLeads`, `HierarchyNumberOfContacts`
  - `HierarchyNumberOfResponses`, `HierarchyNumberOfWonOpportunities`, `HierarchyNumberOfOpportunities`
  - `HierarchyAmountAllOpportunities`, `HierarchyAmountWonOpportunities`
  - `HierarchyNumberSent`, `HierarchyExpectedRevenue`, `HierarchyBudgetedCost`, `HierarchyActualCost`
- **Constraint:** These fields aggregate values from the current campaign and all descendant campaigns.
- **Latency:** Hierarchy rollup recalculation is asynchronous. Brief delays may occur after changes.

---

## 4. Date Validation

### EndDate >= StartDate
- **Rule:** When both `StartDate` and `EndDate` are populated, `EndDate` should be on or after `StartDate`.
- **Platform Enforcement:** Salesforce does **not** enforce this constraint at the platform level. Records can be saved with `EndDate` before `StartDate`.
- **Recommendation:** Implement a custom validation rule in Salesforce:
  ```
  AND(
    NOT(ISBLANK(StartDate)),
    NOT(ISBLANK(EndDate)),
    EndDate < StartDate
  )
  ```
- **Integration:** Client-side validation should enforce this before syncing to Salesforce.

### Date Format
- **Rule:** Date fields accept `YYYY-MM-DD` format only (no time component).
- **Constraint:** Passing a datetime string to a date field will result in a parsing error.

---

## 5. Cost Fields Non-Negative

### Financial Field Validation
- **Fields:** `ExpectedRevenue`, `BudgetedCost`, `ActualCost`
- **Rule:** Cost and revenue fields should contain non-negative values.
- **Platform Enforcement:** Salesforce does **not** enforce non-negative constraints on currency fields at the platform level. Negative values are technically accepted.
- **Recommendation:** Implement a custom validation rule:
  ```
  OR(
    BudgetedCost < 0,
    ActualCost < 0,
    ExpectedRevenue < 0
  )
  ```
- **Precision:** Currency fields support up to 18 digits total with 2 decimal places.

---

## 6. IsActive Flag Controls Member Additions

### UI Behavior
- **Rule:** When `IsActive = false`:
  - The campaign does not appear in standard campaign lookup dialogs.
  - Users cannot add new CampaignMember records via the standard Salesforce UI.
  - Existing members and opportunity associations are preserved.
  - The campaign remains accessible via direct URL, SOQL, reports, and API.

### API Behavior
- **Rule:** The `IsActive` flag does **not** restrict API operations. CampaignMember records can be created via the API regardless of the `IsActive` setting.
- **Best Practice:** If integrations should respect the active/inactive status, implement client-side logic to check `IsActive` before creating CampaignMember records.

### Default Behavior
- **Rule:** `IsActive` defaults to `false` on record creation.
- **Best Practice:** Explicitly set `IsActive = true` when creating campaigns that should be immediately available for user interaction.

---

## 7. CampaignMember Status Configuration

### Per-Campaign Status Values
- **Rule:** Each campaign has its own set of member status values, managed via the `CampaignMemberStatus` object.
- **Default Statuses:** New campaigns automatically receive two statuses:
  - "Sent" (`IsResponded = false`, `IsDefault = true`)
  - "Responded" (`IsResponded = true`, `IsDefault = false`)

### Status Configuration Rules
- **Rule:** Exactly one status per campaign must be marked as the default (`IsDefault = true`).
- **Rule:** Each status has an `IsResponded` flag that determines whether members with that status count toward `NumberOfResponses`.
- **Rule:** Status values must be unique within a campaign (case-sensitive).
- **Rule:** The last remaining status cannot be deleted; at least one status must always exist.

### Custom Status Best Practices
- Configure statuses that match your campaign type (e.g., for webinars: "Registered", "Attended", "No Show").
- Mark response-indicating statuses with `IsResponded = true` to ensure accurate `NumberOfResponses` counts.
- Create custom statuses before bulk-loading CampaignMember records to avoid default status assignment.

---

## 8. ROI Tracking Best Practices

### Standard ROI Formula
```
ROI (%) = ((AmountWonOpportunities - ActualCost) / ActualCost) * 100
```

### Prerequisites for Accurate ROI
1. **ActualCost:** Must be populated with the true campaign expenditure. Update this field as costs accrue.
2. **Opportunity.CampaignId:** Opportunities must be linked to the campaign via the `CampaignId` field for `AmountWonOpportunities` to populate.
3. **Opportunity Stage:** Only Opportunities in a "Closed Won" stage contribute to `AmountWonOpportunities`.

### Edge Cases
- **Zero ActualCost:** Division by zero. ROI is undefined. Handle explicitly in reporting.
- **Null ActualCost:** Same as zero for calculation purposes.
- **Negative ROI:** When `AmountWonOpportunities < ActualCost`, the campaign has a negative ROI.
- **No Opportunities:** `AmountWonOpportunities` is null (not zero). Treat as zero for calculation.

### Multi-Touch Attribution
- The standard ROI formula uses single-touch attribution (primary `CampaignId` on Opportunity).
- For multi-touch ROI, use the `CampaignInfluence` or `CampaignInfluenceModel` objects.
- Salesforce supports three attribution models: First Touch, Last Touch, and Even Distribution.

### Hierarchy ROI
- For program-level ROI, use hierarchy fields:
  ```
  Program ROI (%) = ((HierarchyAmountWonOpportunities - HierarchyActualCost) / HierarchyActualCost) * 100
  ```

---

## 9. Marketing User Permission

### Campaign Access Control
- **Rule:** Only users with the "Marketing User" checkbox enabled on their User record can create, edit, and delete Campaign records.
- **Constraint:** Users without this permission will receive `INSUFFICIENT_ACCESS` errors.
- **API Users:** Integration users must have the "Marketing User" permission enabled.

### Ownership Rules
- **Rule:** `OwnerId` can only be set to a User who has the "Marketing User" permission.
- **Error:** `FIELD_INTEGRITY_EXCEPTION` if the target owner lacks the Marketing User permission.

---

## 10. Data Integrity Rules

### Reference Field Validation
| Field | Referenced Object | Validation |
|---|---|---|
| `ParentId` | Campaign | Must be a valid, non-deleted Campaign ID |
| `OwnerId` | User | Must be a valid, active User with Marketing User permission |
| `CampaignMemberRecordTypeId` | RecordType | Must be a RecordType configured for the CampaignMember object |

### String Length Limits
| Field | Maximum Length |
|---|---|
| `Name` | 80 characters |
| `Description` | 32,000 characters |
| `Type` | 255 characters (picklist) |
| `Status` | 255 characters (picklist) |

### Numeric Precision
| Field | Precision | Scale |
|---|---|---|
| `ExpectedRevenue` | 18 digits | 2 decimal places |
| `BudgetedCost` | 18 digits | 2 decimal places |
| `ActualCost` | 18 digits | 2 decimal places |
| `ExpectedResponse` | 8 digits | 2 decimal places |
| `NumberSent` | 18 digits | 0 decimal places |

---

## 11. Bulk Operation Considerations

### Data Loading Order
When performing bulk operations involving campaigns and related objects, follow this order:
1. Create parent Campaign records (top of hierarchy).
2. Create child Campaign records (referencing parent IDs).
3. Configure CampaignMemberStatus records (custom statuses per campaign).
4. Create CampaignMember records (linking Leads/Contacts to Campaigns).
5. Update Opportunity.CampaignId to associate Opportunities with Campaigns.

### Bulk API Limits
- Standard batch size: 200 records per batch (REST), 10,000 per batch (Bulk API).
- Campaign hierarchy depth validation is performed per record, not per batch.
- Aggregate and hierarchy rollup fields recalculate asynchronously after bulk operations.

### Duplicate Prevention
- Salesforce does not enforce unique constraints on `Name`. Multiple campaigns can have identical names.
- Implement external duplicate detection logic if unique naming is required.
- Consider using an External ID custom field for upsert operations in integrations.

---

## 12. Recommended Validation Rules

The following validation rules are not enforced by default in Salesforce but are recommended for data quality:

### EndDate After StartDate
```
AND(
  NOT(ISBLANK(StartDate)),
  NOT(ISBLANK(EndDate)),
  EndDate < StartDate
)
Error: "End Date must be on or after Start Date."
```

### Non-Negative Costs
```
OR(
  BudgetedCost < 0,
  ActualCost < 0,
  ExpectedRevenue < 0
)
Error: "Cost and revenue fields must be non-negative."
```

### Expected Response Percentage Range
```
AND(
  NOT(ISBLANK(ExpectedResponse)),
  OR(ExpectedResponse < 0, ExpectedResponse > 100)
)
Error: "Expected Response must be between 0% and 100%."
```

### Active Campaign Requires Dates
```
AND(
  IsActive,
  OR(ISBLANK(StartDate), ISBLANK(EndDate))
)
Error: "Active campaigns must have both Start Date and End Date specified."
```

### Completed Campaign Has Actual Cost
```
AND(
  ISPICKVAL(Status, 'Completed'),
  ISBLANK(ActualCost)
)
Error: "Completed campaigns should have an Actual Cost recorded for ROI tracking."
```

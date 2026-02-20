# Campaign Mapping Notes

Edge cases, special considerations, and integration guidance for the Salesforce Campaign object.

---

## 1. Campaign Hierarchy (ParentId)

### Behavior
- Campaigns support a self-referential hierarchy via the `ParentId` lookup field.
- Salesforce enforces a **maximum hierarchy depth of 5 levels**.
- Circular references are rejected by the platform.
- Changing `ParentId` triggers recalculation of all hierarchy rollup fields for the affected branches.

### Integration Considerations
- When syncing campaigns with hierarchies, **process parent campaigns before child campaigns** to ensure `ParentId` references are valid.
- Deleting a parent campaign does not cascade-delete children; children become top-level campaigns (ParentId set to null).
- Reparenting a campaign (changing its ParentId) recalculates hierarchy rollup fields asynchronously.

---

## 2. Hierarchy Rollup Fields

### Behavior
- All `Hierarchy*` fields (e.g., `HierarchyNumberOfLeads`, `HierarchyAmountWonOpportunities`) are **read-only** and **auto-calculated** by Salesforce.
- They aggregate values from the current campaign plus all descendant campaigns in the hierarchy.
- These fields cannot be set, updated, or overridden via the API.

### Integration Considerations
- Rollup recalculation is asynchronous; there may be a brief delay after changes before hierarchy fields reflect updated values.
- When importing to an external system, treat these as informational snapshots.
- For real-time accuracy, calculate hierarchy totals from individual campaign records in the external system rather than relying on the rollup fields.

---

## 3. Aggregate Statistics Fields (NumberOf* and Amount*)

### Behavior
- Fields like `NumberOfLeads`, `NumberOfContacts`, `NumberOfResponses`, `NumberOfWonOpportunities`, `AmountAllOpportunities`, and `AmountWonOpportunities` are **read-only**.
- They are automatically maintained by Salesforce based on associated `CampaignMember` and `Opportunity` records.
- `NumberOf*` integer fields always return 0 (never null) when no associated records exist.
- `Amount*` currency fields may return null when no associated records exist.

### Integration Considerations
- These fields cannot be set on inbound sync. Attempting to include them in a create/update payload will result in an error.
- To populate these values, create the associated `CampaignMember` and `Opportunity` records in Salesforce.
- `NumberOfResponses` specifically counts CampaignMember records whose status has the `IsResponded` flag set to true.

---

## 4. CampaignMember Junction Object

### Behavior
- Leads and Contacts are associated with Campaigns through the `CampaignMember` junction object, not directly on the Campaign record.
- Each CampaignMember record has a `Status` field whose available values are **configured per campaign**.
- The default member statuses are "Sent" (not responded) and "Responded" (responded), but campaigns can have custom statuses.

### Integration Considerations
- When syncing campaign membership data, you must create/update `CampaignMember` records separately from Campaign records.
- CampaignMember has a compound unique key of `CampaignId` + `LeadId` or `CampaignId` + `ContactId`.
- A Lead or Contact can be a member of multiple campaigns.
- When a Lead is converted, its CampaignMember records are not automatically transferred to the resulting Contact; new CampaignMember records are created for the Contact.

---

## 5. CampaignMemberStatus Configuration

### Behavior
- Each campaign has its own set of member status values, managed via the `CampaignMemberStatus` object.
- Each status has an `IsResponded` flag that determines whether members with that status count toward `NumberOfResponses`.
- Exactly one status per campaign must be marked as the default (`IsDefault = true`).
- Status values are unique within a campaign but can differ across campaigns.

### Integration Considerations
- Before adding CampaignMembers, verify that the desired status value exists for the target campaign.
- When creating a new campaign, Salesforce automatically creates the default "Sent" and "Responded" statuses.
- Custom statuses must be created via the `CampaignMemberStatus` API before they can be used.
- If migrating campaigns with custom statuses, create the statuses before creating CampaignMember records.

---

## 6. Opportunity Relationship (Opportunity.CampaignId)

### Behavior
- Opportunities are linked to Campaigns via the `CampaignId` lookup field on the Opportunity object.
- This is a simple lookup, not a junction object relationship.
- An Opportunity can be associated with only **one** primary Campaign.
- The `NumberOfOpportunities`, `NumberOfWonOpportunities`, `AmountAllOpportunities`, and `AmountWonOpportunities` fields on Campaign are derived from this relationship.

### Integration Considerations
- Setting `Opportunity.CampaignId` updates the Campaign aggregate fields asynchronously.
- Campaign Influence (multi-touch attribution) uses a separate `CampaignInfluence` object and is distinct from the primary `CampaignId` relationship.
- When syncing, the Opportunity-to-Campaign relationship is managed on the Opportunity side, not the Campaign side.

---

## 7. Currency Fields and Multi-Currency

### Behavior
- Currency fields (`ExpectedRevenue`, `BudgetedCost`, `ActualCost`, `AmountAllOpportunities`, `AmountWonOpportunities`) follow the organization's currency settings.
- In single-currency orgs, all values use the org default currency.
- In multi-currency orgs, Campaign records have a `CurrencyIsoCode` field.

### Integration Considerations
- When syncing currency values, ensure the source and target systems use consistent currency codes.
- Aggregate currency fields (`AmountAllOpportunities`, `AmountWonOpportunities`) are converted to the Campaign's currency in multi-currency orgs.
- Currency fields should be non-negative; Salesforce does not enforce this at the platform level, but negative values for costs and revenues are semantically incorrect.
- Precision: up to 18 digits total with 2 decimal places.

---

## 8. IsActive Flag

### Behavior
- `IsActive` controls campaign visibility and member management in the standard Salesforce UI.
- When `IsActive = false`:
  - The campaign does not appear in standard campaign lookup dialogs.
  - New CampaignMembers cannot be added via the standard UI.
  - The campaign remains accessible via direct URL, SOQL, reports, and the API.
- When `IsActive = true`:
  - The campaign appears in lookup searches and allows member additions.

### Integration Considerations
- API operations (create/update CampaignMember) are **not blocked** by `IsActive = false`. The restriction only applies to the standard UI.
- When syncing from an external system, set `IsActive = true` for campaigns that should be available for user interaction.
- Deactivating a campaign does not remove existing members or disassociate Opportunities.

---

## 9. ROI Calculation

### Formula
Salesforce calculates Campaign ROI using the formula:

```
ROI (%) = ((AmountWonOpportunities - ActualCost) / ActualCost) * 100
```

### Important Notes
- This calculation is displayed in Salesforce reports and dashboards but is **not a stored field** on the Campaign object.
- If `ActualCost` is zero or null, the ROI calculation results in a division-by-zero condition and is not displayable.
- `AmountWonOpportunities` is a read-only aggregate that sums the Amount from all Closed Won Opportunities linked via `Opportunity.CampaignId`.

### Integration Considerations
- When replicating ROI in an external system, compute it from `amount_won_opportunities` and `actual_cost` CDM fields.
- Handle the zero/null `actual_cost` edge case explicitly.
- For hierarchy-level ROI, use `HierarchyAmountWonOpportunities` and `HierarchyActualCost`.
- ROI only accounts for primary campaign influence (single-touch). For multi-touch attribution, use the `CampaignInfluence` object.

---

## 10. Date Validation

### Behavior
- `StartDate` and `EndDate` are independent date fields.
- Salesforce does **not enforce** that `EndDate >= StartDate` at the platform level.
- It is possible to save a Campaign where `EndDate` is before `StartDate`.

### Integration Considerations
- Implement client-side validation to ensure `EndDate >= StartDate` before syncing.
- Consider adding a validation rule in Salesforce to enforce this constraint.
- Date fields are date-only (no time component). Format: `YYYY-MM-DD`.

---

## 11. Record Access and Sharing

### Behavior
- Campaign access is controlled by the "Marketing User" checkbox on the User profile.
- Only users with "Marketing User" enabled can create, edit, and delete Campaigns.
- Read access follows the standard Salesforce sharing model (OWD, sharing rules, role hierarchy).

### Integration Considerations
- Ensure the API user (integration user) has the "Marketing User" permission.
- Without this permission, create and update operations will fail with an `INSUFFICIENT_ACCESS` error.
- The `OwnerId` field can only be set to users who have the "Marketing User" permission.

---

## 12. Common API Error Scenarios

| Error Code | Cause | Resolution |
|---|---|---|
| `REQUIRED_FIELD_MISSING` | Name not provided on create | Always include the Name field |
| `INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST` | Invalid Type or Status value | Validate against active picklist values |
| `CIRCULAR_DEPENDENCY` | ParentId creates a circular hierarchy | Validate hierarchy before setting ParentId |
| `MAX_HIERARCHY_DEPTH_REACHED` | Hierarchy exceeds 5 levels | Restructure the campaign hierarchy |
| `INSUFFICIENT_ACCESS` | User lacks Marketing User permission | Enable Marketing User on the integration user |
| `ENTITY_IS_DELETED` | Referenced Campaign (ParentId) is deleted | Verify parent campaign exists |
| `FIELD_INTEGRITY_EXCEPTION` | Invalid reference in OwnerId or ParentId | Validate reference IDs before submission |

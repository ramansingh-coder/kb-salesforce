# Salesforce Campaign to CDM Field Mapping

Mapping reference for transforming Salesforce Campaign records into the Common Data Model (CDM) format.

---

## Complete Field Mappings

### Core Fields

| Salesforce Field | CDM Field | Type | Nullable | Notes |
|---|---|---|---|---|
| `Id` | `id` | string | No | 18-character Salesforce ID. |
| `Name` | `campaign_name` | string | No | Always populated. Max 80 characters. |
| `ParentId` | `parent_campaign_id` | string | Yes | Null if no parent campaign. |
| `Type` | `campaign_type` | string | Yes | May contain custom picklist values. |
| `Status` | `status` | string | Yes | May contain custom picklist values. |
| `IsActive` | `is_active` | boolean | No | Always true or false. |
| `Description` | `description` | string | Yes | Free-text, up to 32,000 characters. |

### Date Fields

| Salesforce Field | CDM Field | Type | Nullable | Notes |
|---|---|---|---|---|
| `StartDate` | `start_date` | date | Yes | YYYY-MM-DD format. |
| `EndDate` | `end_date` | date | Yes | YYYY-MM-DD format. |

### Financial Fields

| Salesforce Field | CDM Field | Type | Nullable | Notes |
|---|---|---|---|---|
| `ExpectedRevenue` | `expected_revenue` | number | Yes | Currency value. |
| `BudgetedCost` | `budgeted_cost` | number | Yes | Currency value. |
| `ActualCost` | `actual_cost` | number | Yes | Currency value. |
| `ExpectedResponse` | `expected_response_percent` | number | Yes | Percentage (e.g., 25.0 = 25%). |
| `NumberSent` | `number_sent` | number | Yes | Whole number count. |

### Aggregate Statistics (Read-Only)

| Salesforce Field | CDM Field | Type | Nullable | Notes |
|---|---|---|---|---|
| `NumberOfLeads` | `leads_count` | integer | No | Defaults to 0. |
| `NumberOfConvertedLeads` | `converted_leads_count` | integer | No | Defaults to 0. |
| `NumberOfContacts` | `contacts_count` | integer | No | Defaults to 0. |
| `NumberOfResponses` | `responses_count` | integer | No | Defaults to 0. |
| `NumberOfWonOpportunities` | `won_opportunities_count` | integer | No | Defaults to 0. |
| `NumberOfOpportunities` | `opportunities_count` | integer | No | Defaults to 0. |
| `AmountAllOpportunities` | `amount_all_opportunities` | number | Yes | Null if no opportunities. |
| `AmountWonOpportunities` | `amount_won_opportunities` | number | Yes | Null if no won opportunities. |

### Hierarchy Rollup Fields (Read-Only)

| Salesforce Field | CDM Field | Type | Nullable | Notes |
|---|---|---|---|---|
| `HierarchyNumberOfLeads` | `hierarchy_leads_count` | integer | No | Defaults to 0. |
| `HierarchyNumberOfConvertedLeads` | `hierarchy_converted_leads_count` | integer | No | Defaults to 0. |
| `HierarchyNumberOfContacts` | `hierarchy_contacts_count` | integer | No | Defaults to 0. |
| `HierarchyNumberOfResponses` | `hierarchy_responses_count` | integer | No | Defaults to 0. |
| `HierarchyNumberOfWonOpportunities` | `hierarchy_won_opportunities_count` | integer | No | Defaults to 0. |
| `HierarchyNumberOfOpportunities` | `hierarchy_opportunities_count` | integer | No | Defaults to 0. |
| `HierarchyAmountAllOpportunities` | `hierarchy_amount_all_opportunities` | number | Yes | Null if no opportunities in hierarchy. |
| `HierarchyAmountWonOpportunities` | `hierarchy_amount_won_opportunities` | number | Yes | Null if no won opportunities in hierarchy. |
| `HierarchyNumberSent` | `hierarchy_number_sent` | number | Yes | Sum across hierarchy. |
| `HierarchyExpectedRevenue` | `hierarchy_expected_revenue` | number | Yes | Sum across hierarchy. |
| `HierarchyBudgetedCost` | `hierarchy_budgeted_cost` | number | Yes | Sum across hierarchy. |
| `HierarchyActualCost` | `hierarchy_actual_cost` | number | Yes | Sum across hierarchy. |

### Ownership and System Fields

| Salesforce Field | CDM Field | Type | Nullable | Notes |
|---|---|---|---|---|
| `OwnerId` | `owner_id` | string | No | 18-character User ID. |
| `CampaignMemberRecordTypeId` | `campaign_member_record_type_id` | string | Yes | Null if default RecordType. |
| `IsDeleted` | `is_deleted` | boolean | No | Only via queryAll(). |
| `CreatedDate` | `created_at` | datetime | No | ISO 8601 format. |
| `LastModifiedDate` | `updated_at` | datetime | No | ISO 8601 format. |

### Unmapped Salesforce Fields

These Salesforce fields are available in the API response but are not mapped to CDM fields by default.

| Salesforce Field | Reason |
|---|---|
| `CreatedById` | Audit field. Include in custom extensions if audit trail needed. |
| `LastModifiedById` | Audit field. Include in custom extensions if audit trail needed. |
| `SystemModstamp` | Internal replication field. Use `updated_at` for general purposes. |
| `LastActivityDate` | Activity tracking. Not part of core campaign data. |
| `LastViewedDate` | User-specific metadata. Not portable across systems. |
| `LastReferencedDate` | User-specific metadata. Not portable across systems. |

---

## Transformation Rules

### Date and DateTime Handling
- `StartDate` and `EndDate` are date-only fields. Salesforce returns them as `YYYY-MM-DD`. Map directly to CDM `start_date` and `end_date`.
- `CreatedDate` and `LastModifiedDate` are datetime fields. Salesforce returns ISO 8601 format (e.g., `2026-01-15T09:30:00.000+0000`). Map directly to CDM `created_at` and `updated_at`.

### Currency Fields
- Salesforce returns currency values as numbers.
- In multi-currency orgs, query the `CurrencyIsoCode` field to determine the currency.
- CDM does not include a dedicated currency code field; handle currency context at the integration level.

### Picklist Values
- CDM enum definitions include standard Salesforce picklist values.
- Custom picklist values in the source org may not match CDM enums.
- Recommendation: Implement a validation step or pass through non-standard values in an extension field.

### Aggregate and Hierarchy Fields
- Aggregate fields (`NumberOf*`, `Amount*`) are always present in SOQL results and default to 0 or null.
- Hierarchy fields (`Hierarchy*`) roll up values from the entire campaign tree.
- These fields should be treated as informational snapshots; they update asynchronously.

### Null vs Zero
- Integer aggregate fields (`NumberOfLeads`, etc.) return 0, never null.
- Currency aggregate fields (`AmountAllOpportunities`, etc.) may return null if no associated records exist.
- CDM represents this distinction: integer counts default to 0; currency amounts are nullable.

---

## Sample SOQL Query

```sql
SELECT Id, Name, ParentId, Type, Status, StartDate, EndDate,
       ExpectedRevenue, BudgetedCost, ActualCost, ExpectedResponse,
       NumberSent, IsActive, Description,
       NumberOfLeads, NumberOfConvertedLeads, NumberOfContacts,
       NumberOfResponses, NumberOfWonOpportunities, NumberOfOpportunities,
       AmountAllOpportunities, AmountWonOpportunities,
       HierarchyNumberOfLeads, HierarchyNumberOfConvertedLeads,
       HierarchyNumberOfContacts, HierarchyNumberOfResponses,
       HierarchyNumberOfWonOpportunities, HierarchyNumberOfOpportunities,
       HierarchyAmountAllOpportunities, HierarchyAmountWonOpportunities,
       HierarchyNumberSent, HierarchyExpectedRevenue,
       HierarchyBudgetedCost, HierarchyActualCost,
       OwnerId, CampaignMemberRecordTypeId,
       IsDeleted, CreatedDate, LastModifiedDate
FROM Campaign
WHERE IsDeleted = false
ORDER BY CreatedDate DESC
```

## Sample CDM Output

```json
{
  "id": "701Hn00000AbCdEFG",
  "campaign_name": "FY2026 Q2 Webinar Series",
  "parent_campaign_id": "701Hn00000XyZAbCD",
  "campaign_type": "Webinar",
  "status": "In Progress",
  "start_date": "2026-04-01",
  "end_date": "2026-06-30",
  "expected_revenue": 250000.00,
  "budgeted_cost": 35000.00,
  "actual_cost": 22500.00,
  "expected_response_percent": 18.5,
  "number_sent": 15000,
  "is_active": true,
  "description": "Quarterly webinar series targeting enterprise prospects.",
  "leads_count": 320,
  "converted_leads_count": 85,
  "contacts_count": 210,
  "responses_count": 145,
  "won_opportunities_count": 12,
  "opportunities_count": 42,
  "amount_all_opportunities": 1850000.00,
  "amount_won_opportunities": 620000.00,
  "hierarchy_leads_count": 890,
  "hierarchy_converted_leads_count": 240,
  "hierarchy_contacts_count": 580,
  "hierarchy_responses_count": 390,
  "hierarchy_won_opportunities_count": 35,
  "hierarchy_opportunities_count": 110,
  "hierarchy_amount_all_opportunities": 5200000.00,
  "hierarchy_amount_won_opportunities": 1800000.00,
  "hierarchy_number_sent": 45000,
  "hierarchy_expected_revenue": 750000.00,
  "hierarchy_budgeted_cost": 105000.00,
  "hierarchy_actual_cost": 68000.00,
  "owner_id": "005Hn00000AbCdEFG",
  "campaign_member_record_type_id": null,
  "is_deleted": false,
  "created_at": "2026-02-01T10:00:00.000Z",
  "updated_at": "2026-02-18T16:45:00.000Z"
}
```

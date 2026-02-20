# CDM to Salesforce Campaign Field Mapping

Mapping reference for transforming Common Data Model (CDM) Campaign records into Salesforce Campaign API format.

---

## Writable Field Mappings

These fields can be set when creating or updating Campaign records via the Salesforce API.

| CDM Field | Salesforce Field | Type | Required | Notes |
|---|---|---|---|---|
| `campaign_name` | `Name` | string | **Yes** | Max 80 characters. Only required field for create. |
| `parent_campaign_id` | `ParentId` | reference | No | Must be a valid Campaign ID. Max 5 hierarchy levels. |
| `campaign_type` | `Type` | picklist | No | Must match an active picklist value. |
| `status` | `Status` | picklist | No | Defaults to "Planned" if not specified. |
| `start_date` | `StartDate` | date | No | Format: YYYY-MM-DD. |
| `end_date` | `EndDate` | date | No | Format: YYYY-MM-DD. Should be >= StartDate. |
| `expected_revenue` | `ExpectedRevenue` | currency | No | Numeric value with up to 2 decimal places. |
| `budgeted_cost` | `BudgetedCost` | currency | No | Numeric value with up to 2 decimal places. |
| `actual_cost` | `ActualCost` | currency | No | Numeric value with up to 2 decimal places. |
| `expected_response_percent` | `ExpectedResponse` | percent | No | Numeric percentage (e.g., 25.0 for 25%). |
| `number_sent` | `NumberSent` | double | No | Whole number. Manually entered count. |
| `is_active` | `IsActive` | boolean | No | Defaults to false. Controls lookup visibility. |
| `description` | `Description` | textarea | No | Max 32,000 characters. |
| `owner_id` | `OwnerId` | reference | No | Valid User ID. Defaults to API user on create. |
| `campaign_member_record_type_id` | `CampaignMemberRecordTypeId` | reference | No | Valid RecordType ID for CampaignMember. |

---

## Read-Only Fields (Not Mappable on Inbound)

These fields are computed by Salesforce and cannot be set via the API.

### Aggregate Statistics
| CDM Field | Salesforce Field | Description |
|---|---|---|
| `leads_count` | `NumberOfLeads` | Count of associated Leads |
| `converted_leads_count` | `NumberOfConvertedLeads` | Count of converted Leads |
| `contacts_count` | `NumberOfContacts` | Count of associated Contacts |
| `responses_count` | `NumberOfResponses` | Count of responded CampaignMembers |
| `won_opportunities_count` | `NumberOfWonOpportunities` | Count of won Opportunities |
| `opportunities_count` | `NumberOfOpportunities` | Count of all Opportunities |
| `amount_all_opportunities` | `AmountAllOpportunities` | Sum of all Opportunity amounts |
| `amount_won_opportunities` | `AmountWonOpportunities` | Sum of won Opportunity amounts |

### Hierarchy Rollups
| CDM Field | Salesforce Field | Description |
|---|---|---|
| `hierarchy_leads_count` | `HierarchyNumberOfLeads` | Hierarchy total leads |
| `hierarchy_converted_leads_count` | `HierarchyNumberOfConvertedLeads` | Hierarchy converted leads |
| `hierarchy_contacts_count` | `HierarchyNumberOfContacts` | Hierarchy total contacts |
| `hierarchy_responses_count` | `HierarchyNumberOfResponses` | Hierarchy total responses |
| `hierarchy_won_opportunities_count` | `HierarchyNumberOfWonOpportunities` | Hierarchy won opportunities |
| `hierarchy_opportunities_count` | `HierarchyNumberOfOpportunities` | Hierarchy total opportunities |
| `hierarchy_amount_all_opportunities` | `HierarchyAmountAllOpportunities` | Hierarchy total opportunity value |
| `hierarchy_amount_won_opportunities` | `HierarchyAmountWonOpportunities` | Hierarchy won opportunity value |
| `hierarchy_number_sent` | `HierarchyNumberSent` | Hierarchy total sent |
| `hierarchy_expected_revenue` | `HierarchyExpectedRevenue` | Hierarchy expected revenue |
| `hierarchy_budgeted_cost` | `HierarchyBudgetedCost` | Hierarchy budgeted cost |
| `hierarchy_actual_cost` | `HierarchyActualCost` | Hierarchy actual cost |

### System Fields
| CDM Field | Salesforce Field | Description |
|---|---|---|
| `id` | `Id` | System-generated on create. Use for update/upsert. |
| `is_deleted` | `IsDeleted` | System-managed soft-delete flag |
| `created_at` | `CreatedDate` | System-generated creation timestamp |
| `updated_at` | `LastModifiedDate` | System-generated modification timestamp |

---

## Transformation Rules

### Date Fields
- CDM dates use `YYYY-MM-DD` format (ISO 8601 date only).
- Salesforce Campaign date fields (`StartDate`, `EndDate`) also use `YYYY-MM-DD`.
- No conversion needed; pass through directly.

### Currency Fields
- CDM stores currency as numeric values.
- Salesforce accepts numeric values and applies the org's default currency or the record's `CurrencyIsoCode` (multi-currency orgs).
- No explicit currency code mapping is required for single-currency orgs.

### Boolean Fields
- CDM uses standard JSON booleans (`true`/`false`).
- Salesforce accepts `true`/`false` or `1`/`0`.
- Direct pass-through is recommended.

### Picklist Fields
- CDM enum values align with Salesforce standard picklist values.
- Custom picklist values in the target org must be validated before mapping.
- Invalid picklist values will cause `INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST` errors if the picklist is restricted.

### Null Handling
- Setting a CDM field to `null` clears the corresponding Salesforce field.
- Omitting a field from the payload leaves the Salesforce field unchanged (on update).
- Required fields cannot be set to `null`.

---

## Sample Create Payload

```json
{
  "Name": "FY2026 Q2 Webinar Series",
  "Type": "Webinar",
  "Status": "Planned",
  "StartDate": "2026-04-01",
  "EndDate": "2026-06-30",
  "ExpectedRevenue": 250000.00,
  "BudgetedCost": 35000.00,
  "IsActive": true,
  "Description": "Quarterly webinar series targeting enterprise prospects in financial services.",
  "ExpectedResponse": 18.5,
  "NumberSent": 15000
}
```

## Minimum Create Payload

```json
{
  "Name": "New Campaign"
}
```

# Opportunity Field Reference

Complete reference for all standard and common custom fields on the Salesforce Opportunity object.

**Object Name:** Opportunity
**Key Prefix:** 006
**API Name:** Opportunity
**Label:** Opportunity / Opportunities

---

## Identity Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Id` | Opportunity ID | id | 18 | Yes | No | No | Unique 18-character Salesforce record identifier with key prefix `006`. |
| `OwnerId` | Owner ID | reference | 18 | Yes | Yes | Yes | User who owns the Opportunity. Defaults to the creating user. References `User`. |
| `Name` | Opportunity Name | string | 120 | Yes | Yes | Yes | Primary display name for the Opportunity. Used in list views, reports, and search. |
| `IsDeleted` | Deleted | boolean | -- | No | No | No | System flag indicating the record is in the Recycle Bin. Only visible via `queryAll`. |

---

## Account and Contact Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `AccountId` | Account ID | reference | 18 | No | Yes | Yes | Lookup to the parent Account. While not strictly required, best practice is to always associate an Opportunity with an Account. |
| `ContactId` | Contact ID | reference | 18 | No | Yes | Yes | Primary Contact for this Opportunity. Separate from OpportunityContactRole records. Available when Contact Roles on Opportunities feature is enabled. |

---

## Deal Information Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Description` | Description | textarea | 32000 | No | Yes | Yes | Free-text field for detailed notes about the deal. |
| `Type` | Opportunity Type | picklist | 255 | No | Yes | Yes | Categorizes the deal by customer relationship type. |
| `NextStep` | Next Step | string | 255 | No | Yes | Yes | Brief description of the next action required to advance the deal. |
| `LeadSource` | Lead Source | picklist | 255 | No | Yes | Yes | Channel or method through which the lead was originally acquired. |
| `CampaignId` | Campaign ID | reference | 18 | No | Yes | Yes | Primary Campaign that sourced or influenced this Opportunity. References `Campaign`. |
| `Pricebook2Id` | Price Book ID | reference | 18 | No | Yes | Yes | Price Book used for line item pricing. Must be set before adding OpportunityLineItem records. References `Pricebook2`. |
| `HasOpportunityLineItem` | Has Line Item | boolean | -- | No | No | No | Read-only. `true` if the Opportunity has one or more OpportunityLineItem records. |
| `TotalOpportunityQuantity` | Quantity | double | -- | No | Yes | Yes | Aggregate quantity across all products. Auto-calculated when line items exist. |

### Type Picklist Values

| Value | Description |
|---|---|
| `Existing Customer - Upgrade` | Current customer upgrading their subscription or product tier. |
| `Existing Customer - Replacement` | Current customer replacing an existing product with a new one. |
| `Existing Customer - Downgrade` | Current customer reducing their subscription or product tier. |
| `New Customer` | Prospect who is not yet a customer. |

### LeadSource Picklist Values

| Value | Description |
|---|---|
| `Web` | Lead originated from a website form or online interaction. |
| `Phone Inquiry` | Lead originated from an inbound phone call. |
| `Partner Referral` | Lead was referred by a partner organization. |
| `Purchased List` | Lead was acquired from a purchased marketing list. |
| `Other` | Lead source does not match any defined category. |

---

## Financial Fields

| Field API Name | Label | Type | Precision/Scale | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `Amount` | Amount | currency | 18,2 | No | Yes | Yes | Estimated total sale amount. Becomes read-only when line items are present (equals sum of line item totals). |
| `Probability` | Probability (%) | percent | 3,0 | No | Yes | Yes | Percentage likelihood of closing (0-100). Auto-set based on StageName but can be manually overridden. |
| `ExpectedRevenue` | Expected Revenue | currency | 18,2 | No | No | No | Read-only calculated field: `Amount * (Probability / 100)`. |
| `IqScore` | IQ Score | double | 18,2 | No | No | No | Einstein Opportunity Score (1-99). Requires Einstein Opportunity Scoring feature. Read-only. |

---

## Stage and Forecast Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `StageName` | Stage | picklist | 255 | Yes | Yes | Yes | Current position in the sales process. Drives IsClosed, IsWon, Probability, and ForecastCategory. |
| `IsClosed` | Closed | boolean | -- | No | No | No | Read-only. `true` when StageName is a closed stage (Closed Won or Closed Lost). |
| `IsWon` | Won | boolean | -- | No | No | No | Read-only. `true` only when StageName is `Closed Won`. |
| `ForecastCategory` | Forecast Category | picklist | 255 | No | No | No | Internal forecast category for reporting. Automatically derived. Read-only. |
| `ForecastCategoryName` | Forecast Category Name | picklist | 255 | No | Yes | Yes | User-facing forecast category. Defaults based on StageName but can be overridden. |

### StageName Picklist Values

| Value | IsClosed | IsWon | Default Probability | Default Forecast Category | Description |
|---|---|---|---|---|---|
| `Prospecting` | false | false | 10% | Pipeline | Initial identification of a potential deal. |
| `Qualification` | false | false | 10% | Pipeline | Determining if the prospect meets basic qualification criteria. |
| `Needs Analysis` | false | false | 20% | Pipeline | Analyzing the prospect's business requirements and pain points. |
| `Value Proposition` | false | false | 50% | Pipeline | Presenting the value and ROI of the proposed solution. |
| `Id. Decision Makers` | false | false | 60% | Best Case | Identifying and engaging all key decision makers. |
| `Perception Analysis` | false | false | 70% | Best Case | Evaluating the prospect's perception of the solution and competitive position. |
| `Proposal/Price Quote` | false | false | 75% | Commit | Formal proposal or price quote has been delivered. |
| `Negotiation/Review` | false | false | 90% | Commit | Active negotiation on terms, pricing, or contract details. |
| `Closed Won` | true | true | 100% | Closed | Deal has been won and the contract is signed. |
| `Closed Lost` | true | false | 0% | Omitted | Deal has been lost to a competitor, budget constraints, or other reason. |

### ForecastCategoryName Picklist Values

| Value | Description |
|---|---|
| `Omitted` | Opportunity is excluded from all forecast calculations. |
| `Pipeline` | Opportunity is in the early pipeline and included in pipeline totals. |
| `Best Case` | Opportunity is included in best-case forecast projections. |
| `Commit` | Opportunity is committed and expected to close in the forecast period. |
| `Closed` | Opportunity has been closed (won or lost). |

---

## Date Fields

| Field API Name | Label | Type | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|
| `CloseDate` | Close Date | date | Yes | Yes | Yes | Expected or actual close date. Format: `YYYY-MM-DD` (date only, no time component). |
| `CreatedDate` | Created Date | datetime | No | No | No | Timestamp of record creation. ISO 8601 format. |
| `LastModifiedDate` | Last Modified Date | datetime | No | No | No | Timestamp of the most recent modification. ISO 8601 format. |
| `SystemModstamp` | System Modstamp | datetime | No | No | No | System-level modification timestamp including automated process changes. |
| `LastActivityDate` | Last Activity | date | No | No | No | Date of the most recent Task or Event. Automatically maintained. |
| `LastViewedDate` | Last Viewed Date | datetime | No | No | No | When the current user last viewed this record. Null if never viewed. |
| `LastReferencedDate` | Last Referenced Date | datetime | No | No | No | When the current user last viewed or referenced this record in a lookup. |

---

## System Fields

| Field API Name | Label | Type | Length | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|---|
| `CreatedById` | Created By ID | reference | 18 | No | No | No | User who created the record. References `User`. |
| `LastModifiedById` | Last Modified By ID | reference | 18 | No | No | No | User who last modified the record. References `User`. |
| `FiscalQuarter` | Fiscal Quarter | int | -- | No | No | No | Fiscal quarter (1-4) derived from CloseDate and org fiscal year settings. |
| `FiscalYear` | Fiscal Year | int | -- | No | No | No | Fiscal year derived from CloseDate and org fiscal year settings. |
| `Fiscal` | Fiscal Period | string | 6 | No | No | No | Combined fiscal period string (e.g., `2026 2`). Derived from CloseDate. |
| `HasOpenActivity` | Has Open Activity | boolean | -- | No | No | No | Read-only. `true` if there are open (incomplete) Tasks or Events. |
| `HasOverdueTask` | Has Overdue Task | boolean | -- | No | No | No | Read-only. `true` if there are Tasks past their due date. |
| `LastAmountChangedHistoryId` | Last Amount Changed History ID | reference | 18 | No | No | No | Most recent OpportunityHistory record for Amount changes. |
| `LastCloseDateChangedHistoryId` | Last Close Date Changed History ID | reference | 18 | No | No | No | Most recent OpportunityHistory record for CloseDate changes. |

---

## Common Custom Fields

| Field API Name | Label | Type | Required | Createable | Updateable | Description |
|---|---|---|---|---|---|---|
| `Budget_Confirmed__c` | Budget Confirmed | boolean | No | Yes | Yes | Checkbox indicating whether the prospect's budget for this deal has been confirmed. |
| `Discovery_Completed__c` | Discovery Completed | boolean | No | Yes | Yes | Checkbox indicating whether the discovery phase has been completed. |
| `ROI_Analysis_Completed__c` | ROI Analysis Completed | boolean | No | Yes | Yes | Checkbox indicating whether an ROI analysis has been completed and presented. |
| `Loss_Reason__c` | Loss Reason | picklist | No | Yes | Yes | Reason the deal was lost. Typically required via validation rule when StageName is `Closed Lost`. |

### Loss_Reason__c Picklist Values

| Value | Description |
|---|---|
| `Lost to Competitor` | A competitor was selected over our solution. |
| `No Budget` | The prospect did not have sufficient budget allocated. |
| `No Decision/Non-Responsive` | The prospect stopped responding or could not make a decision. |
| `Price` | The prospect found the pricing unacceptable. |
| `Other` | The loss reason does not fit predefined categories. |

---

## Notes

- Fields marked as **Required = Yes** must be provided when creating a new record via the API.
- **Createable = No** fields are system-managed and cannot be set during record creation.
- **Updateable = No** fields cannot be modified after creation (or are always system-managed).
- Custom fields (ending in `__c`) may vary by Salesforce org configuration.
- Picklist values shown are standard defaults; actual values depend on org customization.
- The `IqScore` field requires the Einstein Opportunity Scoring feature to be enabled in the org.

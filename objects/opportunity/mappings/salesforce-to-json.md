# Salesforce to CDM Mapping: Opportunity

Mapping reference from Salesforce Opportunity API field names to Common Data Model (CDM) snake_case fields.

**Version:** 1.0
**Direction:** Salesforce --> CDM

---

## Field Mappings

| Salesforce Field | CDM Field | Type (SF) | Type (CDM) | Notes |
|---|---|---|---|---|
| `Id` | `id` | id | string | 18-character Salesforce ID. |
| `AccountId` | `account_id` | reference | string/null | Null if no Account is associated. |
| `Name` | `deal_name` | string | string | Direct string mapping. |
| `Description` | `description` | textarea | string/null | Null if not populated. |
| `StageName` | `stage` | picklist | string | Picklist values pass through unchanged. |
| `Amount` | `amount` | currency | number/null | Stripped of currency formatting; plain numeric value. |
| `Probability` | `probability_percent` | percent | number/null | Integer 0-100. |
| `ExpectedRevenue` | `expected_revenue` | currency | number/null | Calculated: Amount * Probability / 100. |
| `TotalOpportunityQuantity` | `quantity` | double | number/null | Null if not set or no line items. |
| `CloseDate` | `close_date` | date | string (date) | Format: `YYYY-MM-DD`. No transformation needed. |
| `Type` | `deal_type` | picklist | string/null | Null if not set. Values pass through unchanged. |
| `NextStep` | `next_step` | string | string/null | Null if not populated. |
| `LeadSource` | `lead_source` | picklist | string/null | Null if not set. Values pass through unchanged. |
| `IsClosed` | `is_closed` | boolean | boolean | Derived from StageName. Always present. |
| `IsWon` | `is_won` | boolean | boolean | Derived from StageName. Always present. |
| `ForecastCategoryName` | `forecast_category` | picklist | string/null | User-facing forecast category. |
| `CampaignId` | `campaign_id` | reference | string/null | Null if no Campaign is associated. |
| `HasOpportunityLineItem` | `has_line_items` | boolean | boolean | Always present. |
| `Pricebook2Id` | `price_book_id` | reference | string/null | Null if no Price Book is associated. |
| `OwnerId` | `owner_id` | reference | string | Always populated. |
| `ContactId` | `contact_id` | reference | string/null | Null if no primary Contact is set. |
| `FiscalQuarter` | `fiscal_quarter` | int | integer/null | 1-4. Derived from CloseDate. |
| `FiscalYear` | `fiscal_year` | int | integer/null | Derived from CloseDate. |
| `CreatedDate` | `created_at` | datetime | string (datetime) | ISO 8601 format. |
| `LastModifiedDate` | `updated_at` | datetime | string (datetime) | ISO 8601 format. |

---

## Salesforce Fields NOT Mapped to CDM

The following Salesforce fields are available in API responses but are **not** included in the CDM schema. They can be accessed via the raw Salesforce response if needed.

| Salesforce Field | Reason |
|---|---|
| `ForecastCategory` | Internal system field; CDM uses `ForecastCategoryName` instead. |
| `Fiscal` | Combined fiscal period string; CDM uses separate `fiscal_quarter` and `fiscal_year`. |
| `CreatedById` | System audit field. Include in CDM extensions if needed. |
| `LastModifiedById` | System audit field. Include in CDM extensions if needed. |
| `SystemModstamp` | Internal system timestamp. CDM uses `updated_at` (LastModifiedDate) instead. |
| `LastActivityDate` | Activity tracking field. Include in CDM extensions if needed. |
| `LastViewedDate` | User-specific view tracking. Not relevant for data integration. |
| `LastReferencedDate` | User-specific reference tracking. Not relevant for data integration. |
| `HasOpenActivity` | Activity tracking flag. Include in CDM extensions if needed. |
| `HasOverdueTask` | Task tracking flag. Include in CDM extensions if needed. |
| `LastAmountChangedHistoryId` | History tracking reference. Include in CDM extensions if needed. |
| `LastCloseDateChangedHistoryId` | History tracking reference. Include in CDM extensions if needed. |
| `IsDeleted` | Recycle Bin flag. Typically filtered out in standard queries. |
| `IqScore` | Einstein feature-specific. Include in CDM extensions if needed. |
| `Budget_Confirmed__c` | Custom field. Include in CDM extensions if needed. |
| `Discovery_Completed__c` | Custom field. Include in CDM extensions if needed. |
| `ROI_Analysis_Completed__c` | Custom field. Include in CDM extensions if needed. |
| `Loss_Reason__c` | Custom field. Include in CDM extensions if needed. |

---

## Transformation Notes

| Transformation | Description |
|---|---|
| `currency_to_numeric` | Salesforce currency values (e.g., `150000.00`) map to plain numbers in CDM. No currency symbol in either format. |
| `date_format_YYYY-MM-DD` | Salesforce `CloseDate` (`2026-06-30`) maps directly to CDM `close_date`. No transformation needed. |
| `datetime_iso8601` | Salesforce datetime (`2026-01-15T09:30:00.000+0000`) maps to CDM ISO 8601 (`2026-01-15T09:30:00.000Z`). Normalize timezone to UTC `Z` suffix. |

---

## Example: API Response to CDM

Salesforce API response:
```json
{
  "Id": "006Hn00001ABcDEF",
  "Name": "Acme Corp - Enterprise License",
  "StageName": "Proposal/Price Quote",
  "Amount": 150000.00,
  "Probability": 75,
  "ExpectedRevenue": 112500.00,
  "CloseDate": "2026-06-30",
  "IsClosed": false,
  "IsWon": false,
  "OwnerId": "005Hn00000AbCdEF",
  "CreatedDate": "2026-01-15T09:30:00.000+0000",
  "LastModifiedDate": "2026-02-10T14:22:00.000+0000"
}
```

CDM output:
```json
{
  "id": "006Hn00001ABcDEF",
  "deal_name": "Acme Corp - Enterprise License",
  "stage": "Proposal/Price Quote",
  "amount": 150000.00,
  "probability_percent": 75,
  "expected_revenue": 112500.00,
  "close_date": "2026-06-30",
  "is_closed": false,
  "is_won": false,
  "owner_id": "005Hn00000AbCdEF",
  "created_at": "2026-01-15T09:30:00.000Z",
  "updated_at": "2026-02-10T14:22:00.000Z"
}
```

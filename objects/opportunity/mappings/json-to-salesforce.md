# CDM to Salesforce Mapping: Opportunity

Mapping reference from Common Data Model (CDM) snake_case fields to Salesforce Opportunity API field names.

**Version:** 1.0
**Direction:** CDM --> Salesforce

---

## Field Mappings

| CDM Field | Salesforce Field | Type | Required | Writable | Notes |
|---|---|---|---|---|---|
| `id` | `Id` | id | Yes | No | Auto-generated on create. Omit in POST requests. |
| `account_id` | `AccountId` | reference | No | Yes | Must be a valid Account ID. |
| `deal_name` | `Name` | string | Yes | Yes | Max 120 characters. Required on create. |
| `description` | `Description` | textarea | No | Yes | Max 32,000 characters. |
| `stage` | `StageName` | picklist | Yes | Yes | Required on create. Must match an active picklist value. |
| `amount` | `Amount` | currency | No | Yes | Non-negative. Read-only when line items exist. |
| `probability_percent` | `Probability` | percent | No | Yes | Integer 0-100. Auto-set by stage but overridable. |
| `expected_revenue` | `ExpectedRevenue` | currency | No | **No** | Read-only. Do not include in create/update payloads. |
| `quantity` | `TotalOpportunityQuantity` | double | No | Yes | Auto-calculated when line items exist. |
| `close_date` | `CloseDate` | date | Yes | Yes | Format: `YYYY-MM-DD`. Required on create. |
| `deal_type` | `Type` | picklist | No | Yes | Must match active picklist value if provided. |
| `next_step` | `NextStep` | string | No | Yes | Max 255 characters. |
| `lead_source` | `LeadSource` | picklist | No | Yes | Must match active picklist value if provided. |
| `is_closed` | `IsClosed` | boolean | No | **No** | Read-only. Do not include in create/update payloads. |
| `is_won` | `IsWon` | boolean | No | **No** | Read-only. Do not include in create/update payloads. |
| `forecast_category` | `ForecastCategoryName` | picklist | No | Yes | Maps to ForecastCategoryName, not ForecastCategory. |
| `campaign_id` | `CampaignId` | reference | No | Yes | Must be a valid Campaign ID. |
| `has_line_items` | `HasOpportunityLineItem` | boolean | No | **No** | Read-only. Do not include in create/update payloads. |
| `price_book_id` | `Pricebook2Id` | reference | No | Yes | Must be set before adding line items. |
| `owner_id` | `OwnerId` | reference | Yes | Yes | Defaults to creating user if omitted. |
| `contact_id` | `ContactId` | reference | No | Yes | Primary Contact for the Opportunity. |
| `fiscal_quarter` | `FiscalQuarter` | int | No | **No** | Read-only. Do not include in create/update payloads. |
| `fiscal_year` | `FiscalYear` | int | No | **No** | Read-only. Do not include in create/update payloads. |
| `created_at` | `CreatedDate` | datetime | No | **No** | Read-only. Do not include in create/update payloads. |
| `updated_at` | `LastModifiedDate` | datetime | No | **No** | Read-only. Do not include in create/update payloads. |

---

## Read-Only Fields (Do Not Send to Salesforce)

The following CDM fields map to read-only Salesforce fields and must **not** be included in create or update API payloads:

- `id` (on create only; required for update/upsert)
- `expected_revenue` --> `ExpectedRevenue`
- `is_closed` --> `IsClosed`
- `is_won` --> `IsWon`
- `has_line_items` --> `HasOpportunityLineItem`
- `fiscal_quarter` --> `FiscalQuarter`
- `fiscal_year` --> `FiscalYear`
- `created_at` --> `CreatedDate`
- `updated_at` --> `LastModifiedDate`

---

## Transformation Notes

| Transformation | Description |
|---|---|
| `numeric_to_currency` | Plain numeric value (e.g., `150000.00`) maps directly to Salesforce currency. No currency symbol needed. |
| `date_format_YYYY-MM-DD` | CDM `close_date` uses `YYYY-MM-DD` format, which matches Salesforce's `CloseDate` format exactly. |
| `datetime_iso8601` | CDM uses ISO 8601 (`2026-01-15T09:30:00.000Z`), matching Salesforce datetime format. |

---

## Example: Create Payload

CDM input:
```json
{
  "deal_name": "Acme Corp - Enterprise License",
  "stage": "Qualification",
  "close_date": "2026-06-30",
  "amount": 150000.00,
  "account_id": "001Hn00001XyZAbC"
}
```

Salesforce API payload:
```json
{
  "Name": "Acme Corp - Enterprise License",
  "StageName": "Qualification",
  "CloseDate": "2026-06-30",
  "Amount": 150000.00,
  "AccountId": "001Hn00001XyZAbC"
}
```

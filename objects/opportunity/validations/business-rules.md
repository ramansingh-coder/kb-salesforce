# Opportunity Business Rules

Comprehensive business rules, constraints, and behavioral specifications for the Salesforce Opportunity object.

---

## 1. Required Field Rules

### Rule 1.1: Name, StageName, and CloseDate Are Required on Create

**Fields:** `Name`, `StageName`, `CloseDate`
**Enforcement:** System-level (cannot be bypassed)
**Applies to:** Record creation (POST)

Every new Opportunity must have these three fields populated:

- **Name**: Non-empty string, max 120 characters. Serves as the primary identifier for the deal.
- **StageName**: Must match an active picklist value in the Opportunity Stage metadata.
- **CloseDate**: Valid date in `YYYY-MM-DD` format. No time component.

Attempting to create an Opportunity without any of these fields results in a `REQUIRED_FIELD_MISSING` error.

### Rule 1.2: OwnerId Defaults to Creating User

**Field:** `OwnerId`
**Enforcement:** System-level
**Applies to:** Record creation (POST)

If `OwnerId` is not specified during creation, Salesforce automatically sets it to the ID of the user making the API call. The owner must be an active User with the appropriate profile and permissions.

---

## 2. Amount Rules

### Rule 2.1: Amount Must Be Non-Negative

**Field:** `Amount`
**Enforcement:** Validation rule (recommended)
**Formula:** `Amount < 0`

The Amount field should not contain negative values. While Salesforce does not enforce this at the system level, a validation rule should be implemented:

```
Amount < 0
```
**Error:** "Amount cannot be negative."

### Rule 2.2: Amount Is Overridden by Line Item Totals

**Fields:** `Amount`, `HasOpportunityLineItem`
**Enforcement:** System-level
**Applies to:** Record update (PATCH)

When an Opportunity has associated `OpportunityLineItem` records (`HasOpportunityLineItem = true`):

- The `Amount` field becomes **read-only**.
- `Amount` is automatically calculated as the sum of all `OpportunityLineItem.TotalPrice` values.
- Any value sent for `Amount` in an API update payload is **silently ignored**.
- To change the total amount, modify the individual line items instead.

### Rule 2.3: Amount Required on Closed Won (Custom)

**Fields:** `Amount`, `StageName`
**Enforcement:** Validation rule (recommended)
**Formula:** `ISPICKVAL(StageName, 'Closed Won') && ISBLANK(Amount)`

When closing an Opportunity as won, the Amount should be populated to ensure accurate revenue reporting:

```
ISPICKVAL(StageName, 'Closed Won') && ISBLANK(Amount)
```
**Error:** "Amount is required when closing an Opportunity as Won."

---

## 3. Probability Rules

### Rule 3.1: Probability Must Be Between 0 and 100

**Field:** `Probability`
**Enforcement:** Validation rule (recommended)
**Formula:** `Probability < 0 || Probability > 100`

Probability represents a percentage and must fall within the valid range:

```
Probability < 0 || Probability > 100
```
**Error:** "Probability must be between 0 and 100."

### Rule 3.2: Probability Auto-Set by StageName

**Fields:** `Probability`, `StageName`
**Enforcement:** System-level

When `StageName` is changed, Salesforce automatically resets `Probability` to the default value for that stage:

| Stage | Default Probability |
|---|---|
| Prospecting | 10% |
| Qualification | 10% |
| Needs Analysis | 20% |
| Value Proposition | 50% |
| Id. Decision Makers | 60% |
| Perception Analysis | 70% |
| Proposal/Price Quote | 75% |
| Negotiation/Review | 90% |
| Closed Won | 100% |
| Closed Lost | 0% |

**Important:** To preserve a custom Probability during a stage change, include both `StageName` and `Probability` in the same API call. If only `StageName` is updated, the Probability resets to the stage default.

---

## 4. CloseDate Rules

### Rule 4.1: CloseDate Should Be a Future Date for Open Opportunities

**Fields:** `CloseDate`, `IsClosed`
**Enforcement:** Validation rule (recommended)
**Formula:** `NOT(IsClosed) && CloseDate < TODAY() && ISCHANGED(CloseDate)`

Open Opportunities should generally have a future close date. A past close date on an open Opportunity indicates the deal is overdue:

```
NOT(IsClosed) && CloseDate < TODAY() && ISCHANGED(CloseDate)
```
**Error:** "Close Date should not be set to a past date for open Opportunities."

**Note:** This rule uses `ISCHANGED(CloseDate)` to only fire when the date is actively being changed, allowing existing records with past dates to be updated on other fields without triggering the validation.

### Rule 4.2: CloseDate Is Date-Only (No Time Component)

**Field:** `CloseDate`
**Enforcement:** System-level

`CloseDate` is a Salesforce `date` type field, not `datetime`. It must be provided in `YYYY-MM-DD` format without any time or timezone component. Sending a datetime value may cause unexpected behavior or API errors.

### Rule 4.3: CloseDate Drives Fiscal Period Fields

**Fields:** `CloseDate`, `FiscalQuarter`, `FiscalYear`, `Fiscal`
**Enforcement:** System-level

The following fields are automatically derived from `CloseDate` based on the organization's fiscal year configuration:

- `FiscalQuarter`: Integer 1-4 representing the fiscal quarter.
- `FiscalYear`: Integer representing the fiscal year.
- `Fiscal`: String combining year and quarter (e.g., `2026 2`).

These fields update automatically whenever `CloseDate` changes. They cannot be set directly.

---

## 5. StageName Behavioral Rules

### Rule 5.1: StageName Drives IsClosed and IsWon

**Fields:** `StageName`, `IsClosed`, `IsWon`
**Enforcement:** System-level

`IsClosed` and `IsWon` are read-only boolean fields derived from `StageName`:

- `IsClosed = true` when `StageName` is `Closed Won` or `Closed Lost`.
- `IsWon = true` only when `StageName` is `Closed Won`.
- These fields cannot be set directly. Attempting to include them in an API payload results in an error or they are silently ignored.

### Rule 5.2: StageName Drives ForecastCategory

**Fields:** `StageName`, `ForecastCategory`, `ForecastCategoryName`
**Enforcement:** System-level (default assignment)

Each stage has a default `ForecastCategoryName` that is automatically assigned:

| Stage | Default ForecastCategoryName |
|---|---|
| Prospecting | Pipeline |
| Qualification | Pipeline |
| Needs Analysis | Pipeline |
| Value Proposition | Pipeline |
| Id. Decision Makers | Best Case |
| Perception Analysis | Best Case |
| Proposal/Price Quote | Commit |
| Negotiation/Review | Commit |
| Closed Won | Closed |
| Closed Lost | Omitted |

`ForecastCategoryName` can be manually overridden. `ForecastCategory` (internal) is always system-managed and read-only.

### Rule 5.3: StageName Must Be a Valid Picklist Value

**Field:** `StageName`
**Enforcement:** System-level

The value provided for `StageName` must exactly match an active picklist value defined in the Opportunity Stage metadata. Invalid values result in an `INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST` error.

### Rule 5.4: Loss Reason Required on Closed Lost (Custom)

**Fields:** `StageName`, `Loss_Reason__c`
**Enforcement:** Validation rule (recommended)
**Formula:** `ISPICKVAL(StageName, 'Closed Lost') && ISPICKVAL(Loss_Reason__c, '')`

When an Opportunity is closed as lost, the Loss Reason should be captured:

```
ISPICKVAL(StageName, 'Closed Lost') && ISPICKVAL(Loss_Reason__c, '')
```
**Error:** "Please provide a Loss Reason when closing an Opportunity as Lost."

---

## 6. Line Item and Price Book Rules

### Rule 6.1: Line Items Require Pricebook2Id

**Fields:** `Pricebook2Id`, `HasOpportunityLineItem`
**Enforcement:** System-level

Before any `OpportunityLineItem` records can be created on an Opportunity, the `Pricebook2Id` field must be set to a valid, active Price Book:

- The Price Book must be active (`IsActive = true` on the `Pricebook2` record).
- Products added as line items must have corresponding `PricebookEntry` records in the selected Price Book.

### Rule 6.2: Price Book Cannot Be Changed With Existing Line Items

**Fields:** `Pricebook2Id`, `HasOpportunityLineItem`
**Enforcement:** System-level

Once an Opportunity has line items, the `Pricebook2Id` cannot be changed:

- Attempting to change it results in a `FIELD_INTEGRITY_EXCEPTION` error.
- To change the Price Book, all existing line items must be deleted first.

### Rule 6.3: Amount Becomes Read-Only With Line Items

**Fields:** `Amount`, `HasOpportunityLineItem`
**Enforcement:** System-level

See Rule 2.2. When line items exist, `Amount` equals the sum of all line item `TotalPrice` values and cannot be directly modified.

---

## 7. Sales Methodology Rules (Custom)

### Rule 7.1: Discovery Required Before Value Proposition

**Fields:** `Discovery_Completed__c`, `StageName`
**Enforcement:** Validation rule (recommended)

The discovery phase must be completed before advancing to Value Proposition or any later stage:

```
NOT(Discovery_Completed__c) && (
  ISPICKVAL(StageName, 'Value Proposition') ||
  ISPICKVAL(StageName, 'Id. Decision Makers') ||
  ISPICKVAL(StageName, 'Perception Analysis') ||
  ISPICKVAL(StageName, 'Proposal/Price Quote') ||
  ISPICKVAL(StageName, 'Negotiation/Review') ||
  ISPICKVAL(StageName, 'Closed Won')
)
```
**Error:** "Discovery must be completed before advancing to the Value Proposition stage."

### Rule 7.2: Budget Confirmed Before Proposal

**Fields:** `Budget_Confirmed__c`, `StageName`
**Enforcement:** Validation rule (recommended)

Budget must be confirmed before advancing to Proposal/Price Quote or later stages:

```
NOT(Budget_Confirmed__c) && (
  ISPICKVAL(StageName, 'Proposal/Price Quote') ||
  ISPICKVAL(StageName, 'Negotiation/Review') ||
  ISPICKVAL(StageName, 'Closed Won')
)
```
**Error:** "Budget must be confirmed before advancing to the Proposal stage."

### Rule 7.3: ROI Analysis Before Negotiation (Recommended)

**Fields:** `ROI_Analysis_Completed__c`, `StageName`
**Enforcement:** Validation rule (optional)

ROI analysis should be completed before entering negotiation:

```
NOT(ROI_Analysis_Completed__c) && (
  ISPICKVAL(StageName, 'Negotiation/Review') ||
  ISPICKVAL(StageName, 'Closed Won')
)
```
**Error:** "ROI Analysis should be completed before entering the Negotiation stage."

---

## 8. Reference Integrity Rules

### Rule 8.1: AccountId Must Reference a Valid Account

**Field:** `AccountId`
**Enforcement:** System-level

If `AccountId` is provided, it must reference an existing Account record. An invalid ID produces:
- `MALFORMED_ID` for improperly formatted IDs.
- `INVALID_CROSS_REFERENCE_KEY` for properly formatted IDs that do not exist.

### Rule 8.2: ContactId Should Belong to the Same Account

**Fields:** `ContactId`, `AccountId`
**Enforcement:** Best practice (not enforced by default)

While Salesforce does not enforce that `ContactId` references a Contact under the same Account as `AccountId`, mismatched relationships can cause data integrity issues. Consider implementing a validation rule or trigger to enforce this constraint.

### Rule 8.3: CampaignId Must Reference a Valid Campaign

**Field:** `CampaignId`
**Enforcement:** System-level

If `CampaignId` is provided, it must reference an existing Campaign record. The Campaign does not need to be active.

---

## 9. System Behavior Rules

### Rule 9.1: Read-Only Fields Cannot Be Written

The following fields are always read-only and must not be included in create or update payloads:

| Field | Reason |
|---|---|
| `Id` | Auto-generated on create. Used as identifier on update. |
| `IsClosed` | Derived from StageName. |
| `IsWon` | Derived from StageName. |
| `ExpectedRevenue` | Calculated (Amount x Probability). |
| `ForecastCategory` | System-managed internal field. |
| `HasOpportunityLineItem` | System-managed based on child records. |
| `HasOpenActivity` | System-managed based on activities. |
| `HasOverdueTask` | System-managed based on tasks. |
| `FiscalQuarter` | Derived from CloseDate. |
| `FiscalYear` | Derived from CloseDate. |
| `Fiscal` | Derived from CloseDate. |
| `CreatedDate` | System-managed timestamp. |
| `CreatedById` | System-managed reference. |
| `LastModifiedDate` | System-managed timestamp. |
| `LastModifiedById` | System-managed reference. |
| `SystemModstamp` | System-managed timestamp. |
| `LastActivityDate` | System-managed date. |
| `LastViewedDate` | System-managed timestamp. |
| `LastReferencedDate` | System-managed timestamp. |
| `LastAmountChangedHistoryId` | System-managed reference. |
| `LastCloseDateChangedHistoryId` | System-managed reference. |
| `IsDeleted` | System-managed flag. |
| `IqScore` | Einstein-managed score. |

### Rule 9.2: Deleted Records Are Recoverable

When an Opportunity is deleted, it moves to the Recycle Bin and `IsDeleted` is set to `true`. Records remain in the Recycle Bin for 15 days (or until the bin reaches capacity) and can be undeleted during this period. Use `queryAll` in SOQL to include deleted records in queries.

### Rule 9.3: Field History Tracking

Changes to key fields (Amount, CloseDate, StageName, Probability) are tracked in `OpportunityHistory` records when field history tracking is enabled. The `LastAmountChangedHistoryId` and `LastCloseDateChangedHistoryId` fields reference the most recent history entries for those fields.

---

## 10. API-Specific Rules

### Rule 10.1: Picklist Values Are Case-Sensitive

All picklist values (`StageName`, `Type`, `LeadSource`, `ForecastCategoryName`, `Loss_Reason__c`) are case-sensitive. `Closed Won` is valid; `closed won` or `CLOSED WON` will produce an error.

### Rule 10.2: Date Format Enforcement

- `CloseDate`: Must be `YYYY-MM-DD` (e.g., `2026-06-30`). No time component.
- `CreatedDate`, `LastModifiedDate` (read-only): Returned in ISO 8601 datetime format with timezone offset (e.g., `2026-01-15T09:30:00.000+0000`).

### Rule 10.3: Currency Precision

`Amount` and `ExpectedRevenue` support up to 18 digits of precision with 2 decimal places. Values with more than 2 decimal places are rounded by Salesforce.

### Rule 10.4: Bulk API Considerations

- All required fields must be present for insert operations in bulk jobs.
- For upsert operations, the external ID field determines whether a record is inserted or updated.
- Failed records in a batch do not affect successful records (partial success is the default behavior).
- Stage changes in bulk operations trigger the same automations (workflows, process builders, Apex triggers) as single-record operations, which can impact processing time and governor limits.

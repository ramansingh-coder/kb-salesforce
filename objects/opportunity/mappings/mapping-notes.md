# Opportunity Mapping Notes

Edge cases, special behaviors, and important considerations when mapping Opportunity data between Salesforce and the Common Data Model.

---

## 1. StageName Drives IsClosed and IsWon

The `StageName` field controls two read-only boolean fields that cannot be set directly:

- **IsClosed**: `true` when `StageName` is any closed stage (`Closed Won` or `Closed Lost`).
- **IsWon**: `true` only when `StageName` is `Closed Won`.

**Mapping implications:**
- When writing to Salesforce, set `StageName` only. Do not include `IsClosed` or `IsWon` in the payload.
- When reading from Salesforce, derive `is_closed` and `is_won` from the response. These fields are always present and accurate.
- When processing data outside Salesforce, you can derive these values from `stage`:

| Stage | is_closed | is_won |
|---|---|---|
| Prospecting | false | false |
| Qualification | false | false |
| Needs Analysis | false | false |
| Value Proposition | false | false |
| Id. Decision Makers | false | false |
| Perception Analysis | false | false |
| Proposal/Price Quote | false | false |
| Negotiation/Review | false | false |
| Closed Won | true | true |
| Closed Lost | true | false |

---

## 2. Amount and Currency Handling

- **Currency type**: `Amount` is a Salesforce currency field. In the API, it is represented as a plain number (e.g., `150000.00`), not a formatted string.
- **Multi-currency orgs**: If multi-currency is enabled, the `CurrencyIsoCode` field is also present on the Opportunity. The CDM schema does not currently include a currency code field. If needed, extend the CDM to include a `currency_code` field.
- **Line item override**: When `HasOpportunityLineItem` is `true`, the `Amount` field becomes **read-only** and is automatically calculated as the sum of all `OpportunityLineItem.TotalPrice` values. Any value sent for `Amount` in the API payload will be silently ignored.
- **Null handling**: `Amount` can be null. Do not default to `0`; null indicates the amount has not been set.
- **Precision**: Up to 2 decimal places. Values with more precision are rounded by Salesforce.

---

## 3. Probability Auto-Set by Stage

Each `StageName` value has a default `Probability` percentage defined in the Opportunity Stage metadata:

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

**Mapping implications:**
- When changing `StageName`, Salesforce automatically resets `Probability` to the stage default unless `Probability` is also explicitly set in the same API call.
- To preserve a custom probability value during a stage change, always include both `StageName` and `Probability` in the update payload.
- When creating a new Opportunity, omitting `Probability` causes it to default based on the `StageName` provided.

---

## 4. ExpectedRevenue Calculation

`ExpectedRevenue` is a **read-only calculated field**:

```
ExpectedRevenue = Amount * (Probability / 100)
```

**Mapping implications:**
- Never include `ExpectedRevenue` in create or update payloads. It will be rejected or silently ignored.
- When reading from Salesforce, this value is always consistent with `Amount` and `Probability`.
- If `Amount` is null, `ExpectedRevenue` is also null.
- When performing calculations outside Salesforce, replicate this formula to keep CDM data consistent.

---

## 5. CloseDate Format (Date Only, No Time)

`CloseDate` is a **date** field, not a datetime field:

- **Format**: `YYYY-MM-DD` (e.g., `2026-06-30`)
- **No time component**: Do not append `T00:00:00.000Z` or any time/timezone information.
- **Salesforce behavior**: If a datetime string is sent, Salesforce may reject the request or silently truncate to the date portion (behavior varies by API version).

**Mapping implications:**
- When converting from CDM `close_date` to Salesforce `CloseDate`, ensure the value is a date-only string.
- When converting from a datetime source, strip the time component before sending to Salesforce.
- The CDM schema defines `close_date` with `"format": "date"` to enforce this constraint.

---

## 6. ForecastCategory Auto-Assignment

Salesforce has two related forecast fields:

- **ForecastCategory** (internal, read-only): System-managed category used in backend forecast calculations. API name values: `Omitted`, `Pipeline`, `BestCase`, `Forecast`, `Closed`.
- **ForecastCategoryName** (user-facing, writable): The category displayed to users and available for override. Values: `Omitted`, `Pipeline`, `Best Case`, `Commit`, `Closed`.

**Important distinction:**
- The CDM `forecast_category` field maps to `ForecastCategoryName`, **not** `ForecastCategory`.
- `ForecastCategoryName` defaults based on `StageName` (see StageName table in field-reference.md) but can be manually overridden.
- `ForecastCategory` is automatically derived and cannot be written to.

**Default ForecastCategoryName by Stage:**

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

---

## 7. Pricebook2Id Requirement for Line Items

The `Pricebook2Id` field must be set **before** any `OpportunityLineItem` records can be added:

- **Create sequence**: Set `Pricebook2Id` on the Opportunity first, then create OpportunityLineItem records.
- **Change constraint**: `Pricebook2Id` cannot be changed once line items exist. All line items must be deleted before changing the price book.
- **Standard price book**: To use the standard price book, query for the `Pricebook2` record where `IsStandard = true` and use its ID.
- **Null handling**: `Pricebook2Id` can be null for Opportunities without line items.

**Mapping implications:**
- When migrating data, ensure the price book is set before attempting to create line items.
- Validate that the `Pricebook2Id` references an active price book in the target org.

---

## 8. AccountId Lookup and Validation

While `AccountId` is not strictly required by Salesforce, there are important considerations:

- **Best practice**: Always associate an Opportunity with an Account unless your org uses Person Accounts or has a specific business reason not to.
- **Lookup validation**: The `AccountId` must reference a valid, existing Account record. An invalid ID results in a `MALFORMED_ID` or `INVALID_CROSS_REFERENCE_KEY` error.
- **Account-Contact relationship**: If `ContactId` is set, the Contact should ideally belong to the same Account referenced by `AccountId`. Salesforce does not enforce this constraint, but it can cause data integrity issues.
- **Private Opportunities**: If `AccountId` is null, the Opportunity is treated as a "private" Opportunity visible only to the owner and users with "View All" permissions.
- **Sharing rules**: The `AccountId` affects Opportunity sharing. Opportunities inherit sharing rules from their parent Account.

---

## 9. Additional Edge Cases

### Stage Transition Validation
- Some orgs enforce stage transition rules (e.g., cannot skip stages, cannot move backward). These are implemented via validation rules or Apex triggers and vary by org.
- When bulk updating, be aware that stage changes may trigger workflow rules, process builder flows, or Apex triggers.

### Amount and Line Item Conflict
- If you send an `Amount` value for an Opportunity that has line items (`HasOpportunityLineItem = true`), the value is silently ignored by Salesforce.
- To change the total amount on an Opportunity with line items, you must modify the individual line items.

### Closed Opportunity Updates
- Some orgs restrict updates to closed Opportunities via validation rules or profiles.
- Standard Salesforce behavior allows updating closed Opportunities, but org-specific configuration may prevent it.
- Reopening an Opportunity (changing from a closed stage to an open stage) is generally allowed but may be restricted by org configuration.

### Fiscal Period Derivation
- `FiscalQuarter`, `FiscalYear`, and `Fiscal` are derived from `CloseDate` and the organization's fiscal year settings.
- If the org uses a non-standard fiscal year (e.g., fiscal year starts in April), these values will differ from calendar quarter/year.
- These fields update automatically when `CloseDate` changes.

### Owner Transfer
- Changing `OwnerId` triggers Salesforce's ownership transfer process, which may reassign related records depending on org settings.
- The new owner must have access to the Opportunity's record type and any required fields.

### Null vs. Empty String
- Salesforce treats `null` and empty string (`""`) differently for some field types.
- For picklist fields, send `null` to clear the value, not an empty string.
- For text fields, both `null` and `""` effectively clear the field.

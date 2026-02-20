# Account Object - Business Rules and Validation Logic

> Comprehensive documentation of business rules, validation constraints, and data integrity considerations for the Salesforce Account object.

---

## 1. Name Uniqueness Best Practices

### Standard Behavior

- Salesforce does **NOT** enforce uniqueness on the `Name` field by default.
- Multiple Account records can have identical names.

### Recommended Approaches

- **Duplicate Rules:** Configure Salesforce Duplicate Rules with matching rules to detect and prevent duplicate accounts based on Name (and optionally other fields like BillingCity, Phone, Website).
- **Custom Validation Rule:** Create a validation rule using VLOOKUP or trigger-based logic to enforce unique names if strictly required.
- **Fuzzy Matching:** Salesforce Matching Rules support fuzzy matching algorithms (Exact, Fuzzy: First Name, Fuzzy: Company Name) to catch near-duplicates (e.g., "Acme Corp" vs. "Acme Corporation").

### Integration Considerations

- When upserting via API, use `AccountNumber` or a custom External ID field for matching rather than relying on `Name`.
- Implement duplicate detection in the integration layer before sending records to Salesforce.
- Use the Duplicate Rule API endpoint to check for duplicates before creating:
  ```
  POST /services/data/v59.0/sobjects/Account
  Header: Sforce-Duplicate-Rule-Header: {"allowSave": false, "includeRecordDetails": true, "runAsCurrentUser": true}
  ```

---

## 2. ParentId - Circular Hierarchy Prevention

### Rules Enforced by Salesforce

- An Account's `ParentId` **cannot** reference its own `Id` (direct self-reference).
- An Account's `ParentId` cannot create a circular chain (e.g., A -> B -> C -> A).
- Salesforce evaluates the full hierarchy chain and rejects updates that would create circular dependencies.
- Error code returned: `CIRCULAR_DEPENDENCY`

### Hierarchy Depth Limits

- Default maximum hierarchy depth: **5 levels**.
- Can be increased up to **10 levels** by contacting Salesforce Support.
- Exceeding the depth limit results in error: `MAX_HIERARCHY_DEPTH_EXCEEDED`

### Validation Recommendations

- Before setting `ParentId`, query the target account's hierarchy to ensure the current account is not already an ancestor:
  ```sql
  SELECT Id, ParentId, Parent.ParentId, Parent.Parent.ParentId,
         Parent.Parent.Parent.ParentId, Parent.Parent.Parent.Parent.ParentId
  FROM Account
  WHERE Id = :targetParentId
  ```
- In integration scenarios, pre-validate hierarchy depth by counting levels from the proposed parent up to the root.

---

## 3. Address Field Validation

### State/Country Picklists

When State and Country Picklists are enabled in the org:

- `BillingCountry` and `ShippingCountry` must use ISO 3166-1 alpha-2 codes (e.g., `US`, `GB`, `DE`) or full country names as configured.
- `BillingState` and `ShippingState` must use ISO 3166-2 subdivision codes (e.g., `CA`, `NY`, `TX` for US states) or full names as configured.
- Additional code fields become available: `BillingCountryCode`, `BillingStateCode`, `ShippingCountryCode`, `ShippingStateCode`.
- Invalid values are rejected with `INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST`.

### When State/Country Picklists are NOT Enabled

- `BillingCountry`, `ShippingCountry`, `BillingState`, `ShippingState` accept any string value up to their character limits.
- No format validation is enforced by Salesforce.
- Best practice: use ISO codes anyway for data consistency and future-proofing.

### Geolocation Constraints

| Field | Valid Range | Notes |
|-------|------------|-------|
| `BillingLatitude` | -90.0 to 90.0 | Decimal degrees. Positive = North, Negative = South. |
| `BillingLongitude` | -180.0 to 180.0 | Decimal degrees. Positive = East, Negative = West. |
| `ShippingLatitude` | -90.0 to 90.0 | Same rules as Billing. |
| `ShippingLongitude` | -180.0 to 180.0 | Same rules as Billing. |

- Latitude and longitude are independent fields; Salesforce does not validate that they form a logically valid geographic point on land.
- Precision: up to 15 decimal places.

---

## 4. AnnualRevenue Validation

### Constraints

- Must be a **non-negative** numeric value.
- Standard field precision: 18 digits, scale 0 (whole numbers only).
- Maximum value: 999,999,999,999,999,999 (18 digits).
- Negative values are rejected.
- No minimum value other than 0.

### Multi-Currency Considerations

- When multi-currency is enabled, the value is stored in the record's currency (specified by `CurrencyIsoCode`).
- Salesforce does NOT automatically convert currency values between records.
- Reporting can convert values to the org's corporate currency using dated or static exchange rates.

### Integration Recommendations

- Round to whole numbers before sending to Salesforce (standard field does not accept decimals).
- If the source system uses a different currency, convert before writing or set `CurrencyIsoCode` appropriately.
- Consider storing the original currency and amount in custom fields if conversion precision is important.

---

## 5. NumberOfEmployees Validation

### Constraints

- Must be a **non-negative integer**.
- Decimal values are truncated (not rounded).
- Maximum value: 99,999,999 (8 digits).
- Negative values are rejected.
- Null is acceptable (field is optional).

### Best Practices

- Use exact headcount if available; otherwise, use best estimate.
- For ranges provided by data enrichment services (e.g., "500-1000"), use the midpoint or the lower bound.
- Document the source and date of employee count data in the Description or a custom field.

---

## 6. Website URL Validation

### Salesforce Behavior

- Salesforce performs **basic URL format validation** on the `Website` field.
- The protocol prefix (`http://` or `https://`) is optional when entering via the UI but recommended for API use.
- Maximum length: 255 characters.
- Salesforce does NOT validate that the URL is reachable or returns a valid response.

### Recommended Validation

- Ensure the URL starts with `http://` or `https://`.
- Validate URL structure (domain, TLD).
- Optionally perform DNS resolution or HTTP HEAD request to verify the domain exists.
- Strip trailing slashes for consistency.

### Common Patterns to Handle

```
https://www.example.com          -> Valid
http://example.com               -> Valid
www.example.com                  -> Valid (Salesforce accepts, but add protocol for API)
example.com                      -> Accepted by Salesforce but ambiguous
ftp://files.example.com          -> Technically accepted but unusual
https://example.com/path?q=1     -> Valid
```

---

## 7. Phone and Fax Formatting

### Salesforce Behavior

- `Phone` and `Fax` fields are stored as plain strings (type: `phone`).
- Maximum length: 40 characters.
- **No format validation** is enforced by Salesforce.
- Any string up to 40 characters is accepted.

### Recommended Practices

- Use E.164 format for international compatibility: `+[country code][number]` (e.g., `+14155551234`).
- Alternatively, use a consistent regional format: `(415) 555-1234`.
- Strip extensions into a separate custom field if needed.
- Do NOT rely on Salesforce for phone number validation; implement in the integration layer.

### Salesforce Dialer / CTI Impact

- If Salesforce CTI or Sales Dialer is enabled, phone numbers may need to be in a dialable format.
- E.164 format works best with most telephony integrations.

---

## 8. Picklist Dependencies and Interactions

### Type and Industry

- `Type` and `Industry` are **independent picklists** by default.
- There is no standard dependent picklist relationship between them.
- Custom implementations may create dependencies via:
  - Dependent picklist configuration
  - Validation rules
  - Flow/Process Builder logic

### Record Type and Picklist Filtering

- When Record Types are used, each Record Type can have a different subset of available picklist values.
- Example: A "Partner" Record Type might only show `Channel Partner / Reseller`, `Installation Partner`, and `Technology Partner` for the `Type` field.
- API calls bypass Record Type picklist filtering for unrestricted picklists but respect it for restricted picklists.

### Custom Validation Rule Examples

**Industry required when Type is "Customer - Direct":**
```
AND(
  ISPICKVAL(Type, "Customer - Direct"),
  ISBLANK(TEXT(Industry))
)
// Error: Industry is required for direct customers.
```

**Rating auto-escalation (typically implemented via Flow):**
- If `AnnualRevenue` > 1,000,000,000 then suggest `Rating` = "Hot".
- Not enforced by standard validation; implement via automation.

---

## 9. Account Hierarchy Depth Limits

### Standard Limits

| Configuration | Default | Maximum |
|--------------|---------|---------|
| Account hierarchy depth | 5 levels | 10 levels |
| Hierarchy roll-up fields | Not available natively | Use custom roll-up summary or Apex triggers |

### Hierarchy Structure

```
Level 0: Ultimate Parent (ParentId = null)
  Level 1: Regional Subsidiary (ParentId = Level 0 Id)
    Level 2: Country Office (ParentId = Level 1 Id)
      Level 3: Division (ParentId = Level 2 Id)
        Level 4: Department (ParentId = Level 3 Id)
```

### Querying the Hierarchy

- Salesforce supports up to 5 levels of parent relationship traversal in SOQL:
  ```sql
  SELECT Id, Name, Parent.Name, Parent.Parent.Name,
         Parent.Parent.Parent.Name, Parent.Parent.Parent.Parent.Name
  FROM Account
  WHERE Id = '001xx000003DGbYAAW'
  ```
- For deeper traversal, use the Account Hierarchy API or recursive Apex logic.

### Integration Considerations

- When loading hierarchical data, insert parent accounts before child accounts.
- Use a two-pass approach: first create all accounts without ParentId, then update with ParentId values.
- Validate hierarchy depth before inserting to avoid `MAX_HIERARCHY_DEPTH_EXCEEDED` errors.

---

## 10. PersonAccount Field Availability Rules

### Prerequisites

- Person Accounts must be enabled in the org (Setup > Account Settings > Enable Person Accounts).
- Once enabled, Person Accounts **cannot be disabled**.
- Requires at least one Person Account Record Type.

### Field Behavior

| Scenario | Name Field | FirstName / LastName | PersonContact Fields |
|----------|-----------|---------------------|---------------------|
| Person Accounts NOT enabled | Read/Write | Not available | Not available |
| Business Account (IsPersonAccount = false) | Read/Write | Not available | Not available |
| Person Account (IsPersonAccount = true) | Read-only (computed) | Read/Write, LastName required | Available |

### API Detection

Check if Person Accounts are enabled:
```
GET /services/data/v59.0/sobjects/Account/describe
```
Look for `IsPersonAccount` field in the response. If present, Person Accounts are enabled.

### Validation Rules for Person Accounts

- `Name` cannot be directly set on Person Account records. Setting it returns `FIELD_NOT_UPDATABLE_FOR_PERSON_ACCOUNTS`.
- `LastName` is required for Person Account records.
- `AccountNumber`, `Type`, `Industry`, and other standard business fields are available on both Business and Person Accounts.
- Contact-specific fields (`PersonEmail`, `PersonPhone`, etc.) are only available on Person Account records.

---

## 11. Additional Business Rules

### Sharing and Visibility

- Account sharing model (Private, Public Read Only, Public Read/Write) affects which users can view and edit accounts.
- `OwnerId` determines the record owner and their manager hierarchy for role-based sharing.
- Territory Management (if enabled) affects account assignment and visibility.

### Deletion Rules

- Accounts with related Opportunities **cannot be deleted** (returns `DELETE_FAILED`).
- Accounts can be deleted if they have related Contacts, Cases, or other child records (those records are cascading deleted or reparented depending on the relationship).
- Merged losing accounts are soft-deleted (`IsDeleted = true`) but retained for `queryAll()`.

### Data Archival

- Salesforce retains deleted records in the Recycle Bin for 15 days.
- After 15 days, records are hard-deleted and unrecoverable (unless backup solutions are in place).
- `IsDeleted` and `MasterRecordId` are only accessible via `queryAll()`.

### Field-Level Security

- Individual fields can be hidden or read-only at the profile/permission set level.
- API access respects field-level security unless the integration user has "View All Data" / "Modify All Data" permissions.
- Always check field accessibility before assuming a field is writable:
  ```
  GET /services/data/v59.0/sobjects/Account/describe
  ```
  Check each field's `createable` and `updateable` properties for the current user's context.

### Trigger and Automation Considerations

- Custom Apex triggers, Flows, Process Builder, and Workflow Rules may impose additional validation beyond standard rules.
- These custom validations are org-specific and not documented here.
- Common custom validations include:
  - Mandatory fields beyond the standard `Name` requirement.
  - Cross-field validation (e.g., if `Ownership` = "Public" then `TickerSymbol` is required).
  - Integration-specific fields (external IDs, sync status fields).
  - Approval process requirements before certain field changes.

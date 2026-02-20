# Account Mapping - Edge Cases and Transformation Notes

> Comprehensive documentation of edge cases, transformation rules, and special considerations when mapping Account data between Salesforce and CDM formats.

---

## 1. Address Field Flattening / Nesting

### CDM to Salesforce (Flatten)

The CDM represents addresses as nested objects (`billing_address`, `shipping_address`), while Salesforce uses flat, individual fields.

**Transformation rules:**

- Extract each property from the nested object into its corresponding Salesforce field.
- If the address object is `null`, set ALL corresponding Salesforce fields to `null`.
- If the address object is present but a specific property is missing or `null`, set only that Salesforce field to `null`.
- If the address object is absent from the payload (not provided), do NOT include the address fields in the Salesforce request (leave existing values unchanged).

**Example - partial address:**
```json
// CDM input - only street and city provided
{
  "billing_address": {
    "street": "123 Main St",
    "city": "Denver"
  }
}

// Salesforce output - missing properties become null
{
  "BillingStreet": "123 Main St",
  "BillingCity": "Denver",
  "BillingState": null,
  "BillingPostalCode": null,
  "BillingCountry": null,
  "BillingLatitude": null,
  "BillingLongitude": null
}
```

**Warning:** Sending the full flattened set with nulls will CLEAR existing address fields. If the intent is a partial update, only send the fields being changed.

### Salesforce to CDM (Nest)

- Combine flat Salesforce address fields into a nested object.
- If ALL address fields are `null`, set the entire address object to `null` (do not create an empty object).
- If at least one address field has a value, create the object with all properties (including null ones).

---

## 2. Currency Formatting

### AnnualRevenue

- Salesforce stores `AnnualRevenue` as a numeric value without currency symbol or formatting.
- CDM `annual_revenue` is also a plain number.
- No formatting transformation is needed for the value itself.

**Currency conversion considerations:**

- If multi-currency is enabled, the Salesforce record may include `CurrencyIsoCode` (e.g., `EUR`, `GBP`).
- When converting CDM to Salesforce: if `annual_revenue_currency` differs from the org's default currency, you may need to convert the amount or set `CurrencyIsoCode` on the record.
- When converting Salesforce to CDM: populate `annual_revenue_currency` from `CurrencyIsoCode` if available, otherwise use the org's default currency.

**Precision:**
- Salesforce `AnnualRevenue` has precision 18 and scale 0 (whole numbers only for the standard field).
- CDM `annual_revenue` allows decimal values. Round to whole number when sending to Salesforce.

---

## 3. Phone Number Formatting

### General Notes

- Salesforce `Phone` and `Fax` fields are stored as plain strings with no enforced format.
- Maximum length is 40 characters.
- Salesforce does NOT validate phone number format.

### Recommendations

- **CDM to Salesforce:** Pass through as-is. If your CDM uses E.164 format (e.g., `+14155551234`), Salesforce will accept it.
- **Salesforce to CDM:** Pass through as-is. Do not attempt to normalize unless your CDM has strict formatting requirements.
- **Integration tip:** If you need consistent formatting, normalize at the CDM layer before or after mapping, not during the mapping itself.

**Common formats encountered in Salesforce:**
```
(415) 555-1234
415-555-1234
+1 415 555 1234
+14155551234
415.555.1234
```

---

## 4. Null Handling for Optional Fields

### CDM to Salesforce

| Scenario | Behavior |
|----------|----------|
| CDM field is `null` | Set Salesforce field to `null` (clears existing value) |
| CDM field is absent (missing from payload) | Do NOT include in Salesforce request (preserves existing value) |
| CDM field is empty string `""` | Set Salesforce field to `""` (some fields may reject empty strings) |

**Important distinction:** There is a critical difference between sending `null` (clears the field) and omitting the field (no change). This matters particularly for PATCH/update operations.

### Salesforce to CDM

| Scenario | Behavior |
|----------|----------|
| Salesforce field is `null` | Set CDM field to `null` |
| Salesforce field is not returned (sparse response) | Set CDM field to `null` or omit based on consumer requirements |
| Salesforce field is empty string `""` | Set CDM field to `null` (normalize empty strings to null) |

---

## 5. ParentId Lookup Resolution

### CDM to Salesforce

- The CDM `parent_account_id` may contain a Salesforce ID, an external ID, or a natural key.
- If it contains a Salesforce 18-character ID (starts with `001`), use directly as `ParentId`.
- If it contains an external ID, perform a lookup first:
  ```
  SELECT Id FROM Account WHERE External_Id_Field__c = 'external-value'
  ```
- If the lookup returns no results, decide based on configuration:
  - **Fail:** Reject the record with an error.
  - **Null:** Set `ParentId` to `null`.
  - **Skip:** Omit `ParentId` from the request.

### Circular Reference Prevention

- Salesforce prevents setting `ParentId` to the record's own `Id` (direct self-reference).
- Salesforce also prevents circular chains (A -> B -> C -> A).
- **Validation tip:** Before setting ParentId, verify the target account is not a descendant of the current account in the hierarchy.
- Account hierarchy depth is limited to 5 levels by default (configurable up to 10 by Salesforce support).

---

## 6. OwnerId Reference Handling

### CDM to Salesforce

- `OwnerId` must reference a valid, **active** Salesforce User.
- If the CDM `owner_id` is a Salesforce User ID, validate it exists and is active.
- If omitted on create, Salesforce defaults to the API user making the request.
- If set to an inactive User ID, Salesforce will reject the request with error `INACTIVE_OWNER_OR_USER`.

### Salesforce to CDM

- `OwnerId` is always populated (never null) on Salesforce records.
- Map directly to CDM `owner_id` as a string.
- If additional owner information is needed (name, email), perform a separate User lookup or use a SOQL relationship query:
  ```
  SELECT Id, Name, Owner.Name, Owner.Email FROM Account
  ```

---

## 7. Picklist Value Mapping

### General Rules

- Salesforce picklist values are case-sensitive. `"Customer - Direct"` is not the same as `"customer - direct"`.
- Custom orgs may have added, removed, or renamed standard picklist values.
- **Best practice:** Query the org's active picklist values via the Describe API before mapping:
  ```
  GET /services/data/v59.0/sobjects/Account/describe
  ```

### Handling Invalid Values

| Strategy | Description |
|----------|-------------|
| **Reject** | Reject the record if the CDM value does not match any active picklist value. |
| **Map to default** | Map unrecognized values to a default (e.g., "Other"). |
| **Case-insensitive match** | Attempt case-insensitive matching before rejecting. |
| **Fuzzy match** | Use similarity matching (not recommended for production). |
| **Skip** | Omit the field from the request, preserving the existing value. |

### Restricted vs. Unrestricted Picklists

- **Unrestricted picklists:** Accept any value via API, even if not in the picklist definition. The value will be stored but may cause reporting issues.
- **Restricted picklists:** Only accept values defined in the picklist. API will return `INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST` for invalid values.
- Always validate regardless, as unrestricted picklists may be changed to restricted at any time.

---

## 8. RecordType Considerations

### Impact on Mappings

- If the Salesforce org uses Record Types on the Account object, picklist values may differ per Record Type.
- The `RecordTypeId` field determines which set of picklist values is valid for a given record.
- The CDM schema does not include `RecordTypeId` by default; add it if Record Types are in use.

### Mapping Recommendations

- **CDM to Salesforce:** Include `RecordTypeId` in the mapping if the target org uses Record Types. Validate picklist values against the specific Record Type's available values.
- **Salesforce to CDM:** Include `RecordTypeId` and optionally `RecordType.Name` in the CDM output for downstream consumers.
- Query available Record Types:
  ```
  SELECT Id, Name, DeveloperName FROM RecordType WHERE SObjectType = 'Account' AND IsActive = true
  ```

---

## 9. PersonAccount Considerations

### What are Person Accounts?

Person Accounts are a special Salesforce feature that combines Account and Contact into a single record for B2C scenarios. When enabled, the Account object gains additional fields from the Contact object.

### Impact on Mappings

**Additional fields available on PersonAccount records:**
- `FirstName`, `LastName`, `Salutation`, `PersonTitle`
- `PersonEmail`, `PersonHomePhone`, `PersonMobilePhone`, `PersonOtherPhone`
- `PersonMailingStreet`, `PersonMailingCity`, `PersonMailingState`, `PersonMailingPostalCode`, `PersonMailingCountry`
- `PersonContactId` (read-only reference to the associated Contact record)
- `IsPersonAccount` (read-only boolean)

### Mapping Rules

| Scenario | Handling |
|----------|----------|
| Org does NOT have Person Accounts enabled | Standard Account mapping applies. Person Account fields do not exist. |
| Record is a Business Account (IsPersonAccount = false) | Standard Account mapping applies. Person Account fields are null/inaccessible. |
| Record is a Person Account (IsPersonAccount = true) | `Name` is read-only (derived from FirstName + LastName). Map FirstName and LastName instead. |

### CDM to Salesforce (Person Accounts)

- When creating a Person Account, set the `RecordTypeId` to a Person Account Record Type.
- Do NOT set `Name` directly; set `FirstName` and `LastName` instead.
- The `Name` field becomes a computed field: `{FirstName} {LastName}`.

### Salesforce to CDM (Person Accounts)

- Check `IsPersonAccount` to determine the record type.
- For Person Accounts, consider mapping additional contact-like fields to the CDM.
- The CDM `company_name` field should still be populated from `Name` (which contains the full person name for Person Accounts).

---

## 10. Additional Edge Cases

### Compound Address Fields

Salesforce provides compound address fields (`BillingAddress`, `ShippingAddress`) in SOQL query results that bundle the individual fields into a structured object. These are read-only and cannot be used in DML operations.

```json
// Salesforce compound address in SOQL result
{
  "BillingAddress": {
    "street": "1 Market St",
    "city": "San Francisco",
    "state": "CA",
    "postalCode": "94105",
    "country": "US",
    "latitude": 37.7935,
    "longitude": -122.3953,
    "geocodeAccuracy": "Address"
  }
}
```

**Note:** The compound field uses `postalCode` (camelCase), while the CDM uses `postal_code` (snake_case). Handle this difference if consuming SOQL query results directly.

### Bulk API Considerations

- Bulk API 2.0 uses CSV format by default. Address fields are individual columns, not nested objects.
- When preparing CDM data for Bulk API, flatten addresses before CSV serialization.
- Null values in CSV are represented as empty strings (no value between delimiters) or the literal `#N/A`.

### Character Encoding

- Salesforce uses UTF-8 encoding.
- CDM JSON should also use UTF-8.
- Special characters in text fields (Description, Address) should be properly escaped in JSON.
- Newlines in BillingStreet/ShippingStreet are represented as `\n` in JSON.

### Merge Operations

- When Salesforce accounts are merged, the losing records get `IsDeleted = true` and `MasterRecordId` set to the winning record's ID.
- CDM consumers should check `is_deleted` and `master_record_id` to handle merged records appropriately.
- Merged records are only visible via `queryAll()`, not standard `query()`.

### API Version Compatibility

- Field availability may vary by API version.
- `CleanStatus`, `DunsNumber`, `NaicsCode`, `NaicsDesc`, `Tradestyle`, `YearStarted` require API v20.0+.
- `OperatingHoursId` requires API v50.0+ and Field Service license.
- Always specify an explicit API version rather than relying on the default.

### Governor Limits

- Single record operations: use REST API (`/sobjects/Account`).
- Batch operations (up to 200 records): use Composite API.
- Large volume operations (thousands+): use Bulk API 2.0.
- SOQL query results are limited to 2,000 records per response (use `queryMore` for pagination).

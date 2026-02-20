# Contact Mapping Notes and Edge Cases

This document details important considerations, edge cases, and potential pitfalls when mapping Contact data between the Common Data Model (CDM) and Salesforce.

---

## 1. Address Flattening and Nesting

### CDM to Salesforce (Flattening)

The CDM represents addresses as nested objects (`mailing_address`, `other_address`), while Salesforce stores each address component as a separate top-level field.

**Flattening rules:**
- Extract each property from the nested address object and map it to the corresponding Salesforce field.
- If the entire address object is `null`, set all corresponding Salesforce fields to `null`.
- If the address object exists but a specific property is missing or `null`, set only that Salesforce field to `null`.

```json
// CDM input
{
  "mailing_address": {
    "street": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "postal_code": "94105",
    "country": "US",
    "latitude": 37.7749,
    "longitude": -122.4194
  }
}

// Salesforce output
{
  "MailingStreet": "123 Main St",
  "MailingCity": "San Francisco",
  "MailingState": "CA",
  "MailingPostalCode": "94105",
  "MailingCountry": "US",
  "MailingLatitude": 37.7749,
  "MailingLongitude": -122.4194
}
```

### Salesforce to CDM (Nesting)

- Compose flat Salesforce address fields into nested CDM address objects.
- If **all** address component fields are `null`, set the entire address object to `null` rather than creating an object with all-null values.
- If **any** address component has a value, create the address object and include all components (nulls included).

### State/Country Picklists

When State/Country picklists are enabled in the Salesforce org:
- `MailingState` / `OtherState` must match a valid state/province picklist value or code.
- `MailingCountry` / `OtherCountry` must match a valid country picklist value or code.
- Salesforce may accept either the full name or the ISO code depending on org configuration.
- Always verify against the org's picklist metadata before mapping.

---

## 2. AccountId Lookup

### Validation Considerations
- `AccountId` must reference a valid, existing Account record (key prefix `001`).
- If the referenced Account does not exist, the Salesforce API will return a `MALFORMED_ID` or `INVALID_CROSS_REFERENCE_KEY` error.
- Setting `AccountId` to `null` creates a **private Contact** that is only visible to the owner and system administrators (unless organization-wide sharing rules modify visibility).

### Data Migration Scenarios
- When migrating data, ensure Account records are created **before** Contact records to avoid broken references.
- If using external IDs for Account lookup, use the relationship field syntax: `Account.External_Id__c` instead of `AccountId`.
- For bulk operations, consider loading Accounts in a separate batch job first, then Contacts.

### PersonAccount Considerations
- In orgs with PersonAccounts enabled, a Contact record is automatically created for each PersonAccount.
- These auto-created Contacts have `AccountId` pointing to the PersonAccount.
- PersonAccount Contacts cannot be deleted independently of the Account.
- The `IsPersonAccount` field on Account indicates whether an Account is a PersonAccount.
- When querying Contacts, be aware that PersonAccount Contacts may appear in results.
- PersonAccount Contacts may have limited editability on fields that are managed by the Account record.

---

## 3. ReportsToId Self-Reference

### Circular Reference Prevention
- `ReportsToId` is a self-referencing lookup on the Contact object.
- Salesforce enforces that a Contact **cannot report to itself** (the `ReportsToId` cannot equal the Contact's own `Id`).
- However, Salesforce does **not** natively prevent indirect circular references (e.g., A reports to B, B reports to C, C reports to A).
- Implement application-level validation to detect circular reference chains before submitting to Salesforce.

### Hierarchy Depth
- There is no hard limit on reporting hierarchy depth, but deep hierarchies can impact performance in reports and hierarchy views.
- Best practice: Limit hierarchy depth to 5-10 levels.

### Migration Order
- When migrating Contact hierarchies, consider creating all Contacts first without `ReportsToId`, then updating the field in a second pass.
- This avoids dependency issues where a Contact's manager has not yet been created.

---

## 4. Email Validation

### Salesforce Behavior
- Salesforce validates email format on the `Email` field but uses a relatively permissive regex.
- Accepted format: `local-part@domain` where the domain must contain at least one dot.
- Salesforce does **not** verify that the email address actually exists or is deliverable.

### Edge Cases
- Email addresses with special characters (e.g., `+`, `.` in local part) are generally accepted.
- International domain names (IDN) with non-ASCII characters may not be accepted.
- Multiple `@` symbols will be rejected.
- Leading or trailing whitespace should be trimmed before sending to Salesforce.

### Email Bounce Handling
- When an email bounces, Salesforce populates `EmailBouncedReason` and `EmailBouncedDate`.
- `IsEmailBounced` is auto-computed and becomes `true`.
- Clearing `EmailBouncedReason` and `EmailBouncedDate` resets `IsEmailBounced` to `false`.
- Consider checking `IsEmailBounced` before sending emails to Contacts.

---

## 5. Phone Number Formatting

### Salesforce Behavior
- Salesforce `phone` type fields accept any string up to 40 characters.
- No automatic formatting or validation is applied.
- Phone numbers are stored exactly as entered.

### Best Practices
- Use E.164 international format (`+1-415-555-1234`) for consistency.
- If the source system uses a different format, normalize before mapping.
- Consider stripping non-numeric characters for comparison/deduplication purposes.
- Store the formatted version for display but consider maintaining a normalized version for matching.

### Multiple Phone Fields
The Contact object has six phone-type fields:
1. `Phone` - Primary business phone
2. `MobilePhone` - Mobile/cellular
3. `HomePhone` - Home phone
4. `OtherPhone` - Other/alternate
5. `Fax` - Business fax
6. `AssistantPhone` - Assistant's phone

When the source system has fewer phone fields, establish a clear priority mapping. When the source has more, consider which Salesforce field best fits or use a custom field.

---

## 6. Communication Preference (Opt-Out) Field Handling

### Field Behavior
- `HasOptedOutOfEmail`, `HasOptedOutOfFax`, and `DoNotCall` are boolean fields defaulting to `false`.
- These fields are **critical for regulatory compliance** and must be handled with care.

### CAN-SPAM Compliance (Email)
- When `HasOptedOutOfEmail` is `true`, Salesforce mass email features will skip the Contact.
- Individual emails sent through Salesforce will display a warning but may still be sent.
- Integration systems should check this field before sending any marketing or bulk emails.
- Opt-out requests must be processed within 10 business days per CAN-SPAM.

### GDPR Compliance
- For GDPR compliance, use the `IndividualId` field to link to an Individual record that tracks detailed consent.
- `HasOptedOutOfEmail` alone may not be sufficient for GDPR; organizations may need to track consent purpose, date, and source.
- Consider the right to erasure: Contact deletion or anonymization workflows.

### TCPA Compliance (Phone)
- When `DoNotCall` is `true`, the Contact must not be called for marketing purposes.
- Salesforce does not enforce this at a platform level; it is an informational flag.
- Integration systems must check this field before initiating outbound calls.

### Data Migration
- When migrating opt-out preferences, ensure they are mapped correctly and never default to `false` if the source indicates an opt-out.
- Err on the side of caution: if opt-out status is unknown, set to `true` and verify later.
- Maintain an audit trail of opt-out changes for compliance purposes.

---

## 7. Name Field Auto-Composition

### How the Name Field Works
- The `Name` field in Salesforce is a **read-only compound field**.
- It is automatically composed from: `Salutation` + `FirstName` + `LastName`.
- You cannot set the `Name` field directly via the API.

### Mapping Implications

**CDM to Salesforce:**
- The `full_name` CDM field should be **skipped** (not sent) when creating or updating Salesforce records.
- Always send `FirstName`, `LastName`, and `Salutation` as separate fields.
- If the source system only has a full name string, it must be parsed into components before mapping.

**Salesforce to CDM:**
- Map the Salesforce `Name` field directly to CDM `full_name`.
- Also map `FirstName` and `LastName` separately for systems that need discrete name components.

### Name Parsing Challenges
When parsing a full name into components:
- Salutations may or may not be present.
- Some cultures place the family name first.
- Compound last names (e.g., "van der Berg") are common.
- Suffixes (Jr., Sr., III) are not a standard Salesforce Contact field.
- Consider using a name parsing library rather than simple string splitting.

---

## 8. Bulk API Considerations

### Bulk API 2.0 Format
- Bulk API 2.0 uses CSV format, not JSON.
- Address fields must be sent as flat columns (no nesting).
- Boolean values should be sent as `true`/`false` strings.
- Null values are represented as empty strings or `#N/A`.

### Upsert Operations
- Bulk upsert requires an external ID field for matching.
- Common choices: `Email` (if unique), or a custom external ID field.
- If using `Email` as external ID, ensure it is configured as an External ID field in Salesforce.

### Error Handling
- Bulk API returns results asynchronously.
- Partial success is possible: some records may succeed while others fail.
- Always process the results file to identify and retry failed records.
- Common errors: `REQUIRED_FIELD_MISSING`, `INVALID_CROSS_REFERENCE_KEY`, `DUPLICATE_VALUE`.

---

## 9. Additional Edge Cases

### Null vs. Empty String
- Salesforce distinguishes between `null` and empty string `""` for text fields.
- Setting a field to `null` clears the value; setting it to `""` may also clear the value depending on the field type.
- For consistency, use `null` to clear field values in update operations.

### Character Encoding
- Salesforce API uses UTF-8 encoding.
- Ensure source data is properly encoded before mapping.
- Special characters, accented letters, and non-Latin scripts are supported.
- Watch for encoding issues when data passes through intermediate systems.

### Compound Fields
- Salesforce has compound address fields (`MailingAddress`, `OtherAddress`) that return nested objects in API responses.
- These compound fields are read-only and cannot be used for create/update.
- Always use the individual component fields (`MailingStreet`, `MailingCity`, etc.) for write operations.

### Record Type Considerations
- If the org uses Record Types on the Contact object, the `RecordTypeId` field may affect which picklist values are available.
- Ensure picklist values (Salutation, LeadSource, etc.) are valid for the assigned Record Type.
- The CDM schema does not include `RecordTypeId` by default; extend the schema if Record Types are in use.

### Time Zone Handling
- Salesforce datetime fields are stored in UTC.
- The `CreatedDate` and `LastModifiedDate` fields are always in UTC.
- The `Birthdate` field is a date-only field (no time component), so time zone is not applicable.
- When converting datetimes, ensure proper UTC handling to avoid off-by-one-day errors.

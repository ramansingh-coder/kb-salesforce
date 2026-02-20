# Contact Object - Business Rules and Validation Logic

This document defines the business rules, validation logic, and compliance requirements for the Salesforce Contact object. These rules should be enforced at the application layer, integration layer, or via Salesforce validation rules.

---

## 1. Required Field Rules

### Rule 1.1: LastName Is Always Required

- **Field:** `LastName`
- **Rule:** Must be non-null and non-empty.
- **Enforcement:** System-enforced by Salesforce. Cannot be bypassed.
- **Error:** `REQUIRED_FIELD_MISSING: Required fields are missing: [LastName]`
- **Impact:** All create operations will fail without LastName. Update operations that attempt to set LastName to null or blank will fail.

### Rule 1.2: AccountId Should Reference a Valid Account

- **Field:** `AccountId`
- **Rule:** If provided, must reference an existing, accessible Account record (key prefix `001`).
- **Enforcement:** System-enforced by Salesforce (referential integrity).
- **Error:** `INVALID_CROSS_REFERENCE_KEY`
- **Best Practice:** While not required by default, organizations should strongly consider enforcing AccountId via a custom validation rule. Contacts without an Account ("private Contacts") have limited visibility and can cause data quality issues.
- **Validation Rule Example:**
  ```
  Rule Name: Require_Account_Association
  Formula: ISBLANK(AccountId)
  Error Message: "All Contacts must be associated with an Account."
  ```

### Rule 1.3: OwnerId Must Be an Active User or Queue

- **Field:** `OwnerId`
- **Rule:** Must reference an active User or Queue record.
- **Enforcement:** System-enforced. Auto-populated with the creating user if not specified.
- **Error:** `INVALID_CROSS_REFERENCE_KEY`
- **Note:** When a User is deactivated, their owned Contacts are not automatically reassigned. Implement a process to reassign orphaned records.

---

## 2. Email Validation Rules

### Rule 2.1: Email Format Validation

- **Field:** `Email`
- **Rule:** If provided, must conform to a valid email format (`local-part@domain.tld`).
- **Enforcement:** System-enforced by Salesforce.
- **Error:** `INVALID_EMAIL_ADDRESS`
- **Details:**
  - Must contain exactly one `@` symbol.
  - Domain must contain at least one dot (`.`).
  - Leading and trailing whitespace is automatically trimmed.
  - Special characters in local part (`+`, `.`, `-`, `_`) are permitted.
  - Maximum length: 80 characters.

### Rule 2.2: Email Uniqueness (Recommended)

- **Field:** `Email`
- **Rule:** Each Contact should have a unique email address.
- **Enforcement:** NOT system-enforced by default. Must be implemented via Duplicate Rules or custom validation.
- **Recommendation:** Configure a Salesforce Duplicate Rule with a Duplicate Matching Rule that checks Email uniqueness. Decide whether to block duplicates or alert users.
- **Consideration:** In B2B scenarios, multiple Contacts at the same company may share a distribution email (e.g., info@company.com). The uniqueness rule should account for this.

### Rule 2.3: Email Bounce Handling

- **Fields:** `EmailBouncedReason`, `EmailBouncedDate`, `IsEmailBounced`
- **Rule:** When an email bounce is detected, `EmailBouncedReason` and `EmailBouncedDate` should be populated. `IsEmailBounced` is auto-computed.
- **Business Logic:** Contacts with `IsEmailBounced = true` should be excluded from email campaigns and marketing sends. Implement a process to verify and update bounced email addresses.

---

## 3. ReportsToId and Hierarchy Rules

### Rule 3.1: No Self-Reference

- **Field:** `ReportsToId`
- **Rule:** A Contact cannot report to itself (`ReportsToId != Id`).
- **Enforcement:** System-enforced by Salesforce.
- **Error:** `INVALID_FIELD: ReportsToId cannot reference the same Contact.`

### Rule 3.2: Circular Reference Prevention

- **Field:** `ReportsToId`
- **Rule:** The reporting chain must not form a circular reference (e.g., A reports to B, B reports to C, C reports to A).
- **Enforcement:** NOT system-enforced. Must be implemented at the application or trigger level.
- **Implementation Approach:**
  ```
  Before saving ReportsToId:
  1. Traverse the reporting chain from the target Contact.
  2. Check if the current Contact's Id appears anywhere in the chain.
  3. If found, reject the update with an appropriate error.
  4. Set a maximum traversal depth (e.g., 20 levels) to prevent infinite loops.
  ```
- **Note:** This validation can be implemented via an Apex trigger or a Flow.

### Rule 3.3: ReportsToId Must Reference a Valid Contact

- **Field:** `ReportsToId`
- **Rule:** If provided, must reference an existing, accessible Contact record.
- **Enforcement:** System-enforced (referential integrity).
- **Best Practice:** The referenced Contact should ideally be associated with the same Account.

---

## 4. Communication Preference Compliance

### Rule 4.1: CAN-SPAM Act Compliance (Email)

- **Field:** `HasOptedOutOfEmail`
- **Rule:** When `HasOptedOutOfEmail = true`, the Contact must not receive commercial email communications.
- **Requirements:**
  - Mass email features in Salesforce automatically skip opted-out Contacts.
  - Integration systems must check this field before sending any marketing or commercial emails.
  - Opt-out requests must be honored within 10 business days.
  - The opt-out mechanism must be clear and conspicuous in all commercial emails.
  - Transactional emails (order confirmations, security alerts) are generally exempt but should be reviewed case by case.
- **Enforcement:** Partially system-enforced (Salesforce mass email). Full compliance requires application-level enforcement.

### Rule 4.2: GDPR Compliance (Data Privacy)

- **Fields:** `HasOptedOutOfEmail`, `DoNotCall`, `IndividualId`
- **Rules:**
  - **Right to Object:** Contacts may object to processing of their personal data. Respect all opt-out flags.
  - **Right to Erasure:** Contacts may request deletion of their personal data. Implement a process for data subject erasure requests.
  - **Consent Management:** Use the `IndividualId` field to link to an Individual record that tracks granular consent (purpose, date, source, withdrawal).
  - **Data Minimization:** Only collect and retain Contact data that is necessary for legitimate business purposes.
  - **Lawful Basis:** Document the lawful basis for processing each Contact's data (consent, contract, legitimate interest, etc.).
- **Enforcement:** Application-level. Salesforce provides tools (Individual object, consent records) but compliance is the organization's responsibility.

### Rule 4.3: TCPA Compliance (Telephone)

- **Field:** `DoNotCall`
- **Rule:** When `DoNotCall = true`, the Contact must not receive telemarketing calls.
- **Requirements:**
  - Outbound call systems must check this field before initiating calls.
  - The Contact's phone numbers should be checked against the National Do Not Call Registry.
  - Written consent is required for automated or pre-recorded telemarketing calls to mobile phones.
  - Maintain records of consent for at least 5 years.
- **Enforcement:** Application-level. Salesforce does not block calls; it provides the informational flag.

### Rule 4.4: Opt-Out Field Integrity

- **Fields:** `HasOptedOutOfEmail`, `HasOptedOutOfFax`, `DoNotCall`
- **Rule:** Opt-out flags must never be inadvertently reset to `false` during data updates.
- **Implementation:**
  - When performing bulk updates or data migrations, explicitly preserve existing opt-out values.
  - If an opt-out value is not present in the source data, do not include it in the update payload (omit the field rather than setting it to `false`).
  - Implement an Apex trigger or Flow to prevent opt-out flags from being set to `false` without proper authorization.
  - Log all changes to opt-out fields for audit purposes.

---

## 5. Birthdate Validation

### Rule 5.1: Reasonable Date Range

- **Field:** `Birthdate`
- **Rule:** If provided, Birthdate must be a past date within a reasonable range.
- **Enforcement:** Not system-enforced. Implement via validation rule.
- **Validation Rule:**
  ```
  Rule Name: Birthdate_Reasonable_Range
  Formula: OR(
    Birthdate > TODAY(),
    Birthdate < DATE(YEAR(TODAY()) - 150, 1, 1)
  )
  Error Message: "Birthdate must be a past date and cannot be more than 150 years ago."
  ```
- **Additional Considerations:**
  - Some organizations may want a minimum age (e.g., 18 years for B2B contacts).
  - Format must be YYYY-MM-DD.
  - Leap year dates (Feb 29) are valid and should be handled correctly.

---

## 6. Data Quality Rules

### Rule 6.1: Picklist Value Validation

- **Fields:** `Salutation`, `LeadSource`, `CleanStatus`
- **Rule:** Picklist fields must contain only active, valid values.
- **Enforcement:** System-enforced for restricted picklists (`CleanStatus`). Non-restricted picklists (`Salutation`, `LeadSource`) may accept arbitrary values via API unless the org has enabled "Restrict picklist to values defined in the value set."
- **Best Practice:** Always validate picklist values against the org's metadata before sending data. Use the Salesforce Describe API to retrieve current valid values.

### Rule 6.2: Phone Number Consistency

- **Fields:** `Phone`, `MobilePhone`, `HomePhone`, `OtherPhone`, `Fax`, `AssistantPhone`
- **Rule:** Phone numbers should follow a consistent format.
- **Recommendation:** Normalize all phone numbers to E.164 format (`+[country code][number]`) before storing.
- **Enforcement:** Application-level. Salesforce does not enforce phone format.

### Rule 6.3: Address Completeness

- **Fields:** All Mailing and Other address fields.
- **Rule:** If any address component is provided, the address should ideally be complete (street, city, state, postal code, country).
- **Enforcement:** Not system-enforced. Consider implementing a validation rule or warning.
- **Validation Rule Example:**
  ```
  Rule Name: Mailing_Address_Completeness
  Formula: AND(
    OR(NOT(ISBLANK(MailingStreet)), NOT(ISBLANK(MailingCity))),
    OR(ISBLANK(MailingState), ISBLANK(MailingPostalCode), ISBLANK(MailingCountry))
  )
  Error Message: "Please complete all mailing address fields (State, Postal Code, Country)."
  ```

### Rule 6.4: Name Field Conventions

- **Fields:** `FirstName`, `LastName`, `Salutation`
- **Rules:**
  - Names should not contain numeric characters (implement if business requires).
  - Names should use proper capitalization (application-level normalization).
  - Salutation should be appropriate for the Contact (application guidance, not enforced).
  - The `Name` compound field is auto-composed and read-only; do not attempt to set it via API.

---

## 7. Relationship and Referential Integrity Rules

### Rule 7.1: Account Relationship Consistency

- **Rule:** When multiple Contacts belong to the same Account, verify that the Account record is accurate and up to date.
- **Consideration:** When an Account is deleted, associated Contacts are also deleted (cascade delete). Implement safeguards to prevent accidental mass deletion.

### Rule 7.2: Contact-Account Hierarchy

- **Rule:** The Contact's reporting hierarchy (via `ReportsToId`) should logically align with the Account's organizational structure.
- **Best Practice:** Contacts in the same reporting chain should typically belong to the same Account, though Salesforce does not enforce this.

### Rule 7.3: Lead Conversion Data Integrity

- **Rule:** When a Lead is converted to a Contact, ensure that all relevant data is properly mapped.
- **Fields carried over from Lead:** `FirstName`, `LastName`, `Salutation`, `Title`, `Email`, `Phone`, `MobilePhone`, `Fax`, `LeadSource`, `Description`, and address fields.
- **Note:** Custom field mappings must be configured in Salesforce Setup under Lead Field Mapping.

---

## 8. Integration and API Rules

### Rule 8.1: Bulk API Limits

- **Rule:** Respect Salesforce Bulk API limits when processing large volumes of Contact records.
- **Limits:**
  - Maximum 150,000,000 records per 24-hour rolling period.
  - Maximum 15,000 batches per 24-hour rolling period.
  - Recommended batch size: 5,000 to 10,000 records.
  - Maximum CSV file size per batch: 150 MB.

### Rule 8.2: API Field-Level Security

- **Rule:** The API user must have field-level security access to all fields being read or written.
- **Impact:** If a field is not accessible, it will be silently omitted from query results or the update will fail.
- **Best Practice:** Verify field accessibility using the Describe API before attempting operations.

### Rule 8.3: Trigger and Process Builder Considerations

- **Rule:** Be aware that Salesforce triggers, Process Builders, and Flows may fire on Contact create/update operations.
- **Impact:** These automations may modify field values after your API call, validate additional business rules, or create related records.
- **Best Practice:** Test integration operations in a sandbox to understand the full impact of automations.

---

## 9. Duplicate Management

### Rule 9.1: Standard Duplicate Rules

- **Rule:** Salesforce standard duplicate rules for Contacts typically match on combinations of:
  - First Name + Last Name + Email
  - First Name + Last Name + Account
  - First Name + Last Name + Phone
- **Enforcement:** Configurable. Can be set to Alert (warn users) or Block (prevent creation).
- **API Behavior:** Duplicate rules can be configured to apply to API-created records. Check org settings.

### Rule 9.2: Merge Operations

- **Rule:** When merging duplicate Contacts, one record becomes the master and others are deleted.
- **Considerations:**
  - Child records (activities, campaign memberships, cases) are reparented to the master record.
  - The master record's field values are preserved by default, but specific field values can be selected from any merged record.
  - Maximum 3 records can be merged in a single operation.
  - Merged records cannot be unmerged (consider backup before merging).

---

## 10. Security and Access Rules

### Rule 10.1: Sharing Model

- **Rule:** Contact sharing follows the organization-wide default (OWD) sharing model.
- **Options:** Private, Read Only, Read/Write, Controlled by Parent.
- **"Controlled by Parent" behavior:** When set, Contact visibility is determined by the parent Account's sharing settings.
- **Private Contacts:** Contacts without an AccountId follow the Contact OWD, not the Account OWD.

### Rule 10.2: PersonAccount Implications

- **Rule:** In orgs with PersonAccounts enabled, Contacts associated with PersonAccounts have special behavior.
- **Restrictions:**
  - PersonAccount Contacts cannot be deleted independently.
  - PersonAccount Contacts cannot be reassigned to a different Account.
  - Some Contact fields are managed by the PersonAccount record.
  - Queries must account for PersonAccount Contacts appearing in results.

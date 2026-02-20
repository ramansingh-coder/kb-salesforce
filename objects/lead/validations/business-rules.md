# Lead Object - Business Rules and Validation Logic

> Comprehensive business rules, validation constraints, and operational guidelines for the Salesforce Lead object.

---

## Table of Contents

1. [Required Field Rules](#required-field-rules)
2. [Lead Conversion Rules](#lead-conversion-rules)
3. [Status Transition Rules](#status-transition-rules)
4. [Duplicate Detection Rules](#duplicate-detection-rules)
5. [Email Validation Rules](#email-validation-rules)
6. [Converted Lead Restrictions](#converted-lead-restrictions)
7. [Field-Level Validation Rules](#field-level-validation-rules)
8. [Owner Assignment Rules](#owner-assignment-rules)
9. [Data Integrity Rules](#data-integrity-rules)

---

## Required Field Rules

### Rule 1: LastName Is Mandatory

- **Field:** `LastName`
- **Constraint:** Must be non-null and non-empty on create and cannot be set to null/empty on update.
- **Max Length:** 80 characters.
- **Applies To:** All create and update operations.
- **Error Code:** `REQUIRED_FIELD_MISSING`
- **Error Message:** `Required fields are missing: [LastName]`
- **Notes:** This is a Salesforce platform-level requirement. It cannot be bypassed by any means.

### Rule 2: Company Is Mandatory

- **Field:** `Company`
- **Constraint:** Must be non-null and non-empty on create and cannot be set to null/empty on update.
- **Max Length:** 255 characters.
- **Applies To:** All create and update operations.
- **Error Code:** `REQUIRED_FIELD_MISSING`
- **Error Message:** `Required fields are missing: [Company]`
- **Notes:** This distinguishes Lead from Contact. A Lead always represents a person at a company. The Company field is a plain text field, not a lookup to the Account object.

### Rule 3: Status Has a Default

- **Field:** `Status`
- **Constraint:** Required field but has a default value of `Open - Not Contacted`.
- **Applies To:** Create operations (implicit). Update operations (must be a valid picklist value if provided).
- **Error Code:** `INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST`
- **Notes:** If omitted during creation, the system assigns the default. If explicitly provided, the value must match a configured Lead Status picklist value.

---

## Lead Conversion Rules

### Rule 4: Conversion Creates Account + Contact

- **Description:** Lead conversion always creates (or associates with) both an Account and a Contact record.
- **Behavior:**
  - If no `accountId` is specified in the convert call, a new Account is created with `Account.Name = Lead.Company`.
  - If an `accountId` is specified, the Lead is associated with that existing Account.
  - A new Contact is always created (unless an existing `contactId` is specified for merge).
- **Notes:** You cannot convert a Lead without creating or associating both an Account and Contact.

### Rule 5: Opportunity Creation Is Optional

- **Description:** During conversion, Opportunity creation can be skipped.
- **Parameter:** `doNotCreateOpportunity = true` in the `convertLead()` call.
- **Default:** An Opportunity is created by default (`doNotCreateOpportunity = false`).
- **Constraint:** If `doNotCreateOpportunity` is `false`, the `opportunityName` parameter is required.
- **Notes:** When an Opportunity is not created, `ConvertedOpportunityId` remains null on the converted Lead.

### Rule 6: Converted Status Must Be Marked as Converted

- **Description:** The `convertedStatus` parameter in the `convertLead()` call must reference a Lead Status picklist value that has its `Converted` metadata flag set to `true`.
- **Default Converted Status:** `Closed - Converted`
- **Error Code:** `INVALID_STATUS`
- **Error Message:** `The convertedStatus value is not a valid converted status.`
- **Notes:** Custom converted statuses can be created, but they must have the Converted flag enabled in the Lead Status picklist configuration.

### Rule 7: A Lead Can Only Be Converted Once

- **Description:** Once `IsConverted` is set to `true`, the Lead cannot be converted again.
- **Error Code:** `CANNOT_CONVERT_LEAD`
- **Error Message:** `Cannot convert a lead that has already been converted.`
- **Notes:** There is no standard "unconvert" mechanism. To reverse a conversion, the converted Account/Contact/Opportunity must be manually managed, and the Lead remains in a converted state.

### Rule 8: Conversion Triggers Fire on All Objects

- **Description:** Lead conversion is a multi-object transaction. Triggers, workflows, validation rules, and process builders fire on:
  - The Lead (before/after update trigger)
  - The Account (before/after insert trigger, or before/after update if existing)
  - The Contact (before/after insert trigger, or before/after update if merging)
  - The Opportunity (before/after insert trigger, if created)
- **Notes:** Validation rule failures on any of these objects will cause the entire conversion to fail and roll back.

---

## Status Transition Rules

### Rule 9: No Enforced Status Order (Default)

- **Description:** By default, Salesforce does not enforce a specific ordering of Lead Status transitions. A lead can move from any status to any other status.
- **Standard Flow:** `Open - Not Contacted` -> `Working - Contacted` -> `Closed - Converted` or `Closed - Not Converted`
- **Notes:** Organizations should implement custom validation rules if they need to enforce specific transitions. The Salesforce Path feature provides visual guidance but does not enforce ordering.

### Rule 10: Manual Status to "Closed - Converted" Does Not Convert

- **Description:** Manually changing the Status field to `Closed - Converted` via a standard update does **not** trigger the lead conversion process.
- **Correct Approach:** Use the `convertLead()` API to properly convert a lead.
- **Notes:** The conversion process does more than update the Status -- it creates/associates Account, Contact, and Opportunity records, and sets the conversion fields. Simply changing the status bypasses all of this.

### Rule 11: Reopening Closed Leads

- **Description:** A lead with status `Closed - Not Converted` can be reopened by changing its status back to `Open - Not Contacted` or `Working - Contacted`.
- **Constraint:** This only works for leads that were **not** converted. Converted leads (`IsConverted = true`) cannot be updated.
- **Notes:** Consider whether your business process allows reopening closed leads. If not, implement a validation rule to prevent backward transitions from closed statuses.

---

## Duplicate Detection Rules

### Rule 12: Standard Lead Duplicate Rule

- **Description:** Salesforce includes a standard duplicate rule that identifies potential duplicate Leads based on matching criteria.
- **Matching Fields:** Combination of First Name, Last Name, Company, and Email.
- **Matching Algorithm:** Fuzzy matching with configurable threshold scoring.
- **Behavior on Create:**
  - **Alert:** A warning is displayed (UI) or returned in the API response, but the record is saved.
  - **Block:** The save is prevented if the duplicate rule is configured to block.
- **API Behavior:** Set the `DuplicateRuleHeader` in the API request to control behavior.
  - `allowSave = true`: Save the record even if duplicates are detected.
  - `allowSave = false`: Reject the save and return duplicate match details.

### Rule 13: Cross-Object Duplicate Detection

- **Description:** Salesforce can detect duplicates across Lead and Contact objects.
- **Use Case:** Prevents creating a Lead for someone who already exists as a Contact (i.e., an existing customer).
- **Matching Fields:** Name and Email across Lead and Contact records.
- **Notes:** This rule helps prevent the common scenario of re-entering an existing customer as a new lead.

### Rule 14: Pre-Integration Deduplication

- **Description:** For bulk data imports, perform deduplication before sending records to Salesforce.
- **Recommended Approach:**
  1. Query existing Leads by Email to find matches.
  2. Use upsert operations with Email (or a custom External ID) as the matching field.
  3. For existing matches, update rather than create.
- **Notes:** This reduces API calls and avoids duplicate rule conflicts during bulk operations.

---

## Email Validation Rules

### Rule 15: Email Format Validation

- **Description:** The `Email` field must conform to standard email format if provided.
- **Format:** Must contain exactly one `@` symbol with valid local and domain parts.
- **Validation Pattern:** `[local-part]@[domain].[tld]`
- **Error Code:** `INVALID_EMAIL_ADDRESS`
- **Error Message:** `Email: invalid email address: [value]`
- **Notes:**
  - The field is optional (nillable), so null is acceptable.
  - Salesforce validates format but does not verify deliverability on save.
  - Empty string `""` is treated differently from null -- set to null to clear the field.

### Rule 16: Email Bounce Tracking

- **Description:** When Salesforce detects an email bounce, it populates `EmailBouncedReason` and `EmailBouncedDate`.
- **Behavior:** These fields are informational. They do not prevent the lead from being emailed again.
- **Integration Consideration:** Monitor these fields to maintain email list hygiene and avoid repeated bounces.

---

## Converted Lead Restrictions

### Rule 17: Converted Leads Are Read-Only

- **Description:** Once a Lead is converted (`IsConverted = true`), the record becomes read-only.
- **Error Code:** `CANNOT_UPDATE_CONVERTED_LEAD`
- **Error Message:** `cannot update a converted lead`
- **Affected Operations:**
  - All field updates are blocked.
  - The record cannot be deleted through standard means.
  - Ownership changes are blocked.
- **Exceptions:**
  - System administrators may be able to update converted leads if the org setting "Require Validation for Converted Leads" is disabled.
  - Certain system operations (like merges) may still affect converted lead records.

### Rule 18: Converted Leads Excluded from Standard Views

- **Description:** By default, converted Leads are excluded from standard list views and reports.
- **Query Behavior:**
  - Standard SOQL: `SELECT Id FROM Lead` includes converted leads.
  - To exclude: `SELECT Id FROM Lead WHERE IsConverted = false`
  - To include only converted: `SELECT Id FROM Lead WHERE IsConverted = true`
- **Notes:** Ensure integrations include the `IsConverted` filter as appropriate for the use case.

### Rule 19: Conversion Field Immutability

- **Description:** The fields `IsConverted`, `ConvertedDate`, `ConvertedAccountId`, `ConvertedContactId`, and `ConvertedOpportunityId` cannot be written to via the API.
- **Error Code:** `FIELD_NOT_UPDATEABLE`
- **Notes:** These fields are exclusively managed by the `convertLead()` system process.

---

## Field-Level Validation Rules

### Rule 20: String Length Limits

| Field | Max Length | Notes |
|---|---|---|
| `FirstName` | 40 | Truncate or reject if exceeded. |
| `LastName` | 80 | Required. Truncate or reject if exceeded. |
| `Company` | 255 | Required. Truncate or reject if exceeded. |
| `Title` | 128 | |
| `Email` | 80 | Also validated for format. |
| `Phone` | 40 | No format validation by Salesforce. |
| `MobilePhone` | 40 | No format validation by Salesforce. |
| `Fax` | 40 | |
| `Website` | 255 | No URL format validation by Salesforce. |
| `Street` | 255 | Supports multi-line (newline characters). |
| `City` | 40 | |
| `State` | 80 | May be restricted by State/Country picklists. |
| `PostalCode` | 20 | |
| `Country` | 80 | May be restricted by State/Country picklists. |
| `Description` | 32000 | Long textarea. |
| `CompanyDunsNumber` | 9 | Must be exactly 9 digits if provided. |
| `EmailBouncedReason` | 255 | |

### Rule 21: Numeric Field Constraints

| Field | Type | Constraint | Notes |
|---|---|---|---|
| `AnnualRevenue` | currency | Precision 18, Scale 0 | Non-negative values expected. Org's currency applies. |
| `NumberOfEmployees` | int | Up to 8 digits | Non-negative integer. Max value: 99,999,999. |
| `Latitude` | double | -90 to 90 | Geographic coordinate. |
| `Longitude` | double | -180 to 180 | Geographic coordinate. |

### Rule 22: Picklist Value Enforcement

- **Description:** All picklist fields must contain values that match the configured picklist entries in the target org.
- **Restricted Picklists:** `Status` and `CleanStatus` are restricted. Invalid values cause an error.
- **Non-Restricted Picklists:** `Salutation`, `LeadSource`, `Industry`, and `Rating` are non-restricted by default. Invalid values may be accepted but will display as plain text, which is not recommended.
- **Error Code:** `INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST` (for restricted picklists)
- **Best Practice:** Always validate picklist values against the org's describe metadata before sending.

### Rule 23: Reference Field Validation

- **Description:** Reference (lookup) fields must contain valid Salesforce IDs of the correct type.
- **Fields:**
  - `OwnerId`: Must be a valid User ID or Queue (Group) ID.
  - `DandBCompanyId`: Must be a valid DandBCompany record ID.
  - `IndividualId`: Must be a valid Individual record ID.
- **Error Code:** `MALFORMED_ID` (for invalid ID format) or `INVALID_CROSS_REFERENCE_KEY` (for valid format but non-existent record).

---

## Owner Assignment Rules

### Rule 24: Default Owner Assignment

- **Description:** If `OwnerId` is not specified during creation, the Lead is assigned to the authenticated API user.
- **Override:** Lead Assignment Rules can override this default based on configurable criteria.
- **API Header:** Include `AssignmentRuleHeader` in the API request to trigger assignment rules.
  - `useDefaultRule = true`: Apply the active assignment rule.
  - Specific rule ID: Apply a designated assignment rule.

### Rule 25: Queue Assignment

- **Description:** Leads can be assigned to Queues (type Group) for distribution.
- **Behavior:** Queue members can view and accept leads from the queue.
- **Constraint:** The Queue must be configured to accept Lead records.
- **Notes:** When a user accepts a lead from a queue, the `OwnerId` changes to the user's ID.

### Rule 26: Owner Change Side Effects

- **Description:** Changing the `OwnerId` triggers the following:
  - `IsUnreadByOwner` is set to `true`.
  - Sharing rules are recalculated.
  - If configured, a notification email is sent to the new owner.
  - Territory assignment may be recalculated (if Territory Management is enabled).

---

## Data Integrity Rules

### Rule 27: Merge Behavior

- **Description:** When leads are merged:
  - The master record survives and retains its ID.
  - Non-master records are soft-deleted (`IsDeleted = true`).
  - `MasterRecordId` on non-master records points to the surviving record.
  - Related records (activities, campaign memberships, etc.) are re-parented.
  - Field values from non-master records can be selectively retained on the master.
- **Limit:** Up to 3 leads can be merged in a single operation (UI limitation).

### Rule 28: Deletion and Recycle Bin

- **Description:** Deleted leads are moved to the Recycle Bin and can be restored within 15 days.
- **Behavior:**
  - `IsDeleted = true` on soft-deleted records.
  - Accessible via `queryAll()` SOQL.
  - Permanent deletion occurs after 15 days or when the Recycle Bin is emptied.
- **Constraint:** Converted leads cannot be deleted through standard operations.

### Rule 29: Campaign Association

- **Description:** Leads can be associated with Campaigns via the CampaignMember junction object.
- **Behavior:**
  - A Lead can be a member of multiple Campaigns.
  - Campaign membership is transferred to the converted Contact during lead conversion.
  - Campaign membership has its own Status field (separate from Lead Status).

### Rule 30: Activity Association

- **Description:** Tasks and Events can be associated with Leads via the `WhoId` field.
- **Behavior:**
  - Activities are re-parented to the converted Contact during lead conversion.
  - `LastActivityDate` is automatically updated based on completed activities.
  - Open activities remain associated with the Lead until conversion.

---

## Integration Validation Checklist

Use this checklist before sending Lead data to Salesforce:

- [ ] `LastName` is present, non-null, non-empty, and does not exceed 80 characters.
- [ ] `Company` is present, non-null, non-empty, and does not exceed 255 characters.
- [ ] `Email` (if provided) is in valid email format and does not exceed 80 characters.
- [ ] `Status` (if provided) matches a valid Lead Status picklist value.
- [ ] `LeadSource` (if provided) matches a valid picklist value in the target org.
- [ ] `Industry` (if provided) matches a valid picklist value in the target org.
- [ ] `Rating` (if provided) is one of: Hot, Warm, Cold.
- [ ] `Salutation` (if provided) matches a valid picklist value.
- [ ] `OwnerId` (if provided) is a valid 18-character Salesforce User or Queue ID.
- [ ] `AnnualRevenue` (if provided) is a non-negative numeric value.
- [ ] `NumberOfEmployees` (if provided) is a non-negative integer not exceeding 99,999,999.
- [ ] `Latitude` (if provided) is between -90 and 90.
- [ ] `Longitude` (if provided) is between -180 and 180.
- [ ] All string fields are within their maximum length limits.
- [ ] The target Lead is not converted (`IsConverted = false`) for update operations.
- [ ] No attempts are made to write to read-only fields (Id, Name, IsConverted, ConvertedDate, ConvertedAccountId, ConvertedContactId, ConvertedOpportunityId, PhotoUrl, JigsawContactId, CreatedDate, CreatedById, LastModifiedDate, LastModifiedById, SystemModstamp, LastActivityDate, LastViewedDate, LastReferencedDate, IsDeleted, MasterRecordId).

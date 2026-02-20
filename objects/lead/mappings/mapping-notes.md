# Lead Mapping - Edge Cases and Special Considerations

> This document covers important edge cases, behavioral nuances, and integration considerations when working with the Salesforce Lead object.

---

## Table of Contents

1. [Lead Conversion Process](#lead-conversion-process)
2. [Status Lifecycle](#status-lifecycle)
3. [Address Handling](#address-handling)
4. [Company Field Requirements](#company-field-requirements)
5. [Read-Only Conversion Fields](#read-only-conversion-fields)
6. [Lead vs Contact/Account Field Alignment](#lead-vs-contactaccount-field-alignment)
7. [Duplicate Management](#duplicate-management)
8. [Additional Edge Cases](#additional-edge-cases)

---

## Lead Conversion Process

Lead conversion is the process of transforming a Lead record into an Account, Contact, and optionally an Opportunity. This is a critical business process with significant data implications.

### How Conversion Works

1. **Trigger:** Conversion is initiated via the `convertLead()` API call (SOAP or REST composite) or through the Salesforce UI.
2. **Account Creation/Matching:**
   - A new Account is created using `Lead.Company` as `Account.Name`.
   - Alternatively, an existing Account can be specified by ID to avoid creating a duplicate.
   - If an existing Account is matched, the Lead's company data does not overwrite the Account fields.
3. **Contact Creation/Matching:**
   - A new Contact is always created (unless merging with an existing Contact is specified).
   - `Lead.FirstName` -> `Contact.FirstName`
   - `Lead.LastName` -> `Contact.LastName`
   - `Lead.Email` -> `Contact.Email`
   - `Lead.Phone` -> `Contact.Phone`
   - `Lead.MobilePhone` -> `Contact.MobilePhone`
   - Lead address fields -> Contact mailing address fields
   - `Lead.Title` -> `Contact.Title`
   - `Lead.LeadSource` -> `Contact.LeadSource`
4. **Opportunity Creation (Optional):**
   - An Opportunity can optionally be created during conversion.
   - `Lead.Company` typically becomes part of the Opportunity name.
   - `Lead.LeadSource` -> `Opportunity.LeadSource`
   - The `doNotCreateOpportunity` flag can skip this step.
5. **Post-Conversion State:**
   - `Lead.IsConverted` is set to `true`.
   - `Lead.ConvertedDate` is set to the current date.
   - `Lead.ConvertedAccountId`, `ConvertedContactId`, and `ConvertedOpportunityId` are populated.
   - `Lead.Status` is set to a status marked as "Converted" in the Lead Status picklist metadata.

### ConvertLead API Parameters

| Parameter | Type | Description |
|---|---|---|
| `leadId` | ID | **Required.** The ID of the Lead to convert. |
| `accountId` | ID | Optional. Existing Account to associate. If null, a new Account is created. |
| `contactId` | ID | Optional. Existing Contact to merge with. If null, a new Contact is created. |
| `opportunityName` | String | Name for the new Opportunity. Required if `doNotCreateOpportunity` is false. |
| `doNotCreateOpportunity` | Boolean | If true, no Opportunity is created. Default: false. |
| `convertedStatus` | String | **Required.** The Lead Status value to set. Must be a status marked as "Converted". |
| `ownerId` | ID | Optional. Owner for the new records. Defaults to Lead owner. |
| `sendNotificationEmail` | Boolean | Whether to send email notifications. Default: false. |
| `overwriteLeadSource` | Boolean | If true, existing Account/Contact LeadSource is overwritten. Default: false. |

### Conversion Edge Cases

- **Validation rules still fire** on the Account, Contact, and Opportunity during conversion. Ensure converted data passes all target object validations.
- **Triggers fire** on Account, Contact, and Opportunity (insert triggers) as well as Lead (update trigger).
- **Workflow rules** on the target objects are evaluated.
- **A Lead can only be converted once.** There is no "unconvert" operation.
- **Converted Leads are excluded** from standard Lead list views and reports by default (filter on `IsConverted = false`).
- **Campaign membership** is transferred from the Lead to the new Contact.
- **Activities** (Tasks/Events) are re-parented to the new Contact and Account.
- **Chatter feeds** are not transferred to the new records.

---

## Status Lifecycle

The Lead Status field governs the lead's position in the sales pipeline.

### Standard Status Flow

```
Open - Not Contacted  -->  Working - Contacted  -->  Closed - Converted
                                                 -->  Closed - Not Converted
```

### Important Status Rules

1. **Default Status:** New leads default to "Open - Not Contacted" if no status is explicitly set.
2. **Converted Status:** Only statuses marked as "Converted" in the Lead Status picklist metadata can be used in the `convertLead()` call. By default, only "Closed - Converted" is marked as converted.
3. **No Backward Enforcement:** Salesforce does not enforce a specific status progression by default. A lead can move from any status to any other status unless custom validation rules are in place.
4. **Status After Conversion:** The status is automatically updated to the `convertedStatus` value specified in the `convertLead()` call.
5. **Closed - Not Converted:** This status indicates a lead that was disqualified or unresponsive. The lead is not converted but is effectively closed.
6. **Custom Statuses:** Organizations can add custom statuses to the picklist. Always query the org's picklist values rather than hardcoding.
7. **Path Feature:** Salesforce Path (Lightning) can provide visual guidance for status progression but does not enforce ordering.

---

## Address Handling

### Single Address Model

Unlike Account (BillingAddress + ShippingAddress) and Contact (MailingAddress + OtherAddress), the Lead object has only **one address** composed of flat fields:

- `Street`
- `City`
- `State`
- `PostalCode`
- `Country`
- `Latitude`
- `Longitude`

### Address Conversion Mapping

During lead conversion, the Lead address maps to the **Contact's mailing address**:

| Lead Field | Contact Field |
|---|---|
| `Street` | `MailingStreet` |
| `City` | `MailingCity` |
| `State` | `MailingState` |
| `PostalCode` | `MailingPostalCode` |
| `Country` | `MailingCountry` |
| `Latitude` | `MailingLatitude` |
| `Longitude` | `MailingLongitude` |

The Contact's OtherAddress fields are **not** populated during conversion. The Account's BillingAddress and ShippingAddress are **not** populated from the Lead address (the Account address comes from the Account record itself, whether new or existing).

### State/Country Picklists

If State and Country Picklists are enabled in the org:
- `State` and `Country` become restricted picklist fields with ISO code values.
- API integrations must send valid ISO codes (e.g., "US" for United States, "CA" for California).
- Additional `StateCode` and `CountryCode` fields become available.
- Ensure your CDM values align with the org's configured picklist codes.

### Geocoding

- `Latitude` and `Longitude` can be manually set or auto-populated by Salesforce's geocoding feature (if enabled).
- Valid ranges: Latitude (-90 to 90), Longitude (-180 to 180).
- Setting one without the other is allowed but not recommended.

---

## Company Field Requirements

### Company Is Required (Unique to Lead)

The `Company` field is required on Lead, which is a key distinction from related objects:

| Object | Required Fields | Company/Account Relationship |
|---|---|---|
| **Lead** | `LastName`, `Company` | `Company` is a text field (not a lookup). |
| **Contact** | `LastName` | `AccountId` is optional (Contacts can exist without an Account). |
| **Account** | `Name` | `Name` is the equivalent of Lead's `Company`. |

### Implications

1. **No Lookup Relationship:** Lead.Company is a plain text field, not a reference to Account. There is no foreign key relationship until conversion.
2. **Company Name Variations:** The same company may be represented differently across leads (e.g., "Acme Corp", "Acme Corporation", "ACME"). This makes deduplication challenging.
3. **Conversion Matching:** During conversion, Salesforce can match the Lead.Company text to an existing Account.Name, but this is not automatic -- the user or API must specify the target Account ID.
4. **Required on Create:** Any API create call must include `Company`. Bulk imports must ensure this field is populated for every row.

---

## Read-Only Conversion Fields

The following fields are **read-only** and populated exclusively by the Salesforce Lead Conversion process:

| Field | Populated When | Value |
|---|---|---|
| `IsConverted` | Conversion completes | `true` |
| `ConvertedDate` | Conversion completes | Date of conversion (date only, no time) |
| `ConvertedAccountId` | Conversion completes | 18-char Account ID |
| `ConvertedContactId` | Conversion completes | 18-char Contact ID |
| `ConvertedOpportunityId` | Conversion completes (if Opportunity created) | 18-char Opportunity ID or `null` |

### Critical Rules

- These fields **cannot be set** via standard create/update DML operations.
- Attempting to write to these fields via the API results in a `FIELD_NOT_UPDATEABLE` error.
- The `IsConverted` field cannot be set back to `false` -- conversion is irreversible.
- Once a Lead is converted (`IsConverted = true`), the entire Lead record becomes effectively **read-only**. Attempts to update any field on a converted Lead will fail with `CANNOT_UPDATE_CONVERTED_LEAD`.
- **Exception:** System administrators can update certain fields on converted leads if the org-wide setting "Require Validation for Converted Leads" is disabled.

---

## Lead vs Contact/Account Field Alignment

Understanding how Lead fields correspond to Contact and Account fields is essential for conversion and data migration.

### Lead to Contact Field Mapping

| Lead Field | Contact Field | Notes |
|---|---|---|
| `FirstName` | `FirstName` | Direct mapping. |
| `LastName` | `LastName` | Direct mapping. |
| `Salutation` | `Salutation` | Direct mapping. |
| `Title` | `Title` | Direct mapping. |
| `Email` | `Email` | Direct mapping. |
| `Phone` | `Phone` | Direct mapping. |
| `MobilePhone` | `MobilePhone` | Direct mapping. |
| `Fax` | `Fax` | Direct mapping. |
| `Street` | `MailingStreet` | Note the "Mailing" prefix on Contact. |
| `City` | `MailingCity` | Note the "Mailing" prefix on Contact. |
| `State` | `MailingState` | Note the "Mailing" prefix on Contact. |
| `PostalCode` | `MailingPostalCode` | Note the "Mailing" prefix on Contact. |
| `Country` | `MailingCountry` | Note the "Mailing" prefix on Contact. |
| `LeadSource` | `LeadSource` | Direct mapping. Shared picklist. |
| `Description` | `Description` | Direct mapping. |
| `OwnerId` | `OwnerId` | Can be overridden during conversion. |

### Lead to Account Field Mapping

| Lead Field | Account Field | Notes |
|---|---|---|
| `Company` | `Name` | Lead.Company becomes Account.Name. |
| `Website` | `Website` | Direct mapping. |
| `Industry` | `Industry` | Direct mapping. Shared picklist. |
| `AnnualRevenue` | `AnnualRevenue` | Direct mapping. |
| `NumberOfEmployees` | `NumberOfEmployees` | Direct mapping. |
| `Street` | *(Not mapped)* | Lead address goes to Contact, not Account. |

### Fields Without Conversion Mapping

| Lead Field | Notes |
|---|---|
| `Rating` | No standard mapping. Often handled by custom logic. |
| `PhotoUrl` | Not transferred. Contact has its own PhotoUrl. |
| `Company` | Becomes Account.Name but is not linked back. |

---

## Duplicate Management

### Built-In Duplicate Rules

Salesforce provides standard duplicate rules for Leads:

1. **Standard Lead Duplicate Rule:** Matches leads based on a combination of name and company or name and email. Uses fuzzy matching.
2. **Lead-to-Contact Duplicate Rule:** Identifies leads that may already exist as contacts, flagging potential duplicates across objects.

### Matching Rules

| Rule Type | Fields Compared | Matching Algorithm |
|---|---|---|
| Lead-to-Lead | Name, Company, Email | Fuzzy match with threshold scoring |
| Lead-to-Contact | Name, Email | Fuzzy match with threshold scoring |

### Duplicate Handling in Integrations

- **DuplicateRuleHeader:** When creating leads via the API, you can use the `DuplicateRuleHeader` to control duplicate behavior:
  - `allowSave = true`: Allow the record to save even if duplicates are found.
  - `allowSave = false`: Block the save and return duplicate information.
  - `includeRecordDetails = true`: Return full details of matching records.
- **Upsert operations:** Use external IDs or the `Email` field for matching to avoid creating duplicates.
- **Bulk operations:** Duplicate rules are evaluated record-by-record. In bulk operations, consider pre-deduplication to improve performance.
- **Cross-object awareness:** Before creating a Lead, consider checking if the person already exists as a Contact (which would indicate they are already a customer or known contact).

### Best Practices

1. Always check for existing leads before creating new ones.
2. Use external IDs when available for deterministic matching.
3. Implement pre-processing deduplication for bulk imports.
4. Consider the `CompanyDunsNumber` field as a reliable company identifier for deduplication.
5. Establish naming conventions for `Company` to reduce text-based matching inconsistencies.
6. Configure duplicate rules in the target org to match your integration's duplicate handling strategy.

---

## Additional Edge Cases

### Email Validation

- Salesforce validates email format on the `Email` field (must contain `@` and a domain).
- Salesforce does **not** verify email deliverability on save.
- The `EmailBouncedReason` and `EmailBouncedDate` fields are populated by Salesforce email features when bounces are detected.
- Integration systems should validate email format before sending to Salesforce to avoid API errors.

### Owner Assignment

- `OwnerId` can reference a User or a Queue.
- When a Lead is assigned to a Queue, individual queue members can accept the lead.
- Lead Assignment Rules can automatically route leads based on criteria (e.g., geography, lead source).
- Assignment rules are triggered on create (and optionally on update) when the `AssignmentRuleHeader` is included in the API call.
- If no assignment rule matches and no Owner is specified, the Lead defaults to the creating user.

### Record Types

- Leads can have Record Types that control picklist values, page layouts, and business processes.
- When creating leads via API, specify `RecordTypeId` if the org uses multiple Lead record types.
- Record Type affects which picklist values are available for fields like `Status`, `LeadSource`, `Industry`, and `Rating`.

### Sharing and Visibility

- Lead sharing follows the org-wide default (Private, Public Read Only, or Public Read/Write).
- Manual sharing rules and criteria-based sharing rules can grant additional access.
- The `OwnerId` determines primary access; the owner always has full access.
- Territory Management (if enabled) can also affect Lead visibility.

### Merge Operations

- Leads can be merged (up to 3 at a time in the UI) to consolidate duplicate records.
- The surviving record is the "master" and retains its ID.
- Non-surviving records have `IsDeleted = true` and `MasterRecordId` set to the master's ID.
- Related records (activities, campaign memberships) are re-parented to the master record.
- Field values from non-master records can be selectively kept during the merge.

### Bulk API Considerations

- Lead creation supports Bulk API (v1 and v2) for high-volume operations.
- Bulk operations process records in batches (up to 10,000 records per batch in Bulk API v2).
- Triggers, validation rules, and duplicate rules are evaluated per record within batches.
- Consider using the `UPSERT` operation with an external ID field to handle create-or-update logic in a single operation.
- For very large imports, monitor API limits and consider serial mode to avoid lock contention.

### Person Accounts

- In orgs with Person Accounts enabled, the Lead conversion process can create a Person Account instead of a separate Account + Contact.
- The `IsPersonAccount` field on Account determines the account type.
- Person Account conversion uses different field mappings -- Lead fields map to the Person Account record directly.
- This significantly affects the conversion mapping logic and should be accounted for in integrations.

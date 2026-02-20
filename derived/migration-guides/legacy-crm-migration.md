# Legacy CRM to Salesforce Migration Guide

## Overview

This guide covers strategies and best practices for migrating data from legacy CRM systems -- including Microsoft Dynamics 365, HubSpot, Zoho CRM, and SugarCRM -- into Salesforce. It addresses migration planning, data auditing, field mapping, relationship preservation, historical data handling, and cutover execution.

---

## Migration Planning Checklist

### Pre-Migration Assessment

- [ ] Define migration scope: which objects, records, and date ranges to migrate
- [ ] Identify stakeholders and assign migration team roles
- [ ] Establish timeline with milestones and go/no-go checkpoints
- [ ] Inventory all source CRM objects and record counts
- [ ] Document all custom fields, picklists, and data types in the source system
- [ ] Identify data quality issues in the source (duplicates, incomplete records, stale data)
- [ ] Map source CRM objects to Salesforce standard and custom objects
- [ ] Define ID strategy (External IDs, cross-reference tables)
- [ ] Plan for historical data (activities, notes, attachments, emails)
- [ ] Determine user mapping (source users to Salesforce users)
- [ ] Provision a Salesforce sandbox for testing
- [ ] Establish rollback plan and success criteria
- [ ] Schedule cutover during low-activity period

### Migration Phases

```
Phase 1: Discovery & Audit
  |
  v
Phase 2: Field Mapping & Schema Design
  |
  v
Phase 3: Data Extraction & Cleansing
  |
  v
Phase 4: Sandbox Test Migration (1-3 iterations)
  |
  v
Phase 5: User Acceptance Testing (UAT)
  |
  v
Phase 6: Production Cutover
  |
  v
Phase 7: Post-Migration Validation & Cleanup
```

---

## Data Audit

### Source Data Inventory

For each source CRM, catalog the following:

| Audit Item | Details to Capture |
|------------|-------------------|
| Objects / Entities | List all objects and their record counts |
| Fields per Object | Field names, data types, lengths, required/optional |
| Picklist Values | All dropdown/option set values per field |
| Relationships | Parent-child, many-to-many, self-referential |
| Custom Fields | Custom fields that need Salesforce equivalents |
| Data Volume | Record counts, attachment sizes, file storage |
| Data Quality | Duplicates, nulls, orphaned records, invalid formats |
| Historical Data | Activities, emails, notes, change history |

### Data Quality Assessment

Run these checks against your source data before migration:

| Check | Query / Action | Resolution |
|-------|----------------|------------|
| Duplicate records | Group by name, email, or phone | Merge or flag duplicates |
| Missing required fields | Find records with null required fields | Populate or exclude |
| Invalid email formats | Regex validation on email fields | Fix or clear invalid emails |
| Orphaned child records | Find children with no matching parent | Reassign or exclude |
| Stale records | Records with no activity in 2+ years | Archive or exclude |
| Inconsistent picklist values | Multiple variations of the same value | Standardize values |
| Overlapping data | Same entity in multiple source tables | Consolidate |

---

## Field Mapping Strategies

### Mapping Principles

1. **Map to standard Salesforce fields first.** Only create custom fields for data that has no standard equivalent.
2. **Normalize picklist values.** Source systems often have inconsistent or misspelled values. Map all variants to the correct Salesforce picklist value.
3. **Convert data types.** Ensure source data types match Salesforce field types (e.g., source text dates to Salesforce date fields).
4. **Preserve relationships.** Map source foreign keys to Salesforce lookup/master-detail fields.
5. **Create External ID fields.** Add a custom External ID field on each Salesforce object to store the source system's record ID.

### External ID Strategy

Create a custom External ID field on each Salesforce object to store the source record identifier:

| Salesforce Object | External ID Field | Source System ID |
|-------------------|-------------------|------------------|
| Account | `Legacy_CRM_Id__c` | Source Account ID |
| Contact | `Legacy_CRM_Id__c` | Source Contact ID |
| Opportunity | `Legacy_CRM_Id__c` | Source Deal/Opportunity ID |
| Lead | `Legacy_CRM_Id__c` | Source Lead ID |
| Case | `Legacy_CRM_Id__c` | Source Ticket/Case ID |
| Campaign | `Legacy_CRM_Id__c` | Source Campaign ID |
| Product2 | `Legacy_CRM_Id__c` | Source Product ID |
| Contract | `Legacy_CRM_Id__c` | Source Contract ID |

**Benefits of External IDs:**
- Enable upsert operations (insert or update based on source ID match)
- Preserve referential integrity during relationship mapping
- Allow incremental/delta migrations after initial load
- Provide traceability back to the source system

---

## Source-Specific Object Mapping

### Microsoft Dynamics 365

| Dynamics 365 Entity | Salesforce Object | Notes |
|---------------------|-------------------|-------|
| Account | Account | Direct mapping; map `accountid` to `Legacy_CRM_Id__c` |
| Contact | Contact | Direct mapping; map `contactid` to `Legacy_CRM_Id__c` |
| Lead | Lead | Direct mapping; check for converted leads in Dynamics |
| Opportunity | Opportunity | Map `opportunityid`; convert `statuscode` to StageName |
| Case / Incident | Case | Map `incidentid`; convert `statecode` to Status |
| Campaign | Campaign | Direct mapping |
| Product | Product2 | Map `productid`; handle price list entries separately |
| Quote | Quote | Map `quoteid`; Opportunity association required |
| Order | Order | Map `salesorderid`; AccountId required |
| Contract | Contract | Map `contractid`; AccountId required |
| Activity (Task) | Task | Map `activityid`; map `regardingobjectid` to WhatId |
| Activity (Appointment) | Event | Map to Salesforce Event object |
| Note / Annotation | Note or ContentNote | Map `annotationid` |
| Attachment | Attachment or ContentVersion | Binary file migration |

**Dynamics 365 Field Mapping Considerations:**
- **Option Sets:** Dynamics option sets map to Salesforce picklists. Export the integer values and map to text labels.
- **Status/State:** Dynamics uses `statecode` (Active/Inactive) + `statuscode` (detail). Map to appropriate Salesforce Status picklist values.
- **Currency:** Dynamics supports multi-currency natively. Map `transactioncurrencyid` to Salesforce CurrencyIsoCode if multi-currency is enabled.
- **Lookups:** Dynamics uses polymorphic lookups (`regardingobjectid`). Map to the appropriate Salesforce lookup based on the entity type.

### HubSpot

| HubSpot Object | Salesforce Object | Notes |
|----------------|-------------------|-------|
| Company | Account | Map `companyId` to `Legacy_CRM_Id__c` |
| Contact | Contact or Lead | Determine if Contact or Lead based on lifecycle stage |
| Deal | Opportunity | Map `dealId`; convert `dealstage` to StageName |
| Ticket | Case | Map `ticketId`; convert `hs_pipeline_stage` to Status |
| Product | Product2 | Map `productId` |
| Line Item | OpportunityLineItem | Requires PricebookEntry mapping |
| Campaign | Campaign | Map campaign metadata |
| Engagement (Email) | Task or EmailMessage | Map to activity records |
| Engagement (Call) | Task | Map call activities |
| Engagement (Note) | Note or ContentNote | Map note content |
| Form Submission | Lead or CampaignMember | Depends on migration strategy |

**HubSpot Field Mapping Considerations:**
- **Properties vs Fields:** HubSpot uses "properties" which map to Salesforce "fields." Export property internal names.
- **Lifecycle Stage:** HubSpot's lifecycle stage (Subscriber, Lead, MQL, SQL, Opportunity, Customer) informs whether a record becomes a Salesforce Lead or Contact.
- **Deal Stage:** Map HubSpot deal pipeline stages to Salesforce Opportunity stages.
- **Associations:** HubSpot uses a flexible association model. Map to Salesforce lookups and junction objects.
- **Activity Timeline:** HubSpot engagements (emails, calls, meetings, notes) map to Salesforce Tasks, Events, and EmailMessages.

### Zoho CRM

| Zoho CRM Module | Salesforce Object | Notes |
|-----------------|-------------------|-------|
| Accounts | Account | Direct mapping; map Zoho ID to `Legacy_CRM_Id__c` |
| Contacts | Contact | Direct mapping |
| Leads | Lead | Direct mapping; check lead conversion status |
| Deals | Opportunity | Map `Stage` values; Amount and CloseDate mapping |
| Cases | Case | Map `Status` values |
| Campaigns | Campaign | Direct mapping |
| Products | Product2 | Map product details |
| Quotes | Quote | OpportunityId association required |
| Sales Orders | Order | AccountId required |
| Purchase Orders | Custom Object | No standard Salesforce equivalent |
| Invoices | Custom Object | No standard Salesforce equivalent (unless Salesforce Billing) |
| Tasks | Task | Map `WhatId` based on related module |
| Events | Event | Map event details |
| Notes | Note or ContentNote | Map note content |
| Attachments | Attachment or ContentVersion | Binary file migration |

**Zoho CRM Field Mapping Considerations:**
- **Custom Modules:** Zoho custom modules map to Salesforce custom objects.
- **Multi-Select Picklists:** Export as semicolon-delimited values; Salesforce uses the same format.
- **Lookup Fields:** Map Zoho lookup fields to Salesforce reference fields using External IDs.
- **Subforms:** Zoho subforms may require Salesforce custom child objects.

### SugarCRM

| SugarCRM Module | Salesforce Object | Notes |
|-----------------|-------------------|-------|
| Accounts | Account | Map `id` to `Legacy_CRM_Id__c` |
| Contacts | Contact | Direct mapping |
| Leads | Lead | Check `converted` flag |
| Opportunities | Opportunity | Map `sales_stage` to StageName |
| Cases | Case | Map `status` to Status |
| Campaigns | Campaign | Direct mapping |
| Products / Product Catalog | Product2 | Map product details |
| Quotes | Quote | OpportunityId required |
| Contracts | Contract | AccountId required |
| Calls | Task (Type = Call) | Map call activities |
| Meetings | Event | Map meeting details |
| Tasks | Task | Direct mapping |
| Notes | Note or ContentNote | Map note content |
| Documents | ContentVersion | File migration |
| Emails | EmailMessage or Task | Map email records |

**SugarCRM Field Mapping Considerations:**
- **Relate Fields:** SugarCRM relate fields map to Salesforce lookup fields.
- **Flex Relate:** SugarCRM flex relate (polymorphic) fields need mapping to specific Salesforce lookups.
- **Teams / ACL:** Map SugarCRM team-based access to Salesforce roles, profiles, and sharing rules.
- **Custom Modules:** Map to Salesforce custom objects.

---

## Relationship Preservation

### Strategy

Preserve relationships between migrated records using External IDs:

```
1. Assign External IDs to all source records
2. Load parent objects first (Account, Campaign, Product2)
3. Load child objects using parent External ID references
4. Verify relationships post-migration
```

### Example: Preserving Account-Contact Relationship

**Step 1:** Load Accounts with External ID:

```csv
Legacy_CRM_Id__c,Name,Industry,Phone
DYN-ACCT-001,"Acme Corporation",Technology,(415) 555-0100
DYN-ACCT-002,"Global Industries",Manufacturing,(312) 555-0200
```

**Step 2:** Load Contacts referencing Account External ID:

```csv
Legacy_CRM_Id__c,FirstName,LastName,Email,Account.Legacy_CRM_Id__c
DYN-CONT-001,John,Doe,john@acme.com,DYN-ACCT-001
DYN-CONT-002,Jane,Smith,jane@global.com,DYN-ACCT-002
```

### Example: Preserving Opportunity-Account Relationship

```csv
Legacy_CRM_Id__c,Name,StageName,CloseDate,Amount,Account.Legacy_CRM_Id__c
DYN-OPP-001,"Acme Enterprise Deal",Prospecting,2026-06-30,150000.00,DYN-ACCT-001
DYN-OPP-002,"Global Renewal",Negotiation/Review,2026-04-15,75000.00,DYN-ACCT-002
```

### Many-to-Many Relationships

For junction objects (e.g., CampaignMember, OpportunityContactRole), load both parent objects first, then load the junction records:

```csv
CampaignId,LeadId,Status
701xx000001AAAAAA,00Qxx000002BBBBBB,Sent
701xx000001AAAAAA,00Qxx000002CCCCCC,Responded
```

Or using External IDs:

```csv
Campaign.Legacy_CRM_Id__c,Lead.Legacy_CRM_Id__c,Status
DYN-CAMP-001,DYN-LEAD-001,Sent
DYN-CAMP-001,DYN-LEAD-002,Responded
```

---

## Historical Data Migration

### Activities (Tasks and Events)

| Source Data | Salesforce Object | Key Fields |
|-------------|-------------------|------------|
| Completed calls | Task (Type = Call) | `Subject`, `WhatId`, `WhoId`, `ActivityDate`, `Status = Completed` |
| Completed meetings | Event | `Subject`, `WhatId`, `WhoId`, `StartDateTime`, `EndDateTime` |
| Open tasks | Task | `Subject`, `WhatId`, `WhoId`, `ActivityDate`, `Status = Not Started` |
| Emails | Task or EmailMessage | Depends on architecture (EmailMessage requires Case parent) |

**Important:** Set `ActivityDate` and `CreatedDate` (if possible) to preserve historical timestamps. Note that `CreatedDate` is not settable via standard API; use the "Create Audit Fields" permission to set it during migration.

### Notes and Attachments

| Source Data | Salesforce Target | Method |
|-------------|-------------------|--------|
| Plain text notes | ContentNote (enhanced) or Note (classic) | Insert via API with parent relationship |
| File attachments | ContentVersion (Files) or Attachment (classic) | Upload binary content via API |
| Email attachments | ContentVersion linked to EmailMessage | Upload as Salesforce Files |

**ContentVersion Insert (Salesforce Files):**

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/ContentVersion/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "Title": "Contract Document",
    "PathOnClient": "contract.pdf",
    "VersionData": "{base64_encoded_content}",
    "FirstPublishLocationId": "001xx000003ABCDEF"
  }'
```

### Email History

Options for migrating email history:

| Approach | Pros | Cons |
|----------|------|------|
| Task records (Type = Email) | Simple; works with any parent | No threading; limited metadata |
| EmailMessage object | Rich email data; threading support | Requires parent Case record |
| ContentNote with email body | Preserves content as notes | No email-specific metadata |
| Skip email migration | Simplest approach | Historical emails lost |

---

## User Mapping

### Strategy

Map source CRM users to Salesforce users for ownership and activity assignment:

| Source Field | Salesforce Field | Mapping Strategy |
|-------------|------------------|------------------|
| Record Owner | `OwnerId` | Map source user ID to Salesforce User ID |
| Created By | `CreatedById` | Requires "Create Audit Fields" permission |
| Modified By | `LastModifiedById` | Requires "Create Audit Fields" permission |
| Activity Assignee | `OwnerId` (on Task/Event) | Map to Salesforce user |

### User Mapping Table

Create a cross-reference CSV mapping source user IDs to Salesforce User IDs:

```csv
Source_User_Id,Source_User_Name,Salesforce_User_Id,Salesforce_Username
DYN-USER-001,John Smith,005xx000001AAAAAA,john.smith@company.com
DYN-USER-002,Jane Doe,005xx000001BBBBBB,jane.doe@company.com
DYN-USER-003,Bob Wilson,005xx000001CCCCCC,bob.wilson@company.com
```

### Handling Deactivated Users

For records owned by users who no longer work at the company:

| Approach | Description |
|----------|-------------|
| Migration User | Assign all orphaned records to a dedicated "Migration User" |
| Manager Reassignment | Assign to the former user's manager |
| Queue Assignment | Place orphaned records in a queue for manual assignment |
| Default Owner | Assign to a default admin or team lead |

---

## Sandbox Testing

### Test Migration Process

1. **Provision a Full or Partial Copy Sandbox** (Full recommended for large migrations).
2. **Load a representative subset** (10-20% of data or at least 1000 records per object).
3. **Verify data integrity:** record counts, field values, relationships, picklist values.
4. **Test automation:** Verify triggers, flows, validation rules, and assignment rules work correctly with migrated data.
5. **User acceptance testing:** Have business users validate key records and workflows.
6. **Performance testing:** Measure load times, identify bottlenecks.
7. **Iterate:** Fix issues and re-run the test migration (typically 2-3 iterations).

### Test Migration Checklist

- [ ] Record counts match expected subset
- [ ] All required fields populated correctly
- [ ] Lookup relationships intact (Account-Contact, Account-Opportunity, etc.)
- [ ] Picklist values map correctly (no "Other" or blank overuse)
- [ ] Dates and datetimes display correctly (timezone handling)
- [ ] Currency values correct (especially if multi-currency)
- [ ] Owner assignments correct (all owned by valid active users)
- [ ] Historical activities (Tasks, Events) associated to correct records
- [ ] Notes and attachments accessible
- [ ] Duplicate rules do not block legitimate records
- [ ] Validation rules do not reject valid migrated data
- [ ] Triggers and flows execute without errors

---

## Cutover Planning

### Cutover Checklist

**Pre-Cutover (T minus 1 week):**
- [ ] Final sandbox test migration successful
- [ ] UAT sign-off from business stakeholders
- [ ] Communication plan sent to all users
- [ ] Go/no-go decision made
- [ ] Freeze changes in source CRM (if possible)
- [ ] Disable non-essential automation in Salesforce (triggers, flows, validation rules)
- [ ] Disable duplicate rules in Salesforce

**Cutover Day:**
- [ ] Final data export from source CRM
- [ ] Apply any delta changes since last extract
- [ ] Execute production migration in dependency order
- [ ] Verify record counts and data integrity
- [ ] Re-enable automation (triggers, flows, validation rules, duplicate rules)
- [ ] Smoke test: verify key records and workflows
- [ ] Communicate go-live to users

**Post-Cutover (T plus 1 week):**
- [ ] Monitor error logs and user-reported issues
- [ ] Address data quality issues discovered post-migration
- [ ] Run data validation queries
- [ ] Archive source CRM data (do not delete yet)
- [ ] Update integrations to point to Salesforce
- [ ] Decommission source CRM access (after stabilization period)
- [ ] Document lessons learned

### Rollback Strategy

| Scenario | Action |
|----------|--------|
| Critical data integrity issues | Delete migrated records using saved IDs from success files |
| Partial failure (some objects) | Re-run failed objects after fixing issues |
| Complete failure | Restore from pre-migration backup; revert to source CRM |
| Post-go-live issues | Fix forward (preferred) or targeted record corrections |

### Delta Migration

For migrations that span multiple days, capture and migrate delta (changed) records:

```
Day 1: Full migration of all historical data
Day 2-N: Extract records modified since last extract
         Apply deltas using upsert with External IDs
Day N+1: Final delta + cutover
```

Use the source system's `LastModifiedDate` or change tracking to identify delta records.

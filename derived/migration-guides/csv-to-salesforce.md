# CSV to Salesforce Import Patterns

## Overview

This guide covers best practices for importing CSV data into Salesforce, including format requirements, data preparation, import order, tool selection, error handling, and example templates.

---

## CSV Format Requirements

### Encoding and Structure

| Requirement | Value |
|-------------|-------|
| Encoding | UTF-8 (required for international characters) |
| Delimiter | Comma (`,`) |
| Line Ending | LF (`\n`) or CRLF (`\r\n`) |
| Header Row | Required; must use API field names (not labels) |
| Quoting | Enclose values containing commas, newlines, or quotes in double quotes |
| Escaping Quotes | Double-double-quotes (`""`) inside quoted values |
| Maximum File Size | 150 MB per upload (Bulk API 2.0); 10 MB (Workbench) |

### Data Type Formatting

| Data Type | Format | Example |
|-----------|--------|---------|
| Text / String | Plain text | `Acme Corporation` |
| Number / Integer | Numeric, no formatting | `500` |
| Currency | Decimal, no currency symbol | `150000.00` |
| Percent | Decimal value (not multiplied by 100) | `25` (means 25%) |
| Date | `YYYY-MM-DD` | `2026-06-30` |
| DateTime | `YYYY-MM-DDThh:mm:ss.sssZ` (ISO 8601 UTC) | `2026-06-30T14:30:00.000Z` |
| Boolean | `true` / `false` (case-insensitive) | `true` |
| Picklist | Exact picklist value (case-sensitive) | `Technology` |
| Reference (Lookup) | 15 or 18-character Salesforce ID | `001xx000003ABCDEF` |
| Null | Empty value (blank between delimiters) | `,,...` |
| Email | Valid email format | `jane@acme.com` |
| Phone | Any text format | `(555) 123-4567` |
| URL | Full URL with protocol | `https://www.acme.com` |

### Common Pitfalls

| Issue | Problem | Solution |
|-------|---------|----------|
| BOM characters | Excel adds BOM to UTF-8 files | Save as "CSV UTF-8" or strip BOM |
| Label vs API name | Using "Account Name" instead of "Name" | Always use API names as headers |
| Date format | Using `MM/DD/YYYY` instead of `YYYY-MM-DD` | Convert to ISO date format |
| Trailing spaces | Invisible spaces in field values | Trim all values before import |
| Line breaks in values | Multi-line text not quoted | Wrap multi-line values in double quotes |
| Special characters | Ampersands, quotes in names | Wrap in double quotes; escape internal quotes |

---

## Data Preparation Checklist

- [ ] Export source data to CSV with UTF-8 encoding
- [ ] Rename column headers to match Salesforce API field names
- [ ] Format dates as `YYYY-MM-DD` and datetimes as ISO 8601
- [ ] Format booleans as `true`/`false`
- [ ] Remove currency symbols, percent signs, and thousands separators from numeric fields
- [ ] Trim leading and trailing whitespace from all values
- [ ] Validate picklist values match exact Salesforce picklist entries
- [ ] Verify lookup IDs are valid 15 or 18-character Salesforce IDs
- [ ] Remove duplicate rows (especially for upsert with External IDs)
- [ ] Verify required fields are populated for every row
- [ ] Check field length limits (truncation will cause errors)
- [ ] Remove any BOM characters from the file header
- [ ] Test with a small batch (10-50 records) before full import

---

## Column Mapping

### Header Row Rules

- CSV headers must match API field names exactly (case-insensitive for most tools).
- Use relationship dot notation for lookup references via External ID:
  - `Account.External_Id__c` to set a Contact's Account via the Account's external ID.
- Columns that do not match any field API name are ignored.
- Fields not present in the CSV retain their existing values (for update/upsert).

### Finding API Field Names

**Via Salesforce UI:** Setup > Object Manager > {Object} > Fields & Relationships

**Via REST API:**
```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/describe \
  -H "Authorization: Bearer $TOKEN" | jq '.fields[] | {name: .name, label: .label, type: .type}'
```

**Via SOQL (field names in query):**
```sql
SELECT Id, Name, Industry, Phone FROM Account LIMIT 1
```

### Mapping External ID Relationships

Instead of using Salesforce record IDs for lookup fields, reference parent records by their External ID:

```csv
External_Id__c,FirstName,LastName,Email,Account.External_Id__c
CONT-001,John,Doe,john@acme.com,ACCT-001
CONT-002,Jane,Smith,jane@beta.com,ACCT-002
```

This maps the Contact's `AccountId` by matching the Account's `External_Id__c` value.

---

## Import Order

Load objects in dependency order to ensure parent records exist before children reference them.

### Recommended Sequence

```
Step  1: Account          -- no dependencies (load parent accounts first if using hierarchy)
Step  2: Contact          -- depends on Account (AccountId)
Step  3: Product2         -- no dependencies
Step  4: PricebookEntry   -- depends on Product2 + Pricebook2
Step  5: Opportunity      -- depends on Account (AccountId)
Step  6: Campaign         -- no dependencies
Step  7: Lead             -- no dependencies
Step  8: Case             -- depends on Account, optionally Contact
Step  9: Contract         -- depends on Account (AccountId)
Step 10: Order            -- depends on Account, optionally Contract
```

### Dependency Diagram

```
Level 0 (No Dependencies):
  Account, Product2, Campaign, Lead

Level 1 (Single Dependency):
  Contact         --> Account
  Opportunity     --> Account
  Contract        --> Account
  Case            --> Account
  Order           --> Account

Level 2 (Multiple Dependencies):
  PricebookEntry        --> Product2 + Pricebook2
  Order                 --> Account + Contract
  CampaignMember        --> Campaign + Lead/Contact

Level 3 (Deep Dependencies):
  OpportunityLineItem   --> Opportunity + PricebookEntry
  OrderItem             --> Order + PricebookEntry
  OpportunityContactRole --> Opportunity + Contact
```

### Tips per Object

| Object | Required Fields | Load Notes |
|--------|----------------|-----------|
| Account | `Name` | Load parent accounts first if using ParentId hierarchy; use External ID for upsert |
| Contact | `LastName` | Map `AccountId` or use `Account.External_Id__c` for relationship |
| Product2 | `Name` | Set `IsActive = true`; create before PricebookEntry |
| PricebookEntry | `Product2Id`, `Pricebook2Id`, `UnitPrice` | Add to Standard Pricebook first, then custom pricebooks |
| Opportunity | `Name`, `StageName`, `CloseDate` | Map `AccountId`; use valid StageName picklist values |
| Campaign | `Name` | Set `IsActive = true` for active campaigns |
| Lead | `LastName`, `Company` | Do not load already-converted leads |
| Case | None (by default) | Map `AccountId` and `ContactId` for proper association |
| Contract | `AccountId` | Status defaults to Draft; cannot change AccountId after creation |
| Order | `AccountId`, `EffectiveDate`, `Status` | Status defaults to Draft; optionally link ContractId |

---

## Tools

### Salesforce Data Loader

| Feature | Detail |
|---------|--------|
| Record Limit | Up to 5 million records |
| API Mode | SOAP API (default) or Bulk API |
| Platform | Windows, macOS |
| Automation | CLI mode with cron/scheduler |
| Best For | Large-volume loads, scheduled operations |

**Basic Usage:**
1. Launch Data Loader and log in.
2. Select operation: Insert, Update, Upsert, Delete, or Export.
3. Choose the target object.
4. Browse for CSV file.
5. Map CSV columns to Salesforce fields.
6. Review and execute.
7. Check success and error files.

### Data Import Wizard

| Feature | Detail |
|---------|--------|
| Record Limit | Up to 50,000 records |
| Access | Setup > Data Import Wizard |
| Supported Objects | Account, Contact, Lead, Campaign Member, Solution, Custom Objects |
| Best For | Small to medium imports, non-technical users |

**Limitations:**
- Does not support all objects (no Opportunity, Case, Order, Contract)
- No CLI/automation support
- Limited field mapping flexibility

### Workbench

| Feature | Detail |
|---------|--------|
| URL | https://workbench.developerforce.com |
| Record Limit | 10 MB file size limit |
| Operations | Insert, Update, Upsert, Delete via REST or Bulk API |
| Best For | Developer testing, ad-hoc imports, debugging |

**Workbench Import Steps:**
1. Log in to Workbench with Salesforce credentials.
2. Navigate to Data > Insert / Update / Upsert.
3. Select the object.
4. Choose CSV file.
5. For upsert, select the External ID field.
6. Click "Confirm" to execute.
7. Review results inline.

### Salesforce CLI (sf)

```bash
# Bulk upsert from CSV
sf data upsert bulk -s Account -f accounts.csv -i External_Id__c -w 10

# Bulk insert
sf data upsert bulk -s Contact -f contacts.csv -i External_Id__c

# Export data to CSV
sf data query -q "SELECT Id, Name FROM Account" -r csv > accounts_export.csv
```

### Tool Selection Matrix

| Criteria | Data Import Wizard | Data Loader | Workbench | SF CLI |
|----------|--------------------|-------------|-----------|--------|
| Record Volume | < 50K | < 5M | < 10 MB file | < 5M |
| Object Support | Limited | All objects | All objects | All objects |
| Automation | No | Yes (CLI) | No | Yes |
| Complexity | Low | Medium | Medium | Medium-High |
| Installation | None (in-browser) | Desktop app | None (in-browser) | CLI install |

---

## Error Handling

### Common Import Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `REQUIRED_FIELD_MISSING` | Required field not in CSV or blank | Add the field with valid values |
| `INVALID_FIELD` | Column header does not match any API name | Verify field API names in Object Manager |
| `MALFORMED_ID` | Invalid Salesforce ID | Check for 15 or 18-character valid IDs |
| `DUPLICATE_VALUE` | Duplicate on unique or External ID field | Remove duplicates from CSV |
| `INVALID_CROSS_REFERENCE_KEY` | Lookup references a nonexistent record | Verify parent records exist and IDs are correct |
| `FIELD_CUSTOM_VALIDATION_EXCEPTION` | Validation rule failure | Fix data to pass validation or temporarily deactivate rule |
| `UNABLE_TO_LOCK_ROW` | Record lock contention | Reduce batch size; use serial mode |
| `STRING_TOO_LONG` | Value exceeds field length | Truncate values to fit |
| `INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST` | Bad picklist value | Use exact picklist values from Salesforce |

### Error Recovery Process

```
1. Run import
2. Collect error file (error_TIMESTAMP.csv or failedResults)
3. Review sf__Error / ERROR column for each failed row
4. Fix data issues in the failed rows
5. Remove sf__Id and sf__Error columns (Bulk API) or ERROR column (Data Loader)
6. Re-import only the corrected rows
7. Repeat until all errors are resolved
```

---

## Post-Import Validation

- [ ] Verify record counts: imported rows vs. success file row count
- [ ] Spot-check 10-20 records in Salesforce UI for accuracy
- [ ] Verify lookup relationships are correctly linked
- [ ] Run SOQL queries to validate data integrity:

```sql
-- Check for null required fields
SELECT Id, Name FROM Account WHERE Name = null

-- Check for orphaned Contacts (no Account)
SELECT Id, FirstName, LastName FROM Contact WHERE AccountId = null

-- Count records by object
SELECT COUNT(Id) FROM Account WHERE CreatedDate = TODAY
SELECT COUNT(Id) FROM Contact WHERE CreatedDate = TODAY
```

- [ ] Re-enable any disabled validation rules, triggers, or workflows
- [ ] Re-enable duplicate rules
- [ ] Archive import files and result files for audit trail

---

## Example CSV Templates

### Account Insert

```csv
Name,Industry,Type,Phone,Website,BillingStreet,BillingCity,BillingState,BillingPostalCode,BillingCountry
"Acme Corporation",Technology,"Customer - Direct","(415) 555-0100",https://www.acme.com,"123 Main St","San Francisco",CA,94105,US
"Global Industries",Manufacturing,"Customer - Channel","(312) 555-0200",https://www.globalind.com,"456 Oak Ave",Chicago,IL,60601,US
"Smith & Co",Finance,Prospect,"(212) 555-0300",,"789 Pine Rd","New York",NY,10001,US
```

### Contact Insert (with Account ID)

```csv
FirstName,LastName,Email,Phone,Title,AccountId,Department,MailingCity,MailingState
John,Doe,john.doe@acme.com,(415) 555-0101,VP of Sales,001xx000003ABCDEF,Sales,San Francisco,CA
Jane,Smith,jane.smith@global.com,(312) 555-0201,Director of Engineering,001xx000003GHIJKL,Engineering,Chicago,IL
```

### Opportunity Insert

```csv
Name,AccountId,StageName,CloseDate,Amount,Probability,Type,LeadSource
"Acme Corp - Enterprise License",001xx000003ABCDEF,Prospecting,2026-06-30,150000.00,10,New Customer,Web
"Global Ind - Renewal",001xx000003GHIJKL,Negotiation/Review,2026-04-15,75000.00,75,Existing Customer - Renewal,Partner Referral
```

### Lead Insert

```csv
FirstName,LastName,Company,Email,Phone,Title,LeadSource,Industry,Status
Alice,Johnson,TechStart Inc,alice@techstart.com,(650) 555-0400,CEO,Web,Technology,Open
Bob,Williams,HealthCorp,bob@healthcorp.com,(310) 555-0500,CTO,Trade Show,Healthcare,Open
```

### Contract Insert

```csv
AccountId,Status,StartDate,ContractTerm,SpecialTerms,OwnerExpirationNotice
001xx000003ABCDEF,Draft,2026-03-01,12,"Net 30 payment terms",90
001xx000003GHIJKL,Draft,2026-04-01,24,"Net 60 payment terms, 2% early payment discount",120
```

### Account Upsert (with External ID)

```csv
External_Id__c,Name,Industry,Phone,Website
ACCT-001,"Acme Corporation",Technology,(415) 555-0100,https://www.acme.com
ACCT-002,"Global Industries",Manufacturing,(312) 555-0200,https://www.globalind.com
ACCT-003,"New Startup LLC",Technology,(650) 555-0600,https://www.newstartup.io
```

### Contact Upsert (with External ID and Relationship Mapping)

```csv
External_Id__c,FirstName,LastName,Email,Account.External_Id__c,Title
CONT-001,John,Doe,john.doe@acme.com,ACCT-001,VP of Sales
CONT-002,Jane,Smith,jane.smith@global.com,ACCT-002,Director of Engineering
CONT-003,Alice,Johnson,alice@newstartup.io,ACCT-003,CEO
```

### Bulk Delete

```csv
Id
001xx000003ABCDEF
001xx000003GHIJKL
001xx000003MNOPQR
```

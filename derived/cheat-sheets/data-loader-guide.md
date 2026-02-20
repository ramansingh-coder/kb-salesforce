# Data Loader Guide -- Cheat Sheet

> Bulk data loading patterns, tools, and best practices for Salesforce data operations.

---

## Salesforce Data Loader Overview

Salesforce Data Loader is a client application for bulk importing and exporting data. It supports insert, update, upsert, delete, and export operations for all standard and custom objects.

### Key Features

- Supports up to 5 million records per operation
- CSV-based input/output
- Command-line interface (CLI) for automation
- Available for Windows and macOS
- Supports both SOAP and Bulk API backends
- Encryption utility for securing passwords

### When to Use Data Loader vs. Other Tools

| Scenario | Recommended Tool |
|----------|-----------------|
| < 50 records | Data Import Wizard (Setup UI) |
| 50 - 50,000 records | Data Loader or Import Wizard |
| 50,000 - 5,000,000 records | Data Loader (Bulk API mode) |
| > 5,000,000 records | Data Loader with Bulk API + scripted batches |
| Automated/scheduled loads | Data Loader CLI or third-party ETL |
| Complex transformations | Third-party ETL (MuleSoft, Informatica, Talend) |

---

## CSV Format Requirements

### General Rules

- **Encoding:** UTF-8 (required for international characters)
- **Delimiter:** Comma (`,`)
- **Line ending:** LF (`\n`) or CRLF (`\r\n`)
- **Header row:** Required; must match API field names exactly
- **Quoting:** Enclose values containing commas, newlines, or quotes in double quotes
- **Escaping quotes:** Use double-double-quotes (`""`) inside quoted values
- **Null values:** Empty field (no value between delimiters) = null
- **Boolean values:** `true`/`false` (case-insensitive) or `1`/`0`
- **Dates:** `YYYY-MM-DD` format
- **Date/Time:** `YYYY-MM-DDThh:mm:ss.sssZ` (ISO 8601 UTC) or `YYYY-MM-DDThh:mm:ss.sss+hhmm`

### Example CSV -- Account Insert

```csv
Name,Industry,BillingStreet,BillingCity,BillingState,BillingPostalCode,Phone,Website
"Acme Corporation",Technology,"123 Main St","San Francisco",CA,94105,415-555-0100,https://www.acme.com
"Global Industries","Manufacturing","456 Oak Ave","Chicago",IL,60601,312-555-0200,https://www.globalind.com
"Smith & Co",Finance,"789 Pine Rd","New York",NY,10001,212-555-0300,
```

### Example CSV -- Contact Insert (with Lookup)

```csv
FirstName,LastName,Email,AccountId,Title,Phone
John,Doe,john.doe@acme.com,001xx000003ABCDEF,VP of Sales,415-555-0101
Jane,Smith,jane.smith@global.com,001xx000003GHIJKL,Director of Engineering,312-555-0201
```

### Example CSV -- Upsert (with External ID)

```csv
External_Id__c,Name,Industry,Phone
EXT-001,"Acme Corporation",Technology,415-555-0100
EXT-002,"New Company","Consulting",650-555-0400
```

---

## Operations

### Insert

Creates new records. Does not check for duplicates.

**CSV Requirements:**
- Do NOT include Id column
- Include all required fields
- Include any other fields to populate

**Data Loader Steps:**
1. Select "Insert" operation
2. Choose the object (e.g., Account)
3. Browse for CSV file
4. Map CSV columns to Salesforce fields
5. Review mapping and click "Finish"

### Update

Modifies existing records. Requires Salesforce record IDs.

**CSV Requirements:**
- MUST include `Id` column with valid 15 or 18-character Salesforce IDs
- Include only fields to update (unchanged fields can be omitted)

```csv
Id,Industry,Phone
001xx000003ABCDEF,Finance,415-555-9999
001xx000003GHIJKL,Technology,312-555-8888
```

### Upsert

Inserts new records or updates existing records based on an External ID field.

**CSV Requirements:**
- Include the External ID field (used to match existing records)
- Do NOT include Salesforce Id column
- If External ID matches an existing record: UPDATE
- If no match: INSERT
- If multiple matches: ERROR

```csv
External_Id__c,Name,Industry
EXT-001,"Acme Corporation Updated",Technology
EXT-003,"Brand New Company",Healthcare
```

**Upsert Relationship Mapping:**
To set lookup relationships during upsert, use the related object's external ID:

```csv
External_Id__c,Name,Account.External_Id__c
CONT-001,John Doe,ACCT-001
```

### Delete

Removes records from Salesforce (moves to Recycle Bin).

**CSV Requirements:**
- MUST include `Id` column only

```csv
Id
001xx000003ABCDEF
001xx000003GHIJKL
```

### Hard Delete

Permanently removes records (bypasses Recycle Bin). Requires "Bulk API Hard Delete" permission.

### Export / Export All

- **Export:** Retrieves records excluding those in the Recycle Bin.
- **Export All:** Retrieves records including those in the Recycle Bin and archived records.

Specify a SOQL query to define the export:

```sql
SELECT Id, Name, Industry, Phone FROM Account WHERE Industry = 'Technology'
```

---

## Batch Size Recommendations

| API Mode | Default Batch Size | Recommended | Max |
|----------|-------------------|-------------|-----|
| SOAP API (Data Loader) | 200 | 200 | 200 |
| Bulk API 1.0 | 2,000 | 5,000-10,000 | 10,000 |
| Bulk API 2.0 | Auto-batched | N/A (file-based) | 150 MB per file |

### Tuning Batch Size

- **Simple objects (no triggers, no workflows):** Use max batch size
- **Objects with triggers:** Reduce to 200-500 to avoid governor limits
- **Objects with complex automation (flows, process builder):** Reduce to 50-200
- **Objects with sharing recalculations:** Reduce batch size; consider serial mode
- **When encountering UNABLE_TO_LOCK_ROW:** Reduce batch size and use serial mode

---

## Error Handling

### Success and Error Files

After every Data Loader operation, two files are generated:

1. **Success file** (`success_TIMESTAMP.csv`):
   - Contains successfully processed records
   - Includes the Salesforce `Id` of each record (useful for inserts)
   - Same columns as input CSV plus `ID` and `CREATED` columns

2. **Error file** (`error_TIMESTAMP.csv`):
   - Contains records that failed
   - Includes `ERROR` column with the failure reason
   - Same columns as input CSV plus `ERROR` column

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `REQUIRED_FIELD_MISSING` | Missing a required field | Add the required field to your CSV |
| `INVALID_FIELD` | Column name does not match any field API name | Check field API names in Object Manager |
| `DUPLICATE_VALUE` | Unique or External ID field has duplicate | De-duplicate your data |
| `INVALID_CROSS_REFERENCE_KEY` | Lookup ID references a nonexistent record | Verify parent records exist |
| `FIELD_CUSTOM_VALIDATION_EXCEPTION` | Record fails a validation rule | Fix data to pass validation or deactivate rule |
| `UNABLE_TO_LOCK_ROW` | Record lock contention | Reduce batch size; use serial mode |
| `STRING_TOO_LONG` | Value exceeds field length | Truncate values to fit |
| `MALFORMED_ID` | Invalid Salesforce ID format | Check for 15/18-char valid IDs |
| `INSUFFICIENT_ACCESS_ON_CROSS_REFERENCE_ENTITY` | No access to related record | Check sharing rules and permissions |

---

## Data Loader CLI (Command Line)

### Configuration

The CLI uses two configuration files:

1. **process-conf.xml** -- Defines operations (beans)
2. **config.properties** -- Connection settings

### Key config.properties Settings

```properties
sfdc.endpoint=https://login.salesforce.com
sfdc.username=your.username@example.com
sfdc.password=ENCRYPTED_PASSWORD
sfdc.timeoutSecs=540
sfdc.loadBatchSize=200
sfdc.useBulkApi=true
sfdc.bulkApiSerialMode=false
sfdc.insertNulls=false
sfdc.noCompression=false
sfdc.debugMessages=false
process.operation=insert
process.mappingFile=/path/to/mapping.sdl
dataAccess.name=/path/to/input.csv
dataAccess.type=csvRead
process.outputSuccess=/path/to/success.csv
process.outputError=/path/to/error.csv
```

### Encrypting Password

```bash
# Generate encryption key
java -cp dataloader.jar com.salesforce.dataloader.security.EncryptionUtil -k

# Encrypt password (password + security token)
java -cp dataloader.jar com.salesforce.dataloader.security.EncryptionUtil \
  -e "passwordSecurityToken" key_file
```

### Running CLI

```bash
# macOS / Linux
java -cp dataloader.jar -Dsalesforce.config.dir=/path/to/config \
  com.salesforce.dataloader.process.ProcessRunner process.name=myProcess

# Windows
process.bat process.name=myProcess
```

### Mapping File (.sdl)

Maps CSV columns to Salesforce fields:

```
# Mapping file format: CSV_COLUMN=SF_FIELD
Name=Name
Industry=Industry
BillingStreet=BillingStreet
BillingCity=BillingCity
Ext_Id=External_Id__c
```

### Scheduling with Cron

```bash
# Run daily at 2 AM
0 2 * * * /usr/bin/java -cp /opt/dataloader/dataloader.jar \
  -Dsalesforce.config.dir=/opt/dataloader/config \
  com.salesforce.dataloader.process.ProcessRunner process.name=dailyAccountLoad
```

---

## Alternative Tools

### dataloader.io (Cloud-Based)

- **URL:** https://dataloader.io
- **Pros:** No install needed; scheduled imports; visual mapping; free tier (10K records/month)
- **Cons:** Data passes through third-party servers; limited free tier
- **Best for:** Quick ad-hoc imports, non-technical users

### Workbench

- **URL:** https://workbench.developerforce.com
- **Pros:** Free; web-based; supports SOQL, REST API, Metadata API, Bulk API
- **Cons:** Manual; not for automated workflows; 10 MB file limit
- **Best for:** Developer testing, ad-hoc queries, debugging

### DemandTools (Validity)

- **Pros:** Advanced deduplication; mass field updates; data quality features
- **Cons:** Paid; Windows only
- **Best for:** Data quality management, deduplication projects

### MuleSoft / Informatica / Talend

- **Pros:** Enterprise ETL; complex transformations; scheduling; monitoring
- **Cons:** Expensive; steep learning curve
- **Best for:** Enterprise integrations, complex data pipelines

### Salesforce CLI (sfdx / sf)

```bash
# Export data
sf data export tree -q "SELECT Id, Name FROM Account LIMIT 100" -d ./output

# Import data
sf data import tree -f ./accounts.json

# Bulk upsert
sf data upsert bulk -s Account -f accounts.csv -i External_Id__c
```

---

## Loading Order (Parent Objects First)

When loading data across related objects, load in dependency order to ensure parent records exist before children reference them.

### Recommended Load Sequence

```
Step 1: Campaign         (no dependencies)
Step 2: Account          (no dependencies, or load parent accounts first)
Step 3: Contact          (depends on Account)
Step 4: Lead             (no dependencies)
Step 5: Product2         (no dependencies)
Step 6: Pricebook2       (standard pricebook auto-exists; create custom ones)
Step 7: PricebookEntry   (depends on Product2 + Pricebook2)
Step 8: Opportunity      (depends on Account)
Step 9: Contract         (depends on Account)
Step 10: Order           (depends on Account, optionally Contract)
Step 11: OrderItem       (depends on Order + PricebookEntry)
Step 12: OpportunityLineItem (depends on Opportunity + PricebookEntry)
Step 13: Case            (depends on Account, optionally Contact)
Step 14: CampaignMember  (depends on Campaign + Lead or Contact)
Step 15: OpportunityContactRole (depends on Opportunity + Contact)
```

### Load Sequence Diagram

```
Level 0 (No Dependencies):
  Campaign, Account (no parent), Lead, Product2

Level 1 (Single Dependency):
  Contact (-> Account)
  Opportunity (-> Account)
  Contract (-> Account)
  Order (-> Account)
  Case (-> Account)
  Pricebook2 (create custom price books)

Level 2 (Multiple Dependencies):
  PricebookEntry (-> Product2 + Pricebook2)
  Order (-> Account + Contract)
  CampaignMember (-> Campaign + Lead/Contact)

Level 3 (Deep Dependencies):
  OpportunityLineItem (-> Opportunity + PricebookEntry)
  OrderItem (-> Order + PricebookEntry)
  OpportunityContactRole (-> Opportunity + Contact)
```

### Tips for Each Object

| Object | Load Tips |
|--------|-----------|
| **Account** | Load parent accounts first if using hierarchy; use External ID for upsert |
| **Contact** | Map AccountId or use Account External ID for relationship; LastName is required |
| **Opportunity** | Name, StageName, CloseDate required; map AccountId |
| **Contract** | AccountId required; Status defaults to Draft |
| **Lead** | LastName and Company required; do not load if already converted |
| **Case** | No required fields by default; map AccountId and ContactId for context |
| **Product2** | Name required; set IsActive=true; create before PricebookEntry |
| **PricebookEntry** | Must add to Standard Pricebook first, then custom pricebooks |
| **Order** | AccountId, EffectiveDate, Status required; Status defaults to Draft |
| **Campaign** | Name required; set IsActive=true for active campaigns |

---

## Pre-Load Checklist

- [ ] Back up existing data (export current records)
- [ ] Validate CSV format (UTF-8 encoding, correct delimiters)
- [ ] Verify all required fields are present
- [ ] Verify all lookup IDs reference existing records
- [ ] Check field lengths (no truncation will occur)
- [ ] Review validation rules (disable temporarily if needed)
- [ ] Review triggers and workflows (disable if doing initial load)
- [ ] Review duplicate rules (disable if intentional duplicates)
- [ ] Test with a small batch first (10-50 records)
- [ ] Plan load order (parent objects before children)
- [ ] Confirm API limits have sufficient headroom
- [ ] Schedule load during off-peak hours if large volume
- [ ] Prepare rollback plan (keep IDs from success file for potential delete)

---

## Post-Load Checklist

- [ ] Review success/error files
- [ ] Verify record counts match expectations
- [ ] Spot-check records in Salesforce UI
- [ ] Re-enable any disabled validation rules, triggers, or workflows
- [ ] Re-enable duplicate rules
- [ ] Verify relationships are correctly linked
- [ ] Run data quality checks (nulls, duplicates, formats)
- [ ] Archive load files and results for audit trail

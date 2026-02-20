# Data Quality -- Deduplication, Matching, and Cleansing

This guide covers data quality management in Salesforce, including duplicate detection, matching rules, data cleansing patterns, enrichment, merge operations, and monitoring.

---

## Salesforce Duplicate Management

Salesforce provides built-in Duplicate Management through Duplicate Rules and Matching Rules.

### How It Works

```
Record Create/Update
       |
       v
Matching Rule(s) evaluate
       |
       +--> No match found --> Record saved
       |
       +--> Match found --> Duplicate Rule applies
                |
                +--> Action: Alert (user sees warning, can save)
                |
                +--> Action: Block (user cannot save)
                |
                +--> Action: Report (no user notification, logged)
```

### Matching Rules

Matching Rules define the criteria for identifying potential duplicates.

#### Standard Matching Rules

Salesforce provides standard matching rules for Account, Contact, and Lead:

| Object | Rule Name | Fields Compared |
|---|---|---|
| Account | Standard Account Matching Rule | Account Name, Billing Street, Billing City, Billing State, Billing Postal Code, Billing Country |
| Contact | Standard Contact Matching Rule | First Name, Last Name, Email, Phone, Title, Mailing Street |
| Lead | Standard Lead Matching Rule | First Name, Last Name, Email, Phone, Title, Company, Street |

#### Custom Matching Rules

Create custom Matching Rules for more specific matching logic:

1. Navigate to Setup > Matching Rules > New Rule.
2. Select the object.
3. Define match criteria (field, matching method, match blank fields option).

#### Matching Methods

| Method | Description | Example |
|---|---|---|
| Exact | Fields must match exactly | `john@acme.com` = `john@acme.com` |
| Fuzzy: First Name | Phonetic and nickname matching | `John` matches `Jon`, `Johnny` |
| Fuzzy: Last Name | Phonetic matching for last names | `Smith` matches `Smyth` |
| Fuzzy: Company Name | Normalized company name matching | `Acme Corp.` matches `Acme Corporation` |
| Fuzzy: Title | Job title normalization | `VP Sales` matches `Vice President of Sales` |
| Fuzzy: Street | Address normalization | `123 Main St.` matches `123 Main Street` |
| Fuzzy: City | City name normalization | `SF` matches `San Francisco` |
| Fuzzy: Phone | Phone number normalization | `(415) 555-1234` matches `4155551234` |
| Fuzzy: Email | Email normalization | Case-insensitive comparison |

### Duplicate Rules

Duplicate Rules define what happens when a Matching Rule finds potential duplicates.

#### Configuration Options

| Setting | Options | Description |
|---|---|---|
| Action on Create | Alert, Block, Allow | What happens when creating a duplicate |
| Action on Edit | Alert, Block, Allow | What happens when editing creates a duplicate |
| Report | On/Off | Log duplicate matches in Duplicate Record Sets |
| Comparison Scope | Same object, Cross-object | Compare against same object or different object |

#### Cross-Object Duplicate Rules

Cross-object rules can detect duplicates across different objects. For example, a Lead can be matched against existing Contacts:

| Source Object | Target Object | Use Case |
|---|---|---|
| Lead | Contact | Prevent Lead creation when Contact already exists |
| Lead | Lead | Prevent duplicate Lead creation |
| Contact | Contact | Prevent duplicate Contact creation |
| Account | Account | Prevent duplicate Account creation |

### Enabling Duplicate Management

1. Navigate to Setup > Duplicate Rules.
2. Activate the standard rules or create custom rules.
3. Navigate to Setup > Matching Rules.
4. Activate the matching rules referenced by your duplicate rules.

---

## Standard Matching Algorithms

Salesforce uses several algorithms for fuzzy matching.

### Phonetic Matching

Identifies names that sound similar but are spelled differently.

| Input | Matches |
|---|---|
| Smith | Smyth, Smythe |
| John | Jon, Johan |
| Catherine | Katherine, Kathryn |
| Steven | Stephen, Stefan |

### Token-Based Matching

Breaks compound values into tokens and matches on individual tokens.

| Input | Matches (Company Name) |
|---|---|
| Acme Corporation | Acme Corp, Acme Corp., The Acme Corporation |
| International Business Machines | IBM, I.B.M. |

### Normalization

Standardizes values before comparison.

| Original | Normalized |
|---|---|
| 123 Main Street | 123 main st |
| (415) 555-1234 | 4155551234 |
| john.smith@ACME.com | john.smith@acme.com |
| VP of Sales & Marketing | vp sales marketing |

---

## External ID Strategy for Deduplication

External IDs provide the most reliable deduplication mechanism for integration scenarios.

### Strategy

1. Define an External ID field on each object (e.g., `External_ID__c`).
2. Mark it as **Unique** to enforce uniqueness at the database level.
3. Use upsert operations with the External ID for all data loading.
4. The External ID serves as the authoritative identifier from the source system.

### Benefits

| Benefit | Description |
|---|---|
| Deterministic | No fuzzy matching -- exact match on unique key |
| Idempotent | Upsert prevents duplicates even with retries |
| Cross-system | Links records across Salesforce and source systems |
| No false positives | Unique constraint prevents ambiguity |

### External ID Field Design

| Consideration | Recommendation |
|---|---|
| Data type | Text (up to 255 characters) |
| Case sensitivity | Mark as case-insensitive if appropriate |
| Format | Use a consistent prefix + unique value (e.g., `SRC-12345`) |
| Uniqueness | Always mark as Unique |
| Indexing | External ID fields are automatically indexed |

### Example: Multi-Source External IDs

When data comes from multiple source systems, use separate External ID fields or a composite key:

| Source System | External ID Field | Example Value |
|---|---|---|
| ERP | `ERP_ID__c` | `ERP-ACC-001` |
| Marketing Automation | `Marketing_ID__c` | `MKT-12345` |
| Legacy CRM | `Legacy_CRM_ID__c` | `LCRM-A00001` |

---

## Data Cleansing Patterns

### Normalization

Normalization converts data to a consistent format.

#### Text Normalization

| Rule | Before | After |
|---|---|---|
| Trim whitespace | `  Acme Corp  ` | `Acme Corp` |
| Remove double spaces | `Acme  Corp` | `Acme Corp` |
| Proper case (names) | `john SMITH` | `John Smith` |
| Upper case (codes) | `us` | `US` |
| Remove special characters | `Acme (Corp.)` | `Acme Corp` |

#### Null/Empty Standardization

| Rule | Before | After |
|---|---|---|
| Empty string to null | `""` | `null` |
| Whitespace-only to null | `"   "` | `null` |
| Placeholder to null | `"N/A"`, `"n/a"`, `"none"`, `"-"` | `null` |

### Standardization

Standardization applies consistent formatting rules to specific field types.

---

## Address Standardization

### Address Components

| Component | Salesforce Field (Account) | Standardization Rule |
|---|---|---|
| Street | `BillingStreet` | Abbreviate street types (Street -> St, Avenue -> Ave) |
| City | `BillingCity` | Proper case, expand abbreviations |
| State | `BillingState` | Use 2-letter state code (US) or full name (international) |
| Postal Code | `BillingPostalCode` | US: 5-digit or ZIP+4 (12345 or 12345-6789) |
| Country | `BillingCountry` | Use ISO 3166-1 alpha-2 codes (US, GB, DE) or full name if State/Country picklists enabled |

### Common Street Abbreviations

| Full | Abbreviation |
|---|---|
| Street | St |
| Avenue | Ave |
| Boulevard | Blvd |
| Drive | Dr |
| Lane | Ln |
| Road | Rd |
| Court | Ct |
| Place | Pl |
| Suite | Ste |
| Apartment | Apt |

### State/Country Picklists

Salesforce supports State and Country picklists that enforce standardized values:

1. Navigate to Setup > State and Country/Territory Picklists.
2. Enable the feature.
3. Salesforce provides standard ISO codes for countries and subdivisions.

**Benefits**: Eliminates inconsistent state/country entries (e.g., "CA" vs "California" vs "Calif.").

---

## Phone Number Formatting (E.164)

### E.164 Standard

The E.164 format is the international standard for phone numbers:

```
+[country code][subscriber number]
```

### Examples

| Input | E.164 Format |
|---|---|
| (415) 555-1234 | +14155551234 |
| 415.555.1234 | +14155551234 |
| 44 20 7946 0958 | +442079460958 |
| +49 30 12345678 | +493012345678 |
| 1-800-555-0199 | +18005550199 |

### Normalization Rules

1. Remove all non-numeric characters except leading `+`.
2. If no country code, assume default country (e.g., US = +1).
3. Store in E.164 format.
4. Display in localized format for the user.

### Salesforce Phone Fields

Salesforce phone fields are free-text (no built-in formatting enforcement). Standardize before saving:

```
Input:  "(415) 555-1234"
Clean:  "4155551234"
E.164:  "+14155551234"
Store:  "+14155551234"  (in Salesforce Phone field)
```

---

## Email Validation

### Validation Rules

| Check | Rule | Example |
|---|---|---|
| Format | Must match `user@domain.tld` pattern | `john@acme.com` (valid) |
| Domain exists | DNS MX record lookup | `acme.com` has MX records |
| No disposable domains | Block temporary email providers | Block `mailinator.com`, `guerrillamail.com` |
| No role-based addresses | Flag (do not block) generic addresses | Flag `info@`, `support@`, `sales@` |
| Case normalization | Lowercase the entire email | `John@Acme.COM` becomes `john@acme.com` |
| Trim whitespace | Remove leading/trailing spaces | `" john@acme.com "` becomes `john@acme.com` |

### Salesforce Email Validation

Salesforce has built-in email format validation on Email fields. It rejects obviously malformed addresses but does not verify domain existence or deliverability.

### Additional Validation (Pre-Send)

For integrations, validate emails before sending to Salesforce:

```
function validate_email(email):
    email = email.strip().lower()
    if not matches_pattern(email, r'^[^@]+@[^@]+\.[^@]+$'):
        return INVALID, "Malformed email format"
    if is_disposable_domain(email):
        return INVALID, "Disposable email domain"
    if not has_mx_record(extract_domain(email)):
        return INVALID, "Domain has no MX record"
    return VALID, email
```

---

## Picklist Value Normalization

### Problem

External systems may use different values than Salesforce picklists. For example:

| External Value | Salesforce Picklist Value |
|---|---|
| `tech` | `Technology` |
| `TECHNOLOGY` | `Technology` |
| `IT` | `Technology` |
| `Healthcare` | `Healthcare` (exact match) |
| `Health Care` | `Healthcare` |

### Solution: Value Mapping Table

Maintain a mapping table that translates external values to valid Salesforce picklist values.

```json
{
  "field": "Industry",
  "mappings": [
    {"source_values": ["tech", "TECHNOLOGY", "IT", "Info Tech", "Information Technology"], "target_value": "Technology"},
    {"source_values": ["Healthcare", "Health Care", "Health", "Medical"], "target_value": "Healthcare"},
    {"source_values": ["Finance", "Financial", "Financial Services", "Banking"], "target_value": "Finance"},
    {"source_values": ["Manufacturing", "Mfg", "MFG"], "target_value": "Manufacturing"}
  ],
  "default_value": null,
  "on_no_match": "reject"
}
```

### Validation Against Active Picklist Values

Before sending data, validate picklist values against the Salesforce metadata:

```http
GET /services/data/v59.0/sobjects/Account/describe HTTP/1.1
```

Parse the `picklistValues` array for the target field and verify the value is in the active values list.

Refer to the picklist values documented in `terminologies/picklist-values/` and `objects/<object>/validations/` for each object.

---

## Data Enrichment

### Salesforce Data.com (Legacy)

Data.com (formerly Jigsaw) has been retired. For data enrichment, use third-party services.

### Third-Party Enrichment Services

| Service | Data Provided | Integration Method |
|---|---|---|
| Dun & Bradstreet (D&B) | Company firmographics, D-U-N-S number | AppExchange package, API |
| ZoomInfo | Company and contact data | AppExchange, API |
| Clearbit | Company and contact enrichment | API, AppExchange |
| LinkedIn Sales Navigator | Contact and company data | AppExchange integration |
| FullContact | Contact data enrichment | API |

### Enrichment Workflow

```
1. New record created in Salesforce (or external system)
       |
       v
2. Enrichment service called with key fields
   (company name, domain, email, etc.)
       |
       v
3. Enrichment data returned
   (industry, revenue, employee count, etc.)
       |
       v
4. Enriched fields mapped to Salesforce fields
       |
       v
5. Record updated in Salesforce
       |
       v
6. Enrichment timestamp recorded for audit
```

### Enrichment Field Mapping (D&B Example)

| D&B Field | Salesforce Field | Notes |
|---|---|---|
| DUNS Number | `DunsNumber` (standard field) | 9-digit unique identifier |
| Business Name | `Name` | May differ from current value |
| Annual Revenue | `AnnualRevenue` | Use only if source is authoritative |
| Employee Count | `NumberOfEmployees` | Use only if source is authoritative |
| Industry SIC Code | `Sic` (standard field) | 4-digit Standard Industrial Classification |
| NAICS Code | `NaicsCode` (standard field) | 6-digit North American Industry Classification |

---

## Merge Operations

Salesforce supports merging duplicate records for Account, Contact, Lead, and Case.

### Account Merge

#### API Merge

```http
POST /services/data/v59.0/sobjects/Account/merge HTTP/1.1
Content-Type: application/json

{
  "masterRecord": {
    "Id": "001xx000003DGTIAA4",
    "Name": "Acme Corporation"
  },
  "recordsToMerge": [
    {"Id": "001xx000003DGTJAA4"},
    {"Id": "001xx000003DGTKAA4"}
  ]
}
```

#### What Happens During Account Merge

| Action | Detail |
|---|---|
| Master record retained | The master record ID is preserved |
| Loser records deleted | Merged records are moved to the recycle bin |
| Child records reparented | Contacts, Opportunities, Cases, etc. are moved to the master |
| Field values | Master record field values are kept by default; can specify overrides |
| Duplicate Record Set | Salesforce logs the merge in Duplicate Record Items |

#### Limits

- Maximum 3 records per merge operation (1 master + 2 losers).
- For more records, chain multiple merge calls.

### Contact Merge

```http
POST /services/data/v59.0/sobjects/Contact/merge HTTP/1.1
Content-Type: application/json

{
  "masterRecord": {
    "Id": "003xx000004WMEHAA4"
  },
  "recordsToMerge": [
    {"Id": "003xx000004WMEIAA4"}
  ]
}
```

**Note**: Contact merge requires all Contacts to belong to the same Account (or all be private Contacts).

### Lead Merge

```http
POST /services/data/v59.0/sobjects/Lead/merge HTTP/1.1
Content-Type: application/json

{
  "masterRecord": {
    "Id": "00Qxx000001ABCDEA4"
  },
  "recordsToMerge": [
    {"Id": "00Qxx000001ABCEEA4"}
  ]
}
```

### Merge Best Practices

| Practice | Description |
|---|---|
| Backup before merge | Export all records before merging (merge cannot be easily undone after recycle bin purge) |
| Choose the right master | Select the record with the most complete and accurate data |
| Review child records | Verify that reparented child records make sense |
| Update External IDs | Ensure the master record has the correct External ID(s) |
| Notify downstream systems | If external systems reference the loser IDs, update their references |
| Log merge history | Record which records were merged for audit purposes |

---

## Mass Update Strategies

### Bulk API 2.0 Update

For large-scale data cleansing or standardization, use Bulk API 2.0 with the `update` operation.

```csv
Id,Phone,BillingState,Industry
001xx000003DGTIAA4,+14155551234,CA,Technology
001xx000003DGTJAA4,+13125559876,IL,Manufacturing
```

### Data Loader Mass Update

1. Export the records to be updated (with IDs).
2. Apply transformations in a spreadsheet or script.
3. Import the updated CSV via Data Loader using the "Update" operation.

### Apex Batch for Internal Cleansing

For data cleansing that can be expressed as Apex logic:

```apex
global class PhoneNormalizationBatch implements Database.Batchable<sObject> {
    global Database.QueryLocator start(Database.BatchableContext bc) {
        return Database.getQueryLocator(
            'SELECT Id, Phone FROM Account WHERE Phone != null'
        );
    }

    global void execute(Database.BatchableContext bc, List<Account> scope) {
        for (Account acc : scope) {
            acc.Phone = normalizeToE164(acc.Phone);
        }
        update scope;
    }

    global void finish(Database.BatchableContext bc) {
        // Send notification
    }

    private String normalizeToE164(String phone) {
        String digits = phone.replaceAll('[^0-9]', '');
        if (digits.length() == 10) {
            return '+1' + digits;
        }
        return '+' + digits;
    }
}
```

---

## Data Quality Metrics and Monitoring

### Key Metrics

| Metric | Description | Target |
|---|---|---|
| Completeness | Percentage of required fields populated | > 95% |
| Uniqueness | Percentage of records without duplicates | > 98% |
| Accuracy | Percentage of records with valid/verified data | > 90% |
| Consistency | Percentage of records following standardization rules | > 95% |
| Timeliness | Percentage of records updated within expected timeframe | > 95% |

### Completeness Monitoring

Track the percentage of records with key fields populated:

```sql
-- Account completeness
SELECT
    COUNT(Id) AS total_accounts,
    COUNT(Phone) AS has_phone,
    COUNT(Industry) AS has_industry,
    COUNT(BillingCity) AS has_billing_city,
    COUNT(Website) AS has_website,
    COUNT(AnnualRevenue) AS has_revenue
FROM Account
WHERE IsDeleted = false
```

Calculate completeness score per object:

```
completeness = (populated_fields / total_required_fields) * 100
```

### Duplicate Monitoring

```sql
-- Find potential duplicate Accounts by name
SELECT Name, COUNT(Id) AS duplicate_count
FROM Account
GROUP BY Name
HAVING COUNT(Id) > 1
ORDER BY COUNT(Id) DESC
```

```sql
-- Find Contacts with duplicate emails
SELECT Email, COUNT(Id) AS duplicate_count
FROM Contact
WHERE Email != null
GROUP BY Email
HAVING COUNT(Id) > 1
ORDER BY COUNT(Id) DESC
```

### Standardization Monitoring

```sql
-- Accounts with non-standardized phone numbers (not E.164)
SELECT Id, Name, Phone
FROM Account
WHERE Phone != null
  AND (NOT Phone LIKE '+%')

-- Accounts with non-standardized state codes
SELECT Id, Name, BillingState
FROM Account
WHERE BillingState != null
  AND LEN(BillingState) > 2
  AND BillingCountry = 'US'
```

### Data Quality Dashboard

Build a Salesforce report or dashboard to track:

| Report | Description | Frequency |
|---|---|---|
| Field Completeness | Percentage of key fields populated per object | Weekly |
| Duplicate Records | Count of duplicate record sets | Weekly |
| Invalid Emails | Records with malformed or bounced emails | Daily |
| Non-Standard Phones | Records with non-E.164 phone numbers | Weekly |
| Missing External IDs | Records without External ID values | Daily |
| Stale Records | Records not modified in 90+ days | Monthly |
| Orphaned Records | Contacts without Accounts, etc. | Weekly |

### Automated Data Quality Checks

Implement automated checks as part of the integration pipeline:

```
Pre-load validation:
  1. Check required fields are populated
  2. Validate picklist values against allowed list
  3. Validate email format
  4. Normalize phone numbers to E.164
  5. Standardize addresses
  6. Check for duplicates (by External ID)

Post-load verification:
  1. Count records loaded vs expected
  2. Sample and verify field values
  3. Check for new duplicate record sets
  4. Verify relationships (lookup fields populated correctly)
```

---

## Related Resources

- [Object Schemas](../../objects/) (field constraints and validation rules)
- [Validation Files](../../objects/) (in each object's `validations/` directory)
- [Picklist Values](../../terminologies/picklist-values/)
- [Inbound Integration Guide](./inbound-integration.md)
- [Error Recovery Guide](./error-recovery.md)
- [CSV to Salesforce Migration Guide](../migration-guides/csv-to-salesforce.md)

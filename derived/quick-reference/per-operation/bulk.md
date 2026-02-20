# BULK Operation -- Quick Reference

## Overview

Bulk API 2.0 is designed for loading or querying large datasets (thousands to millions of records) asynchronously. It processes records in the background using CSV format.

---

## When to Use Bulk API

| Criteria | REST API | Bulk API 2.0 |
|----------|----------|--------------|
| Record count | < 2,000 records | > 2,000 records |
| Processing | Synchronous | Asynchronous |
| Data format | JSON | CSV |
| Best for | Real-time, individual records | Data loading, migration, bulk updates |

---

## Bulk Ingest Workflow

```
1. Create Job       POST   /jobs/ingest
2. Upload CSV       PUT    /jobs/ingest/{jobId}/batches
3. Close Job        PATCH  /jobs/ingest/{jobId}         (state: UploadComplete)
4. Monitor Status   GET    /jobs/ingest/{jobId}
5. Get Results      GET    /jobs/ingest/{jobId}/successfulResults
                    GET    /jobs/ingest/{jobId}/failedResults
                    GET    /jobs/ingest/{jobId}/unprocessedrecords
```

---

## Required Headers

| Header | Value | Endpoint |
|--------|-------|----------|
| `Authorization` | `Bearer {access_token}` | All requests |
| `Content-Type` | `application/json` | Create/Close job |
| `Content-Type` | `text/csv` | Upload CSV data |
| `Accept` | `text/csv` | Get results |

---

## Step 1: Create a Job

```
POST /services/data/vXX.0/jobs/ingest
```

### Supported Operations

| Operation | Description | CSV Requirements |
|-----------|-------------|-----------------|
| `insert` | Create new records | No Id column |
| `update` | Update existing records | Id column required |
| `upsert` | Insert or update by External ID | External ID column required |
| `delete` | Soft delete (Recycle Bin) | Id column only |
| `hardDelete` | Permanent delete | Id column only; requires special permission |

### Create Job Examples

**Insert:**

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "object": "Account",
    "operation": "insert",
    "contentType": "CSV",
    "lineEnding": "LF"
  }'
```

**Upsert:**

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "object": "Account",
    "operation": "upsert",
    "externalIdFieldName": "External_Id__c",
    "contentType": "CSV",
    "lineEnding": "LF"
  }'
```

**Update:**

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "object": "Contact",
    "operation": "update",
    "contentType": "CSV",
    "lineEnding": "LF"
  }'
```

**Delete:**

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "object": "Account",
    "operation": "delete",
    "contentType": "CSV",
    "lineEnding": "LF"
  }'
```

**Response (HTTP 200):**

```json
{
  "id": "750xx000000XXXXX",
  "operation": "insert",
  "object": "Account",
  "state": "Open",
  "contentType": "CSV",
  "lineEnding": "LF"
}
```

---

## Step 2: Upload CSV Data

```
PUT /services/data/vXX.0/jobs/ingest/{jobId}/batches
```

```bash
curl -X PUT https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/750xx000000XXXXX/batches \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: text/csv" \
  --data-binary @data.csv
```

### CSV Examples per Object

**Account Insert:**

```csv
Name,Industry,Phone,Website,BillingCity,BillingState
Acme Corp,Technology,(555) 111-1111,https://acme.com,San Francisco,CA
Beta Inc,Finance,(555) 222-2222,https://beta.com,New York,NY
Gamma LLC,Healthcare,(555) 333-3333,https://gamma.com,Chicago,IL
```

**Contact Insert:**

```csv
FirstName,LastName,Email,AccountId,Title,Phone
John,Doe,john@acme.com,001xx000003AAAA,VP of Sales,(555) 111-0001
Jane,Smith,jane@beta.com,001xx000003BBBB,CTO,(555) 222-0001
```

**Opportunity Insert:**

```csv
Name,AccountId,StageName,CloseDate,Amount,Type
"Acme - Enterprise",001xx000003AAAA,Prospecting,2026-06-30,150000.00,New Customer
"Beta - Renewal",001xx000003BBBB,Negotiation/Review,2026-04-15,75000.00,Existing Customer - Renewal
```

**Update (requires Id column):**

```csv
Id,Phone,Industry
001xx000003AAAA,(555) 999-0001,Software
001xx000003BBBB,(555) 999-0002,Consulting
```

**Delete (Id column only):**

```csv
Id
001xx000003AAAA
001xx000003BBBB
```

### CSV Format Rules

- Header row required with API field names
- UTF-8 encoding
- Values with commas, quotes, or newlines must be double-quoted
- Dates: `YYYY-MM-DD`; DateTimes: `YYYY-MM-DDThh:mm:ss.sssZ`
- Booleans: `true` / `false`
- Null values: leave field empty
- Maximum file size: 150 MB per upload

---

## Step 3: Close the Job

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/750xx000000XXXXX \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"state": "UploadComplete"}'
```

To abort instead:

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/750xx000000XXXXX \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"state": "Aborted"}'
```

### Job States

| State | Description |
|-------|-------------|
| `Open` | Accepting data uploads |
| `UploadComplete` | Queued for processing |
| `InProgress` | Being processed |
| `JobComplete` | Finished (check results for errors) |
| `Aborted` | Cancelled by user |
| `Failed` | System error |

---

## Step 4: Monitor Status

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/750xx000000XXXXX \
  -H "Authorization: Bearer $TOKEN"
```

**Response:**

```json
{
  "id": "750xx000000XXXXX",
  "state": "JobComplete",
  "numberRecordsProcessed": 100,
  "numberRecordsFailed": 2,
  "totalProcessingTime": 1250
}
```

### Polling Script

```bash
JOB_ID="750xx000000XXXXX"
STATE="InProgress"

while [ "$STATE" != "JobComplete" ] && [ "$STATE" != "Failed" ] && [ "$STATE" != "Aborted" ]; do
  sleep 10
  RESPONSE=$(curl -s "https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/$JOB_ID" \
    -H "Authorization: Bearer $TOKEN")
  STATE=$(echo $RESPONSE | jq -r '.state')
  echo "State: $STATE"
done
```

---

## Step 5: Get Results

### Successful Results

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/750xx000000XXXXX/successfulResults/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/csv"
```

```csv
"sf__Id","sf__Created","Name","Industry"
"001xx000003AAAA","true","Acme Corp","Technology"
"001xx000003BBBB","true","Beta Inc","Finance"
```

### Failed Results

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/750xx000000XXXXX/failedResults/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/csv"
```

```csv
"sf__Id","sf__Error","Name","Industry"
"","REQUIRED_FIELD_MISSING:Required fields are missing: [Name]:--","","Healthcare"
```

### Unprocessed Records

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/750xx000000XXXXX/unprocessedrecords/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/csv"
```

---

## Bulk Query

### Create a Bulk Query Job

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/query \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "operation": "query",
    "query": "SELECT Id, Name, Industry, Phone FROM Account WHERE Industry = '\''Technology'\''",
    "contentType": "CSV",
    "columnDelimiter": "COMMA",
    "lineEnding": "LF"
  }'
```

### Get Query Results

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/query/750xx000000YYYYY/results \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/csv"
```

For large results, use locator-based pagination:

```bash
# Check Sforce-Locator header; if not "null", fetch next batch
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/query/750xx000000YYYYY/results?locator=LOCATOR_VALUE&maxRecords=50000" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/csv"
```

---

## Error Handling Tips

| Error | Cause | Solution |
|-------|-------|----------|
| `REQUIRED_FIELD_MISSING` | Required field blank or missing from CSV | Add the column with valid values |
| `INVALID_FIELD` | Column header does not match API name | Verify field names via describe |
| `MALFORMED_ID` | Invalid Salesforce ID | Check ID format (15 or 18 characters) |
| `DUPLICATE_VALUE` | Duplicate on unique/External ID | Remove duplicates from CSV |
| `INVALID_CROSS_REFERENCE_KEY` | Referenced record does not exist | Verify parent record IDs |
| `FIELD_CUSTOM_VALIDATION_EXCEPTION` | Validation rule failure | Fix data to pass validation |
| `UNABLE_TO_LOCK_ROW` | Record lock contention | Retry; reduce parallelism |

### Retry Strategy for Failed Records

```
1. Download failedResults CSV
2. Review sf__Error column for each row
3. Fix data issues
4. Remove sf__Id and sf__Error columns
5. Create a new job and upload corrected CSV
6. Repeat until all records succeed
```

---

## Limits

| Limit | Value |
|-------|-------|
| Max CSV file size per upload | 150 MB |
| Max records per job | 150,000,000 |
| Max concurrent bulk jobs | 12,500 |
| Max concurrent bulk query jobs | 5 |
| Job data retention | 7 days |
| Bulk query timeout | 2 minutes per batch |

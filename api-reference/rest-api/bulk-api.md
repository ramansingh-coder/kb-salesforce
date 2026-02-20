# Salesforce Bulk API 2.0

## Overview

Bulk API 2.0 is designed for loading or querying large datasets efficiently. It processes records asynchronously in the background, making it ideal for operations involving thousands to millions of records.

---

## When to Use Bulk API vs REST API

| Criteria | REST API | Bulk API 2.0 |
|----------|----------|--------------|
| Record count | < 2,000 records | > 2,000 records |
| Processing | Synchronous | Asynchronous |
| Format | JSON/XML | CSV |
| Speed (small sets) | Faster | Slower (job overhead) |
| Speed (large sets) | Slower (many API calls) | Faster (batch processing) |
| API calls consumed | 1 per record/batch | 1 per job operation |
| Best for | Real-time operations | Data loading, migration, bulk updates |
| Composite support | Yes | No |
| Record limit | 200 per call (collections) | 150 million per job |

**Use Bulk API when**:
- Loading more than 2,000 records
- Performing data migrations
- Running nightly data syncs
- Exporting large datasets
- Minimizing API call consumption

**Use REST API when**:
- Operating on individual records in real time
- Needing immediate response
- Performing fewer than 2,000 record operations
- Requiring composite/transactional operations

---

## Base URL

```
https://{instance}.my.salesforce.com/services/data/vXX.0/jobs/ingest
https://{instance}.my.salesforce.com/services/data/vXX.0/jobs/query
```

---

## Bulk Ingest Workflow

The complete lifecycle of a Bulk API 2.0 ingest job:

```
1. Create Job         POST   /jobs/ingest
2. Upload Data        PUT    /jobs/ingest/{jobId}/batches
3. Close Job          PATCH  /jobs/ingest/{jobId}  (state: UploadComplete)
4. Monitor Status     GET    /jobs/ingest/{jobId}
5. Get Results        GET    /jobs/ingest/{jobId}/successfulResults
                      GET    /jobs/ingest/{jobId}/failedResults
                      GET    /jobs/ingest/{jobId}/unprocessedrecords
```

---

## Step 1: Create a Bulk Ingest Job

### Endpoint

```
POST /services/data/vXX.0/jobs/ingest
```

### Request Body

```json
{
  "object": "Account",
  "operation": "insert",
  "contentType": "CSV",
  "lineEnding": "LF",
  "columnDelimiter": "COMMA"
}
```

### Job Operations

| Operation | Description |
|-----------|-------------|
| `insert` | Create new records |
| `update` | Update existing records (requires Id column) |
| `upsert` | Insert or update by external ID |
| `delete` | Soft delete records (requires Id column) |
| `hardDelete` | Permanently delete records (requires Id column, needs "Bulk API Hard Delete" permission) |

### Create Job - Insert Example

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

### Create Job - Upsert Example

For upsert, specify the external ID field:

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

### Create Job - Update Example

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

### Create Job - Delete Example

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

### Response (HTTP 200)

```json
{
  "id": "7505g00000XXXXXXAAA",
  "operation": "insert",
  "object": "Account",
  "createdById": "0055g00000YYYYY",
  "createdDate": "2026-02-15T10:00:00.000+0000",
  "systemModstamp": "2026-02-15T10:00:00.000+0000",
  "state": "Open",
  "concurrencyMode": "Parallel",
  "contentType": "CSV",
  "apiVersion": 62.0,
  "lineEnding": "LF",
  "columnDelimiter": "COMMA"
}
```

---

## Step 2: Upload CSV Data

### Endpoint

```
PUT /services/data/vXX.0/jobs/ingest/{jobId}/batches
```

### CSV Format Requirements

- First row must be column headers (API field names)
- Use API field names, not labels (e.g., `Name` not `Account Name`)
- UTF-8 encoding
- Values containing commas, quotes, or newlines must be enclosed in double quotes
- Double quotes within values must be escaped with another double quote (`""`)
- Maximum file size: 150 MB per batch
- Maximum 150 million records per job
- Dates in `YYYY-MM-DD` format
- DateTimes in `YYYY-MM-DDTHH:MM:SS.000Z` format
- Boolean values: `true` or `false`
- Null values: empty string (leave field blank)

### Upload Data - Insert

```bash
curl -X PUT https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/7505g00000XXXXXXAAA/batches \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: text/csv" \
  --data-binary @accounts.csv
```

#### accounts.csv (Insert)

```csv
Name,Industry,Phone,Website,BillingCity,BillingState
Acme Corp,Technology,(555) 111-1111,https://acme.com,San Francisco,CA
Beta Inc,Finance,(555) 222-2222,https://beta.com,New York,NY
Gamma LLC,Healthcare,(555) 333-3333,https://gamma.com,Chicago,IL
"Delta & Sons, Ltd",Manufacturing,(555) 444-4444,https://delta.com,Houston,TX
```

### Upload Data - Update

For updates, include the `Id` column:

```csv
Id,Phone,Industry,Rating
0015g00000AAAAAAA,(555) 999-0001,Software,Hot
0015g00000BBBBBBB,(555) 999-0002,Consulting,Warm
0015g00000CCCCCCC,(555) 999-0003,Healthcare,Cold
```

### Upload Data - Upsert

For upsert, include the external ID column:

```csv
External_Id__c,Name,Industry,Phone
EXT-001,Acme Corp,Technology,(555) 111-1111
EXT-002,Beta Inc,Finance,(555) 222-2222
EXT-003,Gamma LLC,Healthcare,(555) 333-3333
```

### Upload Data - Delete

For delete, only the `Id` column is required:

```csv
Id
0015g00000AAAAAAA
0015g00000BBBBBBB
0015g00000CCCCCCC
```

### Column Mapping

- CSV column headers must match API field names exactly (case-insensitive).
- For relationship fields, use the relationship name with dot notation:
  - `Account.External_Id__c` to set a Contact's Account via external ID
- Columns in the CSV that do not match a field on the object are ignored.
- Fields not included in the CSV retain their existing values (for update/upsert).

### Multiple Batch Uploads

You can upload data in multiple PUT requests for the same job before closing it. Each PUT appends data to the job.

```bash
# Upload first batch
curl -X PUT .../jobs/ingest/$JOB_ID/batches \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: text/csv" \
  --data-binary @batch1.csv

# Upload second batch
curl -X PUT .../jobs/ingest/$JOB_ID/batches \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: text/csv" \
  --data-binary @batch2.csv
```

---

## Step 3: Close or Abort the Job

### Close the Job (Start Processing)

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/7505g00000XXXXXXAAA \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"state": "UploadComplete"}'
```

### Abort the Job

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/7505g00000XXXXXXAAA \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"state": "Aborted"}'
```

### Job States

| State | Description |
|-------|-------------|
| `Open` | Job created, accepting data uploads |
| `UploadComplete` | Data uploaded, job queued for processing |
| `InProgress` | Job is being processed |
| `JobComplete` | Processing finished (check results for errors) |
| `Aborted` | Job was aborted by user |
| `Failed` | Job failed (system error) |

---

## Step 4: Monitor Job Status

### Endpoint

```
GET /services/data/vXX.0/jobs/ingest/{jobId}
```

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/7505g00000XXXXXXAAA \
  -H "Authorization: Bearer $TOKEN"
```

### Response

```json
{
  "id": "7505g00000XXXXXXAAA",
  "operation": "insert",
  "object": "Account",
  "state": "JobComplete",
  "numberRecordsProcessed": 4,
  "numberRecordsFailed": 1,
  "totalProcessingTime": 1250,
  "apiActiveProcessingTime": 800,
  "apexProcessingTime": 450,
  "retries": 0,
  "createdDate": "2026-02-15T10:00:00.000+0000",
  "systemModstamp": "2026-02-15T10:00:30.000+0000"
}
```

### Polling Strategy

Poll the job status periodically until `state` is `JobComplete`, `Aborted`, or `Failed`:

```bash
#!/bin/bash
JOB_ID="7505g00000XXXXXXAAA"
STATE="InProgress"

while [ "$STATE" != "JobComplete" ] && [ "$STATE" != "Failed" ] && [ "$STATE" != "Aborted" ]; do
  sleep 10
  RESPONSE=$(curl -s https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/$JOB_ID \
    -H "Authorization: Bearer $TOKEN")
  STATE=$(echo $RESPONSE | jq -r '.state')
  echo "Job state: $STATE"
done

echo "Job finished with state: $STATE"
```

---

## Step 5: Get Results

### Successful Results

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/7505g00000XXXXXXAAA/successfulResults/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/csv"
```

Response (CSV):

```csv
"sf__Id","sf__Created","Name","Industry","Phone"
"0015g00000AAAAAAA","true","Acme Corp","Technology","(555) 111-1111"
"0015g00000BBBBBBB","true","Beta Inc","Finance","(555) 222-2222"
"0015g00000CCCCCCC","true","Gamma LLC","Healthcare","(555) 333-3333"
```

- `sf__Id`: The Salesforce ID of the created/updated record
- `sf__Created`: `true` if created, `false` if updated (for upsert)

### Failed Results

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/7505g00000XXXXXXAAA/failedResults/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/csv"
```

Response (CSV):

```csv
"sf__Id","sf__Error","Name","Industry","Phone"
"","REQUIRED_FIELD_MISSING:Required fields are missing: [Name]:Name --","","Manufacturing","(555) 444-4444"
```

- `sf__Id`: Empty for inserts that failed, contains ID for updates that failed
- `sf__Error`: Error code and message

### Unprocessed Records

Records that were not processed (e.g., job was aborted):

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest/7505g00000XXXXXXAAA/unprocessedrecords/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/csv"
```

---

## Bulk Query

Bulk Query allows you to retrieve large datasets using SOQL asynchronously.

### Create a Bulk Query Job

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/query \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "operation": "query",
    "query": "SELECT Id, Name, Industry, Phone, BillingCity FROM Account WHERE Industry = '\''Technology'\''",
    "contentType": "CSV",
    "columnDelimiter": "COMMA",
    "lineEnding": "LF"
  }'
```

For `queryAll` (includes deleted and archived records):

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/query \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "operation": "queryAll",
    "query": "SELECT Id, Name, IsDeleted FROM Account",
    "contentType": "CSV"
  }'
```

### Response

```json
{
  "id": "7505g00000YYYYYYYYYY",
  "operation": "query",
  "object": "Account",
  "state": "UploadComplete",
  "query": "SELECT Id, Name, Industry, Phone, BillingCity FROM Account WHERE Industry = 'Technology'"
}
```

### Monitor Query Job

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/query/7505g00000YYYYYYYYYY \
  -H "Authorization: Bearer $TOKEN"
```

### Get Query Results

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/query/7505g00000YYYYYYYYYY/results \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/csv"
```

For large result sets, use locator-based pagination:

```bash
# First request
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/query/7505g00000YYYYYYYYYY/results?maxRecords=50000" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/csv"

# Check Sforce-Locator header in response
# If not "null", use it to get next batch
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/query/7505g00000YYYYYYYYYY/results?locator=LOCATOR_VALUE&maxRecords=50000" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/csv"
```

---

## List All Jobs

### List Ingest Jobs

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest?isPkChunkingEnabled=false&jobType=V2Ingest" \
  -H "Authorization: Bearer $TOKEN"
```

### List Query Jobs

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/query \
  -H "Authorization: Bearer $TOKEN"
```

---

## Error Handling

### Common Bulk API Errors

| Error | Cause | Solution |
|-------|-------|----------|
| `REQUIRED_FIELD_MISSING` | Required field not in CSV | Add missing column with values |
| `INVALID_FIELD` | Column header does not match API name | Verify field API names |
| `MALFORMED_ID` | Invalid Salesforce ID format | Check ID formatting (15 or 18 chars) |
| `DUPLICATE_VALUE` | Duplicate on unique/external ID | Remove duplicates from CSV |
| `INVALID_CROSS_REFERENCE_KEY` | Referenced record does not exist | Verify parent record IDs |
| `FIELD_CUSTOM_VALIDATION_EXCEPTION` | Validation rule failure | Fix data to pass validation |
| `UNABLE_TO_LOCK_ROW` | Record lock contention | Retry, or reduce parallelism |
| `ENTITY_IS_DELETED` | Record was deleted | Remove from update/delete CSV |

### Handling Partial Failures

Bulk API processes records independently. Some records may succeed while others fail. Always check:

1. `numberRecordsFailed` in the job status
2. `failedResults` endpoint for error details
3. `unprocessedrecords` endpoint for records not attempted

### Retry Strategy

```bash
# 1. Get failed results
curl .../jobs/ingest/$JOB_ID/failedResults/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/csv" > failed.csv

# 2. Fix the data issues in failed.csv
# 3. Remove sf__Id and sf__Error columns
# 4. Create a new job and upload corrected data
```

---

## Limits

| Limit | Value |
|-------|-------|
| Maximum record size | 10 MB |
| Maximum CSV file size per upload | 150 MB |
| Maximum records per job | 150,000,000 |
| Maximum number of batches per job | 10,000 |
| Maximum concurrent bulk jobs (query + ingest) | 12,500 (org limit) |
| Maximum number of bulk query jobs running concurrently | 5 |
| Maximum records returned per bulk query results request | Governed by locator |
| Bulk query timeout | 2 minutes per batch of records |
| Job data retention | 7 days after job completes |

---

## Complete Workflow Example

### Bulk Insert Accounts

```bash
#!/bin/bash
TOKEN="your_access_token"
INSTANCE="yourinstance.my.salesforce.com"
API_VERSION="v62.0"

# Step 1: Create the job
echo "Creating bulk insert job..."
JOB_RESPONSE=$(curl -s -X POST "https://$INSTANCE/services/data/$API_VERSION/jobs/ingest" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "object": "Account",
    "operation": "insert",
    "contentType": "CSV",
    "lineEnding": "LF"
  }')

JOB_ID=$(echo $JOB_RESPONSE | jq -r '.id')
echo "Job ID: $JOB_ID"

# Step 2: Upload CSV data
echo "Uploading data..."
curl -s -X PUT "https://$INSTANCE/services/data/$API_VERSION/jobs/ingest/$JOB_ID/batches" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: text/csv" \
  --data-binary @accounts.csv

# Step 3: Close the job
echo "Closing job..."
curl -s -X PATCH "https://$INSTANCE/services/data/$API_VERSION/jobs/ingest/$JOB_ID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"state": "UploadComplete"}'

# Step 4: Poll for completion
echo "Waiting for job to complete..."
STATE="UploadComplete"
while [ "$STATE" != "JobComplete" ] && [ "$STATE" != "Failed" ] && [ "$STATE" != "Aborted" ]; do
  sleep 10
  STATUS=$(curl -s "https://$INSTANCE/services/data/$API_VERSION/jobs/ingest/$JOB_ID" \
    -H "Authorization: Bearer $TOKEN")
  STATE=$(echo $STATUS | jq -r '.state')
  PROCESSED=$(echo $STATUS | jq -r '.numberRecordsProcessed')
  FAILED=$(echo $STATUS | jq -r '.numberRecordsFailed')
  echo "State: $STATE | Processed: $PROCESSED | Failed: $FAILED"
done

# Step 5: Get results
echo "Downloading successful results..."
curl -s "https://$INSTANCE/services/data/$API_VERSION/jobs/ingest/$JOB_ID/successfulResults/" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/csv" > success.csv

echo "Downloading failed results..."
curl -s "https://$INSTANCE/services/data/$API_VERSION/jobs/ingest/$JOB_ID/failedResults/" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/csv" > failed.csv

echo "Results saved to success.csv and failed.csv"
```

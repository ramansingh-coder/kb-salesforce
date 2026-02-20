# Salesforce API Quick Reference -- Cheat Sheet

> REST API endpoints, authentication, and curl examples for every common operation.

---

## Base URL

```
https://{instance}.salesforce.com/services/data/v59.0/
```

Replace `{instance}` with your Salesforce instance (e.g., `na1`, `eu5`, or your My Domain like `mycompany.my`).

---

## Authentication

### OAuth 2.0 Username-Password Flow

```
POST /services/oauth2/token
```

```bash
curl -X POST https://login.salesforce.com/services/oauth2/token \
  -d "grant_type=password" \
  -d "client_id=YOUR_CONSUMER_KEY" \
  -d "client_secret=YOUR_CONSUMER_SECRET" \
  -d "username=YOUR_USERNAME" \
  -d "password=YOUR_PASSWORD_PLUS_SECURITY_TOKEN"
```

**Response:**
```json
{
  "access_token": "00D...!AQ...",
  "instance_url": "https://yourInstance.salesforce.com",
  "id": "https://login.salesforce.com/id/00Dxx.../005xx...",
  "token_type": "Bearer",
  "issued_at": "1234567890",
  "signature": "..."
}
```

### OAuth 2.0 Web Server Flow (Authorization Code)

```
GET https://login.salesforce.com/services/oauth2/authorize
  ?response_type=code
  &client_id=YOUR_CONSUMER_KEY
  &redirect_uri=YOUR_CALLBACK_URL

POST /services/oauth2/token
  grant_type=authorization_code
  &code=AUTHORIZATION_CODE
  &client_id=YOUR_CONSUMER_KEY
  &client_secret=YOUR_CONSUMER_SECRET
  &redirect_uri=YOUR_CALLBACK_URL
```

### Common Auth Header

```
Authorization: Bearer {access_token}
Content-Type: application/json
```

---

## Describe (Metadata)

### Describe an Object

```
GET /services/data/v59.0/sobjects/{Object}/describe
```

```bash
curl https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Account/describe \
  -H "Authorization: Bearer {access_token}"
```

### List All Objects

```
GET /services/data/v59.0/sobjects/
```

```bash
curl https://yourInstance.salesforce.com/services/data/v59.0/sobjects/ \
  -H "Authorization: Bearer {access_token}"
```

---

## SOQL Query

```
GET /services/data/v59.0/query/?q=SELECT+Id,Name+FROM+Account
```

```bash
curl "https://yourInstance.salesforce.com/services/data/v59.0/query/?q=SELECT+Id,Name+FROM+Account+LIMIT+10" \
  -H "Authorization: Bearer {access_token}"
```

**Response:**
```json
{
  "totalSize": 10,
  "done": true,
  "records": [
    {
      "attributes": { "type": "Account", "url": "/services/data/v59.0/sobjects/Account/001..." },
      "Id": "001...",
      "Name": "Acme Corp"
    }
  ]
}
```

### Query More (Pagination)

```
GET /services/data/v59.0/query/{nextRecordsUrl}
```

If `done` is `false`, use the `nextRecordsUrl` to retrieve additional records.

---

## CRUD Operations

### Create (INSERT)

```
POST /services/data/v59.0/sobjects/{Object}/
```

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Account/ \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "New Account",
    "Industry": "Technology",
    "BillingCity": "San Francisco"
  }'
```

**Response (201 Created):**
```json
{
  "id": "001xx000003ABCDEF",
  "success": true,
  "errors": []
}
```

### Read (GET)

```
GET /services/data/v59.0/sobjects/{Object}/{Id}
```

```bash
curl https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Account/001xx000003ABCDEF \
  -H "Authorization: Bearer {access_token}"
```

#### Read Specific Fields

```bash
curl "https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Account/001xx000003ABCDEF?fields=Id,Name,Industry" \
  -H "Authorization: Bearer {access_token}"
```

### Update (PATCH)

```
PATCH /services/data/v59.0/sobjects/{Object}/{Id}
```

```bash
curl -X PATCH https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Account/001xx000003ABCDEF \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Industry": "Finance",
    "BillingCity": "New York"
  }'
```

**Response:** `204 No Content` (success, no body)

### Delete

```
DELETE /services/data/v59.0/sobjects/{Object}/{Id}
```

```bash
curl -X DELETE https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Account/001xx000003ABCDEF \
  -H "Authorization: Bearer {access_token}"
```

**Response:** `204 No Content` (success, no body)

### Upsert (Insert or Update by External ID)

```
PATCH /services/data/v59.0/sobjects/{Object}/{ExtIdField}/{ExtIdValue}
```

```bash
curl -X PATCH https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Account/External_Id__c/EXT-001 \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Upserted Account",
    "Industry": "Technology"
  }'
```

**Response:**
- `201 Created` if inserted (returns `id`)
- `204 No Content` if updated

---

## Bulk API 2.0

### Create an Ingest Job

```
POST /services/data/v59.0/jobs/ingest
```

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/jobs/ingest \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: application/json" \
  -d '{
    "object": "Account",
    "operation": "insert",
    "contentType": "CSV",
    "lineEnding": "LF"
  }'
```

### Upload CSV Data

```
PUT /services/data/v59.0/jobs/ingest/{jobId}/batches
```

```bash
curl -X PUT https://yourInstance.salesforce.com/services/data/v59.0/jobs/ingest/{jobId}/batches \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: text/csv" \
  --data-binary @accounts.csv
```

### Close/Abort a Job

```bash
# Close (start processing)
curl -X PATCH https://yourInstance.salesforce.com/services/data/v59.0/jobs/ingest/{jobId} \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: application/json" \
  -d '{"state": "UploadComplete"}'

# Abort
curl -X PATCH https://yourInstance.salesforce.com/services/data/v59.0/jobs/ingest/{jobId} \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: application/json" \
  -d '{"state": "Aborted"}'
```

### Check Job Status

```
GET /services/data/v59.0/jobs/ingest/{jobId}
```

### Get Results

```bash
# Successful records
GET /services/data/v59.0/jobs/ingest/{jobId}/successfulResults

# Failed records
GET /services/data/v59.0/jobs/ingest/{jobId}/failedResults

# Unprocessed records
GET /services/data/v59.0/jobs/ingest/{jobId}/unprocessedrecords
```

### Bulk Query Job

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/jobs/query \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: application/json" \
  -d '{
    "operation": "query",
    "query": "SELECT Id, Name FROM Account"
  }'
```

---

## Composite Resources

### Composite (Sequential Subrequests)

```
POST /services/data/v59.0/composite
```

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/composite \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: application/json" \
  -d '{
    "allOrNone": true,
    "compositeRequest": [
      {
        "method": "POST",
        "url": "/services/data/v59.0/sobjects/Account",
        "referenceId": "newAccount",
        "body": { "Name": "Composite Account" }
      },
      {
        "method": "POST",
        "url": "/services/data/v59.0/sobjects/Contact",
        "referenceId": "newContact",
        "body": {
          "LastName": "Smith",
          "AccountId": "@{newAccount.id}"
        }
      }
    ]
  }'
```

### Composite Batch (Independent Subrequests)

```
POST /services/data/v59.0/composite/batch
```

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/composite/batch \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: application/json" \
  -d '{
    "batchRequests": [
      {
        "method": "GET",
        "url": "v59.0/sobjects/Account/001xx000003ABCDEF"
      },
      {
        "method": "GET",
        "url": "v59.0/sobjects/Contact/003xx000004GHIJKL"
      }
    ]
  }'
```

### SObject Tree (Create Parent + Children)

```
POST /services/data/v59.0/composite/tree/{Object}
```

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/composite/tree/Account \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: application/json" \
  -d '{
    "records": [
      {
        "attributes": {"type": "Account", "referenceId": "acc1"},
        "Name": "Tree Account",
        "Contacts": {
          "records": [
            {
              "attributes": {"type": "Contact", "referenceId": "con1"},
              "LastName": "Tree Contact"
            }
          ]
        }
      }
    ]
  }'
```

### SObject Collections (Batch CRUD)

```
POST /services/data/v59.0/composite/sobjects
```

```bash
# Create multiple records
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/composite/sobjects \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: application/json" \
  -d '{
    "allOrNone": false,
    "records": [
      {
        "attributes": {"type": "Account"},
        "Name": "Account One"
      },
      {
        "attributes": {"type": "Account"},
        "Name": "Account Two"
      }
    ]
  }'

# Update multiple records
curl -X PATCH https://yourInstance.salesforce.com/services/data/v59.0/composite/sobjects \
  -H "Authorization: Bearer {access_token}" \
  -H "Content-Type: application/json" \
  -d '{
    "allOrNone": false,
    "records": [
      {
        "attributes": {"type": "Account"},
        "id": "001xx000003ABCDEF",
        "Name": "Updated Account One"
      }
    ]
  }'

# Delete multiple records
curl -X DELETE "https://yourInstance.salesforce.com/services/data/v59.0/composite/sobjects?ids=001xx1,001xx2&allOrNone=false" \
  -H "Authorization: Bearer {access_token}"

# Read multiple records
curl "https://yourInstance.salesforce.com/services/data/v59.0/composite/sobjects/Account?ids=001xx1,001xx2&fields=Id,Name" \
  -H "Authorization: Bearer {access_token}"
```

---

## Limits

```
GET /services/data/v59.0/limits
```

```bash
curl https://yourInstance.salesforce.com/services/data/v59.0/limits \
  -H "Authorization: Bearer {access_token}"
```

**Response (excerpt):**
```json
{
  "DailyApiRequests": { "Max": 100000, "Remaining": 99500 },
  "DailyBulkApiRequests": { "Max": 10000, "Remaining": 9990 },
  "ConcurrentAsyncGetReportInstances": { "Max": 200, "Remaining": 200 }
}
```

---

## Common HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK (query results, describe, etc.) |
| 201 | Created (successful insert) |
| 204 | No Content (successful update/delete) |
| 300 | Multiple records found (external ID not unique) |
| 400 | Bad Request (malformed JSON, missing required field) |
| 401 | Unauthorized (invalid/expired token) |
| 403 | Forbidden (insufficient permissions) |
| 404 | Not Found (invalid ID or endpoint) |
| 405 | Method Not Allowed |
| 415 | Unsupported Media Type (missing Content-Type header) |
| 500 | Internal Server Error |

---

## Common Error Response Format

```json
[
  {
    "message": "Session expired or invalid",
    "errorCode": "INVALID_SESSION_ID"
  }
]
```

---

## Quick Tips

- Always URL-encode SOQL queries in GET requests.
- Use `?fields=Field1,Field2` on GET to retrieve specific fields only.
- Prefer SObject Collections over individual calls for batch operations (up to 200 records).
- Use Composite resources to chain dependent operations in a single API call.
- Use Bulk API 2.0 for operations involving more than a few thousand records.
- Set `Sforce-Query-Options: batchSize=200` header to control query batch sizes (200-2000).
- Use `If-Modified-Since` header to avoid re-fetching unchanged records.
- For sandbox, use `https://test.salesforce.com` instead of `https://login.salesforce.com` for auth.

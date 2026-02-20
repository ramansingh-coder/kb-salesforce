# Error Handling and Recovery Patterns

This guide covers error classification, retry strategies, idempotency, dead letter queues, and monitoring patterns for Salesforce integrations.

---

## Transient vs Permanent Errors

Understanding whether an error is transient or permanent is critical for deciding whether to retry.

### Transient Errors

Transient errors are temporary and may succeed on retry without any changes to the request.

| Error Type | Examples | Action |
|---|---|---|
| Rate limiting | HTTP 429, `REQUEST_LIMIT_EXCEEDED` | Retry after delay (respect `Retry-After` header) |
| Service unavailability | HTTP 503 | Retry with exponential backoff |
| Server error | HTTP 500 (intermittent) | Retry with exponential backoff |
| Record locking | `UNABLE_TO_LOCK_ROW` | Retry after short delay |
| Session expiration | HTTP 401, `INVALID_SESSION_ID` | Refresh token and retry |
| Network timeout | Connection timeout, read timeout | Retry with backoff |
| Concurrent request limit | HTTP 503, `ConcurrentPerOrgLongTxn` | Retry after delay |

### Permanent Errors

Permanent errors will not succeed on retry unless the request or data is corrected.

| Error Type | Examples | Action |
|---|---|---|
| Validation failure | `FIELD_CUSTOM_VALIDATION_EXCEPTION` | Fix data and resubmit |
| Required field missing | `REQUIRED_FIELD_MISSING` | Add required field and resubmit |
| Invalid field value | `INVALID_FIELD`, `INVALID_TYPE` | Correct field value |
| Duplicate detected | `DUPLICATES_DETECTED` | Resolve duplicate or use upsert |
| Permission denied | HTTP 403, `INSUFFICIENT_ACCESS` | Check user permissions |
| Invalid reference | `MALFORMED_ID`, `INVALID_CROSS_REFERENCE_KEY` | Fix the lookup reference |
| Storage limit | `STORAGE_LIMIT_EXCEEDED` | Free up storage or upgrade |
| Field not writable | `INVALID_FIELD_FOR_INSERT_UPDATE` | Remove read-only field |

---

## HTTP Error Codes and Meaning

### Standard HTTP Errors

| Code | Status | Description | Retryable |
|---|---|---|---|
| 200 | OK | Success (update, upsert of existing) | N/A |
| 201 | Created | Success (insert, upsert of new) | N/A |
| 204 | No Content | Success (delete) | N/A |
| 300 | Multiple Choices | Multiple records match External ID | No |
| 400 | Bad Request | Malformed request or validation error | No |
| 401 | Unauthorized | Invalid or expired session/token | Yes (refresh token) |
| 403 | Forbidden | Insufficient permissions | No |
| 404 | Not Found | Resource does not exist | No |
| 405 | Method Not Allowed | Wrong HTTP method | No |
| 409 | Conflict | Record lock contention | Yes |
| 414 | URI Too Long | SOQL query too long for GET | No (use POST) |
| 415 | Unsupported Media Type | Wrong Content-Type header | No |
| 429 | Too Many Requests | Rate limit exceeded | Yes (after delay) |
| 500 | Internal Server Error | Salesforce server error | Yes (with backoff) |
| 502 | Bad Gateway | Proxy/gateway error | Yes (with backoff) |
| 503 | Service Unavailable | Salesforce maintenance or overload | Yes (with backoff) |

---

## Salesforce-Specific Error Codes

Salesforce returns structured error responses with error codes in the JSON body.

### Error Response Format

```json
[
  {
    "message": "Required fields are missing: [LastName]",
    "errorCode": "REQUIRED_FIELD_MISSING",
    "fields": ["LastName"]
  }
]
```

### Common Error Codes

| Error Code | Description | Retryable | Resolution |
|---|---|---|---|
| `ALL_OR_NONE_OPERATION_ROLLED_BACK` | Composite allOrNone rollback | Depends | Fix the failing sub-request |
| `CANNOT_INSERT_UPDATE_ACTIVATE_ENTITY` | Trigger exception | Depends | Fix trigger logic or data |
| `DUPLICATE_VALUE` | Unique field violation | No | Use upsert or resolve duplicate |
| `DUPLICATES_DETECTED` | Duplicate rule match | No | Review duplicate rules |
| `ENTITY_IS_DELETED` | Record is in recycle bin | No | Undelete record first |
| `FIELD_CUSTOM_VALIDATION_EXCEPTION` | Validation rule failure | No | Fix data to pass validation |
| `FIELD_FILTER_VALIDATION_EXCEPTION` | Lookup filter violation | No | Fix lookup reference |
| `INACTIVE_OWNER_OR_USER` | Owner/user is inactive | No | Assign active owner |
| `INSUFFICIENT_ACCESS_ON_CROSS_REFERENCE_ENTITY` | No access to related record | No | Check sharing rules |
| `INVALID_CROSS_REFERENCE_KEY` | Invalid lookup ID | No | Fix reference ID |
| `INVALID_FIELD_FOR_INSERT_UPDATE` | Read-only or non-existent field | No | Remove field from payload |
| `MALFORMED_ID` | Invalid Salesforce ID format | No | Fix ID value |
| `PROCESSING_HALTED` | Flow/process builder error | Depends | Fix Flow/process logic |
| `REQUIRED_FIELD_MISSING` | Required field not provided | No | Add required field |
| `REQUEST_LIMIT_EXCEEDED` | API limit reached | Yes | Wait and retry |
| `STRING_TOO_LONG` | Value exceeds field length | No | Truncate value |
| `UNABLE_TO_LOCK_ROW` | Record lock contention | Yes | Retry after delay |

---

## Retry Strategies

### Exponential Backoff with Jitter

The recommended retry strategy uses exponential backoff with random jitter to prevent thundering herd problems.

### Formula

```
wait_time = min(base_delay * 2^attempt + random(0, jitter), max_delay)
```

### Recommended Parameters

| Parameter | Value | Description |
|---|---|---|
| `base_delay` | 1 second | Initial wait time |
| `max_delay` | 60 seconds | Maximum wait time cap |
| `max_attempts` | 5 | Maximum retry attempts |
| `jitter` | 0 to 1 second (random) | Randomization to prevent synchronized retries |

### Example Retry Sequence

| Attempt | Base Wait | Jitter (example) | Total Wait |
|---|---|---|---|
| 1 | 2s | +0.3s | 2.3s |
| 2 | 4s | +0.7s | 4.7s |
| 3 | 8s | +0.1s | 8.1s |
| 4 | 16s | +0.9s | 16.9s |
| 5 | 32s | +0.5s | 32.5s |
| (give up) | - | - | - |

### Pseudocode

```
function retry_with_backoff(operation, max_attempts=5, base_delay=1, max_delay=60):
    for attempt in range(max_attempts):
        try:
            result = operation()
            return result
        except TransientError as error:
            if attempt == max_attempts - 1:
                raise error  // Final attempt failed
            wait = min(base_delay * (2 ** attempt) + random(0, 1), max_delay)
            sleep(wait)
        except PermanentError as error:
            send_to_dead_letter_queue(error)
            raise error  // Do not retry
```

### Rate Limit Specific Handling

When receiving HTTP 429:

1. Check for a `Retry-After` header.
2. If present, wait for the specified duration.
3. If absent, use exponential backoff starting at 60 seconds.

```
if response.status == 429:
    retry_after = response.headers.get('Retry-After', 60)
    sleep(retry_after)
    retry()
```

---

## Idempotency Keys (External ID Upsert)

Idempotency ensures that performing the same operation multiple times produces the same result.

### Why Idempotency Matters

Without idempotency, retrying a failed "create" operation could result in duplicate records if the first attempt actually succeeded but the response was lost (e.g., network timeout).

### External ID Upsert

The safest way to achieve idempotency in Salesforce is to use upsert with an External ID field.

```http
PATCH /services/data/v59.0/sobjects/Account/External_ID__c/EXT-001 HTTP/1.1
Content-Type: application/json

{
  "Name": "Acme Corporation",
  "Industry": "Technology"
}
```

| Scenario | Result |
|---|---|
| No record with `External_ID__c = EXT-001` | New record created (HTTP 201) |
| One record with `External_ID__c = EXT-001` | Existing record updated (HTTP 200) |
| Multiple records with `External_ID__c = EXT-001` | Error (HTTP 300) -- should not happen if field is unique |

### Idempotency in Bulk API

Bulk API 2.0 supports upsert operations with External ID:

```http
POST /services/data/v59.0/jobs/ingest HTTP/1.1
Content-Type: application/json

{
  "object": "Account",
  "operation": "upsert",
  "externalIdFieldName": "External_ID__c",
  "contentType": "CSV"
}
```

### Idempotency in Composite API

Each sub-request in a Composite API call can use upsert:

```json
{
  "method": "PATCH",
  "url": "/services/data/v59.0/sobjects/Account/External_ID__c/EXT-001",
  "referenceId": "upsertAccount",
  "body": {
    "Name": "Acme Corporation"
  }
}
```

---

## Dead Letter Queues

A dead letter queue (DLQ) stores messages/records that could not be processed after all retry attempts have been exhausted.

### Purpose

- Prevent data loss when records fail permanently.
- Enable investigation and manual remediation.
- Decouple error handling from the main processing pipeline.

### DLQ Record Structure

```json
{
  "id": "dlq-20260220-001",
  "timestamp": "2026-02-20T10:30:00Z",
  "source_system": "order-service",
  "target_object": "Account",
  "operation": "upsert",
  "external_id_field": "External_ID__c",
  "external_id_value": "EXT-001",
  "payload": {
    "Name": "Acme Corporation",
    "Industry": "Technology"
  },
  "error": {
    "http_status": 400,
    "error_code": "FIELD_CUSTOM_VALIDATION_EXCEPTION",
    "message": "Account Name cannot contain special characters",
    "fields": ["Name"]
  },
  "retry_count": 5,
  "status": "failed",
  "last_attempt": "2026-02-20T10:29:55Z"
}
```

### DLQ Processing Workflow

```
1. Record fails after max retries
       |
       v
2. Write to Dead Letter Queue
       |
       v
3. Alert operations team
       |
       v
4. Investigate and fix root cause
       |
       v
5. Replay corrected records from DLQ
       |
       v
6. Mark DLQ record as resolved
```

### DLQ Best Practices

- Include the full original payload so records can be replayed.
- Include the error details for diagnosis.
- Set up alerts when DLQ grows beyond a threshold.
- Periodically review and process DLQ records.
- Implement an automated replay mechanism for corrected records.

---

## Error Logging and Monitoring

### What to Log

Every API call to Salesforce should log:

| Field | Description |
|---|---|
| Timestamp | When the call was made |
| Operation | HTTP method + endpoint |
| Object | Salesforce object name |
| Record ID / External ID | Identifier for the record |
| Request payload | Full or abbreviated request body |
| Response status | HTTP status code |
| Response body | Full or abbreviated response body |
| Latency | Response time in milliseconds |
| Retry attempt | Which attempt number (0 = first try) |
| Correlation ID | Unique ID to trace the request across systems |

### Log Levels

| Level | When to Use |
|---|---|
| INFO | Successful operations |
| WARN | Transient errors that will be retried |
| ERROR | Permanent errors or retries exhausted |
| DEBUG | Full request/response payloads (non-production) |

### Monitoring Metrics

| Metric | Description | Alert Threshold |
|---|---|---|
| API success rate | Percentage of calls returning 2xx | < 99% |
| API error rate | Percentage of calls returning 4xx/5xx | > 1% |
| API latency (p95) | 95th percentile response time | > 2 seconds |
| Retry rate | Percentage of calls requiring retries | > 5% |
| DLQ depth | Number of records in dead letter queue | > 100 |
| API usage | Calls consumed / limit | > 80% of daily limit |
| Bulk job failure rate | Percentage of failed bulk jobs | > 0% |

### Dashboards

Build dashboards to visualize:

- API call volume over time.
- Error rate trends.
- Top error codes.
- API limit consumption.
- DLQ depth and aging.
- Bulk job success/failure rates.

---

## Bulk API Error Handling

### Job-Level Status

```http
GET /services/data/v59.0/jobs/ingest/{jobId} HTTP/1.1
```

```json
{
  "id": "750xx000000ABCDEF",
  "state": "JobComplete",
  "numberRecordsProcessed": 10000,
  "numberRecordsFailed": 25,
  "totalProcessingTime": 45000,
  "apiVersion": 59.0
}
```

### Successful Results

```http
GET /services/data/v59.0/jobs/ingest/{jobId}/successfulResults HTTP/1.1
Accept: text/csv
```

```csv
"sf__Id","sf__Created","External_ID__c","Name","Industry"
"001xx000003DGTIAA4","true","EXT-001","Acme Corporation","Technology"
"001xx000003DGTJAA4","false","EXT-002","Globex Inc","Manufacturing"
```

- `sf__Id`: The Salesforce ID of the record.
- `sf__Created`: `true` if inserted, `false` if updated (for upsert operations).

### Failed Results

```http
GET /services/data/v59.0/jobs/ingest/{jobId}/failedResults HTTP/1.1
Accept: text/csv
```

```csv
"sf__Id","sf__Error","External_ID__c","Name","Industry"
"","REQUIRED_FIELD_MISSING:Required fields are missing: [Phone]","EXT-003","Initech LLC","Technology"
"","FIELD_CUSTOM_VALIDATION_EXCEPTION:Name must not be blank","EXT-004","","Manufacturing"
```

### Unprocessed Records

If a job fails or is aborted before all records are processed:

```http
GET /services/data/v59.0/jobs/ingest/{jobId}/unprocessedrecords HTTP/1.1
Accept: text/csv
```

These records were never attempted. They should be resubmitted in a new job after the issue is resolved.

### Bulk API Error Recovery Workflow

```
1. Job completes (or fails/aborts)
       |
       v
2. Download successfulResults --> update high-water marks
       |
       v
3. Download failedResults --> log errors, send to DLQ
       |
       v
4. Download unprocessedrecords --> resubmit in new job
       |
       v
5. For DLQ records:
   a. Classify errors (transient vs permanent)
   b. Fix permanent errors (data correction)
   c. Resubmit corrected records in new job
```

---

## Composite API Partial Failure

### allOrNone: true (Atomic)

When `allOrNone` is `true`, if any sub-request fails, all sub-requests are rolled back.

```json
{
  "allOrNone": true,
  "compositeRequest": [
    {"method": "POST", "url": "/services/data/v59.0/sobjects/Account", "referenceId": "acc1", "body": {"Name": "Acme"}},
    {"method": "POST", "url": "/services/data/v59.0/sobjects/Contact", "referenceId": "con1", "body": {"LastName": ""}}
  ]
}
```

If the Contact insert fails (empty LastName), the Account insert is also rolled back.

**Response** (both show errors):

```json
{
  "compositeResponse": [
    {
      "httpStatusCode": 400,
      "referenceId": "acc1",
      "body": [
        {
          "errorCode": "ALL_OR_NONE_OPERATION_ROLLED_BACK",
          "message": "Record rolled back because of a failed operation in the composite request"
        }
      ]
    },
    {
      "httpStatusCode": 400,
      "referenceId": "con1",
      "body": [
        {
          "errorCode": "REQUIRED_FIELD_MISSING",
          "message": "Required fields are missing: [LastName]"
        }
      ]
    }
  ]
}
```

### allOrNone: false (Partial Success)

When `allOrNone` is `false`, each sub-request is independent. Some may succeed while others fail.

**Recovery strategy**:
1. Parse each sub-response's `httpStatusCode`.
2. Log successful sub-requests (no retry needed).
3. Collect failed sub-requests.
4. Classify failures as transient or permanent.
5. Retry transient failures; send permanent failures to DLQ.

### SObject Collections Error Handling

SObject Collections (batch of up to 200 records) also support `allOrNone`:

```http
POST /services/data/v59.0/composite/sobjects HTTP/1.1
Content-Type: application/json

{
  "allOrNone": false,
  "records": [
    {"attributes": {"type": "Account"}, "Name": "Acme"},
    {"attributes": {"type": "Account"}, "Name": ""}
  ]
}
```

Response (array, one result per record):

```json
[
  {"id": "001xx000003DGTIAA4", "success": true, "errors": []},
  {"id": null, "success": false, "errors": [{"statusCode": "REQUIRED_FIELD_MISSING", "message": "Required fields are missing: [Name]", "fields": ["Name"]}]}
]
```

---

## Circuit Breaker Pattern

The circuit breaker pattern prevents an integration from repeatedly calling a failing service, giving the service time to recover.

### States

```
      +--------+     failure threshold     +--------+
      |        |  -----------------------> |        |
      | CLOSED |                           |  OPEN  |
      |        |  <-----------------------  |        |
      +--------+     timeout expires       +--------+
           ^             (try again)            |
           |                                    |
           |          +------------+            |
           +--------- | HALF-OPEN  | <----------+
             success   +------------+  timeout expires
                           |
                           | failure
                           v
                       +--------+
                       |  OPEN  |
                       +--------+
```

### Parameters

| Parameter | Recommended Value | Description |
|---|---|---|
| Failure threshold | 5 consecutive failures | Number of failures to trip the circuit |
| Open duration | 60 seconds | How long to wait before trying again |
| Half-open max attempts | 1-3 | Number of test requests in half-open state |

### Implementation (Pseudocode)

```
class CircuitBreaker:
    state = CLOSED
    failure_count = 0
    last_failure_time = null

    function call(operation):
        if state == OPEN:
            if now() - last_failure_time > open_duration:
                state = HALF_OPEN
            else:
                raise CircuitOpenError("Circuit is open, not calling Salesforce")

        try:
            result = operation()
            if state == HALF_OPEN:
                state = CLOSED
            failure_count = 0
            return result
        except TransientError:
            failure_count += 1
            last_failure_time = now()
            if failure_count >= failure_threshold:
                state = OPEN
            raise
```

### Benefits

- Prevents wasting API calls on a service that is down.
- Gives Salesforce time to recover from transient issues.
- Reduces load on both the client and Salesforce during outages.
- Provides a clear signal to monitoring systems.

---

## Alerting and Escalation

### Alert Tiers

| Tier | Condition | Action | Response Time |
|---|---|---|---|
| P1 (Critical) | API success rate < 90% for 5+ minutes | Page on-call engineer | Immediate |
| P1 (Critical) | Circuit breaker OPEN for 5+ minutes | Page on-call engineer | Immediate |
| P2 (High) | DLQ depth > 1,000 records | Notify integration team | 1 hour |
| P2 (High) | API limit usage > 90% | Notify integration team | 1 hour |
| P3 (Medium) | Error rate > 5% for 15+ minutes | Notify integration team | 4 hours |
| P3 (Medium) | Bulk job failure | Notify data team | 4 hours |
| P4 (Low) | DLQ depth > 100 records | Create ticket | Next business day |
| P4 (Low) | API limit usage > 80% | Create ticket | Next business day |

### Escalation Path

```
1. Automated alert fires
       |
       v
2. On-call engineer investigates
       |
       +--> Transient issue? --> Monitor for auto-recovery
       |
       +--> Salesforce outage? --> Check trust.salesforce.com, wait
       |
       +--> Data issue? --> Fix data, replay from DLQ
       |
       +--> Code issue? --> Deploy fix, replay from DLQ
       |
       v
3. If unresolved in 30 minutes --> Escalate to integration lead
       |
       v
4. If unresolved in 2 hours --> Escalate to engineering manager
```

---

## Data Reconciliation After Failures

After a failure or outage, it is important to verify that source and target systems are in sync.

### Reconciliation Strategies

#### Count Reconciliation

Compare record counts between source and Salesforce.

```sql
-- Salesforce side
SELECT COUNT(Id) FROM Account WHERE External_ID__c != null

-- Source side
SELECT COUNT(*) FROM accounts WHERE salesforce_synced = true
```

#### Checksum Reconciliation

Compare checksums of key fields between source and Salesforce.

```sql
-- Salesforce: Query all records and compute hash locally
SELECT Id, External_ID__c, Name, Industry, SystemModstamp
FROM Account
WHERE External_ID__c != null
ORDER BY External_ID__c
```

Then compute a checksum (e.g., MD5 of concatenated fields) for each record and compare with the source system.

#### Delta Reconciliation

Find records that exist in one system but not the other.

```sql
-- Records in source but not in Salesforce (missing in SF)
SELECT external_id FROM source_accounts
WHERE external_id NOT IN (
    SELECT External_ID__c FROM Account
)

-- Records in Salesforce but not in source (orphaned in SF)
SELECT External_ID__c FROM Account
WHERE External_ID__c NOT IN (
    SELECT external_id FROM source_accounts
)
```

#### Timestamp Reconciliation

Compare the last modification timestamps between systems.

```sql
-- Find records where Salesforce is behind the source
SELECT s.external_id, s.last_modified, a.SystemModstamp
FROM source_accounts s
JOIN salesforce_accounts a ON s.external_id = a.External_ID__c
WHERE s.last_modified > a.SystemModstamp
```

### Automated Reconciliation Schedule

| Frequency | Type | Scope |
|---|---|---|
| After each sync run | Count reconciliation | Current batch |
| Daily | Delta reconciliation | All synced records |
| Weekly | Full checksum reconciliation | All records |

---

## Example Error Recovery Workflow

This end-to-end example demonstrates a complete error recovery workflow for a batch integration.

### Scenario

An external order management system sends 10,000 Account records to Salesforce nightly via Bulk API 2.0 upsert.

### Step 1: Submit the Job

```http
POST /services/data/v59.0/jobs/ingest HTTP/1.1
Content-Type: application/json

{
  "object": "Account",
  "operation": "upsert",
  "externalIdFieldName": "External_ID__c",
  "contentType": "CSV"
}
```

### Step 2: Upload Data and Close Job

Upload CSV and set state to `UploadComplete`.

### Step 3: Poll for Completion

```
while job.state not in ["JobComplete", "Failed", "Aborted"]:
    sleep(10)
    job = GET /services/data/v59.0/jobs/ingest/{jobId}
```

### Step 4: Process Results

```
if job.state == "JobComplete":
    successful = GET /jobs/ingest/{jobId}/successfulResults
    failed = GET /jobs/ingest/{jobId}/failedResults
    unprocessed = GET /jobs/ingest/{jobId}/unprocessedrecords

    log_success(successful)  // 9,950 records

    for record in failed:  // 50 records
        error = parse_error(record.sf__Error)
        if is_transient(error):
            add_to_retry_queue(record)
        else:
            add_to_dead_letter_queue(record)

    if unprocessed:
        add_to_retry_queue(unprocessed)

elif job.state == "Failed":
    // Entire job failed (e.g., invalid CSV format)
    alert_p1("Bulk job failed completely")
    investigate_and_fix()
    resubmit_entire_job()

elif job.state == "Aborted":
    unprocessed = GET /jobs/ingest/{jobId}/unprocessedrecords
    add_to_retry_queue(unprocessed)
```

### Step 5: Process Retry Queue

```
retry_records = get_retry_queue()
if retry_records:
    submit_new_bulk_job(retry_records)
    // Follow same Steps 3-4 for the retry job
```

### Step 6: Process Dead Letter Queue

```
dlq_records = get_dead_letter_queue()
for record in dlq_records:
    // Alert or create ticket for manual review
    create_support_ticket(record)
```

### Step 7: Reconcile

```
source_count = count_source_records()
sf_count = query("SELECT COUNT(Id) FROM Account WHERE External_ID__c != null")
if source_count != sf_count:
    alert("Record count mismatch: source={source_count}, sf={sf_count}")
    run_delta_reconciliation()
```

### Summary

| Step | Records | Status |
|---|---|---|
| Initial submission | 10,000 | Submitted |
| Successful | 9,950 | Done |
| Failed (transient) | 20 | Retried in new job |
| Failed (permanent) | 30 | Sent to DLQ |
| Unprocessed | 0 | N/A |
| Retry job successful | 18 | Done |
| Retry job failed (permanent) | 2 | Sent to DLQ |
| Total DLQ | 32 | Pending manual review |
| Total synced | 9,968 | Verified via reconciliation |

---

## Related Resources

- [Inbound Integration Guide](./inbound-integration.md)
- [Outbound Integration Guide](./outbound-integration.md)
- [Real-Time vs Batch Guide](./real-time-vs-batch.md)
- [Data Quality Guide](./data-quality.md)

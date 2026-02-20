# Salesforce Governor Limits -- Cheat Sheet

> API limits, governor limits, and best practices for staying within bounds.

---

## API Request Limits (Per 24-Hour Rolling Period)

| Edition | API Requests per 24h | Per-User Add-on |
|---------|---------------------|-----------------|
| Developer Edition | 15,000 | N/A |
| Enterprise Edition | 100,000 | +1,000 per user (up to type-based max) |
| Unlimited Edition | 500,000 | +5,000 per user |
| Performance Edition | 500,000 | +5,000 per user |
| Essentials | 25,000 | N/A |
| Professional (with API) | 50,000 | +1,000 per user |

> **Check your limits:** `GET /services/data/v59.0/limits` -- see `DailyApiRequests`.

---

## Concurrent API Limits

| Limit | Value |
|-------|-------|
| Concurrent long-running API requests | 25 |
| Concurrent Bulk API requests (v1) | 25 (queries) |
| Concurrent Bulk API 2.0 ingest jobs | 100 (queued + processing) |
| Concurrent REST/SOAP API requests (total) | No hard limit; throttled at 25 long-running |

> A "long-running" request is one that takes more than 20 seconds.

---

## Bulk API Limits

### Bulk API 2.0

| Limit | Value |
|-------|-------|
| Daily bulk API batches | 15,000 |
| Max file size per upload | 150 MB |
| Max record size | 10 MB |
| Max records per batch | 150,000,000 (limited by file size) |
| Max fields per record | 5,000 |
| Concurrent ingest jobs (queued + processing) | 100 |
| Job timeout | 10 minutes (per polling interval) |
| Max query jobs (concurrent) | 5 |
| Data retention for job results | 7 days |
| Max characters in SOQL for bulk query | 100,000 |

### Bulk API 1.0 (Legacy)

| Limit | Value |
|-------|-------|
| Batches per 24h (rolling) | 15,000 |
| Max batch size | 10 MB or 10,000 records |
| Max records per batch | 10,000 |
| Max fields per record | 5,000 |
| Max characters in SOQL | 100,000 |
| Concurrent batches per org | 5 (for queries) |
| Batch processing timeout | 10 minutes |

---

## SOQL Limits

### Per-Query Limits

| Limit | Value |
|-------|-------|
| Max records returned per query | 50,000 |
| Max OFFSET value | 2,000 |
| Max SOQL query length | 100,000 characters |
| Max child relationships per query | 20 |
| Max records returned per subquery | 200 |
| Max levels of nested queries | 1 (parent-child only) |
| Max fields in SELECT | ~800 (varies by object) |

### Per-Transaction Limits (Apex Context)

| Limit | Synchronous | Asynchronous |
|-------|-------------|--------------|
| SOQL queries issued | 100 | 200 |
| Records retrieved by SOQL | 50,000 | 50,000 |
| SOSL queries issued | 20 | 20 |
| Records retrieved by SOSL | 2,000 | 2,000 |

---

## DML Limits (Per Transaction, Apex Context)

| Limit | Synchronous | Asynchronous |
|-------|-------------|--------------|
| DML statements | 150 | 150 |
| Records processed by DML | 10,000 | 10,000 |
| Total stack depth (triggers) | 16 | 16 |

---

## Composite API Limits

| Resource | Max Subrequests | Notes |
|----------|----------------|-------|
| Composite | 25 | Sequential; supports reference IDs |
| Composite Batch | 25 | Independent; no reference IDs |
| SObject Tree | 200 records | Across up to 5 object types |
| SObject Collections | 200 records | Per request; single object type per call |
| Composite Graph | 500 nodes | Across multiple graphs |

---

## Streaming API Limits

| Limit | Value |
|-------|-------|
| Max PushTopic subscriptions (Enterprise) | 40 |
| Max PushTopic subscriptions (Unlimited) | 100 |
| Max events delivered per 24h (Enterprise) | 200,000 |
| Max events delivered per 24h (Unlimited) | 1,000,000 |
| Max clients per subscription | 2,000 |
| Max concurrent clients per org | 2,000 |
| Event replay retention | 24 hours (standard); 72 hours (high-volume) |

### Platform Events Limits

| Limit | Value |
|-------|-------|
| Max event definitions | 100 (Enterprise); 200 (Unlimited) |
| Max events published per hour (standard) | Based on entitlement |
| Event message size | 1 MB |
| Event replay retention | 72 hours |

### Change Data Capture (CDC) Limits

| Limit | Value |
|-------|-------|
| Max entities selected for CDC | 100 |
| Max CDC events per day | Based on event delivery allocation |
| Event retention | 72 hours |

---

## Governor Limits in Apex Context

### Complete Apex Transaction Limits

| Limit | Synchronous | Asynchronous |
|-------|-------------|--------------|
| SOQL queries | 100 | 200 |
| Records retrieved (SOQL) | 50,000 | 50,000 |
| SOSL queries | 20 | 20 |
| Records retrieved (SOSL) | 2,000 | 2,000 |
| DML statements | 150 | 150 |
| Records processed (DML) | 10,000 | 10,000 |
| Callouts (HTTP/Web Service) | 100 | 100 |
| Total callout timeout | 120 seconds | 120 seconds |
| Single callout timeout | 120 seconds | 120 seconds |
| Heap size | 6 MB | 12 MB |
| CPU time | 10,000 ms | 60,000 ms |
| Total email invocations | 10 | 10 |
| sendEmail calls | 10 | 10 |
| Max execution time | 10 minutes | 10 minutes (Batch: 2 min per execute) |
| Future calls | 50 | 0 (cannot call future from future) |
| Queueable jobs added | 50 | 1 |
| Max stack depth | 16 | 16 |
| Total characters (SOQL) per transaction | 100,000 | 100,000 |
| Describe calls | 100 | 100 |

### Batch Apex Limits

| Limit | Value |
|-------|-------|
| Max batch size (scope) | 2,000 records (default: 200) |
| Concurrent batch jobs | 5 (per org) |
| Max execution time per execute() | 2 minutes |
| Flex queue max jobs | 100 |
| Total batches per 24h | No hard limit (practical: thousands) |

### Future Method Limits

| Limit | Value |
|-------|-------|
| Future calls per transaction | 50 |
| Future calls per 24h | 250,000 or (org licenses x 200), whichever is greater |
| Max parameters | Primitive types only (no sObjects) |

### Queueable Apex Limits

| Limit | Value |
|-------|-------|
| Queueable jobs per transaction (sync) | 50 |
| Queueable jobs per transaction (async) | 1 |
| Chain depth | No hard limit (but each job = 1 new queueable) |

---

## Storage Limits

| Type | Enterprise | Unlimited |
|------|-----------|-----------|
| Data storage (base) | 10 GB | 10 GB |
| Data storage per user | 20 MB | 120 MB |
| File storage (base) | 10 GB | 10 GB |
| File storage per user | 100 MB | 100 MB |
| Max attachment size | 25 MB | 25 MB |
| Max document size | 5 MB | 5 MB |

---

## Other Notable Limits

| Limit | Value |
|-------|-------|
| Workflow rules per object | 50 (active) |
| Process Builder processes per object | 50 |
| Flow interviews per transaction | 2,000 |
| Validation rules per object | 500 |
| Custom fields per object | 500 (Enterprise), 800 (Unlimited) |
| Custom objects | 200 (Enterprise), 2,000 (Unlimited) |
| Triggers per object | No limit (but best practice: 1 per event) |
| Sharing rules per object | 300 (ownership), 300 (criteria) |
| Reports run per hour | 500 (synchronous), 1,200 (asynchronous/dashboard) |
| Dashboard refresh per hour | 200 |

---

## Best Practices for Staying Within Limits

### API Request Management

1. **Use Composite API** -- combine up to 25 calls into one API request.
2. **Use SObject Collections** -- batch up to 200 records in a single create/update/delete.
3. **Use Bulk API** for operations exceeding 200 records.
4. **Cache API responses** -- avoid re-fetching unchanged data (use `If-Modified-Since` header).
5. **Monitor usage** -- call `GET /limits` regularly; set up alerts at 70% threshold.

### SOQL Optimization

1. **Be selective** -- always include WHERE clauses on indexed fields.
2. **Use LIMIT** -- retrieve only the records you need.
3. **Avoid SELECT *** -- specify only needed fields.
4. **Use relationship queries** instead of multiple round-trip queries.
5. **Paginate with queryMore()** instead of OFFSET for large result sets.

### DML Optimization

1. **Bulkify operations** -- collect records into lists, then perform a single DML.
2. **Avoid DML inside loops** -- this is the most common governor limit violation.
3. **Use Database.insert with allOrNone=false** for partial success handling.
4. **Group operations by object** -- minimize context switches.

### Apex Best Practices

1. **One trigger per object per event** -- use handler pattern.
2. **Bulkify everything** -- all code must handle 200+ records.
3. **No SOQL/DML in loops** -- ever.
4. **Use collections** (Map, List, Set) for efficient lookups.
5. **Use async processing** (Batch, Queueable, Future) for heavy operations.
6. **Monitor heap size** -- avoid storing unnecessary data in memory.
7. **Limit callout time** -- use timeouts and circuit breakers.
8. **Use Platform Cache** to reduce SOQL queries for frequently accessed data.

### Bulk API Best Practices

1. **Optimal batch size:** 5,000-10,000 records for Bulk API 2.0.
2. **Use CSV format** (more efficient than JSON/XML for large datasets).
3. **Monitor job status** -- poll at reasonable intervals (5-10 seconds).
4. **Handle partial failures** -- always check failedResults.
5. **Use serial mode** for objects with complex triggers to avoid lock contention.
6. **Clean up completed jobs** -- they expire after 7 days but consume resources.

---

## Monitoring and Alerting

### Check Limits via API

```bash
curl https://yourInstance.salesforce.com/services/data/v59.0/limits \
  -H "Authorization: Bearer {access_token}"
```

### Key Metrics to Monitor

- `DailyApiRequests` -- track daily API consumption
- `DailyBulkApiRequests` -- track bulk API usage
- `ConcurrentAsyncGetReportInstances` -- async report limit
- `DailyStreamingApiEvents` -- streaming event consumption
- `DataStorageMB` -- data storage usage
- `FileStorageMB` -- file storage usage

### Setup Monitoring

1. **EventLogFile:** Download API usage logs for detailed analysis.
2. **Login History:** Monitor API login patterns.
3. **Setup Audit Trail:** Track admin changes that might affect limits.
4. **Custom Monitoring:** Create a scheduled job to log limit consumption daily.

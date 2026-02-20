# Outbound Integration -- Pulling Data FROM Salesforce

This guide covers all patterns and best practices for extracting data from Salesforce and sending it to external systems.

## Overview of Outbound Integration Patterns

Outbound integration refers to any process that reads, exports, or pushes data from Salesforce to an external system. The choice of pattern depends on volume, latency requirements, whether you need push or pull, and the nature of the target system.

| Pattern | Direction | Volume | Latency | Best For |
|---|---|---|---|---|
| REST API (SOQL/SOSL) | Pull | Low-Medium | Real-time | Ad hoc queries, application reads |
| Bulk API 2.0 Query | Pull | High | Batch | Large data extracts |
| Outbound Messages | Push | Low | Near real-time | Workflow/Flow-triggered notifications |
| Platform Events | Push | Medium | Near real-time | Event-driven architectures |
| Change Data Capture (CDC) | Push | Medium | Near real-time | Replicating changes to external systems |
| Streaming API | Push | Medium | Near real-time | Legacy event streaming |
| Salesforce Connect | Pull (virtual) | Variable | Real-time | Bidirectional external data access |
| Reports API | Pull | Medium | Batch | Extracting report results |
| Analytics API | Pull | Medium | Batch | CRM Analytics dataset access |
| Scheduled Exports | Pull | High | Batch | Weekly data backups |

---

## REST API Queries (SOQL/SOSL)

### SOQL Query

SOQL (Salesforce Object Query Language) retrieves records from a single object or related objects.

```http
GET /services/data/v59.0/query/?q=SELECT+Id,Name,Industry,BillingCity+FROM+Account+WHERE+Industry='Technology' HTTP/1.1
Host: yourInstance.salesforce.com
Authorization: Bearer <access_token>
```

### Response

```json
{
  "totalSize": 2,
  "done": true,
  "records": [
    {
      "attributes": {
        "type": "Account",
        "url": "/services/data/v59.0/sobjects/Account/001xx000003DGTIAA4"
      },
      "Id": "001xx000003DGTIAA4",
      "Name": "Acme Corporation",
      "Industry": "Technology",
      "BillingCity": "San Francisco"
    },
    {
      "attributes": {
        "type": "Account",
        "url": "/services/data/v59.0/sobjects/Account/001xx000003DGTJAA4"
      },
      "Id": "001xx000003DGTJAA4",
      "Name": "Globex Inc",
      "Industry": "Technology",
      "BillingCity": "Austin"
    }
  ]
}
```

### SOQL Features

| Feature | Syntax Example |
|---|---|
| Filtering | `WHERE Industry = 'Technology'` |
| Sorting | `ORDER BY Name ASC` |
| Limiting | `LIMIT 100` |
| Offsetting | `OFFSET 50` |
| Aggregate | `SELECT COUNT(Id), Industry FROM Account GROUP BY Industry` |
| Relationship (child-to-parent) | `SELECT Name, Account.Name FROM Contact` |
| Relationship (parent-to-child) | `SELECT Name, (SELECT FirstName, LastName FROM Contacts) FROM Account` |
| Date literals | `WHERE CreatedDate = TODAY` |
| Date functions | `WHERE CALENDAR_YEAR(CloseDate) = 2026` |

### SOSL Search

SOSL (Salesforce Object Search Language) performs full-text searches across multiple objects.

```http
GET /services/data/v59.0/search/?q=FIND+{Acme}+IN+ALL+FIELDS+RETURNING+Account(Id,Name),Contact(Id,FirstName,LastName) HTTP/1.1
```

### When to Use REST API Queries

- Application needs real-time data from Salesforce.
- Query results are small to moderate (up to 2,000 records per query, with pagination for more).
- Specific, targeted data retrieval with filters.

---

## Bulk API 2.0 Query Jobs

For extracting large datasets, the Bulk API 2.0 query job processes SOQL queries asynchronously and returns results in CSV format.

### Create a Query Job

```http
POST /services/data/v59.0/jobs/query HTTP/1.1
Content-Type: application/json

{
  "operation": "query",
  "query": "SELECT Id, Name, Industry, BillingCity, BillingState, AnnualRevenue, SystemModstamp FROM Account WHERE SystemModstamp > 2026-01-01T00:00:00Z"
}
```

### For Deleted/Archived Records

```http
POST /services/data/v59.0/jobs/query HTTP/1.1
Content-Type: application/json

{
  "operation": "queryAll",
  "query": "SELECT Id, Name, IsDeleted, SystemModstamp FROM Account WHERE IsDeleted = true AND SystemModstamp > 2026-01-01T00:00:00Z"
}
```

### Check Job Status

```http
GET /services/data/v59.0/jobs/query/{jobId} HTTP/1.1
```

### Retrieve Results

```http
GET /services/data/v59.0/jobs/query/{jobId}/results HTTP/1.1
Accept: text/csv
```

Results are returned as CSV. For large result sets, use the `Sforce-Locator` header for pagination:

```
Sforce-Locator: <locator_value>
Sforce-NumberOfRecords: 50000
```

To fetch the next chunk:

```http
GET /services/data/v59.0/jobs/query/{jobId}/results?locator=<locator_value> HTTP/1.1
```

### When to Use

- Extracting more than 10,000 records.
- Scheduled data exports to data warehouses.
- Full or incremental data replication.
- Initial data extraction for analytics platforms.

---

## Outbound Messages (Workflow/Flow)

Outbound Messages are SOAP-based notifications sent from Salesforce to an external endpoint when a record meets specified criteria.

### How It Works

1. A workflow rule or flow triggers on record create/update.
2. If the criteria are met, Salesforce sends a SOAP message to the configured endpoint URL.
3. The external system receives the message and sends an acknowledgment.
4. If the acknowledgment is not received, Salesforce retries for up to 24 hours.

### Configuration

1. Navigate to Setup > Outbound Messages.
2. Select the object and fields to include.
3. Specify the endpoint URL (must be HTTPS).
4. Select the user to send the message as.

### Message Format

Outbound Messages use SOAP XML format:

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:sf="urn:sobject.enterprise.soap.sforce.com">
  <soapenv:Body>
    <notifications xmlns="http://soap.sforce.com/2005/09/outbound">
      <OrganizationId>00Dxx0000000000</OrganizationId>
      <ActionId>04kxx0000000000</ActionId>
      <Notification>
        <Id>04lxx0000000000</Id>
        <sObject>
          <sf:Id>001xx000003DGTIAA4</sf:Id>
          <sf:Name>Acme Corporation</sf:Name>
          <sf:Industry>Technology</sf:Industry>
        </sObject>
      </Notification>
    </notifications>
  </soapenv:Body>
</soapenv:Envelope>
```

### Limitations

- SOAP format only (no REST/JSON option).
- Limited to fields on the triggering object (no related object fields).
- Maximum 100 notifications per message.
- Retry window is 24 hours.

### When to Use

- Simple push notifications for record changes.
- When the external system can accept SOAP messages.
- Low-volume, field-specific change notifications.

---

## Platform Events (Publishing)

Platform Events provide a publish-subscribe model for event-driven integrations.

### Publishing from Apex

```apex
Order_Created__e event = new Order_Created__e(
    Order_Number__c = 'ORD-12345',
    Customer_Id__c = 'CUST-001',
    Total_Amount__c = 5000.00
);
Database.SaveResult result = EventBus.publish(event);
```

### Publishing from Flow

Platform Events can be published from Record-Triggered Flows or Autolaunched Flows using the "Create Records" element targeting a Platform Event object.

### Subscribing Externally (CometD)

External systems subscribe to Platform Events using the CometD long-polling protocol:

```
Channel: /event/Order_Created__e
```

### Subscribing Externally (Pub/Sub API -- gRPC)

The Pub/Sub API provides a gRPC-based interface for subscribing to Platform Events with better performance and flow control.

```
Endpoint: api.pubsub.salesforce.com:7443
Topic: /event/Order_Created__e
```

### Event Retention

- Standard retention: 72 hours (3 days).
- Events can be replayed within the retention window using replay IDs.

### When to Use

- Event-driven architectures.
- Decoupled integrations where the publisher does not need to know about subscribers.
- Cross-system event notifications.
- When you need replay capability.

---

## Change Data Capture (CDC)

Change Data Capture publishes change events for Salesforce record creates, updates, deletes, and undeletes.

### Enabling CDC

1. Navigate to Setup > Change Data Capture.
2. Select the objects to track.

### Event Channel

Each object gets a dedicated channel:

```
/data/AccountChangeEvent
/data/ContactChangeEvent
/data/OpportunityChangeEvent
```

Or subscribe to all enabled objects:

```
/data/ChangeEvents
```

### Event Payload

```json
{
  "schema": "TlR...",
  "payload": {
    "ChangeEventHeader": {
      "entityName": "Account",
      "recordIds": ["001xx000003DGTIAA4"],
      "changeType": "UPDATE",
      "changeOrigin": "com/salesforce/api/rest/59.0",
      "transactionKey": "000a1f3e-...",
      "sequenceNumber": 1,
      "commitTimestamp": 1708387200000,
      "commitUser": "005xx000001X0z7AAC",
      "commitNumber": 12345678,
      "changedFields": ["Industry", "AnnualRevenue"]
    },
    "Name": null,
    "Industry": "Technology",
    "AnnualRevenue": 5000000.00
  },
  "event": {
    "replayId": 12345
  }
}
```

### Key Features

- Only changed fields are included in UPDATE events.
- `changedFields` header lists which fields were modified.
- Gap detection via `sequenceNumber` and `commitNumber`.
- Replay capability within the retention window.

### Subscribing

External systems subscribe via CometD or the Pub/Sub API (gRPC), the same way as Platform Events.

### When to Use

- Real-time data replication to external systems.
- Syncing Salesforce changes to a data warehouse or lake.
- Building audit trails for Salesforce data changes.
- When you need to know exactly which fields changed.

---

## Streaming API (PushTopic, Generic Events)

The Streaming API provides real-time notifications using the Bayeux protocol (CometD).

### PushTopic

PushTopics define a SOQL query that acts as a filter. When a record matching the query is created, updated, deleted, or undeleted, an event is pushed to subscribers.

```apex
PushTopic pushTopic = new PushTopic();
pushTopic.Name = 'HighValueAccounts';
pushTopic.Query = 'SELECT Id, Name, AnnualRevenue FROM Account WHERE AnnualRevenue > 1000000';
pushTopic.ApiVersion = 59.0;
pushTopic.NotifyForOperationCreate = true;
pushTopic.NotifyForOperationUpdate = true;
pushTopic.NotifyForFields = 'Referenced';
insert pushTopic;
```

Channel: `/topic/HighValueAccounts`

### Generic Streaming Events

Generic Events allow Apex code to publish arbitrary payloads to a streaming channel.

**Note**: PushTopics and Generic Events are considered legacy. For new integrations, prefer Platform Events or Change Data Capture.

### When to Use

- Legacy integrations already using PushTopics.
- Simple filtered change notifications.
- For new projects, prefer Platform Events or CDC instead.

---

## Salesforce Connect (External Data Source)

Salesforce Connect can also be used in the outbound direction when external systems query Salesforce-managed External Data Sources.

This is primarily an inbound pattern. See [Inbound Integration Guide](./inbound-integration.md) for details on Salesforce Connect.

---

## Reports API

The Reports API allows external systems to execute and retrieve Salesforce report results programmatically.

### Execute a Report

```http
GET /services/data/v59.0/analytics/reports/{reportId} HTTP/1.1
Authorization: Bearer <access_token>
```

### Execute with Filters

```http
POST /services/data/v59.0/analytics/reports/{reportId} HTTP/1.1
Content-Type: application/json

{
  "reportMetadata": {
    "reportFilters": [
      {
        "column": "ACCOUNT.INDUSTRY",
        "operator": "equals",
        "value": "Technology"
      }
    ]
  }
}
```

### Async Report Execution

For large reports, use asynchronous execution:

```http
POST /services/data/v59.0/analytics/reports/{reportId}/instances HTTP/1.1
```

Then poll:

```http
GET /services/data/v59.0/analytics/reports/{reportId}/instances/{instanceId} HTTP/1.1
```

### When to Use

- Extracting pre-built report data for dashboards or BI tools.
- When business users define the query logic via Salesforce reports.
- Exporting summarized/aggregated data.

---

## Analytics API

The Analytics API provides access to CRM Analytics (formerly Tableau CRM / Einstein Analytics) datasets and lenses.

### Query a Dataset

```http
POST /services/data/v59.0/wave/query HTTP/1.1
Content-Type: application/json

{
  "query": "q = load \"dataset_api_name\"; q = filter q by 'Industry' == \"Technology\"; q = group q by 'Industry'; q = foreach q generate 'Industry', count() as 'count';"
}
```

### When to Use

- Accessing data in CRM Analytics datasets.
- Running SAQL queries against analytics data.
- Integrating with external BI/analytics platforms.

---

## Scheduled Exports

Salesforce provides a built-in weekly data export feature.

### Setup

1. Navigate to Setup > Data Export > Export Now (or Schedule Export).
2. Select the objects to include.
3. Salesforce generates CSV files packaged in a ZIP archive.
4. Download the ZIP file from the provided link.

### Characteristics

- Available weekly (Enterprise) or monthly (other editions).
- Includes all records for selected objects.
- CSV format with UTF-8 encoding.
- Files are available for download for 48 hours.

### When to Use

- Periodic full backups.
- Regulatory compliance (data archival).
- One-time data extracts when API access is not available.

---

## Polling vs Push Patterns

### Polling (Pull)

The external system periodically queries Salesforce for new or changed data.

```
External System --[query]--> Salesforce
                <--[results]--
(repeat on schedule)
```

**Advantages**:
- Simple to implement.
- External system controls the timing and volume.
- No configuration needed inside Salesforce.

**Disadvantages**:
- Latency depends on polling interval.
- Wastes API calls if no data has changed.
- Can miss changes between polls if not implemented carefully.

### Push

Salesforce sends data to the external system when changes occur.

```
Salesforce --[event/message]--> External System
```

**Advantages**:
- Near real-time latency.
- No wasted API calls.
- External system reacts only when data actually changes.

**Disadvantages**:
- More complex setup (event infrastructure, error handling, replay).
- External system must be available to receive events.
- Ordering and delivery guarantees vary by pattern.

### Decision Criteria

| Criterion | Polling | Push |
|---|---|---|
| Latency requirement | Minutes to hours | Seconds to minutes |
| API call budget | Higher (wasteful if few changes) | Lower (event-driven) |
| Implementation complexity | Lower | Higher |
| External system availability | Tolerant of downtime | Must be available or have replay |
| Data volume per interval | Predictable | Bursty |

---

## Incremental Sync Using SystemModstamp

`SystemModstamp` is a system field on every Salesforce object that is automatically updated whenever a record is modified (including by system processes, triggers, and workflow rules).

### Strategy

1. Store a high-water mark (the `SystemModstamp` of the last successfully processed record).
2. Query for records where `SystemModstamp > {high_water_mark}`.
3. Process the results.
4. Update the high-water mark.

### SOQL Query

```sql
SELECT Id, Name, Industry, BillingCity, SystemModstamp
FROM Account
WHERE SystemModstamp > 2026-02-19T00:00:00Z
ORDER BY SystemModstamp ASC
LIMIT 2000
```

### Why SystemModstamp over LastModifiedDate

| Field | Updated By |
|---|---|
| `LastModifiedDate` | User or API edits only |
| `SystemModstamp` | Any change including system updates, triggers, workflow |

Always use `SystemModstamp` for incremental sync to capture all changes.

### Handling Deletes

Deleted records do not appear in standard SOQL queries. To capture deletes:

1. Use `queryAll` (Bulk API) to include deleted records: `WHERE IsDeleted = true AND SystemModstamp > {timestamp}`.
2. Or subscribe to Change Data Capture DELETE events.

---

## Full vs Delta Extract Strategies

### Full Extract

Extracts all records from the object regardless of changes.

**When to use**:
- Initial data load.
- Periodic reconciliation (e.g., weekly full refresh).
- When incremental logic is unreliable or not implemented.

**Method**: Bulk API 2.0 query job without a `WHERE` clause on `SystemModstamp`.

### Delta (Incremental) Extract

Extracts only records that changed since the last extract.

**When to use**:
- Ongoing sync (daily, hourly, or more frequent).
- When minimizing data transfer and processing time matters.

**Method**: SOQL query with `WHERE SystemModstamp > {last_sync_timestamp}`.

### Hybrid Approach

| Frequency | Strategy |
|---|---|
| Every few minutes | Delta via REST API (SOQL with SystemModstamp filter) |
| Daily | Delta via Bulk API 2.0 query job |
| Weekly | Full extract via Bulk API 2.0 for reconciliation |

---

## Pagination (queryMore / nextRecordsUrl)

### REST API Pagination

When a SOQL query returns more records than the batch size (default 2,000), Salesforce returns a `nextRecordsUrl` in the response.

### First Request

```http
GET /services/data/v59.0/query/?q=SELECT+Id,Name+FROM+Account HTTP/1.1
```

### Response (partial)

```json
{
  "totalSize": 5000,
  "done": false,
  "nextRecordsUrl": "/services/data/v59.0/query/01gxx0000000000AAA-2000",
  "records": [...]
}
```

### Fetch Next Page

```http
GET /services/data/v59.0/query/01gxx0000000000AAA-2000 HTTP/1.1
```

### Pagination Loop (Pseudocode)

```
url = "/services/data/v59.0/query/?q=SELECT+Id,Name+FROM+Account"
all_records = []

loop:
    response = GET(url)
    all_records.append(response.records)

    if response.done == true:
        break

    url = response.nextRecordsUrl
```

### Bulk API 2.0 Pagination

Bulk API query results use the `Sforce-Locator` header:

```
GET /services/data/v59.0/jobs/query/{jobId}/results

Response Headers:
  Sforce-Locator: abc123
  Sforce-NumberOfRecords: 50000
```

Fetch next chunk:

```
GET /services/data/v59.0/jobs/query/{jobId}/results?locator=abc123
```

When `Sforce-Locator` is empty or null, all results have been retrieved.

---

## Example: Syncing All Modified Accounts Since Last Run

This example demonstrates an incremental sync pattern using the REST API.

### Step 1: Load the High-Water Mark

Retrieve the timestamp of the last successful sync from your data store.

```
last_sync = "2026-02-19T00:00:00.000Z"
```

### Step 2: Query Modified Records

```http
GET /services/data/v59.0/query/?q=SELECT+Id,Name,Industry,BillingStreet,BillingCity,BillingState,BillingPostalCode,BillingCountry,Phone,Website,AnnualRevenue,NumberOfEmployees,OwnerId,External_ID__c,SystemModstamp+FROM+Account+WHERE+SystemModstamp+>+2026-02-19T00:00:00.000Z+ORDER+BY+SystemModstamp+ASC HTTP/1.1
Host: yourInstance.salesforce.com
Authorization: Bearer <access_token>
```

### Step 3: Process with Pagination

```
all_accounts = []
url = <query_url>

loop:
    response = GET(url)
    for record in response.records:
        transformed = transform_to_cdm(record)  // Use salesforce-to-json mapping
        all_accounts.append(transformed)

    if response.done:
        break

    url = response.nextRecordsUrl
```

### Step 4: Transform Using CDM Mapping

Apply the `salesforce-to-json.json` mapping for Account:

```json
{
  "account_id": "001xx000003DGTIAA4",
  "company_name": "Acme Corporation",
  "industry": "Technology",
  "billing_street": "123 Main St",
  "billing_city": "San Francisco",
  "billing_state": "CA",
  "billing_postal_code": "94105",
  "billing_country": "US",
  "phone": "+14155551234",
  "website": "https://www.acme.com",
  "annual_revenue": 5000000.00,
  "number_of_employees": 250,
  "owner_id": "005xx000001X0z7AAC",
  "external_id": "EXT-ACME-001",
  "system_modstamp": "2026-02-19T15:30:00.000Z"
}
```

### Step 5: Detect Deletes

```http
GET /services/data/v59.0/query/?q=SELECT+Id,SystemModstamp+FROM+Account+WHERE+IsDeleted=true+AND+SystemModstamp+>+2026-02-19T00:00:00.000Z+ALL+ROWS HTTP/1.1
```

**Note**: `ALL ROWS` is required to include deleted records in a standard SOQL query via the REST API.

### Step 6: Update the High-Water Mark

After all records are processed successfully:

```
new_high_water_mark = max(SystemModstamp) from processed records
save(new_high_water_mark)
```

### Step 7: Handle Errors

- If processing fails partway through, do NOT update the high-water mark.
- On the next run, the same records will be re-fetched (idempotent processing required).
- Log all errors for investigation.
- See the [Error Recovery Guide](./error-recovery.md) for detailed retry patterns.

---

## Related Resources

- [REST API Reference](../../api-reference/rest-api/)
- [Object Schemas](../../objects/)
- [CDM Schemas](../../common-data-model/)
- [Salesforce-to-JSON Mappings](../../objects/) (in each object's `mappings/` directory)
- [Inbound Integration Guide](./inbound-integration.md)
- [Real-Time vs Batch Guide](./real-time-vs-batch.md)
- [Error Recovery Guide](./error-recovery.md)

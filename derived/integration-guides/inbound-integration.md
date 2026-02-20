# Inbound Integration -- Pushing Data INTO Salesforce

This guide covers all patterns and best practices for pushing data into Salesforce from external systems.

## Overview of Inbound Integration Patterns

Inbound integration refers to any process that creates, updates, or deletes records inside Salesforce from an external source. The choice of pattern depends on volume, latency requirements, data complexity, and the nature of the source system.

| Pattern | Volume | Latency | Complexity | Best For |
|---|---|---|---|---|
| REST API (single record) | Low | Real-time | Low | Single record CRUD from apps |
| Bulk API 2.0 | High | Batch | Medium | Mass data loading (10K+ records) |
| Composite API | Medium | Real-time | Medium | Related records in one call |
| Platform Events | Medium | Near real-time | Medium | Event-driven architectures |
| Change Data Capture (subscriber) | Medium | Near real-time | Medium | Reacting to external CDC streams |
| Salesforce Connect | Variable | Real-time (virtual) | High | Virtualizing external data |
| Web-to-Lead / Web-to-Case | Low | Near real-time | Low | Web form submissions |
| Email-to-Case | Low | Near real-time | Low | Email-based case creation |
| Data Loader | High | Batch | Low | Admin-driven bulk operations |

---

## REST API (Single Record CRUD)

The Salesforce REST API provides standard HTTP methods for creating, reading, updating, and deleting individual records.

### Endpoints

```
POST   /services/data/vXX.0/sobjects/{ObjectName}/              # Create
GET    /services/data/vXX.0/sobjects/{ObjectName}/{Id}           # Read
PATCH  /services/data/vXX.0/sobjects/{ObjectName}/{Id}           # Update
DELETE /services/data/vXX.0/sobjects/{ObjectName}/{Id}           # Delete
PATCH  /services/data/vXX.0/sobjects/{ObjectName}/{ExtIdField}/{ExtIdValue}  # Upsert
```

### Create Example

```http
POST /services/data/v59.0/sobjects/Account/ HTTP/1.1
Host: yourInstance.salesforce.com
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "Name": "Acme Corporation",
  "Industry": "Technology",
  "BillingCity": "San Francisco",
  "BillingState": "CA",
  "BillingCountry": "US"
}
```

### Response

```json
{
  "id": "001xx000003DGTIAA4",
  "success": true,
  "errors": []
}
```

### Upsert by External ID

Upsert operations use a custom External ID field to insert or update based on whether a matching record exists.

```http
PATCH /services/data/v59.0/sobjects/Account/External_ID__c/EXT-001 HTTP/1.1
Content-Type: application/json

{
  "Name": "Acme Corporation",
  "Industry": "Technology"
}
```

- Returns `201 Created` if a new record was inserted.
- Returns `200 OK` (with no body) if an existing record was updated.
- Returns `300 Multiple Choices` if more than one record matches the External ID (should not happen if the field is marked unique).

### When to Use

- Single record operations triggered by user actions or system events.
- Low to moderate volume (up to a few hundred records per minute).
- When immediate confirmation of success or failure is needed.

---

## Bulk API 2.0 (Batch Loading)

The Bulk API 2.0 is designed for loading large datasets (thousands to millions of records) asynchronously.

### Workflow

1. **Create a job** -- Specify the object, operation (insert, update, upsert, delete), and optionally the External ID field.
2. **Upload data** -- Send CSV data to the job's upload endpoint.
3. **Close the job** -- Signal that all data has been uploaded.
4. **Poll for status** -- Check the job status until it completes.
5. **Retrieve results** -- Download successful results, failed results, and unprocessed records.

### Create a Job

```http
POST /services/data/v59.0/jobs/ingest HTTP/1.1
Content-Type: application/json

{
  "object": "Account",
  "operation": "upsert",
  "externalIdFieldName": "External_ID__c",
  "contentType": "CSV",
  "lineEnding": "LF"
}
```

### Upload CSV Data

```http
PUT /services/data/v59.0/jobs/ingest/{jobId}/batches HTTP/1.1
Content-Type: text/csv

External_ID__c,Name,Industry,BillingCity
EXT-001,Acme Corporation,Technology,San Francisco
EXT-002,Globex Inc,Manufacturing,Chicago
EXT-003,Initech LLC,Technology,Austin
```

### Close the Job

```http
PATCH /services/data/v59.0/jobs/ingest/{jobId} HTTP/1.1
Content-Type: application/json

{
  "state": "UploadComplete"
}
```

### Check Job Status

```http
GET /services/data/v59.0/jobs/ingest/{jobId} HTTP/1.1
```

### Retrieve Results

```
GET /services/data/v59.0/jobs/ingest/{jobId}/successfulResults
GET /services/data/v59.0/jobs/ingest/{jobId}/failedResults
GET /services/data/v59.0/jobs/ingest/{jobId}/unprocessedrecords
```

### When to Use

- Loading more than 10,000 records at a time.
- Nightly or scheduled data syncs.
- Initial data migrations.
- Any scenario where throughput matters more than latency.

---

## Composite API (Related Records)

The Composite API allows you to execute multiple related operations in a single HTTP request, with the ability to reference the output of one sub-request in a subsequent sub-request.

### Composite Request

```http
POST /services/data/v59.0/composite HTTP/1.1
Content-Type: application/json

{
  "allOrNone": true,
  "compositeRequest": [
    {
      "method": "POST",
      "url": "/services/data/v59.0/sobjects/Account",
      "referenceId": "newAccount",
      "body": {
        "Name": "Acme Corporation",
        "Industry": "Technology"
      }
    },
    {
      "method": "POST",
      "url": "/services/data/v59.0/sobjects/Contact",
      "referenceId": "newContact",
      "body": {
        "FirstName": "John",
        "LastName": "Smith",
        "AccountId": "@{newAccount.id}"
      }
    },
    {
      "method": "POST",
      "url": "/services/data/v59.0/sobjects/Opportunity",
      "referenceId": "newOpportunity",
      "body": {
        "Name": "Acme Deal",
        "AccountId": "@{newAccount.id}",
        "StageName": "Prospecting",
        "CloseDate": "2026-06-30"
      }
    }
  ]
}
```

### Composite Limits

- Maximum 25 sub-requests per composite call.
- The `allOrNone` flag controls whether a failure in one sub-request rolls back all others.
- Reference IDs (`@{refId.field}`) allow chaining results between sub-requests.

### SObject Tree (Nested Create)

For creating a parent record with multiple children in a single call:

```http
POST /services/data/v59.0/composite/tree/Account HTTP/1.1
Content-Type: application/json

{
  "records": [
    {
      "attributes": {"type": "Account", "referenceId": "acc1"},
      "Name": "Acme Corporation",
      "Contacts": {
        "records": [
          {
            "attributes": {"type": "Contact", "referenceId": "con1"},
            "FirstName": "John",
            "LastName": "Smith"
          },
          {
            "attributes": {"type": "Contact", "referenceId": "con2"},
            "FirstName": "Jane",
            "LastName": "Doe"
          }
        ]
      }
    }
  ]
}
```

### When to Use

- Creating related records (parent + children) in a single transaction.
- Reducing the number of API calls to stay within rate limits.
- Scenarios requiring atomicity (`allOrNone: true`).

---

## Platform Events (Event-Driven)

Platform Events allow external systems to publish events that Salesforce subscribes to and processes via Apex triggers or Flows.

### Publishing an Event from External System

```http
POST /services/data/v59.0/sobjects/Order_Created__e/ HTTP/1.1
Content-Type: application/json

{
  "Order_Number__c": "ORD-12345",
  "Customer_Id__c": "CUST-001",
  "Total_Amount__c": 5000.00,
  "Order_Date__c": "2026-02-20"
}
```

### Key Characteristics

- Asynchronous processing -- the publisher does not wait for the subscriber to finish.
- At-least-once delivery guarantee.
- Events are retained for 72 hours (by default) for replay.
- Subscribers can be Apex triggers, Flows, or external CometD/gRPC clients.

### When to Use

- Event-driven architectures where systems should be loosely coupled.
- When the source system does not need to know the outcome of processing in Salesforce.
- High-frequency, low-payload events.

---

## Change Data Capture (CDC) -- Subscriber Role

When Salesforce subscribes to Change Data Capture events from an external source (via Platform Events or custom integration), it can react to data changes in other systems.

**Note**: Salesforce's native CDC feature publishes events about changes in Salesforce objects. For inbound purposes, you would typically publish Platform Events that represent external changes, then subscribe within Salesforce.

---

## Salesforce Connect (External Objects / OData)

Salesforce Connect allows Salesforce to access data stored outside Salesforce in real time without copying it into Salesforce.

### How It Works

- Define an External Data Source (OData 2.0, OData 4.0, or custom Apex adapter).
- Salesforce creates External Objects that map to external tables.
- Users and automation interact with External Objects as if they were native Salesforce objects.
- Data is fetched on demand -- no ETL required.

### Supported Protocols

| Protocol | Description |
|---|---|
| OData 2.0 | Widely supported, simpler feature set |
| OData 4.0 | Richer query capabilities, JSON format |
| Custom (Apex) | Apex Connector Framework for non-OData sources |
| Cross-org | Connect to another Salesforce org |

### When to Use

- Data lives in an external system and should not be duplicated.
- Real-time access to external data is required.
- External data volume is too large to copy into Salesforce.

---

## Web-to-Lead

Captures leads from HTML forms on external websites and creates Lead records in Salesforce.

### Setup

1. Navigate to Setup > Web-to-Lead.
2. Generate the HTML form.
3. Embed the form on your website.

### Key Fields

- `oid` -- Organization ID (required, hidden field).
- `first_name`, `last_name`, `email`, `company` -- Standard Lead fields.
- `retURL` -- Redirect URL after submission.

### Limitations

- Maximum 500 leads per day via Web-to-Lead.
- Limited to standard and custom Lead fields.
- No real-time error feedback to the submitter.

---

## Web-to-Case

Captures support cases from HTML forms on external websites and creates Case records in Salesforce.

### Setup

1. Navigate to Setup > Web-to-Case.
2. Generate the HTML form.
3. Embed the form on your website.

### Limitations

- Maximum 5,000 cases per day via Web-to-Case.
- Limited field support.
- No real-time error feedback to the submitter.

---

## Email-to-Case

Automatically creates Case records from incoming emails.

### Variants

| Variant | Description |
|---|---|
| On-Demand Email-to-Case | Email forwarded to a Salesforce-generated address; no behind-firewall agent needed |
| Email-to-Case Agent | Installed agent behind the firewall routes emails to Salesforce |

### Key Features

- Attachments are automatically linked to the Case.
- Email threading -- replies update the existing Case.
- Routing rules assign Cases to queues based on email address or content.

---

## Data Loading Tools

| Tool | Type | Best For |
|---|---|---|
| Data Loader | Desktop app | Admin-driven bulk insert, update, upsert, delete, export |
| Data Import Wizard | In-app | Simple imports of Accounts, Contacts, Leads, Solutions, Campaign Members |
| Workbench | Web-based | Developer testing, REST/Bulk API exploration |
| Dataloader.io | Cloud | Scheduled and automated data loads |
| Salesforce CLI (sf data import) | CLI | Developer-driven scripting and CI/CD |

---

## Authentication Requirements

All API-based inbound integrations require authentication. Salesforce supports multiple OAuth 2.0 flows.

### Recommended Flows

| Flow | Use Case |
|---|---|
| OAuth 2.0 Client Credentials | Server-to-server integrations (no user context) |
| OAuth 2.0 JWT Bearer | Server-to-server with pre-authorized user |
| OAuth 2.0 Web Server Flow | Interactive applications with user login |
| OAuth 2.0 Device Flow | Limited-input devices |
| Username-Password Flow | Legacy/testing only (not recommended for production) |

### Token Endpoint

```
POST https://login.salesforce.com/services/oauth2/token
```

For sandbox:

```
POST https://test.salesforce.com/services/oauth2/token
```

### Connected App Setup

1. Navigate to Setup > App Manager > New Connected App.
2. Enable OAuth Settings.
3. Select required OAuth Scopes (`api`, `refresh_token`, `full`).
4. Configure the callback URL.
5. Note the Consumer Key and Consumer Secret.

---

## Rate Limiting Considerations

### API Request Limits

API limits are per 24-hour rolling period and depend on the Salesforce edition and number of licenses.

| Edition | Base Limit | Per-License Addition |
|---|---|---|
| Enterprise | 100,000 | 1,000 per user license |
| Unlimited | 100,000 | 5,000 per user license |
| Performance | 100,000 | 5,000 per user license |

### Concurrent API Limits

- Maximum 25 concurrent long-running API requests.
- Maximum 5 concurrent Bulk API 2.0 query jobs.

### Rate Limit Headers

Every API response includes headers to help you track usage:

```
Sforce-Limit-Info: api-usage=500/100000
```

### Best Practices

- Monitor `Sforce-Limit-Info` headers in every response.
- Use Bulk API for high-volume operations to conserve REST API limits.
- Use Composite API to reduce the number of individual calls.
- Implement client-side throttling.

---

## Error Handling and Retry Patterns

### HTTP Error Codes

| Code | Meaning | Retry? |
|---|---|---|
| 400 | Bad Request (malformed payload) | No -- fix the request |
| 401 | Unauthorized (expired token) | Yes -- refresh token and retry |
| 403 | Forbidden (insufficient permissions) | No -- check permissions |
| 404 | Not Found (invalid ID or endpoint) | No -- verify resource exists |
| 409 | Conflict (record locked) | Yes -- retry after delay |
| 429 | Too Many Requests (rate limited) | Yes -- respect Retry-After header |
| 500 | Internal Server Error | Yes -- retry with backoff |
| 503 | Service Unavailable | Yes -- retry with backoff |

### Retry Strategy

```
retry_delay = min(base_delay * 2^attempt + random_jitter, max_delay)
```

Recommended parameters:
- `base_delay`: 1 second
- `max_delay`: 60 seconds
- `max_attempts`: 5
- `jitter`: random value between 0 and 1 second

### Idempotency

Use External ID upsert operations to ensure that retrying a failed request does not create duplicate records.

```
PATCH /services/data/v59.0/sobjects/Account/External_ID__c/EXT-001
```

If the record exists, it updates. If not, it creates. Either way, the result is the same regardless of how many times you call it.

---

## Idempotency with External IDs

### What Is an External ID?

An External ID is a custom field on a Salesforce object marked as "External ID" (and optionally "Unique"). It stores a unique identifier from an external system.

### Setting Up an External ID Field

1. Navigate to Setup > Object Manager > {Object} > Fields & Relationships.
2. Create a new custom field (Text or Number).
3. Check "External ID".
4. Check "Unique" (recommended to enforce uniqueness).

### Using External IDs in Integrations

| Operation | Benefit |
|---|---|
| Upsert by External ID | Idempotent create-or-update in one call |
| Lookup by External ID | Reference related records without knowing Salesforce IDs |
| Bulk upsert | Batch idempotent operations |

### Referencing Related Records by External ID

Instead of looking up a Salesforce ID for a parent record, you can reference it by External ID:

```json
{
  "FirstName": "John",
  "LastName": "Smith",
  "Account": {
    "External_ID__c": "EXT-001"
  }
}
```

This creates a Contact linked to the Account whose `External_ID__c` is `EXT-001`, without needing to know the Account's Salesforce ID.

---

## Data Transformation Best Practices

### Field Name Mapping

Use the CDM (Common Data Model) as an intermediary between source systems and Salesforce.

```
Source System (snake_case) --> CDM (snake_case) --> Salesforce (PascalCase)
```

Refer to the mapping files in `objects/<object>/mappings/` for bidirectional field mappings.

### Data Type Conversions

| Source Type | Salesforce Type | Conversion Notes |
|---|---|---|
| string | String | Direct mapping; respect max length |
| string | Picklist | Validate against allowed picklist values |
| integer | Double | Salesforce uses Double for all numeric fields |
| boolean | Boolean / Checkbox | Map truthy/falsy values to `true`/`false` |
| date string | Date | Convert to `YYYY-MM-DD` format |
| datetime string | DateTime | Convert to ISO 8601 format: `YYYY-MM-DDTHH:MM:SS.000Z` |
| string | Reference (Lookup) | Use Salesforce ID (18-char) or External ID |

### Null Handling

- To clear a field, explicitly set it to `null` in the JSON payload.
- Omitting a field from the payload leaves the existing value unchanged (on update).

### Picklist Value Validation

Before sending data, validate picklist values against the allowed values documented in `objects/<object>/validations/`. Sending an invalid picklist value results in a `400 Bad Request` error (unless the picklist is unrestricted).

---

## Recommended Approach Decision Tree

```
START: Need to push data into Salesforce?
  |
  +--> How many records?
        |
        +--> 1 record at a time
        |     |
        |     +--> Related records needed in same transaction?
        |           |
        |           +--> YES --> Composite API (allOrNone: true)
        |           |
        |           +--> NO --> REST API (single record CRUD)
        |
        +--> 2-25 related records
        |     |
        |     +--> Composite API or SObject Tree
        |
        +--> 25-2,000 records
        |     |
        |     +--> SObject Collections (up to 200 per call)
        |     |     or Composite API (up to 25 sub-requests)
        |
        +--> 2,000-10,000 records
        |     |
        |     +--> Bulk API 2.0 (single job, CSV upload)
        |
        +--> 10,000+ records
        |     |
        |     +--> Bulk API 2.0 (possibly multiple jobs)
        |
        +--> Event-driven / decoupled?
              |
              +--> YES --> Platform Events
              |
              +--> Virtual access (no copy)?
                    |
                    +--> YES --> Salesforce Connect (External Objects)
```

---

## Example: Creating Account + Contact + Opportunity in One Call

This example uses the Composite API to create an Account, then a Contact and an Opportunity linked to that Account, all in a single API call.

### Request

```http
POST /services/data/v59.0/composite HTTP/1.1
Host: yourInstance.salesforce.com
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "allOrNone": true,
  "compositeRequest": [
    {
      "method": "POST",
      "url": "/services/data/v59.0/sobjects/Account",
      "referenceId": "newAccount",
      "body": {
        "Name": "Acme Corporation",
        "Industry": "Technology",
        "BillingStreet": "123 Main St",
        "BillingCity": "San Francisco",
        "BillingState": "CA",
        "BillingPostalCode": "94105",
        "BillingCountry": "US",
        "Phone": "+14155551234",
        "Website": "https://www.acme.com",
        "External_ID__c": "EXT-ACME-001"
      }
    },
    {
      "method": "POST",
      "url": "/services/data/v59.0/sobjects/Contact",
      "referenceId": "newContact",
      "body": {
        "FirstName": "John",
        "LastName": "Smith",
        "Email": "john.smith@acme.com",
        "Phone": "+14155555678",
        "Title": "VP of Engineering",
        "AccountId": "@{newAccount.id}"
      }
    },
    {
      "method": "POST",
      "url": "/services/data/v59.0/sobjects/Opportunity",
      "referenceId": "newOpportunity",
      "body": {
        "Name": "Acme - Enterprise License",
        "AccountId": "@{newAccount.id}",
        "ContactId": "@{newContact.id}",
        "StageName": "Prospecting",
        "CloseDate": "2026-06-30",
        "Amount": 150000.00,
        "Type": "New Customer"
      }
    }
  ]
}
```

### Response

```json
{
  "compositeResponse": [
    {
      "body": {
        "id": "001xx000003DGTIAA4",
        "success": true,
        "errors": []
      },
      "httpHeaders": {},
      "httpStatusCode": 201,
      "referenceId": "newAccount"
    },
    {
      "body": {
        "id": "003xx000004WMEHAA4",
        "success": true,
        "errors": []
      },
      "httpHeaders": {},
      "httpStatusCode": 201,
      "referenceId": "newContact"
    },
    {
      "body": {
        "id": "006xx000001LKJHAA4",
        "success": true,
        "errors": []
      },
      "httpHeaders": {},
      "httpStatusCode": 201,
      "referenceId": "newOpportunity"
    }
  ]
}
```

### Key Points

- The `@{newAccount.id}` reference links the Contact and Opportunity to the newly created Account.
- The `allOrNone: true` flag ensures that if any sub-request fails, all changes are rolled back.
- This approach uses 1 API call instead of 3, helping conserve API limits.
- Each record could include an External ID for idempotent retry behavior.

---

## Related Resources

- [REST API Reference](../../api-reference/rest-api/)
- [Object Schemas](../../objects/)
- [CDM Schemas](../../common-data-model/)
- [Field Mappings](../../mappings/)
- [Error Recovery Guide](./error-recovery.md)
- [Real-Time vs Batch Guide](./real-time-vs-batch.md)

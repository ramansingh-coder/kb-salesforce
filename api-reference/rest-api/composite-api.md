# Salesforce Composite and Batch API

## Overview

The Composite API resources allow you to combine multiple operations into a single HTTP request, reducing the number of API calls and enabling transactional behavior. This is essential for performance optimization and maintaining data integrity across related operations.

---

## Composite API Resources Summary

| Resource | Endpoint | Max Subrequests | Dependencies | Transactional |
|----------|----------|-----------------|--------------|---------------|
| **Composite** | `/composite` | 25 | Yes (reference IDs) | Optional (`allOrNone`) |
| **Composite Batch** | `/composite/batch` | 25 | No (independent) | No |
| **Composite Graph** | `/composite/graph` | 500 (across graphs) | Yes (within graph) | Per graph (`allOrNone`) |
| **SObject Tree** | `/composite/tree/{Object}` | 200 records | Parent-child | Yes |
| **SObject Collections** | `/composite/sobjects` | 200 records | No | Optional (`allOrNone`) |

---

## Composite (POST /composite)

The Composite resource allows you to execute a series of REST API requests in a single call. Subrequests can reference the results of previous subrequests using reference IDs, enabling dependent operations.

### Endpoint

```
POST /services/data/vXX.0/composite
```

### Key Features

- Up to 25 subrequests per call
- Subrequests execute sequentially in order
- Reference IDs allow dependent requests (`@{refId.field}`)
- `allOrNone` flag for transactional behavior
- Supports GET, POST, PATCH, DELETE methods

### Request Structure

```json
{
  "allOrNone": true,
  "compositeRequest": [
    {
      "method": "POST|GET|PATCH|DELETE",
      "url": "/services/data/vXX.0/sobjects/{Object}/",
      "referenceId": "uniqueRefId",
      "body": { }
    }
  ]
}
```

### Example: Create Account and Related Contact

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/composite \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "allOrNone": true,
    "compositeRequest": [
      {
        "method": "POST",
        "url": "/services/data/v62.0/sobjects/Account/",
        "referenceId": "newAccount",
        "body": {
          "Name": "Acme Corporation",
          "Industry": "Technology",
          "Phone": "(555) 123-4567"
        }
      },
      {
        "method": "POST",
        "url": "/services/data/v62.0/sobjects/Contact/",
        "referenceId": "newContact",
        "body": {
          "FirstName": "Jane",
          "LastName": "Doe",
          "Email": "jane.doe@acme.com",
          "AccountId": "@{newAccount.id}"
        }
      },
      {
        "method": "POST",
        "url": "/services/data/v62.0/sobjects/Opportunity/",
        "referenceId": "newOpportunity",
        "body": {
          "Name": "Acme - Enterprise License",
          "AccountId": "@{newAccount.id}",
          "ContactId": "@{newContact.id}",
          "StageName": "Prospecting",
          "CloseDate": "2026-12-31",
          "Amount": 150000
        }
      }
    ]
  }'
```

### Successful Response

```json
{
  "compositeResponse": [
    {
      "body": {
        "id": "0015g00000AAAAAAA",
        "success": true,
        "errors": []
      },
      "httpHeaders": {
        "Location": "/services/data/v62.0/sobjects/Account/0015g00000AAAAAAA"
      },
      "httpStatusCode": 201,
      "referenceId": "newAccount"
    },
    {
      "body": {
        "id": "0035g00000BBBBBBB",
        "success": true,
        "errors": []
      },
      "httpHeaders": {
        "Location": "/services/data/v62.0/sobjects/Contact/0035g00000BBBBBBB"
      },
      "httpStatusCode": 201,
      "referenceId": "newContact"
    },
    {
      "body": {
        "id": "0065g00000CCCCCCC",
        "success": true,
        "errors": []
      },
      "httpHeaders": {
        "Location": "/services/data/v62.0/sobjects/Opportunity/0065g00000CCCCCCC"
      },
      "httpStatusCode": 201,
      "referenceId": "newOpportunity"
    }
  ]
}
```

### Example: Query Then Update

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/composite \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "allOrNone": false,
    "compositeRequest": [
      {
        "method": "GET",
        "url": "/services/data/v62.0/query/?q=SELECT+Id,Name+FROM+Account+WHERE+Name='\''Acme+Corporation'\''",
        "referenceId": "queryAccount"
      },
      {
        "method": "PATCH",
        "url": "/services/data/v62.0/sobjects/Account/@{queryAccount.records[0].Id}",
        "referenceId": "updateAccount",
        "body": {
          "Rating": "Hot",
          "Description": "Updated via Composite API"
        }
      }
    ]
  }'
```

### Reference ID Syntax

| Syntax | Description | Example |
|--------|-------------|---------|
| `@{refId.id}` | ID of created record | `@{newAccount.id}` |
| `@{refId.fieldName}` | Field value from response | `@{queryResult.records[0].Name}` |
| `@{refId.records[N].field}` | Nth record from query | `@{query.records[0].Id}` |

### allOrNone Behavior

| `allOrNone` | Behavior |
|-------------|----------|
| `true` | If any subrequest fails, all changes are rolled back |
| `false` | Each subrequest is independent; failures do not affect others |

---

## Composite Batch (POST /composite/batch)

The Composite Batch resource executes up to 25 independent subrequests in a single call. Unlike Composite, subrequests cannot reference each other.

### Endpoint

```
POST /services/data/vXX.0/composite/batch
```

### Key Features

- Up to 25 subrequests per call
- All subrequests are independent (no reference IDs)
- Subrequests may execute in any order
- No `allOrNone` support (each subrequest independent)
- Faster than Composite for independent operations

### Example: Multiple Independent Operations

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/composite/batch \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "batchRequests": [
      {
        "method": "GET",
        "url": "v62.0/sobjects/Account/0015g00000AAAAAAA"
      },
      {
        "method": "PATCH",
        "url": "v62.0/sobjects/Contact/0035g00000BBBBBBB",
        "richInput": {
          "Phone": "(555) 999-0000"
        }
      },
      {
        "method": "DELETE",
        "url": "v62.0/sobjects/Contact/0035g00000CCCCCCC"
      },
      {
        "method": "POST",
        "url": "v62.0/sobjects/Account/",
        "richInput": {
          "Name": "New Account",
          "Industry": "Finance"
        }
      }
    ]
  }'
```

### Response

```json
{
  "hasErrors": false,
  "results": [
    {
      "statusCode": 200,
      "result": {
        "attributes": { "type": "Account" },
        "Id": "0015g00000AAAAAAA",
        "Name": "Acme Corporation"
      }
    },
    {
      "statusCode": 204,
      "result": null
    },
    {
      "statusCode": 204,
      "result": null
    },
    {
      "statusCode": 201,
      "result": {
        "id": "0015g00000DDDDDDD",
        "success": true,
        "errors": []
      }
    }
  ]
}
```

> **Note**: In Composite Batch, URLs use a relative path starting with the version (e.g., `v62.0/sobjects/...`) rather than the full path.

---

## Composite Graph (POST /composite/graph)

Composite Graph allows you to define complex dependency graphs with multiple independent subgraphs. This is ideal for complex data models with multiple parent-child hierarchies.

### Endpoint

```
POST /services/data/vXX.0/composite/graph
```

### Key Features

- Multiple graphs in a single request
- Each graph can have its own `allOrNone` setting
- Up to 500 total subrequests across all graphs
- Reference IDs for dependencies within a graph
- Graphs are independent of each other

### Example: Two Independent Graph Operations

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/composite/graph \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "graphs": [
      {
        "graphId": "graph1",
        "compositeRequest": [
          {
            "method": "POST",
            "url": "/services/data/v62.0/sobjects/Account/",
            "referenceId": "acmeAccount",
            "body": {
              "Name": "Acme Corporation",
              "Industry": "Technology"
            }
          },
          {
            "method": "POST",
            "url": "/services/data/v62.0/sobjects/Contact/",
            "referenceId": "acmeContact",
            "body": {
              "FirstName": "Jane",
              "LastName": "Doe",
              "AccountId": "@{acmeAccount.id}"
            }
          }
        ]
      },
      {
        "graphId": "graph2",
        "compositeRequest": [
          {
            "method": "POST",
            "url": "/services/data/v62.0/sobjects/Account/",
            "referenceId": "betaAccount",
            "body": {
              "Name": "Beta Inc",
              "Industry": "Finance"
            }
          },
          {
            "method": "POST",
            "url": "/services/data/v62.0/sobjects/Contact/",
            "referenceId": "betaContact",
            "body": {
              "FirstName": "John",
              "LastName": "Smith",
              "AccountId": "@{betaAccount.id}"
            }
          }
        ]
      }
    ]
  }'
```

### Response

```json
{
  "graphs": [
    {
      "graphId": "graph1",
      "graphResponse": {
        "compositeResponse": [
          {
            "body": { "id": "0015g00000AAAAAAA", "success": true, "errors": [] },
            "httpStatusCode": 201,
            "referenceId": "acmeAccount"
          },
          {
            "body": { "id": "0035g00000BBBBBBB", "success": true, "errors": [] },
            "httpStatusCode": 201,
            "referenceId": "acmeContact"
          }
        ]
      },
      "isSuccessful": true
    },
    {
      "graphId": "graph2",
      "graphResponse": {
        "compositeResponse": [
          {
            "body": { "id": "0015g00000CCCCCCC", "success": true, "errors": [] },
            "httpStatusCode": 201,
            "referenceId": "betaAccount"
          },
          {
            "body": { "id": "0035g00000DDDDDDD", "success": true, "errors": [] },
            "httpStatusCode": 201,
            "referenceId": "betaContact"
          }
        ]
      },
      "isSuccessful": true
    }
  ]
}
```

---

## SObject Tree (POST /composite/tree/{ObjectName})

The SObject Tree resource creates a parent record and its child records in a single request. It preserves the parent-child relationship automatically.

### Endpoint

```
POST /services/data/vXX.0/composite/tree/{ObjectName}
```

### Key Features

- Create parent + children in one call
- Up to 200 total records
- Automatically sets relationship fields
- Fully transactional (all or nothing)
- Supports multiple levels of nesting

### Example: Create Account with Contacts and Opportunities

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/composite/tree/Account/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "records": [
      {
        "attributes": { "type": "Account", "referenceId": "acmeRef" },
        "Name": "Acme Corporation",
        "Industry": "Technology",
        "Phone": "(555) 123-4567",
        "Contacts": {
          "records": [
            {
              "attributes": { "type": "Contact", "referenceId": "contact1Ref" },
              "FirstName": "Jane",
              "LastName": "Doe",
              "Email": "jane.doe@acme.com",
              "Title": "VP Engineering"
            },
            {
              "attributes": { "type": "Contact", "referenceId": "contact2Ref" },
              "FirstName": "John",
              "LastName": "Smith",
              "Email": "john.smith@acme.com",
              "Title": "CEO"
            }
          ]
        },
        "Opportunities": {
          "records": [
            {
              "attributes": { "type": "Opportunity", "referenceId": "opp1Ref" },
              "Name": "Acme - Enterprise License",
              "StageName": "Prospecting",
              "CloseDate": "2026-12-31",
              "Amount": 150000
            }
          ]
        }
      }
    ]
  }'
```

### Response

```json
{
  "hasErrors": false,
  "results": [
    { "referenceId": "acmeRef", "id": "0015g00000AAAAAAA" },
    { "referenceId": "contact1Ref", "id": "0035g00000BBBBBBB" },
    { "referenceId": "contact2Ref", "id": "0035g00000CCCCCCC" },
    { "referenceId": "opp1Ref", "id": "0065g00000DDDDDDD" }
  ]
}
```

### Multiple Parent Records

You can create multiple parent records (each with children) in the same request:

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/composite/tree/Account/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "records": [
      {
        "attributes": { "type": "Account", "referenceId": "acct1" },
        "Name": "Account One",
        "Contacts": {
          "records": [
            {
              "attributes": { "type": "Contact", "referenceId": "con1" },
              "LastName": "Contact One"
            }
          ]
        }
      },
      {
        "attributes": { "type": "Account", "referenceId": "acct2" },
        "Name": "Account Two",
        "Contacts": {
          "records": [
            {
              "attributes": { "type": "Contact", "referenceId": "con2" },
              "LastName": "Contact Two"
            }
          ]
        }
      }
    ]
  }'
```

---

## SObject Collections

SObject Collections allow you to perform the same operation (create, update, upsert, or delete) on multiple records of potentially different object types in a single request.

### Create Multiple Records

```
POST /services/data/vXX.0/composite/sobjects
```

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/composite/sobjects \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "allOrNone": false,
    "records": [
      {
        "attributes": { "type": "Account" },
        "Name": "Alpha Corp",
        "Industry": "Technology"
      },
      {
        "attributes": { "type": "Account" },
        "Name": "Beta Inc",
        "Industry": "Finance"
      },
      {
        "attributes": { "type": "Contact" },
        "FirstName": "Jane",
        "LastName": "Doe",
        "Email": "jane@example.com"
      }
    ]
  }'
```

### Response

```json
[
  { "id": "0015g00000AAAAAAA", "success": true, "errors": [] },
  { "id": "0015g00000BBBBBBB", "success": true, "errors": [] },
  { "id": "0035g00000CCCCCCC", "success": true, "errors": [] }
]
```

### Update Multiple Records

```
PATCH /services/data/vXX.0/composite/sobjects
```

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/composite/sobjects \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "allOrNone": false,
    "records": [
      {
        "attributes": { "type": "Account" },
        "id": "0015g00000AAAAAAA",
        "Rating": "Hot"
      },
      {
        "attributes": { "type": "Account" },
        "id": "0015g00000BBBBBBB",
        "Rating": "Warm"
      }
    ]
  }'
```

### Upsert Multiple Records by External ID

```
PATCH /services/data/vXX.0/composite/sobjects/{ObjectName}/{ExternalIdField}
```

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/composite/sobjects/Account/External_Id__c \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "allOrNone": false,
    "records": [
      {
        "attributes": { "type": "Account" },
        "External_Id__c": "EXT-001",
        "Name": "Acme Corp Updated",
        "Industry": "Software"
      },
      {
        "attributes": { "type": "Account" },
        "External_Id__c": "EXT-002",
        "Name": "Beta Inc Updated",
        "Industry": "Consulting"
      }
    ]
  }'
```

### Delete Multiple Records

```
DELETE /services/data/vXX.0/composite/sobjects?ids=id1,id2,id3&allOrNone=false
```

```bash
curl -X DELETE "https://yourinstance.my.salesforce.com/services/data/v62.0/composite/sobjects?ids=0015g00000AAAAAAA,0015g00000BBBBBBB,0015g00000CCCCCCC&allOrNone=false" \
  -H "Authorization: Bearer $TOKEN"
```

### Retrieve Multiple Records

```
GET /services/data/vXX.0/composite/sobjects/{ObjectName}?ids=id1,id2&fields=Field1,Field2
```

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/composite/sobjects/Account?ids=0015g00000AAAAAAA,0015g00000BBBBBBB&fields=Name,Industry,Phone" \
  -H "Authorization: Bearer $TOKEN"
```

---

## When to Use Which

### Decision Guide

| Scenario | Best Resource | Why |
|----------|--------------|-----|
| Create parent + children together | **SObject Tree** | Single call, auto-relationships |
| Create/update many records (same operation) | **SObject Collections** | Up to 200 records, simple API |
| Sequential dependent operations | **Composite** | Reference IDs, allOrNone |
| Multiple independent operations | **Composite Batch** | Parallel, independent |
| Complex multi-object dependency graph | **Composite Graph** | Multiple graphs, 500 subrequests |
| Bulk data loading (> 200 records) | **Bulk API 2.0** | Async, CSV, millions of records |

### Performance Comparison

| Resource | API Calls | Records per Call | Latency |
|----------|-----------|-----------------|---------|
| Individual REST | 1 per record | 1 | Low |
| SObject Collections | 1 per 200 records | 200 | Medium |
| Composite | 1 per 25 operations | Varies | Medium |
| Composite Batch | 1 per 25 operations | Varies | Medium |
| Composite Graph | 1 per 500 operations | Varies | Medium-High |
| Bulk API 2.0 | ~3-5 per job | Millions | High (async) |

### Common Patterns

#### Pattern 1: Create Account with Contact and Opportunity (Transactional)

Use **Composite** with `allOrNone: true`:

```json
{
  "allOrNone": true,
  "compositeRequest": [
    { "method": "POST", "url": "...Account/", "referenceId": "acct", "body": { "Name": "New Corp" } },
    { "method": "POST", "url": "...Contact/", "referenceId": "con", "body": { "LastName": "Doe", "AccountId": "@{acct.id}" } },
    { "method": "POST", "url": "...Opportunity/", "referenceId": "opp", "body": { "Name": "Deal", "AccountId": "@{acct.id}", "StageName": "Prospecting", "CloseDate": "2026-12-31" } }
  ]
}
```

#### Pattern 2: Batch Update Unrelated Records

Use **SObject Collections**:

```json
{
  "allOrNone": false,
  "records": [
    { "attributes": { "type": "Account" }, "id": "001...", "Rating": "Hot" },
    { "attributes": { "type": "Contact" }, "id": "003...", "Title": "CTO" },
    { "attributes": { "type": "Opportunity" }, "id": "006...", "StageName": "Closed Won" }
  ]
}
```

#### Pattern 3: Seed Data (Multiple Accounts with Contacts)

Use **SObject Tree** or **Composite Graph** depending on complexity.

#### Pattern 4: Read Multiple Records Efficiently

Use **Composite Batch** for mixed object reads or **SObject Collections Retrieve** for same object reads.

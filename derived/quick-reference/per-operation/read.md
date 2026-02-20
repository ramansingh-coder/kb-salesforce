# READ Operation -- Quick Reference

## HTTP Method and Endpoint

### Single Record by ID

```
GET /services/data/vXX.0/sobjects/{ObjectName}/{recordId}
```

### Specific Fields Only

```
GET /services/data/vXX.0/sobjects/{ObjectName}/{recordId}?fields=Field1,Field2,Field3
```

**Base URL:** `https://{instance}.my.salesforce.com`

---

## Required Headers

| Header | Value | Required |
|--------|-------|----------|
| `Authorization` | `Bearer {access_token}` | Yes |
| `Accept` | `application/json` | Optional (JSON is default) |
| `If-Modified-Since` | RFC 2822 date | Optional (conditional GET) |

---

## Request Format

GET requests have no request body. Parameters are passed via URL path and query string.

---

## Response Format

### Success (HTTP 200 OK)

```json
{
  "attributes": {
    "type": "Account",
    "url": "/services/data/v62.0/sobjects/Account/001xx000003ABCDEF"
  },
  "Id": "001xx000003ABCDEF",
  "Name": "Acme Corporation",
  "Industry": "Technology",
  "Phone": "(555) 123-4567",
  "CreatedDate": "2026-01-15T10:30:00.000+0000",
  "LastModifiedDate": "2026-02-01T14:22:00.000+0000"
}
```

### Error (HTTP 404 Not Found)

```json
[
  {
    "message": "Provided external ID field does not exist or is not accessible: 001xx000003INVALID",
    "errorCode": "NOT_FOUND"
  }
]
```

---

## Examples

### Read an Account

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/001xx000003ABCDEF \
  -H "Authorization: Bearer $TOKEN"
```

### Read Specific Account Fields

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/001xx000003ABCDEF?fields=Name,Industry,Phone,Website" \
  -H "Authorization: Bearer $TOKEN"
```

### Read a Contact (with Parent Account Fields)

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Contact/003xx000004YYYYYY?fields=FirstName,LastName,Email,Account.Name,Account.Industry" \
  -H "Authorization: Bearer $TOKEN"
```

### Read an Opportunity

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Opportunity/006xx000005ZZZZZZ \
  -H "Authorization: Bearer $TOKEN"
```

### Read Specific Opportunity Fields

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Opportunity/006xx000005ZZZZZZ?fields=Name,StageName,Amount,CloseDate,Account.Name" \
  -H "Authorization: Bearer $TOKEN"
```

---

## SObject Collections (Batch Read)

Read up to 800 records by ID in a single API call:

```
GET /services/data/vXX.0/composite/sobjects/{ObjectName}?ids=Id1,Id2,Id3&fields=Field1,Field2
```

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/composite/sobjects/Account?ids=001xx1,001xx2,001xx3&fields=Id,Name,Industry" \
  -H "Authorization: Bearer $TOKEN"
```

**Response:**

```json
[
  {
    "attributes": {"type": "Account", "url": "..."},
    "Id": "001xx1",
    "Name": "Acme Corporation",
    "Industry": "Technology"
  },
  {
    "attributes": {"type": "Account", "url": "..."},
    "Id": "001xx2",
    "Name": "Global Industries",
    "Industry": "Manufacturing"
  }
]
```

---

## Read by External ID

Retrieve a record by its External ID value instead of the Salesforce ID:

```
GET /services/data/vXX.0/sobjects/{ObjectName}/{ExternalIdField}/{ExternalIdValue}
```

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/External_Id__c/EXT-001 \
  -H "Authorization: Bearer $TOKEN"
```

---

## Conditional Read (If-Modified-Since)

Avoid fetching unchanged records by using the `If-Modified-Since` header:

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/001xx000003ABCDEF \
  -H "Authorization: Bearer $TOKEN" \
  -H "If-Modified-Since: Thu, 01 Jan 2026 00:00:00 GMT"
```

- Returns **200 OK** with the record if modified since the specified date.
- Returns **304 Not Modified** with an empty body if the record has not changed.

---

## Object Describe (Metadata)

Read the metadata (fields, types, picklist values) for an object:

### Basic Describe

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/ \
  -H "Authorization: Bearer $TOKEN"
```

### Full Describe

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/describe \
  -H "Authorization: Bearer $TOKEN"
```

Returns all fields, picklist values, record types, child relationships, and layout URLs.

---

## Error Handling Tips

| Error Code | Cause | Solution |
|------------|-------|----------|
| `NOT_FOUND` | Record ID does not exist or is inaccessible | Verify the ID and user permissions |
| `MALFORMED_ID` | Invalid ID format | Ensure the ID is 15 or 18 characters |
| `INVALID_FIELD` | Requested field does not exist | Check field API names via describe |
| `INVALID_SESSION_ID` | Expired or invalid access token | Refresh the token and retry |
| `INSUFFICIENT_ACCESS_OR_SHARE` | User lacks access to the record | Check sharing rules and profile permissions |

### Performance Tips

- Use the `fields` query parameter to retrieve only the fields you need. This reduces response size and improves performance.
- Use `If-Modified-Since` for polling scenarios to reduce unnecessary data transfer.
- For reading multiple records, use SObject Collections (batch read) or SOQL queries instead of individual GET requests.
- Use the `Sforce-Query-Options: batchSize=200` header to control pagination batch sizes for queries.

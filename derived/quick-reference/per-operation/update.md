# UPDATE Operation -- Quick Reference

## HTTP Method and Endpoint

### Update by Salesforce ID

```
PATCH /services/data/vXX.0/sobjects/{ObjectName}/{recordId}
```

### Upsert by External ID (Insert or Update)

```
PATCH /services/data/vXX.0/sobjects/{ObjectName}/{ExternalIdField}/{ExternalIdValue}
```

**Base URL:** `https://{instance}.my.salesforce.com`

---

## Required Headers

| Header | Value | Required |
|--------|-------|----------|
| `Authorization` | `Bearer {access_token}` | Yes |
| `Content-Type` | `application/json` | Yes |
| `If-Unmodified-Since` | RFC 2822 date | Optional (conditional update) |

---

## Request Format

Send a JSON object containing only the fields you want to change. Fields not included in the request body retain their existing values.

```json
{
  "FieldToUpdate1": "new_value1",
  "FieldToUpdate2": "new_value2"
}
```

**Important:** Do NOT include the `Id` field in the request body. The record ID is specified in the URL path.

---

## Response Format

### Success (HTTP 204 No Content)

A successful update returns HTTP 204 with an empty response body.

### Upsert Success -- Record Created (HTTP 201 Created)

```json
{
  "id": "001xx000003ABCDEF",
  "success": true,
  "errors": [],
  "created": true
}
```

### Upsert Success -- Record Updated (HTTP 200 OK)

```json
{
  "id": "001xx000003ABCDEF",
  "success": true,
  "errors": [],
  "created": false
}
```

### Error (HTTP 400 Bad Request)

```json
[
  {
    "message": "Amount is required when Stage is Closed Won",
    "errorCode": "FIELD_CUSTOM_VALIDATION_EXCEPTION",
    "fields": ["Amount"]
  }
]
```

---

## Examples

### Update an Account

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/001xx000003ABCDEF \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "Industry": "Software",
    "NumberOfEmployees": 500,
    "AnnualRevenue": 50000000,
    "Rating": "Hot"
  }'
```

### Update a Contact

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Contact/003xx000004YYYYYY \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "Title": "CTO",
    "Phone": "(555) 111-2222",
    "Department": "Engineering"
  }'
```

### Update an Opportunity

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Opportunity/006xx000005ZZZZZZ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "StageName": "Closed Won",
    "Probability": 100,
    "Amount": 175000.00,
    "NextStep": "Contract signed, begin onboarding"
  }'
```

---

## Upsert by External ID

Insert a new record or update an existing one based on an External ID field value:

### Upsert an Account

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/External_Id__c/EXT-001 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Acme Corporation",
    "Industry": "Technology",
    "Phone": "(555) 123-4567"
  }'
```

### Upsert a Contact with Relationship by External ID

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Contact/External_Id__c/CEXT-001 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "FirstName": "Jane",
    "LastName": "Doe",
    "Email": "jane.doe@acme.com",
    "Account": {
      "External_Id__c": "EXT-001"
    }
  }'
```

---

## SObject Collections (Batch Update)

Update up to 200 records in a single API call:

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
        "attributes": {"type": "Account"},
        "id": "001xx000003AAAA",
        "Industry": "Software"
      },
      {
        "attributes": {"type": "Account"},
        "id": "001xx000003BBBB",
        "Rating": "Hot"
      }
    ]
  }'
```

**Response:**

```json
[
  { "id": "001xx000003AAAA", "success": true, "errors": [] },
  { "id": "001xx000003BBBB", "success": true, "errors": [] }
]
```

**Note:** Each record in the `records` array must include the `id` field for updates.

---

## Null Field Values

To clear a field (set to null), pass the field with a `null` value:

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/001xx000003ABCDEF \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "Phone": null,
    "Description": null
  }'
```

---

## Error Handling Tips

| Error Code | Cause | Solution |
|------------|-------|----------|
| `ENTITY_IS_DELETED` | Record is in the Recycle Bin | Undelete or use a valid record ID |
| `ENTITY_IS_LOCKED` | Record locked by approval process | Wait for approval or unlock via API |
| `UNABLE_TO_LOCK_ROW` | Concurrent update on the same record | Retry with exponential backoff |
| `FIELD_CUSTOM_VALIDATION_EXCEPTION` | Validation rule failure | Ensure data meets all validation rules |
| `INVALID_FIELD_FOR_INSERT_UPDATE` | Field is not updateable | Check field describe (`updateable: true`) |
| `INVALID_CROSS_REFERENCE_KEY` | Lookup references a nonexistent record | Verify referenced record exists |
| `MALFORMED_ID` | Invalid ID format | Ensure IDs are 15 or 18 characters |
| `DUPLICATE_VALUE` | Duplicate on unique/External ID field | Check for existing records with the same value |

### Checking Updateable Fields

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/describe \
  -H "Authorization: Bearer $TOKEN" \
  | jq '.fields[] | select(.updateable == true) | {name: .name, label: .label, type: .type}'
```

### Conditional Update (Optimistic Locking)

Use the `If-Unmodified-Since` header to prevent overwriting changes made by other users:

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/001xx000003ABCDEF \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -H "If-Unmodified-Since: Thu, 01 Feb 2026 14:00:00 GMT" \
  -d '{"Industry": "Software"}'
```

Returns **412 Precondition Failed** if the record was modified after the specified date.

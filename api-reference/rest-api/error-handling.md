# Salesforce REST API Error Handling

## Overview

Understanding Salesforce error responses is essential for building robust integrations. This guide covers HTTP status codes, Salesforce-specific error codes, error response formats, rate limiting, and retry strategies.

---

## HTTP Status Codes

### Success Codes

| Status Code | Meaning | When Returned |
|-------------|---------|---------------|
| **200 OK** | Request succeeded | GET requests, SOQL queries, upsert (record updated) |
| **201 Created** | Resource created | POST create, upsert (record created) |
| **204 No Content** | Success with no body | PATCH update, DELETE |

### Client Error Codes

| Status Code | Meaning | Common Cause |
|-------------|---------|--------------|
| **400 Bad Request** | Invalid request | Malformed JSON, invalid field values, validation rule failure |
| **401 Unauthorized** | Authentication failure | Expired/invalid access token, revoked session |
| **403 Forbidden** | Access denied | Insufficient permissions, IP restrictions, API not enabled |
| **404 Not Found** | Resource not found | Invalid object type, deleted record, wrong ID |
| **405 Method Not Allowed** | Wrong HTTP method | Using POST where PATCH is required, or vice versa |
| **409 Conflict** | Resource conflict | Concurrent modification conflict |
| **414 URI Too Long** | URL exceeds limit | SOQL query too long in URL (use POST for long queries) |
| **415 Unsupported Media Type** | Wrong Content-Type | Missing or incorrect Content-Type header |

### Server Error Codes

| Status Code | Meaning | Common Cause |
|-------------|---------|--------------|
| **500 Internal Server Error** | Server error | Salesforce internal error, unhandled Apex exception |
| **502 Bad Gateway** | Gateway error | Salesforce infrastructure issue |
| **503 Service Unavailable** | Service down | Salesforce maintenance, system overload |

---

## Error Response Format

### Standard REST API Error Response

All REST API errors return a JSON array of error objects:

```json
[
  {
    "message": "Human-readable error description",
    "errorCode": "SALESFORCE_ERROR_CODE",
    "fields": ["FieldName1", "FieldName2"]
  }
]
```

### Single Error Example

```json
[
  {
    "message": "Required fields are missing: [Name]",
    "errorCode": "REQUIRED_FIELD_MISSING",
    "fields": ["Name"]
  }
]
```

### Multiple Errors Example

```json
[
  {
    "message": "Required fields are missing: [Name]",
    "errorCode": "REQUIRED_FIELD_MISSING",
    "fields": ["Name"]
  },
  {
    "message": "Industry: bad value for restricted picklist field: InvalidValue",
    "errorCode": "INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST",
    "fields": ["Industry"]
  }
]
```

### Query Error Response

```json
[
  {
    "message": "SELECT Id, InvalidField FROM Account\n                ^\nERROR at Row:1:Column:12\nNo such column 'InvalidField' on entity 'Account'. If you are attempting to use a custom field, be sure to append the '__c' after the custom field name.",
    "errorCode": "INVALID_FIELD"
  }
]
```

### Composite API Error Response

Composite API wraps each subrequest's response:

```json
{
  "compositeResponse": [
    {
      "body": {
        "id": "0015g00000AAAAAAA",
        "success": true,
        "errors": []
      },
      "httpStatusCode": 201,
      "referenceId": "newAccount"
    },
    {
      "body": [
        {
          "message": "Required fields are missing: [LastName]",
          "errorCode": "REQUIRED_FIELD_MISSING",
          "fields": ["LastName"]
        }
      ],
      "httpStatusCode": 400,
      "referenceId": "newContact"
    }
  ]
}
```

### SObject Collections Error Response

```json
[
  {
    "id": "0015g00000AAAAAAA",
    "success": true,
    "errors": []
  },
  {
    "id": null,
    "success": false,
    "errors": [
      {
        "statusCode": "REQUIRED_FIELD_MISSING",
        "message": "Required fields are missing: [Name]",
        "fields": ["Name"]
      }
    ]
  }
]
```

---

## Salesforce Error Codes

### Data Validation Errors

| Error Code | Description | Common Cause |
|------------|-------------|--------------|
| `REQUIRED_FIELD_MISSING` | A required field has no value | Creating/updating without required fields |
| `FIELD_CUSTOM_VALIDATION_EXCEPTION` | Custom validation rule failure | Data does not meet validation rule criteria |
| `INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST` | Invalid picklist value | Using a value not in a restricted picklist |
| `STRING_TOO_LONG` | Field value exceeds max length | Text value longer than field definition allows |
| `NUMBER_OUTSIDE_VALID_RANGE` | Number out of range | Value exceeds precision/scale limits |
| `INVALID_EMAIL_ADDRESS` | Malformed email | Email field has invalid format |
| `FIELD_FILTER_VALIDATION_EXCEPTION` | Lookup filter violation | Referenced record does not meet lookup filter |
| `TRANSFER_REQUIRES_READ` | Missing read permission | User lacks read access to transfer record |

### ID and Reference Errors

| Error Code | Description | Common Cause |
|------------|-------------|--------------|
| `MALFORMED_ID` | Invalid Salesforce ID format | ID is not 15 or 18 characters, or wrong format |
| `INVALID_ID_FIELD` | ID field value invalid | Incorrect ID in a lookup/reference field |
| `INVALID_CROSS_REFERENCE_KEY` | Referenced record not found | Parent/lookup record does not exist or not accessible |
| `INVALID_FIELD` | Field does not exist | Typo in field API name, field not on object |
| `INVALID_TYPE` | Object does not exist | Typo in object API name |

### DML Operation Errors

| Error Code | Description | Common Cause |
|------------|-------------|--------------|
| `DUPLICATE_VALUE` | Unique constraint violation | Duplicate value on unique field or external ID |
| `ENTITY_IS_DELETED` | Record is deleted | Operating on a record in the Recycle Bin |
| `ENTITY_IS_ARCHIVED` | Record is archived | Operating on an archived record |
| `ENTITY_IS_LOCKED` | Record is locked | Record locked by approval process |
| `CANNOT_INSERT_UPDATE_ACTIVATE_ENTITY` | Trigger failure | Apex trigger threw an unhandled exception |
| `UNABLE_TO_LOCK_ROW` | Row lock contention | Concurrent updates to the same record |
| `DELETE_FAILED` | Delete operation failed | Foreign key constraint, sharing rules, etc. |
| `UNDELETE_FAILED` | Undelete operation failed | Record cannot be restored |

### Access and Permission Errors

| Error Code | Description | Common Cause |
|------------|-------------|--------------|
| `INSUFFICIENT_ACCESS_OR_SHARE` | No access to record | Sharing rules prevent access |
| `INSUFFICIENT_ACCESS_ON_CROSS_REFERENCE_ENTITY` | No access to related record | Cannot access parent/lookup record |
| `INVALID_OPERATION_WITH_EXPIRED_PASSWORD` | Password expired | User's password has expired |
| `CANNOT_EXECUTE_FLOW_TRIGGER` | Flow trigger error | Auto-launched flow failed |

### Session and Authentication Errors

| Error Code | Description | Common Cause |
|------------|-------------|--------------|
| `INVALID_SESSION_ID` | Session expired/invalid | Access token expired or was revoked |
| `REQUEST_LIMIT_EXCEEDED` | API limit reached | Exceeded 24-hour API call limit |
| `INVALID_AUTH_HEADER` | Bad Authorization header | Malformed or missing Bearer token |

### Query Errors

| Error Code | Description | Common Cause |
|------------|-------------|--------------|
| `INVALID_FIELD` | Field not found in query | Misspelled field name in SOQL/SOSL |
| `MALFORMED_QUERY` | Invalid SOQL syntax | Syntax error in SOQL query |
| `INVALID_QUERY_FILTER_OPERATOR` | Bad filter operator | Using unsupported operator for field type |
| `QUERY_TIMEOUT` | Query timed out | Query is too complex or returns too many records |
| `INVALID_REPLICATION_DATE` | Invalid date in query | Date literal or format error |

### Miscellaneous Errors

| Error Code | Description | Common Cause |
|------------|-------------|--------------|
| `INVALID_OPERATION` | Operation not allowed | Performing unsupported operation on object |
| `JSON_PARSER_ERROR` | Malformed JSON | Invalid JSON in request body |
| `LIMIT_EXCEEDED` | Governor limit exceeded | SOQL queries, DML rows, or other limits exceeded |
| `STORAGE_LIMIT_EXCEEDED` | Data storage full | Org has reached storage capacity |
| `API_CURRENTLY_DISABLED` | API access disabled | API access not enabled for org or user |
| `API_DISABLED_FOR_ORG` | API not available | Org edition does not include API access |
| `REQUEST_RUNNING_TOO_LONG` | Timeout | Request exceeded maximum processing time |
| `PROCESSING_HALTED` | Processing stopped | Related to allOrNone=true, earlier error caused halt |

---

## Rate Limiting

### API Call Limits (Per 24-Hour Period)

API call limits depend on your Salesforce edition and number of licenses:

| Edition | Base Limit | Per User License |
|---------|-----------|-----------------|
| Developer Edition | 15,000 | N/A |
| Enterprise Edition | 1,000 per license | Minimum 15,000 |
| Unlimited Edition | 5,000 per license | Minimum 15,000 |
| Performance Edition | 5,000 per license | Minimum 15,000 |

**Formula**: Total Limit = Base per license x Number of licenses (minimum 15,000)

### Checking Remaining API Calls

Check the `Sforce-Limit-Info` response header:

```
Sforce-Limit-Info: api-usage=45/15000
```

This shows 45 calls used out of 15,000 available.

You can also query limits programmatically:

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/limits \
  -H "Authorization: Bearer $TOKEN"
```

Response (abbreviated):

```json
{
  "DailyApiRequests": {
    "Max": 15000,
    "Remaining": 14955
  },
  "DailyBulkApiRequests": {
    "Max": 15000,
    "Remaining": 15000
  },
  "ConcurrentAsyncGetReportInstances": {
    "Max": 200,
    "Remaining": 200
  }
}
```

### Concurrent Call Limits

| Limit | Value |
|-------|-------|
| Concurrent API requests (long-running) | 25 |
| Concurrent Bulk API jobs | 12,500 |
| Concurrent Bulk API query jobs | 5 |

### Rate Limit Error Response

When you exceed API limits:

```
HTTP/1.1 403 Forbidden
```

```json
[
  {
    "message": "Request limit exceeded. Total requests: 15001, limit: 15000",
    "errorCode": "REQUEST_LIMIT_EXCEEDED"
  }
]
```

---

## Retry Strategies

### Exponential Backoff

For transient errors (500, 502, 503, `UNABLE_TO_LOCK_ROW`), use exponential backoff:

```
Attempt 1: Wait 1 second
Attempt 2: Wait 2 seconds
Attempt 3: Wait 4 seconds
Attempt 4: Wait 8 seconds
Attempt 5: Wait 16 seconds
(max 5 retries or 30 second max wait)
```

Add jitter (random delay) to prevent thundering herd:

```
Wait = min(max_wait, base_wait * 2^attempt) + random(0, 1000ms)
```

### Retry Decision Matrix

| Error Code / Status | Retry? | Strategy |
|---------------------|--------|----------|
| 200, 201, 204 | No | Success |
| 400 Bad Request | No | Fix request data |
| 401 Unauthorized | Once | Refresh token, then retry |
| 403 Forbidden | No | Check permissions (unless rate limit, then wait) |
| 403 `REQUEST_LIMIT_EXCEEDED` | Wait | Wait until limit resets (check `Sforce-Limit-Info`) |
| 404 Not Found | No | Verify resource exists |
| 409 Conflict | Yes | Retry with backoff |
| 500 Internal Server Error | Yes | Retry with exponential backoff |
| 502 Bad Gateway | Yes | Retry with exponential backoff |
| 503 Service Unavailable | Yes | Retry with exponential backoff |
| `UNABLE_TO_LOCK_ROW` | Yes | Retry with exponential backoff |
| `INVALID_SESSION_ID` | Once | Refresh token, then retry |
| `QUERY_TIMEOUT` | Maybe | Simplify query, add filters |
| `REQUEST_RUNNING_TOO_LONG` | Maybe | Break into smaller operations |

### Example: Retry Logic (Bash)

```bash
#!/bin/bash
MAX_RETRIES=5
RETRY_COUNT=0
BASE_WAIT=1

while [ $RETRY_COUNT -lt $MAX_RETRIES ]; do
  RESPONSE=$(curl -s -w "\n%{http_code}" -X GET \
    "https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/0015g00000AAAAAAA" \
    -H "Authorization: Bearer $TOKEN")

  HTTP_CODE=$(echo "$RESPONSE" | tail -1)
  BODY=$(echo "$RESPONSE" | head -n -1)

  if [ "$HTTP_CODE" -eq 200 ] || [ "$HTTP_CODE" -eq 201 ] || [ "$HTTP_CODE" -eq 204 ]; then
    echo "Success: $BODY"
    break
  elif [ "$HTTP_CODE" -eq 401 ]; then
    echo "Token expired, refreshing..."
    # Refresh token logic here
    TOKEN=$(refresh_access_token)
  elif [ "$HTTP_CODE" -ge 500 ]; then
    WAIT=$((BASE_WAIT * (2 ** RETRY_COUNT)))
    JITTER=$((RANDOM % 1000))
    TOTAL_WAIT=$(echo "$WAIT + $JITTER / 1000" | bc -l)
    echo "Server error ($HTTP_CODE). Retrying in ${WAIT}s (attempt $((RETRY_COUNT + 1))/$MAX_RETRIES)..."
    sleep $WAIT
    RETRY_COUNT=$((RETRY_COUNT + 1))
  else
    echo "Non-retryable error ($HTTP_CODE): $BODY"
    break
  fi
done

if [ $RETRY_COUNT -eq $MAX_RETRIES ]; then
  echo "Max retries exceeded."
fi
```

---

## Common Error Scenarios and Solutions

### Scenario 1: Creating a Record with Missing Required Fields

**Request**:
```bash
curl -X POST .../sobjects/Account/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "Industry": "Technology"
  }'
```

**Error Response (400)**:
```json
[
  {
    "message": "Required fields are missing: [Name]",
    "errorCode": "REQUIRED_FIELD_MISSING",
    "fields": ["Name"]
  }
]
```

**Solution**: Include all required fields. Check the object's describe to find required fields:
```bash
curl .../sobjects/Account/describe | jq '.fields[] | select(.nillable == false and .createable == true) | .name'
```

### Scenario 2: Invalid ID in Lookup Field

**Request**:
```bash
curl -X POST .../sobjects/Contact/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "LastName": "Doe",
    "AccountId": "INVALID_ID"
  }'
```

**Error Response (400)**:
```json
[
  {
    "message": "Account ID: id value of incorrect type: INVALID_ID",
    "errorCode": "MALFORMED_ID",
    "fields": ["AccountId"]
  }
]
```

**Solution**: Ensure the ID is a valid 15 or 18-character Salesforce ID.

### Scenario 3: Expired Access Token

**Request**:
```bash
curl .../sobjects/Account/ \
  -H "Authorization: Bearer EXPIRED_TOKEN"
```

**Error Response (401)**:
```json
[
  {
    "message": "Session expired or invalid",
    "errorCode": "INVALID_SESSION_ID"
  }
]
```

**Solution**: Refresh the access token using your refresh token, then retry.

### Scenario 4: Duplicate External ID

**Request**:
```bash
curl -X POST .../sobjects/Account/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Duplicate Corp",
    "External_Id__c": "EXT-001"
  }'
```

**Error Response (400)**:
```json
[
  {
    "message": "duplicate value found: External_Id__c duplicates value on record with id: 0015g00000AAAAAAA",
    "errorCode": "DUPLICATE_VALUE",
    "fields": ["External_Id__c"]
  }
]
```

**Solution**: Use upsert instead of insert, or ensure unique external ID values.

### Scenario 5: Validation Rule Failure

**Request**:
```bash
curl -X PATCH .../sobjects/Opportunity/0065g00000CCCCCCC \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "StageName": "Closed Won",
    "Amount": null
  }'
```

**Error Response (400)**:
```json
[
  {
    "message": "Amount is required when Stage is Closed Won",
    "errorCode": "FIELD_CUSTOM_VALIDATION_EXCEPTION",
    "fields": ["Amount"]
  }
]
```

**Solution**: Provide data that satisfies all validation rules. Check the object's validation rules in Setup.

### Scenario 6: Row Lock Contention

**Error Response (400)**:
```json
[
  {
    "message": "unable to obtain exclusive access to this record or 1 records: 0015g00000AAAAAAA",
    "errorCode": "UNABLE_TO_LOCK_ROW",
    "fields": []
  }
]
```

**Solution**: Retry with exponential backoff. If persistent, review concurrent processes updating the same records.

---

## Bulk API Error Handling

### Job-Level Errors

If a Bulk API job fails entirely, the job state will be `Failed`:

```json
{
  "id": "7505g00000XXXXXXAAA",
  "state": "Failed",
  "errorMessage": "InvalidBatch : Field name not found : InvalidFieldName__c"
}
```

### Record-Level Errors

For partially successful jobs, check `failedResults`:

```bash
curl .../jobs/ingest/$JOB_ID/failedResults/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: text/csv"
```

```csv
"sf__Id","sf__Error","Name","Industry"
"","REQUIRED_FIELD_MISSING:Required fields are missing: [Name]:Name --","","Technology"
"","INVALID_CROSS_REFERENCE_KEY:invalid cross reference id:--","Bad Corp","Finance"
```

### Handling Bulk API Errors

1. Download failed results after job completion.
2. Parse `sf__Error` column for error codes and messages.
3. Fix the data issues.
4. Remove the `sf__Id` and `sf__Error` columns.
5. Create a new job and re-upload only the corrected records.

---

## Best Practices

1. **Always check HTTP status codes** before parsing response bodies.

2. **Log error responses** completely (status code, error code, message, fields) for debugging.

3. **Implement token refresh** with automatic retry on 401 errors.

4. **Use exponential backoff** for 500-level errors and `UNABLE_TO_LOCK_ROW`.

5. **Monitor API usage** via the `Sforce-Limit-Info` header and `/limits` endpoint.

6. **Validate data before sending** to reduce unnecessary API calls on known-bad data.

7. **Use `allOrNone` appropriately**: Set to `true` when data integrity requires atomic operations; set to `false` when partial success is acceptable.

8. **Handle `nextRecordsUrl`** for queries that return large result sets.

9. **Set appropriate timeouts** in your HTTP client (recommended: 30-120 seconds for standard API, longer for Bulk API).

10. **Implement circuit breakers** to stop making calls when persistent failures indicate systemic issues.

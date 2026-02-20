# CREATE Operation -- Quick Reference

## HTTP Method and Endpoint

```
POST /services/data/vXX.0/sobjects/{ObjectName}/
```

**Base URL:** `https://{instance}.my.salesforce.com`

---

## Required Headers

| Header | Value | Required |
|--------|-------|----------|
| `Authorization` | `Bearer {access_token}` | Yes |
| `Content-Type` | `application/json` | Yes |
| `Accept` | `application/json` | Optional (JSON is default) |

---

## Request Format

Send a JSON object containing the field names and values for the new record. Only include fields you want to set; unspecified fields use their default values or remain null.

```json
{
  "FieldApiName1": "value1",
  "FieldApiName2": "value2",
  "LookupField": "referenced_record_id"
}
```

---

## Response Format

### Success (HTTP 201 Created)

```json
{
  "id": "001xx000003ABCDEF",
  "success": true,
  "errors": []
}
```

### Error (HTTP 400 Bad Request)

```json
[
  {
    "message": "Required fields are missing: [Name]",
    "errorCode": "REQUIRED_FIELD_MISSING",
    "fields": ["Name"]
  }
]
```

---

## Examples

### Create an Account

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Acme Corporation",
    "Industry": "Technology",
    "Phone": "(555) 123-4567",
    "Website": "https://www.acme.com",
    "BillingCity": "San Francisco",
    "BillingState": "CA"
  }'
```

**Required Fields:** `Name`

### Create a Contact

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Contact/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "FirstName": "Jane",
    "LastName": "Doe",
    "Email": "jane.doe@acme.com",
    "Phone": "(555) 987-6543",
    "AccountId": "001xx000003ABCDEF",
    "Title": "VP of Engineering"
  }'
```

**Required Fields:** `LastName`

### Create an Opportunity

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Opportunity/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Acme Corp - Enterprise License",
    "AccountId": "001xx000003ABCDEF",
    "StageName": "Prospecting",
    "CloseDate": "2026-06-30",
    "Amount": 150000.00,
    "Probability": 10,
    "Type": "New Customer",
    "LeadSource": "Web"
  }'
```

**Required Fields:** `Name`, `StageName`, `CloseDate`

---

## SObject Collections (Batch Create)

Create up to 200 records in a single API call:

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
        "attributes": {"type": "Account"},
        "Name": "Account One",
        "Industry": "Technology"
      },
      {
        "attributes": {"type": "Account"},
        "Name": "Account Two",
        "Industry": "Finance"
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

---

## SObject Tree (Create Parent + Children)

Create a parent record with related child records in one call:

```
POST /services/data/vXX.0/composite/tree/{ObjectName}
```

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/composite/tree/Account \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "records": [
      {
        "attributes": {"type": "Account", "referenceId": "acc1"},
        "Name": "Acme Corporation",
        "Contacts": {
          "records": [
            {
              "attributes": {"type": "Contact", "referenceId": "con1"},
              "LastName": "Doe",
              "FirstName": "Jane"
            }
          ]
        }
      }
    ]
  }'
```

---

## Error Handling Tips

| Error Code | Cause | Solution |
|------------|-------|----------|
| `REQUIRED_FIELD_MISSING` | Missing a required field | Check object describe for required fields |
| `INVALID_FIELD` | Field API name does not exist | Verify field names against object metadata |
| `INVALID_CROSS_REFERENCE_KEY` | Lookup ID does not exist | Verify the referenced record exists |
| `DUPLICATE_VALUE` | Unique/External ID already exists | Use upsert instead, or check for duplicates |
| `FIELD_CUSTOM_VALIDATION_EXCEPTION` | Validation rule failure | Ensure data meets all validation rules |
| `STRING_TOO_LONG` | Value exceeds field length | Truncate value to fit field definition |
| `INVALID_OR_NULL_FOR_RESTRICTED_PICKLIST` | Invalid picklist value | Use exact picklist values from the object describe |
| `MALFORMED_ID` | Invalid ID format in lookup field | Ensure IDs are 15 or 18 characters |

### Finding Required Fields

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/describe \
  -H "Authorization: Bearer $TOKEN" \
  | jq '.fields[] | select(.nillable == false and .createable == true) | {name: .name, label: .label}'
```

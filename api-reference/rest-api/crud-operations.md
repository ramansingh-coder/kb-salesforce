# Salesforce REST API CRUD Operations

## Overview

The Salesforce REST API provides a standard interface for creating, reading, updating, and deleting (CRUD) records. All operations follow RESTful conventions using standard HTTP methods and JSON payloads.

---

## Base URL Pattern

```
https://{instance}.my.salesforce.com/services/data/vXX.0/
```

- Replace `{instance}` with your Salesforce instance (from the `instance_url` in OAuth response).
- Replace `XX.0` with the API version (e.g., `v62.0`).

### Common Endpoints

| Endpoint | Description |
|----------|-------------|
| `/services/data/` | List available API versions |
| `/services/data/vXX.0/` | Version-specific resources |
| `/services/data/vXX.0/sobjects/` | List all available objects |
| `/services/data/vXX.0/sobjects/{Object}/` | Object metadata (basic) |
| `/services/data/vXX.0/sobjects/{Object}/describe` | Object metadata (full) |
| `/services/data/vXX.0/sobjects/{Object}/{Id}` | Specific record |
| `/services/data/vXX.0/query/?q=` | SOQL query |
| `/services/data/vXX.0/search/?q=` | SOSL search |

---

## Required HTTP Headers

| Header | Value | Description |
|--------|-------|-------------|
| `Authorization` | `Bearer {access_token}` | Required for all requests |
| `Content-Type` | `application/json` | Required for POST/PATCH requests |
| `Accept` | `application/json` | Optional (JSON is default) |
| `Sforce-Query-Options` | `batchSize=200` | Optional: control query batch size (200-2000) |
| `If-Modified-Since` | RFC 2822 date | Optional: conditional GET requests |
| `If-Unmodified-Since` | RFC 2822 date | Optional: conditional updates |

---

## API Versioning

Salesforce releases three API versions per year (Spring, Summer, Winter). Always specify a version in your URL.

```bash
# List available versions
curl https://yourinstance.my.salesforce.com/services/data/ \
  -H "Authorization: Bearer $TOKEN"
```

Response:

```json
[
  { "version": "60.0", "label": "Winter '24", "url": "/services/data/v60.0" },
  { "version": "61.0", "label": "Spring '24", "url": "/services/data/v61.0" },
  { "version": "62.0", "label": "Summer '24", "url": "/services/data/v62.0" }
]
```

Best practice: Pin to a specific version and upgrade periodically. Avoid using the latest version automatically.

---

## CREATE (POST)

Create a new record by sending a POST request with the record data as JSON.

### Endpoint

```
POST /services/data/vXX.0/sobjects/{ObjectName}/
```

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
    "BillingStreet": "123 Main St",
    "BillingCity": "San Francisco",
    "BillingState": "CA",
    "BillingPostalCode": "94105",
    "BillingCountry": "US",
    "Description": "Enterprise technology company"
  }'
```

### Successful Response (HTTP 201 Created)

```json
{
  "id": "0015g00000XXXXXXAAA",
  "success": true,
  "errors": []
}
```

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
    "AccountId": "0015g00000XXXXXXAAA",
    "Title": "VP of Engineering",
    "Department": "Engineering",
    "MailingStreet": "123 Main St",
    "MailingCity": "San Francisco",
    "MailingState": "CA",
    "MailingPostalCode": "94105"
  }'
```

### Create an Opportunity

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Opportunity/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Acme Corp - Enterprise License",
    "AccountId": "0015g00000XXXXXXAAA",
    "StageName": "Prospecting",
    "CloseDate": "2026-06-30",
    "Amount": 150000.00,
    "Probability": 20,
    "Type": "New Customer",
    "LeadSource": "Web",
    "Description": "Enterprise software license deal"
  }'
```

---

## READ (GET)

### Get a Single Record by ID

```
GET /services/data/vXX.0/sobjects/{ObjectName}/{recordId}
```

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/0015g00000XXXXXXAAA \
  -H "Authorization: Bearer $TOKEN"
```

### Response

```json
{
  "attributes": {
    "type": "Account",
    "url": "/services/data/v62.0/sobjects/Account/0015g00000XXXXXXAAA"
  },
  "Id": "0015g00000XXXXXXAAA",
  "IsDeleted": false,
  "Name": "Acme Corporation",
  "Industry": "Technology",
  "Phone": "(555) 123-4567",
  "Website": "https://www.acme.com",
  "BillingStreet": "123 Main St",
  "BillingCity": "San Francisco",
  "BillingState": "CA",
  "BillingPostalCode": "94105",
  "BillingCountry": "US",
  "CreatedDate": "2026-01-15T10:30:00.000+0000",
  "LastModifiedDate": "2026-02-01T14:22:00.000+0000",
  "SystemModstamp": "2026-02-01T14:22:00.000+0000"
}
```

### Get Specific Fields Only

Use the `fields` query parameter to retrieve only specific fields, reducing payload size:

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/0015g00000XXXXXXAAA?fields=Name,Industry,Phone,Website" \
  -H "Authorization: Bearer $TOKEN"
```

### Get a Contact with Parent Account Fields

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Contact/0035g00000YYYYYY?fields=FirstName,LastName,Email,Account.Name,Account.Industry" \
  -H "Authorization: Bearer $TOKEN"
```

---

## UPDATE (PATCH)

Update an existing record by sending a PATCH request with only the fields to change.

### Endpoint

```
PATCH /services/data/vXX.0/sobjects/{ObjectName}/{recordId}
```

### Update an Account

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/0015g00000XXXXXXAAA \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "Industry": "Software",
    "NumberOfEmployees": 500,
    "AnnualRevenue": 50000000,
    "Rating": "Hot"
  }'
```

### Successful Response (HTTP 204 No Content)

A successful update returns HTTP 204 with an empty body.

### Update a Contact

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Contact/0035g00000YYYYYY \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "Title": "CTO",
    "Phone": "(555) 111-2222"
  }'
```

### Update an Opportunity

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Opportunity/0065g00000ZZZZZZ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "StageName": "Qualification",
    "Probability": 40,
    "Amount": 175000.00,
    "NextStep": "Schedule demo with engineering team"
  }'
```

---

## DELETE

Delete a record by sending a DELETE request.

### Endpoint

```
DELETE /services/data/vXX.0/sobjects/{ObjectName}/{recordId}
```

### Delete an Account

```bash
curl -X DELETE https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/0015g00000XXXXXXAAA \
  -H "Authorization: Bearer $TOKEN"
```

### Successful Response (HTTP 204 No Content)

A successful delete returns HTTP 204 with an empty body.

> **Note**: Deleted records go to the Recycle Bin and can be recovered for 15 days. Cascade delete rules apply (e.g., deleting an Account may delete related Contacts and Opportunities depending on the relationship configuration).

---

## UPSERT (by External ID)

Upsert inserts a new record or updates an existing record based on an external ID field. This is useful for integrations where you want to sync records without checking for existence first.

### Endpoint

```
PATCH /services/data/vXX.0/sobjects/{ObjectName}/{ExternalIdField}/{ExternalIdValue}
```

### Upsert an Account by External ID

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

### Response: Record Created (HTTP 201)

```json
{
  "id": "0015g00000XXXXXXAAA",
  "success": true,
  "errors": [],
  "created": true
}
```

### Response: Record Updated (HTTP 200)

```json
{
  "id": "0015g00000XXXXXXAAA",
  "success": true,
  "errors": [],
  "created": false
}
```

### Upsert with Relationship by External ID

You can reference related records by their external ID:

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

## SOQL Query

### Endpoint

```
GET /services/data/vXX.0/query/?q={SOQL_query}
```

### Basic Query Syntax

```sql
SELECT field1, field2, ...
FROM ObjectName
WHERE conditions
ORDER BY field [ASC|DESC] [NULLS FIRST|LAST]
LIMIT count
OFFSET count
```

### Query Examples

#### Simple Query - All Accounts

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/query/?q=SELECT+Id,Name,Industry,Phone+FROM+Account+LIMIT+10" \
  -H "Authorization: Bearer $TOKEN"
```

#### Response

```json
{
  "totalSize": 10,
  "done": true,
  "records": [
    {
      "attributes": {
        "type": "Account",
        "url": "/services/data/v62.0/sobjects/Account/0015g00000XXXXXXAAA"
      },
      "Id": "0015g00000XXXXXXAAA",
      "Name": "Acme Corporation",
      "Industry": "Technology",
      "Phone": "(555) 123-4567"
    }
  ]
}
```

#### WHERE Clause with Comparison Operators

```sql
-- Equality
SELECT Id, Name FROM Account WHERE Industry = 'Technology'

-- Not equal
SELECT Id, Name FROM Account WHERE Industry != 'Technology'

-- Greater than / less than
SELECT Id, Name, Amount FROM Opportunity WHERE Amount > 100000

-- Date comparison
SELECT Id, Name FROM Opportunity WHERE CloseDate > 2026-01-01

-- DateTime comparison
SELECT Id, Name FROM Account WHERE CreatedDate > 2026-01-01T00:00:00Z
```

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/query/?q=SELECT+Id,Name,Amount+FROM+Opportunity+WHERE+Amount+>+100000+AND+StageName='Closed+Won'" \
  -H "Authorization: Bearer $TOKEN"
```

#### LIKE Operator (Pattern Matching)

```sql
-- Starts with
SELECT Id, Name FROM Account WHERE Name LIKE 'Acme%'

-- Contains
SELECT Id, Name FROM Account WHERE Name LIKE '%Corp%'

-- Ends with
SELECT Id, Name FROM Account WHERE Name LIKE '%Inc'

-- Single character wildcard
SELECT Id, Name FROM Account WHERE Name LIKE 'A_me'
```

#### IN Operator

```sql
-- List of values
SELECT Id, Name FROM Account WHERE Industry IN ('Technology', 'Finance', 'Healthcare')

-- NOT IN
SELECT Id, Name FROM Account WHERE Industry NOT IN ('Government', 'Education')

-- Semi-join (subquery)
SELECT Id, Name FROM Account
WHERE Id IN (SELECT AccountId FROM Opportunity WHERE Amount > 100000)
```

#### ORDER BY

```sql
SELECT Id, Name, AnnualRevenue
FROM Account
ORDER BY AnnualRevenue DESC NULLS LAST
LIMIT 20
```

#### LIMIT and OFFSET (Pagination)

```sql
-- First page
SELECT Id, Name FROM Account ORDER BY Name LIMIT 100 OFFSET 0

-- Second page
SELECT Id, Name FROM Account ORDER BY Name LIMIT 100 OFFSET 100

-- Third page
SELECT Id, Name FROM Account ORDER BY Name LIMIT 100 OFFSET 200
```

> **Note**: OFFSET maximum is 2000. For larger result sets, use `queryMore` with the `nextRecordsUrl`.

#### Relationship Queries (Parent-to-Child)

Query child records from a parent object:

```sql
SELECT Id, Name,
  (SELECT Id, FirstName, LastName, Email FROM Contacts),
  (SELECT Id, Name, Amount, StageName FROM Opportunities)
FROM Account
WHERE Id = '0015g00000XXXXXXAAA'
```

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/query/?q=SELECT+Id,Name,(SELECT+Id,FirstName,LastName,Email+FROM+Contacts)+FROM+Account+WHERE+Id='0015g00000XXXXXXAAA'" \
  -H "Authorization: Bearer $TOKEN"
```

#### Relationship Queries (Child-to-Parent)

Query parent fields from a child object:

```sql
SELECT Id, FirstName, LastName, Account.Name, Account.Industry
FROM Contact
WHERE Account.Industry = 'Technology'
```

#### Aggregate Queries

```sql
SELECT Industry, COUNT(Id) cnt, SUM(AnnualRevenue) totalRevenue
FROM Account
GROUP BY Industry
HAVING COUNT(Id) > 5
ORDER BY COUNT(Id) DESC
```

#### Date Literals

```sql
-- Today
SELECT Id, Name FROM Opportunity WHERE CloseDate = TODAY

-- This month
SELECT Id, Name FROM Opportunity WHERE CloseDate = THIS_MONTH

-- Last N days
SELECT Id, Name FROM Opportunity WHERE CloseDate = LAST_N_DAYS:30

-- Next quarter
SELECT Id, Name FROM Opportunity WHERE CloseDate = NEXT_QUARTER

-- Last fiscal year
SELECT Id, Name FROM Opportunity WHERE CloseDate = LAST_FISCAL_YEAR
```

### Handling Large Query Results

When a query returns more than 2000 records, the `done` field is `false` and a `nextRecordsUrl` is provided:

```json
{
  "totalSize": 15000,
  "done": false,
  "nextRecordsUrl": "/services/data/v62.0/query/01g5g00000XXXXX-2000",
  "records": [...]
}
```

Fetch the next batch:

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/query/01g5g00000XXXXX-2000 \
  -H "Authorization: Bearer $TOKEN"
```

Continue until `done` is `true`.

---

## SOSL Search

SOSL (Salesforce Object Search Language) performs full-text searches across multiple objects simultaneously.

### Endpoint

```
GET /services/data/vXX.0/search/?q={SOSL_query}
```

### SOSL Syntax

```
FIND {search_term} IN ALL FIELDS
RETURNING Object1(Field1, Field2), Object2(Field1, Field2)
```

### Search Example

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/search/?q=FIND+%7BAcme%7D+IN+ALL+FIELDS+RETURNING+Account(Id,Name,Industry),Contact(Id,FirstName,LastName,Email),Opportunity(Id,Name,Amount)" \
  -H "Authorization: Bearer $TOKEN"
```

### Response

```json
{
  "searchRecords": [
    {
      "attributes": { "type": "Account", "url": "/services/data/v62.0/sobjects/Account/0015g00000XXXXXXAAA" },
      "Id": "0015g00000XXXXXXAAA",
      "Name": "Acme Corporation",
      "Industry": "Technology"
    },
    {
      "attributes": { "type": "Contact", "url": "/services/data/v62.0/sobjects/Contact/0035g00000YYYYYY" },
      "Id": "0035g00000YYYYYY",
      "FirstName": "Jane",
      "LastName": "Doe",
      "Email": "jane.doe@acme.com"
    }
  ]
}
```

### SOSL vs SOQL

| Feature | SOQL | SOSL |
|---------|------|------|
| Purpose | Structured queries on one object | Full-text search across objects |
| Search type | Exact field matching | Text search with stemming |
| Objects | Single object (with relationships) | Multiple objects simultaneously |
| Use when | You know which object/fields to query | Searching for a term across objects |

---

## Describe (Object Metadata)

### Basic Describe

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/ \
  -H "Authorization: Bearer $TOKEN"
```

Returns basic metadata including recent records.

### Full Describe

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/describe \
  -H "Authorization: Bearer $TOKEN"
```

Returns complete metadata including:
- All fields with types, labels, lengths, picklist values
- Record types
- Child relationships
- URLs for layouts, approval layouts, compact layouts

### Describe Response (Abbreviated)

```json
{
  "name": "Account",
  "label": "Account",
  "labelPlural": "Accounts",
  "keyPrefix": "001",
  "createable": true,
  "updateable": true,
  "deletable": true,
  "queryable": true,
  "searchable": true,
  "fields": [
    {
      "name": "Name",
      "label": "Account Name",
      "type": "string",
      "length": 255,
      "nillable": false,
      "createable": true,
      "updateable": true,
      "filterable": true,
      "sortable": true
    },
    {
      "name": "Industry",
      "label": "Industry",
      "type": "picklist",
      "nillable": true,
      "picklistValues": [
        { "value": "Agriculture", "active": true, "defaultValue": false },
        { "value": "Technology", "active": true, "defaultValue": false }
      ]
    }
  ],
  "childRelationships": [
    {
      "childSObject": "Contact",
      "field": "AccountId",
      "relationshipName": "Contacts"
    }
  ]
}
```

### Describe Global

List all accessible objects:

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/ \
  -H "Authorization: Bearer $TOKEN"
```

---

## Complete CRUD Workflow Example

The following shows a complete workflow: create an Account, add a Contact, create an Opportunity, query them, update, and delete.

```bash
# 1. Create Account
ACCOUNT_RESPONSE=$(curl -s -X POST \
  https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"Name": "New Corp", "Industry": "Technology"}')

ACCOUNT_ID=$(echo $ACCOUNT_RESPONSE | jq -r '.id')
echo "Created Account: $ACCOUNT_ID"

# 2. Create Contact linked to Account
CONTACT_RESPONSE=$(curl -s -X POST \
  https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Contact/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"FirstName\": \"John\", \"LastName\": \"Smith\", \"AccountId\": \"$ACCOUNT_ID\"}")

CONTACT_ID=$(echo $CONTACT_RESPONSE | jq -r '.id')
echo "Created Contact: $CONTACT_ID"

# 3. Create Opportunity linked to Account
OPP_RESPONSE=$(curl -s -X POST \
  https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Opportunity/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"Name\": \"New Corp Deal\", \"AccountId\": \"$ACCOUNT_ID\", \"StageName\": \"Prospecting\", \"CloseDate\": \"2026-12-31\", \"Amount\": 50000}")

OPP_ID=$(echo $OPP_RESPONSE | jq -r '.id')
echo "Created Opportunity: $OPP_ID"

# 4. Query Account with related records
curl -s "https://yourinstance.my.salesforce.com/services/data/v62.0/query/?q=SELECT+Id,Name,(SELECT+FirstName,LastName+FROM+Contacts),(SELECT+Name,Amount+FROM+Opportunities)+FROM+Account+WHERE+Id='$ACCOUNT_ID'" \
  -H "Authorization: Bearer $TOKEN" | jq .

# 5. Update Opportunity stage
curl -s -X PATCH \
  https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Opportunity/$OPP_ID \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"StageName": "Closed Won", "Probability": 100}'

# 6. Delete Contact
curl -s -X DELETE \
  https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Contact/$CONTACT_ID \
  -H "Authorization: Bearer $TOKEN"
```

---

## Tips and Best Practices

1. **Always URL-encode SOQL queries** in GET requests. Spaces become `+`, special characters use `%XX` encoding.

2. **Use fields parameter** for GET requests to reduce response size and improve performance.

3. **Batch operations** using Composite API for multiple related operations (see composite-api.md).

4. **Handle pagination** properly for queries returning large result sets.

5. **Use External IDs** with upsert to simplify integration logic and avoid duplicate checking.

6. **Check describe metadata** before making assumptions about field availability, types, or picklist values.

7. **Use SOQL for structured queries** and SOSL for text searches.

8. **Respect API limits**: Each org has a 24-hour API call limit based on edition and licenses.

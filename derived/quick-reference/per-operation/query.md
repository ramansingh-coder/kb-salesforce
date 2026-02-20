# QUERY Operation -- Quick Reference

## HTTP Method and Endpoint

### SOQL Query

```
GET /services/data/vXX.0/query/?q={SOQL_query}
```

### SOSL Search

```
GET /services/data/vXX.0/search/?q={SOSL_query}
```

**Base URL:** `https://{instance}.my.salesforce.com`

---

## Required Headers

| Header | Value | Required |
|--------|-------|----------|
| `Authorization` | `Bearer {access_token}` | Yes |
| `Sforce-Query-Options` | `batchSize=200` | Optional (control batch size, range: 200-2000) |

---

## Request Format

SOQL queries are passed as a URL-encoded query string parameter. The query itself goes in the `q` parameter.

```
GET /services/data/vXX.0/query/?q=SELECT+Id,Name+FROM+Account+LIMIT+10
```

**Important:** URL-encode the query. Spaces become `+`, special characters use `%XX` encoding.

---

## Response Format

### Success (HTTP 200 OK)

```json
{
  "totalSize": 10,
  "done": true,
  "records": [
    {
      "attributes": {
        "type": "Account",
        "url": "/services/data/v62.0/sobjects/Account/001xx000003ABCDEF"
      },
      "Id": "001xx000003ABCDEF",
      "Name": "Acme Corporation"
    }
  ]
}
```

### Large Result Set (Pagination Required)

```json
{
  "totalSize": 15000,
  "done": false,
  "nextRecordsUrl": "/services/data/v62.0/query/01gxx000000XXXXX-2000",
  "records": [...]
}
```

Fetch subsequent pages:

```bash
curl https://yourinstance.my.salesforce.com/services/data/v62.0/query/01gxx000000XXXXX-2000 \
  -H "Authorization: Bearer $TOKEN"
```

Continue until `done` is `true`.

### Error (HTTP 400 Bad Request)

```json
[
  {
    "message": "SELECT Id, InvalidField FROM Account\n              ^\nNo such column 'InvalidField' on entity 'Account'.",
    "errorCode": "INVALID_FIELD"
  }
]
```

---

## Examples

### Query Accounts

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/query/?q=SELECT+Id,Name,Industry,Phone+FROM+Account+ORDER+BY+Name+LIMIT+10" \
  -H "Authorization: Bearer $TOKEN"
```

### Query Contacts by Account

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/query/?q=SELECT+Id,FirstName,LastName,Email,Account.Name+FROM+Contact+WHERE+Account.Industry='Technology'" \
  -H "Authorization: Bearer $TOKEN"
```

### Query Opportunities with Filters

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/query/?q=SELECT+Id,Name,Amount,StageName,CloseDate+FROM+Opportunity+WHERE+Amount>100000+AND+IsClosed=false+ORDER+BY+Amount+DESC" \
  -H "Authorization: Bearer $TOKEN"
```

---

## SOQL Quick Reference

### Basic Syntax

```sql
SELECT field1, field2
FROM ObjectName
WHERE conditions
ORDER BY field [ASC|DESC] [NULLS FIRST|LAST]
LIMIT count
OFFSET count
```

### WHERE Clause Operators

| Operator | Example |
|----------|---------|
| `=` | `WHERE Industry = 'Technology'` |
| `!=` | `WHERE Industry != 'Technology'` |
| `>`, `<`, `>=`, `<=` | `WHERE Amount > 100000` |
| `LIKE` | `WHERE Name LIKE 'Acme%'` |
| `IN` | `WHERE Industry IN ('Technology', 'Finance')` |
| `NOT IN` | `WHERE Industry NOT IN ('Government')` |
| `AND`, `OR` | `WHERE Amount > 100000 AND IsClosed = false` |
| `INCLUDES`, `EXCLUDES` | Multi-select picklists |

### Date Literals

| Literal | Meaning |
|---------|---------|
| `TODAY` | Current day |
| `YESTERDAY` | Previous day |
| `THIS_WEEK` | Current week |
| `THIS_MONTH` | Current month |
| `THIS_QUARTER` | Current quarter |
| `THIS_FISCAL_QUARTER` | Current fiscal quarter |
| `THIS_FISCAL_YEAR` | Current fiscal year |
| `LAST_N_DAYS:n` | Last n days |
| `NEXT_N_DAYS:n` | Next n days |
| `LAST_MONTH` | Previous month |
| `NEXT_QUARTER` | Next quarter |

### Relationship Queries

**Parent-to-Child (Subquery):**

```sql
SELECT Id, Name,
  (SELECT Id, FirstName, LastName, Email FROM Contacts),
  (SELECT Id, Name, Amount FROM Opportunities)
FROM Account
WHERE Id = '001xx000003ABCDEF'
```

**Child-to-Parent (Dot Notation):**

```sql
SELECT Id, FirstName, LastName, Account.Name, Account.Industry
FROM Contact
WHERE Account.Industry = 'Technology'
```

### Aggregate Queries

```sql
SELECT Industry, COUNT(Id) cnt, SUM(AnnualRevenue) totalRevenue
FROM Account
GROUP BY Industry
HAVING COUNT(Id) > 5
ORDER BY COUNT(Id) DESC
```

### LIMIT and OFFSET (Pagination)

```sql
-- First page
SELECT Id, Name FROM Account ORDER BY Name LIMIT 100 OFFSET 0

-- Second page
SELECT Id, Name FROM Account ORDER BY Name LIMIT 100 OFFSET 100
```

**Note:** OFFSET maximum is 2000. For larger result sets, use `queryMore` with `nextRecordsUrl`.

---

## SOSL Search

Search across multiple objects simultaneously:

```bash
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/search/?q=FIND+%7BAcme%7D+IN+ALL+FIELDS+RETURNING+Account(Id,Name),Contact(Id,FirstName,LastName,Email),Opportunity(Id,Name,Amount)" \
  -H "Authorization: Bearer $TOKEN"
```

**Response:**

```json
{
  "searchRecords": [
    {
      "attributes": {"type": "Account"},
      "Id": "001xx000003ABCDEF",
      "Name": "Acme Corporation"
    },
    {
      "attributes": {"type": "Contact"},
      "Id": "003xx000004YYYYYY",
      "FirstName": "Jane",
      "LastName": "Doe",
      "Email": "jane.doe@acme.com"
    }
  ]
}
```

### SOQL vs SOSL

| Feature | SOQL | SOSL |
|---------|------|------|
| Purpose | Structured query on one object | Full-text search across objects |
| Objects | Single object (with relationships) | Multiple objects simultaneously |
| Matching | Exact field matching | Text search with stemming |
| Use When | You know which object and fields | Searching for a term across objects |

---

## Account Query Examples

```sql
-- All accounts with key details
SELECT Id, Name, Industry, Type, AnnualRevenue, Phone, Website
FROM Account ORDER BY Name LIMIT 100

-- Accounts by industry
SELECT Id, Name, AnnualRevenue FROM Account
WHERE Industry = 'Technology' ORDER BY AnnualRevenue DESC

-- Account with child records
SELECT Id, Name,
  (SELECT Id, FirstName, LastName, Email FROM Contacts),
  (SELECT Id, Name, Amount, StageName FROM Opportunities)
FROM Account WHERE Name LIKE 'Acme%'

-- Account hierarchy
SELECT Id, Name, ParentId, Parent.Name FROM Account WHERE ParentId != null
```

## Contact Query Examples

```sql
-- Contacts for a specific account
SELECT Id, FirstName, LastName, Email, Phone, Title
FROM Contact WHERE AccountId = '001xx000003ABCDEF'

-- Contacts with account details
SELECT Id, FirstName, LastName, Email, Account.Name, Account.Industry
FROM Contact WHERE Account.Industry = 'Technology'
```

## Opportunity Query Examples

```sql
-- Open opportunities by stage
SELECT StageName, COUNT(Id) cnt, SUM(Amount) total
FROM Opportunity WHERE IsClosed = false
GROUP BY StageName ORDER BY StageName

-- Pipeline for this quarter
SELECT Id, Name, Amount, StageName, CloseDate, Account.Name
FROM Opportunity WHERE IsClosed = false AND CloseDate = THIS_FISCAL_QUARTER
ORDER BY Amount DESC
```

---

## Error Handling Tips

| Error Code | Cause | Solution |
|------------|-------|----------|
| `INVALID_FIELD` | Field does not exist on the object | Verify field API names via describe |
| `MALFORMED_QUERY` | SOQL syntax error | Check query syntax, operators, and keywords |
| `INVALID_QUERY_FILTER_OPERATOR` | Unsupported operator for field type | Use correct operators for the field data type |
| `QUERY_TIMEOUT` | Query too complex or returns too many records | Add filters, use indexed fields, simplify query |
| `INVALID_SESSION_ID` | Expired access token | Refresh the token and retry |

### Performance Tips

- Always include a `WHERE` clause to limit results.
- Use indexed fields in `WHERE` filters (`Id`, `Name`, `CreatedDate`, `SystemModstamp`, lookup fields, External ID fields).
- Avoid `SELECT *`; specify only the fields you need.
- Use `LIMIT` for exploratory queries.
- For large datasets (> 2000 records), use `queryMore` with the `nextRecordsUrl` for pagination.
- For very large exports (> 50,000 records), use Bulk API query instead.

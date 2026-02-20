# SOQL Cheat Sheet

> Salesforce Object Query Language -- complete reference with queries for all 10 core objects.

---

## Basic Syntax

```sql
SELECT fieldList
FROM objectType
[WHERE conditionExpression]
[GROUP BY fieldList [HAVING conditionExpression]]
[ORDER BY fieldList [ASC|DESC] [NULLS FIRST|LAST]]
[LIMIT numberOfRows]
[OFFSET numberOfRows]
[FOR VIEW | FOR REFERENCE | FOR UPDATE]
```

---

## SELECT Basics

```sql
-- Select specific fields
SELECT Id, Name, Industry FROM Account

-- Select all (not supported -- must list fields explicitly)
-- SELECT * FROM Account  -- THIS DOES NOT WORK

-- Count records
SELECT COUNT() FROM Account

-- Count with alias
SELECT COUNT(Id) cnt FROM Account
```

---

## WHERE Clause Operators

| Operator | Description | Example |
|----------|-------------|---------|
| `=` | Equals | `WHERE Name = 'Acme'` |
| `!=` | Not equals | `WHERE Status != 'Closed'` |
| `<` | Less than | `WHERE Amount < 10000` |
| `>` | Greater than | `WHERE Amount > 5000` |
| `<=` | Less than or equal | `WHERE CreatedDate <= 2024-01-01T00:00:00Z` |
| `>=` | Greater than or equal | `WHERE Amount >= 1000` |
| `LIKE` | Pattern matching (% and _) | `WHERE Name LIKE 'Acme%'` |
| `IN` | In a set | `WHERE Status IN ('New', 'Open')` |
| `NOT IN` | Not in a set | `WHERE Status NOT IN ('Closed')` |
| `INCLUDES` | Multi-select picklist contains | `WHERE Markets__c INCLUDES ('US', 'EU')` |
| `EXCLUDES` | Multi-select picklist excludes | `WHERE Markets__c EXCLUDES ('APAC')` |
| `AND` | Logical AND | `WHERE Status = 'Open' AND Priority = 'High'` |
| `OR` | Logical OR | `WHERE Status = 'New' OR Status = 'Open'` |
| `NOT` | Logical NOT | `WHERE NOT Name = 'Acme'` |

### NULL Checks

```sql
WHERE Email != null
WHERE Email = null
```

---

## Date Literals

| Literal | Description |
|---------|-------------|
| `TODAY` | Current day |
| `YESTERDAY` | Previous day |
| `TOMORROW` | Next day |
| `THIS_WEEK` | Current week (Sun-Sat) |
| `LAST_WEEK` | Previous week |
| `NEXT_WEEK` | Next week |
| `THIS_MONTH` | Current month |
| `LAST_MONTH` | Previous month |
| `NEXT_MONTH` | Next month |
| `THIS_QUARTER` | Current quarter |
| `LAST_QUARTER` | Previous quarter |
| `NEXT_QUARTER` | Next quarter |
| `THIS_YEAR` | Current year |
| `LAST_YEAR` | Previous year |
| `NEXT_YEAR` | Next year |
| `THIS_FISCAL_QUARTER` | Current fiscal quarter |
| `THIS_FISCAL_YEAR` | Current fiscal year |
| `LAST_N_DAYS:n` | Last n days |
| `NEXT_N_DAYS:n` | Next n days |
| `LAST_N_WEEKS:n` | Last n weeks |
| `NEXT_N_WEEKS:n` | Next n weeks |
| `LAST_N_MONTHS:n` | Last n months |
| `NEXT_N_MONTHS:n` | Next n months |
| `LAST_N_QUARTERS:n` | Last n quarters |
| `LAST_N_YEARS:n` | Last n years |
| `LAST_90_DAYS` | Last 90 days |
| `NEXT_90_DAYS` | Next 90 days |

```sql
-- Examples
SELECT Id, Name FROM Account WHERE CreatedDate = TODAY
SELECT Id, Name FROM Opportunity WHERE CloseDate = THIS_MONTH
SELECT Id FROM Lead WHERE CreatedDate > LAST_N_DAYS:30
SELECT Id FROM Case WHERE ClosedDate = LAST_QUARTER
```

---

## Aggregate Functions

| Function | Description |
|----------|-------------|
| `COUNT()` | Count rows (no field needed) |
| `COUNT(field)` | Count non-null values |
| `COUNT_DISTINCT(field)` | Count distinct non-null values |
| `SUM(field)` | Sum of numeric field |
| `AVG(field)` | Average of numeric field |
| `MIN(field)` | Minimum value |
| `MAX(field)` | Maximum value |

### GROUP BY

```sql
SELECT StageName, COUNT(Id), SUM(Amount)
FROM Opportunity
GROUP BY StageName

SELECT Industry, COUNT(Id) cnt
FROM Account
GROUP BY Industry
HAVING COUNT(Id) > 5

-- GROUP BY with date functions
SELECT CALENDAR_YEAR(CloseDate) yr, SUM(Amount)
FROM Opportunity
GROUP BY CALENDAR_YEAR(CloseDate)
```

### Date Functions for GROUP BY

```sql
CALENDAR_YEAR(dateField)
CALENDAR_MONTH(dateField)
CALENDAR_QUARTER(dateField)
DAY_IN_MONTH(dateField)
DAY_IN_WEEK(dateField)
DAY_IN_YEAR(dateField)
DAY_ONLY(dateTimeField)
FISCAL_YEAR(dateField)
FISCAL_QUARTER(dateField)
HOUR_IN_DAY(dateTimeField)
WEEK_IN_MONTH(dateField)
WEEK_IN_YEAR(dateField)
```

---

## Relationship Queries

### Parent-to-Child (Subquery)

```sql
-- Get Account with its Contacts
SELECT Id, Name, (SELECT Id, FirstName, LastName FROM Contacts)
FROM Account

-- Get Account with its Opportunities
SELECT Id, Name, (SELECT Id, Name, Amount FROM Opportunities)
FROM Account

-- Get Account with Cases
SELECT Id, Name, (SELECT Id, CaseNumber, Subject FROM Cases)
FROM Account
```

### Child-to-Parent (Dot Notation)

```sql
-- Get Contact with Account Name
SELECT Id, FirstName, LastName, Account.Name, Account.Industry
FROM Contact

-- Get Opportunity with Account info
SELECT Id, Name, Amount, Account.Name, Account.BillingCity
FROM Opportunity

-- Get Case with Account and Contact info
SELECT Id, CaseNumber, Account.Name, Contact.Email
FROM Case
```

---

## ORDER BY, LIMIT, OFFSET

```sql
-- Order ascending (default)
SELECT Id, Name FROM Account ORDER BY Name ASC

-- Order descending
SELECT Id, Name, Amount FROM Opportunity ORDER BY Amount DESC

-- Nulls positioning
SELECT Id, Name FROM Account ORDER BY Industry ASC NULLS LAST

-- Multiple order fields
SELECT Id, Name FROM Contact ORDER BY LastName ASC, FirstName ASC

-- Limit results
SELECT Id, Name FROM Account ORDER BY CreatedDate DESC LIMIT 10

-- Offset (skip first N)
SELECT Id, Name FROM Account ORDER BY Name LIMIT 10 OFFSET 20
```

---

## Relationship Names Table

| Parent Object | Child Object | Relationship Name (on Parent) | Parent Relationship (on Child) |
|---------------|-------------|-------------------------------|-------------------------------|
| Account | Contact | Contacts | Account |
| Account | Opportunity | Opportunities | Account |
| Account | Case | Cases | Account |
| Account | Contract | Contracts | Account |
| Account | Order | Orders | Account |
| Account | Account (self) | ChildAccounts | Parent |
| Contact | Case | Cases | Contact |
| Opportunity | OpportunityLineItem | OpportunityLineItems | Opportunity |
| Opportunity | OpportunityContactRole | OpportunityContactRoles | Opportunity |
| Campaign | CampaignMember | CampaignMembers | Campaign |
| Campaign | Campaign (self) | ChildCampaigns | Parent |
| Product2 | PricebookEntry | PricebookEntries | Product2 |
| Pricebook2 | PricebookEntry | PricebookEntries | Pricebook2 |
| Contract | Order | Orders | Contract |
| Order | OrderItem | OrderItems | Order |
| Case | Case (self) | Cases | Parent |

---

## SOQL Queries by Object

### Account Queries

```sql
-- 1. Find accounts by industry
SELECT Id, Name, Industry, AnnualRevenue, NumberOfEmployees
FROM Account
WHERE Industry = 'Technology'
ORDER BY AnnualRevenue DESC

-- 2. Accounts created in the last 30 days
SELECT Id, Name, CreatedDate, OwnerId
FROM Account
WHERE CreatedDate = LAST_N_DAYS:30
ORDER BY CreatedDate DESC

-- 3. Accounts with their contacts
SELECT Id, Name, (SELECT Id, FirstName, LastName, Email FROM Contacts)
FROM Account
WHERE Id IN (SELECT AccountId FROM Contact)

-- 4. Account hierarchy (parent-child)
SELECT Id, Name, ParentId, Parent.Name
FROM Account
WHERE ParentId != null

-- 5. Accounts by billing state with revenue
SELECT BillingState, COUNT(Id) cnt, SUM(AnnualRevenue) totalRevenue
FROM Account
WHERE BillingState != null
GROUP BY BillingState
ORDER BY SUM(AnnualRevenue) DESC

-- 6. Accounts with open opportunities
SELECT Id, Name,
  (SELECT Id, Name, Amount, StageName FROM Opportunities WHERE IsClosed = false)
FROM Account
WHERE Id IN (SELECT AccountId FROM Opportunity WHERE IsClosed = false)

-- 7. Top 20 accounts by revenue
SELECT Id, Name, AnnualRevenue, Industry
FROM Account
WHERE AnnualRevenue != null
ORDER BY AnnualRevenue DESC
LIMIT 20
```

### Contact Queries

```sql
-- 1. Contacts with email addresses
SELECT Id, FirstName, LastName, Email, Phone, Account.Name
FROM Contact
WHERE Email != null
ORDER BY LastName ASC

-- 2. Contacts by account
SELECT Id, FirstName, LastName, Email, Title
FROM Contact
WHERE AccountId = '001XXXXXXXXXXXX'

-- 3. Contacts created this month
SELECT Id, Name, CreatedDate, LeadSource
FROM Contact
WHERE CreatedDate = THIS_MONTH

-- 4. Contacts without accounts
SELECT Id, FirstName, LastName, Email
FROM Contact
WHERE AccountId = null

-- 5. Contact count by account
SELECT AccountId, Account.Name, COUNT(Id) contactCount
FROM Contact
WHERE AccountId != null
GROUP BY AccountId, Account.Name
HAVING COUNT(Id) > 1
ORDER BY COUNT(Id) DESC

-- 6. Contacts with mailing address
SELECT Id, Name, MailingStreet, MailingCity, MailingState, MailingPostalCode
FROM Contact
WHERE MailingCity != null

-- 7. Recently modified contacts
SELECT Id, Name, Email, LastModifiedDate, LastModifiedBy.Name
FROM Contact
ORDER BY LastModifiedDate DESC
LIMIT 50
```

### Opportunity Queries

```sql
-- 1. Open opportunities by stage
SELECT Id, Name, StageName, Amount, CloseDate, Account.Name
FROM Opportunity
WHERE IsClosed = false
ORDER BY CloseDate ASC

-- 2. Pipeline value by stage
SELECT StageName, COUNT(Id), SUM(Amount), AVG(Amount)
FROM Opportunity
WHERE IsClosed = false
GROUP BY StageName

-- 3. Opportunities closing this quarter
SELECT Id, Name, Amount, CloseDate, StageName, OwnerId
FROM Opportunity
WHERE CloseDate = THIS_QUARTER AND IsClosed = false
ORDER BY Amount DESC

-- 4. Won opportunities this year
SELECT Id, Name, Amount, CloseDate, Account.Name
FROM Opportunity
WHERE IsWon = true AND CloseDate = THIS_YEAR
ORDER BY Amount DESC

-- 5. Opportunities with line items
SELECT Id, Name, Amount,
  (SELECT Id, PricebookEntry.Product2.Name, Quantity, TotalPrice FROM OpportunityLineItems)
FROM Opportunity
WHERE HasOpportunityLineItem = true

-- 6. Stale opportunities (not modified in 30 days)
SELECT Id, Name, StageName, Amount, LastModifiedDate
FROM Opportunity
WHERE IsClosed = false AND LastModifiedDate < LAST_N_DAYS:30

-- 7. Win rate by owner
SELECT OwnerId, Owner.Name,
  COUNT(Id) total,
  SUM(CASE WHEN IsWon = true THEN 1 ELSE 0 END) won
FROM Opportunity
WHERE IsClosed = true AND CloseDate = THIS_YEAR
GROUP BY OwnerId, Owner.Name
```

### Contract Queries

```sql
-- 1. Active contracts
SELECT Id, ContractNumber, Account.Name, Status, StartDate, EndDate
FROM Contract
WHERE Status = 'Activated'
ORDER BY EndDate ASC

-- 2. Contracts expiring in the next 90 days
SELECT Id, ContractNumber, Account.Name, EndDate, Status
FROM Contract
WHERE EndDate = NEXT_90_DAYS AND Status = 'Activated'
ORDER BY EndDate ASC

-- 3. Contracts by account
SELECT Id, ContractNumber, StartDate, EndDate, ContractTerm, Status
FROM Contract
WHERE AccountId = '001XXXXXXXXXXXX'

-- 4. Contract count by status
SELECT Status, COUNT(Id) cnt
FROM Contract
GROUP BY Status

-- 5. Contracts with related orders
SELECT Id, ContractNumber, Account.Name,
  (SELECT Id, OrderNumber, Status, TotalAmount FROM Orders)
FROM Contract
WHERE Id IN (SELECT ContractId FROM Order)

-- 6. Recently activated contracts
SELECT Id, ContractNumber, Account.Name, ActivatedDate, Status
FROM Contract
WHERE ActivatedDate = LAST_N_DAYS:30
ORDER BY ActivatedDate DESC
```

### Lead Queries

```sql
-- 1. Open leads by status
SELECT Id, FirstName, LastName, Company, Status, Email, LeadSource
FROM Lead
WHERE IsConverted = false
ORDER BY CreatedDate DESC

-- 2. Leads by source
SELECT LeadSource, COUNT(Id) cnt
FROM Lead
WHERE IsConverted = false
GROUP BY LeadSource
ORDER BY COUNT(Id) DESC

-- 3. Leads created today
SELECT Id, Name, Company, Email, Phone, CreatedDate
FROM Lead
WHERE CreatedDate = TODAY

-- 4. Unassigned leads
SELECT Id, Name, Company, Status
FROM Lead
WHERE OwnerId = null OR Owner.UserType = 'Queue'

-- 5. Converted leads with conversion info
SELECT Id, Name, ConvertedAccountId, ConvertedContactId, ConvertedOpportunityId, ConvertedDate
FROM Lead
WHERE IsConverted = true AND ConvertedDate = THIS_YEAR

-- 6. Lead conversion rate by source
SELECT LeadSource,
  COUNT(Id) total,
  SUM(CASE WHEN IsConverted = true THEN 1 ELSE 0 END) converted
FROM Lead
GROUP BY LeadSource

-- 7. Hot leads (high rating)
SELECT Id, Name, Company, Rating, Email, Phone
FROM Lead
WHERE Rating = 'Hot' AND IsConverted = false
```

### Case Queries

```sql
-- 1. Open cases by priority
SELECT Id, CaseNumber, Subject, Status, Priority, Account.Name, Contact.Name
FROM Case
WHERE IsClosed = false
ORDER BY Priority ASC, CreatedDate ASC

-- 2. Cases created this week
SELECT Id, CaseNumber, Subject, Status, CreatedDate, OwnerId
FROM Case
WHERE CreatedDate = THIS_WEEK

-- 3. Case count by status
SELECT Status, COUNT(Id) cnt
FROM Case
GROUP BY Status

-- 4. High priority open cases
SELECT Id, CaseNumber, Subject, Priority, Account.Name, CreatedDate
FROM Case
WHERE Priority = 'High' AND IsClosed = false
ORDER BY CreatedDate ASC

-- 5. Cases for a specific account
SELECT Id, CaseNumber, Subject, Status, Priority, CreatedDate
FROM Case
WHERE AccountId = '001XXXXXXXXXXXX'
ORDER BY CreatedDate DESC

-- 6. Average resolution time
SELECT Status, AVG(ClosedDate) FROM Case
WHERE IsClosed = true
GROUP BY Status

-- 7. Escalated cases
SELECT Id, CaseNumber, Subject, Priority, IsEscalated, Account.Name
FROM Case
WHERE IsEscalated = true AND IsClosed = false
```

### Product2 Queries

```sql
-- 1. Active products
SELECT Id, Name, ProductCode, Family, IsActive, Description
FROM Product2
WHERE IsActive = true
ORDER BY Name ASC

-- 2. Products by family
SELECT Family, COUNT(Id) cnt
FROM Product2
WHERE IsActive = true
GROUP BY Family

-- 3. Products with standard prices
SELECT Id, Name, ProductCode,
  (SELECT Id, UnitPrice, IsActive FROM PricebookEntries WHERE Pricebook2.IsStandard = true)
FROM Product2
WHERE IsActive = true

-- 4. Products without price book entries
SELECT Id, Name, ProductCode
FROM Product2
WHERE Id NOT IN (SELECT Product2Id FROM PricebookEntry)

-- 5. Recently created products
SELECT Id, Name, ProductCode, CreatedDate, CreatedBy.Name
FROM Product2
WHERE CreatedDate = LAST_N_DAYS:30
ORDER BY CreatedDate DESC

-- 6. Search products by name
SELECT Id, Name, ProductCode, Description
FROM Product2
WHERE Name LIKE '%Widget%' AND IsActive = true
```

### PricebookEntry Queries

```sql
-- 1. Entries in standard price book
SELECT Id, Product2.Name, UnitPrice, IsActive
FROM PricebookEntry
WHERE Pricebook2.IsStandard = true AND IsActive = true
ORDER BY Product2.Name ASC

-- 2. Entries for a specific product
SELECT Id, Pricebook2.Name, UnitPrice, IsActive, CurrencyIsoCode
FROM PricebookEntry
WHERE Product2Id = '01tXXXXXXXXXXXXX'

-- 3. Price comparison across price books
SELECT Pricebook2.Name, Product2.Name, UnitPrice
FROM PricebookEntry
WHERE Product2.Name = 'Enterprise License'
ORDER BY UnitPrice ASC

-- 4. Inactive entries
SELECT Id, Product2.Name, Pricebook2.Name, UnitPrice
FROM PricebookEntry
WHERE IsActive = false

-- 5. Entries by price book
SELECT Id, Product2.Name, Product2.ProductCode, UnitPrice
FROM PricebookEntry
WHERE Pricebook2Id = '01sXXXXXXXXXXXXX'
ORDER BY UnitPrice DESC
```

### Order Queries

```sql
-- 1. Active orders
SELECT Id, OrderNumber, Account.Name, Status, TotalAmount, EffectiveDate
FROM Order
WHERE Status = 'Activated'
ORDER BY EffectiveDate DESC

-- 2. Orders by account
SELECT Id, OrderNumber, Status, TotalAmount, EffectiveDate
FROM Order
WHERE AccountId = '001XXXXXXXXXXXX'

-- 3. Orders with items
SELECT Id, OrderNumber, TotalAmount,
  (SELECT Id, PricebookEntry.Product2.Name, Quantity, UnitPrice, TotalPrice FROM OrderItems)
FROM Order
WHERE Status = 'Activated'

-- 4. Order totals by month
SELECT CALENDAR_MONTH(EffectiveDate) mnth, CALENDAR_YEAR(EffectiveDate) yr, SUM(TotalAmount)
FROM Order
WHERE Status = 'Activated'
GROUP BY CALENDAR_YEAR(EffectiveDate), CALENDAR_MONTH(EffectiveDate)
ORDER BY CALENDAR_YEAR(EffectiveDate) DESC, CALENDAR_MONTH(EffectiveDate) DESC

-- 5. Orders linked to contracts
SELECT Id, OrderNumber, Contract.ContractNumber, Account.Name, TotalAmount
FROM Order
WHERE ContractId != null

-- 6. Draft orders
SELECT Id, OrderNumber, Account.Name, TotalAmount, CreatedDate
FROM Order
WHERE Status = 'Draft'
ORDER BY CreatedDate DESC
```

### Campaign Queries

```sql
-- 1. Active campaigns
SELECT Id, Name, Type, Status, StartDate, EndDate, BudgetedCost, ActualCost
FROM Campaign
WHERE IsActive = true
ORDER BY StartDate DESC

-- 2. Campaign ROI
SELECT Id, Name, BudgetedCost, ActualCost, ExpectedRevenue,
  AmountAllOpportunities, NumberOfWonOpportunities
FROM Campaign
WHERE Status = 'Completed'

-- 3. Campaign member counts
SELECT Id, Name, NumberOfLeads, NumberOfContacts, NumberOfResponses
FROM Campaign
WHERE IsActive = true

-- 4. Campaign hierarchy
SELECT Id, Name, ParentId, Parent.Name, Type
FROM Campaign
WHERE ParentId != null

-- 5. Campaigns by type
SELECT Type, COUNT(Id) cnt, SUM(ActualCost) totalCost
FROM Campaign
WHERE Type != null
GROUP BY Type

-- 6. Campaigns with members
SELECT Id, Name,
  (SELECT Id, LeadId, ContactId, Status FROM CampaignMembers LIMIT 100)
FROM Campaign
WHERE NumberOfLeads > 0 OR NumberOfContacts > 0

-- 7. Top performing campaigns
SELECT Id, Name, AmountAllOpportunities, NumberOfWonOpportunities, ActualCost
FROM Campaign
WHERE AmountAllOpportunities > 0
ORDER BY AmountAllOpportunities DESC
LIMIT 10
```

---

## Anti-Patterns and Performance Tips

### Anti-Patterns (Avoid These)

```sql
-- BAD: No filter -- scans entire table
SELECT Id, Name FROM Account

-- BAD: Leading wildcard in LIKE (non-selective)
SELECT Id FROM Account WHERE Name LIKE '%corp'

-- BAD: Negative filters are non-selective
SELECT Id FROM Contact WHERE Email != 'test@example.com'

-- BAD: OR across different fields (non-selective)
SELECT Id FROM Account WHERE Name = 'Acme' OR Industry = 'Tech'

-- BAD: Large OFFSET values (poor performance)
SELECT Id FROM Account LIMIT 100 OFFSET 100000

-- BAD: Querying too many fields when you only need a few
SELECT Id, Name, Field1, Field2, ... Field200 FROM Account
```

### Performance Tips

1. **Always use selective filters** -- indexed fields (Id, Name, OwnerId, CreatedDate, SystemModstamp, RecordTypeId, lookup/master-detail fields) are best.
2. **Use LIMIT** -- restrict results to what you need.
3. **Avoid large OFFSET** -- use WHERE clauses with Id ranges for pagination instead.
4. **Use indexed fields in WHERE** -- especially for objects with 100K+ records.
5. **Minimize subquery depth** -- only one level of parent-to-child subqueries is allowed.
6. **Use selective date ranges** -- prefer `LAST_N_DAYS:30` over unbounded queries.
7. **Filter early, not late** -- put the most selective conditions first.
8. **Use `FOR VIEW`/`FOR REFERENCE`** to update LastViewedDate/LastReferencedDate only when needed.
9. **Batch pagination** -- use `queryMore()` with `nextRecordsUrl` instead of OFFSET.
10. **Avoid COUNT() on large datasets** -- use Streaming API or Reports for large aggregations.

### SOQL Limits

| Limit | Value |
|-------|-------|
| Max records per query | 50,000 |
| Max SOQL queries per transaction (synchronous) | 100 |
| Max SOQL queries per transaction (asynchronous) | 200 |
| Max OFFSET | 2,000 |
| Max characters in SOQL statement | 100,000 |
| Max child relationships in a single query | 20 |
| Max records returned by a subquery | 200 |
| Max SOQL queries with aggregate in transaction | 300 |

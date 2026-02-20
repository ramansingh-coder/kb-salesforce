# Account -- Quick Reference Card

| Property | Value |
|----------|-------|
| **Object Name** | Account |
| **API Name** | Account |
| **Key Prefix** | 001 |
| **Label** | Account |
| **Plural Label** | Accounts |

---

## Required Fields

- **Name** (Text, 255 chars) -- the account name

---

## Key Fields

| Field | API Name | Type | Description |
|-------|----------|------|-------------|
| Account ID | Id | id | Unique 18-char identifier |
| Account Name | Name | string | Company or person name (required) |
| Account Number | AccountNumber | string | User-defined account number |
| Industry | Industry | picklist | Industry classification |
| Type | Type | picklist | Account type (Customer, Partner, etc.) |
| Annual Revenue | AnnualRevenue | currency | Estimated annual revenue |
| Number of Employees | NumberOfEmployees | int | Employee count |
| Phone | Phone | phone | Primary phone number |
| Website | Website | url | Company website |
| Owner | OwnerId | reference | Assigned user |
| Parent Account | ParentId | reference | Parent account for hierarchy |
| Billing Address | BillingStreet, BillingCity, BillingState, BillingPostalCode, BillingCountry | address | Billing address (compound) |
| Shipping Address | ShippingStreet, ShippingCity, ShippingState, ShippingPostalCode, ShippingCountry | address | Shipping address (compound) |
| Description | Description | textarea | Free-text description |
| Record Type | RecordTypeId | reference | Record type for page layout |

---

## Key Relationships

### Parent Relationships (Account looks up to)
- **Parent Account** (ParentId) -- self-referential hierarchy

### Child Relationships (Objects that look up to Account)
| Child Object | Relationship Name | Foreign Key |
|-------------|-------------------|-------------|
| Contact | Contacts | AccountId |
| Opportunity | Opportunities | AccountId |
| Case | Cases | AccountId |
| Contract | Contracts | AccountId |
| Order | Orders | AccountId |
| Account (children) | ChildAccounts | ParentId |
| Note | Notes | ParentId |
| Attachment | Attachments | ParentId |
| Task | Tasks | WhatId |
| Event | Events | WhatId |
| ActivityHistory | ActivityHistories | AccountId |

---

## Common SOQL Queries

```sql
-- All accounts with key details
SELECT Id, Name, Industry, Type, AnnualRevenue, Phone, Website, OwnerId
FROM Account
ORDER BY Name ASC
LIMIT 100

-- Accounts by industry
SELECT Id, Name, AnnualRevenue
FROM Account
WHERE Industry = 'Technology'
ORDER BY AnnualRevenue DESC

-- Account with contacts (parent-to-child)
SELECT Id, Name,
  (SELECT Id, FirstName, LastName, Email FROM Contacts)
FROM Account
WHERE Name LIKE 'Acme%'

-- Account hierarchy
SELECT Id, Name, ParentId, Parent.Name
FROM Account
WHERE ParentId != null

-- Top accounts by revenue
SELECT Id, Name, AnnualRevenue, NumberOfEmployees
FROM Account
WHERE AnnualRevenue != null
ORDER BY AnnualRevenue DESC
LIMIT 20
```

---

## API Examples

### Create an Account

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Account/ \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Acme Corporation",
    "Industry": "Technology",
    "Type": "Customer",
    "Phone": "415-555-0100",
    "Website": "https://www.acme.com",
    "BillingCity": "San Francisco",
    "BillingState": "CA"
  }'
```

### Read an Account

```bash
curl https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Account/001xx000003ABCDEF \
  -H "Authorization: Bearer {token}"
```

### Update an Account

```bash
curl -X PATCH https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Account/001xx000003ABCDEF \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Industry": "Finance",
    "AnnualRevenue": 5000000
  }'
```

---

## Common Picklist Values

### Industry
`Agriculture`, `Apparel`, `Banking`, `Biotechnology`, `Chemicals`, `Communications`, `Construction`, `Consulting`, `Education`, `Electronics`, `Energy`, `Engineering`, `Entertainment`, `Environmental`, `Finance`, `Food & Beverage`, `Government`, `Healthcare`, `Hospitality`, `Insurance`, `Machinery`, `Manufacturing`, `Media`, `Not For Profit`, `Recreation`, `Retail`, `Shipping`, `Technology`, `Telecommunications`, `Transportation`, `Utilities`, `Other`

### Type
`Prospect`, `Customer - Direct`, `Customer - Channel`, `Channel Partner / Reseller`, `Installation Partner`, `Technology Partner`, `Other`

### Account Rating
`Hot`, `Warm`, `Cold`

---

## Tips and Gotchas

- **Person Accounts:** When enabled, Account and Contact merge into a single record. Check `IsPersonAccount` field. Person Accounts have both Account and Contact fields.
- **Account hierarchy:** Use ParentId for up to 5 levels deep. Use reports or SOQL to traverse the hierarchy.
- **Sharing:** Account sharing cascades to related Contacts, Opportunities, and Cases.
- **Merge:** When merging accounts, child records from the losing account are reparented automatically.
- **Record Types:** Different record types can expose different picklist values and page layouts.
- **Account Teams:** Enable Account Teams to share access with specific users without changing ownership.
- **Name field:** Cannot be blank; this is the only strictly required field for Account.
- **External IDs:** Create a custom External ID field for upsert operations from external systems.

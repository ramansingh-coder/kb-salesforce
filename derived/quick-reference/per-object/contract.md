# Contract -- Quick Reference Card

| Property | Value |
|----------|-------|
| **Object Name** | Contract |
| **API Name** | Contract |
| **Key Prefix** | 800 |
| **Label** | Contract |
| **Plural Label** | Contracts |

---

## Required Fields

- **AccountId** (Reference) -- the associated account
- **Status** (Picklist) -- contract status (defaults to "Draft")

---

## Key Fields

| Field | API Name | Type | Description |
|-------|----------|------|-------------|
| Contract ID | Id | id | Unique 18-char identifier |
| Contract Number | ContractNumber | auto number | System-generated number (read-only) |
| Account | AccountId | reference | Associated account (required) |
| Status | Status | picklist | Current status (required) |
| Start Date | StartDate | date | Contract start date |
| End Date | EndDate | date | Contract end date (read-only; computed from StartDate + ContractTerm) |
| Contract Term | ContractTerm | int | Duration in months |
| Owner Expiration Notice | OwnerExpirationNotice | picklist | Days before expiration to notify owner |
| Billing Address | BillingStreet, BillingCity, BillingState, BillingPostalCode, BillingCountry | address | Billing address |
| Shipping Address | ShippingStreet, ShippingCity, ShippingState, ShippingPostalCode, ShippingCountry | address | Shipping address |
| Special Terms | SpecialTerms | textarea | Special contract terms |
| Description | Description | textarea | Free-text description |
| Activated By | ActivatedById | reference | User who activated the contract |
| Activated Date | ActivatedDate | datetime | When the contract was activated |
| Company Signed By | CompanySignedId | reference | User who signed for company |
| Company Signed Date | CompanySignedDate | date | Date company signed |
| Customer Signed By | CustomerSignedId | reference | Contact who signed for customer |
| Customer Signed Date | CustomerSignedDate | date | Date customer signed |
| Owner | OwnerId | reference | Assigned user |

---

## Key Relationships

### Parent Relationships (Contract looks up to)
- **Account** (AccountId) -- required relationship

### Child Relationships
| Child Object | Relationship Name | Foreign Key |
|-------------|-------------------|-------------|
| Order | Orders | ContractId |
| ContractHistory | Histories | ContractId |
| Task | Tasks | WhatId |
| Event | Events | WhatId |
| Note | Notes | ParentId |
| Attachment | Attachments | ParentId |

---

## Common SOQL Queries

```sql
-- Active contracts
SELECT Id, ContractNumber, Account.Name, Status, StartDate, EndDate, ContractTerm
FROM Contract
WHERE Status = 'Activated'
ORDER BY EndDate ASC

-- Contracts expiring soon
SELECT Id, ContractNumber, Account.Name, EndDate, OwnerExpirationNotice
FROM Contract
WHERE Status = 'Activated' AND EndDate = NEXT_90_DAYS
ORDER BY EndDate ASC

-- Contracts by account
SELECT Id, ContractNumber, StartDate, EndDate, Status
FROM Contract
WHERE AccountId = '001xx000003ABCDEF'

-- Contracts with their orders
SELECT Id, ContractNumber, Account.Name,
  (SELECT Id, OrderNumber, Status, TotalAmount FROM Orders)
FROM Contract
WHERE Status = 'Activated'

-- Recently activated contracts
SELECT Id, ContractNumber, Account.Name, ActivatedDate, ActivatedBy.Name
FROM Contract
WHERE ActivatedDate = LAST_N_DAYS:30
ORDER BY ActivatedDate DESC
```

---

## API Examples

### Create a Contract

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Contract/ \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "AccountId": "001xx000003ABCDEF",
    "Status": "Draft",
    "StartDate": "2025-01-01",
    "ContractTerm": 12,
    "SpecialTerms": "Net 30 payment terms"
  }'
```

### Read a Contract

```bash
curl https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Contract/800xx000001ABCDEF \
  -H "Authorization: Bearer {token}"
```

### Update a Contract

```bash
curl -X PATCH https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Contract/800xx000001ABCDEF \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "SpecialTerms": "Net 30 payment terms, 2% early payment discount"
  }'
```

---

## Common Picklist Values

### Status
`Draft`, `In Approval Process`, `Activated`

> **Note:** Once a contract is `Activated`, it cannot be returned to `Draft`. The status progression is one-directional.

### Owner Expiration Notice
`15 Days`, `30 Days`, `45 Days`, `60 Days`, `90 Days`, `120 Days`

---

## Tips and Gotchas

- **Status lifecycle:** Draft -> In Approval Process -> Activated. Once Activated, status cannot revert. You can only set it to Activated via the API by setting `Status = 'Activated'`.
- **EndDate is read-only:** It is computed as StartDate + ContractTerm (months). You cannot set it directly. Set StartDate and ContractTerm instead.
- **ContractNumber is auto-generated:** You cannot set or modify it. It is assigned upon record creation.
- **Activation via API:** To activate, update `Status` to `Activated`. The system will auto-populate `ActivatedById` and `ActivatedDate`.
- **Billing/Shipping addresses:** These default from the associated Account but can be overridden.
- **Orders linkage:** Contracts can have associated Orders. An Order's ContractId field links it to a Contract.
- **Expiration notices:** Use `OwnerExpirationNotice` to configure automatic email notifications before contract expiry.
- **Field History Tracking:** Enable on the Contract object to track changes to Status, StartDate, and other critical fields.
- **No standard approval process:** While Status includes "In Approval Process", you must configure a custom Approval Process to use this status transition.

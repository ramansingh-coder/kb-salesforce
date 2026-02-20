# Opportunity -- Quick Reference Card

| Property | Value |
|----------|-------|
| **Object Name** | Opportunity |
| **API Name** | Opportunity |
| **Key Prefix** | 006 |
| **Label** | Opportunity |
| **Plural Label** | Opportunities |

---

## Required Fields

- **Name** (Text, 120 chars) -- opportunity name
- **StageName** (Picklist) -- current stage in sales process
- **CloseDate** (Date) -- expected close date

---

## Key Fields

| Field | API Name | Type | Description |
|-------|----------|------|-------------|
| Opportunity ID | Id | id | Unique 18-char identifier |
| Opportunity Name | Name | string | Deal name (required) |
| Account | AccountId | reference | Lookup to Account |
| Stage | StageName | picklist | Current sales stage (required) |
| Close Date | CloseDate | date | Expected close date (required) |
| Amount | Amount | currency | Deal value |
| Probability | Probability | percent | Win probability (auto-set by stage) |
| Type | Type | picklist | Type of opportunity |
| Lead Source | LeadSource | picklist | Source of the opportunity |
| Next Step | NextStep | string | Description of next action |
| Description | Description | textarea | Free-text description |
| Is Closed | IsClosed | boolean | Whether the opportunity is closed (read-only) |
| Is Won | IsWon | boolean | Whether the opportunity was won (read-only) |
| Forecast Category | ForecastCategoryName | picklist | Forecast classification |
| Owner | OwnerId | reference | Assigned user |
| Campaign | CampaignId | reference | Primary campaign source |
| Pricebook | Pricebook2Id | reference | Associated price book |
| Has Line Items | HasOpportunityLineItem | boolean | Whether line items exist (read-only) |

---

## Key Relationships

### Parent Relationships (Opportunity looks up to)
- **Account** (AccountId)
- **Campaign** (CampaignId) -- primary campaign source
- **Pricebook** (Pricebook2Id)

### Child Relationships
| Child Object | Relationship Name | Foreign Key |
|-------------|-------------------|-------------|
| OpportunityLineItem | OpportunityLineItems | OpportunityId |
| OpportunityContactRole | OpportunityContactRoles | OpportunityId |
| OpportunityHistory | OpportunityHistories | OpportunityId |
| OpportunityFieldHistory | -- | OpportunityId |
| Task | Tasks | WhatId |
| Event | Events | WhatId |
| Note | Notes | ParentId |
| Attachment | Attachments | ParentId |

---

## Common SOQL Queries

```sql
-- Open pipeline by stage
SELECT StageName, COUNT(Id) cnt, SUM(Amount) totalAmount
FROM Opportunity
WHERE IsClosed = false
GROUP BY StageName
ORDER BY SUM(Amount) DESC

-- Opportunities closing this month
SELECT Id, Name, Amount, StageName, CloseDate, Account.Name
FROM Opportunity
WHERE CloseDate = THIS_MONTH AND IsClosed = false
ORDER BY Amount DESC

-- Won opportunities this year
SELECT Id, Name, Amount, CloseDate, Account.Name, OwnerId
FROM Opportunity
WHERE IsWon = true AND CloseDate = THIS_YEAR

-- Opportunity with products
SELECT Id, Name, Amount,
  (SELECT Id, PricebookEntry.Product2.Name, Quantity, TotalPrice FROM OpportunityLineItems)
FROM Opportunity
WHERE Id = '006xx000001ABCDEF'

-- Stale opportunities (no activity in 30 days)
SELECT Id, Name, StageName, LastActivityDate, Amount
FROM Opportunity
WHERE IsClosed = false AND LastActivityDate < LAST_N_DAYS:30
ORDER BY Amount DESC
```

---

## API Examples

### Create an Opportunity

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Opportunity/ \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Acme - Enterprise License",
    "AccountId": "001xx000003ABCDEF",
    "StageName": "Prospecting",
    "CloseDate": "2025-03-31",
    "Amount": 50000,
    "Type": "New Customer"
  }'
```

### Read an Opportunity

```bash
curl https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Opportunity/006xx000001ABCDEF \
  -H "Authorization: Bearer {token}"
```

### Update an Opportunity

```bash
curl -X PATCH https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Opportunity/006xx000001ABCDEF \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "StageName": "Negotiation/Review",
    "Amount": 55000,
    "NextStep": "Send final proposal"
  }'
```

---

## Common Picklist Values

### StageName (Default Sales Process)
`Prospecting`, `Qualification`, `Needs Analysis`, `Value Proposition`, `Id. Decision Makers`, `Perception Analysis`, `Proposal/Price Quote`, `Negotiation/Review`, `Closed Won`, `Closed Lost`

### Type
`Existing Customer - Upgrade`, `Existing Customer - Replacement`, `Existing Customer - Downgrade`, `New Customer`

### Lead Source
`Web`, `Phone Inquiry`, `Partner Referral`, `Purchased List`, `Other`

### Forecast Category
`Omitted`, `Pipeline`, `Best Case`, `Commit`, `Closed`

---

## Tips and Gotchas

- **Stage-Probability mapping:** Each stage has a default probability. Changing StageName auto-updates Probability unless overridden.
- **IsClosed and IsWon:** These are read-only formula fields derived from StageName. You cannot set them directly; set StageName instead.
- **Pricebook requirement:** If you add OpportunityLineItems, you must first set a Pricebook2Id on the Opportunity. Add to the Standard Pricebook entry before custom pricebooks.
- **Amount vs. Line Items:** If HasOpportunityLineItem is true, Amount is a roll-up of line items and cannot be directly edited.
- **Big Deal Alerts:** Configure Big Deal alerts to notify leadership when opportunities exceed a threshold.
- **Opportunity History:** Stage changes are automatically tracked in OpportunityHistory (if field history tracking is enabled).
- **Contact Roles:** Always associate at least one Contact via OpportunityContactRole for better reporting and attribution.
- **Campaign Influence:** Use CampaignId for primary campaign source. Use CampaignInfluence (multi-touch) for advanced attribution.
- **Fiscal Year:** Date literals like THIS_FISCAL_YEAR depend on your org's fiscal year settings.

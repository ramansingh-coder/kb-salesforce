# Campaign -- Quick Reference Card

| Property | Value |
|----------|-------|
| **Object Name** | Campaign |
| **API Name** | Campaign |
| **Key Prefix** | 701 |
| **Label** | Campaign |
| **Plural Label** | Campaigns |

---

## Required Fields

- **Name** (Text, 255 chars) -- the campaign name

---

## Key Fields

| Field | API Name | Type | Description |
|-------|----------|------|-------------|
| Campaign ID | Id | id | Unique 18-char identifier |
| Campaign Name | Name | string | Campaign name (required) |
| Is Active | IsActive | boolean | Whether the campaign is currently active |
| Type | Type | picklist | Campaign type |
| Status | Status | picklist | Campaign status |
| Start Date | StartDate | date | Campaign start date |
| End Date | EndDate | date | Campaign end date |
| Description | Description | textarea | Campaign description |
| Budgeted Cost | BudgetedCost | currency | Planned campaign cost |
| Actual Cost | ActualCost | currency | Actual campaign cost |
| Expected Revenue | ExpectedRevenue | currency | Expected revenue from campaign |
| Expected Response | ExpectedResponse | percent | Expected response rate |
| Num Sent | NumberSent | double | Number of individuals targeted |
| Parent Campaign | ParentId | reference | Parent campaign for hierarchy |
| Owner | OwnerId | reference | Assigned user |
| Number of Leads | NumberOfLeads | int | Count of leads (read-only) |
| Number of Contacts | NumberOfContacts | int | Count of contacts (read-only) |
| Number of Responses | NumberOfResponses | int | Count of responded members (read-only) |
| Number of Converted Leads | NumberOfConvertedLeads | int | Count of converted leads (read-only) |
| Number of Opportunities | NumberOfOpportunities | int | Count of related opportunities (read-only) |
| Number of Won Opportunities | NumberOfWonOpportunities | int | Count of won opportunities (read-only) |
| Amount All Opportunities | AmountAllOpportunities | currency | Total amount of all related opportunities (read-only) |
| Amount Won Opportunities | AmountWonOpportunities | currency | Total amount of won opportunities (read-only) |

---

## Key Relationships

### Parent Relationships (Campaign looks up to)
- **Parent Campaign** (ParentId) -- self-referential hierarchy

### Child Relationships
| Child Object | Relationship Name | Foreign Key |
|-------------|-------------------|-------------|
| CampaignMember | CampaignMembers | CampaignId |
| Campaign (children) | ChildCampaigns | ParentId |
| Opportunity | Opportunities | CampaignId |
| CampaignMemberStatus | CampaignMemberStatuses | CampaignId |
| Task | Tasks | WhatId |
| Event | Events | WhatId |
| Attachment | Attachments | ParentId |

---

## Common SOQL Queries

```sql
-- Active campaigns
SELECT Id, Name, Type, Status, StartDate, EndDate, IsActive,
  BudgetedCost, ActualCost, ExpectedRevenue
FROM Campaign
WHERE IsActive = true
ORDER BY StartDate DESC

-- Campaign ROI analysis
SELECT Id, Name, ActualCost, AmountAllOpportunities, AmountWonOpportunities,
  NumberOfWonOpportunities, NumberOfLeads, NumberOfContacts
FROM Campaign
WHERE Status = 'Completed' AND ActualCost > 0
ORDER BY AmountWonOpportunities DESC

-- Campaign hierarchy
SELECT Id, Name, ParentId, Parent.Name, Type, Status
FROM Campaign
WHERE ParentId != null

-- Campaigns by type with cost totals
SELECT Type, COUNT(Id) cnt, SUM(ActualCost) totalCost, SUM(AmountWonOpportunities) totalRevenue
FROM Campaign
WHERE Type != null
GROUP BY Type

-- Campaigns with member counts
SELECT Id, Name, NumberOfLeads, NumberOfContacts, NumberOfResponses, NumberOfConvertedLeads
FROM Campaign
WHERE IsActive = true AND (NumberOfLeads > 0 OR NumberOfContacts > 0)
ORDER BY NumberOfResponses DESC
```

---

## API Examples

### Create a Campaign

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Campaign/ \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Q1 2025 Email Campaign",
    "Type": "Email",
    "Status": "Planned",
    "IsActive": true,
    "StartDate": "2025-01-15",
    "EndDate": "2025-03-31",
    "BudgetedCost": 5000,
    "ExpectedRevenue": 50000,
    "Description": "Quarterly email campaign targeting enterprise prospects"
  }'
```

### Read a Campaign

```bash
curl https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Campaign/701xx000001ABCDEF \
  -H "Authorization: Bearer {token}"
```

### Update a Campaign

```bash
curl -X PATCH https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Campaign/701xx000001ABCDEF \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Status": "In Progress",
    "ActualCost": 4200,
    "NumberSent": 15000
  }'
```

### Add a Campaign Member

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/sobjects/CampaignMember/ \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "CampaignId": "701xx000001ABCDEF",
    "LeadId": "00Qxx000001GHIJKL",
    "Status": "Sent"
  }'
```

---

## Common Picklist Values

### Type
`Conference`, `Webinar`, `Trade Show`, `Public Relations`, `Partners`, `Referral Program`, `Advertisement`, `Banner Ads`, `Direct Mail`, `Email`, `Telemarketing`, `Other`

### Status
`Planned`, `In Progress`, `Completed`, `Aborted`

### Campaign Member Status (Default)
`Sent`, `Responded`

> **Note:** Campaign Member statuses are customizable per campaign. Add custom statuses like "Registered", "Attended", "No Show" via the Campaign Member Status related list.

---

## Tips and Gotchas

- **Only Name is required.** All other fields are optional, but setting Type, Status, IsActive, and dates is strongly recommended.
- **Campaign Members:** Members can be Leads OR Contacts (not both for the same person). Use CampaignMember junction object.
- **Campaign Influence:** The CampaignId on Opportunity tracks primary campaign source. For multi-touch attribution, use Campaign Influence (CampaignInfluence object).
- **Hierarchical roll-ups:** Statistics fields (NumberOfLeads, AmountAllOpportunities, etc.) can roll up through the campaign hierarchy to parent campaigns.
- **Campaign Member Status:** Customize member statuses per campaign. The "Responded" checkbox on CampaignMemberStatus determines which statuses count as responses.
- **Read-only statistics:** Fields like NumberOfLeads, NumberOfContacts, AmountAllOpportunities are system-calculated and cannot be set directly.
- **Adding members in bulk:** Use Data Loader or Bulk API to add thousands of CampaignMembers. Maximum 50,000 members per campaign in some editions.
- **Connected Campaigns (Pardot):** If using Pardot (Account Engagement), Campaigns can be connected to Pardot campaigns for unified reporting.
- **Campaign ROI formula:** ROI = ((AmountWonOpportunities - ActualCost) / ActualCost) * 100. This is not a built-in field; create a formula field.
- **Parent Campaigns:** Use campaign hierarchy (up to 5 levels) to organize campaigns by initiative, quarter, or program.

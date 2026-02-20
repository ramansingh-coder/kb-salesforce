# Campaign Management Workflow

## Overview

The Campaign Management workflow covers the complete lifecycle of marketing campaigns in Salesforce, from initial planning through execution, response tracking, attribution, and ROI analysis. This process centers on the Campaign object and its relationships with Leads, Contacts, Opportunities, and CampaignMember records.

### Process Flow Diagram

```
+-----------+     +-------------+     +--------------+
|  CAMPAIGN | --> |  CAMPAIGN   | --> |  RESPONSE    |
|  Planning |     |  Execution  |     |  Tracking    |
| (Budget,  |     | (Members,   |     | (Status,     |
|  Targets) |     |  Channels)  |     |  Engagement) |
+-----------+     +-------------+     +--------------+
                                            |
                                            v
+-----------+     +-------------+     +--------------+
| REPORTING | <-- |  ROI        | <-- | LEAD/OPP     |
| & Insights|     |  Analysis   |     | Attribution  |
+-----------+     +-------------+     +--------------+
```

### Campaign Lifecycle

```
Planned --> In Progress --> Completed --> Aborted (optional)
```

---

## Phase 1: Campaign Planning

### Campaign Creation and Hierarchy

Campaigns can be organized in parent-child hierarchies using the `ParentId` field:

```
Annual Marketing Plan (Parent)
├── Q1 Product Launch (Child)
│   ├── Email Blast - Product Launch (Grandchild)
│   ├── Webinar - Product Demo (Grandchild)
│   └── Trade Show - TechConf 2026 (Grandchild)
├── Q2 Brand Awareness (Child)
│   ├── Social Media Campaign (Grandchild)
│   └── Content Marketing Push (Grandchild)
└── Q3 Customer Retention (Child)
    ├── Customer Appreciation Event (Grandchild)
    └── Loyalty Program Launch (Grandchild)
```

**Campaign Hierarchy Query:**
```sql
-- Query campaign hierarchy (parent and children)
SELECT Id, Name, ParentId, Parent.Name,
       Type, Status, StartDate, EndDate,
       BudgetedCost, ActualCost, ExpectedRevenue,
       NumberOfLeads, NumberOfResponses,
       NumberOfOpportunities, NumberOfWonOpportunities
FROM Campaign
WHERE ParentId = :parentCampaignId
ORDER BY StartDate

-- Query top-level campaigns
SELECT Id, Name, Type, Status,
       (SELECT Id, Name, Type, Status FROM ChildCampaigns)
FROM Campaign
WHERE ParentId = null
  AND IsActive = true
ORDER BY StartDate DESC
```

### Campaign Type and Status Setup

**Campaign Types:**

| Type | Description | Example |
|------|-------------|---------|
| Conference | In-person event or conference | Annual User Conference |
| Webinar | Online presentation | Product Demo Webinar |
| Email | Email campaign | Monthly Newsletter |
| Direct Mail | Physical mail campaign | Holiday Mailer |
| Advertisement | Paid ads (digital or print) | Google Ads Campaign |
| Telemarketing | Outbound calling campaign | Q1 Outreach |
| Partners | Partner-driven campaign | Reseller Program |
| Referral Program | Customer referral initiative | Refer-a-Friend |
| Social Media | Social platform campaigns | LinkedIn Sponsored |
| Content Marketing | Blog, whitepaper, video | Industry Report 2026 |
| Trade Show | Exhibit at trade show | CES 2026 Booth |
| Public Relations | PR initiative | Press Release - New Product |

**Campaign Status Values:**

| Status | Description |
|--------|-------------|
| Planned | Campaign is being planned |
| In Progress | Campaign is currently active |
| Completed | Campaign has finished |
| Aborted | Campaign was cancelled |

### Budget Planning

**Budget-Related Fields:**

| Field | API Name | Description |
|-------|----------|-------------|
| Budgeted Cost | `BudgetedCost` | Planned campaign spend |
| Actual Cost | `ActualCost` | Actual spend to date |
| Expected Revenue | `ExpectedRevenue` | Anticipated revenue from campaign |
| Expected Response | `ExpectedResponse` | Predicted response rate (%) |
| Num Sent | `NumberSent` | Number of individuals targeted |

**Budget Planning Example:**
```sql
-- Campaign budget summary
SELECT Name, Type, Status,
       BudgetedCost, ActualCost,
       (BudgetedCost - ActualCost) RemainingBudget,
       ExpectedRevenue,
       NumberSent, ExpectedResponse
FROM Campaign
WHERE IsActive = true
  AND StartDate = THIS_FISCAL_YEAR
ORDER BY BudgetedCost DESC
```

### Target Audience Definition

**Audience Segmentation Approach:**

| Segment | Criteria | Source |
|---------|----------|--------|
| Prospects | Leads with Rating = Hot or Warm | Lead object |
| Existing Customers | Contacts on active Accounts | Contact + Account |
| Lapsed Customers | No Opportunity in 12 months | Account + Opportunity history |
| Industry-Specific | Account.Industry = target | Account object |
| Geographic | State/Country targeting | Lead/Contact address fields |
| Engagement-Based | Opened prior emails, attended events | CampaignMember history |

```sql
-- Build target audience: Hot leads in technology industry
SELECT Id, Name, Email, Company, Industry, Rating
FROM Lead
WHERE Rating IN ('Hot', 'Warm')
  AND Industry = 'Technology'
  AND IsConverted = false
  AND HasOptedOutOfEmail = false

-- Build target audience: Active customer contacts
SELECT Id, Name, Email, Account.Name, Account.Industry
FROM Contact
WHERE Account.Type = 'Customer'
  AND HasOptedOutOfEmail = false
  AND Email != null
```

---

## Phase 2: Campaign Execution

### CampaignMember Management

The `CampaignMember` junction object links Leads and Contacts to Campaigns.

**Adding Leads to a Campaign:**
```apex
// Add individual Lead
CampaignMember cm = new CampaignMember();
cm.CampaignId = campaignId;
cm.LeadId = leadId;
cm.Status = 'Sent';
insert cm;

// Bulk add Leads from a list view or report
List<CampaignMember> members = new List<CampaignMember>();
for (Lead l : targetLeads) {
    members.add(new CampaignMember(
        CampaignId = campaignId,
        LeadId = l.Id,
        Status = 'Sent'
    ));
}
insert members;
```

**Adding Contacts to a Campaign:**
```apex
CampaignMember cm = new CampaignMember();
cm.CampaignId = campaignId;
cm.ContactId = contactId;
cm.Status = 'Sent';
insert cm;
```

**Key CampaignMember Fields:**

| Field | API Name | Description |
|-------|----------|-------------|
| Campaign | `CampaignId` | Associated campaign (required) |
| Lead | `LeadId` | Associated lead (Lead or Contact required) |
| Contact | `ContactId` | Associated contact (Lead or Contact required) |
| Status | `Status` | Member status in campaign |
| First Responded Date | `FirstRespondedDate` | Date of first response |
| Has Responded | `HasResponded` | Whether member has responded |

**CampaignMember Query:**
```sql
SELECT Id, CampaignId, Campaign.Name,
       LeadId, Lead.Name, Lead.Email,
       ContactId, Contact.Name, Contact.Email,
       Status, HasResponded, FirstRespondedDate
FROM CampaignMember
WHERE CampaignId = :campaignId
ORDER BY Status, CreatedDate
```

### CampaignMember Status Tracking

Each Campaign defines its own set of member statuses.

**CampaignMemberStatus Object:**

```sql
-- Query available statuses for a campaign
SELECT Id, Label, SortOrder, IsDefault, HasResponded, CampaignId
FROM CampaignMemberStatus
WHERE CampaignId = :campaignId
ORDER BY SortOrder
```

**Common Status Configurations by Campaign Type:**

| Campaign Type | Statuses | Responded? |
|---------------|----------|------------|
| Email | Sent, Opened, Clicked, Responded, Bounced, Unsubscribed | Opened+, Clicked, Responded |
| Webinar | Invited, Registered, Attended, No Show | Registered, Attended |
| Trade Show | Invited, Visited Booth, Demo Requested, Follow-up Needed | Visited Booth+, Demo Requested |
| Direct Mail | Sent, Received, Responded | Responded |
| Conference | Invited, Registered, Attended, Spoke With Rep | Registered, Attended, Spoke With Rep |

**Configuring Custom Statuses:**
```apex
// Add custom status to a campaign
CampaignMemberStatus cms = new CampaignMemberStatus();
cms.CampaignId = campaignId;
cms.Label = 'Demo Requested';
cms.HasResponded = true;
cms.SortOrder = 4;
insert cms;
```

### Email Campaigns Integration

**Salesforce Email Campaign Options:**

| Tool | Capability | Scale |
|------|-----------|-------|
| Mass Email (Salesforce) | Basic email to Leads/Contacts | 5,000/day |
| Pardot / Account Engagement | Marketing automation, nurture | Enterprise scale |
| Marketing Cloud | Advanced email marketing | Enterprise scale |
| Salesforce Send (via MC Connect) | Send from within Salesforce | Via Marketing Cloud |

**Email Campaign Tracking:**
```sql
-- Track email campaign engagement
SELECT Status,
       COUNT(Id) MemberCount,
       SUM(CASE WHEN HasResponded = true THEN 1 ELSE 0 END) RespondedCount
FROM CampaignMember
WHERE CampaignId = :emailCampaignId
GROUP BY Status
```

### Event Management

**Event Campaign Fields:**

| Field | Description |
|-------|-------------|
| `StartDate` | Event start date |
| `EndDate` | Event end date |
| `Type` | Conference / Webinar / Seminar |
| `Description` | Event details, agenda |
| Custom: `Venue__c` | Event location |
| Custom: `Max_Attendees__c` | Capacity limit |
| Custom: `Registration_URL__c` | Registration link |

**Event Registration Tracking:**
```sql
-- Event attendance summary
SELECT Status,
       COUNT(Id) MemberCount
FROM CampaignMember
WHERE CampaignId = :eventCampaignId
GROUP BY Status
-- Example output: Invited: 500, Registered: 200, Attended: 150, No Show: 50
```

### Status: Planned to In Progress

```
Planned --> In Progress
```

Update Campaign status when execution begins:
```sql
UPDATE Campaign
SET Status = 'In Progress'
WHERE Id = :campaignId
```

---

## Phase 3: Response Tracking

### CampaignMember Status Updates

**Response Progression:**
```
Sent --> Opened --> Clicked --> Responded
                                  |
                              Lead Created or
                              Opportunity Created
```

**Bulk Status Update (Apex):**
```apex
// Update campaign members who attended a webinar
List<CampaignMember> attendees = [
    SELECT Id, Status
    FROM CampaignMember
    WHERE CampaignId = :webinarCampaignId
      AND ContactId IN :attendeeContactIds
];

for (CampaignMember cm : attendees) {
    cm.Status = 'Attended';
}
update attendees;
```

**API Status Update:**
```json
PATCH /services/data/vXX.0/sobjects/CampaignMember/{campaignMemberId}
{
  "Status": "Responded"
}
```

### Web Form Responses (Web-to-Lead with Campaign Attribution)

**Web-to-Lead with Campaign Tracking:**
```html
<form action="https://webto.salesforce.com/servlet/servlet.WebToLead" method="POST">
  <input type="hidden" name="oid" value="00Dxxxxxxxxxxxxxxx">
  <input type="hidden" name="Campaign_ID" value="701xxxxxxxxxxxxxxx">
  <input type="hidden" name="member_status" value="Responded">

  <input name="first_name" type="text" placeholder="First Name" />
  <input name="last_name" type="text" placeholder="Last Name" />
  <input name="email" type="text" placeholder="Email" />
  <input name="company" type="text" placeholder="Company" />

  <input type="submit" value="Download Whitepaper" />
</form>
```

When submitted:
1. Lead is created with `LeadSource` and Campaign attribution
2. CampaignMember record is created linking Lead to Campaign
3. CampaignMember status is set to the specified `member_status`

### NumberOfResponses Tracking

The `NumberOfResponses` field on Campaign is a **roll-up count** of CampaignMembers where `HasResponded = true`.

```sql
-- Campaign response metrics
SELECT Id, Name,
       NumberSent,
       NumberOfResponses,
       (NumberOfResponses / NULLIF(NumberSent, 0)) * 100 ResponseRate
FROM Campaign
WHERE Id = :campaignId
```

**Response Rate by Campaign Type:**
```sql
SELECT Type,
       COUNT(Id) CampaignCount,
       SUM(NumberSent) TotalSent,
       SUM(NumberOfResponses) TotalResponses,
       AVG(NumberOfResponses) AvgResponses
FROM Campaign
WHERE Status = 'Completed'
  AND StartDate = THIS_FISCAL_YEAR
GROUP BY Type
ORDER BY SUM(NumberOfResponses) DESC
```

### Lead Generation Tracking

The `NumberOfLeads` field on Campaign counts the Lead-type CampaignMembers.

```sql
-- Leads generated by campaign
SELECT Id, Name, Type,
       NumberOfLeads,
       NumberOfResponses,
       NumberOfConvertedLeads
FROM Campaign
WHERE IsActive = true
ORDER BY NumberOfLeads DESC
```

```sql
-- Detail: Leads created from a specific campaign
SELECT Id, Name, Email, Company, Status, Rating,
       CreatedDate, ConvertedDate, IsConverted
FROM Lead
WHERE Id IN (
    SELECT LeadId
    FROM CampaignMember
    WHERE CampaignId = :campaignId
      AND LeadId != null
)
ORDER BY CreatedDate DESC
```

---

## Phase 4: Lead/Opportunity Attribution

### Opportunity.CampaignId (Primary Campaign Source)

The `CampaignId` field on Opportunity represents the **Primary Campaign Source** -- the single campaign that gets primary credit for the opportunity.

**How Primary Campaign Source is Set:**
1. **Automatic (Lead Conversion):** When a Lead is converted, the most recent Campaign the Lead responded to becomes the Primary Campaign Source on the new Opportunity
2. **Manual:** Sales rep manually sets the CampaignId on the Opportunity
3. **API:** Set programmatically via API or Apex

```sql
-- Opportunities by primary campaign source
SELECT Campaign.Name, Campaign.Type,
       COUNT(Id) OpportunityCount,
       SUM(Amount) TotalAmount,
       SUM(CASE WHEN IsWon = true THEN Amount ELSE 0 END) WonAmount,
       SUM(CASE WHEN IsWon = true THEN 1 ELSE 0 END) WonCount
FROM Opportunity
WHERE CampaignId != null
  AND CloseDate = THIS_FISCAL_YEAR
GROUP BY Campaign.Name, Campaign.Type
ORDER BY SUM(Amount) DESC
```

### Campaign Influence (Multi-Touch Attribution)

Campaign Influence allows multiple campaigns to share credit for an Opportunity.

**CampaignInfluence Object:**

| Field | API Name | Description |
|-------|----------|-------------|
| Campaign | `CampaignId` | Influencing campaign |
| Opportunity | `OpportunityId` | Influenced opportunity |
| Influence (%) | `Influence` | Percentage of influence (0-100) |
| Revenue Share | `RevenueShare` | Dollar amount attributed |
| Contact | `ContactId` | Contact who was campaign member |

```sql
-- Multi-touch attribution report
SELECT Campaign.Name, Campaign.Type,
       OpportunityId, Opportunity.Name, Opportunity.Amount,
       Influence, RevenueShare,
       Contact.Name
FROM CampaignInfluence
WHERE Opportunity.CloseDate = THIS_FISCAL_YEAR
  AND Opportunity.IsWon = true
ORDER BY Opportunity.Amount DESC, Influence DESC
```

**Attribution Models:**

| Model | Description |
|-------|-------------|
| Primary Campaign Source | 100% credit to primary campaign |
| Even Distribution | Equal credit across all influencing campaigns |
| First Touch | 100% credit to first campaign interaction |
| Last Touch | 100% credit to last campaign before opportunity created |
| Custom Model | Weighted attribution based on custom rules |
| Time Decay | More credit to campaigns closer to opportunity creation |

### NumberOfOpportunities and NumberOfWonOpportunities

These are roll-up fields on Campaign from Opportunities where the Campaign is the Primary Campaign Source.

| Campaign Field | API Name | Description |
|----------------|----------|-------------|
| Opportunities | `NumberOfOpportunities` | Count of associated Opportunities |
| Won Opportunities | `NumberOfWonOpportunities` | Count of Closed Won Opportunities |
| Amount All Opps | `AmountAllOpportunities` | Sum of all associated Opportunity Amounts |
| Amount Won Opps | `AmountWonOpportunities` | Sum of Closed Won Opportunity Amounts |

```sql
-- Campaign pipeline and revenue attribution
SELECT Id, Name, Type, Status,
       NumberOfLeads,
       NumberOfConvertedLeads,
       NumberOfOpportunities,
       NumberOfWonOpportunities,
       AmountAllOpportunities,
       AmountWonOpportunities,
       ActualCost
FROM Campaign
WHERE StartDate = THIS_FISCAL_YEAR
  AND NumberOfOpportunities > 0
ORDER BY AmountWonOpportunities DESC
```

### AmountAllOpportunities, AmountWonOpportunities

These currency fields aggregate Opportunity amounts:

```sql
-- Revenue attribution by campaign
SELECT Name, Type,
       AmountAllOpportunities Pipeline,
       AmountWonOpportunities ClosedRevenue,
       (AmountWonOpportunities / NULLIF(AmountAllOpportunities, 0)) * 100 WinRate,
       ActualCost,
       (AmountWonOpportunities - ActualCost) NetRevenue
FROM Campaign
WHERE AmountAllOpportunities > 0
  AND StartDate = THIS_FISCAL_YEAR
ORDER BY AmountWonOpportunities DESC
```

---

## Phase 5: ROI Analysis

### ROI Formula

**Standard ROI Calculation:**
```
ROI = (AmountWonOpportunities - ActualCost) / ActualCost * 100
```

**Campaign ROI Query:**
```sql
SELECT Name, Type, Status,
       ActualCost,
       AmountWonOpportunities,
       (AmountWonOpportunities - ActualCost) NetGain,
       CASE
           WHEN ActualCost > 0
           THEN ((AmountWonOpportunities - ActualCost) / ActualCost) * 100
           ELSE 0
       END ROI_Percentage
FROM Campaign
WHERE ActualCost > 0
  AND Status = 'Completed'
ORDER BY ((AmountWonOpportunities - ActualCost) / ActualCost) DESC
```

**Note:** The above SOQL uses pseudo-calculations for illustration. In practice, use formula fields or report formulas since SOQL does not support inline arithmetic in SELECT.

### Campaign Hierarchy Rollup Fields

Parent campaigns automatically roll up statistics from child campaigns:

| Rollup Field | Description |
|--------------|-------------|
| Total Num Sent | Sum of NumberSent across hierarchy |
| Total Responses | Sum of NumberOfResponses across hierarchy |
| Total Leads | Sum of NumberOfLeads across hierarchy |
| Total Converted Leads | Sum of converted leads |
| Total Opportunities | Sum of NumberOfOpportunities |
| Total Won Opportunities | Sum of NumberOfWonOpportunities |
| Total Value Opportunities | Sum of AmountAllOpportunities |
| Total Value Won Opportunities | Sum of AmountWonOpportunities |
| Total Budgeted Cost | Sum of BudgetedCost |
| Total Actual Cost | Sum of ActualCost |

```sql
-- Hierarchy rollup view (parent campaign)
SELECT Id, Name,
       NumberOfLeads, HierarchyNumberOfLeads,
       NumberOfResponses, HierarchyNumberOfResponses,
       NumberOfOpportunities, HierarchyNumberOfOpportunities,
       AmountWonOpportunities, HierarchyAmountWonOpportunities,
       ActualCost, HierarchyActualCost
FROM Campaign
WHERE Id = :parentCampaignId
```

### Cost per Lead, Cost per Opportunity

| Metric | Formula |
|--------|---------|
| Cost per Lead (CPL) | `ActualCost / NumberOfLeads` |
| Cost per Response | `ActualCost / NumberOfResponses` |
| Cost per Opportunity (CPO) | `ActualCost / NumberOfOpportunities` |
| Cost per Won Opportunity | `ActualCost / NumberOfWonOpportunities` |
| Cost per Dollar of Revenue | `ActualCost / AmountWonOpportunities` |

**Report Formula Fields:**
```
CPL = IF(NumberOfLeads > 0, ActualCost / NumberOfLeads, 0)
CPO = IF(NumberOfOpportunities > 0, ActualCost / NumberOfOpportunities, 0)
ROI = IF(ActualCost > 0, (AmountWonOpportunities - ActualCost) / ActualCost * 100, 0)
```

### Conversion Rates

| Conversion Metric | Formula |
|-------------------|---------|
| Response Rate | `NumberOfResponses / NumberSent * 100` |
| Lead Conversion Rate | `NumberOfConvertedLeads / NumberOfLeads * 100` |
| Lead-to-Opportunity Rate | `NumberOfOpportunities / NumberOfLeads * 100` |
| Opportunity Win Rate | `NumberOfWonOpportunities / NumberOfOpportunities * 100` |
| End-to-End Conversion | `NumberOfWonOpportunities / NumberSent * 100` |

### Status: In Progress to Completed

```
In Progress --> Completed
```

Update Campaign status when execution finishes:
```sql
UPDATE Campaign
SET Status = 'Completed',
    EndDate = TODAY
WHERE Id = :campaignId
```

---

## Phase 6: Reporting

### Campaign Performance Reports

**Standard Campaign Reports:**

| Report Type | Description | Key Fields |
|-------------|-------------|------------|
| Campaigns with Campaign Members | Member-level detail | Campaign, Member, Status |
| Campaign Revenue | Revenue attribution | Campaign, Opportunities, Amount |
| Campaign ROI | Return on investment | Campaign, Cost, Revenue, ROI |
| Campaign Member Analysis | Response analysis | Campaign, Status, Responded |

**Campaign Performance Dashboard Components:**

| Component | Type | Metric |
|-----------|------|--------|
| Active Campaigns | Table | Name, Status, Budget, Responses |
| Campaign ROI Ranking | Bar Chart | Top campaigns by ROI |
| Lead Generation by Campaign | Bar Chart | Leads per campaign |
| Response Rate Trend | Line Chart | Monthly response rates |
| Pipeline by Campaign Source | Funnel | Leads > Opps > Won |
| Budget vs. Actual | Bar Chart | Budget utilization |

### Campaign ROI Reports

```sql
-- Comprehensive ROI report
SELECT Name, Type, Status,
       StartDate, EndDate,
       BudgetedCost, ActualCost,
       NumberSent, NumberOfResponses,
       NumberOfLeads, NumberOfConvertedLeads,
       NumberOfOpportunities, NumberOfWonOpportunities,
       AmountAllOpportunities, AmountWonOpportunities,
       ExpectedRevenue
FROM Campaign
WHERE Status IN ('Completed', 'In Progress')
  AND StartDate = THIS_FISCAL_YEAR
ORDER BY AmountWonOpportunities DESC
```

### Campaign Member Reports

```sql
-- Campaign member engagement funnel
SELECT Campaign.Name, Campaign.Type,
       Status,
       COUNT(Id) MemberCount,
       SUM(CASE WHEN HasResponded = true THEN 1 ELSE 0 END) RespondedCount
FROM CampaignMember
WHERE Campaign.StartDate = THIS_FISCAL_YEAR
GROUP BY Campaign.Name, Campaign.Type, Status
ORDER BY Campaign.Name, Status
```

```sql
-- Members who responded but haven't converted
SELECT cm.Campaign.Name,
       cm.Lead.Name, cm.Lead.Email, cm.Lead.Company,
       cm.Lead.Status, cm.Lead.Rating,
       cm.Status, cm.FirstRespondedDate
FROM CampaignMember cm
WHERE cm.HasResponded = true
  AND cm.LeadId != null
  AND cm.Lead.IsConverted = false
  AND cm.Campaign.Status = 'Completed'
ORDER BY cm.FirstRespondedDate DESC
```

### Multi-Campaign Comparison

```sql
-- Compare campaigns of the same type
SELECT Name, Type, Status,
       ActualCost,
       NumberSent,
       NumberOfResponses,
       NumberOfLeads,
       NumberOfOpportunities,
       NumberOfWonOpportunities,
       AmountWonOpportunities
FROM Campaign
WHERE Type = 'Webinar'
  AND StartDate = THIS_FISCAL_YEAR
ORDER BY AmountWonOpportunities DESC
```

**Comparison Metrics:**

| Metric | Campaign A | Campaign B | Campaign C |
|--------|-----------|-----------|-----------|
| Sent | 5,000 | 3,000 | 8,000 |
| Responses | 750 (15%) | 600 (20%) | 960 (12%) |
| Leads Generated | 200 | 150 | 300 |
| Opportunities | 40 | 35 | 55 |
| Won Deals | 10 | 12 | 15 |
| Revenue Won | $250K | $300K | $375K |
| Cost | $15K | $10K | $25K |
| ROI | 1,567% | 2,900% | 1,400% |
| Cost per Lead | $75 | $67 | $83 |

---

## Key SOQL Queries for Campaign Analytics

### Campaign Funnel Analysis
```sql
SELECT Name, Type,
       NumberSent,
       NumberOfResponses,
       NumberOfLeads,
       NumberOfConvertedLeads,
       NumberOfOpportunities,
       NumberOfWonOpportunities,
       AmountWonOpportunities
FROM Campaign
WHERE IsActive = true
  AND NumberSent > 0
ORDER BY NumberOfWonOpportunities DESC
LIMIT 20
```

### Campaign Influence on Pipeline
```sql
SELECT Campaign.Name, Campaign.Type,
       COUNT(OpportunityId) InfluencedOpps,
       SUM(Opportunity.Amount) InfluencedPipeline,
       AVG(Influence) AvgInfluence
FROM CampaignInfluence
WHERE Opportunity.IsClosed = false
  AND Opportunity.CloseDate = THIS_FISCAL_QUARTER
GROUP BY Campaign.Name, Campaign.Type
ORDER BY SUM(Opportunity.Amount) DESC
```

### Top Performing Campaigns by Type
```sql
SELECT Type,
       COUNT(Id) CampaignCount,
       SUM(ActualCost) TotalCost,
       SUM(AmountWonOpportunities) TotalRevenue,
       SUM(NumberOfLeads) TotalLeads,
       SUM(NumberOfWonOpportunities) TotalWonDeals
FROM Campaign
WHERE Status = 'Completed'
  AND StartDate = THIS_FISCAL_YEAR
GROUP BY Type
ORDER BY SUM(AmountWonOpportunities) DESC
```

### Campaign Member Journey
```sql
-- Track a specific contact's campaign history
SELECT Campaign.Name, Campaign.Type, Campaign.StartDate,
       Status, HasResponded, FirstRespondedDate,
       CreatedDate
FROM CampaignMember
WHERE ContactId = :contactId
ORDER BY CreatedDate DESC
```

### Lead Source Attribution
```sql
-- Which campaigns generate the most qualified leads?
SELECT Campaign.Name, Campaign.Type,
       COUNT(LeadId) TotalLeads,
       SUM(CASE WHEN Lead.Rating = 'Hot' THEN 1 ELSE 0 END) HotLeads,
       SUM(CASE WHEN Lead.IsConverted = true THEN 1 ELSE 0 END) ConvertedLeads
FROM CampaignMember
WHERE LeadId != null
  AND Campaign.StartDate = THIS_FISCAL_YEAR
GROUP BY Campaign.Name, Campaign.Type
ORDER BY SUM(CASE WHEN Lead.IsConverted = true THEN 1 ELSE 0 END) DESC
```

### Year-over-Year Campaign Comparison
```sql
-- YoY comparison by campaign type
SELECT Type,
       CALENDAR_YEAR(StartDate) CampaignYear,
       COUNT(Id) CampaignCount,
       SUM(ActualCost) TotalSpend,
       SUM(NumberOfLeads) TotalLeads,
       SUM(AmountWonOpportunities) TotalRevenue
FROM Campaign
WHERE Status = 'Completed'
  AND StartDate >= LAST_N_YEARS:2
GROUP BY Type, CALENDAR_YEAR(StartDate)
ORDER BY Type, CALENDAR_YEAR(StartDate)
```

---

## Integration with Marketing Automation (Pardot/Marketing Cloud)

### Pardot (Account Engagement) Integration

**Key Integration Points:**

| Feature | Description |
|---------|-------------|
| Prospect Sync | Pardot prospects sync with Salesforce Leads/Contacts |
| Campaign Sync | Pardot campaigns map to Salesforce Campaigns |
| Engagement Scoring | Pardot score syncs to Lead/Contact score fields |
| Activity Tracking | Email opens, clicks, form submissions sync as Activities |
| Automation Rules | Pardot actions trigger Salesforce updates |

**Pardot-to-Salesforce Campaign Mapping:**
```
Pardot Campaign --> Salesforce Campaign
Pardot List     --> CampaignMember records
Pardot Score    --> Lead.Pardot_Score__c / Contact.Pardot_Score__c
Pardot Grade    --> Lead.Pardot_Grade__c / Contact.Pardot_Grade__c
```

**Engagement Studio to Campaign Flow:**
```
Pardot Engagement Studio
  |
  v
Prospect Engages (opens email, clicks link, submits form)
  |
  v
Pardot Updates CampaignMember Status in Salesforce
  |
  v
Salesforce Campaign Statistics Updated
  |
  v
Sales Team Notified of Hot Leads
```

### Marketing Cloud Integration

**Marketing Cloud Connect:**

| Feature | Description |
|---------|-------------|
| Contact Sync | MC contacts sync with Salesforce Contacts/Leads |
| Journey Builder | MC journeys triggered by Salesforce events |
| Email Tracking | MC email metrics sync to Salesforce |
| Campaign Association | MC sends linked to Salesforce Campaigns |
| Triggered Sends | Salesforce events trigger MC email sends |

**Journey Builder Integration:**
```
Salesforce Event (e.g., Lead Created)
  |
  v
Marketing Cloud Journey Entry
  |
  v
Email Send --> Wait 3 days --> Check Engagement
                                    |
                               +----+----+
                               |         |
                           Engaged    Not Engaged
                               |         |
                               v         v
                          Send Offer  Send Reminder
                               |         |
                               v         v
                    Update CampaignMember Status in Salesforce
```

**Key Configuration:**
- Marketing Cloud Connect installed in Salesforce
- Synchronized Data Sources configured
- Campaign Member status mapping defined
- Tracking enabled for attribution

### Common Automation Patterns

**Flow: Auto-Add to Campaign on Form Submission**
```
Start (Platform Event: Form_Submission__e)
  |
  v
Get Records: Lead WHERE Email = :formEmail
  |
  v
Decision: Lead Found?
  |-- Yes --> Create CampaignMember (LeadId, CampaignId, Status='Responded')
  |-- No  --> Create Lead from form data
              --> Create CampaignMember (LeadId, CampaignId, Status='Responded')
  |
  v
Update Campaign Member Count
```

**Apex: Campaign ROI Calculator (Scheduled)**
```apex
global class CampaignROICalculator implements Schedulable {
    global void execute(SchedulableContext sc) {
        List<Campaign> campaigns = [
            SELECT Id, ActualCost, AmountWonOpportunities,
                   NumberOfLeads, NumberOfOpportunities,
                   ROI__c, Cost_Per_Lead__c, Cost_Per_Opportunity__c
            FROM Campaign
            WHERE Status IN ('In Progress', 'Completed')
              AND ActualCost > 0
        ];

        for (Campaign c : campaigns) {
            // ROI
            c.ROI__c = ((c.AmountWonOpportunities - c.ActualCost)
                        / c.ActualCost) * 100;

            // Cost per Lead
            c.Cost_Per_Lead__c = c.NumberOfLeads > 0
                ? c.ActualCost / c.NumberOfLeads
                : null;

            // Cost per Opportunity
            c.Cost_Per_Opportunity__c = c.NumberOfOpportunities > 0
                ? c.ActualCost / c.NumberOfOpportunities
                : null;
        }

        update campaigns;
    }
}
```

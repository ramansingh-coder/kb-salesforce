# Lead-to-Cash Lifecycle

## Overview

The Lead-to-Cash process represents the complete revenue lifecycle in Salesforce, spanning from initial lead capture through billing and revenue recognition. This workflow crosses multiple objects and involves coordination between Sales, Finance, and Operations teams.

### Process Flow Diagram

```
+------------+     +--------------+     +---------------+     +----------+
|   LEAD     | --> |  CONVERSION  | --> |  OPPORTUNITY  | --> |  QUOTE   |
| Generation |     | Lead -> Acct |     |  Management   |     | Creation |
|            |     | + Contact    |     |               |     |          |
|            |     | + Opp        |     |               |     |          |
+------------+     +--------------+     +---------------+     +----------+
                                                                    |
                                                                    v
+------------+     +--------------+     +---------------+     +----------+
|  BILLING   | <-- |    ORDER     | <-- |   CONTRACT    | <-- |  QUOTE   |
|  & Revenue |     | Fulfillment  |     |   Execution   |     | Approval |
+------------+     +--------------+     +---------------+     +----------+
```

### Object Lifecycle

```
Lead --> Account + Contact + Opportunity --> Quote --> Contract --> Order --> Invoice
```

---

## Phase 1: Lead Generation

### Lead Creation Channels

| Channel | Description | Configuration |
|---------|-------------|---------------|
| Web-to-Lead | HTML form on website captures leads | Setup > Web-to-Lead; generates HTML form |
| Manual Entry | Sales rep creates lead directly | New Lead button in Salesforce UI |
| Data Import | Bulk import via Data Loader or Import Wizard | Setup > Data Import Wizard |
| API | Programmatic creation via REST/SOAP API | `POST /services/data/vXX.0/sobjects/Lead` |
| Partner Referral | Leads from partner portal | Partner Community lead submission |
| AppExchange | Third-party integrations (Marketo, HubSpot) | Managed package connectors |

### Lead Fields and Data Capture

**Required Fields:**
- `LastName` - Contact's last name
- `Company` - Company/organization name

**Critical Data Capture Fields:**

| Field | API Name | Purpose |
|-------|----------|---------|
| First Name | `FirstName` | Contact identification |
| Last Name | `LastName` | Contact identification (required) |
| Company | `Company` | Account association (required) |
| Email | `Email` | Communication channel |
| Phone | `Phone` | Communication channel |
| Title | `Title` | Role identification |
| Lead Source | `LeadSource` | Marketing attribution |
| Industry | `Industry` | Segmentation |
| Annual Revenue | `AnnualRevenue` | Qualification metric |
| Number of Employees | `NumberOfEmployees` | Company sizing |
| Status | `Status` | Pipeline stage tracking |
| Rating | `Rating` | Lead quality (Hot/Warm/Cold) |
| Description | `Description` | Additional context |

### Lead Assignment Rules

Lead assignment rules automatically route leads to the appropriate owner based on criteria.

**Configuration:** Setup > Lead Assignment Rules

```
Rule: Enterprise Lead Assignment
├── Entry 1: Industry = "Technology" AND AnnualRevenue > 1000000
│   └── Assign to: Enterprise Tech Team Queue
├── Entry 2: State IN ("CA", "WA", "OR")
│   └── Assign to: West Region Queue
├── Entry 3: LeadSource = "Partner Referral"
│   └── Assign to: Partner Sales Team Queue
└── Default: Assign to: General Sales Queue
```

**Assignment Rule SOQL:**
```sql
SELECT Id, Name, LeadId, RuleId
FROM LeadAssignment
WHERE IsActive = true
```

### Lead Scoring and Qualification

**Scoring Model (Custom Implementation):**

| Criteria | Points | Field/Condition |
|----------|--------|-----------------|
| Title contains "VP" or "Director" | +20 | `Title` field |
| Annual Revenue > $10M | +15 | `AnnualRevenue > 10000000` |
| Employees > 500 | +10 | `NumberOfEmployees > 500` |
| Email opened (3+ times) | +10 | Marketing automation |
| Website visited (5+ pages) | +15 | Marketing automation |
| Downloaded whitepaper | +20 | Campaign response |
| Requested demo | +30 | Web form submission |

**Qualification Frameworks:**
- **BANT:** Budget, Authority, Need, Timeline
- **MEDDIC:** Metrics, Economic Buyer, Decision Criteria, Decision Process, Identify Pain, Champion
- **SCOTSMAN:** Solution, Competition, Originality, Timescales, Size, Money, Authority, Need

### Lead Status Progression

```
Open --> Working --> Nurturing --> Qualified --> Converted
  |                    |               |
  +--- Unqualified     +--- Recycled   +--- Converted (End)
       (Dead End)           (Back to Marketing)
```

| Status | Description | Typical Duration |
|--------|-------------|-----------------|
| Open | New lead, not yet contacted | 0-24 hours |
| Working | Sales rep actively engaging | 1-14 days |
| Nurturing | Not ready, needs more marketing | 30-90 days |
| Qualified | Meets qualification criteria (BANT) | 1-7 days before conversion |
| Unqualified | Does not fit ICP, dead end | Terminal |
| Converted | Successfully converted to Account/Contact/Opportunity | Terminal |

---

## Phase 2: Lead Conversion

### Conversion Process and Field Mapping

When a Lead is converted, Salesforce creates up to three records:

```
Lead Record
├── --> Account (from Company, Address, Industry, etc.)
├── --> Contact (from Name, Email, Phone, Title, etc.)
└── --> Opportunity (optional, from Lead details)
```

**Standard Field Mapping:**

| Lead Field | Account Field | Contact Field | Opportunity Field |
|------------|---------------|---------------|-------------------|
| `Company` | `Name` | - | `Name` (combined) |
| `FirstName` | - | `FirstName` | - |
| `LastName` | - | `LastName` | - |
| `Email` | - | `Email` | - |
| `Phone` | `Phone` | `Phone` | - |
| `Title` | - | `Title` | - |
| `Industry` | `Industry` | - | - |
| `Street` | `BillingStreet` | `MailingStreet` | - |
| `City` | `BillingCity` | `MailingCity` | - |
| `State` | `BillingState` | `MailingState` | - |
| `PostalCode` | `BillingPostalCode` | `MailingPostalCode` | - |
| `Country` | `BillingCountry` | `MailingCountry` | - |
| `Website` | `Website` | - | - |
| `AnnualRevenue` | `AnnualRevenue` | - | - |
| `NumberOfEmployees` | `NumberOfEmployees` | - | - |
| `Description` | - | `Description` | `Description` |
| `LeadSource` | - | `LeadSource` | `LeadSource` |

### Duplicate Detection During Conversion

Salesforce checks for existing records during conversion:

1. **Account Matching:** Compares `Company` against existing `Account.Name` values
2. **Contact Matching:** Compares `Email` and `Name` against existing Contacts
3. **Options on Match Found:**
   - Attach to existing Account (skip Account creation)
   - Attach to existing Contact (skip Contact creation)
   - Create new records regardless

**Duplicate Rules Configuration:** Setup > Duplicate Rules

### API: convertLead()

**SOAP API Example:**
```java
LeadConvert lc = new LeadConvert();
lc.setLeadId(leadId);
lc.setConvertedStatus('Qualified');

// Optional: attach to existing Account
lc.setAccountId(existingAccountId);

// Optional: do not create Opportunity
lc.setDoNotCreateOpportunity(true);

// Optional: set Opportunity name
lc.setOpportunityName('Acme - New Business');

LeadConvertResult[] results = connection.convertLead(new LeadConvert[] { lc });
```

**Apex Example:**
```apex
Database.LeadConvert lc = new Database.LeadConvert();
lc.setLeadId(leadId);
lc.setConvertedStatus('Qualified');
lc.setDoNotCreateOpportunity(false);
lc.setOpportunityName('Acme Corp - Enterprise License');

Database.LeadConvertResult result = Database.convertLead(lc);

if (result.isSuccess()) {
    Id accountId = result.getAccountId();
    Id contactId = result.getContactId();
    Id opportunityId = result.getOpportunityId();
}
```

**REST API (Composite):**
```json
POST /services/data/vXX.0/sobjects/Lead/{leadId}/convert
{
  "convertedStatus": "Qualified",
  "doNotCreateOpportunity": false,
  "opportunityName": "Acme Corp - Enterprise License"
}
```

### Custom Field Mapping Configuration

**Setup:** Setup > Object Manager > Lead > Fields & Relationships > Map Lead Fields

- Custom fields on Lead can be mapped to custom fields on Account, Contact, or Opportunity
- Mapping is per-field; each Lead custom field can map to one target field per object
- Data types must be compatible between source and target fields

---

## Phase 3: Opportunity Management

### Opportunity Creation from Converted Lead

After lead conversion, the Opportunity inherits:
- `AccountId` from the newly created or matched Account
- `LeadSource` from the Lead
- `CampaignId` if the Lead had an associated Campaign
- Custom mapped fields as configured in Lead Field Mapping

**Key Opportunity Fields:**

| Field | API Name | Description |
|-------|----------|-------------|
| Name | `Name` | Opportunity name (required) |
| Account | `AccountId` | Associated account (lookup) |
| Close Date | `CloseDate` | Expected close date (required) |
| Stage | `StageName` | Current pipeline stage (required) |
| Amount | `Amount` | Deal value |
| Probability | `Probability` | Win likelihood (%) |
| Type | `Type` | New Business / Existing Business |
| Lead Source | `LeadSource` | Origin of the opportunity |
| Campaign | `CampaignId` | Primary campaign source |
| Forecast Category | `ForecastCategory` | Pipeline/Best Case/Commit/Closed |
| Next Step | `NextStep` | Planned next action |

### Stage Progression

```
Prospecting (10%) --> Qualification (20%) --> Needs Analysis (30%)
    --> Proposal/Price Quote (50%) --> Negotiation/Review (75%)
        --> Closed Won (100%) | Closed Lost (0%)
```

| Stage | Probability | Forecast Category | Description |
|-------|-------------|-------------------|-------------|
| Prospecting | 10% | Pipeline | Initial research and outreach |
| Qualification | 20% | Pipeline | Confirming fit and interest |
| Needs Analysis | 30% | Pipeline | Understanding requirements |
| Value Proposition | 40% | Pipeline | Presenting solution value |
| Id. Decision Makers | 50% | Pipeline | Mapping buying committee |
| Perception Analysis | 60% | Pipeline | Understanding competitive position |
| Proposal/Price Quote | 65% | Best Case | Formal proposal submitted |
| Negotiation/Review | 75% | Commit | Terms under negotiation |
| Closed Won | 100% | Closed | Deal won, revenue booked |
| Closed Lost | 0% | Omitted | Deal lost |

### OpportunityContactRole Management

Tracks which Contacts are involved in the deal and their roles.

```sql
SELECT Id, ContactId, Contact.Name, Role, IsPrimary, OpportunityId
FROM OpportunityContactRole
WHERE OpportunityId = :opportunityId
```

**Common Roles:**
- Decision Maker
- Economic Buyer
- Technical Buyer
- Influencer
- Champion
- End User
- Executive Sponsor

### Products and Price Books (OpportunityLineItem)

**Object Relationship:**

```
Product2 (Product Catalog)
    |
    v
PricebookEntry (Price per Pricebook)
    |
    v
OpportunityLineItem (Product on a specific Opportunity)
```

**Adding Products to an Opportunity:**

```sql
-- 1. Get the Pricebook
SELECT Id, Name FROM Pricebook2 WHERE IsStandard = true

-- 2. Set the Pricebook on Opportunity
UPDATE Opportunity SET Pricebook2Id = :pricebookId WHERE Id = :oppId

-- 3. Get PricebookEntry for the Product
SELECT Id, UnitPrice, Product2Id, Product2.Name
FROM PricebookEntry
WHERE Pricebook2Id = :pricebookId AND Product2.IsActive = true

-- 4. Create OpportunityLineItem
INSERT INTO OpportunityLineItem
(OpportunityId, PricebookEntryId, Quantity, UnitPrice, Description)
VALUES (:oppId, :pbeId, 10, 100.00, 'Enterprise License - 10 seats')
```

**Key OpportunityLineItem Fields:**

| Field | API Name | Description |
|-------|----------|-------------|
| Product | `Product2Id` | Product reference (read-only, set via PricebookEntryId) |
| Pricebook Entry | `PricebookEntryId` | Price reference (required) |
| Quantity | `Quantity` | Number of units (required) |
| Unit Price | `UnitPrice` | Price per unit |
| Total Price | `TotalPrice` | Quantity x UnitPrice (calculated) |
| Discount | `Discount` | Percentage discount |
| Description | `Description` | Line item description |
| Service Date | `ServiceDate` | Service/delivery date |

### Probability and Forecast Tracking

**Forecast Categories:**

| Category | Description | Typical Stages |
|----------|-------------|----------------|
| Pipeline | Early-stage deals | Prospecting, Qualification |
| Best Case | Potential upside | Proposal, Negotiation |
| Commit | High confidence | Late Negotiation |
| Closed | Won or lost | Closed Won, Closed Lost |
| Omitted | Excluded from forecast | Closed Lost |

**Forecast Query:**
```sql
SELECT StageName,
       ForecastCategory,
       SUM(Amount) TotalAmount,
       COUNT(Id) DealCount
FROM Opportunity
WHERE IsClosed = false
  AND CloseDate = THIS_FISCAL_QUARTER
GROUP BY StageName, ForecastCategory
ORDER BY StageName
```

### Campaign Attribution

The `CampaignId` field on Opportunity tracks the Primary Campaign Source:

```sql
SELECT Id, Name, Amount, StageName,
       Campaign.Name, Campaign.Type,
       LeadSource
FROM Opportunity
WHERE CampaignId != null
  AND CloseDate = THIS_FISCAL_YEAR
```

---

## Phase 4: Quote and Contract

### Quote Generation from Opportunity

Quotes are generated directly from an Opportunity:

```
Opportunity --> Quote (inherits Account, Contact, Products)
    |
    +-- QuoteLineItem (copied from OpportunityLineItem)
```

**Key Quote Fields:**

| Field | API Name | Description |
|-------|----------|-------------|
| Name | `Name` | Quote name |
| Opportunity | `OpportunityId` | Parent opportunity (required) |
| Status | `Status` | Draft / Needs Review / In Review / Approved / Rejected / Accepted |
| Expiration Date | `ExpirationDate` | Offer validity date |
| Grand Total | `GrandTotal` | Total amount (calculated) |
| Discount | `Discount` | Overall discount percentage |
| Tax | `Tax` | Tax amount |
| Shipping | `ShippingHandling` | Shipping cost |
| Syncing | `IsSyncing` | Whether quote syncs back to Opportunity |

### Quote Approval Process

```
Draft --> Submitted for Approval --> Approved --> Accepted by Customer
  |              |                      |
  |              v                      v
  |         Rejected              Presented to Customer
  |         (Back to Draft)            |
  |                                    v
  |                              Accepted / Rejected
  v
Needs Review
```

**Approval Process Configuration:** Setup > Approval Processes > Quote

**Typical Approval Criteria:**
- Discount > 20% requires Manager approval
- Deal Amount > $100K requires VP approval
- Non-standard terms require Legal approval

### Contract Creation from Accepted Quote

When a Quote is accepted, a Contract can be created:

```apex
Contract c = new Contract();
c.AccountId = quote.AccountId;
c.Pricebook2Id = quote.Pricebook2Id;
c.StartDate = Date.today();
c.ContractTerm = 12; // months
c.Status = 'Draft';
c.SpecialTerms = 'Per accepted quote ' + quote.QuoteNumber;
insert c;
```

### Contract Status: Draft to Activated

```
Draft --> In Approval Process --> Activated
                |
                v
             Rejected (back to Draft)
```

| Status | Description | Editable |
|--------|-------------|----------|
| Draft | Initial creation, can be edited | Yes |
| In Approval | Submitted for internal approval | Limited |
| Activated | Fully executed, legally binding | No (most fields locked) |

### Digital Signature Workflows

**Integration with E-Signature Platforms:**

```
Quote/Contract --> Generate PDF --> Send for Signature --> Track Status
                                        |
                    +-------------------+-------------------+
                    |                   |                   |
                    v                   v                   v
               DocuSign           Adobe Sign          Conga Sign
                    |                   |                   |
                    +-------------------+-------------------+
                                        |
                                        v
                              Signature Completed
                                        |
                                        v
                              Contract Activated
                              (Status = 'Activated')
```

---

## Phase 5: Order Fulfillment

### Order Creation from Opportunity

Orders can be created from a Contract or directly from an Opportunity:

```
Opportunity/Contract --> Order --> OrderItem
```

**Key Order Fields:**

| Field | API Name | Description |
|-------|----------|-------------|
| Account | `AccountId` | Associated account (required) |
| Contract | `ContractId` | Associated contract |
| Opportunity | `OpportunityId` | Source opportunity |
| Status | `Status` | Draft / Activated |
| Effective Date | `EffectiveDate` | Order effective date (required) |
| Pricebook | `Pricebook2Id` | Price book for order items |
| Order Number | `OrderNumber` | Auto-generated |
| Total Amount | `TotalAmount` | Sum of OrderItems (calculated) |

### OrderItem from OpportunityLineItem

```apex
// Create Order from Opportunity
Order ord = new Order();
ord.AccountId = opp.AccountId;
ord.ContractId = contractId;
ord.EffectiveDate = Date.today();
ord.Status = 'Draft';
ord.Pricebook2Id = opp.Pricebook2Id;
insert ord;

// Copy line items
List<OrderItem> orderItems = new List<OrderItem>();
for (OpportunityLineItem oli : [
    SELECT PricebookEntryId, Quantity, UnitPrice, Description
    FROM OpportunityLineItem
    WHERE OpportunityId = :opp.Id
]) {
    OrderItem oi = new OrderItem();
    oi.OrderId = ord.Id;
    oi.PricebookEntryId = oli.PricebookEntryId;
    oi.Quantity = oli.Quantity;
    oi.UnitPrice = oli.UnitPrice;
    oi.Description = oli.Description;
    orderItems.add(oi);
}
insert orderItems;
```

### Order Activation

```
Draft --> Activated
```

- Once activated, Orders cannot be deleted (only reduced/cancelled)
- Activation triggers downstream fulfillment processes
- `StatusCode` field can track detailed status beyond Draft/Activated

### Fulfillment Tracking

**Custom Fulfillment Fields (Common Customizations):**

| Custom Field | Type | Description |
|--------------|------|-------------|
| `Fulfillment_Status__c` | Picklist | Pending / In Progress / Shipped / Delivered |
| `Shipping_Tracking__c` | Text | Carrier tracking number |
| `Estimated_Delivery__c` | Date | Expected delivery date |
| `Actual_Delivery__c` | Date | Confirmed delivery date |
| `Fulfillment_Notes__c` | Text Area | Fulfillment instructions |

---

## Phase 6: Billing and Revenue

### Invoice Generation

Salesforce does not include native invoicing in Sales Cloud. Common approaches:

| Approach | Description |
|----------|-------------|
| Salesforce Billing | Add-on product for CPQ customers |
| Custom Object | `Invoice__c` custom object linked to Order |
| Integration | Sync to external billing (NetSuite, QuickBooks, Zuora) |
| AppExchange | Third-party billing packages |

**Custom Invoice Object Structure:**
```
Invoice__c
├── Account__c (Lookup to Account)
├── Order__c (Lookup to Order)
├── Invoice_Date__c (Date)
├── Due_Date__c (Date)
├── Total_Amount__c (Currency)
├── Status__c (Picklist: Draft/Sent/Paid/Overdue)
└── Invoice_Line_Item__c (Child)
    ├── Product__c (Lookup to Product2)
    ├── Quantity__c (Number)
    ├── Unit_Price__c (Currency)
    └── Line_Total__c (Formula: Quantity * Unit_Price)
```

### Payment Tracking

**Custom Payment Object:**
```
Payment__c
├── Invoice__c (Lookup to Invoice)
├── Amount__c (Currency)
├── Payment_Date__c (Date)
├── Payment_Method__c (Picklist: Credit Card/ACH/Wire/Check)
├── Reference_Number__c (Text)
└── Status__c (Picklist: Pending/Completed/Failed/Refunded)
```

### Revenue Recognition

**Key Considerations:**
- ASC 606 compliance requirements
- Revenue scheduling on Opportunity Products
- Revenue vs. Booking recognition timing
- Multi-element arrangements

**Opportunity Revenue Schedule:**
```sql
SELECT OpportunityId, Type, Amount, ScheduleDate, Description
FROM OpportunityLineItemSchedule
WHERE OpportunityLineItem.OpportunityId = :oppId
ORDER BY ScheduleDate
```

---

## Data Flow Diagram

```
Phase 1          Phase 2              Phase 3              Phase 4
LEAD          CONVERSION          OPPORTUNITY           QUOTE/CONTRACT
+--------+    +----------+       +-------------+       +----------+
| Lead   |--->| Account  |<------| Opportunity |------>| Quote    |
| Fields:|    | Contact  |       | Stage       |       | LineItems|
| Name   |    | Opp      |       | Amount      |       | Discount |
| Company|    |          |       | Products    |       | Terms    |
| Email  |    |          |       | Contacts    |       |          |
| Phone  |    |          |       | Campaign    |       |          |
+--------+    +----------+       +-------------+       +----------+
                                                            |
Phase 6          Phase 5              Phase 4               |
BILLING         ORDER              CONTRACT                 |
+--------+    +----------+       +-------------+       +----------+
| Invoice|<---| Order    |<------| Contract    |<------| Approved |
| Payment|    | OrderItem|       | StartDate   |       | Quote    |
| Revenue|    | Status   |       | EndDate     |       |          |
|        |    | Tracking |       | Activated   |       |          |
+--------+    +----------+       +-------------+       +----------+
```

**Field Flow by Phase:**

| Phase | Source Object | Key Fields Carried Forward |
|-------|-------------|---------------------------|
| 1 -> 2 | Lead | Name, Company, Email, Phone, Address, Industry, LeadSource |
| 2 -> 3 | Opportunity | AccountId, LeadSource, CampaignId, Description |
| 3 -> 4 | Quote | Products, Pricing, Discount, Account, Contact |
| 4 -> 4 | Contract | AccountId, Terms, Pricebook, Start/End Dates |
| 4 -> 5 | Order | AccountId, ContractId, Products, Pricing |
| 5 -> 6 | Invoice | OrderId, Products, Amounts, Due Dates |

---

## SOQL Queries for Pipeline Reporting

### Pipeline Summary by Stage
```sql
SELECT StageName,
       COUNT(Id) OpportunityCount,
       SUM(Amount) TotalAmount,
       AVG(Amount) AvgDealSize
FROM Opportunity
WHERE IsClosed = false
  AND CloseDate = THIS_FISCAL_QUARTER
GROUP BY StageName
ORDER BY StageName
```

### Win Rate Analysis
```sql
SELECT COUNT(Id) TotalOpps,
       SUM(CASE WHEN IsWon = true THEN 1 ELSE 0 END) WonCount,
       SUM(CASE WHEN IsWon = true THEN Amount ELSE 0 END) WonAmount
FROM Opportunity
WHERE IsClosed = true
  AND CloseDate = THIS_FISCAL_YEAR
```

### Lead Conversion Metrics
```sql
SELECT Status,
       COUNT(Id) LeadCount,
       COUNT(ConvertedOpportunityId) ConvertedCount
FROM Lead
WHERE CreatedDate = THIS_FISCAL_QUARTER
GROUP BY Status
```

### Average Sales Cycle
```sql
SELECT AVG(CloseDate - CreatedDate) AvgDaysToClose,
       StageName
FROM Opportunity
WHERE IsWon = true
  AND CloseDate = THIS_FISCAL_YEAR
GROUP BY StageName
```

### Full Pipeline with Products
```sql
SELECT o.Name, o.StageName, o.Amount, o.CloseDate,
       o.Account.Name,
       (SELECT Product2.Name, Quantity, TotalPrice
        FROM OpportunityLineItems)
FROM Opportunity o
WHERE o.IsClosed = false
ORDER BY o.CloseDate
```

### Order and Fulfillment Status
```sql
SELECT OrderNumber, Status, TotalAmount,
       Account.Name, Contract.ContractNumber,
       EffectiveDate,
       (SELECT OrderItemNumber, Quantity, UnitPrice, TotalPrice
        FROM OrderItems)
FROM Order
WHERE Status = 'Activated'
  AND EffectiveDate = THIS_FISCAL_QUARTER
```

---

## Key Metrics and KPIs at Each Stage

### Phase 1: Lead Generation
| KPI | Formula | Target |
|-----|---------|--------|
| Lead Volume | COUNT(Lead) per period | Varies by org |
| Lead Response Time | AVG(First Activity Date - CreatedDate) | < 1 hour |
| Lead Source Distribution | COUNT(Lead) GROUP BY LeadSource | Diversified |
| Cost per Lead | Marketing Spend / Lead Count | Industry dependent |

### Phase 2: Lead Conversion
| KPI | Formula | Target |
|-----|---------|--------|
| Conversion Rate | Converted Leads / Total Leads | 15-25% |
| Time to Convert | AVG(ConvertedDate - CreatedDate) | < 30 days |
| Conversion by Source | Conversion Rate GROUP BY LeadSource | Track trends |

### Phase 3: Opportunity Management
| KPI | Formula | Target |
|-----|---------|--------|
| Win Rate | Won Opps / (Won + Lost Opps) | 20-30% |
| Average Deal Size | SUM(Amount) / COUNT(Won Opps) | Increasing trend |
| Sales Cycle Length | AVG(CloseDate - CreatedDate) for Won Opps | Decreasing trend |
| Pipeline Coverage | Total Pipeline / Quota | 3x-4x |
| Stage Conversion Rate | Opps advancing / Opps entering stage | Track by stage |

### Phase 4: Quote and Contract
| KPI | Formula | Target |
|-----|---------|--------|
| Quote-to-Close Rate | Closed Won / Quotes Sent | > 50% |
| Average Discount | AVG(Discount) on won deals | < 15% |
| Contract Cycle Time | AVG(ActivatedDate - CreatedDate) | < 14 days |
| Approval Turnaround | AVG(Approval Time) | < 2 business days |

### Phase 5: Order Fulfillment
| KPI | Formula | Target |
|-----|---------|--------|
| Order Accuracy | Correct Orders / Total Orders | > 99% |
| Fulfillment Time | AVG(Delivery Date - Order Date) | SLA dependent |
| On-Time Delivery | On-Time Orders / Total Orders | > 95% |

### Phase 6: Billing and Revenue
| KPI | Formula | Target |
|-----|---------|--------|
| Days Sales Outstanding | AVG(Payment Date - Invoice Date) | < 30 days |
| Revenue Growth | (Current Period - Prior Period) / Prior Period | Positive trend |
| Collections Rate | Collected Amount / Invoiced Amount | > 98% |

---

## Common Customizations and Automation

### Process Builder / Flow Automations

| Automation | Trigger | Action |
|------------|---------|--------|
| Lead Assignment | Lead Created | Assign to queue based on criteria |
| Lead Nurture | Lead Status = "Nurturing" | Add to nurture Campaign |
| Opp Stage Alert | Stage = "Negotiation" | Notify Sales Manager |
| Quote Approval | Discount > 20% | Submit for approval |
| Contract Activation | All signatures received | Set Status = Activated |
| Order Creation | Opportunity Closed Won | Auto-create Order from Opp |
| Renewal Reminder | Contract EndDate - 90 days | Create Task for Account Owner |

### Apex Trigger Patterns

**Lead Scoring Trigger:**
```apex
trigger LeadScoring on Lead (before insert, before update) {
    for (Lead l : Trigger.new) {
        Integer score = 0;

        if (l.AnnualRevenue != null && l.AnnualRevenue > 10000000) {
            score += 15;
        }
        if (l.NumberOfEmployees != null && l.NumberOfEmployees > 500) {
            score += 10;
        }
        if (l.Title != null && (l.Title.contains('VP') || l.Title.contains('Director'))) {
            score += 20;
        }

        l.Lead_Score__c = score;
        l.Rating = score >= 30 ? 'Hot' : (score >= 15 ? 'Warm' : 'Cold');
    }
}
```

**Opportunity-to-Order Automation:**
```apex
trigger OpportunityToOrder on Opportunity (after update) {
    List<Order> ordersToCreate = new List<Order>();

    for (Opportunity opp : Trigger.new) {
        Opportunity oldOpp = Trigger.oldMap.get(opp.Id);

        if (opp.StageName == 'Closed Won' && oldOpp.StageName != 'Closed Won') {
            Order ord = new Order();
            ord.AccountId = opp.AccountId;
            ord.OpportunityId = opp.Id;
            ord.EffectiveDate = Date.today();
            ord.Status = 'Draft';
            ord.Pricebook2Id = opp.Pricebook2Id;
            ordersToCreate.add(ord);
        }
    }

    if (!ordersToCreate.isEmpty()) {
        insert ordersToCreate;
        // Additional logic to copy OpportunityLineItems to OrderItems
    }
}
```

### Flow Examples

**Lead Qualification Flow:**
```
Start (Record-Triggered: Lead Updated)
  |
  v
Decision: Lead_Score__c >= 30?
  |-- Yes --> Update Lead: Status = "Qualified"
  |             |
  |             v
  |           Create Task: "Contact Qualified Lead" for Owner
  |             |
  |             v
  |           Send Email Alert to Lead Owner
  |
  |-- No --> Decision: Lead_Score__c >= 15?
                |-- Yes --> Update Lead: Rating = "Warm"
                |-- No  --> Update Lead: Rating = "Cold"
```

**Contract Renewal Flow (Scheduled):**
```
Start (Scheduled: Daily)
  |
  v
Get Records: Contracts WHERE EndDate = TODAY + 90
  |
  v
Loop: For each Contract
  |
  v
Create Opportunity: Type = "Renewal", AccountId = Contract.AccountId
  |
  v
Create Task: "Review Renewal" assigned to Account Owner
  |
  v
Send Email: Renewal notification to Account Owner
```

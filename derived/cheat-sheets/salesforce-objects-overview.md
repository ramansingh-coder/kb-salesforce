# Salesforce Objects Overview -- Cheat Sheet

> All 10 core standard objects at a glance.

---

## Master Object Table

| Object | API Name | Key Prefix | Label | Key Fields | Required Fields | Key Relationships |
|--------|----------|------------|-------|------------|-----------------|-------------------|
| Account | Account | 001 | Account | Id, Name, Industry, Type, BillingAddress | Name | Parent Account, Contacts, Opportunities, Cases, Orders, Contracts |
| Contact | Contact | 003 | Contact | Id, FirstName, LastName, Email, Phone | LastName | Account (lookup), Cases, Opportunities (via OCR) |
| Opportunity | Opportunity | 006 | Opportunity | Id, Name, Amount, StageName, CloseDate | Name, StageName, CloseDate | Account (lookup), Contacts (via OCR), OpportunityLineItems |
| Contract | Contract | 800 | Contract | Id, ContractNumber, Status, StartDate, EndDate | AccountId, Status | Account (master-detail), Orders |
| Lead | Lead | 00Q | Lead | Id, FirstName, LastName, Company, Email, Status | LastName, Company | ConvertedAccount, ConvertedContact, ConvertedOpportunity |
| Case | Case | 500 | Case | Id, CaseNumber, Subject, Status, Priority | (none required by default) | Account (lookup), Contact (lookup), Parent Case |
| Product2 | Product2 | 01t | Product | Id, Name, ProductCode, IsActive, Description | Name | PricebookEntries, OpportunityLineItems |
| PricebookEntry | PricebookEntry | 01u | Price Book Entry | Id, UnitPrice, IsActive, UseStandardPrice | Pricebook2Id, Product2Id, UnitPrice | Pricebook2 (lookup), Product2 (lookup) |
| Order | Order | 801 | Order | Id, OrderNumber, Status, EffectiveDate, TotalAmount | AccountId, EffectiveDate, Status | Account (lookup), Contract (lookup), OrderItems |
| Campaign | Campaign | 701 | Campaign | Id, Name, Type, Status, StartDate, EndDate | Name | CampaignMembers, Parent Campaign, Opportunities |

---

## Object Descriptions

### Account (001)
Represents a company, organization, or person involved in business (e.g., customer, partner, competitor). The foundational object for B2B relationships.

**Common Use Cases:**
- Storing customer and prospect company data
- Tracking business relationships and hierarchies
- Segmenting customers by industry, size, or region
- Person Accounts (B2C model combining Account and Contact)

### Contact (003)
Represents an individual person associated with an Account. Used for tracking people you do business with.

**Common Use Cases:**
- Storing customer contact details
- Managing communication history
- Associating individuals with Accounts and Opportunities
- Lead conversion targets

### Opportunity (006)
Represents a potential revenue-generating deal. Central to the sales pipeline and forecasting.

**Common Use Cases:**
- Tracking sales pipeline and deals
- Revenue forecasting
- Win/loss analysis
- Sales process management via stage tracking

### Contract (800)
Represents a business agreement between an Account and your organization.

**Common Use Cases:**
- Tracking contract terms, start/end dates
- Managing renewals
- Linking contracts to Orders
- Contract lifecycle management

### Lead (00Q)
Represents a potential customer who has not yet been qualified. Once qualified, a Lead is converted into Account, Contact, and Opportunity records.

**Common Use Cases:**
- Capturing inbound marketing leads
- Managing lead qualification workflows
- Lead scoring and assignment
- Tracking lead sources and conversion rates

### Case (500)
Represents a customer issue, question, or feedback. Central to customer service and support processes.

**Common Use Cases:**
- Customer support ticket tracking
- Issue escalation and resolution
- SLA tracking
- Knowledge base article linking

### Product2 (01t)
Represents a product or service that your organization sells.

**Common Use Cases:**
- Product catalog management
- Associating products with Price Books
- Tracking product families and categories
- Managing active/inactive product status

### PricebookEntry (01u)
Represents a product's price within a specific Price Book. Acts as the junction between Product2 and Pricebook2.

**Common Use Cases:**
- Setting standard and custom prices per product
- Managing multi-currency pricing
- Creating region- or channel-specific price books
- Linking products to Opportunities via OpportunityLineItem

### Order (801)
Represents an order associated with a Contract or Account. Tracks the fulfillment side of a sale.

**Common Use Cases:**
- Order management and fulfillment
- Tracking order status and history
- Linking orders to contracts
- Managing order products (OrderItems)

### Campaign (701)
Represents a marketing campaign such as an email blast, webinar, conference, or advertisement.

**Common Use Cases:**
- Tracking marketing campaigns and ROI
- Managing campaign members (Leads and Contacts)
- Measuring campaign influence on Opportunities
- Organizing marketing initiatives hierarchically

---

## Object Limits (Standard Defaults)

| Limit | Value |
|-------|-------|
| Custom fields per object | 500 (Enterprise), 800 (Unlimited) |
| Master-detail relationships per object | 2 |
| Lookup relationships per object | 40 |
| Total relationships per object | 40 |
| Record name max length | 80 characters |
| SOQL query row limit | 50,000 per query |
| Records per DML statement | 10,000 |
| Total data storage (Enterprise) | 10 GB base + per-user allocation |
| Total file storage (Enterprise) | 10 GB base + per-user allocation |
| Custom objects | 200 (Enterprise), 2000 (Unlimited) |
| External objects | Varies by edition |

---

## Relationship Diagram (Simplified)

```
Campaign
  |-- CampaignMember --> Lead
  |-- CampaignMember --> Contact
  |
Lead --[converts to]--> Account + Contact + Opportunity
  |
Account
  |-- Contact (1:N)
  |-- Opportunity (1:N)
  |     |-- OpportunityLineItem --> PricebookEntry --> Product2
  |     |-- OpportunityContactRole --> Contact
  |-- Case (1:N)
  |     |-- Case (self-referential: Parent Case)
  |-- Contract (1:N)
  |     |-- Order (1:N)
  |           |-- OrderItem --> PricebookEntry --> Product2
  |-- Order (1:N, direct)
  |
Pricebook2
  |-- PricebookEntry (1:N) --> Product2
```

---

## Key Prefix Quick Lookup

| Prefix | Object |
|--------|--------|
| 001 | Account |
| 003 | Contact |
| 006 | Opportunity |
| 00Q | Lead |
| 500 | Case |
| 701 | Campaign |
| 800 | Contract |
| 801 | Order |
| 01t | Product2 |
| 01u | PricebookEntry |

> **Tip:** The first 3 characters of any Salesforce record ID identify the object type. Use this for quick identification in logs, URLs, and debugging.

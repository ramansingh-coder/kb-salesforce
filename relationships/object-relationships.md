# Salesforce Object Relationships Guide

## Overview

This document describes the relationships between the 10 core Salesforce objects: **Account**, **Contact**, **Opportunity**, **Contract**, **Lead**, **Case**, **Product2**, **PricebookEntry**, **Order**, and **Campaign**.

Salesforce uses two primary relationship types:

| Relationship Type | Description | Cascade Delete | Required | Reparentable |
|---|---|---|---|---|
| **Lookup** | A loose reference from one object to another. The child can exist independently of the parent. | No (by default) | Optional or Required | Yes |
| **Master-Detail** | A tight coupling where the child cannot exist without the parent. The child inherits sharing/security from the parent. | Yes | Always Required | No (by default) |

Most standard object relationships in Salesforce are **lookup** relationships, not master-detail. Master-detail relationships are more common on custom objects.

---

## Account Relationships

Account is the central hub of the Salesforce data model. Most objects relate back to Account directly or indirectly.

### Account as Parent

| Child Object | Foreign Key | Required | Relationship Name | Description |
|---|---|---|---|---|
| Contact | `AccountId` | No | `Contacts` | An Account can have many Contacts |
| Opportunity | `AccountId` | No | `Opportunities` | An Account can have many Opportunities |
| Contract | `AccountId` | **Yes** | `Contracts` | An Account must be specified on every Contract |
| Case | `AccountId` | No | `Cases` | An Account can have many Cases |
| Order | `AccountId` | **Yes** | `Orders` | An Account must be specified on every Order |
| Account | `ParentId` | No | `ChildAccounts` | Self-referencing account hierarchy |

### Account as Child

| Parent Object | Foreign Key | Description |
|---|---|---|
| Account | `ParentId` | Self-referencing hierarchy; an Account can have one parent Account |

---

## Contact Relationships

### Contact as Parent

| Child Object | Foreign Key | Required | Relationship Name | Description |
|---|---|---|---|---|
| Case | `ContactId` | No | `Cases` | A Contact can be associated with many Cases |
| Contract | `CustomerSignedId` | No | `ContractsCustomerSigned` | Customer-side signatory |
| Contract | `CompanySignedId` | No | `ContractsCompanySigned` | Company-side signatory |
| Order | `BillToContactId` | No | `OrdersBillTo` | Bill-to contact on Order |
| Order | `ShipToContactId` | No | `OrdersShipTo` | Ship-to contact on Order |
| Order | `CustomerAuthorizedById` | No | `OrdersCustomerAuthorizedBy` | Customer authorizer on Order |
| Order | `CompanyAuthorizedById` | No | `OrdersCompanyAuthorizedBy` | Company authorizer on Order |
| Contact | `ReportsToId` | No | `DirectReports` | Self-referencing org chart hierarchy |

### Contact as Child

| Parent Object | Foreign Key | Description |
|---|---|---|
| Account | `AccountId` | Contact belongs to an Account |
| Contact | `ReportsToId` | Self-referencing; Contact reports to another Contact |

### Contact Many-to-Many Relationships

| Related Object | Junction Object | Description |
|---|---|---|
| Opportunity | `OpportunityContactRole` | Associates Contacts with Opportunities and their roles |
| Campaign | `CampaignMember` | Tracks Contact membership in Campaigns |
| Account | `AccountContactRelation` | Multi-account Contact associations (when enabled) |
| Case | `CaseContactRole` | Additional Contact roles on Cases |
| Contract | `ContractContactRole` | Additional Contact roles on Contracts |

---

## Opportunity Relationships

### Opportunity as Parent

| Child Object | Foreign Key | Required | Relationship Name | Description |
|---|---|---|---|---|
| Order | `OpportunityId` | No | `Orders` | An Opportunity can produce many Orders |
| OpportunityLineItem | `OpportunityId` | Yes | `OpportunityLineItems` | Line items (products) on the Opportunity |
| OpportunityContactRole | `OpportunityId` | Yes | `OpportunityContactRoles` | Contact roles on the Opportunity |

### Opportunity as Child

| Parent Object | Foreign Key | Description |
|---|---|---|
| Account | `AccountId` | Opportunity belongs to an Account |
| Campaign | `CampaignId` | Primary Campaign that sourced the Opportunity |
| Pricebook2 | `Pricebook2Id` | Price book used for line item pricing |

---

## Contract Relationships

### Contract as Parent

| Child Object | Foreign Key | Required | Relationship Name | Description |
|---|---|---|---|---|
| Order | `ContractId` | No | `Orders` | A Contract can govern many Orders |

### Contract as Child

| Parent Object | Foreign Key | Required | Description |
|---|---|---|---|
| Account | `AccountId` | **Yes** | Contract must belong to an Account |
| Contact | `CustomerSignedId` | No | Customer-side signatory Contact |
| Contact | `CompanySignedId` | No | Company-side signatory Contact |

---

## Lead Relationships

Lead is relatively isolated from other objects. It does not have direct lookup relationships to Account, Contact, or Opportunity. Instead, Leads are **converted** into those objects.

### Lead as Child (Junction)

| Related Object | Junction Object | Description |
|---|---|---|
| Campaign | `CampaignMember` | Tracks Lead membership in Campaigns |

### Lead Conversion

When a Lead is converted, it creates/merges into:
- **Account** (from Lead.Company)
- **Contact** (from Lead name/contact info)
- **Opportunity** (optional, from Lead.Company)

Post-conversion fields on Lead:
- `ConvertedAccountId`
- `ConvertedContactId`
- `ConvertedOpportunityId`
- `ConvertedDate`
- `IsConverted`

---

## Case Relationships

### Case as Parent

| Child Object | Foreign Key | Required | Relationship Name | Description |
|---|---|---|---|---|
| Case | `ParentId` | No | `Cases` | Self-referencing case hierarchy |

### Case as Child

| Parent Object | Foreign Key | Required | Description |
|---|---|---|---|
| Account | `AccountId` | No | Case belongs to an Account |
| Contact | `ContactId` | No | Case is associated with a Contact |
| Case | `ParentId` | No | Self-referencing; Case has a parent Case |
| Asset | `AssetId` | No | Case is related to a specific Asset |

---

## Product2 Relationships

### Product2 as Parent

| Child Object | Foreign Key | Required | Relationship Name | Description |
|---|---|---|---|---|
| PricebookEntry | `Product2Id` | **Yes** | `PricebookEntries` | A Product can appear in many Pricebooks via PricebookEntry |

### Product2 Indirect Relationships

Product2 connects to Opportunity and Order indirectly:
- **Opportunity**: Product2 -> PricebookEntry -> OpportunityLineItem -> Opportunity
- **Order**: Product2 -> PricebookEntry -> OrderItem -> Order

---

## PricebookEntry Relationships

PricebookEntry is itself a junction-like object connecting Product2 and Pricebook2.

### PricebookEntry as Parent

| Child Object | Foreign Key | Required | Relationship Name | Description |
|---|---|---|---|---|
| OpportunityLineItem | `PricebookEntryId` | **Yes** | `OpportunityLineItems` | Links products to Opportunities at specific prices |
| OrderItem | `PricebookEntryId` | **Yes** | `OrderItems` | Links products to Orders at specific prices |

### PricebookEntry as Child

| Parent Object | Foreign Key | Required | Description |
|---|---|---|---|
| Product2 | `Product2Id` | **Yes** | The Product this entry prices |
| Pricebook2 | `Pricebook2Id` | **Yes** | The Pricebook this entry belongs to |

---

## Order Relationships

### Order as Parent

| Child Object | Foreign Key | Required | Relationship Name | Description |
|---|---|---|---|---|
| OrderItem | `OrderId` | **Yes** | `OrderItems` | Line items on the Order |

### Order as Child

| Parent Object | Foreign Key | Required | Description |
|---|---|---|---|
| Account | `AccountId` | **Yes** | Order must belong to an Account |
| Contract | `ContractId` | No | Order can reference a governing Contract |
| Opportunity | `OpportunityId` | No | Order can reference the originating Opportunity |
| Pricebook2 | `Pricebook2Id` | **Yes** | Order must use a Pricebook |
| Contact | `BillToContactId` | No | Bill-to Contact |
| Contact | `ShipToContactId` | No | Ship-to Contact |
| Contact | `CustomerAuthorizedById` | No | Customer authorizer Contact |
| Contact | `CompanyAuthorizedById` | No | Company authorizer Contact |

---

## Campaign Relationships

### Campaign as Parent

| Child Object | Foreign Key | Required | Relationship Name | Description |
|---|---|---|---|---|
| Opportunity | `CampaignId` | No | `Opportunities` | Opportunities sourced by this Campaign |
| Campaign | `ParentId` | No | `ChildCampaigns` | Self-referencing campaign hierarchy (up to 5 levels) |
| CampaignMember | `CampaignId` | **Yes** | `CampaignMembers` | Leads and Contacts associated with this Campaign |

### Campaign as Child

| Parent Object | Foreign Key | Description |
|---|---|---|
| Campaign | `ParentId` | Self-referencing; Campaign has a parent Campaign |

---

## Self-Referencing Relationships

Several objects support self-referencing (hierarchical) relationships:

| Object | Foreign Key | Relationship Name | Max Depth | Description |
|---|---|---|---|---|
| Account | `ParentId` | `ChildAccounts` | Unlimited* | Account hierarchy (corporate structure) |
| Contact | `ReportsToId` | `DirectReports` | Unlimited* | Org chart hierarchy |
| Case | `ParentId` | `Cases` | Unlimited* | Case hierarchy (parent/child cases) |
| Campaign | `ParentId` | `ChildCampaigns` | 5 levels | Campaign hierarchy |

*While technically unlimited, Salesforce recommends keeping hierarchies manageable for performance.

---

## Polymorphic Relationships

Some Salesforce fields can reference more than one type of object. These are called **polymorphic** lookups.

### OwnerId
- **Found on**: Account, Contact, Opportunity, Contract, Lead, Case, Order, Campaign
- **Can reference**: User or Group (Queue)
- **Notes**: Not all objects support Queue ownership. Use `Owner.Type` to determine whether the owner is a User or Queue.

### WhoId (on Task/Event)
- **Can reference**: Contact or Lead
- **Usage**: Links an activity to a person (Contact or Lead)

### WhatId (on Task/Event)
- **Can reference**: Account, Opportunity, Contract, Case, Order, Campaign, and more
- **Usage**: Links an activity to a record

### Querying Polymorphic Fields
```sql
-- Use TYPEOF in SOQL to handle polymorphic fields
SELECT Id, Subject,
  TYPEOF Who
    WHEN Contact THEN FirstName, LastName, Account.Name
    WHEN Lead THEN FirstName, LastName, Company
  END
FROM Task
```

---

## Relationship Query Examples (SOQL)

### Parent-to-Child (Subquery)

Parent-to-child queries use the **relationship name** (plural) in a subquery.

```sql
-- Get Account with its Contacts
SELECT Id, Name,
  (SELECT Id, FirstName, LastName, Email FROM Contacts)
FROM Account
WHERE Id = '001XXXXXXXXXXXXXXX'

-- Get Account with its Opportunities
SELECT Id, Name,
  (SELECT Id, Name, StageName, Amount, CloseDate FROM Opportunities)
FROM Account

-- Get Account with Contacts, Opportunities, Cases, Contracts, and Orders
SELECT Id, Name,
  (SELECT Id, FirstName, LastName FROM Contacts),
  (SELECT Id, Name, StageName FROM Opportunities),
  (SELECT Id, CaseNumber, Subject FROM Cases),
  (SELECT Id, ContractNumber, Status FROM Contracts),
  (SELECT Id, OrderNumber, Status FROM Orders)
FROM Account
WHERE Id = '001XXXXXXXXXXXXXXX'

-- Get Campaign with its CampaignMembers
SELECT Id, Name,
  (SELECT Id, LeadId, ContactId, Status FROM CampaignMembers)
FROM Campaign

-- Get Product with its PricebookEntries
SELECT Id, Name,
  (SELECT Id, Pricebook2Id, UnitPrice FROM PricebookEntries)
FROM Product2

-- Get Case with child Cases
SELECT Id, CaseNumber, Subject,
  (SELECT Id, CaseNumber, Subject FROM Cases)
FROM Case
WHERE ParentId = null
```

### Child-to-Parent (Dot Notation)

Child-to-parent queries use **dot notation** to traverse up the relationship.

```sql
-- Get Contacts with their Account name
SELECT Id, FirstName, LastName, Account.Name, Account.Industry
FROM Contact

-- Get Opportunities with Account and Campaign info
SELECT Id, Name, StageName, Amount,
  Account.Name, Account.Industry,
  Campaign.Name, Campaign.Type
FROM Opportunity

-- Get Orders with all related object info
SELECT Id, OrderNumber, Status,
  Account.Name,
  Contract.ContractNumber,
  Opportunity.Name,
  Pricebook2.Name,
  BillToContact.Name,
  ShipToContact.Name
FROM Order

-- Get PricebookEntry with Product and Pricebook info
SELECT Id, UnitPrice, IsActive,
  Product2.Name, Product2.ProductCode,
  Pricebook2.Name
FROM PricebookEntry

-- Get Cases with parent Case info
SELECT Id, CaseNumber, Subject,
  Parent.CaseNumber, Parent.Subject,
  Account.Name,
  Contact.Name
FROM Case
WHERE ParentId != null
```

### Junction Object Queries

```sql
-- Get all Contacts on an Opportunity via OpportunityContactRole
SELECT Id, Contact.Name, Contact.Email, Role, IsPrimary
FROM OpportunityContactRole
WHERE OpportunityId = '006XXXXXXXXXXXXXXX'

-- Get all Campaign Members with Lead/Contact info
SELECT Id, CampaignId, Campaign.Name,
  LeadId, Lead.Name,
  ContactId, Contact.Name,
  Status
FROM CampaignMember
WHERE CampaignId = '701XXXXXXXXXXXXXXX'

-- Get Opportunity Line Items with Product info
SELECT Id, Quantity, UnitPrice, TotalPrice,
  PricebookEntry.Product2.Name,
  PricebookEntry.Product2.ProductCode
FROM OpportunityLineItem
WHERE OpportunityId = '006XXXXXXXXXXXXXXX'

-- Get Order Items with Product info
SELECT Id, Quantity, UnitPrice,
  PricebookEntry.Product2.Name,
  PricebookEntry.Product2.ProductCode
FROM OrderItem
WHERE OrderId = '801XXXXXXXXXXXXXXX'
```

### Relationship Limits

- Maximum of **20 child-to-parent** relationships per query
- Maximum of **20 parent-to-child subqueries** per query
- Subqueries cannot be nested more than **1 level deep**
- Each subquery counts against the total SOQL query row limit

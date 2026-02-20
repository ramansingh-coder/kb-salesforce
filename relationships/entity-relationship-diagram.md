# Salesforce Entity Relationship Diagram

## Mermaid ERD

The following diagram shows the relationships between the 10 core Salesforce objects plus key supporting objects (Pricebook2, Asset, and junction objects).

```mermaid
erDiagram
    Account ||--o{ Contact : "has (AccountId)"
    Account ||--o{ Opportunity : "has (AccountId)"
    Account ||--o{ Contract : "has (AccountId, required)"
    Account ||--o{ Case : "has (AccountId)"
    Account ||--o{ Order : "has (AccountId, required)"
    Account ||--o| Account : "parent of (ParentId)"

    Contact ||--o{ Case : "has (ContactId)"
    Contact ||--o{ OpportunityContactRole : "has (ContactId)"
    Contact ||--o| Contact : "reports to (ReportsToId)"

    Opportunity ||--o{ OpportunityContactRole : "has (OpportunityId)"
    Opportunity ||--o{ OpportunityLineItem : "has (OpportunityId)"
    Opportunity ||--o{ Order : "has (OpportunityId)"

    Campaign ||--o{ Opportunity : "sources (CampaignId)"
    Campaign ||--o{ CampaignMember : "has (CampaignId)"
    Campaign ||--o| Campaign : "parent of (ParentId)"

    Lead ||--o{ CampaignMember : "has (LeadId)"
    Contact ||--o{ CampaignMember : "has (ContactId)"

    Contract ||--o{ Order : "governs (ContractId)"
    Contact ||--o{ Contract : "signs (CustomerSignedId)"

    Product2 ||--o{ PricebookEntry : "has (Product2Id)"
    Pricebook2 ||--o{ PricebookEntry : "has (Pricebook2Id)"
    Pricebook2 ||--o{ Opportunity : "prices (Pricebook2Id)"
    Pricebook2 ||--o{ Order : "prices (Pricebook2Id, required)"

    PricebookEntry ||--o{ OpportunityLineItem : "has (PricebookEntryId)"
    PricebookEntry ||--o{ OrderItem : "has (PricebookEntryId)"

    Order ||--o{ OrderItem : "has (OrderId)"
    Contact ||--o{ Order : "bill-to (BillToContactId)"

    Case ||--o| Case : "parent of (ParentId)"
    Asset ||--o{ Case : "has (AssetId)"

    Account {
        Id Id PK
        string Name
        Id ParentId FK
        Id OwnerId FK
        string Industry
        string Type
    }

    Contact {
        Id Id PK
        Id AccountId FK
        Id ReportsToId FK
        string FirstName
        string LastName
        string Email
    }

    Opportunity {
        Id Id PK
        Id AccountId FK
        Id CampaignId FK
        Id Pricebook2Id FK
        string Name
        string StageName
        currency Amount
        date CloseDate
    }

    Contract {
        Id Id PK
        Id AccountId FK
        Id CustomerSignedId FK
        Id CompanySignedId FK
        string ContractNumber
        string Status
        date StartDate
    }

    Lead {
        Id Id PK
        string FirstName
        string LastName
        string Company
        string Status
        boolean IsConverted
        Id ConvertedAccountId
        Id ConvertedContactId
    }

    Case {
        Id Id PK
        Id AccountId FK
        Id ContactId FK
        Id ParentId FK
        Id AssetId FK
        string CaseNumber
        string Subject
        string Status
    }

    Product2 {
        Id Id PK
        string Name
        string ProductCode
        string Family
        boolean IsActive
    }

    PricebookEntry {
        Id Id PK
        Id Product2Id FK
        Id Pricebook2Id FK
        currency UnitPrice
        boolean IsActive
    }

    Order {
        Id Id PK
        Id AccountId FK
        Id ContractId FK
        Id OpportunityId FK
        Id Pricebook2Id FK
        Id BillToContactId FK
        Id ShipToContactId FK
        string OrderNumber
        string Status
    }

    Campaign {
        Id Id PK
        Id ParentId FK
        string Name
        string Type
        string Status
        date StartDate
        date EndDate
    }

    Pricebook2 {
        Id Id PK
        string Name
        boolean IsActive
        boolean IsStandard
    }

    Asset {
        Id Id PK
        Id AccountId FK
        Id ContactId FK
        Id Product2Id FK
        string Name
    }

    OpportunityContactRole {
        Id Id PK
        Id OpportunityId FK
        Id ContactId FK
        string Role
        boolean IsPrimary
    }

    CampaignMember {
        Id Id PK
        Id CampaignId FK
        Id LeadId FK
        Id ContactId FK
        string Status
    }

    OpportunityLineItem {
        Id Id PK
        Id OpportunityId FK
        Id PricebookEntryId FK
        decimal Quantity
        currency UnitPrice
        currency TotalPrice
    }

    OrderItem {
        Id Id PK
        Id OrderId FK
        Id PricebookEntryId FK
        decimal Quantity
        currency UnitPrice
    }
```

---

## Simplified Mermaid Diagram (Core Objects Only)

This simplified diagram shows only the 10 core objects and their direct relationships, omitting junction objects for clarity.

```mermaid
erDiagram
    Account ||--o{ Contact : "AccountId"
    Account ||--o{ Opportunity : "AccountId"
    Account ||--o{ Contract : "AccountId"
    Account ||--o{ Case : "AccountId"
    Account ||--o{ Order : "AccountId"
    Account ||--o| Account : "ParentId"
    Contact ||--o{ Case : "ContactId"
    Contact ||--o| Contact : "ReportsToId"
    Opportunity ||--o{ Order : "OpportunityId"
    Campaign ||--o{ Opportunity : "CampaignId"
    Campaign ||--o| Campaign : "ParentId"
    Contract ||--o{ Order : "ContractId"
    Product2 ||--o{ PricebookEntry : "Product2Id"
    Case ||--o| Case : "ParentId"
```

---

## ASCII Entity Relationship Diagram (Fallback)

For environments that do not support Mermaid rendering, here is a text-based ERD.

```
                                    +------------------+
                                    |    Campaign      |
                                    |------------------|
                                    | Id               |
                                    | ParentId (self)  |----+
                                    | Name             |<---+
                                    | Type             |
                                    | Status           |
                                    +--------+---------+
                                             |
                                    CampaignId (1:N)
                                             |
                  +-----------+    +---------v--------+    +-----------+
                  |   Lead    |    |   Opportunity    |    | Pricebook2|
                  |-----------|    |------------------|    |-----------|
                  | Id        |    | Id               |    | Id        |
                  | FirstName |    | AccountId -------+--->| Name      |
                  | LastName  |    | CampaignId ------+    | IsActive  |
                  | Company   |    | Pricebook2Id ----+--->| IsStandard|
                  | Status    |    | Name             |    +-----------+
                  | IsConverted    | StageName        |        |
                  +-----------+    | Amount           |   Pricebook2Id
                       |           | CloseDate        |    (1:N)|
       CampaignMember  |           +---+---------+----+        |
       (junction)      |               |         |             |
            |          |          AccountId  OpportunityId      |
  +---------+----------+          (N:1)|    (1:N)|             |
  |                    |               |         |             |
  |  +--CampaignMember-+              |    +-----v------+     |
  |  | CampaignId (FK) |              |    |   Order    |     |
  |  | LeadId (FK)     |              |    |------------|     |
  |  | ContactId (FK)  |              |    | Id         |     |
  |  | Status          |              |    | AccountId -+--+  |
  |  +-----------------+              |    | ContractId |  |  |
  |                                   |    | Opp.Id     |  |  |
  |                                   |    | PB2Id -----+--+--+
  |                                   |    | BillToCId  |  |
  |                                   |    | ShipToCId  |  |
  |                                   |    | OrderNumber|  |
  |    +------------------+           |    +-----+------+  |
  |    |    Contract      |           |          |         |
  |    |------------------|           |     OrderId (1:N)  |
  |    | Id               |           |          |         |
  |    | AccountId -------+--------+  |    +-----v------+  |
  |    | CustomerSignedId |        |  |    |  OrderItem  |  |
  |    | CompanySignedId  |        |  |    |------------|  |
  |    | ContractNumber   |  ContractId    | OrderId(FK)|  |
  |    | Status           |  (1:N)|   |    | PBEntryId  +--+--+
  |    +------------------+       |   |    | Quantity    |  |  |
  |                               |   |    | UnitPrice   |  |  |
  |                               |   |    +------------+  |  |
  |                               |   |                    |  |
  |    +============================+=v====================+  |
  |    |              ACCOUNT (Central Hub)                 |  |
  |    |===================================================|  |
  |    | Id                                                 |  |
  |    | ParentId (self-referencing hierarchy) ----------+  |  |
  |    | Name                                            |  |  |
  |    | Industry                                     <--+  |  |
  |    | Type                                               |  |
  |    +=========================+=========================+   |
  |                |             |            |                |
  |           AccountId     AccountId    AccountId             |
  |            (1:N)         (1:N)        (1:N)                |
  |                |             |            |                |
  |    +-----------v--+  +------v------+  +--v-----------+    |
  |    |   Contact    |  |    Case     |  |  (Contract)  |    |
  |    |--------------|  |-------------|  |  (see above) |    |
  |    | Id           |  | Id          |  +--------------+    |
  |    | AccountId    |  | AccountId   |                      |
  |    | ReportsToId  +--+ ContactId   |                      |
  |    | FirstName    |  | ParentId    +--+  (self-ref)       |
  |    | LastName     |  | AssetId     |<-+                   |
  |    | Email        |  | CaseNumber  |                      |
  |    +------+-------+  | Subject     |                      |
  |           |           +------+------+                      |
  |           |                  |                             |
  |    OpportunityContactRole   AssetId (N:1)                 |
  |    (junction to Opp.)        |                            |
  |           |             +----v-----+                      |
  |    +------v-----------+ |  Asset   |                      |
  |    | OppContactRole   | |----------|                      |
  |    |------------------| | Id       |                      |
  |    | OpportunityId(FK)| | AccountId|                      |
  |    | ContactId (FK)   | | ContactId|                      |
  |    | Role             | | Product2Id                      |
  |    | IsPrimary        | | Name     |                      |
  |    +------------------+ +----------+                      |
  |                                                           |
  |    +------------------+    +-------------------+          |
  |    |    Product2      |    | PricebookEntry    |          |
  |    |------------------|    |-------------------|          |
  |    | Id               +--->| Id                |          |
  |    | Name             |    | Product2Id (FK)   |          |
  |    | ProductCode      |    | Pricebook2Id (FK) +----------+
  |    | Family           |    | UnitPrice         |
  |    | IsActive         |    | IsActive          |
  |    +------------------+    +---------+---------+
  |                                      |
  |                                 PricebookEntryId
  |                                   (1:N)|
  |                            +----------v-----------+
  |                            | OpportunityLineItem  |
  |                            |-----------------------|
  |                            | OpportunityId (FK)   |
  |                            | PricebookEntryId(FK) |
  |                            | Quantity             |
  |                            | UnitPrice            |
  |                            | TotalPrice           |
  |                            +-----------------------+
  |
  +--- Lead conversion creates ---> Account + Contact + Opportunity
```

---

## Relationship Legend

```
Symbol  Meaning
------  -----------------------------------------------
||      Exactly one (mandatory)
|o      Zero or one (optional)
o{      Zero or many
|{      One or many (at least one)
--      Solid line = direct relationship
..      Dotted line = indirect/derived relationship
(FK)    Foreign key field
(self)  Self-referencing relationship
```

---

## Key Architectural Notes

1. **Account is the hub**: Most objects connect directly or indirectly to Account. It is the central entity in the Salesforce data model.

2. **Lead is isolated**: Lead does not have direct lookup relationships to other core objects. It connects to Campaign via CampaignMember and is converted into Account/Contact/Opportunity.

3. **Product2 connects through PricebookEntry**: Products do not connect directly to Opportunity or Order. They go through PricebookEntry (which sets the price), then through OpportunityLineItem or OrderItem.

4. **Order is highly connected**: Order has the most foreign keys of any standard object, linking to Account, Contract, Opportunity, Pricebook2, and multiple Contact roles.

5. **Self-referencing hierarchies**: Account, Contact, Case, and Campaign all support parent-child hierarchies via self-referencing lookups.

6. **Junction objects are critical**: Many key business relationships (Contact-Opportunity, Campaign-Lead/Contact, Product-Opportunity, Product-Order) are implemented through junction objects.

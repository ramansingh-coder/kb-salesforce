# Salesforce Junction Objects

Junction objects implement many-to-many relationships between standard objects. This document covers all major junction objects related to the 10 core Salesforce objects.

---

## Table of Contents

1. [OpportunityContactRole](#1-opportunitycontactrole)
2. [CampaignMember](#2-campaignmember)
3. [OpportunityLineItem](#3-opportunitylineitem)
4. [OrderItem](#4-orderitem)
5. [AccountContactRelation](#5-accountcontactrelation)
6. [CaseContactRole](#6-casecontactrole)
7. [ContractContactRole](#7-contractcontactrole)
8. [AccountTeamMember](#8-accountteammember)
9. [OpportunityTeamMember](#9-opportunityteammember)
10. [CaseTeamMember](#10-caseteammember)

---

## 1. OpportunityContactRole

**Purpose**: Associates Contacts with Opportunities and defines each Contact's role in the deal. Enables tracking of multiple stakeholders (decision makers, influencers, evaluators) on a single Opportunity.

**Relationship**: Contact (many) <-> (many) Opportunity

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `Id` | Id | Auto | Unique identifier |
| `OpportunityId` | Reference (Opportunity) | Yes | The Opportunity this role is on |
| `ContactId` | Reference (Contact) | Yes | The Contact playing the role |
| `Role` | Picklist | No | The Contact's role (e.g., Decision Maker, Evaluator, Executive Sponsor, Technical Buyer, Economic Buyer, Business User) |
| `IsPrimary` | Boolean | No | Whether this is the primary Contact for the Opportunity (only one per Opportunity) |
| `CreatedDate` | DateTime | Auto | Record creation timestamp |
| `CreatedById` | Reference (User) | Auto | User who created the record |

### Key Behaviors

- Only one Contact can be marked as `IsPrimary = true` per Opportunity.
- Deleting an OpportunityContactRole does not delete the Contact or Opportunity.
- The Contact must belong to the same Account as the Opportunity, or the Contact's Account must be null. This restriction can be relaxed with org settings.
- When a Lead is converted and an Opportunity is created, a primary OpportunityContactRole is automatically created.

### Example SOQL Queries

```sql
-- All Contact roles on a specific Opportunity
SELECT Id, Contact.Name, Contact.Email, Contact.Title, Role, IsPrimary
FROM OpportunityContactRole
WHERE OpportunityId = '006XXXXXXXXXXXXXXX'
ORDER BY IsPrimary DESC

-- All Opportunities a Contact is involved in
SELECT Id, Opportunity.Name, Opportunity.StageName, Opportunity.Amount, Role, IsPrimary
FROM OpportunityContactRole
WHERE ContactId = '003XXXXXXXXXXXXXXX'

-- Find all primary Contacts on open Opportunities
SELECT Id, Opportunity.Name, Contact.Name, Contact.Email
FROM OpportunityContactRole
WHERE IsPrimary = true
AND Opportunity.IsClosed = false
```

### API Considerations

- **API Name**: `OpportunityContactRole`
- **Createable**: Yes
- **Updateable**: Yes (Role, IsPrimary)
- **Deleteable**: Yes
- **Queryable**: Yes
- You cannot update `OpportunityId` or `ContactId` after creation; delete and recreate instead.
- Bulk operations: Use Data Loader or Bulk API for mass creation. Ensure no duplicate Contact-Opportunity pairs.

---

## 2. CampaignMember

**Purpose**: Tracks the association between a Campaign and either a Lead or a Contact. Records membership status and response to campaign activities. This is a polymorphic junction object because it connects a Campaign to either a Lead or a Contact (but not both on the same record).

**Relationship**: Campaign (many) <-> (many) Lead/Contact

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `Id` | Id | Auto | Unique identifier |
| `CampaignId` | Reference (Campaign) | Yes | The Campaign |
| `LeadId` | Reference (Lead) | Conditional | The Lead (mutually exclusive with ContactId) |
| `ContactId` | Reference (Contact) | Conditional | The Contact (mutually exclusive with LeadId) |
| `Status` | Picklist | Yes | Member status (e.g., Sent, Responded, Attended). Values are configured per Campaign Type. |
| `HasResponded` | Boolean | Auto | Derived from Status. True if the status is marked as "Responded." |
| `FirstRespondedDate` | Date | Auto | Date when the member first responded |
| `LeadOrContactId` | Reference | Auto | Polymorphic field pointing to either Lead or Contact (API v37.0+) |
| `LeadOrContactOwnerId` | Reference | Auto | Owner of the related Lead or Contact |
| `Type` | String | Auto | "Lead" or "Contact" |
| `CreatedDate` | DateTime | Auto | Record creation timestamp |

### Key Behaviors

- Each CampaignMember record links to either a Lead OR a Contact, never both.
- A Lead/Contact can only be a member of a Campaign once (unique constraint on CampaignId + LeadId/ContactId).
- When a Lead is converted to a Contact, the CampaignMember record is automatically updated to reference the new ContactId instead of the LeadId.
- Campaign statistics (NumberOfLeads, NumberOfContacts, NumberOfResponses) are automatically rolled up from CampaignMember records.
- CampaignMember statuses are configurable per Campaign and controlled by the Campaign's `Type` field.

### Example SOQL Queries

```sql
-- All members of a Campaign
SELECT Id, LeadId, Lead.Name, ContactId, Contact.Name, Status, HasResponded, Type
FROM CampaignMember
WHERE CampaignId = '701XXXXXXXXXXXXXXX'

-- All Campaigns a Lead belongs to
SELECT Id, Campaign.Name, Campaign.Type, Campaign.Status, Status, HasResponded
FROM CampaignMember
WHERE LeadId = '00QXXXXXXXXXXXXXXX'

-- All Campaigns a Contact belongs to
SELECT Id, Campaign.Name, Campaign.Type, Status, HasResponded
FROM CampaignMember
WHERE ContactId = '003XXXXXXXXXXXXXXX'

-- Campaign members who responded
SELECT Id, LeadOrContactId, Campaign.Name, Status, FirstRespondedDate
FROM CampaignMember
WHERE CampaignId = '701XXXXXXXXXXXXXXX'
AND HasResponded = true

-- Using TYPEOF with the polymorphic LeadOrContactId field
SELECT Id,
  TYPEOF LeadOrContact
    WHEN Lead THEN FirstName, LastName, Company
    WHEN Contact THEN FirstName, LastName, Account.Name
  END,
  Status
FROM CampaignMember
WHERE CampaignId = '701XXXXXXXXXXXXXXX'
```

### API Considerations

- **API Name**: `CampaignMember`
- **Createable**: Yes
- **Updateable**: Yes (Status)
- **Deleteable**: Yes
- **Queryable**: Yes
- When creating, specify either `LeadId` or `ContactId`, not both.
- The `LeadOrContactId` field (API v37.0+) is a read-only polymorphic reference. Use `LeadId` or `ContactId` for write operations.
- Salesforce enforces a unique constraint: a Lead/Contact can appear in a Campaign only once.
- Use the `CampaignMemberStatus` object to manage available statuses for a Campaign.

---

## 3. OpportunityLineItem

**Purpose**: Represents a product line item on an Opportunity. Links an Opportunity to a specific PricebookEntry (and through it, to a Product2 and Pricebook2). Tracks quantity, pricing, and scheduling for each product on the deal.

**Relationship**: Opportunity (many) <-> (many) PricebookEntry/Product2

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `Id` | Id | Auto | Unique identifier |
| `OpportunityId` | Reference (Opportunity) | Yes | The parent Opportunity |
| `PricebookEntryId` | Reference (PricebookEntry) | Yes | The PricebookEntry (determines Product and price) |
| `Product2Id` | Reference (Product2) | Auto | Derived from PricebookEntry. Read-only convenience field. |
| `Quantity` | Double | Yes | Number of units |
| `UnitPrice` | Currency | Yes | Price per unit (can differ from PricebookEntry.UnitPrice) |
| `TotalPrice` | Currency | Auto | Calculated: Quantity x UnitPrice (or set directly if UnitPrice is not set) |
| `Discount` | Percent | No | Discount percentage applied |
| `ListPrice` | Currency | Auto | From PricebookEntry.UnitPrice. Read-only. |
| `ServiceDate` | Date | No | Date for service/delivery |
| `Description` | TextArea | No | Line item description |
| `SortOrder` | Integer | No | Display sort order |
| `Subtotal` | Currency | Auto | TotalPrice before discount |
| `Name` | String | Auto | Derived from Product2.Name. Read-only. |

### Key Behaviors

- Before adding OpportunityLineItems, the Opportunity must have a `Pricebook2Id` set.
- All line items on an Opportunity must come from the same Pricebook.
- The Opportunity's `Amount` field is automatically calculated as the sum of all line item `TotalPrice` values (when line items exist).
- When line items are present, the Opportunity's `Amount` becomes read-only (calculated field).
- If all line items are deleted, the Opportunity's `Amount` reverts to a manually editable field.
- `UnitPrice` can be overridden from the PricebookEntry's `UnitPrice` (list price).
- You can set either `UnitPrice` or `TotalPrice`, but not both. Setting one auto-calculates the other.

### Example SOQL Queries

```sql
-- All line items on an Opportunity with Product details
SELECT Id, PricebookEntry.Product2.Name, PricebookEntry.Product2.ProductCode,
  Quantity, UnitPrice, TotalPrice, Discount, ListPrice, ServiceDate
FROM OpportunityLineItem
WHERE OpportunityId = '006XXXXXXXXXXXXXXX'
ORDER BY SortOrder

-- Find Opportunities containing a specific Product
SELECT Id, Opportunity.Name, Opportunity.StageName, Opportunity.Amount,
  Quantity, UnitPrice, TotalPrice
FROM OpportunityLineItem
WHERE PricebookEntry.Product2Id = '01tXXXXXXXXXXXXXXX'

-- Revenue by Product across all Opportunities
SELECT PricebookEntry.Product2.Name, SUM(TotalPrice) TotalRevenue, SUM(Quantity) TotalQty
FROM OpportunityLineItem
WHERE Opportunity.IsClosed = true AND Opportunity.IsWon = true
GROUP BY PricebookEntry.Product2.Name
ORDER BY SUM(TotalPrice) DESC
```

### API Considerations

- **API Name**: `OpportunityLineItem`
- **Createable**: Yes
- **Updateable**: Yes
- **Deleteable**: Yes
- **Queryable**: Yes
- The `PricebookEntryId` must reference an entry in the same Pricebook as the Opportunity's `Pricebook2Id`.
- When creating via API, you can use `Product2Id` + `PricebookEntryId` together, or just `PricebookEntryId`.
- Triggers on OpportunityLineItem are commonly used for custom pricing logic, approval thresholds, and revenue recognition.

---

## 4. OrderItem

**Purpose**: Represents a product line item on an Order. Links an Order to a specific PricebookEntry (and through it, to a Product2 and Pricebook2). Similar to OpportunityLineItem but for confirmed orders.

**Relationship**: Order (many) <-> (many) PricebookEntry/Product2

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `Id` | Id | Auto | Unique identifier |
| `OrderId` | Reference (Order) | Yes | The parent Order |
| `PricebookEntryId` | Reference (PricebookEntry) | Yes | The PricebookEntry (determines Product and price) |
| `Product2Id` | Reference (Product2) | Auto | Derived from PricebookEntry. Read-only. |
| `Quantity` | Double | Yes | Number of units |
| `UnitPrice` | Currency | Yes | Price per unit |
| `ListPrice` | Currency | Auto | From PricebookEntry.UnitPrice. Read-only. |
| `TotalPrice` | Currency | Auto | Calculated: Quantity x UnitPrice |
| `ServiceDate` | Date | No | Start date for the order item |
| `EndDate` | Date | No | End date for the order item |
| `Description` | TextArea | No | Line item description |
| `OrderItemNumber` | AutoNumber | Auto | Auto-generated unique number |
| `OriginalOrderItemId` | Reference (OrderItem) | No | For reduction orders, references the original OrderItem being reduced |

### Key Behaviors

- The Order must have a `Pricebook2Id` set before adding OrderItems.
- All OrderItems must reference PricebookEntries from the same Pricebook as the Order.
- The Order's `TotalAmount` is automatically the sum of all OrderItem `TotalPrice` values.
- OrderItems cannot be added to an activated Order (Status = 'Activated') unless reduction orders are enabled.
- Reduction orders use `OriginalOrderItemId` to link back to the original OrderItem.

### Example SOQL Queries

```sql
-- All line items on an Order with Product details
SELECT Id, OrderItemNumber, PricebookEntry.Product2.Name,
  PricebookEntry.Product2.ProductCode,
  Quantity, UnitPrice, TotalPrice, ServiceDate, EndDate
FROM OrderItem
WHERE OrderId = '801XXXXXXXXXXXXXXX'

-- Find Orders containing a specific Product
SELECT Id, Order.OrderNumber, Order.Status, Order.Account.Name,
  Quantity, UnitPrice, TotalPrice
FROM OrderItem
WHERE PricebookEntry.Product2Id = '01tXXXXXXXXXXXXXXX'

-- Compare Opportunity Line Items to Order Items
SELECT Id, Order.OrderNumber,
  PricebookEntry.Product2.Name,
  Quantity, UnitPrice, TotalPrice
FROM OrderItem
WHERE Order.OpportunityId = '006XXXXXXXXXXXXXXX'
```

### API Considerations

- **API Name**: `OrderItem`
- **Createable**: Yes
- **Updateable**: Yes (limited fields when Order is activated)
- **Deleteable**: Yes (only on Draft orders)
- **Queryable**: Yes
- Cannot modify OrderItems on activated Orders without reduction orders.
- The `PricebookEntryId` must match the Order's Pricebook.

---

## 5. AccountContactRelation

**Purpose**: Enables a Contact to be associated with multiple Accounts (beyond the primary AccountId on Contact). This is used when Person Accounts are enabled or when the "Contacts to Multiple Accounts" feature is turned on. It tracks the relationship between a Contact and each Account they are associated with.

**Relationship**: Account (many) <-> (many) Contact

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `Id` | Id | Auto | Unique identifier |
| `AccountId` | Reference (Account) | Yes | The Account in the relationship |
| `ContactId` | Reference (Contact) | Yes | The Contact in the relationship |
| `Roles` | MultiPicklist | No | Roles the Contact plays at this Account (e.g., Business User, Decision Maker, Evaluator) |
| `IsDirect` | Boolean | Auto | True if this is the Contact's primary Account (matches Contact.AccountId). Read-only. |
| `IsActive` | Boolean | No | Whether this relationship is currently active |
| `StartDate` | Date | No | When the relationship began |
| `EndDate` | Date | No | When the relationship ended |
| `CreatedDate` | DateTime | Auto | Record creation timestamp |

### Key Behaviors

- Requires the "Contacts to Multiple Accounts" feature to be enabled in the org.
- A "direct" relationship (IsDirect = true) is automatically created for the Contact's primary Account (Contact.AccountId).
- Direct relationships cannot be deleted; they are managed by the Contact's AccountId field.
- Indirect relationships (IsDirect = false) can be created, updated, and deleted.
- Changing a Contact's AccountId automatically updates the direct AccountContactRelation.

### Example SOQL Queries

```sql
-- All Accounts related to a Contact
SELECT Id, Account.Name, Roles, IsDirect, IsActive, StartDate, EndDate
FROM AccountContactRelation
WHERE ContactId = '003XXXXXXXXXXXXXXX'

-- All Contacts related to an Account (including indirect)
SELECT Id, Contact.Name, Contact.Email, Roles, IsDirect, IsActive
FROM AccountContactRelation
WHERE AccountId = '001XXXXXXXXXXXXXXX'

-- Only indirect relationships (multi-account contacts)
SELECT Id, Account.Name, Contact.Name, Roles
FROM AccountContactRelation
WHERE IsDirect = false AND IsActive = true
```

### API Considerations

- **API Name**: `AccountContactRelation`
- **Createable**: Yes (indirect only)
- **Updateable**: Yes (Roles, IsActive, StartDate, EndDate on indirect; limited on direct)
- **Deleteable**: Yes (indirect only)
- **Queryable**: Yes
- This object is only available when "Contacts to Multiple Accounts" is enabled.
- The `IsDirect` field is system-managed and read-only.

---

## 6. CaseContactRole

**Purpose**: Associates additional Contacts with a Case beyond the primary Contact (Case.ContactId). Useful for tracking all stakeholders involved in a support case.

**Relationship**: Case (many) <-> (many) Contact

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `Id` | Id | Auto | Unique identifier |
| `CasesId` | Reference (Case) | Yes | The Case (note: the field is `CasesId`, not `CaseId`) |
| `ContactId` | Reference (Contact) | Yes | The Contact |
| `Role` | Picklist | No | The Contact's role on the Case |
| `CreatedDate` | DateTime | Auto | Record creation timestamp |
| `CreatedById` | Reference (User) | Auto | User who created the record |

### Example SOQL Queries

```sql
-- All Contact roles on a Case
SELECT Id, Contact.Name, Contact.Email, Role
FROM CaseContactRole
WHERE CasesId = '500XXXXXXXXXXXXXXX'

-- All Cases a Contact is involved in (beyond primary)
SELECT Id, Cases.CaseNumber, Cases.Subject, Role
FROM CaseContactRole
WHERE ContactId = '003XXXXXXXXXXXXXXX'
```

### API Considerations

- **API Name**: `CaseContactRole`
- **Createable**: Yes
- **Updateable**: Yes
- **Deleteable**: Yes
- **Queryable**: Yes
- Note the field name quirk: the Case reference field is `CasesId` (plural), not `CaseId`.

---

## 7. ContractContactRole

**Purpose**: Associates Contacts with a Contract and defines their role. Used for tracking signatories, legal contacts, and other stakeholders beyond the `CustomerSignedId` and `CompanySignedId` fields on Contract.

**Relationship**: Contract (many) <-> (many) Contact

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `Id` | Id | Auto | Unique identifier |
| `ContractId` | Reference (Contract) | Yes | The Contract |
| `ContactId` | Reference (Contact) | Yes | The Contact |
| `Role` | Picklist | No | The Contact's role (e.g., Business User, Decision Maker, Evaluator) |
| `IsPrimary` | Boolean | No | Whether this is the primary Contact for the Contract |
| `CreatedDate` | DateTime | Auto | Record creation timestamp |

### Example SOQL Queries

```sql
-- All Contact roles on a Contract
SELECT Id, Contact.Name, Contact.Email, Contact.Title, Role, IsPrimary
FROM ContractContactRole
WHERE ContractId = '800XXXXXXXXXXXXXXX'

-- All Contracts a Contact is associated with
SELECT Id, Contract.ContractNumber, Contract.Status, Role, IsPrimary
FROM ContractContactRole
WHERE ContactId = '003XXXXXXXXXXXXXXX'
```

### API Considerations

- **API Name**: `ContractContactRole`
- **Createable**: Yes
- **Updateable**: Yes
- **Deleteable**: Yes
- **Queryable**: Yes
- Similar pattern to OpportunityContactRole but for Contracts.

---

## 8. AccountTeamMember

**Purpose**: Represents a User who is part of an Account's team. Account teams allow multiple Users to collaborate on an Account with defined roles and access levels.

**Relationship**: Account (many) <-> (many) User

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `Id` | Id | Auto | Unique identifier |
| `AccountId` | Reference (Account) | Yes | The Account |
| `UserId` | Reference (User) | Yes | The User on the team |
| `TeamMemberRole` | Picklist | No | The User's role (e.g., Account Manager, Sales Rep, Executive Sponsor) |
| `AccountAccessLevel` | Picklist | Yes | Level of access to the Account (Read, Edit) |
| `OpportunityAccessLevel` | Picklist | Yes | Level of access to the Account's Opportunities (None, Read, Edit) |
| `CaseAccessLevel` | Picklist | Yes | Level of access to the Account's Cases (None, Read, Edit) |
| `ContactAccessLevel` | Picklist | No | Level of access to the Account's Contacts (None, Read, Edit) |
| `CreatedDate` | DateTime | Auto | Record creation timestamp |

### Key Behaviors

- Adding a team member creates an implicit sharing rule, granting the specified access levels.
- Removing a team member revokes the sharing access (unless granted by other sharing rules).
- Account team members can be automatically added via "Default Account Team" settings on User records.
- Team member roles are customizable via Setup.

### Example SOQL Queries

```sql
-- All team members on an Account
SELECT Id, User.Name, User.Email, TeamMemberRole,
  AccountAccessLevel, OpportunityAccessLevel, CaseAccessLevel
FROM AccountTeamMember
WHERE AccountId = '001XXXXXXXXXXXXXXX'

-- All Accounts a User is a team member on
SELECT Id, Account.Name, TeamMemberRole
FROM AccountTeamMember
WHERE UserId = '005XXXXXXXXXXXXXXX'

-- Find all Executive Sponsors
SELECT Id, Account.Name, User.Name
FROM AccountTeamMember
WHERE TeamMemberRole = 'Executive Sponsor'
```

### API Considerations

- **API Name**: `AccountTeamMember`
- **Createable**: Yes
- **Updateable**: Yes (TeamMemberRole, access levels)
- **Deleteable**: Yes
- **Queryable**: Yes
- Requires "Account Teams" to be enabled in Setup.
- Access levels cannot exceed the org-wide default (OWD) access level for the object.

---

## 9. OpportunityTeamMember

**Purpose**: Represents a User who is part of an Opportunity's team. Opportunity teams enable collaboration and define revenue splits among team members.

**Relationship**: Opportunity (many) <-> (many) User

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `Id` | Id | Auto | Unique identifier |
| `OpportunityId` | Reference (Opportunity) | Yes | The Opportunity |
| `UserId` | Reference (User) | Yes | The User on the team |
| `TeamMemberRole` | Picklist | No | The User's role (e.g., Sales Rep, Overlay, Pre-Sales) |
| `OpportunityAccessLevel` | Picklist | Yes | Level of access to the Opportunity (Read, Edit) |
| `CreatedDate` | DateTime | Auto | Record creation timestamp |

### Key Behaviors

- Similar to AccountTeamMember but for Opportunities.
- Can be combined with Opportunity Splits for revenue/overlay split tracking.
- Adding a team member creates an implicit share record.
- Default Opportunity Teams can be configured per User.

### Example SOQL Queries

```sql
-- All team members on an Opportunity
SELECT Id, User.Name, User.Email, TeamMemberRole, OpportunityAccessLevel
FROM OpportunityTeamMember
WHERE OpportunityId = '006XXXXXXXXXXXXXXX'

-- All Opportunities a User is a team member on
SELECT Id, Opportunity.Name, Opportunity.StageName, Opportunity.Amount, TeamMemberRole
FROM OpportunityTeamMember
WHERE UserId = '005XXXXXXXXXXXXXXX'
```

### API Considerations

- **API Name**: `OpportunityTeamMember`
- **Createable**: Yes
- **Updateable**: Yes
- **Deleteable**: Yes
- **Queryable**: Yes
- Requires "Opportunity Teams" to be enabled in Setup.
- For revenue splits, use the related `OpportunitySplit` object.

---

## 10. CaseTeamMember

**Purpose**: Represents a User or Contact who is part of a Case's team. Case teams help coordinate support efforts by defining who is involved in resolving a case.

**Relationship**: Case (many) <-> (many) User/Contact

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `Id` | Id | Auto | Unique identifier |
| `ParentId` | Reference (Case) | Yes | The Case |
| `MemberId` | Reference (User or Contact) | Yes | The team member (polymorphic: User or Contact) |
| `TeamRoleId` | Reference (CaseTeamRole) | Yes | The role definition |
| `TeamTemplateMemberId` | Reference | No | If added via a predefined team template |
| `CreatedDate` | DateTime | Auto | Record creation timestamp |

### Key Behaviors

- Unlike Account and Opportunity team members, Case team members can be either Users or Contacts.
- `MemberId` is a polymorphic field (can reference User or Contact).
- Team roles are defined in the `CaseTeamRole` object and determine visibility/access.
- Predefined case teams can be set up and applied to Cases.
- Case team roles have a `AccessLevel` field that controls access (Read, Edit).

### Example SOQL Queries

```sql
-- All team members on a Case
SELECT Id, Member.Name, TeamRole.Name, TeamRole.AccessLevel
FROM CaseTeamMember
WHERE ParentId = '500XXXXXXXXXXXXXXX'

-- All Cases a User is a team member on
SELECT Id, Parent.CaseNumber, Parent.Subject, TeamRole.Name
FROM CaseTeamMember
WHERE MemberId = '005XXXXXXXXXXXXXXX'
```

### API Considerations

- **API Name**: `CaseTeamMember`
- **Createable**: Yes
- **Updateable**: No (delete and recreate to change role)
- **Deleteable**: Yes
- **Queryable**: Yes
- Requires "Case Teams" to be enabled in Setup.
- The `MemberId` field is polymorphic; check the member type when processing.
- Use `CaseTeamRole` to query available roles and their access levels.
- Use `CaseTeamTemplate` and `CaseTeamTemplateMember` for predefined teams.

---

## Summary Comparison

| Junction Object | Object A | Object B | Key Feature | Supports Primary | Custom Roles |
|---|---|---|---|---|---|
| OpportunityContactRole | Contact | Opportunity | Deal stakeholder tracking | Yes (IsPrimary) | Yes (picklist) |
| CampaignMember | Lead/Contact | Campaign | Campaign response tracking | No | No (uses Status) |
| OpportunityLineItem | Opportunity | PricebookEntry/Product2 | Product & pricing on deals | No | N/A |
| OrderItem | Order | PricebookEntry/Product2 | Product & pricing on orders | No | N/A |
| AccountContactRelation | Account | Contact | Multi-account contacts | Yes (IsDirect) | Yes (multi-picklist) |
| CaseContactRole | Contact | Case | Case stakeholder tracking | No | Yes (picklist) |
| ContractContactRole | Contact | Contract | Contract stakeholder tracking | Yes (IsPrimary) | Yes (picklist) |
| AccountTeamMember | Account | User | Internal team collaboration | No | Yes (picklist) |
| OpportunityTeamMember | Opportunity | User | Deal team & splits | No | Yes (picklist) |
| CaseTeamMember | Case | User/Contact | Support team collaboration | No | Yes (CaseTeamRole) |

---

## Common Patterns and Best Practices

### Querying Through Junction Objects

To find related records through a junction object, you typically need two queries or a subquery:

```sql
-- Pattern 1: Query junction then related object
-- Find all Contacts on an Opportunity
SELECT Contact.Name, Contact.Email, Role
FROM OpportunityContactRole
WHERE OpportunityId = :oppId

-- Pattern 2: Subquery from parent
SELECT Id, Name,
  (SELECT Contact.Name, Role FROM OpportunityContactRoles)
FROM Opportunity
WHERE Id = :oppId
```

### Avoiding Duplicates

Most junction objects enforce uniqueness on the combination of parent fields:
- OpportunityContactRole: unique on (OpportunityId + ContactId)
- CampaignMember: unique on (CampaignId + LeadId) or (CampaignId + ContactId)
- AccountContactRelation: unique on (AccountId + ContactId)

Always handle `DUPLICATE_VALUE` errors in your API integrations.

### Cascade Behavior

Junction object records are typically deleted when either parent is deleted:
- Deleting an Opportunity deletes all its OpportunityContactRoles and OpportunityLineItems.
- Deleting a Contact deletes all its OpportunityContactRoles, CampaignMember records, etc.
- Deleting a Campaign deletes all its CampaignMember records.

### Triggers and Automation

Junction objects support Apex triggers, Process Builder, and Flows. Common automations include:
- Auto-adding OpportunityContactRoles when an Opportunity is created on an Account with Contacts.
- Updating CampaignMember status based on external marketing platform events.
- Validating that OpportunityLineItems meet minimum deal requirements.
- Sending notifications when CaseTeamMembers are added.

### Governor Limits

When working with junction objects in bulk:
- Each junction record creation counts toward DML limits.
- Querying through junction objects counts toward SOQL query limits.
- Use batch Apex or Bulk API for large-scale junction record creation/updates.
- Be mindful of the 50,000 record query limit when querying junction objects on records with many relationships.

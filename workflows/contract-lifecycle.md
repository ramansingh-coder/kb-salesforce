# Contract Lifecycle Workflow

## Overview

The Contract Lifecycle workflow covers the complete process of managing contracts in Salesforce, from initial creation through renewal or termination. This workflow spans the Contract object and involves coordination between Sales, Legal, Finance, and Operations teams.

### Process Flow Diagram

```
+-------------+     +----------------+     +------------------+
|  CONTRACT   | --> |  NEGOTIATION   | --> |    EXECUTION     |
|  Creation   |     |  & Versioning  |     |  (Signatures &   |
| (Draft)     |     | (InApproval)   |     |   Activation)    |
+-------------+     +----------------+     +------------------+
                                                   |
                                                   v
+-------------+     +----------------+     +------------------+
|  RENEWAL /  | <-- |  PERFORMANCE   | <-- |    ACTIVATED     |
| TERMINATION |     |  Monitoring    |     |   Contract       |
+-------------+     +----------------+     +------------------+
```

### Contract Status Lifecycle

```
Draft --> InApproval --> Activated --> Expired / Terminated
  ^           |
  +-----------+
  (Rejected, back to Draft)
```

---

## Phase 1: Contract Creation

### Origin Paths

Contracts can be created from several sources:

| Origin | Description | Typical Automation |
|--------|-------------|-------------------|
| From Quote | Accepted Quote triggers contract creation | Flow or Apex after Quote approval |
| From Opportunity | Closed Won Opportunity generates a contract | Apex trigger on Opportunity stage change |
| Manual Entry | Legal or Sales creates directly | New Contract button in Salesforce UI |
| API | Programmatic creation via REST/SOAP API | `POST /services/data/vXX.0/sobjects/Contract` |
| Renewal | Cloned from expiring contract | Scheduled Flow or Apex batch |

### Required and Key Fields at Creation

| Field | API Name | Required | Description |
|-------|----------|----------|-------------|
| Account | `AccountId` | Yes | Associated account. Cannot be changed after creation. |
| Status | `Status` | Yes | Defaults to `Draft`. |
| Start Date | `StartDate` | Recommended | Contract effective start date. |
| Contract Term | `ContractTerm` | Recommended | Duration in months. Used with StartDate to compute EndDate. |
| Owner | `OwnerId` | Yes | Defaults to creating user. |
| Special Terms | `SpecialTerms` | No | Special terms or conditions (up to 4000 chars). |
| Price Book | `Pricebook2Id` | No | Associated price book for contract products. |
| Description | `Description` | No | Free-text notes (up to 32000 chars). |

### Contract Creation from Quote (Apex)

```apex
// Create Contract from accepted Quote
Contract c = new Contract();
c.AccountId = quote.AccountId;
c.Pricebook2Id = quote.Pricebook2Id;
c.StartDate = Date.today();
c.ContractTerm = 12; // months
c.Status = 'Draft';
c.SpecialTerms = 'Per accepted quote ' + quote.QuoteNumber;
c.Description = 'Contract generated from Quote ' + quote.Name;
c.OwnerExpirationNotice = '90'; // 90-day expiration notice
insert c;
```

### Contract Creation via REST API

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Contract/ \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "AccountId": "001xx000003ABCDEF",
    "Status": "Draft",
    "StartDate": "2026-03-01",
    "ContractTerm": 12,
    "SpecialTerms": "Net 30 payment terms",
    "OwnerExpirationNotice": "90"
  }'
```

### Address Inheritance

Billing and shipping address fields are automatically populated from the associated Account's address fields when the Contract is created. These can be overridden:

```apex
c.BillingStreet = '123 Main St';
c.BillingCity = 'San Francisco';
c.BillingState = 'CA';
c.BillingPostalCode = '94105';
c.BillingCountry = 'US';
```

---

## Phase 2: Contract Negotiation

### Version Tracking

Salesforce does not provide native contract version tracking. Common approaches:

| Approach | Description |
|----------|-------------|
| Custom Field | `Version_Number__c` (Number) incremented on each revision |
| Content Versions | Use Salesforce Files (ContentVersion) to attach revision PDFs |
| Custom Object | `Contract_Version__c` child object with version snapshots |
| Field History Tracking | Enable on Contract to track changes to key fields |

**Custom Version Tracking Object:**

```
Contract_Version__c
├── Contract__c (Lookup to Contract)
├── Version_Number__c (Number)
├── Version_Date__c (DateTime)
├── Changes_Summary__c (Long Text Area)
├── Document__c (Lookup to ContentDocument)
├── Created_By__c (Lookup to User)
└── Status__c (Picklist: Draft / Under Review / Approved / Rejected)
```

### Approval Processes

**Setup:** Setup > Approval Processes > Contract

Contracts use the `InApproval` status during the approval process. You must configure a custom Approval Process to use this status transition.

**Typical Approval Criteria:**

| Criteria | Approver | Reasoning |
|----------|----------|-----------|
| Contract Value > $100K | VP of Sales | High-value deal oversight |
| Contract Term > 24 months | Finance Manager | Long-term commitment review |
| Non-standard terms present | Legal Team | Risk assessment |
| Discount > 20% | Sales Director | Margin protection |
| Auto-renewal clause | Legal Team | Liability review |

**Approval Process Flow:**

```
Draft --> Submit for Approval --> InApproval
                                     |
                          +----------+----------+
                          |                     |
                       Approved              Rejected
                          |                     |
                          v                     v
                    Ready for            Return to Draft
                    Execution            (with comments)
```

### Submitting for Approval (Apex)

```apex
// Submit contract for approval
Approval.ProcessSubmitRequest req = new Approval.ProcessSubmitRequest();
req.setObjectId(contractId);
req.setSubmitterId(UserInfo.getUserId());
req.setComments('Submitting contract for standard review');

Approval.ProcessResult result = Approval.process(req);

if (result.isSuccess()) {
    System.debug('Approval submitted. Instance ID: ' + result.getInstanceId());
} else {
    System.debug('Submission failed: ' + result.getErrors());
}
```

### Status During Negotiation

| Status | StatusCode | Description | Editable |
|--------|------------|-------------|----------|
| Draft | Draft | Being prepared, open for edits | Yes |
| InApproval | InApproval | Submitted for internal approval | Limited |

---

## Phase 3: Contract Execution

### Signature Collection

**Signature Fields on Contract:**

| Field | API Name | Type | Description |
|-------|----------|------|-------------|
| Company Signed By | `CompanySignedId` | Lookup (User) | User who signed for the company |
| Company Signed Date | `CompanySignedDate` | Date | Date company representative signed |
| Customer Signed By | `CustomerSignedId` | Lookup (Contact) | Contact who signed for the customer |
| Customer Signed Title | `CustomerSignedTitle` | String | Title of customer signatory |
| Customer Signed Date | `CustomerSignedDate` | Date | Date customer representative signed |

**Populating Signatures (Apex):**

```apex
Contract c = [SELECT Id, Status FROM Contract WHERE Id = :contractId];
c.CompanySignedId = companySignerUserId;
c.CompanySignedDate = Date.today();
c.CustomerSignedId = customerContactId;
c.CustomerSignedTitle = 'VP of Operations';
c.CustomerSignedDate = Date.today();
update c;
```

### E-Signature Integration

```
Contract (Draft/Approved)
    |
    v
Generate PDF --> Send to E-Signature Platform
                     |
      +--------------+--------------+
      |              |              |
   DocuSign     Adobe Sign     Conga Sign
      |              |              |
      +--------------+--------------+
                     |
                     v
          Signature Completed (Callback)
                     |
                     v
          Update Contract:
            - CompanySignedDate
            - CustomerSignedDate
            - CustomerSignedId
            - Status = 'Activated'
```

### Contract Activation

Activating a contract is a significant, one-directional status change. Once activated, most fields become read-only.

**Activation via API:**

```bash
curl -X PATCH https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Contract/800xx000001ABCDEF \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "Status": "Activated"
  }'
```

**Activation via Apex:**

```apex
Contract c = [SELECT Id, Status FROM Contract WHERE Id = :contractId];
c.Status = 'Activated';
update c;
// System auto-populates: ActivatedById, ActivatedDate
```

**Post-Activation Behavior:**

| Aspect | Detail |
|--------|--------|
| `ActivatedById` | Auto-set to the user who performed the activation |
| `ActivatedDate` | Auto-set to the current datetime |
| `EndDate` | Calculated as StartDate + ContractTerm |
| Field Editability | Most fields become read-only |
| Editable After Activation | `OwnerId`, `OwnerExpirationNotice`, `Description`, `SpecialTerms` |
| Status Reversal | Cannot revert from Activated to Draft |

---

## Phase 4: Contract Performance

### Term Tracking

Monitor contract duration and key dates:

```sql
-- Active contracts with remaining term
SELECT Id, ContractNumber, Account.Name,
       StartDate, EndDate, ContractTerm,
       Status, OwnerExpirationNotice,
       Owner.Name
FROM Contract
WHERE Status = 'Activated'
ORDER BY EndDate ASC
```

### Order Management Under Contract

Orders can be linked to Contracts via the `ContractId` field:

```
Contract (Activated)
    |
    +-- Order 1 (Q1 Fulfillment)
    |     +-- OrderItem 1a
    |     +-- OrderItem 1b
    |
    +-- Order 2 (Q2 Fulfillment)
          +-- OrderItem 2a
```

**Creating an Order Under a Contract:**

```apex
Order ord = new Order();
ord.AccountId = contract.AccountId;
ord.ContractId = contract.Id;
ord.EffectiveDate = Date.today();
ord.Status = 'Draft';
ord.Pricebook2Id = contract.Pricebook2Id;
insert ord;
```

**Query Orders by Contract:**

```sql
SELECT Id, ContractNumber, Account.Name,
       (SELECT Id, OrderNumber, Status, TotalAmount, EffectiveDate
        FROM Orders
        ORDER BY EffectiveDate)
FROM Contract
WHERE Status = 'Activated'
  AND Id = :contractId
```

### Compliance Monitoring

**Custom Fields for Compliance Tracking (Common Customizations):**

| Custom Field | Type | Description |
|--------------|------|-------------|
| `Compliance_Status__c` | Picklist | Compliant / At Risk / Non-Compliant |
| `Last_Review_Date__c` | Date | Date of last compliance review |
| `Next_Review_Date__c` | Date | Scheduled next review |
| `SLA_Met__c` | Checkbox | Whether SLA obligations are being met |
| `Penalty_Clause_Active__c` | Checkbox | Whether penalty clauses are in effect |
| `Revenue_Recognized__c` | Currency | Revenue recognized to date |

### Key Performance Queries

```sql
-- Contract value summary by account
SELECT Account.Name,
       COUNT(Id) ContractCount,
       SUM(Contract_Value__c) TotalContractValue
FROM Contract
WHERE Status = 'Activated'
GROUP BY Account.Name
ORDER BY SUM(Contract_Value__c) DESC

-- Contracts with associated orders
SELECT Id, ContractNumber, Account.Name, StartDate, EndDate,
       (SELECT OrderNumber, TotalAmount, Status FROM Orders)
FROM Contract
WHERE Status = 'Activated'
  AND EndDate >= TODAY
```

---

## Phase 5: Contract Renewal

### Expiration Notice Configuration

The `OwnerExpirationNotice` field configures automatic email notifications before contract expiry:

| Value | Notification Timing |
|-------|-------------------|
| `15` | 15 days before EndDate |
| `30` | 30 days before EndDate |
| `45` | 45 days before EndDate |
| `60` | 60 days before EndDate |
| `90` | 90 days before EndDate |
| `120` | 120 days before EndDate |

### Contracts Expiring Soon Query

```sql
-- Contracts expiring in the next 90 days
SELECT Id, ContractNumber, Account.Name,
       StartDate, EndDate, ContractTerm,
       OwnerExpirationNotice, Owner.Name
FROM Contract
WHERE Status = 'Activated'
  AND EndDate = NEXT_N_DAYS:90
ORDER BY EndDate ASC
```

### Renewal Opportunity Creation

When a contract approaches expiration, create a renewal Opportunity:

```apex
// Create renewal Opportunity from expiring Contract
Opportunity renewalOpp = new Opportunity();
renewalOpp.Name = contract.Account.Name + ' - Renewal ' + Date.today().year();
renewalOpp.AccountId = contract.AccountId;
renewalOpp.Type = 'Existing Customer - Renewal';
renewalOpp.StageName = 'Prospecting';
renewalOpp.CloseDate = contract.EndDate;
renewalOpp.Amount = contract.Contract_Value__c;
renewalOpp.Description = 'Renewal of Contract ' + contract.ContractNumber;
insert renewalOpp;
```

### Contract Cloning for Renewal

Clone an existing contract to create a renewal contract with updated dates:

```apex
// Clone contract for renewal
Contract original = [
    SELECT AccountId, Pricebook2Id, ContractTerm, SpecialTerms,
           Description, OwnerExpirationNotice, OwnerId,
           BillingStreet, BillingCity, BillingState,
           BillingPostalCode, BillingCountry
    FROM Contract
    WHERE Id = :expiringContractId
];

Contract renewal = original.clone(false, true, false, false);
renewal.StartDate = original.EndDate.addDays(1); // Day after original ends
renewal.Status = 'Draft';
renewal.Description = 'Renewal of Contract ' + original.ContractNumber;
insert renewal;
```

### Automated Renewal Flow (Scheduled)

```
Start (Scheduled: Daily at 6 AM)
  |
  v
Get Records: Contract WHERE Status = 'Activated'
             AND EndDate = TODAY + 90
  |
  v
Loop: For each Contract
  |
  v
Create Opportunity: Type = "Existing Customer - Renewal"
                    AccountId = Contract.AccountId
  |
  v
Create Task: "Review Contract Renewal"
             Assigned to Account Owner
             Due Date = Contract.EndDate - 60
  |
  v
Send Email: Renewal notification to Contract Owner and Account Owner
```

---

## Phase 6: Contract Termination

### Termination Paths

```
Activated Contract
    |
    +---> Natural Expiration (EndDate passes)
    |         StatusCode = 'Expired'
    |
    +---> Early Termination (Manual/Process)
              StatusCode = 'Terminated'
```

### Status vs StatusCode

The `Status` field is writeable and has three values: `Draft`, `InApproval`, `Activated`. The `StatusCode` field is read-only and includes two additional system-managed states:

| StatusCode | Trigger | Description |
|------------|---------|-------------|
| `Draft` | Manual/Default | Contract is being prepared |
| `InApproval` | Approval process | Pending review |
| `Activated` | Manual/Approval | Contract is active |
| `Terminated` | Manual/Process | Contract terminated early before EndDate |
| `Expired` | System | Contract passed its EndDate |

### Querying Terminated and Expired Contracts

```sql
-- All terminated contracts
SELECT Id, ContractNumber, Account.Name,
       StartDate, EndDate, StatusCode,
       LastModifiedDate
FROM Contract
WHERE StatusCode = 'Terminated'
ORDER BY LastModifiedDate DESC

-- All expired contracts
SELECT Id, ContractNumber, Account.Name,
       StartDate, EndDate, StatusCode
FROM Contract
WHERE StatusCode = 'Expired'
ORDER BY EndDate DESC

-- Contracts terminated or expired this quarter
SELECT Id, ContractNumber, Account.Name,
       StatusCode, EndDate
FROM Contract
WHERE StatusCode IN ('Terminated', 'Expired')
  AND EndDate = THIS_FISCAL_QUARTER
```

### Early Termination Workflow

**Custom Fields for Termination Tracking:**

| Custom Field | Type | Description |
|--------------|------|-------------|
| `Termination_Reason__c` | Picklist | Breach / Mutual Agreement / Convenience / Non-Payment |
| `Termination_Date__c` | Date | Effective termination date |
| `Termination_Notice_Date__c` | Date | Date termination notice was given |
| `Early_Termination_Fee__c` | Currency | Penalty or fee for early termination |
| `Termination_Approved_By__c` | Lookup (User) | Approver of the termination |

---

## Key SOQL Queries

### Contract Pipeline Overview

```sql
SELECT Status,
       COUNT(Id) ContractCount
FROM Contract
GROUP BY Status
ORDER BY Status
```

### Active Contracts by Account

```sql
SELECT Account.Name,
       COUNT(Id) ActiveContracts,
       MIN(StartDate) EarliestStart,
       MAX(EndDate) LatestEnd
FROM Contract
WHERE Status = 'Activated'
GROUP BY Account.Name
ORDER BY COUNT(Id) DESC
```

### Contracts with Signature Details

```sql
SELECT Id, ContractNumber, Account.Name,
       CompanySignedId, CompanySignedDate,
       CustomerSignedId, CustomerSignedTitle, CustomerSignedDate,
       ActivatedById, ActivatedDate
FROM Contract
WHERE Status = 'Activated'
  AND ActivatedDate = LAST_N_DAYS:30
ORDER BY ActivatedDate DESC
```

### Contract Renewal Candidates

```sql
SELECT Id, ContractNumber, Account.Name,
       StartDate, EndDate, ContractTerm,
       Owner.Name, OwnerExpirationNotice
FROM Contract
WHERE Status = 'Activated'
  AND EndDate = NEXT_N_DAYS:120
  AND Id NOT IN (
      SELECT Contract__c FROM Contract
      WHERE Status = 'Draft'
        AND Description LIKE '%Renewal%'
  )
ORDER BY EndDate ASC
```

### Recently Activated Contracts

```sql
SELECT Id, ContractNumber, Account.Name,
       ActivatedDate, ActivatedBy.Name,
       StartDate, EndDate, ContractTerm
FROM Contract
WHERE ActivatedDate = LAST_N_DAYS:30
ORDER BY ActivatedDate DESC
```

---

## Automation Patterns

### Flow: Contract Activation Post-Processing

```
Start (Record-Triggered: Contract Updated, Status changed to Activated)
  |
  v
Create Task: "Contract Activated - Begin Onboarding"
             Assigned to Account Owner
  |
  v
Send Email Alert: Notification to Account team
  |
  v
Update Account: Last_Contract_Date__c = TODAY
  |
  v
Create Order (if applicable): Draft Order from Contract
```

### Flow: Contract Expiration Monitoring (Scheduled)

```
Start (Scheduled: Daily)
  |
  v
Get Records: Contract WHERE Status = 'Activated'
             AND EndDate = TODAY + 90
  |
  v
Loop: For each Contract
  |
  +---> Create Opportunity (Renewal type)
  +---> Create Task for Account Owner
  +---> Send Email notification
```

### Apex Trigger: Prevent Activation Without Signatures

```apex
trigger ContractActivationValidation on Contract (before update) {
    for (Contract c : Trigger.new) {
        Contract oldContract = Trigger.oldMap.get(c.Id);

        // Validate signatures before activation
        if (c.Status == 'Activated' && oldContract.Status != 'Activated') {
            if (c.CompanySignedDate == null) {
                c.addError('Company signature date is required before activation.');
            }
            if (c.CustomerSignedDate == null) {
                c.addError('Customer signature date is required before activation.');
            }
            if (c.StartDate == null || c.ContractTerm == null) {
                c.addError('Start Date and Contract Term are required before activation.');
            }
        }
    }
}
```

### Apex Batch: Auto-Renew Expiring Contracts

```apex
global class ContractRenewalBatch implements Database.Batchable<SObject> {

    global Database.QueryLocator start(Database.BatchableContext bc) {
        Date renewalWindow = Date.today().addDays(90);
        return Database.getQueryLocator([
            SELECT Id, AccountId, ContractTerm, Pricebook2Id,
                   SpecialTerms, OwnerExpirationNotice, OwnerId,
                   EndDate, ContractNumber, Account.Name
            FROM Contract
            WHERE Status = 'Activated'
              AND EndDate = :renewalWindow
        ]);
    }

    global void execute(Database.BatchableContext bc, List<Contract> contracts) {
        List<Contract> renewals = new List<Contract>();
        List<Opportunity> opportunities = new List<Opportunity>();

        for (Contract c : contracts) {
            // Clone for renewal
            Contract renewal = c.clone(false, true, false, false);
            renewal.StartDate = c.EndDate.addDays(1);
            renewal.Status = 'Draft';
            renewal.Description = 'Auto-renewal of Contract ' + c.ContractNumber;
            renewals.add(renewal);

            // Create renewal opportunity
            Opportunity opp = new Opportunity();
            opp.Name = c.Account.Name + ' - Renewal ' + Date.today().year();
            opp.AccountId = c.AccountId;
            opp.Type = 'Existing Customer - Renewal';
            opp.StageName = 'Prospecting';
            opp.CloseDate = c.EndDate;
            opportunities.add(opp);
        }

        insert renewals;
        insert opportunities;
    }

    global void finish(Database.BatchableContext bc) {
        // Send summary email to contract management team
    }
}
```

---

## Key Metrics and KPIs

| KPI | Formula | Target |
|-----|---------|--------|
| Active Contract Count | COUNT(Contract) WHERE Status = Activated | Track trend |
| Average Contract Term | AVG(ContractTerm) for activated contracts | Benchmark |
| Renewal Rate | Renewed Contracts / Expiring Contracts | > 80% |
| Time to Activation | AVG(ActivatedDate - CreatedDate) | < 14 days |
| Contracts Expiring (Next 90 Days) | COUNT(Contract) WHERE EndDate in NEXT_90_DAYS | Monitor |
| Early Termination Rate | Terminated / Total Activated | < 5% |
| Approval Turnaround | AVG(time in InApproval status) | < 3 business days |

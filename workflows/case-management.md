# Case Management Workflow

## Overview

The Case Management workflow covers the complete lifecycle of customer support cases in Salesforce, from initial creation through resolution and post-resolution analytics. This process involves Service Cloud features and spans multiple objects including Case, Account, Contact, Entitlement, Knowledge, and related custom objects.

### Process Flow Diagram

```
+-------------+     +----------------+     +-----------------+
|   CASE      | --> | CLASSIFICATION | --> | INVESTIGATION   |
|  Creation   |     | & Routing      |     | & Working       |
| (Multi-     |     | (Type, Priority|     | (Research,      |
|  Channel)   |     |  SLA, Team)    |     |  Collaborate)   |
+-------------+     +----------------+     +-----------------+
                                                   |
                                                   v
+-------------+     +----------------+     +-----------------+
|  REPORTING  | <-- |  RESOLUTION    | <-- |  ESCALATION     |
|  & Analytics|     |  & Closure     |     |  (If Needed)    |
+-------------+     +----------------+     +-----------------+
```

### Case Lifecycle

```
New --> Working --> Escalated (optional) --> Closed
  |                     |
  +-- Waiting on        +-- Waiting on Customer
      Customer               (Paused SLA)
```

---

## Phase 1: Case Creation

### Channels

| Channel | Description | Setup Location |
|---------|-------------|----------------|
| Web-to-Case | HTML form on website/portal | Setup > Web-to-Case |
| Email-to-Case | Inbound email creates cases | Setup > Email-to-Case |
| Phone (Manual) | Agent creates during call | New Case in Service Console |
| API | Programmatic case creation | `POST /services/data/vXX.0/sobjects/Case` |
| Chat / Live Agent | Chat transcript converts to case | Setup > Chat > Chat Buttons |
| Social Media | Posts from social channels | Social Studio / Social Customer Service |
| Community / Experience Cloud | Customer self-service portal | Experience Cloud Case component |
| SMS / Messaging | Text-based case creation | Messaging Settings |

### Web-to-Case Configuration

**Setup:** Setup > Web-to-Case

```html
<!-- Generated Web-to-Case Form -->
<form action="https://webto.salesforce.com/servlet/servlet.WebToCase" method="POST">
  <input type="hidden" name="orgid" value="00Dxxxxxxxxxxxxxxx">
  <input type="hidden" name="retURL" value="https://yoursite.com/thank-you">

  <label for="name">Contact Name</label>
  <input id="name" name="name" type="text" />

  <label for="email">Email</label>
  <input id="email" name="email" type="text" />

  <label for="subject">Subject</label>
  <input id="subject" name="subject" type="text" />

  <label for="description">Description</label>
  <textarea id="description" name="description"></textarea>

  <label for="priority">Priority</label>
  <select id="priority" name="priority">
    <option value="Low">Low</option>
    <option value="Medium">Medium</option>
    <option value="High">High</option>
  </select>

  <input type="submit" value="Submit" />
</form>
```

### Email-to-Case Configuration

**Setup:** Setup > Email-to-Case

| Setting | Description |
|---------|-------------|
| Routing Address | support@yourcompany.com |
| Case Origin | Email |
| Case Owner | Support Queue |
| Task Creation | Create Task from email threads |
| Attachment Size Limit | 25 MB per email |
| Thread Matching | Match replies to existing cases via Thread ID |

**Email Threading:**
- Salesforce adds a `ref:` thread ID to outbound emails
- Incoming replies with matching thread ID are attached to the existing Case
- Format: `ref:_00Dxx._500xx:ref`

### Case Auto-Assignment Rules

**Setup:** Setup > Case Assignment Rules

```
Rule: Support Case Routing
├── Entry 1: Priority = "Critical" AND Type = "Technical"
│   └── Assign to: Tier 3 Engineering Queue
├── Entry 2: Priority = "High" AND Origin = "Phone"
│   └── Assign to: Senior Support Queue
├── Entry 3: Account.Type = "Enterprise"
│   └── Assign to: Enterprise Support Queue
├── Entry 4: Type = "Billing"
│   └── Assign to: Billing Support Queue
├── Entry 5: Product__c = "Platform"
│   └── Assign to: Platform Support Queue
└── Default: Assign to: General Support Queue
```

### Case Auto-Response Rules

**Setup:** Setup > Case Auto-Response Rules

Automatically send acknowledgment emails when cases are created:

```
Rule: Case Auto-Response
├── Entry 1: Priority = "Critical"
│   └── Template: Critical_Case_Acknowledgment
│       (Subject: "Urgent: We've received your case #{CaseNumber}")
├── Entry 2: Origin = "Web"
│   └── Template: Web_Case_Acknowledgment
│       (Subject: "Thank you for contacting us - Case #{CaseNumber}")
└── Default: Template: Standard_Case_Acknowledgment
    (Subject: "Case #{CaseNumber} has been created")
```

### Required Data Capture

**Standard Case Fields:**

| Field | API Name | Required | Description |
|-------|----------|----------|-------------|
| Case Number | `CaseNumber` | Auto | Auto-generated unique identifier |
| Status | `Status` | Yes | Current case status |
| Priority | `Priority` | Yes | Low / Medium / High / Critical |
| Origin | `Origin` | Yes | Channel of creation |
| Subject | `Subject` | Recommended | Brief description |
| Description | `Description` | Recommended | Detailed problem description |
| Type | `Type` | Recommended | Question / Problem / Feature Request |
| Reason | `Reason` | Optional | Root cause category |
| Account | `AccountId` | Recommended | Associated account |
| Contact | `ContactId` | Recommended | Reporting contact |
| Asset | `AssetId` | Optional | Related product/asset |
| Entitlement | `EntitlementId` | Optional | Service entitlement |

### Account/Contact Association

```sql
-- Find Contact and Account for incoming case
SELECT Id, Name, AccountId, Account.Name, Email, Phone
FROM Contact
WHERE Email = :incomingEmail
LIMIT 1

-- Associate case with Account and Contact
UPDATE Case
SET AccountId = :contact.AccountId,
    ContactId = :contact.Id
WHERE Id = :caseId
```

**Auto-Association Logic (Email-to-Case):**
1. Match incoming email address to `Contact.Email`
2. If Contact found, set `ContactId` and `AccountId` (from Contact's Account)
3. If no Contact match, case is created without association (orphan case)

---

## Phase 2: Case Classification

### Type, Priority, Origin Classification

**Case Type Values:**

| Type | Description |
|------|-------------|
| Question | General inquiry, how-to question |
| Problem | Something is broken or not working |
| Feature Request | Enhancement or new functionality request |
| Incident | Service disruption or outage |
| Task | Internal work item or action |

**Priority Matrix:**

| Priority | Impact | Urgency | Response SLA | Resolution SLA |
|----------|--------|---------|-------------|----------------|
| Critical | Business down | Immediate | 15 minutes | 4 hours |
| High | Major feature broken | Same day | 1 hour | 8 hours |
| Medium | Workaround available | Next business day | 4 hours | 24 hours |
| Low | Minor issue | Convenience | 8 hours | 72 hours |

**Origin Values:**

| Origin | Description |
|--------|-------------|
| Phone | Telephone call |
| Email | Email submission |
| Web | Web form or portal |
| Chat | Live chat / messaging |
| Social | Social media |
| Internal | Internal escalation |

### Record Type Routing

Use Record Types to differentiate case processes:

| Record Type | Description | Page Layout | Process |
|-------------|-------------|-------------|---------|
| Technical Support | Product issues | Technical fields visible | Tier-based routing |
| Billing Inquiry | Payment/invoice issues | Billing fields visible | Finance routing |
| Feature Request | Enhancement requests | Product fields visible | Product team routing |
| Incident | Service outages | Incident fields visible | Incident management |

### Entitlement Verification

Entitlements determine the level of support a customer is entitled to.

```sql
-- Check customer entitlements
SELECT Id, Name, AccountId, Status, StartDate, EndDate,
       SlaProcess.Name, SlaProcess.Description,
       Type, RemainingCases
FROM Entitlement
WHERE AccountId = :accountId
  AND Status = 'Active'
  AND StartDate <= TODAY
  AND EndDate >= TODAY
```

**Entitlement Process:**
```
Case Created --> Check Entitlement --> Entitlement Found?
    |                                       |
    |                              +--------+--------+
    |                              |                 |
    |                             Yes                No
    |                              |                 |
    |                     Apply SLA Milestones   Default SLA
    |                              |                 |
    v                              v                 v
    Case Updated with EntitlementId and SLA Process
```

### SLA Assignment (Milestone Tracking)

**Milestones** track the SLA commitments for each case:

| Milestone | Description | Typical Target |
|-----------|-------------|----------------|
| First Response | Time to first substantive reply | 1-4 hours |
| Resolution | Time to case resolution | 4-72 hours |
| Customer Contact | Time between customer updates | 24 hours |
| Escalation | Auto-escalate if milestone missed | Varies |

**Milestone Query:**
```sql
SELECT Id, CaseId, MilestoneType.Name,
       StartDate, TargetDate, CompletionDate,
       IsViolated, TimeRemainingInMins,
       ElapsedTimeInMins
FROM CaseMilestone
WHERE CaseId = :caseId
ORDER BY TargetDate
```

**Business Hours Consideration:**
- Milestones are calculated based on Business Hours configuration
- Setup > Business Hours defines operating hours
- Weekends and holidays are excluded from SLA calculations

### Case Teams Assignment

Case Teams allow multiple users to collaborate on a case:

```sql
-- Query Case Team Members
SELECT Id, MemberId, Member.Name, TeamRoleId, TeamRole.Name
FROM CaseTeamMember
WHERE ParentId = :caseId
```

**Predefined Case Teams:**
- Technical Support Team: Support Engineer + QA Engineer
- Escalation Team: Support Manager + Engineering Lead
- Enterprise Team: Account Manager + Support Engineer + CSM

---

## Phase 3: Case Investigation

### Status: New to Working

```
New --> Working --> Waiting on Customer --> Working --> Closed
                        |                    ^
                        +--------------------+
                        (Customer responds)
```

| Status | Description | SLA Clock |
|--------|-------------|-----------|
| New | Unassigned or not yet started | Running |
| Working | Agent actively investigating | Running |
| Waiting on Customer | Awaiting customer input | Paused |
| Waiting on Internal | Awaiting internal resource | Running |
| Escalated | Escalated to higher tier | Running |
| Closed | Resolution provided | Stopped |

### Knowledge Article Search

Agents search the Knowledge Base to find solutions:

```sql
-- Search Knowledge Articles
SELECT Id, Title, Summary, ArticleNumber,
       KnowledgeArticleId, VersionNumber
FROM KnowledgeArticleVersion
WHERE PublishStatus = 'Online'
  AND Language = 'en_US'
  AND Title LIKE '%error message%'
ORDER BY LastModifiedDate DESC
```

**Knowledge Integration with Cases:**
- Articles can be attached to Cases via `CaseArticle` junction object
- Suggested articles appear based on case Subject and Description
- Article feedback tracks usefulness per case

```sql
-- Attach Knowledge Article to Case
INSERT INTO CaseArticle (CaseId, KnowledgeArticleId)
VALUES (:caseId, :articleId)

-- Query articles linked to a case
SELECT KnowledgeArticleId, KnowledgeArticleVersion.Title,
       KnowledgeArticleVersion.Summary
FROM CaseArticle
WHERE CaseId = :caseId
```

### Case Comments and Communication

**CaseComment Object:**

| Field | API Name | Description |
|-------|----------|-------------|
| Body | `CommentBody` | Comment text |
| Is Public | `IsPublished` | Visible to customer (portal) |
| Created By | `CreatedById` | Comment author |
| Created Date | `CreatedDate` | Timestamp |

```sql
-- Query Case Comments
SELECT Id, CommentBody, IsPublished,
       CreatedBy.Name, CreatedDate
FROM CaseComment
WHERE ParentId = :caseId
ORDER BY CreatedDate DESC
```

**EmailMessage Object (Email-to-Case):**

```sql
-- Query emails on a Case
SELECT Id, Subject, TextBody, HtmlBody,
       FromAddress, ToAddress,
       Status, Incoming, MessageDate,
       HasAttachment
FROM EmailMessage
WHERE ParentId = :caseId
ORDER BY MessageDate DESC
```

### Internal Collaboration

**Chatter on Cases:**
```sql
-- Query Chatter feed on Case
SELECT Id, Body, CreatedBy.Name, CreatedDate,
       Type, CommentCount, LikeCount
FROM FeedItem
WHERE ParentId = :caseId
ORDER BY CreatedDate DESC
```

**@Mentions:** Use @mention to pull in specific team members for input
**Topics:** Tag cases with topics for categorization and searchability

### Related Cases (ParentId Hierarchy)

Cases can be organized in parent-child hierarchies:

```
Parent Case: "System Outage - East Region"
├── Child Case: "Customer A - Can't login"
├── Child Case: "Customer B - Dashboard error"
└── Child Case: "Customer C - API timeouts"
```

```sql
-- Query child cases
SELECT Id, CaseNumber, Subject, Status, Priority,
       Contact.Name, Account.Name
FROM Case
WHERE ParentId = :parentCaseId
ORDER BY Priority, CreatedDate

-- Query parent case
SELECT Id, CaseNumber, Subject, Status,
       (SELECT Id, CaseNumber, Subject, Status FROM Cases)
FROM Case
WHERE Id = :parentCaseId
```

### Asset Association

Link cases to specific customer assets (products, subscriptions):

```sql
-- Find customer assets
SELECT Id, Name, Product2.Name, SerialNumber,
       Status, InstallDate, PurchaseDate
FROM Asset
WHERE AccountId = :accountId
  AND Status = 'Active'

-- Set Asset on Case
UPDATE Case
SET AssetId = :assetId
WHERE Id = :caseId
```

---

## Phase 4: Case Escalation

### Escalation Rules and Criteria

**Setup:** Setup > Escalation Rules

```
Rule: Support Case Escalation
├── Entry 1: Priority = "Critical" AND Status != "Closed"
│   └── Escalate after: 1 hour
│       Action: Reassign to Tier 3 Queue, Notify VP Support
├── Entry 2: Priority = "High" AND Status = "New"
│   └── Escalate after: 2 hours
│       Action: Reassign to Senior Support Queue, Notify Manager
├── Entry 3: IsEscalated = false AND Status = "Working"
│   └── Escalate after: 24 hours (business hours)
│       Action: Notify Case Owner and Manager
└── Entry 4: Priority = "Medium" AND Status = "New"
    └── Escalate after: 8 hours (business hours)
        Action: Notify Support Manager
```

### Time-Based Escalation

**Escalation Clock Settings:**

| Setting | Options |
|---------|---------|
| Criteria | Field values that trigger escalation |
| Time Trigger | Hours since case creation or last modification |
| Business Hours | Use business hours calendar for calculation |
| Escalation Action | Reassign, notify, or both |

**Business Hours Calculation:**
- Escalation timers respect Business Hours configuration
- Weekends and holidays are excluded
- Different Business Hours can apply to different escalation rules

### Notification Workflows

**Escalation Notifications:**

| Recipient | Notification Type | Content |
|-----------|------------------|---------|
| Case Owner | Email Alert | "Your case {CaseNumber} is approaching SLA breach" |
| Support Manager | Email Alert | "Case {CaseNumber} has been escalated" |
| VP Support | Email Alert + Chatter Post | "Critical case escalation: {Subject}" |
| Account Owner | Email Alert | "Your customer's case has been escalated" |

**Notification Template Fields:**
```
Subject: [ESCALATION] Case {!Case.CaseNumber}: {!Case.Subject}
Body:
  Case Number: {!Case.CaseNumber}
  Account: {!Case.Account}
  Contact: {!Case.Contact}
  Priority: {!Case.Priority}
  Status: {!Case.Status}
  Created: {!Case.CreatedDate}
  Age: {!Case.Age__c} hours
  Description: {!Case.Description}
  Link: {!Case.Link}
```

### IsEscalated Flag

The `IsEscalated` checkbox field on Case:

| State | Meaning |
|-------|---------|
| `false` | Normal case processing |
| `true` | Case has been escalated (set by escalation rule or manually) |

```sql
-- Query escalated cases
SELECT Id, CaseNumber, Subject, Priority, Status,
       Account.Name, Contact.Name,
       CreatedDate, IsEscalated
FROM Case
WHERE IsEscalated = true
  AND IsClosed = false
ORDER BY Priority, CreatedDate
```

### Management Visibility

**Escalated Case Dashboard Components:**
- Open escalated cases by priority
- Escalated case aging (time since escalation)
- Escalation rate (escalated / total cases)
- SLA breach count
- Cases approaching SLA deadline

---

## Phase 5: Case Resolution

### Solution Identification

**Resolution Process:**
1. Identify root cause through investigation
2. Search Knowledge Base for existing solutions
3. Develop and test solution if new issue
4. Communicate solution to customer
5. Verify customer accepts resolution

### Status: Working to Closed

```
Working --> Resolved (Agent marks resolved)
              |
              v
         Customer Confirms?
         /              \
       Yes               No
        |                 |
        v                 v
     Closed          Reopened (Working)
```

**Closed Case Sub-Statuses:**

| Status | Description |
|--------|-------------|
| Closed - Resolved | Issue fixed, customer confirmed |
| Closed - Duplicate | Duplicate of existing case |
| Closed - No Response | Customer did not respond |
| Closed - Not a Bug | Working as designed |
| Closed - Known Issue | Documented known limitation |

### ClosedDate Capture

When a Case is closed:
- `ClosedDate` is automatically set to the current datetime
- `IsClosed` is set to `true`
- SLA milestones are completed
- Case becomes read-only (based on page layout settings)

```sql
-- Query closed case details
SELECT Id, CaseNumber, Subject,
       CreatedDate, ClosedDate,
       Status, Resolution__c,
       IsClosed
FROM Case
WHERE IsClosed = true
  AND ClosedDate = THIS_MONTH
```

### Customer Satisfaction Survey

**CSAT Survey Workflow:**

```
Case Closed --> Trigger Survey Flow --> Send Survey Email
                                           |
                                    Customer Responds
                                           |
                                    Store Survey Results
                                           |
                                    Update Case with Score
```

**Survey Fields (Custom):**

| Field | Type | Values |
|-------|------|--------|
| `CSAT_Score__c` | Number | 1-5 |
| `CSAT_Comment__c` | Text Area | Free text feedback |
| `Survey_Sent_Date__c` | DateTime | When survey was sent |
| `Survey_Response_Date__c` | DateTime | When customer responded |
| `NPS_Score__c` | Number | 0-10 (Net Promoter Score) |

### Knowledge Article Creation (Case to Knowledge)

When a case reveals a new solution, create a Knowledge article:

**Case-to-Article Flow:**
```
Resolved Case --> Agent Creates Article Draft
                      |
                      v
                 Article Review
                      |
                      v
                 Article Published
                      |
                      v
                 Link Article to Case
                      |
                      v
                 Available for Future Cases
```

```apex
// Create Knowledge Article from Case
KnowledgeArticleVersion article = new KnowledgeArticleVersion();
article.Title = 'Resolution: ' + caseRecord.Subject;
article.Summary = caseRecord.Description;
article.Solution__c = caseRecord.Resolution__c;
article.SourceId = caseRecord.Id; // Links to originating Case
insert article;
```

---

## Phase 6: Reporting and Analytics

### Case Aging Reports

```sql
-- Case aging by priority
SELECT Priority,
       COUNT(Id) OpenCases,
       AVG(CALENDAR_YEAR(CreatedDate)) AvgAge,
       MIN(CreatedDate) OldestCase
FROM Case
WHERE IsClosed = false
GROUP BY Priority
ORDER BY Priority
```

**Aging Buckets:**

| Bucket | Range | Action |
|--------|-------|--------|
| Fresh | 0-24 hours | Normal processing |
| Aging | 1-3 days | Monitor closely |
| Stale | 3-7 days | Manager review |
| Critical | 7+ days | VP escalation |

### SLA Compliance Metrics

```sql
-- SLA compliance rate
SELECT MilestoneType.Name,
       COUNT(Id) TotalMilestones,
       SUM(CASE WHEN IsViolated = true THEN 1 ELSE 0 END) ViolatedCount,
       SUM(CASE WHEN IsViolated = false AND CompletionDate != null THEN 1 ELSE 0 END) MetCount
FROM CaseMilestone
WHERE StartDate = THIS_FISCAL_QUARTER
GROUP BY MilestoneType.Name
```

### First-Call Resolution Rate

```sql
-- First-call resolution (cases closed same day as creation)
SELECT COUNT(Id) TotalClosed,
       SUM(CASE
           WHEN DAY_ONLY(CreatedDate) = DAY_ONLY(ClosedDate) THEN 1
           ELSE 0
       END) FirstDayResolution
FROM Case
WHERE IsClosed = true
  AND ClosedDate = THIS_MONTH
```

### Customer Satisfaction Scores

```sql
-- CSAT by support agent
SELECT Owner.Name,
       COUNT(Id) CasesResolved,
       AVG(CSAT_Score__c) AvgCSAT,
       MIN(CSAT_Score__c) MinCSAT,
       MAX(CSAT_Score__c) MaxCSAT
FROM Case
WHERE IsClosed = true
  AND CSAT_Score__c != null
  AND ClosedDate = THIS_FISCAL_QUARTER
GROUP BY Owner.Name
ORDER BY AVG(CSAT_Score__c) DESC
```

### Case Volume Trends

```sql
-- Case volume by month and origin
SELECT CALENDAR_MONTH(CreatedDate) Month,
       CALENDAR_YEAR(CreatedDate) Year,
       Origin,
       COUNT(Id) CaseCount
FROM Case
WHERE CreatedDate = THIS_FISCAL_YEAR
GROUP BY CALENDAR_MONTH(CreatedDate), CALENDAR_YEAR(CreatedDate), Origin
ORDER BY CALENDAR_YEAR(CreatedDate), CALENDAR_MONTH(CreatedDate)
```

```sql
-- Case backlog trend
SELECT Status,
       COUNT(Id) CaseCount,
       AVG(Age__c) AvgAge
FROM Case
WHERE IsClosed = false
GROUP BY Status
ORDER BY COUNT(Id) DESC
```

---

## Key SOQL Queries for Case Management

### Open Cases by Account
```sql
SELECT Account.Name,
       COUNT(Id) OpenCases,
       SUM(CASE WHEN Priority = 'Critical' THEN 1 ELSE 0 END) CriticalCases,
       SUM(CASE WHEN Priority = 'High' THEN 1 ELSE 0 END) HighCases
FROM Case
WHERE IsClosed = false
GROUP BY Account.Name
ORDER BY COUNT(Id) DESC
LIMIT 20
```

### Cases with SLA at Risk
```sql
SELECT c.Id, c.CaseNumber, c.Subject, c.Priority, c.Status,
       c.Account.Name, c.Contact.Name, c.Owner.Name,
       (SELECT MilestoneType.Name, TargetDate, TimeRemainingInMins
        FROM CaseMilestones
        WHERE IsCompleted = false AND IsViolated = false
        ORDER BY TargetDate)
FROM Case c
WHERE c.IsClosed = false
  AND c.Id IN (
      SELECT CaseId FROM CaseMilestone
      WHERE IsCompleted = false
        AND IsViolated = false
        AND TimeRemainingInMins < 60
  )
ORDER BY c.Priority
```

### Agent Performance Metrics
```sql
SELECT OwnerId, Owner.Name,
       COUNT(Id) TotalCases,
       SUM(CASE WHEN IsClosed = true THEN 1 ELSE 0 END) ClosedCases,
       AVG(CSAT_Score__c) AvgCSAT
FROM Case
WHERE CreatedDate = THIS_MONTH
GROUP BY OwnerId, Owner.Name
ORDER BY COUNT(Id) DESC
```

### Case Resolution Time by Type
```sql
SELECT Type, Priority,
       COUNT(Id) CaseCount,
       AVG(Resolution_Time_Hours__c) AvgResolutionHours,
       MIN(Resolution_Time_Hours__c) MinResolutionHours,
       MAX(Resolution_Time_Hours__c) MaxResolutionHours
FROM Case
WHERE IsClosed = true
  AND ClosedDate = THIS_FISCAL_QUARTER
GROUP BY Type, Priority
ORDER BY Type, Priority
```

### Escalated Cases Detail
```sql
SELECT Id, CaseNumber, Subject, Priority, Status,
       Account.Name, Contact.Name, Owner.Name,
       CreatedDate, IsEscalated,
       (SELECT CommentBody, CreatedBy.Name, CreatedDate
        FROM CaseComments
        ORDER BY CreatedDate DESC
        LIMIT 5)
FROM Case
WHERE IsEscalated = true
  AND IsClosed = false
ORDER BY Priority, CreatedDate
```

---

## Automation Patterns (Flow, Process Builder, Apex)

### Flow: Case Routing by Product

```
Start (Record-Triggered: Case Created)
  |
  v
Decision: Product__c = "Platform"?
  |-- Yes --> Assign to Platform Support Queue
  |-- No  --> Decision: Product__c = "Integration"?
                |-- Yes --> Assign to Integration Support Queue
                |-- No  --> Decision: Product__c = "Mobile"?
                              |-- Yes --> Assign to Mobile Support Queue
                              |-- No  --> Assign to General Support Queue
  |
  v
Send Auto-Response Email based on Product
  |
  v
Check Entitlement for Account
  |
  v
Set SLA Milestones based on Entitlement
```

### Flow: SLA Breach Alert

```
Start (Scheduled: Every 15 minutes)
  |
  v
Get Records: CaseMilestone WHERE IsCompleted = false
             AND TimeRemainingInMins <= 30 AND IsViolated = false
  |
  v
Loop: For each CaseMilestone
  |
  v
Send Email Alert to Case Owner: "SLA breach imminent"
  |
  v
Post to Chatter on Case: "@Manager - SLA breach in {TimeRemaining} mins"
  |
  v
Update Case: SLA_Warning__c = true
```

### Apex Trigger: Auto-Close Stale Cases

```apex
// Scheduled Apex to close cases with no customer response
global class AutoCloseStaleCase implements Schedulable {
    global void execute(SchedulableContext sc) {
        List<Case> staleCases = [
            SELECT Id, Status, Last_Customer_Response__c
            FROM Case
            WHERE Status = 'Waiting on Customer'
              AND Last_Customer_Response__c < :Date.today().addDays(-14)
              AND IsClosed = false
        ];

        for (Case c : staleCases) {
            c.Status = 'Closed';
            c.Resolution__c = 'Auto-closed: No customer response after 14 days';
        }

        update staleCases;
    }
}
```

### Apex Trigger: Case Milestone Automation

```apex
trigger CaseStatusChange on Case (after update) {
    List<Id> casesToComplete = new List<Id>();

    for (Case c : Trigger.new) {
        Case oldCase = Trigger.oldMap.get(c.Id);

        // When case moves from New to Working, complete First Response milestone
        if (c.Status == 'Working' && oldCase.Status == 'New') {
            casesToComplete.add(c.Id);
        }
    }

    if (!casesToComplete.isEmpty()) {
        // Complete the First Response milestone
        List<CaseMilestone> milestones = [
            SELECT Id, CaseId, MilestoneType.Name, CompletionDate
            FROM CaseMilestone
            WHERE CaseId IN :casesToComplete
              AND MilestoneType.Name = 'First Response'
              AND CompletionDate = null
        ];

        for (CaseMilestone cm : milestones) {
            cm.CompletionDate = DateTime.now();
        }

        update milestones;
    }
}
```

### Process Builder: Case Notification Workflow

| Trigger | Criteria | Immediate Actions |
|---------|----------|-------------------|
| Case Created | Priority = Critical | Email alert to VP Support; Chatter post to #critical-cases |
| Case Updated | Status changed to Escalated | Email alert to Manager; Update IsEscalated = true |
| Case Updated | Status changed to Closed | Send CSAT survey; Update ClosedDate |
| Case Updated | Priority changed to Critical | Reassign to Tier 3 queue; Email alert |
| Case Updated | Owner changed | Notify new owner; Notify previous owner |

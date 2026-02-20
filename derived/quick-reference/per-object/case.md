# Case -- Quick Reference Card

| Property | Value |
|----------|-------|
| **Object Name** | Case |
| **API Name** | Case |
| **Key Prefix** | 500 |
| **Label** | Case |
| **Plural Label** | Cases |

---

## Required Fields

- No fields are required by default (out of the box)
- Commonly required via page layout or validation rules: **Status**, **Origin**

---

## Key Fields

| Field | API Name | Type | Description |
|-------|----------|------|-------------|
| Case ID | Id | id | Unique 18-char identifier |
| Case Number | CaseNumber | auto number | System-generated number (read-only) |
| Subject | Subject | string | Brief description of the issue |
| Description | Description | textarea | Detailed description |
| Status | Status | picklist | Current case status |
| Priority | Priority | picklist | Urgency level |
| Origin | Origin | picklist | How the case was created |
| Type | Type | picklist | Case classification |
| Reason | Reason | picklist | Reason for the case |
| Account | AccountId | reference | Associated account |
| Contact | ContactId | reference | Associated contact |
| Parent Case | ParentId | reference | Self-referential for case hierarchy |
| Owner | OwnerId | reference | Assigned user or queue |
| Is Closed | IsClosed | boolean | Whether the case is closed (read-only) |
| Is Escalated | IsEscalated | boolean | Whether the case is escalated |
| Closed Date | ClosedDate | datetime | When the case was closed |
| Supplied Name | SuppliedName | string | Name from web-to-case or email-to-case |
| Supplied Email | SuppliedEmail | email | Email from web-to-case or email-to-case |
| Supplied Phone | SuppliedPhone | string | Phone from web-to-case |
| Supplied Company | SuppliedCompany | string | Company from web-to-case |

---

## Key Relationships

### Parent Relationships (Case looks up to)
- **Account** (AccountId)
- **Contact** (ContactId)
- **Parent Case** (ParentId) -- self-referential hierarchy

### Child Relationships
| Child Object | Relationship Name | Foreign Key |
|-------------|-------------------|-------------|
| Case (child cases) | Cases | ParentId |
| CaseComment | CaseComments | ParentId |
| CaseHistory | Histories | CaseId |
| EmailMessage | EmailMessages | ParentId |
| FeedItem | Feeds | ParentId |
| Task | Tasks | WhatId |
| Event | Events | WhatId |
| CaseSolution | CaseSolutions | CaseId |
| Attachment | Attachments | ParentId |

---

## Common SOQL Queries

```sql
-- Open cases by priority
SELECT Id, CaseNumber, Subject, Status, Priority, Account.Name, Contact.Name
FROM Case
WHERE IsClosed = false
ORDER BY Priority ASC, CreatedDate ASC

-- Cases created this week
SELECT Id, CaseNumber, Subject, Status, Origin, CreatedDate
FROM Case
WHERE CreatedDate = THIS_WEEK
ORDER BY CreatedDate DESC

-- Case count by status
SELECT Status, COUNT(Id) cnt
FROM Case
GROUP BY Status

-- Escalated open cases
SELECT Id, CaseNumber, Subject, Priority, IsEscalated, Account.Name, OwnerId
FROM Case
WHERE IsEscalated = true AND IsClosed = false

-- Cases with email messages
SELECT Id, CaseNumber, Subject,
  (SELECT Id, Subject, FromAddress, ToAddress, MessageDate FROM EmailMessages ORDER BY MessageDate DESC)
FROM Case
WHERE Id = '500xx000001ABCDEF'
```

---

## API Examples

### Create a Case

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Case/ \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Subject": "Unable to login to portal",
    "Description": "Customer reports receiving a 403 error when attempting to log in.",
    "Status": "New",
    "Priority": "High",
    "Origin": "Phone",
    "AccountId": "001xx000003ABCDEF",
    "ContactId": "003xx000004GHIJKL"
  }'
```

### Read a Case

```bash
curl https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Case/500xx000001ABCDEF \
  -H "Authorization: Bearer {token}"
```

### Update a Case

```bash
curl -X PATCH https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Case/500xx000001ABCDEF \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Status": "Working",
    "Priority": "Critical"
  }'
```

---

## Common Picklist Values

### Status
`New`, `Working`, `Escalated`, `Closed`

### Priority
`High`, `Medium`, `Low`

### Origin
`Phone`, `Email`, `Web`

### Type
`Mechanical`, `Electrical`, `Electronic`, `Structural`, `Other`

### Reason
`Installation`, `Equipment Complexity`, `Performance`, `Breakdown`, `Equipment Design`, `Feedback`, `Other`

---

## Tips and Gotchas

- **No required fields by default:** While no fields are strictly required at the object level, most orgs add requirements via validation rules or page layouts.
- **IsClosed is read-only:** Determined by the Status picklist value mapping. Configure which statuses are "closed" in Setup > Support Settings > Case Status.
- **CaseNumber is auto-generated:** Cannot be set or modified. Format configurable in Auto Number settings.
- **Case hierarchy:** Use ParentId for parent-child case relationships. Useful for tracking sub-tasks or related issues.
- **Email-to-Case:** Automatically creates cases from inbound emails. Populates SuppliedEmail, SuppliedName fields.
- **Web-to-Case:** Creates cases from web forms. Limited to 5,000 cases per day.
- **Case assignment rules:** Route cases to users or queues based on criteria. Use `AssignmentRuleHeader` in API calls.
- **Escalation rules:** Auto-escalate cases based on criteria and time thresholds. Sets IsEscalated = true.
- **Entitlements and SLAs:** Use Entitlements and Milestones to track SLA compliance on cases.
- **Case comments vs. Chatter:** CaseComments is the legacy system. Chatter (FeedItem) is the modern approach for case collaboration.
- **Knowledge articles:** Link Cases to Knowledge articles via CaseArticle for solution tracking.
- **Close a case via API:** Set Status to a closed status value (e.g., "Closed"). IsClosed and ClosedDate are auto-populated.

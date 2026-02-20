# Contact -- Quick Reference Card

| Property | Value |
|----------|-------|
| **Object Name** | Contact |
| **API Name** | Contact |
| **Key Prefix** | 003 |
| **Label** | Contact |
| **Plural Label** | Contacts |

---

## Required Fields

- **LastName** (Text, 80 chars) -- contact's last name

---

## Key Fields

| Field | API Name | Type | Description |
|-------|----------|------|-------------|
| Contact ID | Id | id | Unique 18-char identifier |
| First Name | FirstName | string | First name (optional) |
| Last Name | LastName | string | Last name (required) |
| Full Name | Name | string | Computed: FirstName + LastName (read-only) |
| Email | Email | email | Primary email address |
| Phone | Phone | phone | Primary phone |
| Mobile Phone | MobilePhone | phone | Mobile phone number |
| Title | Title | string | Job title |
| Department | Department | string | Department name |
| Account | AccountId | reference | Lookup to Account |
| Mailing Address | MailingStreet, MailingCity, MailingState, MailingPostalCode, MailingCountry | address | Mailing address (compound) |
| Other Address | OtherStreet, OtherCity, OtherState, OtherPostalCode, OtherCountry | address | Other address (compound) |
| Birthdate | Birthdate | date | Date of birth |
| Lead Source | LeadSource | picklist | How the contact was acquired |
| Owner | OwnerId | reference | Assigned user |
| Reports To | ReportsToId | reference | Self-referential for org chart |
| Description | Description | textarea | Free-text description |

---

## Key Relationships

### Parent Relationships (Contact looks up to)
- **Account** (AccountId) -- the associated company
- **Reports To** (ReportsToId) -- self-referential for reporting hierarchy

### Child Relationships (Objects that look up to Contact)
| Child Object | Relationship Name | Foreign Key |
|-------------|-------------------|-------------|
| Case | Cases | ContactId |
| CampaignMember | CampaignMembers | ContactId |
| OpportunityContactRole | OpportunityContactRoles | ContactId |
| Task | Tasks | WhoId |
| Event | Events | WhoId |
| EmailMessage | EmailMessages | RelatedToId |
| Note | Notes | ParentId |
| Attachment | Attachments | ParentId |

---

## Common SOQL Queries

```sql
-- Contacts with account info
SELECT Id, FirstName, LastName, Email, Phone, Account.Name, Account.Industry
FROM Contact
WHERE AccountId != null
ORDER BY LastName ASC

-- Contacts by account
SELECT Id, Name, Email, Title, Phone
FROM Contact
WHERE AccountId = '001xx000003ABCDEF'

-- Contacts without email
SELECT Id, Name, Account.Name
FROM Contact
WHERE Email = null AND AccountId != null

-- Recently created contacts
SELECT Id, Name, Email, CreatedDate, LeadSource
FROM Contact
WHERE CreatedDate = LAST_N_DAYS:7
ORDER BY CreatedDate DESC

-- Contact with their cases
SELECT Id, Name, Email,
  (SELECT Id, CaseNumber, Subject, Status FROM Cases WHERE IsClosed = false)
FROM Contact
WHERE Id IN (SELECT ContactId FROM Case WHERE IsClosed = false)
```

---

## API Examples

### Create a Contact

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Contact/ \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "FirstName": "John",
    "LastName": "Doe",
    "Email": "john.doe@example.com",
    "Phone": "415-555-0101",
    "Title": "VP of Sales",
    "AccountId": "001xx000003ABCDEF"
  }'
```

### Read a Contact

```bash
curl https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Contact/003xx000004GHIJKL \
  -H "Authorization: Bearer {token}"
```

### Update a Contact

```bash
curl -X PATCH https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Contact/003xx000004GHIJKL \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Title": "SVP of Sales",
    "Phone": "415-555-9999"
  }'
```

---

## Common Picklist Values

### Lead Source
`Web`, `Phone Inquiry`, `Partner Referral`, `Purchased List`, `Other`

### Salutation
`Mr.`, `Ms.`, `Mrs.`, `Dr.`, `Prof.`

---

## Tips and Gotchas

- **Only LastName is required.** FirstName, Account, and Email are all optional but strongly recommended.
- **Person Accounts:** If enabled, some contacts become Person Accounts. Check `IsPersonAccount` on the related Account.
- **Contact Roles on Opportunities:** Use OpportunityContactRole to associate Contacts with Opportunities. Contacts themselves do not have a direct lookup to Opportunity.
- **Self-referential Reports To:** The ReportsToId field creates an organizational hierarchy among Contacts. Not commonly used in all orgs.
- **Sharing:** Contact sharing is controlled by the parent Account's sharing settings (when using Controlled by Parent OWD).
- **Duplicate Management:** Salesforce has built-in duplicate rules for Contacts based on Email, Name, and other fields.
- **Activities (Tasks/Events):** Contacts use the `WhoId` field for activity relationships (not `WhatId`).
- **Email Opt Out:** The `HasOptedOutOfEmail` field controls whether the contact receives mass emails. Always respect this field.
- **Do Not Call:** The `DoNotCall` field indicates the contact should not be called. Honor this in calling campaigns.

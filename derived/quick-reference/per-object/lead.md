# Lead -- Quick Reference Card

| Property | Value |
|----------|-------|
| **Object Name** | Lead |
| **API Name** | Lead |
| **Key Prefix** | 00Q |
| **Label** | Lead |
| **Plural Label** | Leads |

---

## Required Fields

- **LastName** (Text, 80 chars) -- lead's last name
- **Company** (Text, 255 chars) -- lead's company name

---

## Key Fields

| Field | API Name | Type | Description |
|-------|----------|------|-------------|
| Lead ID | Id | id | Unique 18-char identifier |
| First Name | FirstName | string | First name |
| Last Name | LastName | string | Last name (required) |
| Full Name | Name | string | Computed: FirstName + LastName (read-only) |
| Company | Company | string | Company name (required) |
| Title | Title | string | Job title |
| Email | Email | email | Email address |
| Phone | Phone | phone | Phone number |
| Mobile Phone | MobilePhone | phone | Mobile number |
| Website | Website | url | Company website |
| Status | Status | picklist | Lead status |
| Lead Source | LeadSource | picklist | How the lead was acquired |
| Rating | Rating | picklist | Lead quality rating |
| Industry | Industry | picklist | Company industry |
| Annual Revenue | AnnualRevenue | currency | Estimated company revenue |
| Number of Employees | NumberOfEmployees | int | Company employee count |
| Address | Street, City, State, PostalCode, Country | address | Mailing address (compound) |
| Description | Description | textarea | Free-text description |
| Owner | OwnerId | reference | Assigned user or queue |
| Is Converted | IsConverted | boolean | Whether the lead has been converted (read-only) |
| Converted Account | ConvertedAccountId | reference | Account created on conversion (read-only) |
| Converted Contact | ConvertedContactId | reference | Contact created on conversion (read-only) |
| Converted Opportunity | ConvertedOpportunityId | reference | Opportunity created on conversion (read-only) |
| Converted Date | ConvertedDate | date | Date of conversion (read-only) |
| Is Unread By Owner | IsUnreadByOwner | boolean | Whether the owner has viewed the lead |

---

## Key Relationships

### Parent Relationships
- None (Lead is a top-level object)

### Child Relationships
| Child Object | Relationship Name | Foreign Key |
|-------------|-------------------|-------------|
| CampaignMember | CampaignMembers | LeadId |
| Task | Tasks | WhoId |
| Event | Events | WhoId |
| LeadHistory | Histories | LeadId |
| Note | Notes | ParentId |
| Attachment | Attachments | ParentId |

### Conversion Relationships (read-only, post-conversion)
- ConvertedAccountId -> Account
- ConvertedContactId -> Contact
- ConvertedOpportunityId -> Opportunity

---

## Common SOQL Queries

```sql
-- Open (unconverted) leads by status
SELECT Id, Name, Company, Status, Email, LeadSource, CreatedDate
FROM Lead
WHERE IsConverted = false
ORDER BY CreatedDate DESC

-- Leads by source
SELECT LeadSource, COUNT(Id) cnt
FROM Lead
WHERE IsConverted = false
GROUP BY LeadSource
ORDER BY COUNT(Id) DESC

-- Hot leads
SELECT Id, Name, Company, Email, Phone, Rating
FROM Lead
WHERE Rating = 'Hot' AND IsConverted = false

-- Leads created in last 7 days
SELECT Id, Name, Company, Email, Status, CreatedDate, OwnerId
FROM Lead
WHERE CreatedDate = LAST_N_DAYS:7

-- Converted leads with conversion details
SELECT Id, Name, ConvertedAccountId, ConvertedContactId,
  ConvertedOpportunityId, ConvertedDate
FROM Lead
WHERE IsConverted = true AND ConvertedDate = THIS_YEAR
```

---

## API Examples

### Create a Lead

```bash
curl -X POST https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Lead/ \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "FirstName": "Sarah",
    "LastName": "Connor",
    "Company": "Cyberdyne Systems",
    "Email": "sarah@cyberdyne.com",
    "Phone": "310-555-0100",
    "Status": "New",
    "LeadSource": "Web",
    "Industry": "Technology"
  }'
```

### Read a Lead

```bash
curl https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Lead/00Qxx000001ABCDEF \
  -H "Authorization: Bearer {token}"
```

### Update a Lead

```bash
curl -X PATCH https://yourInstance.salesforce.com/services/data/v59.0/sobjects/Lead/00Qxx000001ABCDEF \
  -H "Authorization: Bearer {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "Status": "Working - Contacted",
    "Rating": "Hot"
  }'
```

### Convert a Lead (Apex / SOAP API)

Lead conversion is NOT available via REST API. Use SOAP API or Apex:

```java
// Apex example
Database.LeadConvert lc = new Database.LeadConvert();
lc.setLeadId('00Qxx000001ABCDEF');
lc.setConvertedStatus('Closed - Converted');
Database.LeadConvertResult result = Database.convertLead(lc);
```

---

## Common Picklist Values

### Status
`New`, `Working - Contacted`, `Nurturing`, `Qualified`, `Unqualified`

### Rating
`Hot`, `Warm`, `Cold`

### Lead Source
`Web`, `Phone Inquiry`, `Partner Referral`, `Purchased List`, `Other`

### Industry
`Agriculture`, `Banking`, `Consulting`, `Education`, `Finance`, `Healthcare`, `Manufacturing`, `Technology`, `Other`

---

## Tips and Gotchas

- **Lead conversion is not REST API:** You cannot convert leads via the standard REST API. Use SOAP API `convertLead()`, Apex `Database.convertLead()`, or the UI.
- **IsConverted is read-only:** You cannot set this field directly; it is set by the conversion process.
- **Converted leads are still queryable:** Filter with `WHERE IsConverted = false` to exclude converted leads from active lists.
- **No Account lookup:** Leads do not have an AccountId. The Company field is a free-text field, not a relationship.
- **Duplicate management:** Salesforce has built-in duplicate rules for Leads. Consider matching on Email + Company.
- **Web-to-Lead:** Salesforce can auto-create leads from web forms. Configure in Setup > Web-to-Lead.
- **Lead assignment rules:** Leads can be auto-assigned to users or queues based on criteria. Set `assignmentRuleHeader` in API calls.
- **Campaign association:** Leads can be associated with Campaigns via CampaignMember. Track which campaigns generated which leads.
- **Merge leads:** You can merge up to 3 duplicate leads in the UI. The master record keeps the ID.
- **Data quality:** Since Company is a free-text field (not a lookup), you may get variations like "Acme", "ACME", "Acme Inc." -- clean data regularly.

# Salesforce to HubSpot Integration Mapping

> This document describes common field mapping patterns between Salesforce CRM and HubSpot CRM. HubSpot uses a different object model and terminology, with a flatter data structure and property-based field system.

---

## 1. Account to HubSpot Company

Salesforce Account maps to a HubSpot Company object.

### Core Fields

| Salesforce Field | HubSpot Property | HubSpot Internal Name | Notes |
|---|---|---|---|
| Account.Name | Company name | name | Required in HubSpot |
| Account.Website | Company domain name | domain | HubSpot uses domain as a key deduplication field |
| Account.Phone | Phone number | phone | |
| Account.Industry | Industry | industry | HubSpot has its own industry list; close but not identical |
| Account.AnnualRevenue | Annual revenue | annualrevenue | Numeric value |
| Account.NumberOfEmployees | Number of employees | numberofemployees | Numeric value |
| Account.Description | Description | description | Free text |
| Account.Type | Type | type | Requires value mapping |
| Account.BillingStreet | Street address | address | Single line address |
| Account.BillingCity | City | city | |
| Account.BillingState | State/Region | state | |
| Account.BillingPostalCode | Postal code | zip | |
| Account.BillingCountry | Country/Region | country | |
| Account.OwnerId | Company owner | hubspot_owner_id | Map SF User ID to HubSpot owner ID |
| Account.CreatedDate | Create date | createdate | Read-only in HubSpot |
| Account.LastModifiedDate | Last modified date | hs_lastmodifieddate | Read-only in HubSpot |
| Account.Id | Salesforce Account ID | (Custom property) | Store for cross-reference |

### Industry Value Mapping

| Salesforce Industry | HubSpot Industry |
|---|---|
| Agriculture | AGRICULTURE |
| Banking | BANKING |
| Biotechnology | BIOTECHNOLOGY |
| Communications | MEDIA_AND_COMMUNICATION |
| Construction | CONSTRUCTION |
| Consulting | MANAGEMENT_CONSULTING |
| Education | HIGHER_EDUCATION / PRIMARY_SECONDARY_EDUCATION |
| Electronics | CONSUMER_ELECTRONICS |
| Energy | OIL_AND_ENERGY |
| Finance | FINANCIAL_SERVICES |
| Government | GOVERNMENT_ADMINISTRATION |
| Healthcare | HOSPITAL_HEALTH_CARE |
| Insurance | INSURANCE |
| Manufacturing | INDUSTRIAL_AUTOMATION |
| Media | ONLINE_MEDIA |
| Retail | RETAIL |
| Technology | INFORMATION_TECHNOLOGY_AND_SERVICES |
| Telecommunications | TELECOMMUNICATIONS |
| Transportation | TRANSPORTATION_TRUCKING_RAILROAD |
| Utilities | UTILITIES |

---

## 2. Contact to HubSpot Contact

Salesforce Contact maps to a HubSpot Contact object. HubSpot uses email as the primary deduplication key for Contacts.

| Salesforce Field | HubSpot Property | HubSpot Internal Name | Notes |
|---|---|---|---|
| Contact.Email | Email | email | Primary identifier in HubSpot; used for dedup |
| Contact.FirstName | First name | firstname | |
| Contact.LastName | Last name | lastname | |
| Contact.Salutation | Salutation | salutation | |
| Contact.Title | Job title | jobtitle | |
| Contact.Phone | Phone number | phone | |
| Contact.MobilePhone | Mobile phone number | mobilephone | |
| Contact.Fax | Fax number | fax | |
| Contact.MailingStreet | Street address | address | |
| Contact.MailingCity | City | city | |
| Contact.MailingState | State/Region | state | |
| Contact.MailingPostalCode | Postal code | zip | |
| Contact.MailingCountry | Country/Region | country | |
| Contact.Department | Department | (Custom property) | No standard HubSpot equivalent |
| Contact.LeadSource | Original source | hs_analytics_source | HubSpot tracks source differently (see below) |
| Contact.OwnerId | Contact owner | hubspot_owner_id | Map SF User to HubSpot owner |
| Contact.DoNotCall | (Custom property) | (Custom property) | No standard HubSpot equivalent; use custom |
| Contact.HasOptedOutOfEmail | Opted out of email | hs_email_optout | HubSpot subscription management |
| Contact.AccountId | Associated company | associatedcompanyid | Create association, not a field set |
| Contact.Id | Salesforce Contact ID | (Custom property) | Store for cross-reference |

### Account-Contact Association

In HubSpot, Contacts are associated with Companies through the Associations API, not via a direct lookup field:

```
POST /crm/v3/associations/contact/company/batch/create
{
  "inputs": [
    {
      "from": { "id": "<hubspot_contact_id>" },
      "to": { "id": "<hubspot_company_id>" },
      "type": "contact_to_company"
    }
  ]
}
```

---

## 3. Opportunity to HubSpot Deal

Salesforce Opportunity maps to a HubSpot Deal object.

| Salesforce Field | HubSpot Property | HubSpot Internal Name | Notes |
|---|---|---|---|
| Opportunity.Name | Deal name | dealname | |
| Opportunity.Amount | Amount | amount | Numeric currency value |
| Opportunity.CloseDate | Close date | closedate | Unix timestamp (milliseconds) in HubSpot |
| Opportunity.StageName | Deal stage | dealstage | HubSpot uses stage IDs (GUIDs), not names |
| Opportunity.Probability | (Custom property) | (Custom property) | HubSpot derives probability from pipeline stage |
| Opportunity.Type | Deal type | dealtype | Requires value mapping |
| Opportunity.Description | Deal description | description | |
| Opportunity.NextStep | (Custom property) | (Custom property) | No standard equivalent |
| Opportunity.LeadSource | (Custom property) | (Custom property) | No standard equivalent on Deal |
| Opportunity.ForecastCategoryName | Forecast category | hs_forecast_category | Available in Sales Hub Enterprise |
| Opportunity.OwnerId | Deal owner | hubspot_owner_id | Map SF User to HubSpot owner |
| Opportunity.AccountId | Associated company | (Association) | Use Associations API |
| Opportunity.ContactId | Associated contact | (Association) | Use Associations API |
| Opportunity.IsClosed | Is closed | hs_is_closed | Read-only; derived from stage |
| Opportunity.IsWon | Is won | hs_is_closed_won | Read-only; derived from stage |
| Opportunity.Id | Salesforce Opportunity ID | (Custom property) | Store for cross-reference |

### Stage Mapping

HubSpot uses pipeline-specific stage IDs (GUIDs). You must retrieve the stage IDs from the HubSpot pipeline API and create a mapping table.

| Salesforce Stage | HubSpot Default Stage | HubSpot Stage ID (Example) |
|---|---|---|
| Prospecting | Appointment Scheduled | (GUID from pipeline API) |
| Qualification | Qualified to Buy | (GUID from pipeline API) |
| Needs Analysis | Presentation Scheduled | (GUID from pipeline API) |
| Proposal/Price Quote | Decision Maker Bought-In | (GUID from pipeline API) |
| Negotiation/Review | Contract Sent | (GUID from pipeline API) |
| Closed Won | Closed Won | (GUID from pipeline API) |
| Closed Lost | Closed Lost | (GUID from pipeline API) |

### Date Format Conversion

HubSpot stores dates as Unix timestamps in milliseconds:

```
Salesforce CloseDate: "2026-03-15"
HubSpot closedate:   1742169600000  (milliseconds since epoch, midnight UTC)

Conversion: parse date string, convert to epoch milliseconds
```

---

## 4. Lead to HubSpot Contact (with Lifecycle Stage = Lead)

HubSpot does not have a separate Lead object. Salesforce Leads map to HubSpot Contacts with `lifecyclestage = lead`.

| Salesforce Field | HubSpot Property | HubSpot Internal Name | Notes |
|---|---|---|---|
| Lead.Email | Email | email | Primary identifier; required for HubSpot Contact |
| Lead.FirstName | First name | firstname | |
| Lead.LastName | Last name | lastname | |
| Lead.Salutation | Salutation | salutation | |
| Lead.Title | Job title | jobtitle | |
| Lead.Company | Company name | company | Text field on Contact (also create Company association) |
| Lead.Phone | Phone number | phone | |
| Lead.MobilePhone | Mobile phone number | mobilephone | |
| Lead.Email | Email | email | |
| Lead.Website | Website URL | website | |
| Lead.Street | Street address | address | |
| Lead.City | City | city | |
| Lead.State | State/Region | state | |
| Lead.PostalCode | Postal code | zip | |
| Lead.Country | Country/Region | country | |
| Lead.Industry | Industry | industry | On the associated Company, not Contact |
| Lead.LeadSource | Original source | hs_analytics_source | Map to HubSpot source types |
| Lead.Status | Lead status | hs_lead_status | HubSpot has its own lead status values |
| Lead.Rating | (Custom property) | (Custom property) | No standard equivalent |
| Lead.Description | (Custom property) | (Custom property) | No standard equivalent on Contact |
| Lead.OwnerId | Contact owner | hubspot_owner_id | Map SF User to HubSpot owner |
| (Derived) | Lifecycle stage | lifecyclestage | Set to "lead" |
| Lead.Id | Salesforce Lead ID | (Custom property) | Store for cross-reference |

### Lifecycle Stage Mapping

| Salesforce Lead Status | HubSpot Lifecycle Stage | HubSpot Lead Status |
|---|---|---|
| Open - Not Contacted | lead | NEW |
| Working - Contacted | lead | IN_PROGRESS |
| Closed - Converted | customer (after conversion) | CONNECTED |
| Closed - Not Converted | lead | UNQUALIFIED |

### Lead Conversion Handling

When a Salesforce Lead is converted:
1. Update the HubSpot Contact's `lifecyclestage` from `lead` to `opportunity` or `customer`
2. Create a Company association (from Account mapping)
3. Create a Deal association (from Opportunity mapping, if applicable)
4. Do not downgrade lifecycle stages in HubSpot (lifecycle stage is progressive)

---

## 5. Campaign to HubSpot Campaign

Salesforce Campaign maps loosely to HubSpot Campaigns, though the models differ significantly. HubSpot Campaigns are primarily marketing attribution tools tied to specific marketing assets.

| Salesforce Field | HubSpot Campaign Property | Notes |
|---|---|---|
| Campaign.Name | name | Campaign name |
| Campaign.StartDate | (No equivalent) | HubSpot campaigns do not have date ranges |
| Campaign.EndDate | (No equivalent) | HubSpot campaigns do not have date ranges |
| Campaign.Status | (No equivalent) | HubSpot campaigns are always active once created |
| Campaign.Type | (No equivalent) | No campaign type in HubSpot |
| Campaign.Description | (No equivalent) | No description field |
| Campaign.BudgetedCost | (Custom property) | No standard equivalent |
| Campaign.ActualCost | (Custom property) | No standard equivalent |
| Campaign.NumberOfLeads | (Analytics) | HubSpot calculates this from associated contacts |
| Campaign.NumberOfResponses | (Analytics) | HubSpot calculates this from engagement metrics |

### Key Differences

- **Salesforce Campaigns** are multi-purpose records that can track members, status, and ROI across various marketing and sales activities.
- **HubSpot Campaigns** are attribution groupings that tie together marketing assets (emails, landing pages, blog posts, social posts, ads, workflows) for unified reporting.
- There is no 1:1 mapping. Consider using HubSpot's custom objects or a custom property on Contacts/Deals to track Salesforce campaign membership.

---

## 6. Case to HubSpot Ticket

Salesforce Case maps to a HubSpot Ticket object (available with Service Hub).

| Salesforce Field | HubSpot Property | HubSpot Internal Name | Notes |
|---|---|---|---|
| Case.Subject | Ticket name | subject | |
| Case.Description | Ticket description | content | |
| Case.Status | Ticket status | hs_pipeline_stage | HubSpot uses pipeline stage IDs |
| Case.Priority | Priority | hs_ticket_priority | Map: "High" -> "HIGH", "Medium" -> "MEDIUM", "Low" -> "LOW" |
| Case.Origin | Source | source_type | Requires mapping |
| Case.Type | Ticket category | hs_ticket_category | Requires mapping |
| Case.OwnerId | Ticket owner | hubspot_owner_id | Map SF User to HubSpot owner |
| Case.AccountId | Associated company | (Association) | Use Associations API |
| Case.ContactId | Associated contact | (Association) | Use Associations API |
| Case.CaseNumber | Ticket ID | (Custom property) | HubSpot auto-generates its own ID |
| Case.CreatedDate | Create date | createdate | Read-only in HubSpot |
| Case.ClosedDate | Close date | closed_date | |
| Case.Id | Salesforce Case ID | (Custom property) | Store for cross-reference |

### Ticket Pipeline Status Mapping

| Salesforce Case Status | HubSpot Default Pipeline Stage | Stage ID |
|---|---|---|
| New | New | 1 |
| Working | Waiting on contact | 2 |
| Escalated | Waiting on us | 3 |
| Closed | Closed | 4 |

---

## 7. Key Field Mapping Tables

### Owner Mapping

Salesforce User IDs must be mapped to HubSpot Owner IDs. Maintain a mapping table:

| Salesforce User ID | Salesforce User Email | HubSpot Owner ID | HubSpot Owner Email |
|---|---|---|---|
| 005xx000001abc | john@example.com | 12345678 | john@example.com |
| 005xx000001def | jane@example.com | 23456789 | jane@example.com |

Best practice: Match by email address, as this is the common identifier between systems.

### Record Type Mapping

Salesforce uses Record Types to categorize records within the same object. HubSpot does not have record types. Options:

- Map Record Type to a custom HubSpot property
- Use different HubSpot pipelines for different record types (Deals, Tickets)
- Use HubSpot custom objects for significantly different record types

### Currency Handling

| Salesforce | HubSpot | Notes |
|---|---|---|
| Multi-currency org | Multi-currency (Enterprise) | Both support multi-currency |
| CurrencyIsoCode on record | deal_currency_code on Deal | HubSpot currency is Deal-level |
| Converted amounts | Exchange rates | HubSpot manages its own exchange rates |

---

## 8. Lifecycle Stage Mapping

HubSpot's lifecycle stages represent the progression of a record through the sales/marketing funnel. This is a critical concept that has no direct Salesforce equivalent.

### Standard HubSpot Lifecycle Stages

| HubSpot Lifecycle Stage | Salesforce Equivalent | Notes |
|---|---|---|
| subscriber | Lead (Status: Open - Not Contacted) | Newsletter subscribers, minimal info |
| lead | Lead (Status: Open - Not Contacted) | Identified leads with contact info |
| marketingqualifiedlead | Lead (Status: Working - Contacted) | MQL based on engagement scoring |
| salesqualifiedlead | Lead (Status: Working - Contacted) | SQL accepted by sales team |
| opportunity | Opportunity (any open stage) | Active deal in pipeline |
| customer | Account (Type: Customer) | Closed-won customer |
| evangelist | Account (Type: Customer, custom flag) | Customer advocate |
| other | (Varies) | Catch-all stage |

### Lifecycle Stage Rules

- HubSpot lifecycle stages are **progressive by default**: you can move a record forward but not backward without explicit override.
- When syncing from Salesforce, only update lifecycle stage if the new stage is further in the progression.
- Lead conversion in Salesforce should advance the HubSpot Contact from `lead`/`salesqualifiedlead` to `opportunity` or `customer`.

---

## 9. Bi-Directional Sync Considerations

### Conflict Resolution

| Scenario | Recommended Resolution |
|---|---|
| Same field updated in both systems | Most recent timestamp wins (last-write-wins) |
| New record in Salesforce | Create in HubSpot |
| New record in HubSpot | Create in Salesforce |
| Record deleted in Salesforce | Mark as deleted in HubSpot (soft delete) or archive |
| Record deleted in HubSpot | Do not delete in Salesforce; flag for review |
| Lifecycle stage regression | Ignore; HubSpot lifecycle only moves forward |

### Sync Direction by Field

| Field Category | Recommended Sync Direction | Rationale |
|---|---|---|
| Contact demographics (name, email, phone) | Bi-directional | Either system may have the latest update |
| Company firmographics (revenue, employees) | HubSpot -> Salesforce | HubSpot enrichment tools may provide better data |
| Deal/Opportunity stage and amount | Salesforce -> HubSpot | Sales team primarily works in Salesforce |
| Marketing engagement (email opens, page views) | HubSpot -> Salesforce | Marketing data originates in HubSpot |
| Lead source / original source | HubSpot -> Salesforce | First-touch attribution originates in HubSpot |
| Owner assignment | Salesforce -> HubSpot | Sales management typically done in Salesforce |
| Case/Ticket status | Bi-directional | Support may use either system |

### Preventing Sync Loops

- Use a "last synced" timestamp field in both systems.
- Only sync records where `LastModifiedDate > LastSyncedDate`.
- Implement a "synced by integration" flag to identify changes made by the integration user.
- Exclude integration user updates from triggering outbound sync.

---

## 10. Native HubSpot-Salesforce Connector vs Custom Integration

### Native Connector (HubSpot-Built)

| Feature | Details |
|---|---|
| Availability | Included with HubSpot Professional and Enterprise |
| Supported objects | Contacts, Companies, Deals, Tickets, Activities, Products |
| Sync direction | Bi-directional with configurable field-level rules |
| Conflict resolution | Configurable (HubSpot always wins, Salesforce always wins, most recent) |
| Custom field mapping | Supported for standard and custom fields |
| Real-time sync | Near real-time (typically 2-10 minutes) |
| Historical sync | Yes, on initial setup |
| Limitations | Limited to supported objects, no custom object sync (without Operations Hub), fixed sync logic |

### Custom Integration (API-Based)

| Feature | Details |
|---|---|
| Flexibility | Full control over mapping, transformation, and business logic |
| Supported objects | Any object in either system, including custom objects |
| Sync direction | Fully configurable |
| Custom logic | Complex transformations, conditional sync, multi-step processes |
| Real-time sync | Achievable via webhooks/Platform Events |
| Implementation effort | Significantly higher than native connector |
| Maintenance | Requires ongoing maintenance for API changes |

### When to Use Native Connector

- Standard object sync (Contact, Company, Deal, Ticket)
- Simple field-to-field mapping without complex transformations
- Teams without dedicated integration developers
- Quick setup timeline

### When to Use Custom Integration

- Custom object sync required
- Complex transformation logic (e.g., multi-object rollups, conditional mappings)
- High-volume data sync with specific performance requirements
- Multi-org or multi-portal sync scenarios
- Need for custom error handling and retry logic
- Integration with additional systems beyond Salesforce and HubSpot

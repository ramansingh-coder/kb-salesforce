# Campaign Field Reference

Complete field reference for the Salesforce Campaign object (API Name: `Campaign`, Key Prefix: `701`).

---

## Core Fields

### Id
- **Label:** Campaign ID
- **Type:** id
- **Length:** 18
- **Required:** Yes (system-generated)
- **Createable:** No
- **Updateable:** No
- **Description:** Unique 18-character Salesforce identifier with key prefix `701`. System-generated on record creation.

### Name
- **Label:** Campaign Name
- **Type:** string
- **Length:** 80
- **Required:** Yes
- **Createable:** Yes
- **Updateable:** Yes
- **Description:** Primary name of the campaign. Maximum 80 characters. This is the only required field when creating a Campaign record.

### ParentId
- **Label:** Parent Campaign ID
- **Type:** reference (self-referential to Campaign)
- **Length:** 18
- **Required:** No
- **Createable:** Yes
- **Updateable:** Yes
- **Relationship Name:** Parent
- **Description:** ID of the parent campaign for building campaign hierarchies. Salesforce enforces a maximum hierarchy depth of 5 levels. Circular references are not permitted.

### Description
- **Label:** Description
- **Type:** textarea
- **Length:** 32,000
- **Required:** No
- **Createable:** Yes
- **Updateable:** Yes
- **Description:** Free-text description of the campaign objectives, audience, strategy, or any relevant details.

---

## Classification Fields

### Type
- **Label:** Type
- **Type:** picklist
- **Length:** 255
- **Required:** No
- **Createable:** Yes
- **Updateable:** Yes
- **Standard Picklist Values:**

| Value | Active | Default |
|---|---|---|
| Conference | Yes | No |
| Webinar | Yes | No |
| Trade Show | Yes | No |
| Public Relations | Yes | No |
| Partners | Yes | No |
| Referral Program | Yes | No |
| Advertisement | Yes | No |
| Banner Ads | Yes | No |
| Direct Mail | Yes | No |
| Email | Yes | No |
| Telemarketing | Yes | No |
| Other | Yes | No |

- **Description:** Classifies the campaign by marketing channel or tactic. Values are customizable by the Salesforce administrator. Organizations often add custom values to match their specific marketing activities.

### Status
- **Label:** Status
- **Type:** picklist
- **Length:** 255
- **Required:** No
- **Createable:** Yes
- **Updateable:** Yes
- **Standard Picklist Values:**

| Value | Active | Default |
|---|---|---|
| Planned | Yes | Yes |
| In Progress | Yes | No |
| Completed | Yes | No |
| Aborted | Yes | No |

- **Description:** Indicates the current lifecycle stage of the campaign. Defaults to "Planned" for new campaigns. Values are customizable by the administrator.

### IsActive
- **Label:** Active
- **Type:** boolean
- **Required:** No (defaults to false)
- **Createable:** Yes
- **Updateable:** Yes
- **Default Value:** false
- **Description:** Controls whether the campaign appears in campaign lookup dialogs and whether new members can be added via the standard UI. Inactive campaigns are hidden from standard lookup searches but remain accessible via direct URL, reports, and SOQL queries.

---

## Date Fields

### StartDate
- **Label:** Start Date
- **Type:** date
- **Required:** No
- **Createable:** Yes
- **Updateable:** Yes
- **Format:** YYYY-MM-DD
- **Description:** Date the campaign begins. When both StartDate and EndDate are set, StartDate should be on or before EndDate. Salesforce does not enforce this constraint at the platform level, but it is a recommended best practice.

### EndDate
- **Label:** End Date
- **Type:** date
- **Required:** No
- **Createable:** Yes
- **Updateable:** Yes
- **Format:** YYYY-MM-DD
- **Description:** Date the campaign ends. Should be on or after StartDate when both are specified.

---

## Financial Fields

### ExpectedRevenue
- **Label:** Expected Revenue in Campaign
- **Type:** currency
- **Precision:** 18
- **Scale:** 2
- **Required:** No
- **Createable:** Yes
- **Updateable:** Yes
- **Description:** Projected revenue the campaign is expected to generate. Manually entered by the user. Currency follows the organization's default or the record's currency in multi-currency orgs.

### BudgetedCost
- **Label:** Budgeted Cost in Campaign
- **Type:** currency
- **Precision:** 18
- **Scale:** 2
- **Required:** No
- **Createable:** Yes
- **Updateable:** Yes
- **Description:** Planned budget allocation for the campaign. Used alongside ActualCost for budget variance analysis.

### ActualCost
- **Label:** Actual Cost in Campaign
- **Type:** currency
- **Precision:** 18
- **Scale:** 2
- **Required:** No
- **Createable:** Yes
- **Updateable:** Yes
- **Description:** Actual expenditure on the campaign. Used in the standard ROI formula: `(AmountWonOpportunities - ActualCost) / ActualCost`.

### ExpectedResponse
- **Label:** Expected Response (%)
- **Type:** percent
- **Precision:** 8
- **Scale:** 2
- **Required:** No
- **Createable:** Yes
- **Updateable:** Yes
- **Description:** Anticipated response rate as a percentage. For example, 25.00 represents a 25% expected response rate.

### NumberSent
- **Label:** Num Sent in Campaign
- **Type:** double
- **Precision:** 18
- **Scale:** 0
- **Required:** No
- **Createable:** Yes
- **Updateable:** Yes
- **Description:** Number of individuals targeted by the campaign (e.g., number of emails sent, mailers distributed). This is a manually entered field, not auto-calculated.

---

## Aggregate Statistics Fields (Read-Only)

These fields are automatically calculated by Salesforce based on associated CampaignMember and Opportunity records. They cannot be set via the API.

### NumberOfLeads
- **Label:** Leads in Campaign
- **Type:** int
- **Default:** 0
- **Description:** Count of Lead records associated with this campaign through CampaignMember junction records.

### NumberOfConvertedLeads
- **Label:** Converted Leads in Campaign
- **Type:** int
- **Default:** 0
- **Description:** Count of Lead records associated with this campaign that have been converted to Contact records.

### NumberOfContacts
- **Label:** Contacts in Campaign
- **Type:** int
- **Default:** 0
- **Description:** Count of Contact records associated with this campaign through CampaignMember junction records.

### NumberOfResponses
- **Label:** Responses in Campaign
- **Type:** int
- **Default:** 0
- **Description:** Count of CampaignMember records with a member status marked as "Responded." The specific status values that count as "Responded" are configurable per campaign.

### NumberOfWonOpportunities
- **Label:** Won Opportunities in Campaign
- **Type:** int
- **Default:** 0
- **Description:** Count of Opportunity records associated with this campaign (via `Opportunity.CampaignId`) that have a "Closed Won" stage.

### NumberOfOpportunities
- **Label:** Opportunities in Campaign
- **Type:** int
- **Default:** 0
- **Description:** Total count of Opportunity records associated with this campaign via `Opportunity.CampaignId`.

### AmountAllOpportunities
- **Label:** Value Opportunities in Campaign
- **Type:** currency
- **Precision:** 18
- **Scale:** 2
- **Description:** Sum of the Amount field from all Opportunity records associated with this campaign.

### AmountWonOpportunities
- **Label:** Value Won Opportunities in Campaign
- **Type:** currency
- **Precision:** 18
- **Scale:** 2
- **Description:** Sum of the Amount field from all "Closed Won" Opportunity records associated with this campaign. Key input for the ROI calculation.

---

## Hierarchy Rollup Fields (Read-Only)

These fields aggregate values across the entire campaign hierarchy (this campaign plus all descendant campaigns). They are automatically maintained by Salesforce and cannot be set via the API.

### HierarchyNumberOfLeads
- **Label:** Leads in Campaign Hierarchy
- **Type:** int
- **Description:** Total leads across the campaign and all child campaigns in the hierarchy.

### HierarchyNumberOfConvertedLeads
- **Label:** Converted Leads in Campaign Hierarchy
- **Type:** int
- **Description:** Total converted leads across the campaign hierarchy.

### HierarchyNumberOfContacts
- **Label:** Contacts in Campaign Hierarchy
- **Type:** int
- **Description:** Total contacts across the campaign hierarchy.

### HierarchyNumberOfResponses
- **Label:** Responses in Campaign Hierarchy
- **Type:** int
- **Description:** Total responded members across the campaign hierarchy.

### HierarchyNumberOfWonOpportunities
- **Label:** Won Opportunities in Campaign Hierarchy
- **Type:** int
- **Description:** Total won opportunities across the campaign hierarchy.

### HierarchyNumberOfOpportunities
- **Label:** Opportunities in Campaign Hierarchy
- **Type:** int
- **Description:** Total opportunities across the campaign hierarchy.

### HierarchyAmountAllOpportunities
- **Label:** Value Opportunities in Campaign Hierarchy
- **Type:** currency
- **Description:** Total opportunity value across the campaign hierarchy.

### HierarchyAmountWonOpportunities
- **Label:** Value Won Opportunities in Campaign Hierarchy
- **Type:** currency
- **Description:** Total won opportunity value across the campaign hierarchy.

### HierarchyNumberSent
- **Label:** Num Sent in Campaign Hierarchy
- **Type:** double
- **Description:** Total number sent across the campaign hierarchy.

### HierarchyExpectedRevenue
- **Label:** Expected Revenue in Campaign Hierarchy
- **Type:** currency
- **Description:** Total expected revenue across the campaign hierarchy.

### HierarchyBudgetedCost
- **Label:** Budgeted Cost in Campaign Hierarchy
- **Type:** currency
- **Description:** Total budgeted cost across the campaign hierarchy.

### HierarchyActualCost
- **Label:** Actual Cost in Campaign Hierarchy
- **Type:** currency
- **Description:** Total actual cost across the campaign hierarchy.

---

## Ownership and Tracking Fields

### OwnerId
- **Label:** Owner ID
- **Type:** reference (User)
- **Length:** 18
- **Required:** Yes
- **Createable:** Yes
- **Updateable:** Yes
- **Relationship Name:** Owner
- **Description:** ID of the user who owns the campaign. Defaults to the creating user. Must reference a valid, active User record.

### CampaignMemberRecordTypeId
- **Label:** Record Type ID
- **Type:** reference (RecordType)
- **Length:** 18
- **Required:** No
- **Createable:** Yes
- **Updateable:** Yes
- **Relationship Name:** CampaignMemberRecordType
- **Description:** ID of the RecordType assigned to CampaignMember records created for this campaign. Controls which CampaignMember page layouts and picklist values are available for members of this campaign.

---

## System Fields (Read-Only)

### CreatedDate
- **Label:** Created Date
- **Type:** datetime
- **Format:** ISO 8601
- **Description:** Timestamp of record creation. System-generated.

### CreatedById
- **Label:** Created By ID
- **Type:** reference (User)
- **Description:** ID of the user who created the record. System-generated.

### LastModifiedDate
- **Label:** Last Modified Date
- **Type:** datetime
- **Format:** ISO 8601
- **Description:** Timestamp of the last user modification. System-generated.

### LastModifiedById
- **Label:** Last Modified By ID
- **Type:** reference (User)
- **Description:** ID of the user who last modified the record. System-generated.

### SystemModstamp
- **Label:** System Modstamp
- **Type:** datetime
- **Format:** ISO 8601
- **Description:** Timestamp of the last modification including automated processes. Used for replication and sync operations.

### LastActivityDate
- **Label:** Last Activity
- **Type:** date
- **Description:** Date of the most recent activity (Task or Event) associated with the campaign.

### LastViewedDate
- **Label:** Last Viewed Date
- **Type:** datetime
- **Description:** Timestamp of when the current user last viewed this record. Null if never viewed.

### LastReferencedDate
- **Label:** Last Referenced Date
- **Type:** datetime
- **Description:** Timestamp of when the current user last referenced this record (viewed directly or via a related record lookup).

### IsDeleted
- **Label:** Deleted
- **Type:** boolean
- **Default:** false
- **Description:** Indicates whether the record has been moved to the Recycle Bin. Available via `queryAll()`.

---

## CampaignMember Status Values

Campaign member statuses are **not fields on the Campaign object** but are configured per-campaign on the CampaignMember junction object. Each campaign has its own set of member status values.

### Default Member Statuses

| Status Value | Is Responded | Default |
|---|---|---|
| Sent | No | Yes |
| Responded | Yes | No |

### Key Behaviors
- Each campaign can have custom member status values (e.g., "Registered", "Attended", "No Show").
- Each status value has an `IsResponded` flag that determines whether it counts toward `NumberOfResponses`.
- Exactly one status must be marked as the default for new members.
- Member statuses are configured in Setup or via the CampaignMemberStatus API object.
- Status values are unique within a campaign but can differ between campaigns.

---

## Related Objects

| Object | Relationship | Description |
|---|---|---|
| Campaign (Parent) | `ParentId` lookup | Self-referential hierarchy up to 5 levels deep |
| CampaignMember | Child relationship | Junction object linking Leads and Contacts to Campaigns |
| Opportunity | `CampaignId` lookup from Opportunity | Primary campaign influence on an Opportunity |
| CampaignMemberStatus | Child relationship | Defines available member statuses per Campaign |
| User (Owner) | `OwnerId` lookup | Campaign owner |
| RecordType | `CampaignMemberRecordTypeId` lookup | Controls CampaignMember page layouts |
| Task / Event | Polymorphic `WhatId` | Activities associated with the Campaign |

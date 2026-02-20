# Salesforce to NetSuite Integration Mapping

> This document describes common field mapping patterns between Salesforce CRM objects and NetSuite ERP records. NetSuite uses different terminology, data structures, and record types, so integration requires careful mapping and transformation.

---

## 1. Account to NetSuite Customer / Company

Salesforce Account maps to a NetSuite Customer record. In NetSuite, the Customer record type can represent prospects, customers, and former customers based on the `stage` field.

### Core Fields

| Salesforce Field | NetSuite Field | NetSuite Internal ID | Notes |
|---|---|---|---|
| Account.Name | companyName | companyname | Max 83 characters in NetSuite |
| Account.AccountNumber | entityId | entityid | NetSuite auto-generates if not provided |
| Account.Phone | phone | phone | Primary phone |
| Account.Fax | fax | fax | Fax number |
| Account.Website | url | url | Company website |
| Account.Industry | category | category | NetSuite uses different industry list; requires mapping |
| Account.AnnualRevenue | (Custom field) | custentity_annual_revenue | No standard NetSuite equivalent |
| Account.NumberOfEmployees | (Custom field) | custentity_num_employees | No standard NetSuite equivalent |
| Account.Description | comments | comments | General notes field |
| Account.Type | stage | stage | Map: "Customer" -> "CUSTOMER", "Prospect" -> "PROSPECT" |
| Account.OwnerId | salesRep | salesrep | Lookup to NetSuite Employee record |
| Account.CurrencyIsoCode | currency | currency | NetSuite currency internal ID (not ISO code) |
| Account.Id | externalId | externalid | Store SF ID as NetSuite external ID for sync |

### Address Mapping

NetSuite uses an address sublist (addressbook) rather than flat address fields. Each Account can have multiple addresses with roles.

| Salesforce Field | NetSuite Address Field | NetSuite Sublist | Notes |
|---|---|---|---|
| Account.BillingStreet | addr1 (+ addr2) | addressbook[0] | Split on newline for addr1/addr2 |
| Account.BillingCity | city | addressbook[0] | |
| Account.BillingState | state | addressbook[0] | Full name or abbreviation accepted |
| Account.BillingPostalCode | zip | addressbook[0] | |
| Account.BillingCountry | country | addressbook[0] | NetSuite uses `_countryCode` enum values (e.g., `_unitedStates`) |
| Account.ShippingStreet | addr1 (+ addr2) | addressbook[1] | Separate address entry with defaultShipping=true |
| Account.ShippingCity | city | addressbook[1] | |
| Account.ShippingState | state | addressbook[1] | |
| Account.ShippingPostalCode | zip | addressbook[1] | |
| Account.ShippingCountry | country | addressbook[1] | Same enum conversion as billing |

Set `defaultBilling = true` on the billing address entry and `defaultShipping = true` on the shipping address entry.

---

## 2. Contact to NetSuite Contact

Salesforce Contact maps to a NetSuite Contact record, which is linked to a Customer record via the `company` field.

| Salesforce Field | NetSuite Field | NetSuite Internal ID | Notes |
|---|---|---|---|
| Contact.FirstName | firstName | firstname | Max 32 characters |
| Contact.LastName | lastName | lastname | Max 32 characters |
| Contact.Salutation | salutation | salutation | NetSuite uses different salutation list |
| Contact.Title | title | title | Job title |
| Contact.Email | email | email | Primary email |
| Contact.Phone | phone | phone | Primary phone |
| Contact.MobilePhone | mobilePhone | mobilephone | Mobile number |
| Contact.Fax | fax | fax | Fax number |
| Contact.AccountId | company | company | Lookup to NetSuite Customer record |
| Contact.MailingStreet | addr1 | defaultAddress | NetSuite uses address subrecord |
| Contact.MailingCity | city | defaultAddress | |
| Contact.MailingState | state | defaultAddress | |
| Contact.MailingPostalCode | zip | defaultAddress | |
| Contact.MailingCountry | country | defaultAddress | Enum conversion required |
| Contact.Department | (Custom field) | custentity_department | No standard equivalent; use custom field |
| Contact.Id | externalId | externalid | SF ID as external ID for sync |

---

## 3. Opportunity to NetSuite Opportunity / Estimate

Salesforce Opportunity maps to a NetSuite Opportunity record (for pipeline) or an Estimate/Quote record (for formal proposals).

### Opportunity Mapping

| Salesforce Field | NetSuite Field | NetSuite Internal ID | Notes |
|---|---|---|---|
| Opportunity.Name | title | title | Opportunity title |
| Opportunity.AccountId | entity | entity | Lookup to NetSuite Customer record |
| Opportunity.Amount | projectedTotal | projectedtotal | Read-only in NetSuite (calculated from items) |
| Opportunity.CloseDate | expectedCloseDate | expectedclosedate | Date format: YYYY-MM-DD |
| Opportunity.StageName | entityStatus | entitystatus | NetSuite uses numeric status IDs; requires mapping table |
| Opportunity.Probability | probability | probability | Percentage value (0-100) |
| Opportunity.Description | memo | memo | General description |
| Opportunity.LeadSource | leadSource | leadsource | NetSuite lead source list; requires mapping |
| Opportunity.Type | (Custom field) | custbody_opp_type | No standard equivalent |
| Opportunity.NextStep | (Custom field) | custbody_next_step | No standard equivalent |
| Opportunity.CampaignId | (Custom field) | custbody_campaign | Can map to NetSuite Campaign if integrated |
| Opportunity.Id | externalId | externalid | SF ID as external ID |

### Stage-to-Status Mapping

| Salesforce Stage | NetSuite Opportunity Status | NetSuite Status ID |
|---|---|---|
| Prospecting | Qualification | 8 |
| Qualification | Qualification | 8 |
| Needs Analysis | Needs Analysis | 9 |
| Value Proposition | Proposal | 10 |
| Id. Decision Makers | Proposal | 10 |
| Perception Analysis | Negotiation | 11 |
| Proposal/Price Quote | Negotiation | 11 |
| Negotiation/Review | Negotiation | 11 |
| Closed Won | Closed Won | 13 |
| Closed Lost | Closed Lost | 14 |

### Line Items (OpportunityLineItem to NetSuite Item Sublist)

| Salesforce Field | NetSuite Field | Sublist | Notes |
|---|---|---|---|
| OpportunityLineItem.Product2Id | item | itemList | Lookup to NetSuite Item record |
| OpportunityLineItem.Quantity | quantity | itemList | |
| OpportunityLineItem.UnitPrice | rate | itemList | Per-unit price |
| OpportunityLineItem.TotalPrice | amount | itemList | Read-only (calculated) |
| OpportunityLineItem.Description | description | itemList | Line-level description |

---

## 4. Order to NetSuite Sales Order

Salesforce Order maps to a NetSuite Sales Order record.

| Salesforce Field | NetSuite Field | NetSuite Internal ID | Notes |
|---|---|---|---|
| Order.AccountId | entity | entity | Lookup to NetSuite Customer |
| Order.OrderNumber | otherRefNum | otherrefnum | External order reference |
| Order.EffectiveDate | tranDate | trandate | Transaction date |
| Order.EndDate | endDate | enddate | Order end date |
| Order.PoNumber | otherRefNum | otherrefnum | Customer PO number (can also use custom field) |
| Order.Description | memo | memo | Order memo/notes |
| Order.Status | orderStatus | orderstatus | Map: "Draft" -> "A" (Pending Approval), "Activated" -> "B" (Pending Fulfillment) |
| Order.BillingStreet | billingAddress.addr1 | billaddr1 | Inline or address subrecord |
| Order.ShippingStreet | shippingAddress.addr1 | shipaddr1 | Inline or address subrecord |
| Order.Id | externalId | externalid | SF ID as external ID |

### Order Items (OrderItem to NetSuite Item Sublist)

| Salesforce Field | NetSuite Field | Sublist | Notes |
|---|---|---|---|
| OrderItem.Product2Id | item | itemList | Lookup to NetSuite Item record |
| OrderItem.Quantity | quantity | itemList | |
| OrderItem.UnitPrice | rate | itemList | Per-unit price |
| OrderItem.Description | description | itemList | Line-level description |
| OrderItem.ServiceDate | (Custom column) | itemList | No standard equivalent |

### NetSuite Sales Order Status Values

| Status Code | Status Label | Typical Salesforce Mapping |
|---|---|---|
| A | Pending Approval | Draft |
| B | Pending Fulfillment | Activated |
| C | Partially Fulfilled | (No SF equivalent) |
| D | Pending Billing/Partially Fulfilled | (No SF equivalent) |
| E | Pending Billing | (No SF equivalent) |
| F | Billed | (No SF equivalent) |
| G | Cancelled | (Custom status or deleted) |
| H | Closed | (No SF equivalent) |

---

## 5. Product to NetSuite Item

Salesforce Product2 maps to NetSuite Item records. NetSuite has multiple item types (Inventory Item, Non-Inventory Item, Service Item, etc.).

| Salesforce Field | NetSuite Field | NetSuite Internal ID | Notes |
|---|---|---|---|
| Product2.Name | itemId (display name) | itemid | Also serves as the item ID/number |
| Product2.ProductCode | itemId | itemid | Primary identifier. NetSuite itemId must be unique. |
| Product2.Description | salesDescription | salesdescription | Description shown on transactions |
| Product2.Family | class | class | NetSuite classification; requires mapping |
| Product2.IsActive | isInactive (inverse) | isinactive | SF IsActive=true -> NS isInactive=false |
| Product2.StockKeepingUnit | (Custom or UPC) | upccode | Map to UPC/EAN code field |
| Product2.Id | externalId | externalid | SF ID as external ID |
| PricebookEntry.UnitPrice | rate (on price level) | price | NetSuite uses price levels, not flat price |

### NetSuite Item Types

| NetSuite Item Type | Description | Typical Salesforce Product Mapping |
|---|---|---|
| InventoryItem | Tracked physical inventory | Products with stock tracking |
| NonInventoryResaleItem | Purchased and resold, not tracked | Drop-ship products |
| NonInventorySaleItem | Sold but not purchased or tracked | Digital goods |
| ServiceResaleItem | Outsourced services | Third-party services |
| ServiceSaleItem | Internal services sold | Professional services |
| Kit/Package | Bundle of items | Product bundles (custom logic) |

### Price Level Mapping

NetSuite uses a Price Level system rather than Salesforce's Pricebook model:

| Salesforce Concept | NetSuite Concept | Notes |
|---|---|---|
| Pricebook2 | Price Level | One-to-one mapping possible but models differ |
| PricebookEntry | Price on Price Level | Set via item pricing sublist |
| PricebookEntry.UnitPrice | rate | Price for a specific item at a specific price level |
| Standard Price Book | Base Price | NetSuite "Base Price" level |
| Custom Price Books | Custom Price Levels | Create corresponding price levels in NetSuite |

---

## 6. Contract to NetSuite (No Direct Equivalent)

NetSuite does not have a standard Contract record type equivalent to Salesforce Contract. Common approaches:

### Option A: Custom Record

Create a custom record type in NetSuite to mirror Salesforce Contract fields.

| Salesforce Field | NetSuite Custom Record Field | Notes |
|---|---|---|
| Contract.AccountId | custrecord_contract_customer | Lookup to Customer record |
| Contract.ContractNumber | name (record name) | Auto-number or from SF |
| Contract.StartDate | custrecord_contract_start | Date field |
| Contract.EndDate | custrecord_contract_end | Date field |
| Contract.ContractTerm | custrecord_contract_term | Integer (months) |
| Contract.Status | custrecord_contract_status | List/Record field |
| Contract.Description | custrecord_contract_desc | Text area |
| Contract.SpecialTerms | custrecord_contract_terms | Long text |

### Option B: NetSuite Sales Order with Billing Schedule

Use a Sales Order with a billing schedule to represent recurring contract terms. The Sales Order header represents the contract, and billing schedules handle recurring invoicing.

### Option C: NetSuite Subscription Management (SuiteBilling)

For subscription-based contracts, use NetSuite's SuiteBilling module:

| Salesforce Field | NetSuite SuiteBilling Field | Notes |
|---|---|---|
| Contract.AccountId | customer | Customer record |
| Contract.StartDate | startDate | Subscription start |
| Contract.EndDate | endDate | Subscription end |
| Contract.Status | status | Subscription status |

---

## 7. Lead to NetSuite Lead

Salesforce Lead maps to a NetSuite Customer record with `stage = LEAD`.

| Salesforce Field | NetSuite Field | NetSuite Internal ID | Notes |
|---|---|---|---|
| Lead.Company | companyName | companyname | Company name |
| Lead.FirstName | firstName | firstname | First name |
| Lead.LastName | lastName | lastname | Last name |
| Lead.Title | title | title | Job title |
| Lead.Email | email | email | Primary email |
| Lead.Phone | phone | phone | Primary phone |
| Lead.Website | url | url | Website |
| Lead.Industry | category | category | Requires mapping table |
| Lead.LeadSource | leadSource | leadsource | Requires mapping table |
| Lead.Status | entityStatus | entitystatus | Map to NetSuite lead status IDs |
| Lead.Description | comments | comments | Notes |
| Lead.Street | addr1 | defaultAddress | Address subrecord |
| Lead.City | city | defaultAddress | |
| Lead.State | state | defaultAddress | |
| Lead.PostalCode | zip | defaultAddress | |
| Lead.Country | country | defaultAddress | Enum conversion required |
| Lead.Id | externalId | externalid | SF ID as external ID |

### Lead Conversion Mapping

When a Lead is converted in Salesforce:
1. Update the NetSuite Customer record's `stage` from `LEAD` to `CUSTOMER`
2. Create a NetSuite Contact record linked to the Customer (from Contact mapping)
3. Optionally create a NetSuite Opportunity record (from Opportunity mapping)

---

## 8. Case to NetSuite Support Case

Salesforce Case maps to a NetSuite Support Case record.

| Salesforce Field | NetSuite Field | NetSuite Internal ID | Notes |
|---|---|---|---|
| Case.CaseNumber | caseNumber | casenumber | Auto-generated in both systems; use for display only |
| Case.AccountId | company | company | Lookup to NetSuite Customer |
| Case.ContactId | (Contact lookup) | contact | Lookup to NetSuite Contact |
| Case.Subject | title | title | Case title/subject |
| Case.Description | incomingMessage | incomingmessage | Initial case description |
| Case.Status | status | status | Requires mapping (see below) |
| Case.Priority | priority | priority | Requires mapping: "High" -> 1, "Medium" -> 2, "Low" -> 3 |
| Case.Origin | origin | origin | Requires mapping table |
| Case.Type | (Custom field) | custrecord_case_type | No standard equivalent |
| Case.OwnerId | assigned | assigned | Lookup to NetSuite Employee |
| Case.Id | externalId | externalid | SF ID as external ID |

### Case Status Mapping

| Salesforce Status | NetSuite Status | NetSuite Status ID |
|---|---|---|
| New | Not Started | 1 |
| Working | In Progress | 2 |
| Escalated | Escalated | 4 |
| Closed | Closed | 5 |
| On Hold | (Custom) | (Custom) |

---

## 9. ID Mapping and External IDs

### Recommended External ID Strategy

| Salesforce Object | NetSuite Record | External ID Field | Value |
|---|---|---|---|
| Account | Customer | externalId | Salesforce Account ID (18-char) |
| Contact | Contact | externalId | Salesforce Contact ID (18-char) |
| Opportunity | Opportunity | externalId | Salesforce Opportunity ID (18-char) |
| Order | Sales Order | externalId | Salesforce Order ID (18-char) |
| Product2 | Item | externalId | Salesforce Product2 ID or ProductCode |
| Lead | Customer (Lead) | externalId | Salesforce Lead ID (18-char) |
| Case | Support Case | externalId | Salesforce Case ID (18-char) |

### Reverse Mapping (NetSuite IDs in Salesforce)

Store NetSuite internal IDs in custom fields on Salesforce objects:

| Salesforce Object | Custom Field | Value |
|---|---|---|
| Account | NetSuite_Internal_ID__c | NetSuite Customer internalId |
| Contact | NetSuite_Internal_ID__c | NetSuite Contact internalId |
| Opportunity | NetSuite_Internal_ID__c | NetSuite Opportunity internalId |
| Order | NetSuite_Internal_ID__c | NetSuite Sales Order internalId |
| Product2 | NetSuite_Internal_ID__c | NetSuite Item internalId |

---

## 10. Currency and Multi-Subsidiary Handling

### Currency Mapping

| Salesforce | NetSuite | Notes |
|---|---|---|
| CurrencyIsoCode (e.g., "USD") | currency (internal ID, e.g., 1) | Map ISO code to NetSuite currency internal ID |
| Multi-currency org | OneWorld multi-currency | Both support multi-currency; ensure exchange rates are synced |
| Single currency org | Single currency | Simpler; ensure both use the same base currency |

### Multi-Subsidiary (NetSuite OneWorld)

- NetSuite OneWorld uses subsidiaries to represent legal entities, business units, or regions.
- Salesforce does not have a native subsidiary concept.
- Map Salesforce business unit (custom field or Account owner's division) to NetSuite subsidiary.
- Each Customer record in NetSuite must be associated with at least one subsidiary.
- Cross-subsidiary customers require creating the customer in each relevant subsidiary or using the "shared" vendor/customer feature.

### Currency Conversion Example

```
Salesforce CurrencyIsoCode  ->  NetSuite currency (internal ID)
"USD"                       ->  1
"EUR"                       ->  3
"GBP"                       ->  2
"JPY"                       ->  5
"CAD"                       ->  4
(Actual IDs depend on NetSuite org configuration)
```

# CDM Naming Conventions

This document defines the naming rules and conventions used throughout the Common Data Model (CDM) schemas. These conventions ensure consistency, readability, and system-agnostic design across all entity definitions.

## General Rules

1. **All field names use `snake_case`** -- lowercase words separated by underscores. No PascalCase, camelCase, or UPPER_CASE.
2. **No system-specific prefixes or suffixes** -- Do not use Salesforce-specific patterns such as `SF__`, `__c` (custom fields), or `__r` (relationship fields). The CDM is system-agnostic.
3. **Use descriptive, self-documenting names** -- Field names should clearly convey their purpose without requiring additional context.

## Field Name Patterns

### Boolean Fields

Boolean fields are prefixed with `is_` or `has_` to make their true/false nature immediately clear.

| Pattern | Example | Description |
|---------|---------|-------------|
| `is_<adjective>` | `is_closed`, `is_active`, `is_converted`, `is_escalated`, `is_won` | State or status flags |
| `has_<noun>` | `has_line_items` | Presence indicators |
| `do_not_<verb>` | `do_not_call` | Opt-out / restriction flags (exception to `is_`/`has_` rule) |
| `<noun>_opt_out` | `email_opt_out`, `fax_opt_out` | Communication preference flags |

### Date and Timestamp Fields

- **Timestamps** (date + time) are suffixed with `_at`: `created_at`, `updated_at`, `closed_date` (exception: business dates use `_date`)
- **Dates** (date only, no time) are suffixed with `_date`: `close_date`, `start_date`, `end_date`, `converted_date`, `birthdate` (exception: single-word dates like `birthdate`)

| Pattern | Example | Usage |
|---------|---------|-------|
| `<noun>_at` | `created_at`, `updated_at`, `sla_start_date` | System timestamps with time component |
| `<noun>_date` | `close_date`, `start_date`, `activated_date` | Business dates (date only) |
| `<noun>` | `birthdate` | Well-known single-word date terms |

### ID and Reference Fields

All foreign key / reference fields are suffixed with `_id` to indicate they hold an identifier pointing to another record.

| Pattern | Example | Description |
|---------|---------|-------------|
| `<entity>_id` | `account_id`, `contact_id`, `owner_id` | Reference to another entity |
| `<role>_id` | `company_signer_id`, `customer_signer_id` | Reference by role/function |
| `parent_<entity>_id` | `parent_account_id`, `parent_case_id` | Self-referential hierarchy |
| `converted_<entity>_id` | `converted_account_id`, `converted_contact_id` | Post-conversion references |
| `<action>_by_id` | `activated_by_id`, `created_by_id` | User who performed an action |

### Count Fields

Numeric fields representing counts are suffixed with `_count`.

| Pattern | Example | Description |
|---------|---------|-------------|
| `<noun>_count` | `employee_count`, `leads_count`, `contacts_count` | Aggregate count of related items |
| `won_opportunities_count` | `won_opportunities_count` | Filtered count with qualifier prefix |

### Amount and Currency Fields

Currency/monetary fields use descriptive names without a special suffix. The field type (`number`) and description in the schema clarify the monetary nature.

| Pattern | Example | Description |
|---------|---------|-------------|
| `<descriptive_name>` | `annual_revenue`, `amount`, `total_amount` | Direct monetary values |
| `<qualifier>_cost` | `budgeted_cost`, `actual_cost` | Cost-related amounts |
| `expected_revenue` | `expected_revenue` | Projected monetary values |
| `amount_<qualifier>` | `amount_all_opportunities`, `amount_won_opportunities` | Aggregated monetary values |

### Percentage Fields

Percentage fields are suffixed with `_percent`.

| Pattern | Example | Description |
|---------|---------|-------------|
| `<noun>_percent` | `probability_percent`, `expected_response_percent` | Values expressed as 0-100 |

### Address Fields

Address fields are nested objects with a consistent set of sub-fields. The parent field name describes the address type.

**Parent field names:** `billing_address`, `shipping_address`, `mailing_address`, `other_address`, `address`

**Standard sub-fields (consistent across all address objects):**

| Sub-field | Type | Description |
|-----------|------|-------------|
| `street` | string | Street address including suite/unit |
| `city` | string | City or locality |
| `state` | string | State, province, or region |
| `postal_code` | string | Postal or ZIP code |
| `country` | string | Country name or ISO code |
| `latitude` | number | Geographic latitude |
| `longitude` | number | Geographic longitude |

### Enum / Picklist Values

- Enum values may use `lowercase_with_underscores` for CDM-defined values (e.g., `new_business`, `closed_won`)
- Original source system values are also acceptable when preserving fidelity is important
- Schemas define the field as `type: string` with the description listing common values

## Salesforce to CDM Mapping Rules

The following rules govern the transformation from Salesforce PascalCase field names to CDM snake_case:

1. **Split on capital letters** -- Insert an underscore before each uppercase letter, then lowercase everything: `AccountNumber` becomes `account_number`
2. **Preserve acronyms as lowercase** -- `SICCode` becomes `sic_code`, `NaicsCode` becomes `naics_code`
3. **Rename for clarity** -- Some fields are renamed to be more descriptive and system-agnostic:
   - `Name` (on Account) becomes `company_name`
   - `Name` (on Opportunity) becomes `deal_name`
   - `Name` (on Campaign) becomes `campaign_name`
   - `Name` (on Product) becomes `product_name`
   - `NumberOfEmployees` becomes `employee_count`
   - `AnnualRevenue` stays `annual_revenue`
   - `Website` becomes `website_url`
   - `Type` becomes `account_type`, `deal_type`, `case_type`, `order_type`, `campaign_type` (entity-prefixed)
4. **Boolean field prefixing** -- `IsClosed` becomes `is_closed`, `HasLineItems` becomes `has_line_items`
5. **Address flattening** -- Salesforce compound address fields (`BillingStreet`, `BillingCity`, etc.) become nested objects: `billing_address.street`, `billing_address.city`, etc.
6. **System fields** -- `CreatedDate` becomes `created_at`, `LastModifiedDate` becomes `updated_at`, `OwnerId` becomes `owner_id`

## Examples: Salesforce to CDM Field Conversions

| Salesforce Field (PascalCase) | CDM Field (snake_case) | Notes |
|-------------------------------|------------------------|-------|
| `Id` | `id` | Direct lowercase |
| `Name` (Account) | `company_name` | Renamed for clarity |
| `Name` (Opportunity) | `deal_name` | Renamed for clarity |
| `Name` (Campaign) | `campaign_name` | Renamed for clarity |
| `Name` (Product2) | `product_name` | Renamed for clarity |
| `AccountNumber` | `account_number` | PascalCase to snake_case |
| `NumberOfEmployees` | `employee_count` | Renamed: count suffix |
| `AnnualRevenue` | `annual_revenue` | Direct conversion |
| `Website` | `website_url` | Clarified with `_url` suffix |
| `Type` (Account) | `account_type` | Entity-prefixed |
| `Type` (Opportunity) | `deal_type` | Entity-prefixed |
| `Type` (Case) | `case_type` | Entity-prefixed |
| `StageName` | `stage` | Simplified |
| `CloseDate` | `close_date` | Direct conversion |
| `Probability` | `probability_percent` | Clarified with `_percent` |
| `ExpectedRevenue` | `expected_revenue` | Direct conversion |
| `IsClosed` | `is_closed` | Direct conversion |
| `IsWon` | `is_won` | Direct conversion |
| `HasOpportunityLineItem` | `has_line_items` | Simplified |
| `ForecastCategory` | `forecast_category` | Direct conversion |
| `FiscalQuarter` | `fiscal_quarter` | Direct conversion |
| `FiscalYear` | `fiscal_year` | Direct conversion |
| `BillingStreet` | `billing_address.street` | Nested under address object |
| `BillingCity` | `billing_address.city` | Nested under address object |
| `BillingState` | `billing_address.state` | Nested under address object |
| `BillingPostalCode` | `billing_address.postal_code` | Nested under address object |
| `BillingCountry` | `billing_address.country` | Nested under address object |
| `BillingLatitude` | `billing_address.latitude` | Nested under address object |
| `BillingLongitude` | `billing_address.longitude` | Nested under address object |
| `ShippingStreet` | `shipping_address.street` | Nested under address object |
| `MailingStreet` | `mailing_address.street` | Nested under address object |
| `OtherStreet` | `other_address.street` | Nested under address object |
| `CreatedDate` | `created_at` | Renamed: timestamp convention |
| `LastModifiedDate` | `updated_at` | Renamed: timestamp convention |
| `OwnerId` | `owner_id` | Direct conversion |
| `FirstName` | `first_name` | Direct conversion |
| `LastName` | `last_name` | Direct conversion |
| `Email` | `email` | Direct lowercase |
| `Phone` | `phone` | Direct lowercase |
| `MobilePhone` | `mobile_phone` | Direct conversion |
| `DoNotCall` | `do_not_call` | Direct conversion |
| `HasOptedOutOfEmail` | `email_opt_out` | Simplified |
| `HasOptedOutOfFax` | `fax_opt_out` | Simplified |
| `LeadSource` | `lead_source` | Direct conversion |
| `IsConverted` | `is_converted` | Direct conversion |
| `ConvertedDate` | `converted_date` | Direct conversion |
| `ConvertedAccountId` | `converted_account_id` | Direct conversion |
| `SicDesc` | `sic_code` | Renamed for clarity |
| `DunsNumber` | `duns_number` | Direct conversion |
| `NaicsCode` | `naics_code` | Direct conversion |
| `Tradestyle` | `tradestyle` | Direct lowercase |
| `YearStarted` | `year_started` | Direct conversion |
| `TickerSymbol` | `ticker_symbol` | Direct conversion |
| `Ownership` | `ownership_type` | Clarified with `_type` suffix |
| `Rating` | `rating` | Direct lowercase |
| `ContractNumber` | `contract_number` | Direct conversion |
| `ContractTerm` | `contract_term_months` | Clarified with `_months` suffix |
| `OwnerExpirationNotice` | `owner_expiration_notice_days` | Clarified with `_days` suffix |
| `CompanySignedId` | `company_signer_id` | Renamed for clarity |
| `CompanySignedDate` | `company_signed_date` | Direct conversion |
| `CustomerSignedId` | `customer_signer_id` | Renamed for clarity |
| `CustomerSignedTitle` | `customer_signer_title` | Direct conversion |
| `CustomerSignedDate` | `customer_signed_date` | Direct conversion |
| `SpecialTerms` | `special_terms` | Direct conversion |
| `ActivatedById` | `activated_by_id` | Direct conversion |
| `ActivatedDate` | `activated_date` | Direct conversion |
| `ProductCode` | `product_code` | Direct conversion |
| `Family` | `product_family` | Entity-prefixed for clarity |
| `QuantityUnitOfMeasure` | `quantity_unit_of_measure` | Direct conversion |
| `ExternalId` | `external_id` | Direct conversion |
| `DisplayUrl` | `display_url` | Direct conversion |
| `IsActive` | `is_active` | Direct conversion |
| `IsArchived` | `is_archived` | Direct conversion |
| `OrderNumber` | `order_number` | Direct conversion |
| `EffectiveDate` | `effective_date` | Direct conversion |
| `EndDate` | `end_date` | Direct conversion |
| `IsReductionOrder` | `is_reduction_order` | Direct conversion |
| `BillToContactId` | `bill_to_contact_id` | Direct conversion |
| `ShipToContactId` | `ship_to_contact_id` | Direct conversion |
| `PoNumber` | `po_number` | Direct conversion |
| `PoDate` | `po_date` | Direct conversion |
| `OrderReferenceNumber` | `order_reference_number` | Direct conversion |
| `TotalAmount` | `total_amount` | Direct conversion |
| `NumberSent` | `number_sent` | Direct conversion |
| `BudgetedCost` | `budgeted_cost` | Direct conversion |
| `ActualCost` | `actual_cost` | Direct conversion |
| `ExpectedResponse` | `expected_response_percent` | Clarified with `_percent` |
| `NumberOfLeads__c` | `leads_count` | Renamed: count suffix, no __c |
| `NumberOfConvertedLeads__c` | `converted_leads_count` | Renamed: count suffix, no __c |
| `NumberOfContacts__c` | `contacts_count` | Renamed: count suffix, no __c |
| `NumberOfResponses__c` | `responses_count` | Renamed: count suffix, no __c |
| `NumberOfWonOpportunities__c` | `won_opportunities_count` | Renamed: count suffix, no __c |
| `NumberOfOpportunities__c` | `opportunities_count` | Renamed: count suffix, no __c |
| `AmountAllOpportunities` | `amount_all_opportunities` | Direct conversion |
| `AmountWonOpportunities` | `amount_won_opportunities` | Direct conversion |
| `ParentId` (Account) | `parent_account_id` | Entity-qualified |
| `ParentId` (Campaign) | `parent_campaign_id` | Entity-qualified |
| `ParentId` (Case) | `parent_case_id` | Entity-qualified |
| `CaseNumber` | `case_number` | Direct conversion |
| `SuppliedName` | `supplied_name` | Direct conversion |
| `SuppliedEmail` | `supplied_email` | Direct conversion |
| `SuppliedPhone` | `supplied_phone` | Direct conversion |
| `SuppliedCompany` | `supplied_company` | Direct conversion |
| `Origin` | `origin` | Direct lowercase |
| `Subject` | `subject` | Direct lowercase |
| `Priority` | `priority` | Direct lowercase |
| `IsEscalated` | `is_escalated` | Direct conversion |
| `ClosedDate` | `closed_date` | Direct conversion |
| `Comments` | `comments` | Direct lowercase |
| `SlaStartDate` | `sla_start_date` | Direct conversion |
| `SlaExitDate` | `sla_exit_date` | Direct conversion |
| `MilestoneStatus` | `milestone_status` | Direct conversion |

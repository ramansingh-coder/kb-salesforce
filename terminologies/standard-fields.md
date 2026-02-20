# Standard Fields Across Salesforce Objects

This document describes standard fields that appear across all or most Salesforce objects. These fields are automatically provisioned by Salesforce and cannot be deleted, though some can be hidden via page layouts and field-level security.

---

## Name Fields

### Name (Compound)
- **API Name:** `Name`
- **Type:** String (compound on person-name objects, simple text on others)
- **Description:** The primary name identifier for the record.
- **Behavior:** On Account, Opportunity, Campaign, Contract, Order, Product2, and Case, this is a single text field. On Contact and Lead, `Name` is a compound field composed of `FirstName`, `LastName`, `MiddleName` (if enabled), and `Suffix` (if enabled).

### FirstName
- **API Name:** `FirstName`
- **Type:** String (40 characters)
- **Description:** First name of the individual.
- **Appears on:** Contact, Lead, Person Account

### LastName
- **API Name:** `LastName`
- **Type:** String (80 characters)
- **Description:** Last name of the individual. Required on Contact and Lead.
- **Appears on:** Contact, Lead, Person Account

### MiddleName
- **API Name:** `MiddleName`
- **Type:** String (40 characters)
- **Description:** Middle name of the individual. Must be enabled in org settings (Setup > User Interface > Enable Middle Names for Person Names).
- **Appears on:** Contact, Lead, Person Account

### Suffix
- **API Name:** `Suffix`
- **Type:** String (40 characters)
- **Description:** Name suffix (e.g., Jr., III). Must be enabled in org settings.
- **Appears on:** Contact, Lead, Person Account

### Salutation
- **API Name:** `Salutation`
- **Type:** Picklist
- **Description:** Title or honorific (Mr., Mrs., Ms., Dr., Prof.).
- **Appears on:** Contact, Lead

---

## Ownership Fields

### OwnerId
- **API Name:** `OwnerId`
- **Type:** Reference (User or Queue)
- **Description:** The user or queue that owns the record. Controls record visibility based on the org-wide sharing model.
- **Appears on:** Account, Contact, Opportunity, Contract, Lead, Case, Order, Campaign
- **Not on:** Product2, PricebookEntry (these use org-level access)
- **Notes:** Can reference a Queue for Lead, Case, and Order objects. For other objects, must reference a User.

---

## Record Type

### RecordTypeId
- **API Name:** `RecordTypeId`
- **Type:** Reference (RecordType)
- **Description:** The record type assigned to this record. Controls page layout, picklist values, and business process.
- **Appears on:** Account, Contact, Opportunity, Contract, Lead, Case, Product2, Order, Campaign
- **Not on:** PricebookEntry
- **Notes:** If no record types are defined, this field references the "Master" record type by default. The Master record type is a system-generated type that includes all picklist values.

---

## Currency Fields (Multi-Currency Orgs Only)

### CurrencyIsoCode
- **API Name:** `CurrencyIsoCode`
- **Type:** Picklist (ISO 4217 currency codes)
- **Description:** The currency for monetary fields on this record. Only present in orgs with multi-currency enabled.
- **Appears on:** Account, Contact, Opportunity, Contract, Lead, Case, Product2, PricebookEntry, Order, Campaign
- **Notes:** Defaults to the record owner's currency. Changing this field recalculates converted amounts but does not change the stored monetary values. Advanced Currency Management enables dated exchange rates for Opportunity.

---

## Division

### Division
- **API Name:** `Division`
- **Type:** Picklist
- **Description:** Segments org data for reporting and list views. Only present when Divisions feature is enabled.
- **Appears on:** Account, Contact, Opportunity, Contract, Lead, Case, Order, Campaign
- **Not on:** Product2, PricebookEntry
- **Notes:** Division is inherited from the parent record (e.g., Contact inherits from Account). Rarely used in modern Salesforce implementations.

---

## Description

### Description
- **API Name:** `Description`
- **Type:** TextArea (Long)
- **Description:** Free-text description of the record.
- **Appears on:** Account, Contact, Opportunity, Contract, Lead, Case, Product2, Order, Campaign
- **Not on:** PricebookEntry
- **Character Limit:** Varies by object (typically 32,000 characters)

---

## Common Relationship Fields

### AccountId
- **API Name:** `AccountId`
- **Type:** Reference (Account)
- **Description:** Links the record to a parent Account.
- **Appears on:** Contact, Opportunity, Contract, Case, Order

### ContactId
- **API Name:** `ContactId`
- **Type:** Reference (Contact)
- **Description:** Links the record to a Contact.
- **Appears on:** Case (primary contact), Contract (signer)

### ParentId
- **API Name:** `ParentId`
- **Type:** Reference (self-referential)
- **Description:** Links a record to its parent record of the same type (hierarchy).
- **Appears on:** Account (parent account), Case (parent case), Campaign (parent campaign)

---

## Field Presence Matrix

The following table shows which standard fields appear on each of the ten core objects.

| Field | Account | Contact | Opportunity | Contract | Lead | Case | Product2 | PricebookEntry | Order | Campaign |
|---|---|---|---|---|---|---|---|---|---|---|
| **Name** | Yes (text) | Yes (compound) | Yes (text) | Yes (number) | Yes (compound) | Yes (number) | Yes (text) | -- | Yes (number) | Yes (text) |
| **FirstName** | -- | Yes | -- | -- | Yes | -- | -- | -- | -- | -- |
| **LastName** | -- | Yes | -- | -- | Yes | -- | -- | -- | -- | -- |
| **Salutation** | -- | Yes | -- | -- | Yes | -- | -- | -- | -- | -- |
| **OwnerId** | Yes | Yes | Yes | Yes | Yes | Yes | -- | -- | Yes | Yes |
| **RecordTypeId** | Yes | Yes | Yes | Yes | Yes | Yes | Yes | -- | Yes | Yes |
| **CurrencyIsoCode** | Yes* | Yes* | Yes* | Yes* | Yes* | Yes* | Yes* | Yes* | Yes* | Yes* |
| **Division** | Yes** | Yes** | Yes** | Yes** | Yes** | Yes** | -- | -- | Yes** | Yes** |
| **Description** | Yes | Yes | Yes | Yes | Yes | Yes | Yes | -- | Yes | Yes |
| **AccountId** | -- | Yes | Yes | Yes | -- | Yes | -- | -- | Yes | -- |
| **ContactId** | -- | -- | -- | Yes | -- | Yes | -- | -- | -- | -- |
| **ParentId** | Yes | -- | -- | -- | -- | Yes | -- | -- | -- | Yes |

\* Only when multi-currency is enabled.
\** Only when Divisions feature is enabled.

### Notes on the Name Field

- **Account, Opportunity, Product2, Campaign:** `Name` is a simple editable text field.
- **Contact, Lead:** `Name` is a read-only compound field derived from `FirstName`, `LastName`, `MiddleName`, and `Suffix`.
- **Contract, Case, Order:** `Name` is an auto-generated number field (e.g., `00000042`) and is read-only.

---

## Additional Common Fields by Object Type

### Phone / Fax / Email (Person-related objects)
| Field | Account | Contact | Lead |
|---|---|---|---|
| Phone | Yes | Yes | Yes |
| Fax | Yes | Yes | Yes |
| Email | -- | Yes | Yes |
| Website | Yes | -- | Yes |

### Address Fields
- **Appears on:** Account (BillingAddress, ShippingAddress), Contact (MailingAddress, OtherAddress), Lead (Address), Contract (BillingAddress, ShippingAddress), Order (BillingAddress, ShippingAddress)
- **Components:** Street, City, State, PostalCode, Country, Latitude, Longitude, GeocodeAccuracy
- **Notes:** Each address is a compound field. Individual components can be accessed separately (e.g., `BillingStreet`, `BillingCity`). State and Country picklists can be enabled to restrict values to standard ISO codes.

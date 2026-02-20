# Contact Field Mapping: Salesforce to CDM

This document provides a human-readable reference for mapping Salesforce Contact API fields to Common Data Model (CDM) Contact fields. Use this mapping when reading Contact records from Salesforce and converting them to CDM format.

## Mapping Direction

**Source:** Salesforce Contact API
**Target:** Common Data Model (CDM)
**Version:** 1.0

---

## Identity Fields

| Salesforce Field | CDM Field | Type Conversion | Notes |
|---|---|---|---|
| `Id` | `id` | id -> string | 18-character Salesforce ID. Always present. |
| `FirstName` | `first_name` | string -> string | May be null. |
| `LastName` | `last_name` | string -> string | Always present. Required in Salesforce. |
| `Name` | `full_name` | string -> string | Read-only compound field (Salutation + FirstName + LastName). |
| `Salutation` | `salutation` | picklist -> string | Picklist value returned as plain string. May be null. |

## Relationship Fields

| Salesforce Field | CDM Field | Type Conversion | Notes |
|---|---|---|---|
| `AccountId` | `account_id` | reference -> string | Null if the Contact is a private Contact (no Account). |
| `ReportsToId` | `reports_to_id` | reference -> string | Self-referencing Contact lookup. May be null. |
| `OwnerId` | `owner_id` | reference -> string | User or Queue ID. Always present. |

## Professional Information

| Salesforce Field | CDM Field | Type Conversion | Notes |
|---|---|---|---|
| `Title` | `title` | string -> string | Job title. May be null. |
| `Department` | `department` | string -> string | May be null. |
| `LeadSource` | `lead_source` | picklist -> string | Picklist value as plain string. |
| `Birthdate` | `birthdate` | date -> string | Salesforce date (YYYY-MM-DD) to ISO 8601 date string. |
| `Description` | `description` | textarea -> string | Long text area. May be null. |

## Contact Information

| Salesforce Field | CDM Field | Type Conversion | Notes |
|---|---|---|---|
| `Email` | `email` | email -> string | Email mapped to string. |
| `Phone` | `phone` | phone -> string | Business phone. |
| `MobilePhone` | `mobile_phone` | phone -> string | Mobile phone. |
| `HomePhone` | `home_phone` | phone -> string | Home phone. |
| `OtherPhone` | `other_phone` | phone -> string | Other phone. |
| `Fax` | `fax` | phone -> string | Business fax. |
| `AssistantName` | `assistant_name` | string -> string | Assistant's name. |
| `AssistantPhone` | `assistant_phone` | phone -> string | Assistant's phone. |

## Mailing Address

Salesforce stores address components as flat, top-level fields. These must be **nested** into a `mailing_address` object in the CDM.

| Salesforce Field | CDM Field | Type Conversion | Notes |
|---|---|---|---|
| `MailingStreet` | `mailing_address.street` | textarea -> string | May contain newlines for multi-line addresses. |
| `MailingCity` | `mailing_address.city` | string -> string | City name. |
| `MailingState` | `mailing_address.state` | string -> string | State or province. |
| `MailingPostalCode` | `mailing_address.postal_code` | string -> string | ZIP or postal code. |
| `MailingCountry` | `mailing_address.country` | string -> string | Country name or code. |
| `MailingLatitude` | `mailing_address.latitude` | double -> number | Latitude coordinate. |
| `MailingLongitude` | `mailing_address.longitude` | double -> number | Longitude coordinate. |

> **Note:** If all mailing address fields are null, set `mailing_address` to `null` rather than an object with all-null properties.

## Other Address

Salesforce stores other address components as flat, top-level fields. These must be **nested** into an `other_address` object in the CDM.

| Salesforce Field | CDM Field | Type Conversion | Notes |
|---|---|---|---|
| `OtherStreet` | `other_address.street` | textarea -> string | May contain newlines. |
| `OtherCity` | `other_address.city` | string -> string | City name. |
| `OtherState` | `other_address.state` | string -> string | State or province. |
| `OtherPostalCode` | `other_address.postal_code` | string -> string | ZIP or postal code. |
| `OtherCountry` | `other_address.country` | string -> string | Country name or code. |
| `OtherLatitude` | `other_address.latitude` | double -> number | Latitude coordinate. |
| `OtherLongitude` | `other_address.longitude` | double -> number | Longitude coordinate. |

> **Note:** If all other address fields are null, set `other_address` to `null` rather than an object with all-null properties.

## Communication Preferences

| Salesforce Field | CDM Field | Type Conversion | Notes |
|---|---|---|---|
| `HasOptedOutOfEmail` | `email_opt_out` | boolean -> boolean | Direct mapping. |
| `HasOptedOutOfFax` | `fax_opt_out` | boolean -> boolean | Direct mapping. |
| `DoNotCall` | `do_not_call` | boolean -> boolean | Direct mapping. |

## System / Audit Fields

| Salesforce Field | CDM Field | Type Conversion | Notes |
|---|---|---|---|
| `CreatedDate` | `created_at` | datetime -> string | Convert from Salesforce datetime to ISO 8601 (YYYY-MM-DDTHH:mm:ssZ). |
| `LastModifiedDate` | `updated_at` | datetime -> string | Convert from Salesforce datetime to ISO 8601. |

## Salesforce Fields Not Mapped to CDM

The following Salesforce fields are available in API responses but are **not** mapped to the CDM schema. They may be preserved in a separate metadata object or discarded depending on requirements.

| Salesforce Field | Reason Not Mapped |
|---|---|
| `CreatedById` | System audit field. Not part of core Contact data. |
| `LastModifiedById` | System audit field. Not part of core Contact data. |
| `SystemModstamp` | Internal system timestamp. Redundant with LastModifiedDate for most use cases. |
| `LastActivityDate` | Derived activity tracking field. |
| `LastCURequestDate` | Stay-in-Touch feature field. Rarely used. |
| `LastCUUpdateDate` | Stay-in-Touch feature field. Rarely used. |
| `LastViewedDate` | User-specific view tracking. Not portable. |
| `LastReferencedDate` | User-specific reference tracking. Not portable. |
| `EmailBouncedReason` | Email deliverability field. May be mapped in extended schema. |
| `EmailBouncedDate` | Email deliverability field. May be mapped in extended schema. |
| `IsEmailBounced` | Computed boolean. Derivable from EmailBouncedReason/Date. |
| `PhotoUrl` | Salesforce-specific relative URL. Not portable. |
| `Jigsaw` | Data.com specific field. Legacy. |
| `JigsawContactId` | Data.com specific field. Legacy. |
| `CleanStatus` | Data.com Clean feature field. |
| `IndividualId` | Data privacy feature field. May be mapped in extended schema. |
| `Level__c` | Custom field. Organization-specific. |
| `Languages__c` | Custom field. Organization-specific. |

---

## Transformation Summary

| Transformation | Description | Applicable Fields |
|---|---|---|
| `direct` | Value is passed through without modification. | Most string, boolean, and reference fields. |
| `nest` | Compose flat Salesforce fields into a nested CDM object. | All address sub-fields. |
| `format_datetime` | Convert Salesforce datetime to ISO 8601 format. | `created_at`, `updated_at` |
| `format_date` | Pass through date in YYYY-MM-DD format. | `birthdate` |

# Contact Field Mapping: CDM to Salesforce

This document provides a human-readable reference for mapping Common Data Model (CDM) Contact fields to Salesforce Contact API fields. Use this mapping when creating or updating Contact records in Salesforce from CDM-formatted data.

## Mapping Direction

**Source:** Common Data Model (CDM)
**Target:** Salesforce Contact API
**Version:** 1.0

---

## Identity Fields

| CDM Field | Salesforce Field | Type Conversion | Notes |
|---|---|---|---|
| `id` | `Id` | string -> id | Only include for update operations. Omit for create. |
| `first_name` | `FirstName` | string -> string | Max 40 characters. |
| `last_name` | `LastName` | string -> string | **Required.** Max 80 characters. |
| `full_name` | _(skipped)_ | _(not mapped)_ | Salesforce `Name` field is read-only and auto-composed. Do not send. |
| `salutation` | `Salutation` | string -> picklist | Must match active picklist value: Mr., Ms., Mrs., Dr., Prof. |

## Relationship Fields

| CDM Field | Salesforce Field | Type Conversion | Notes |
|---|---|---|---|
| `account_id` | `AccountId` | string -> reference | Must be a valid 18-char Account ID. Null creates a private Contact. |
| `reports_to_id` | `ReportsToId` | string -> reference | Must be a valid 18-char Contact ID. Cannot self-reference. |
| `owner_id` | `OwnerId` | string -> reference | Valid User or Queue ID. Defaults to API user if omitted on create. |

## Professional Information

| CDM Field | Salesforce Field | Type Conversion | Notes |
|---|---|---|---|
| `title` | `Title` | string -> string | Max 128 characters. |
| `department` | `Department` | string -> string | Max 80 characters. |
| `lead_source` | `LeadSource` | string -> picklist | Must match active picklist value. |
| `birthdate` | `Birthdate` | string -> date | ISO 8601 date format: YYYY-MM-DD. |
| `description` | `Description` | string -> textarea | Max 32,000 characters. Truncate if necessary. |

## Contact Information

| CDM Field | Salesforce Field | Type Conversion | Notes |
|---|---|---|---|
| `email` | `Email` | string -> email | Must be valid email format. Max 80 characters. |
| `phone` | `Phone` | string -> phone | Max 40 characters. E.164 format recommended. |
| `mobile_phone` | `MobilePhone` | string -> phone | Max 40 characters. |
| `home_phone` | `HomePhone` | string -> phone | Max 40 characters. |
| `other_phone` | `OtherPhone` | string -> phone | Max 40 characters. |
| `fax` | `Fax` | string -> phone | Max 40 characters. |
| `assistant_name` | `AssistantName` | string -> string | Max 40 characters. |
| `assistant_phone` | `AssistantPhone` | string -> phone | Max 40 characters. |

## Mailing Address

The CDM uses a nested `mailing_address` object. Each sub-field must be **flattened** to a top-level Salesforce field.

| CDM Field | Salesforce Field | Type Conversion | Notes |
|---|---|---|---|
| `mailing_address.street` | `MailingStreet` | string -> textarea | Max 255 characters. Supports multi-line. |
| `mailing_address.city` | `MailingCity` | string -> string | Max 40 characters. |
| `mailing_address.state` | `MailingState` | string -> string | Max 80 characters. Must match picklist if State/Country picklists enabled. |
| `mailing_address.postal_code` | `MailingPostalCode` | string -> string | Max 20 characters. |
| `mailing_address.country` | `MailingCountry` | string -> string | Max 80 characters. Must match picklist if State/Country picklists enabled. |
| `mailing_address.latitude` | `MailingLatitude` | number -> double | Range: -90.0 to 90.0. |
| `mailing_address.longitude` | `MailingLongitude` | number -> double | Range: -180.0 to 180.0. |

## Other Address

The CDM uses a nested `other_address` object. Each sub-field must be **flattened** to a top-level Salesforce field.

| CDM Field | Salesforce Field | Type Conversion | Notes |
|---|---|---|---|
| `other_address.street` | `OtherStreet` | string -> textarea | Max 255 characters. |
| `other_address.city` | `OtherCity` | string -> string | Max 40 characters. |
| `other_address.state` | `OtherState` | string -> string | Max 80 characters. |
| `other_address.postal_code` | `OtherPostalCode` | string -> string | Max 20 characters. |
| `other_address.country` | `OtherCountry` | string -> string | Max 80 characters. |
| `other_address.latitude` | `OtherLatitude` | number -> double | Range: -90.0 to 90.0. |
| `other_address.longitude` | `OtherLongitude` | number -> double | Range: -180.0 to 180.0. |

## Communication Preferences

| CDM Field | Salesforce Field | Type Conversion | Notes |
|---|---|---|---|
| `email_opt_out` | `HasOptedOutOfEmail` | boolean -> boolean | Direct mapping. Defaults to `false`. |
| `fax_opt_out` | `HasOptedOutOfFax` | boolean -> boolean | Direct mapping. Defaults to `false`. |
| `do_not_call` | `DoNotCall` | boolean -> boolean | Direct mapping. Defaults to `false`. |

## System Fields (Read-Only -- Not Mapped)

| CDM Field | Salesforce Field | Type Conversion | Notes |
|---|---|---|---|
| `created_at` | _(skipped)_ | _(not mapped)_ | `CreatedDate` is read-only in Salesforce. Ignored on create/update. |
| `updated_at` | _(skipped)_ | _(not mapped)_ | `LastModifiedDate` is read-only in Salesforce. Ignored on create/update. |

---

## Transformation Summary

| Transformation | Description | Applicable Fields |
|---|---|---|
| `direct` | Value is passed through without modification. | Most string, boolean, and reference fields. |
| `flatten` | Extract sub-field from a nested CDM object to a top-level Salesforce field. | All address sub-fields. |
| `format_date` | Ensure date is in YYYY-MM-DD format. | `birthdate` |
| `skip` | Field is not sent to Salesforce (read-only or auto-computed). | `full_name`, `created_at`, `updated_at` |

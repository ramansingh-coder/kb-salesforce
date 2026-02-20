# Salesforce Field Types Guide

> Complete reference for all Salesforce field types, their API representations, limits, and usage notes.

---

## Field Types Overview

| Field Type | API Type | JSON Type | Max Length / Precision | Description |
|------------|----------|-----------|----------------------|-------------|
| Auto Number | string | string | Display: up to 30 chars | Auto-incrementing unique identifier |
| Formula | varies | varies | 3,900 chars (compile: 5,000) | Calculated field based on expression |
| Roll-Up Summary | varies | varies | N/A | Aggregates child records on master-detail |
| Checkbox | boolean | boolean | N/A | True/false toggle |
| Currency | currency | number | 18 digits (16.2 default) | Monetary value with currency code |
| Date | date | string | N/A | Date only (no time) |
| Date/Time | datetime | string | N/A | Date with time |
| Email | email | string | 80 characters | Email address with validation |
| Geolocation | location | object | N/A | Latitude/longitude compound |
| Number | double / int | number | 18 digits total | Numeric value |
| Percent | percent | number | 18 digits total | Percentage value |
| Phone | phone | string | 40 characters | Phone number (no format enforcement) |
| Picklist | picklist | string | 255 chars per value | Single-select dropdown |
| Multi-Select Picklist | multipicklist | string | 255 chars per value; 500 total | Multi-select (semicolon-delimited) |
| Text | string | string | 255 characters | Single-line text |
| Text Area | textarea | string | 255 characters | Multi-line text (plain) |
| Text Area (Long) | textarea | string | 131,072 characters | Large text field |
| Text Area (Rich) | textarea | string | 131,072 characters | HTML-formatted text |
| URL | url | string | 255 characters | Web address |
| Lookup | reference | string | 18-char ID | Non-cascading relationship |
| Master-Detail | reference | string | 18-char ID | Cascading delete relationship |
| External Lookup | reference | string | varies | Relationship to external object |
| Hierarchical | reference | string | 18-char ID | Self-referencing (User object only) |

---

## Detailed Field Type Reference

### Auto Number

- **API Type:** `string`
- **JSON Representation:** `"A-000123"`
- **Max Length:** Display format up to 30 characters
- **Format:** Configurable prefix/suffix with zero-padded number (e.g., `A-{0000}`)
- **Notes:**
  - Read-only; system-generated
  - Cannot be modified after creation
  - Number portion can be reset by admin
  - Used as Name field alternative for objects where auto-naming is preferred

### Formula

- **API Type:** Depends on return type (string, number, date, datetime, boolean, currency, percent)
- **JSON Representation:** Depends on return type
- **Max Length:** 3,900 characters visible; 5,000 compiled characters
- **Notes:**
  - Read-only; computed on the fly
  - Cross-object formulas can span up to 10 relationships
  - Cannot trigger workflow rules
  - Performance impact if overly complex
  - Return types: Text, Number, Percent, Currency, Date, Date/Time, Checkbox

### Roll-Up Summary

- **API Type:** Depends on summary type (double, currency, date, datetime, int)
- **JSON Representation:** Depends on summary type
- **Notes:**
  - Only available on master side of master-detail relationships
  - Operations: COUNT, SUM, MIN, MAX
  - Can include filter criteria
  - Maximum 25 roll-up summary fields per object
  - Recalculated asynchronously when child records change

### Checkbox (Boolean)

- **API Type:** `boolean`
- **JSON Representation:** `true` or `false`
- **Default:** `false`
- **Notes:**
  - Always has a value (never null)
  - In SOQL: `WHERE IsActive = true`
  - CSV import: accepts `1`/`0`, `true`/`false`, `yes`/`no`

### Currency

- **API Type:** `currency`
- **JSON Representation:** `29999.99`
- **Max Precision:** 18 digits total; default 16 integer + 2 decimal
- **Notes:**
  - Stores value in corporate currency, displays in user's currency (multi-currency orgs)
  - JSON is a plain number, not a formatted string
  - Decimal places configurable (0-6)
  - Use `CurrencyIsoCode` field for multi-currency

### Date

- **API Type:** `date`
- **JSON Representation:** `"2024-12-31"` (ISO 8601, date only)
- **Notes:**
  - No time component
  - Timezone-independent
  - In SOQL: `WHERE CloseDate = 2024-12-31`
  - Date literals: TODAY, YESTERDAY, THIS_MONTH, etc.

### Date/Time

- **API Type:** `datetime`
- **JSON Representation:** `"2024-12-31T23:59:59.000+0000"` (ISO 8601)
- **Notes:**
  - Stored in UTC; displayed in user's timezone
  - In SOQL: `WHERE CreatedDate > 2024-01-01T00:00:00Z`
  - Millisecond precision
  - System fields like CreatedDate, LastModifiedDate are datetime

### Email

- **API Type:** `email`
- **JSON Representation:** `"user@example.com"`
- **Max Length:** 80 characters
- **Notes:**
  - Basic email format validation
  - Rendered as clickable mailto: link in UI
  - Can be used as an external ID for upsert
  - Used by Email-to-Case, web-to-lead

### Geolocation

- **API Type:** `location` (compound)
- **JSON Representation:**
  ```json
  {
    "latitude": 37.7749,
    "longitude": -122.4194
  }
  ```
- **Notes:**
  - Compound field with two components: `FieldName__Latitude__s` and `FieldName__Longitude__s`
  - Latitude: -90 to 90; Longitude: -180 to 180
  - Supports DISTANCE and GEOLOCATION SOQL functions
  - Up to 6 decimal places precision

### Number

- **API Type:** `double` or `int`
- **JSON Representation:** `42` or `3.14159`
- **Max Precision:** 18 digits total (integer + decimal)
- **Notes:**
  - Decimal places: 0-6 (0 = integer)
  - Negative values allowed
  - No auto-formatting (no commas in storage)
  - Scientific notation not accepted in UI

### Percent

- **API Type:** `percent`
- **JSON Representation:** `75.5` (stored as number, displayed with %)
- **Max Precision:** 18 digits total
- **Notes:**
  - Stored as the numeric value (75.5 means 75.5%, not 0.755)
  - Displayed with % symbol in UI
  - Decimal places configurable (0-6)

### Phone

- **API Type:** `phone`
- **JSON Representation:** `"+1-415-555-0100"` or `"4155550100"`
- **Max Length:** 40 characters
- **Notes:**
  - No format enforcement; stores exactly as entered
  - Rendered as clickable tel: link in Salesforce Mobile
  - Use validation rules to enforce specific formats
  - Salesforce does NOT auto-format phone numbers

### Picklist

- **API Type:** `picklist`
- **JSON Representation:** `"Closed Won"`
- **Max Length:** 255 characters per value
- **Notes:**
  - Single select from predefined values
  - Can be restricted (admin-controlled values only) or unrestricted
  - Supports record type-based value filtering
  - Global picklist value sets allow reuse across objects
  - In SOQL: `WHERE StageName = 'Closed Won'`

### Multi-Select Picklist

- **API Type:** `multipicklist`
- **JSON Representation:** `"Value1;Value2;Value3"` (semicolon-separated)
- **Max Length:** 255 per value; up to 500 total selected values
- **Notes:**
  - Values separated by semicolons in API
  - Use INCLUDES/EXCLUDES operators in SOQL
  - `WHERE Interests__c INCLUDES ('Golf', 'Tennis')`
  - Cannot be used in ORDER BY, GROUP BY, or as filter criteria in reports (some limitations)
  - Not supported as external ID

### Text

- **API Type:** `string`
- **JSON Representation:** `"Hello World"`
- **Max Length:** 255 characters
- **Notes:**
  - Single-line text input
  - Can be set as external ID
  - Can be set as unique
  - Case-sensitive or case-insensitive uniqueness
  - Most common field type

### Text Area

- **API Type:** `textarea`
- **JSON Representation:** `"Line 1\nLine 2"`
- **Max Length:** 255 characters
- **Notes:**
  - Multi-line plain text
  - Newlines preserved
  - Displayed as multi-line input in UI
  - Cannot be used as external ID

### Text Area (Long)

- **API Type:** `textarea`
- **JSON Representation:** `"Very long text content..."`
- **Max Length:** 131,072 characters (128 KB)
- **Notes:**
  - Cannot be used in filters, ORDER BY, or GROUP BY in SOQL
  - Not indexed; not searchable via SOSL by default
  - Visible lines configurable in page layout
  - Good for descriptions, notes, large text blocks

### Text Area (Rich)

- **API Type:** `textarea`
- **JSON Representation:** `"<p>Rich <b>text</b> content</p>"`
- **Max Length:** 131,072 characters (including HTML markup)
- **Notes:**
  - Stores HTML content
  - Supports bold, italic, lists, links, images
  - Images stored as attachments; count against storage
  - HTML tags consume character limit
  - Rendered as HTML in UI; raw HTML in API

### URL

- **API Type:** `url`
- **JSON Representation:** `"https://www.example.com"`
- **Max Length:** 255 characters
- **Notes:**
  - Rendered as clickable link in UI
  - No strict URL validation (can store relative paths)
  - Protocol (http/https) not auto-added
  - Truncated in list views if too long

### Lookup Relationship

- **API Type:** `reference`
- **JSON Representation:** `"001xx000003ABCDEF"` (18-char Salesforce ID)
- **Notes:**
  - Non-cascading: deleting parent does not delete child
  - Can be optional (nullable)
  - Up to 40 lookups per object
  - Supports cross-object formula fields
  - Child record can be reparented
  - Field name suffix: `Id` (e.g., `AccountId`)

### Master-Detail Relationship

- **API Type:** `reference`
- **JSON Representation:** `"001xx000003ABCDEF"` (18-char Salesforce ID)
- **Notes:**
  - Cascading delete: deleting parent deletes all children
  - Required field (cannot be null)
  - Maximum 2 master-detail per object
  - Enables roll-up summary fields on parent
  - Child inherits parent's sharing settings
  - Cannot reparent once set (unless allow reparenting is enabled)
  - Owner field on child is hidden (controlled by parent)

### External Lookup

- **API Type:** `reference`
- **JSON Representation:** Varies (external system ID)
- **Notes:**
  - Links a child standard/custom object to a parent external object
  - Uses External ID of the external object
  - Supports Salesforce Connect (OData, custom adapters)
  - No cascade behavior

### Hierarchical Relationship

- **API Type:** `reference`
- **JSON Representation:** `"005xx000001ABCDEF"` (18-char User ID)
- **Notes:**
  - Only available on the User object
  - Self-referencing lookup
  - Used for manager hierarchy (ManagerId)
  - Supports role hierarchy logic

---

## Common Data Model (CDM) Equivalents

| Salesforce Type | CDM / Generic Equivalent | SQL Equivalent |
|----------------|--------------------------|----------------|
| string (Text) | String | VARCHAR(255) |
| textarea | String (long) | TEXT / CLOB |
| boolean | Boolean | BIT / BOOLEAN |
| int | Integer | INT |
| double | Float / Decimal | DECIMAL / FLOAT |
| currency | Decimal | DECIMAL(16,2) |
| percent | Decimal | DECIMAL(18,2) |
| date | Date | DATE |
| datetime | DateTime | TIMESTAMP |
| email | String | VARCHAR(80) |
| phone | String | VARCHAR(40) |
| url | String | VARCHAR(255) |
| picklist | Enum / String | VARCHAR(255) |
| multipicklist | String (delimited) | VARCHAR(500) |
| reference (Lookup) | Foreign Key (nullable) | FK (nullable) |
| reference (Master-Detail) | Foreign Key (cascade) | FK ON DELETE CASCADE |
| location | GeoPoint | GEOGRAPHY |
| id | String (unique) | CHAR(18) PRIMARY KEY |

---

## Field Type Selection Guide

| Use Case | Recommended Field Type |
|----------|----------------------|
| Unique identifier (auto) | Auto Number |
| Calculated value | Formula |
| Aggregate child data | Roll-Up Summary |
| Yes/No toggle | Checkbox |
| Money amounts | Currency |
| Calendar date only | Date |
| Timestamp with time | Date/Time |
| Email address | Email |
| Map coordinates | Geolocation |
| Whole or decimal numbers | Number |
| Rate or ratio | Percent |
| Phone number | Phone |
| Fixed list of choices (one) | Picklist |
| Fixed list of choices (many) | Multi-Select Picklist |
| Short text (< 255) | Text |
| Medium text with newlines | Text Area |
| Large text blocks | Text Area (Long) |
| Formatted text with HTML | Text Area (Rich) |
| Web link | URL |
| Optional relationship | Lookup |
| Required relationship with cascade | Master-Detail |
| Link to external data | External Lookup |
| User hierarchy | Hierarchical |

---

## Formatting Notes

- **Date Format (API):** Always `YYYY-MM-DD` regardless of user locale
- **DateTime Format (API):** Always `YYYY-MM-DDTHH:MM:SS.sss+0000` (UTC)
- **Currency (API):** Plain number; no currency symbol, no commas
- **Percent (API):** Plain number; no % symbol (75.5 = 75.5%)
- **Multi-Select Picklist (API):** Semicolon-separated string: `"A;B;C"`
- **Boolean (API):** `true` / `false` (lowercase)
- **Reference/ID (API):** 18-character case-insensitive ID or 15-character case-sensitive ID
- **Null Values (API):** Represented as `null` in JSON; set a field to null by passing `"FieldName": null`

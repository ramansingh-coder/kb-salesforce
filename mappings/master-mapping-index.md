# Master Mapping Index

> This document serves as the central index for all mapping files in the Salesforce knowledge base. It catalogs per-object mappings, cross-object conversion mappings, and external system integration mappings.

---

## 1. Per-Object Mapping Files

Each Salesforce object has its own mapping files located under `objects/<object>/mappings/`. These files define field-by-field mappings between Salesforce API field names and the Common Data Model (CDM).

| Object | Salesforce-to-JSON | JSON-to-Salesforce | Mapping Notes | Location |
|---|---|---|---|---|
| Account | (Pending) | (Pending) | (Pending) | `objects/account/mappings/` |
| Contact | salesforce-to-json.json | json-to-salesforce.json | -- | `objects/contact/mappings/` |
| Opportunity | salesforce-to-json.json | json-to-salesforce.json | mapping-notes.md | `objects/opportunity/mappings/` |
| Contract | salesforce-to-json.json | json-to-salesforce.json | mapping-notes.md | `objects/contract/mappings/` |
| Lead | salesforce-to-json.json | json-to-salesforce.json | -- | `objects/lead/mappings/` |
| Case | (Pending) | (Pending) | (Pending) | `objects/case/mappings/` |
| Product2 | salesforce-to-json.json | json-to-salesforce.json | salesforce-to-json.md | `objects/product2/mappings/` |
| PricebookEntry | (Pending) | (Pending) | (Pending) | `objects/pricebookentry/mappings/` |
| Order | (Pending) | (Pending) | (Pending) | `objects/order/mappings/` |
| Campaign | (Pending) | (Pending) | (Pending) | `objects/campaign/mappings/` |

---

## 2. Cross-Object Conversion Mappings

These files document field mappings when converting or creating records across Salesforce objects (e.g., Lead conversion, Order creation from Opportunity).

| Mapping | Source | Target(s) | Format | Location |
|---|---|---|---|---|
| Lead to Account + Contact + Opportunity | Lead | Account, Contact, Opportunity | JSON | `mappings/cross-object/lead-to-account-contact.json` |
| Opportunity to Order | Opportunity | Order (+ OrderItem) | JSON | `mappings/cross-object/opportunity-to-order.json` |
| Quote to Contract | Quote | Contract | JSON | `mappings/cross-object/quote-to-contract.json` |

---

## 3. External System Integration Mappings

These files document field mapping patterns between Salesforce and external systems (ERPs, CRMs, and data exchange formats).

| Integration | Format | Description | Location |
|---|---|---|---|
| Salesforce to EDI X12 | Markdown | Mapping patterns for EDI X12 transaction sets (850, 855, etc.) | `mappings/external-systems/salesforce-to-edi-x12.md` |
| Salesforce to SAP | Markdown | Mapping to SAP Customer Master, Sales Orders, Material Master, etc. | `mappings/external-systems/salesforce-to-sap.md` |
| Salesforce to NetSuite | Markdown | Mapping to NetSuite Customer, Sales Order, Items, etc. | `mappings/external-systems/salesforce-to-netsuite.md` |
| Salesforce to HubSpot | Markdown | Mapping to HubSpot Company, Contact, Deal, Ticket, etc. | `mappings/external-systems/salesforce-to-hubspot.md` |

---

## 4. Table of All Mapping Files

| File | Path | Type | Description |
|---|---|---|---|
| lead-to-account-contact.json | `mappings/cross-object/` | Cross-object | Lead conversion field mapping to Account, Contact, and Opportunity |
| opportunity-to-order.json | `mappings/cross-object/` | Cross-object | Opportunity-to-Order creation field mapping including line items |
| quote-to-contract.json | `mappings/cross-object/` | Cross-object | Quote-to-Contract creation field mapping |
| salesforce-to-edi-x12.md | `mappings/external-systems/` | External | EDI X12 segment mapping (N1, PER, PO1, 850, 855) |
| salesforce-to-sap.md | `mappings/external-systems/` | External | SAP integration (KNA1, VBAK/VBAP, MARA, KNVK) |
| salesforce-to-netsuite.md | `mappings/external-systems/` | External | NetSuite integration (Customer, Sales Order, Item, Support Case) |
| salesforce-to-hubspot.md | `mappings/external-systems/` | External | HubSpot integration (Company, Contact, Deal, Ticket, Campaign) |
| master-mapping-index.md | `mappings/` | Index | This file; central index of all mappings |

---

## 5. How to Use the Mapping Files

### Per-Object Mappings (JSON)

The per-object JSON files follow a standard structure:

```json
{
  "source": "salesforce | common-data-model",
  "target": "common-data-model | salesforce",
  "object": "ObjectName",
  "version": "1.0",
  "description": "...",
  "mappings": [
    {
      "source_field": "SalesforceFieldName",
      "target_field": "cdm_field_name",
      "direction": "bidirectional | source_to_target_only",
      "required": true | false,
      "transformation": "optional transformation type",
      "notes": "Additional context"
    }
  ]
}
```

- **source / target**: Indicates the direction of the mapping.
- **direction**: `bidirectional` means the mapping applies in both directions. `source_to_target_only` means the field is read-only in the source and should only flow one way.
- **transformation**: Optional. Indicates a data transformation is needed (e.g., `date_format_YYYY-MM-DD`, `currency_to_numeric`, `datetime_iso8601`).
- **required**: Whether the field is required for the mapping to succeed.

### Cross-Object Mappings (JSON)

Cross-object JSON files document field mappings between Salesforce objects during conversion or record creation processes:

```json
{
  "conversion": "Source to Target description",
  "description": "...",
  "source": "SourceObject",
  "target": "TargetObject" | "targets": ["Target1", "Target2"],
  "mappings": [ ... ],
  "notes": [ ... ]
}
```

- **conversion**: Human-readable name for the conversion.
- **source / target(s)**: The Salesforce objects involved.
- **mappings**: Array of field-level mappings with `source_field`, `target_field`, and optional `target_object` (for multi-target conversions) and `notes`.

### External System Mappings (Markdown)

External system mapping files are written in Markdown for readability and include:

- Field mapping tables between Salesforce fields and external system fields
- Data type and format conversion rules
- Value mapping tables (e.g., picklist-to-code conversions)
- Key differences between the systems
- Common integration patterns and middleware considerations
- Example payloads where applicable

---

## 6. Mapping File Format Reference

### Standard Field Mapping Entry (JSON)

```json
{
  "source_field": "string",
  "target_field": "string",
  "target_object": "string (optional, for multi-target)",
  "direction": "bidirectional | source_to_target_only | target_to_source_only",
  "required": "boolean",
  "transformation": "string (optional)",
  "notes": "string (optional)"
}
```

### Standard Field Mapping Entry (Markdown Table)

```
| Source Field | Target Field | Target System ID | Notes |
|---|---|---|---|
| SourceObject.FieldName | target_field_name | internal_id | Additional context |
```

### Common Transformations

| Transformation Key | Description | Example |
|---|---|---|
| `date_format_YYYY-MM-DD` | Date format: YYYY-MM-DD | 2026-01-15 |
| `datetime_iso8601` | ISO 8601 datetime with timezone | 2026-01-15T14:30:00.000Z |
| `currency_to_numeric` | Salesforce currency to plain number | $1,234.56 -> 1234.56 |
| `boolean_to_string` | Boolean to string conversion | true -> "Yes" |
| `picklist_value_map` | Picklist value requires a mapping table | "Prospecting" -> stage ID |
| `string_to_integer` | String to integer conversion | "30" -> 30 |
| `uppercase` | Convert to uppercase | "Acme Corp" -> "ACME CORP" |
| `strip_non_numeric` | Remove non-numeric characters | "(415) 555-1234" -> "4155551234" |

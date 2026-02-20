# Salesforce Knowledge Base - Data Model & Integration Reference

A comprehensive reference for Salesforce standard objects, data model documentation, and JSON-to-Salesforce / Salesforce-to-JSON field mappings. This repository serves as a single source of truth for developers, architects, and integration engineers working with the Salesforce platform.

## Repository Overview

This knowledge base provides:

- **Object Schemas** -- Detailed field-level documentation for each Salesforce standard object, including data types, constraints, and relationships.
- **Field Mappings** -- Bidirectional mapping definitions between JSON payloads and Salesforce API fields, enabling consistent integrations.
- **Common Data Model (CDM)** -- A canonical, platform-agnostic JSON schema using snake_case naming conventions for universal interoperability.
- **Validation Rules** -- Field-level validation specifications including required fields, picklist values, and format constraints.
- **API Reference** -- REST and SOAP API documentation, endpoint patterns, and usage examples.
- **Relationship Maps** -- Cross-object relationship documentation and lookup/master-detail hierarchies.

## Directory Structure

```
kb-salesforce/
├── README.md
├── CLAUDE.md
├── objects/
│   ├── account/
│   │   ├── schema/
│   │   ├── mappings/
│   │   ├── examples/
│   │   └── validations/
│   ├── contact/
│   │   ├── schema/
│   │   ├── mappings/
│   │   ├── examples/
│   │   └── validations/
│   ├── opportunity/
│   │   ├── schema/
│   │   ├── mappings/
│   │   ├── examples/
│   │   └── validations/
│   ├── contract/
│   │   ├── schema/
│   │   ├── mappings/
│   │   ├── examples/
│   │   └── validations/
│   ├── lead/
│   │   ├── schema/
│   │   ├── mappings/
│   │   ├── examples/
│   │   └── validations/
│   ├── case/
│   │   ├── schema/
│   │   ├── mappings/
│   │   ├── examples/
│   │   └── validations/
│   ├── product2/
│   │   ├── schema/
│   │   ├── mappings/
│   │   ├── examples/
│   │   └── validations/
│   ├── pricebookentry/
│   │   ├── schema/
│   │   ├── mappings/
│   │   ├── examples/
│   │   └── validations/
│   ├── order/
│   │   ├── schema/
│   │   ├── mappings/
│   │   ├── examples/
│   │   └── validations/
│   └── campaign/
│       ├── schema/
│       ├── mappings/
│       ├── examples/
│       └── validations/
├── api-reference/
│   ├── rest-api/
│   └── soap-api/
├── common-data-model/
├── relationships/
│   └── cross-object/
│   └── external-systems/
├── mappings/
│   ├── cross-object/
│   └── external-systems/
├── terminologies/
│   └── picklist-values/
├── derived/
│   ├── cheat-sheets/
│   ├── integration-guides/
│   ├── migration-guides/
│   └── quick-reference/
│       ├── per-object/
│       └── per-operation/
└── workflows/
```

## Object Coverage

| Object | API Name | Description | Status |
|---|---|---|---|
| Account | `Account` | Companies, organizations, or individuals involved in business activities such as customers, partners, and competitors. | Complete |
| Contact | `Contact` | Individuals associated with accounts -- people you do business with, track, and manage as potential or existing customers. | Complete |
| Opportunity | `Opportunity` | Potential revenue-generating events or sales deals tracked through a sales pipeline with stages and close dates. | Complete |
| Contract | `Contract` | Written agreements between parties, typically linked to an account, with defined terms, start/end dates, and status tracking. | Complete |
| Lead | `Lead` | Prospective customers or potential deals that have not yet been qualified and converted into accounts, contacts, or opportunities. | Complete |
| Case | `Case` | Customer issues, questions, or feedback submitted for resolution, tracked from creation through closure. | Complete |
| Product2 | `Product2` | Items or services that a company sells to customers, serving as the product catalog with descriptions, codes, and activity status. | Complete |
| PriceBookEntry | `PricebookEntry` | Entries linking a product to a price book with a specific unit price, enabling multi-currency and multi-tier pricing. | Complete |
| Order | `Order` | Agreements between a company and a customer to provide products or services at defined quantities and prices. | Complete |
| Campaign | `Campaign` | Marketing initiatives such as advertisements, emails, seminars, or events used to generate leads and track ROI. | Complete |

## Using the Mappings

Each object directory under `objects/` contains a `mappings/` folder with bidirectional mapping files:

### JSON-to-Salesforce (`json-to-salesforce.json`)

Defines how incoming JSON payloads map to Salesforce API fields. Use this when **writing data into Salesforce** via the REST or SOAP API.

```json
{
  "source": "json",
  "target": "salesforce",
  "object": "Account",
  "mappings": [
    {
      "source_field": "company_name",
      "target_field": "Name",
      "source_type": "string",
      "target_type": "string",
      "required": true,
      "transformation": null
    }
  ]
}
```

### Salesforce-to-JSON (`salesforce-to-json.json`)

Defines how Salesforce records map to outgoing JSON payloads. Use this when **reading data from Salesforce** and normalizing it for downstream consumers.

```json
{
  "source": "salesforce",
  "target": "json",
  "object": "Account",
  "mappings": [
    {
      "source_field": "Name",
      "target_field": "company_name",
      "source_type": "string",
      "target_type": "string",
      "required": true,
      "transformation": null
    }
  ]
}
```

### CDM Schema Files

CDM (Common Data Model) files define the canonical JSON structure. They live in `common-data-model/` and use snake_case field names that are platform-agnostic. Use CDM schemas as the contract between systems when Salesforce is one of many possible backends.

## Common Data Model

The Common Data Model (CDM) provides a canonical, universal JSON schema that is independent of any single platform. The CDM acts as the neutral interchange format when integrating Salesforce with other systems.

### Design Principles

- **snake_case naming** -- All field names use snake_case (e.g., `account_id`, `billing_city`, `annual_revenue`) rather than any vendor-specific convention.
- **Platform-agnostic types** -- Data types are described generically (`string`, `number`, `boolean`, `date`, `datetime`, `array`, `object`) without Salesforce-specific type names.
- **Self-documenting** -- Each field includes a human-readable description and explicit nullability/required markers.
- **Bidirectional** -- Every CDM field has a defined mapping to and from each supported platform (Salesforce, in this repository).

### Workflow

```
External System  --->  CDM (canonical JSON)  --->  Salesforce
                                                  (via json-to-salesforce mapping)

Salesforce       --->  CDM (canonical JSON)  --->  External System
                                                  (via salesforce-to-json mapping)
```

## API Reference

The `api-reference/` directory contains documentation for interacting with the Salesforce platform APIs:

- **`rest-api/`** -- REST API endpoint patterns, authentication flows, request/response formats, query (SOQL) usage, and composite API documentation.
- **`soap-api/`** -- SOAP API WSDL references, session management, and bulk operation patterns.

## Salesforce Documentation Links

- [Object Reference](https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/) -- Official Salesforce standard object and field reference.
- [REST API Guide](https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/) -- REST API developer guide covering endpoints, authentication, and SOQL.
- [SOAP API Guide](https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/) -- SOAP API developer guide covering WSDL, session management, and data operations.

## Contributing

### General Guidelines

1. **One object per directory** -- All files related to a Salesforce object live under `objects/<object-name>/`.
2. **Follow existing structure** -- Every object directory must contain `schema/`, `mappings/`, `examples/`, and `validations/` subdirectories.
3. **Keep mappings in sync** -- When updating `json-to-salesforce.json`, always update `salesforce-to-json.json` to match, and vice versa.
4. **Document picklist values** -- Include both the API value and the display label for all picklist fields.
5. **Mark required fields** -- Required fields must be flagged in both the schema and the validation files.

### Conventions

- **Directories**: lowercase, kebab-case for multi-word names (e.g., `api-reference`, `quick-reference`).
- **Object directories**: lowercase Salesforce API name (e.g., `account`, `contact`, `product2`, `pricebookentry`).
- **JSON files**: kebab-case (e.g., `json-to-salesforce.json`, `field-schema.json`).
- **Markdown files**: kebab-case (e.g., `data-types.md`, `api-limits.md`).
- **Salesforce field names**: PascalCase as defined by the Salesforce API (e.g., `AccountId`, `BillingCity`, `IsActive`).
- **CDM field names**: snake_case (e.g., `account_id`, `billing_city`, `is_active`).

### Commit Message Format

```
<type>(<scope>): <description>
```

**Types**: `feat`, `docs`, `fix`

**Scopes**: `sf-account`, `sf-contact`, `sf-opportunity`, `sf-contract`, `sf-lead`, `sf-case`, `sf-product`, `sf-pricebook`, `sf-order`, `sf-campaign`, `sf-relationships`, `sf-cdm`, `sf-api`, `sf-terms`, `sf`

**Examples**:

```
feat(sf-account): add Account schema, mappings, and examples
docs(sf-api): add REST API authentication guide
fix(sf-contact): correct MailingState field type in schema
```

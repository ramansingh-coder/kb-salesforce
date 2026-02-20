# CLAUDE.md

## Project Context

Salesforce Knowledge Base -- comprehensive reference for Salesforce standard objects, data models, and integration mappings. This repository documents 10 Salesforce standard objects with full schemas, bidirectional JSON field mappings, validation rules, and a Common Data Model (CDM) for platform-agnostic integrations.

## File Organization

Each Salesforce object has its own directory under `objects/` with a consistent internal structure:

```
objects/<object-name>/
├── schema/          # Field definitions, data types, relationships, and constraints
├── mappings/        # json-to-salesforce.json and salesforce-to-json.json mapping files
├── examples/        # Sample JSON payloads and SOQL query examples
└── validations/     # Required field lists, picklist values, format rules, and validation logic
```

### Top-Level Directories

- `objects/` -- Per-object schema, mappings, examples, and validations
- `api-reference/` -- REST API (`rest-api/`) and SOAP API (`soap-api/`) documentation
- `common-data-model/` -- Canonical CDM JSON schemas (platform-agnostic, snake_case)
- `relationships/` -- Cross-object (`cross-object/`) and external system (`external-systems/`) relationship maps
- `mappings/` -- Cross-object and external-system-level mapping files
- `terminologies/` -- Glossary and picklist value definitions (`picklist-values/`)
- `derived/` -- Generated/derived artifacts: cheat sheets, integration guides, migration guides, quick references
- `workflows/` -- Workflow and process documentation

## Mapping File Format Specifications

### json-to-salesforce.json

Used when writing data **into** Salesforce. Each file defines the source as `"json"` and the target as `"salesforce"`.

```json
{
  "source": "json",
  "target": "salesforce",
  "object": "<SalesforceObjectAPIName>",
  "mappings": [
    {
      "source_field": "<snake_case_cdm_field>",
      "target_field": "<PascalCaseSalesforceField>",
      "source_type": "<string|number|boolean|date|datetime|array|object>",
      "target_type": "<Salesforce field type: string, double, boolean, date, datetime, reference, picklist, etc.>",
      "required": true,
      "transformation": null
    }
  ]
}
```

- `source_field` -- The CDM / JSON field name in snake_case.
- `target_field` -- The Salesforce API field name in PascalCase.
- `source_type` -- Generic data type of the source field.
- `target_type` -- Salesforce-specific data type of the target field.
- `required` -- Whether the field is required for a create operation.
- `transformation` -- Transformation rule to apply during mapping (e.g., `"uppercase"`, `"date_format:YYYY-MM-DD"`, or `null` for direct copy).

### salesforce-to-json.json

Used when reading data **from** Salesforce. The reverse of `json-to-salesforce.json`. Each file defines the source as `"salesforce"` and the target as `"json"`.

```json
{
  "source": "salesforce",
  "target": "json",
  "object": "<SalesforceObjectAPIName>",
  "mappings": [
    {
      "source_field": "<PascalCaseSalesforceField>",
      "target_field": "<snake_case_cdm_field>",
      "source_type": "<Salesforce field type>",
      "target_type": "<string|number|boolean|date|datetime|array|object>",
      "required": true,
      "transformation": null
    }
  ]
}
```

### CDM Schemas

CDM (Common Data Model) schemas live in `common-data-model/` and define the canonical, platform-agnostic JSON structure. All field names use snake_case generic naming (e.g., `account_id` not `AccountId`, `billing_city` not `BillingCity`). Types are platform-agnostic (`string`, `number`, `boolean`, `date`, `datetime`, `array`, `object`).

## Naming Conventions

- **Directories**: lowercase, kebab-case for multi-word names (e.g., `api-reference`, `quick-reference`, `cross-object`).
- **Object directories**: lowercase Salesforce API name, no hyphens (e.g., `account`, `contact`, `product2`, `pricebookentry`).
- **JSON files**: kebab-case (e.g., `json-to-salesforce.json`, `salesforce-to-json.json`, `field-schema.json`).
- **Markdown files**: kebab-case (e.g., `data-types.md`, `api-limits.md`, `query-examples.md`).

## Commit Message Format

```
<type>(<scope>): <description>
```

### Types

- `feat` -- New content (schemas, mappings, examples, new object coverage)
- `docs` -- Documentation updates (README, guides, references)
- `fix` -- Corrections to existing content (wrong types, missing fields, broken mappings)

### Scopes

| Scope | Usage |
|---|---|
| `sf-account` | Account object files |
| `sf-contact` | Contact object files |
| `sf-opportunity` | Opportunity object files |
| `sf-contract` | Contract object files |
| `sf-lead` | Lead object files |
| `sf-case` | Case object files |
| `sf-product` | Product2 object files |
| `sf-pricebook` | PricebookEntry object files |
| `sf-order` | Order object files |
| `sf-campaign` | Campaign object files |
| `sf-relationships` | Cross-object relationship files |
| `sf-cdm` | Common Data Model schemas |
| `sf-api` | API reference documentation |
| `sf-terms` | Terminology and picklist value files |
| `sf` | Repo-wide changes (README, CLAUDE.md, top-level config) |

### Examples

```
feat(sf-account): add Account schema, mappings, and examples
docs(sf-api): add REST API authentication guide
fix(sf-contact): correct MailingState field type in schema
feat(sf-cdm): add canonical Account CDM schema
docs(sf): update README with object coverage table
```

## Key Patterns

- **Salesforce field API names always use PascalCase** (e.g., `AccountId`, `BillingCity`, `IsActive`, `StageName`, `OwnerId`). Never convert these to any other casing in schema or mapping target fields.
- **CDM field names always use snake_case** (e.g., `account_id`, `billing_city`, `is_active`, `stage_name`, `owner_id`). Never use PascalCase or camelCase in CDM schemas.
- **Picklist values must include both the API value and the human-readable label** in validation and terminology files. Example:
  ```json
  {
    "api_value": "Prospecting",
    "label": "Prospecting"
  }
  ```
- **Required fields must be marked in both the schema and validation files.** If a field is required for a Salesforce create operation, it must have `"required": true` in the schema and appear in the validations required-fields list.
- **Relationship fields** (lookups and master-detail) should document the related object API name, the relationship name, and whether the relationship is required or optional.
- **All JSON files must be valid JSON.** Use consistent 2-space indentation.
- **All mapping pairs must stay in sync.** When a field is added to `json-to-salesforce.json`, the corresponding reverse entry must be added to `salesforce-to-json.json`.

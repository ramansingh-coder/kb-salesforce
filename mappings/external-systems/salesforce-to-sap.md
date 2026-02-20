# Salesforce to SAP Integration Mapping

> This document describes common field mapping patterns between Salesforce CRM objects and SAP ERP modules. SAP uses different data structures, naming conventions, and business logic, so integration requires careful transformation and validation.

---

## 1. Account to SAP Business Partner / Customer Master (KNA1)

Salesforce Account maps to the SAP Customer Master, which is spread across multiple tables in SAP: KNA1 (General Data), KNB1 (Company Code Data), and KNVV (Sales Area Data).

### General Data (KNA1)

| Salesforce Field | SAP Field | SAP Table | SAP Description | Notes |
|---|---|---|---|---|
| Account.Name | NAME1 | KNA1 | Customer Name 1 | Max 35 chars. If Account.Name exceeds 35, overflow into NAME2. |
| Account.Name (overflow) | NAME2 | KNA1 | Customer Name 2 | Characters 36-70 of the name |
| Account.BillingStreet | STRAS | KNA1 | Street Address | Max 35 chars |
| Account.BillingCity | ORT01 | KNA1 | City | Max 35 chars |
| Account.BillingState | REGIO | KNA1 | Region/State | ISO 3166-2 subdivision code |
| Account.BillingPostalCode | PSTLZ | KNA1 | Postal Code | Max 10 chars |
| Account.BillingCountry | LAND1 | KNA1 | Country Key | ISO 3166-1 alpha-2 (e.g., "US", "DE") |
| Account.Phone | TELF1 | KNA1 | Telephone 1 | Max 16 chars, digits and formatting |
| Account.Fax | TELFX | KNA1 | Fax Number | Max 31 chars |
| Account.Website | (Custom) | KNA1 | (No standard field) | Use ADRC (Address Management) or custom |
| Account.Industry | BRSCH | KNA1 | Industry Sector | SAP industry codes differ; requires mapping table |
| Account.AccountNumber | KUNNR | KNA1 | Customer Number | SAP customer number, max 10 chars, often zero-padded |
| Account.DunsNumber | (Custom) | KNA1 | DUNS Number | Not standard in KNA1; use custom field or ADRC |
| Account.AnnualRevenue | (Custom) | (Custom) | Annual Revenue | No standard SAP equivalent; use customer classification |
| Account.NumberOfEmployees | (Custom) | (Custom) | Employee Count | No standard SAP equivalent |

### Company Code Data (KNB1)

| Salesforce Field | SAP Field | SAP Table | Notes |
|---|---|---|---|
| Account.CurrencyIsoCode | WAERS | KNB1 | Reconciliation account currency |
| Account.PaymentTerms__c (custom) | ZTERM | KNB1 | Payment terms key (e.g., "NT30") |
| (Derived) | BUKRS | KNB1 | Company code -- determined by org/business rules |
| (Derived) | AKONT | KNB1 | Reconciliation account -- determined by account group |

### Sales Area Data (KNVV)

| Salesforce Field | SAP Field | SAP Table | Notes |
|---|---|---|---|
| (Derived from Account) | VKORG | KNVV | Sales organization |
| (Derived from Account) | VTWEG | KNVV | Distribution channel |
| (Derived from Account) | SPART | KNVV | Division |
| Account.CurrencyIsoCode | WAERS | KNVV | Order currency |

---

## 2. Contact to SAP Contact Person

SAP Contact Persons are stored in the KNVK table and are linked to a Customer Master record.

| Salesforce Field | SAP Field | SAP Table | Notes |
|---|---|---|---|
| Contact.Salutation | NAMEV_V (prefix) | KNVK | Mapped via SAP title key table |
| Contact.FirstName | NAMEV | KNVK | First name, max 35 chars |
| Contact.LastName | NAME1 | KNVK | Last name, max 35 chars |
| Contact.Title | PAFKT | KNVK | Function code (SAP uses codes, not free text). Requires mapping table. |
| Contact.Phone | TELF1 | KNVK | Telephone, max 16 chars |
| Contact.Email | SMTP_ADDR | ADR6 | Email stored in address management table |
| Contact.Fax | TELFX | KNVK | Fax number |
| Contact.Department | APTS | KNVK | Department (SAP department key) |
| Contact.AccountId | KUNNR | KNVK | Link to parent Customer Master |

---

## 3. Opportunity to SAP Inquiry/Quotation

Salesforce Opportunity maps to SAP Sales Documents (VA01 for Inquiry, VA21 for Quotation) stored in VBAK (header) and VBAP (items).

### Header Level (VBAK)

| Salesforce Field | SAP Field | SAP Table | Notes |
|---|---|---|---|
| Opportunity.AccountId | KUNNR | VBAK (via partner) | Sold-to party (AG partner function) |
| Opportunity.CloseDate | BSTDK | VBAK | Customer expected order date |
| Opportunity.CurrencyIsoCode | WAERK | VBAK | Document currency |
| Opportunity.Description | (Text object) | STXH/STXL | SAP uses text objects, not a single field |
| Opportunity.Amount | NETWR | VBAK | Net value (calculated, not directly set) |
| (Derived) | AUART | VBAK | Sales document type: "AF" (Inquiry) or "AG" (Quotation) |
| (Derived) | VKORG | VBAK | Sales organization |
| (Derived) | VTWEG | VBAK | Distribution channel |
| (Derived) | SPART | VBAK | Division |

### Item Level (VBAP)

| Salesforce Field | SAP Field | SAP Table | Notes |
|---|---|---|---|
| OpportunityLineItem.Product2.ProductCode | MATNR | VBAP | Material number (must exist in SAP Material Master) |
| OpportunityLineItem.Quantity | KWMENG | VBAP | Order quantity |
| OpportunityLineItem.UnitPrice | (Condition) | KONV | Pricing is handled via condition records, not a flat unit price |
| OpportunityLineItem.Description | (Text object) | STXH/STXL | Item text |

---

## 4. Order to SAP Sales Order (VA01)

Salesforce Order maps to the SAP Sales Order, stored primarily in VBAK (header) and VBAP (item) tables.

### Header Level (VBAK)

| Salesforce Field | SAP Field | SAP Table | Notes |
|---|---|---|---|
| Order.OrderNumber | BSTNK | VBAK | Customer PO number (reference to SF order) |
| Order.AccountId | KUNNR | VBAK (via partner) | Sold-to party |
| Order.EffectiveDate | BSTDK | VBAK | Document date / PO date |
| Order.EndDate | (Custom) | VBAK | No direct standard mapping; use VEDA (contract dates) if applicable |
| Order.PoNumber | BSTNK | VBAK | Customer reference / PO number |
| Order.Description | (Text object) | STXH/STXL | Header text via SAP text management |
| Order.Status | (Derived) | VBUK | Document status; SAP uses a multi-field status model |
| Order.BillingStreet | STRAS | VBADR/KNA1 | Billing address override (if different from master) |
| Order.ShippingStreet | STRAS | VBPA/ADRC | Ship-to address (via partner function "WE") |
| (Derived) | AUART | VBAK | Order type: typically "TA" (Standard Order) |

### Item Level (VBAP)

| Salesforce Field | SAP Field | SAP Table | Notes |
|---|---|---|---|
| OrderItem.Product2.ProductCode | MATNR | VBAP | Material number |
| OrderItem.Quantity | KWMENG | VBAP | Target quantity |
| OrderItem.UnitPrice | (Condition) | KONV | Mapped via pricing condition PR00 |
| OrderItem.Description | (Text object) | STXH/STXL | Item text |
| OrderItem.ServiceDate | EDATU | VBEP | Schedule line delivery date |

---

## 5. Product to SAP Material Master (MARA)

Salesforce Product2 maps to the SAP Material Master, which spans multiple tables: MARA (General), MAKT (Descriptions), MARC (Plant Data), and MVKE (Sales Data).

| Salesforce Field | SAP Field | SAP Table | Notes |
|---|---|---|---|
| Product2.ProductCode | MATNR | MARA | Material number, max 18 chars (40 in S/4HANA) |
| Product2.Name | MAKTX | MAKT | Material description, max 40 chars, language-dependent |
| Product2.Description | (Long text) | STXH/STXL | Material long text |
| Product2.Family | MATKL | MARA | Material group (requires mapping table) |
| Product2.StockKeepingUnit | (Custom or EAN) | MARM/MEAN | Mapped to EAN/UPC in unit of measure tables |
| Product2.IsActive | LVORM | MARA | Deletion flag (inverse logic: IsActive=true -> LVORM=blank) |
| PricebookEntry.UnitPrice | KBETR | KONP | Condition rate in pricing condition table |
| (Derived) | MTART | MARA | Material type (e.g., "FERT" = Finished Good, "DIEN" = Service) |
| (Derived) | MEINS | MARA | Base unit of measure (e.g., "EA", "KG") |

---

## 6. Contract to SAP Contract

Salesforce Contract maps to SAP Contract documents (document type "CQ" or "WK") stored in VBAK/VBAP and VEDA (contract dates).

| Salesforce Field | SAP Field | SAP Table | Notes |
|---|---|---|---|
| Contract.AccountId | KUNNR | VBAK (via partner) | Sold-to party |
| Contract.ContractNumber | BSTNK | VBAK | External reference number |
| Contract.StartDate | VBEGDAT | VEDA | Contract start date |
| Contract.EndDate | VENDDAT | VEDA | Contract end date |
| Contract.ContractTerm | (Calculated) | VEDA | Derived from VBEGDAT and VENDDAT |
| Contract.Status | (Derived) | VBUK/JEST | SAP uses complex status management |
| Contract.Description | (Text object) | STXH/STXL | Contract header text |
| Contract.SpecialTerms | (Text object) | STXH/STXL | Additional text object |
| (Derived) | AUART | VBAK | Contract document type: "CQ" (Quantity), "WK" (Value) |

---

## 7. Key Differences Between Salesforce and SAP

### Data Types and Formats

| Aspect | Salesforce | SAP | Resolution |
|---|---|---|---|
| IDs | 18-char alphanumeric | Numeric, zero-padded (e.g., 10 digits) | Maintain cross-reference table |
| Dates | YYYY-MM-DD or ISO 8601 datetime | YYYYMMDD (internal) or SAP date format | Convert format; handle timezone |
| Currency | Single amount field | Amount + currency code + exchange rate | Map CurrencyIsoCode separately; SAP may recalculate |
| Addresses | Flat fields on object | Central address management (ADRC) | Map to ADRC or inline address fields depending on context |
| Picklists | String values | Numeric or short codes | Maintain value mapping tables |
| Text | Single textarea fields | Text objects (STXH/STXL) with text types/IDs | Use SAP text management APIs (READ_TEXT / SAVE_TEXT) |
| Status | Single picklist field | Multi-field status model (user status + system status) | Map SF status to SAP status profile |

### Required Fields in SAP (Not in Salesforce)

| SAP Required Field | Description | Resolution |
|---|---|---|
| BUKRS (Company Code) | Company code for accounting | Derive from Salesforce org, business unit, or custom field |
| VKORG (Sales Org) | Sales organization | Derive from Account territory, owner, or custom field |
| VTWEG (Distribution Channel) | Distribution channel | Derive from business rules or custom field |
| SPART (Division) | Product division | Derive from Product.Family or custom field |
| AUART (Document Type) | Sales document type | Derive from Opportunity.Type, Order.Type, or business rules |
| MEINS (Base UOM) | Base unit of measure | Custom field on Product2 or default to "EA" |

### ID Management

- **External IDs**: Use Salesforce External ID fields to store SAP customer/material numbers on Account and Product2 objects.
- **SAP External IDs**: Configure SAP to accept Salesforce IDs as external references (BSTNK, IHREZ fields).
- **Cross-Reference Object**: Create a custom Salesforce object or use middleware mapping tables to track ID relationships between systems.

---

## 8. Middleware Patterns

### MuleSoft (Anypoint Platform)

- Use the **MuleSoft SAP Connector** for RFC/BAPI/IDoc communication.
- Common BAPIs for integration:
  - `BAPI_CUSTOMER_CREATEFROMDATA1` -- Create customer
  - `BAPI_SALESORDER_CREATEFROMDAT2` -- Create sales order
  - `BAPI_MATERIAL_GETLIST` -- Read materials
  - `SD_SALESDOCUMENT_CREATE` -- Create sales documents
- DataWeave transformations handle Salesforce JSON to SAP XML/BAPI structure conversion.

### Dell Boomi

- Use the **Boomi SAP Connector** for RFC and IDoc integration.
- Map profiles define field-level transformations.
- Built-in caching for SAP code/value lookups (e.g., industry codes, regions).
- Process routes handle conditional logic (create vs. update based on existence check).

### SAP Cloud Platform Integration (CPI) / Integration Suite

- Native SAP integration with prebuilt iFlows for Salesforce.
- Uses OData or REST APIs on the Salesforce side and RFC/IDoc/OData on the SAP side.
- Prebuilt content packages available for Account-Customer, Contact, and Opportunity sync.
- Groovy scripting for custom transformation logic.

### Common Middleware Architecture

```
Salesforce                    Middleware                         SAP
  |                              |                               |
  |-- Platform Event/CDC ------->|                               |
  |                              |-- Transform (JSON to BAPI) -->|
  |                              |-- Call BAPI/RFC ------------->|
  |                              |<-- Response + SAP ID ---------|
  |<-- Update External ID ------|                               |
  |                              |                               |
  |                              |<-- IDoc (outbound) ----------|
  |                              |-- Transform (IDoc to JSON) --|
  |<-- Create/Update record ----|                               |
```

---

## 9. Common Transformation Rules

### Name Splitting (SAP 35-char limit)

```
IF length(Account.Name) > 35 THEN
  NAME1 = substring(Account.Name, 0, 35)
  NAME2 = substring(Account.Name, 35, 70)
ELSE
  NAME1 = Account.Name
  NAME2 = ""
```

### Customer Number Formatting

```
SAP KUNNR = leftPad(Account.SAP_Customer_Number__c, 10, "0")
Example: "12345" -> "0000012345"
```

### Date Format Conversion

```
Salesforce: "2026-01-15" (YYYY-MM-DD)
SAP:        "20260115"   (YYYYMMDD)
Conversion: remove hyphens
```

### Industry Code Mapping (Example)

| Salesforce Industry | SAP Industry Code (BRSCH) | SAP Description |
|---|---|---|
| Technology | 0003 | IT Services |
| Manufacturing | 0001 | Industrial |
| Healthcare | 0010 | Healthcare |
| Finance | 0007 | Banking/Insurance |
| Retail | 0005 | Retail |
| Energy | 0008 | Energy/Utilities |

### Pricing Condition Mapping

SAP pricing uses condition technique (condition type, condition table, access sequence). Salesforce UnitPrice must be mapped to a pricing condition record:

```
Condition Type: PR00 (Price)
KONV-KBETR = OrderItem.UnitPrice
KONV-WAERS = Order.CurrencyIsoCode
KONV-KPEIN = 1 (pricing unit)
KONV-KMEIN = "EA" (unit of measure)
```

### Status Mapping

| Salesforce Status | SAP User Status | SAP System Status |
|---|---|---|
| Draft | E0001 (Created) | I0001 (Open) |
| Activated | E0002 (Released) | I0002 (Released) |
| Closed Won | E0003 (Completed) | I0009 (Completed) |
| Closed Lost | E0004 (Rejected) | I0010 (Rejected) |

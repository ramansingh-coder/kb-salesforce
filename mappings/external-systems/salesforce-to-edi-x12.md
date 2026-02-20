# Salesforce to EDI X12 Mapping Patterns

> This document describes common mapping patterns between Salesforce objects and EDI X12 transaction sets. EDI X12 is a standards-based format for electronic business document exchange, widely used in supply chain, healthcare, and financial industries.

---

## 1. Overview of EDI X12 Format

EDI X12 documents are composed of hierarchical segments, each identified by a 2-3 character segment identifier. Data elements within segments are separated by delimiters (commonly `*` for element separator and `~` for segment terminator).

### Structure Hierarchy

```
ISA  (Interchange Control Header)
  GS  (Functional Group Header)
    ST  (Transaction Set Header)
      ... transaction-specific segments ...
    SE  (Transaction Set Trailer)
  GE  (Functional Group Trailer)
IEA  (Interchange Control Trailer)
```

### Common Transaction Sets

| Transaction Set | Name | Salesforce Equivalent |
|---|---|---|
| 850 | Purchase Order | Order (outbound) |
| 855 | Purchase Order Acknowledgment | Order (confirmation) |
| 810 | Invoice | Invoice / Custom Object |
| 856 | Advance Ship Notice | Shipment / Custom Object |
| 846 | Inventory Inquiry/Advice | Product2 / Inventory |
| 997 | Functional Acknowledgment | (System-level, no SF object) |

---

## 2. Account to Trading Partner (N1 Segment)

The N1 segment identifies a party (organization) within an EDI transaction. Salesforce Account fields map to various N1 loop segments.

### N1 Loop Segments

| EDI Segment | Element | Salesforce Field | Notes |
|---|---|---|---|
| N1-01 | Entity Identifier Code | (Derived) | `BY` = Buyer, `SE` = Seller, `ST` = Ship To, `BT` = Bill To |
| N1-02 | Name | Account.Name | Max 60 characters in EDI |
| N1-03 | Identification Code Qualifier | (Derived) | `01` = DUNS, `92` = Custom |
| N1-04 | Identification Code | Account.DunsNumber or Account.AccountNumber | DUNS preferred for B2B |
| N3-01 | Address Line 1 | Account.BillingStreet | First line of street address |
| N3-02 | Address Line 2 | Account.BillingStreet | Second line (if multi-line) |
| N4-01 | City Name | Account.BillingCity | Max 30 characters |
| N4-02 | State/Province Code | Account.BillingState | 2-character code required |
| N4-03 | Postal Code | Account.BillingPostalCode | ZIP or ZIP+4 format |
| N4-04 | Country Code | Account.BillingCountry | ISO 3166-1 alpha-2 or alpha-3 |

### Transformation Notes

- **Street Address Splitting**: Salesforce stores the full street in a single textarea field. EDI N3 supports two lines (N3-01, N3-02). Split on newline or at max length (55 characters per line).
- **State Code Normalization**: Salesforce may store full state names. Convert to 2-character ISO 3166-2 codes for EDI (e.g., "California" -> "CA").
- **Country Code Normalization**: Convert full country names to ISO codes (e.g., "United States" -> "US").
- **DUNS Number**: If `Account.DunsNumber` is populated, use N1-03 = `01` (DUNS). Otherwise, use N1-03 = `92` (custom) with `Account.AccountNumber`.

---

## 3. Contact to Contact Information (PER Segment)

The PER segment provides contact information within an EDI transaction.

| EDI Segment | Element | Salesforce Field | Notes |
|---|---|---|---|
| PER-01 | Contact Function Code | (Derived) | `BD` = Buyer, `CN` = General Contact, `IC` = Information Contact |
| PER-02 | Name | Contact.Name | Full name, max 60 characters |
| PER-03 | Communication Number Qualifier | (Derived) | `TE` = Telephone, `FX` = Fax, `EM` = Email |
| PER-04 | Communication Number | Contact.Phone | Primary phone |
| PER-05 | Communication Number Qualifier | (Derived) | `FX` for fax |
| PER-06 | Communication Number | Contact.Fax | Fax number |
| PER-07 | Communication Number Qualifier | (Derived) | `EM` for email |
| PER-08 | Communication Number | Contact.Email | Email address |

### Transformation Notes

- **Phone Formatting**: Strip all non-numeric characters from Salesforce phone fields. EDI expects digits only (e.g., "4155551234", not "(415) 555-1234").
- **Multiple Contacts**: EDI supports multiple PER segments per N1 loop. Map primary Contact and any additional Contacts from the Account's ContactRoles.
- **Name Formatting**: EDI PER-02 expects a single name string. Use `Contact.FirstName + " " + Contact.LastName`.

---

## 4. Order to Purchase Order (850)

The 850 transaction set represents a Purchase Order. This maps from a Salesforce Order (with OrderItems) to an outbound EDI 850.

### Header-Level Mapping

| EDI Segment | Element | Salesforce Field | Notes |
|---|---|---|---|
| BEG-01 | Transaction Set Purpose Code | (Derived) | `00` = Original, `05` = Replace |
| BEG-02 | Purchase Order Type Code | Order.Type | Map: "New" -> `NE`, "Renewal" -> `RL` |
| BEG-03 | Purchase Order Number | Order.OrderNumber | Unique identifier |
| BEG-05 | Date | Order.EffectiveDate | Format: YYYYMMDD |
| REF-01 | Reference Identification Qualifier | (Derived) | `CO` = Customer Order Number |
| REF-02 | Reference Identification | Order.PoNumber | Customer PO reference |
| DTM-01 | Date/Time Qualifier | (Derived) | `002` = Delivery Requested |
| DTM-02 | Date | Order.EndDate | Format: YYYYMMDD |

### Line Item Mapping (PO1 Loop)

| EDI Segment | Element | Salesforce Field | Notes |
|---|---|---|---|
| PO1-01 | Assigned Identification | OrderItem.OrderItemNumber | Line sequence number |
| PO1-02 | Quantity Ordered | OrderItem.Quantity | Numeric quantity |
| PO1-03 | Unit of Measure | (Derived or custom field) | `EA` = Each, `CA` = Case, etc. |
| PO1-04 | Unit Price | OrderItem.UnitPrice | Decimal price |
| PO1-06 | Product ID Qualifier | (Derived) | `VP` = Vendor Part, `BP` = Buyer Part, `UP` = UPC |
| PO1-07 | Product ID | Product2.ProductCode | Primary product identifier |
| PID-05 | Description | Product2.Name or OrderItem.Description | Product description, max 80 chars |

### Example 850 Output

```
ST*850*0001~
BEG*00*NE*00000123**20260115~
REF*CO*PO-2026-0456~
N1*BY*Acme Corporation*01*123456789~
N3*100 Main Street~
N4*San Francisco*CA*94105*US~
PO1*1*10*EA*29.99**VP*PROD-001~
PID*F****Widget Pro 3000~
PO1*2*5*EA*49.99**VP*PROD-002~
PID*F****Enterprise Module~
CTT*2~
SE*12*0001~
```

---

## 5. Order to Order Acknowledgment (855)

The 855 transaction set acknowledges receipt of a Purchase Order and communicates acceptance, rejection, or changes.

### Header-Level Mapping

| EDI Segment | Element | Salesforce Field | Notes |
|---|---|---|---|
| BAK-01 | Transaction Set Purpose Code | (Derived) | `00` = Original, `01` = Cancellation |
| BAK-02 | Acknowledgment Type | (Derived from Order.Status) | `AC` = Accepted, `RJ` = Rejected, `AD` = Accepted with Changes |
| BAK-03 | Purchase Order Number | Order.PoNumber | References the original PO |
| BAK-04 | Date | Order.LastModifiedDate | Acknowledgment date, format: YYYYMMDD |
| BAK-08 | Seller Order Number | Order.OrderNumber | Internal order reference |

### Line Item Acknowledgment (ACK Loop)

| EDI Segment | Element | Salesforce Field | Notes |
|---|---|---|---|
| ACK-01 | Line Item Status Code | (Derived) | `IA` = Accepted, `IR` = Rejected, `IC` = Changed |
| ACK-02 | Quantity | OrderItem.Quantity | Acknowledged quantity |
| ACK-03 | Unit of Measure | (Derived or custom field) | Must match 850 UOM |
| ACK-04 | Date/Time Qualifier | (Derived) | `068` = Estimated Delivery |
| ACK-05 | Date | (Custom field) | Expected delivery date, format: YYYYMMDD |

---

## 6. Product to Item Identification (LIN Segment)

The LIN segment provides product identification using various coding systems.

| EDI Segment | Element | Salesforce Field | Notes |
|---|---|---|---|
| LIN-01 | Assigned Identification | (Line sequence) | Sequential line number |
| LIN-02 | Product ID Qualifier | (Derived) | `VP` = Vendor Part Number |
| LIN-03 | Product ID | Product2.ProductCode | Primary vendor part number |
| LIN-04 | Product ID Qualifier | (Derived) | `UP` = UPC |
| LIN-05 | Product ID | Product2.ExternalId or custom field | UPC/EAN code |
| LIN-06 | Product ID Qualifier | (Derived) | `BP` = Buyer Part Number |
| LIN-07 | Product ID | (Custom field) | Customer-specific part number |

### Product ID Qualifier Reference

| Code | Description | Typical Salesforce Source |
|---|---|---|
| `VP` | Vendor's Part Number | Product2.ProductCode |
| `BP` | Buyer's Part Number | Custom field on Product2 or PricebookEntry |
| `UP` | UPC Consumer Package Code | Custom field on Product2 |
| `EN` | EAN (European Article Number) | Custom field on Product2 |
| `MG` | Manufacturer's Part Number | Custom field on Product2 |
| `SK` | SKU (Stock Keeping Unit) | Product2.StockKeepingUnit |

---

## 7. Common Mapping Challenges

### Data Type Conversions

| Challenge | Salesforce Format | EDI X12 Format | Resolution |
|---|---|---|---|
| Dates | YYYY-MM-DD | YYYYMMDD | Remove hyphens |
| Currency | Decimal with scale | Implied decimal or explicit | Multiply by 100 for implied decimal (e.g., $29.99 -> 2999) or use explicit decimal |
| Phone numbers | Free-format string | Digits only | Strip non-numeric characters |
| Addresses | Single textarea | Multiple fixed-length fields | Split and truncate |
| Boolean | true/false | Y/N or 1/0 | Convert per trading partner spec |

### Identifier Management

- **Salesforce IDs vs EDI IDs**: Salesforce 18-character IDs are not suitable for EDI. Use `AccountNumber`, `OrderNumber`, `ProductCode`, or custom external ID fields.
- **Trading Partner IDs**: Maintain a mapping table (custom object or external system) between Salesforce Account IDs and EDI Interchange IDs (ISA-06/ISA-08).
- **Cross-Reference Tables**: Use Salesforce custom objects or middleware lookup tables to map between internal IDs and trading-partner-specific identifiers.

### Character Set Limitations

- EDI X12 uses a limited character set (uppercase A-Z, digits 0-9, and a small set of special characters).
- Strip or transliterate Unicode characters, accented characters, and special symbols from Salesforce fields before mapping to EDI.
- Replace common problematic characters: `&` -> `AND`, `#` -> `NO.`, `@` -> `AT`.

### Segment Length Limits

- Most EDI elements have maximum lengths. Truncate Salesforce field values as needed.
- Key limits: Name fields (60 chars), Address lines (55 chars), Description (80 chars), Reference numbers (30 chars).
- Log truncation events for audit purposes.

### Multi-Line Addresses

- Salesforce stores street addresses as a single textarea with potential newline characters.
- EDI N3 segment supports exactly two address lines (N3-01, N3-02).
- Split strategy: Split on first newline. If more than two lines, concatenate lines 2+ into N3-02.
- If no newline exists but the street exceeds 55 characters, split at the last space before character 55.

---

## 8. Example End-to-End Mapping: Salesforce Order to EDI 850

### Input: Salesforce Order

```json
{
  "OrderNumber": "00000123",
  "EffectiveDate": "2026-01-15",
  "PoNumber": "PO-2026-0456",
  "Account": {
    "Name": "Acme Corporation",
    "DunsNumber": "123456789",
    "BillingStreet": "100 Main Street\nSuite 200",
    "BillingCity": "San Francisco",
    "BillingState": "California",
    "BillingPostalCode": "94105",
    "BillingCountry": "United States"
  },
  "OrderItems": [
    {
      "OrderItemNumber": "1",
      "Quantity": 10,
      "UnitPrice": 29.99,
      "Product2": {
        "ProductCode": "PROD-001",
        "Name": "Widget Pro 3000"
      }
    }
  ]
}
```

### Output: EDI 850

```
ISA*00*          *00*          *ZZ*SENDER_ID      *ZZ*RECEIVER_ID    *260115*1200*U*00401*000000001*0*P*>~
GS*PO*SENDER_ID*RECEIVER_ID*20260115*1200*1*X*004010~
ST*850*0001~
BEG*00*NE*00000123**20260115~
REF*CO*PO-2026-0456~
N1*BY*ACME CORPORATION*01*123456789~
N3*100 MAIN STREET*SUITE 200~
N4*SAN FRANCISCO*CA*94105*US~
PO1*1*10*EA*29.99**VP*PROD-001~
PID*F****WIDGET PRO 3000~
CTT*1~
SE*9*0001~
GE*1*1~
IEA*1*000000001~
```

### Transformations Applied

1. All text converted to uppercase (EDI X12 standard character set)
2. State "California" converted to "CA"
3. Country "United States" converted to "US"
4. Date "2026-01-15" converted to "20260115"
5. Street address split on newline into N3-01 and N3-02
6. ISA/GS/SE/GE/IEA envelope segments added with proper control numbers

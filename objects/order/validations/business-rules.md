# Order Business Rules and Validations

Comprehensive reference for all business rules, validation constraints, and behavioral rules that govern the Salesforce Order object.

---

## 1. Required Fields

### On Create

| Field | Type | Description |
|---|---|---|
| `AccountId` | reference (Account) | Must reference a valid, existing Account. |
| `EffectiveDate` | date | Order start date in YYYY-MM-DD format. |
| `Status` | picklist | Must be a valid status. Typically `Draft`. |
| `Pricebook2Id` | reference (Pricebook2) | Must reference a valid, active Price Book. |

**Rule:** All four fields must be present and valid on every Order create request. Omitting any of them produces a `REQUIRED_FIELD_MISSING` error.

### System-Defaulted Required Fields

| Field | Default Behavior |
|---|---|
| `OwnerId` | Defaults to the creating user if not specified. Must reference an active User if explicitly set. |
| `IsReductionOrder` | Defaults to `false` if not specified. |

---

## 2. Status Transitions

### Valid Transitions

```
Draft  ────────>  Activated
```

| From | To | Prerequisites | Side Effects |
|---|---|---|---|
| Draft | Activated | At least one OrderItem must exist | `ActivatedDate` set to current timestamp; `ActivatedById` set to current user |

### Invalid Transitions

| From | To | Error |
|---|---|---|
| Activated | Draft | `INVALID_STATUS_TRANSITION` -- Activated orders cannot revert to Draft |

### Custom Status Rules

- Administrators can create custom status values that map to either `Draft` or `Activated` StatusCode categories.
- Custom statuses in the `Draft` category can transition to statuses in the `Activated` category.
- Custom statuses in the `Activated` category cannot transition back to `Draft` category statuses.
- Transitions between custom statuses within the same category may be allowed depending on org configuration.

---

## 3. Reduction Order Rules

### Creation Rules

| Rule | Description |
|---|---|
| `IsReductionOrder` is immutable | Can only be set at creation time. Cannot be changed from `false` to `true` or vice versa after the record exists. |
| `OriginalOrderId` is required | When `IsReductionOrder = true`, the `OriginalOrderId` must reference a valid Order in `Activated` status. |
| Same Account | The reduction order should reference the same `AccountId` as the original Order. |
| Same Price Book | The reduction order should use the same `Pricebook2Id` as the original Order. |

### OrderItem Rules for Reduction Orders

| Rule | Description |
|---|---|
| Negative quantities | Reduction order OrderItems typically have negative quantities to represent the decrease. |
| Cannot exceed original | The reduction amount/quantity cannot exceed the remaining amount/quantity on the original Order (after accounting for other reduction orders). |
| Product matching | Reduction order OrderItems should correspond to products on the original Order. |

### Lifecycle

- Reduction orders follow the same `Draft` to `Activated` lifecycle as standard orders.
- A reduction order must have at least one OrderItem before activation.
- Activating a reduction order adjusts the effective quantities/amounts of the original Order.

---

## 4. TotalAmount Calculation

### Formula

```
TotalAmount = SUM(OrderItem.Quantity * OrderItem.UnitPrice)
```

### Rules

| Rule | Description |
|---|---|
| Read-only | `TotalAmount` cannot be set directly. It is always computed from OrderItems. |
| Null when empty | Returns `null` (not `0`) when the Order has no OrderItems. |
| Can be negative | For reduction orders with negative-quantity OrderItems, `TotalAmount` can be negative. |
| Precision | Currency field with precision 18, scale 2. |
| Currency | Uses the Order's currency (or org default if multi-currency is not enabled). |
| Real-time | Updates automatically when OrderItems are added, modified, or removed. |

### Common Pitfall

Do not treat `null` TotalAmount as `0`. A null value means "no line items" while `0` would mean "line items that sum to zero." Always check for null before performing arithmetic.

---

## 5. Activation Requirements

### Prerequisites

Before an Order can transition from `Draft` to `Activated`:

1. **At least one OrderItem must exist.** The API returns `VALIDATION_EXCEPTION: The order must have at least one order product` if this condition is not met.

2. **All OrderItems must be valid.** Each OrderItem must reference:
   - A valid `PricebookEntryId` from the Order's `Pricebook2Id`
   - A positive `Quantity` (for standard orders)
   - A valid `UnitPrice`

3. **All required fields must be populated.** Standard required fields (`AccountId`, `EffectiveDate`, `Status`, `Pricebook2Id`) must have valid values.

### Post-Activation Behavior

| Behavior | Description |
|---|---|
| Most fields become read-only | See Section 7 below for the complete list. |
| `ActivatedDate` is set | System automatically records the activation timestamp. |
| `ActivatedById` is set | System automatically records the activating user. |
| OrderItems become read-only | Existing line items cannot be modified or deleted. New items generally cannot be added. |
| Irreversible | The Order cannot be returned to Draft status. |

---

## 6. Pricebook2Id Consistency

### Rules

| Rule | Description |
|---|---|
| Must be active | The referenced Pricebook2 must have `IsActive = true`. |
| All OrderItems must match | Every OrderItem's `PricebookEntryId` must belong to the Order's `Pricebook2Id`. |
| Change restrictions | Can only change `Pricebook2Id` on Draft orders. If OrderItems already exist, changing the Pricebook may cause validation errors. |
| Consistency recommendation | Set `Pricebook2Id` before adding any OrderItems. If you need to change the Pricebook, delete all OrderItems first. |

### Error Scenarios

| Scenario | Error |
|---|---|
| Invalid Pricebook2Id | `INVALID_CROSS_REFERENCE_KEY: Invalid Pricebook2Id` |
| Inactive Price Book | `FIELD_INTEGRITY_EXCEPTION: Price book is not active` |
| OrderItem Pricebook mismatch | `FIELD_INTEGRITY_EXCEPTION: The PricebookEntry does not belong to the Order's Pricebook` |

---

## 7. Address Field Limits

### Character Limits

| Field | Maximum Length |
|---|---|
| `BillingStreet` / `ShippingStreet` | 255 characters |
| `BillingCity` / `ShippingCity` | 40 characters |
| `BillingState` / `ShippingState` | 80 characters |
| `BillingPostalCode` / `ShippingPostalCode` | 20 characters |
| `BillingCountry` / `ShippingCountry` | 80 characters |

### Coordinate Ranges

| Field | Minimum | Maximum | Precision | Scale |
|---|---|---|---|---|
| `BillingLatitude` / `ShippingLatitude` | -90 | 90 | 18 | 15 |
| `BillingLongitude` / `ShippingLongitude` | -180 | 180 | 18 | 15 |

### Inheritance Rules

| Rule | Description |
|---|---|
| Default from Account | If billing/shipping address fields are not provided on create, they are copied from the associated Account's addresses. |
| No auto-update | Changing the `AccountId` does not automatically update address fields. |
| Override | Explicitly provided address values in the create payload override the Account defaults. |
| State/Country Picklists | When enabled in the org, `BillingState`/`ShippingState` and `BillingCountry`/`ShippingCountry` must use standardized ISO values. |

---

## 8. Field Editability After Activation

### Fields That Become Read-Only After Activation

| Field | Notes |
|---|---|
| `AccountId` | Cannot change the associated Account. |
| `Pricebook2Id` | Cannot change the Price Book. |
| `EffectiveDate` | Cannot change the start date. |
| `EndDate` | Cannot change the end date. |
| `ContractId` | Cannot change the associated Contract. |
| `OpportunityId` | Cannot change the associated Opportunity. |
| `OriginalOrderId` | Cannot change the original order reference. |
| `IsReductionOrder` | Already immutable from creation. |
| `Type` | Cannot change the order type. |
| `BillingStreet` through `BillingLongitude` | All billing address fields locked. |
| `ShippingStreet` through `ShippingLongitude` | All shipping address fields locked. |
| `BillToContactId` | Cannot change billing contact. |
| `ShipToContactId` | Cannot change shipping contact. |
| `PoNumber` | Cannot change PO number. |
| `PoDate` | Cannot change PO date. |
| `OrderReferenceNumber` | Cannot change reference number. |
| `CustomerAuthorizedById` | Cannot change customer authorization. |
| `CustomerAuthorizedDate` | Cannot change customer authorization date. |
| `CompanyAuthorizedById` | Cannot change company authorization. |
| `CompanyAuthorizedDate` | Cannot change company authorization date. |

### Fields That Remain Editable After Activation

| Field | Notes |
|---|---|
| `Status` | Only to other Activated-category statuses (custom). |
| `Description` | Free-text description can still be updated. |
| `OwnerId` | Owner can be reassigned. |
| `Name` | Order name can be updated. |
| Custom fields | Depends on field-level security and custom configuration. |

---

## 9. Reference Field Validation

### Cross-Reference Rules

| Field | Referenced Object | Validation |
|---|---|---|
| `AccountId` | Account | Must exist and be accessible to the current user. |
| `ContractId` | Contract | Must exist. Must be associated with the same Account as the Order. |
| `OpportunityId` | Opportunity | Must exist and be accessible. No Account matching requirement enforced by default. |
| `Pricebook2Id` | Pricebook2 | Must exist and be active (`IsActive = true`). |
| `OriginalOrderId` | Order | Must exist and be in Activated status. Required when `IsReductionOrder = true`. |
| `OwnerId` | User | Must exist and be active. |
| `CustomerAuthorizedById` | Contact | Must exist and be accessible. |
| `CompanyAuthorizedById` | User | Must exist and be active. |
| `BillToContactId` | Contact | Must exist and be accessible. |
| `ShipToContactId` | Contact | Must exist and be accessible. |
| `ActivatedById` | User | System-set. Read-only. |

### Common Errors

| Error Code | Cause |
|---|---|
| `INVALID_CROSS_REFERENCE_KEY` | Referenced record does not exist, is not accessible, or is of the wrong type. |
| `ENTITY_IS_DELETED` | Referenced record is in the Recycle Bin. |
| `INSUFFICIENT_ACCESS_ON_CROSS_REFERENCE_ENTITY` | Current user does not have access to the referenced record. |

---

## 10. Date Field Validations

### EffectiveDate and EndDate

| Rule | Description |
|---|---|
| `EffectiveDate` is required | Must be a valid date on every Order. |
| `EndDate` is optional | Can be null for open-ended orders. |
| `EndDate >= EffectiveDate` | When EndDate is provided, it must be on or after the EffectiveDate. |

### Authorization Dates

| Rule | Description |
|---|---|
| `CustomerAuthorizedDate` | No system-enforced constraints, but should logically be on or before the EffectiveDate. |
| `CompanyAuthorizedDate` | No system-enforced constraints, but should logically be on or before the EffectiveDate. |
| `PoDate` | No system-enforced constraints. Represents the date of the customer's purchase order. |

---

## 11. Sharing and Security

### Sharing Model

- Orders follow the Organization-Wide Default (OWD) sharing settings configured by the administrator.
- The Order Owner has full access by default.
- Sharing rules and manual sharing can extend access to other users.
- The Account's sharing settings may affect who can view or edit related Orders.

### Field-Level Security

- Individual field visibility and editability can be restricted per Profile or Permission Set.
- Integration users should be granted access to all fields needed for the mapping.
- Even if a field is listed as createable/updateable in the schema, field-level security may prevent access for specific users.

---

## 12. API Limits and Considerations

### Governor Limits

| Limit | Description |
|---|---|
| Record creation | Subject to standard Salesforce API daily limits based on org edition. |
| Bulk operations | Use Bulk API for creating/updating more than a few hundred Orders at once. |
| SOQL query limits | Maximum 50,000 records per query. Use pagination (OFFSET/LIMIT or queryMore) for larger datasets. |

### Best Practices for Integration

1. **Create Order first, then add OrderItems.** The Order must exist before line items can be associated.
2. **Set all field values before activation.** Once activated, most fields are locked.
3. **Validate Pricebook consistency** before adding OrderItems to avoid cross-reference errors.
4. **Use PATCH for updates**, not PUT. PATCH updates only the specified fields; PUT would require sending all fields.
5. **Handle TotalAmount as read-only.** Never include it in create/update payloads.
6. **Check for OrderItems before activation.** Query `SELECT COUNT() FROM OrderItem WHERE OrderId = '{orderId}'` before attempting activation.

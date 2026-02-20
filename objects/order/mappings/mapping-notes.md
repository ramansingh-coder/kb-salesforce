# Order Mapping Notes

Edge cases, special behaviors, and important considerations when mapping data to and from the Salesforce Order object.

---

## Required Fields on Create

The following fields are **required** when creating an Order via the Salesforce API:

| Field | Notes |
|---|---|
| `AccountId` | Must reference a valid, existing Account record. |
| `EffectiveDate` | The order start date. Format: YYYY-MM-DD. |
| `Status` | Must be a valid picklist value. Typically `Draft` on creation. |
| `Pricebook2Id` | Must reference a valid, active Price Book (Pricebook2). |

If any of these fields are missing or invalid, the API will return a `REQUIRED_FIELD_MISSING` or `INVALID_CROSS_REFERENCE_KEY` error.

---

## Status Lifecycle

### Standard Flow

```
Draft  ──────>  Activated
```

- **Draft**: The initial state. The Order is fully editable. All createable/updateable fields can be modified.
- **Activated**: The Order is finalized. Most fields become **read-only** after activation.

### Key Rules

1. **Draft to Activated** is the only valid standard status transition.
2. **Activated to Draft** is **not allowed**. Once an Order is activated, it cannot be reverted to Draft.
3. Custom status values can be added by administrators, but they must map to one of the standard `StatusCode` categories (`Draft` or `Activated`).
4. When transitioning to `Activated`:
   - The system automatically sets `ActivatedDate` to the current timestamp.
   - The system automatically sets `ActivatedById` to the current user's ID.
   - The Order **must have at least one OrderItem** (line item). Attempting to activate an Order with no OrderItems will fail with an error.

### Fields Editable After Activation

After an Order is activated, only a limited set of fields remain editable:
- `Status` (only if transitioning to another allowed activated status, such as a custom status)
- `Description`
- `OwnerId`
- Custom fields (depending on field-level security and custom configuration)

Most standard fields (AccountId, EffectiveDate, Pricebook2Id, address fields, etc.) become **read-only** after activation.

---

## Reduction Orders

Reduction orders are a special type of Order used to decrease quantity or amount on an existing activated Order.

### Creating a Reduction Order

1. Set `IsReductionOrder` to `true` on creation. This field is **immutable** -- it cannot be changed after the record is created.
2. Set `OriginalOrderId` to the ID of the activated Order being reduced. The original Order **must be in Activated status**.
3. The reduction order inherits the same `AccountId` and `Pricebook2Id` as the original Order.
4. Reduction order OrderItems should have **negative quantities or amounts** to represent the reduction.

### Reduction Order Constraints

- `IsReductionOrder` can only be set at creation time. It cannot be changed from `false` to `true` or vice versa after the record exists.
- The `OriginalOrderId` must reference an Order that is in `Activated` status.
- A reduction order cannot reduce more than the original order's quantities/amounts.
- Reduction orders follow the same Draft-to-Activated lifecycle as standard orders.

---

## TotalAmount Calculation

`TotalAmount` is a **read-only, system-computed** field.

### Calculation Logic

```
TotalAmount = SUM(OrderItem.Quantity * OrderItem.UnitPrice) for all associated OrderItems
```

### Edge Cases

- **No OrderItems**: `TotalAmount` returns `null` (not `0`). This is a common source of confusion.
- **After deletion of all OrderItems**: `TotalAmount` returns `null`.
- **Negative amounts**: If OrderItems have negative quantities (common in reduction orders), `TotalAmount` can be negative.
- **Currency**: `TotalAmount` uses the organization's default currency, or the Order's currency if multi-currency is enabled.
- **Precision**: `TotalAmount` has precision 18 and scale 2 (e.g., `75000.00`).

### Important

Do **not** attempt to set `TotalAmount` in create or update API calls. It will be ignored or produce an error. Always manage amounts through OrderItem records.

---

## Relationship to Contract

- The `ContractId` field is optional but, when set, the referenced Contract **must be associated with the same Account** as the Order.
- The Contract does not need to be in `Activated` status to be associated with an Order, but best practice is to associate only with activated Contracts.
- Changing the `AccountId` on an Order may cause a validation error if the existing `ContractId` references a Contract on a different Account.
- An Order can exist without a Contract. The Contract relationship is informational and does not enforce pricing or terms.

---

## Relationship to Opportunity

- The `OpportunityId` field is optional and purely informational.
- There is no requirement that the Opportunity be associated with the same Account as the Order (though this is standard practice).
- The Opportunity's `Pricebook2Id` does not need to match the Order's `Pricebook2Id`, although consistency is recommended.
- Multiple Orders can reference the same Opportunity.

---

## Address Inheritance from Account

When an Order is created, Salesforce may automatically populate the billing and shipping address fields from the associated Account's addresses.

### Behavior

- **On creation**: If billing/shipping address fields are **not explicitly provided** in the create payload, Salesforce copies them from the Account's corresponding address fields.
- **On update**: Changing the `AccountId` does **not** automatically update the address fields. Address fields must be explicitly updated if the Account changes.
- **Override**: Any address values explicitly provided in the create payload will override the Account's defaults.

### Recommendation

- When mapping from CDM to Salesforce, only include address fields in the payload if they differ from the Account's address or if you want to explicitly set them.
- When mapping from Salesforce to CDM, always read the Order's address fields directly rather than assuming they match the Account.

---

## OrderNumber Auto-Generation

- `OrderNumber` is an auto-number field generated by Salesforce on creation.
- It **cannot** be set or modified via the API.
- The format is determined by the organization's auto-number settings (typically a zero-padded integer like `00000123`).
- `OrderNumber` is distinct from `Name`. `Name` is an optional, user-defined field; `OrderNumber` is the system-generated identifier.
- When mapping external order identifiers, use `OrderReferenceNumber` or `PoNumber` rather than attempting to use `OrderNumber`.

---

## Activated Orders: Mostly Read-Only

After activation, the Order enters a largely frozen state. This has significant implications for integrations:

### What You Cannot Change After Activation

- `AccountId`
- `Pricebook2Id`
- `EffectiveDate`
- `EndDate`
- `ContractId`
- `OpportunityId`
- `OriginalOrderId`
- `IsReductionOrder`
- All billing and shipping address fields
- `Type`
- `CustomerAuthorizedById`, `CustomerAuthorizedDate`
- `CompanyAuthorizedById`, `CompanyAuthorizedDate`
- `BillToContactId`, `ShipToContactId`
- `PoNumber`, `PoDate`, `OrderReferenceNumber`

### What You Can Change After Activation

- `Status` (to other activated-category statuses, if custom statuses exist)
- `Description`
- `OwnerId`
- `Name`
- Custom fields (varies by configuration)

### Integration Recommendation

Ensure all field values are finalized before activating an Order. Build integration workflows that complete all data population steps while the Order is in Draft status, then activate as a final step.

---

## OrderItem Requirements

### Before Activation

- An Order **must** have at least one associated OrderItem before it can be activated.
- Each OrderItem must reference a `PricebookEntryId` that belongs to the same `Pricebook2Id` as the Order.
- Attempting to activate an Order with zero OrderItems will result in an error.

### After Activation

- OrderItems on an activated Order become largely read-only.
- You cannot add new OrderItems to an activated standard Order (but you can add them to activated reduction orders in some configurations).
- Deleting all OrderItems from an activated Order is generally not permitted by Salesforce.

### Pricebook Consistency

- All OrderItems must use PricebookEntry records from the Order's designated Pricebook2.
- If you change the Order's `Pricebook2Id` (only possible in Draft status), existing OrderItems that reference PricebookEntries from the old Pricebook will cause validation errors.
- Best practice: Set the `Pricebook2Id` first, then add OrderItems.

---

## Common API Errors

| Error Code | Scenario | Resolution |
|---|---|---|
| `REQUIRED_FIELD_MISSING` | Missing AccountId, EffectiveDate, Status, or Pricebook2Id on create | Include all required fields. |
| `INVALID_CROSS_REFERENCE_KEY` | Invalid AccountId, Pricebook2Id, ContractId, or other reference field | Verify the referenced record exists and is accessible. |
| `FIELD_INTEGRITY_EXCEPTION` | EndDate before EffectiveDate, or Pricebook mismatch | Validate date ordering and Pricebook consistency. |
| `INVALID_STATUS_TRANSITION` | Attempting to change Activated back to Draft | Activated orders cannot revert. Create a new Order or use a reduction order. |
| `ENTITY_IS_LOCKED` | Attempting to edit a read-only field on an activated Order | Check which fields are editable after activation. |
| `ORDER_MUST_HAVE_LINE_ITEMS` | Activating an Order with no OrderItems | Add at least one OrderItem before activating. |

---

## Multi-Currency Considerations

If the Salesforce org has multi-currency enabled:
- The Order inherits the currency from the associated Account by default.
- `TotalAmount` is expressed in the Order's currency.
- Currency conversion may affect `TotalAmount` values when comparing across Orders in different currencies.
- Ensure the Price Book supports the Order's currency.

# Contract Business Rules and Validation Logic

> Comprehensive documentation of business rules, validation constraints, and behavioral logic for the Salesforce Contract object.

---

## 1. AccountId is Required and Immutable

**Rule**: Every Contract must be associated with an Account.

- `AccountId` is the only strictly required field when creating a Contract.
- The referenced Account must exist and be accessible to the creating user.
- `AccountId` **cannot be changed** after the Contract is created. Any attempt to update `AccountId` via the API will result in an error.
- If a contract needs to be reassigned to a different account, the recommended approach is to:
  1. Create a new Contract under the target Account.
  2. Copy relevant data from the original Contract.
  3. Terminate or deactivate the original Contract.

**Error on violation**: `FIELD_NOT_UPDATEABLE` when attempting to update `AccountId` on an existing record.

---

## 2. Status Lifecycle Transitions

**Rule**: Contract status changes must follow the defined lifecycle.

### Valid Transitions

| From | To | Mechanism |
|---|---|---|
| `Draft` | `InApproval` | Submit for approval (requires approval process) |
| `Draft` | `Activated` | Direct activation (set Status = Activated) |
| `InApproval` | `Draft` | Approval rejected / recalled |
| `InApproval` | `Activated` | Approval granted |
| `Activated` | `Terminated` | System/admin action (via StatusCode) |
| `Activated` | `Expired` | Automatic (when current date > EndDate) |

### Invalid Transitions

| From | To | Reason |
|---|---|---|
| `Activated` | `Draft` | Cannot revert an activated contract |
| `Activated` | `InApproval` | Cannot re-submit an activated contract |
| `Terminated` | Any | Terminal state -- no further transitions |
| `Expired` | Any | Terminal state -- no further transitions |

**Error on violation**: `INVALID_STATUS` or `INVALID_FIELD_FOR_INSERT_UPDATE` when attempting an invalid status transition.

---

## 3. EndDate Calculation

**Rule**: `EndDate` is automatically calculated and cannot be set directly.

```
EndDate = StartDate + ContractTerm (in months)
```

### Behavior

- Both `StartDate` and `ContractTerm` must be non-null for `EndDate` to be calculated.
- If either field is null, `EndDate` will be null.
- The calculation uses calendar month arithmetic:
  - `StartDate = 2025-01-15`, `ContractTerm = 12` -> `EndDate = 2026-01-15`
  - `StartDate = 2025-01-31`, `ContractTerm = 1` -> `EndDate = 2025-02-28` (adjusted to last day of month)
  - `StartDate = 2025-03-31`, `ContractTerm = 1` -> `EndDate = 2025-04-30` (adjusted to last day of month)
- Changing `StartDate` or `ContractTerm` automatically recalculates `EndDate`.

**Error on violation**: `FIELD_NOT_UPDATEABLE` when attempting to set `EndDate` directly.

---

## 4. Activated Contract Field Locking

**Rule**: Once a Contract is activated, most fields become read-only.

### Fields Editable After Activation

| Field | Notes |
|---|---|
| `OwnerId` | Ownership transfer is always permitted. |
| `OwnerExpirationNotice` | Expiration notification preference. |
| `Description` | General notes and description. |
| `SpecialTerms` | Special contractual terms. |
| `Pricebook2Id` | Associated price book. |
| `Status` | Limited transitions (e.g., to Terminated via admin). |

### Fields Locked After Activation

All other fields become read-only, including:
- `StartDate`
- `ContractTerm`
- All billing address fields (`BillingStreet`, `BillingCity`, `BillingState`, `BillingPostalCode`, `BillingCountry`, `BillingLatitude`, `BillingLongitude`)
- All shipping address fields (`ShippingStreet`, `ShippingCity`, `ShippingState`, `ShippingPostalCode`, `ShippingCountry`, `ShippingLatitude`, `ShippingLongitude`)
- `CompanySignedId`
- `CompanySignedDate`
- `CustomerSignedId`
- `CustomerSignedTitle`
- `CustomerSignedDate`

**Error on violation**: `FIELD_NOT_UPDATEABLE` when attempting to modify a locked field on an activated contract.

**Integration guidance**: When building sync logic, check the contract's `StatusCode` before attempting updates. If the status is `Activated`, `Terminated`, or `Expired`, only update the editable fields listed above.

---

## 5. Signatory Date Constraints

**Rule**: `CompanySignedDate` and `CustomerSignedDate` should not be future dates.

- Both fields represent the date a contract was signed, which logically must be in the past or present.
- Salesforce does not enforce this at the platform level by default, but custom validation rules are commonly implemented.
- Best practice: validate that these dates are less than or equal to today's date before submitting to Salesforce.
- If a future date is submitted and no custom validation rule exists, the record will be saved but may cause reporting inaccuracies.

**Recommended validation**:
```
CompanySignedDate <= TODAY()
CustomerSignedDate <= TODAY()
```

---

## 6. ActivatedDate and ActivatedById Auto-Population

**Rule**: `ActivatedDate` and `ActivatedById` are automatically set when a contract is activated.

- When `Status` changes to `Activated`, Salesforce automatically:
  - Sets `ActivatedById` to the ID of the User who performed the status change.
  - Sets `ActivatedDate` to the current date and time (UTC).
- These fields are **read-only** and cannot be manually set or modified via the API.
- The values persist permanently, even if the contract is subsequently terminated or expires.
- Including `ActivatedById` or `ActivatedDate` in a create or update payload will result in an error.

**Error on violation**: `FIELD_NOT_UPDATEABLE` when attempting to set `ActivatedById` or `ActivatedDate`.

---

## 7. ContractTerm Must Be a Positive Integer

**Rule**: When provided, `ContractTerm` must be a positive integer.

- `ContractTerm` represents the duration in whole months.
- Valid values: any positive integer (1, 2, 3, ... 120, etc.).
- Zero and negative values are not valid.
- Fractional/decimal values are not accepted (the field type is `int`).
- Null is acceptable (the field is not required).
- There is no enforced maximum at the platform level, but extremely large values may not be practical.

**Error on violation**: `INVALID_TYPE` for non-integer values; custom validation for zero/negative values.

**Recommended validation**:
```
ContractTerm > 0 (when not null)
```

---

## 8. Address Field Character Limits

**Rule**: Address fields have specific character length limits that must be respected.

| Field | Max Length | Notes |
|---|---|---|
| `BillingStreet` | 255 | Multi-line text area. Supports line breaks. |
| `BillingCity` | 40 | Single-line string. |
| `BillingState` | 80 | Single-line string. May use state codes or full names depending on org config. |
| `BillingPostalCode` | 20 | Single-line string. Supports international formats. |
| `BillingCountry` | 80 | Single-line string. May use country codes or full names depending on org config. |
| `ShippingStreet` | 255 | Multi-line text area. Supports line breaks. |
| `ShippingCity` | 40 | Single-line string. |
| `ShippingState` | 80 | Single-line string. |
| `ShippingPostalCode` | 20 | Single-line string. |
| `ShippingCountry` | 80 | Single-line string. |

### Geolocation Coordinate Limits

| Field | Range | Precision |
|---|---|---|
| `BillingLatitude` | -90.0 to 90.0 | Up to 15 decimal places |
| `BillingLongitude` | -180.0 to 180.0 | Up to 15 decimal places |
| `ShippingLatitude` | -90.0 to 90.0 | Up to 15 decimal places |
| `ShippingLongitude` | -180.0 to 180.0 | Up to 15 decimal places |

**Error on violation**: `STRING_TOO_LONG` when a string field exceeds its maximum length. `NUMBER_OUTSIDE_VALID_RANGE` for latitude/longitude values outside valid ranges.

---

## 9. Text Field Character Limits

**Rule**: Text fields have defined maximum lengths.

| Field | Max Length | Notes |
|---|---|---|
| `CustomerSignedTitle` | 40 | Title of the customer signer. |
| `SpecialTerms` | 4,000 | Special terms text area. |
| `Description` | 32,000 | Long text area for general description. |

**Error on violation**: `STRING_TOO_LONG` when the value exceeds the maximum length.

---

## 10. Reference Field Validation

**Rule**: Reference (lookup) fields must point to valid, existing records of the correct object type.

| Field | References | Validation |
|---|---|---|
| `AccountId` | Account | Must exist. Must be accessible to the user. |
| `OwnerId` | User | Must be an active User. |
| `CompanySignedId` | User | Must be an active User. |
| `CustomerSignedId` | Contact | Must exist. Best practice: should be associated with the Contract's Account. |
| `Pricebook2Id` | Pricebook2 | Must exist and be active. |

**Error on violation**: `MALFORMED_ID` for invalid ID format. `INVALID_CROSS_REFERENCE_KEY` for IDs that do not exist or reference the wrong object type.

---

## 11. Address Inheritance on Creation

**Rule**: Billing and shipping addresses may be inherited from the associated Account during Contract creation.

- When a Contract is created **without** explicit address values, Salesforce copies the billing and shipping address fields from the Account referenced by `AccountId`.
- This inheritance occurs **only at creation time** and is a one-time copy.
- Subsequent changes to the Account's address are **not** propagated to existing Contracts.
- If address fields are explicitly provided in the create payload, the provided values take precedence over the Account's address.
- To prevent inheritance and keep address fields empty, explicitly set them to `null` in the create payload.

---

## 12. Pricebook2Id Constraints

**Rule**: The referenced Price Book must be active.

- `Pricebook2Id` must reference a `Pricebook2` record where `IsActive = true`.
- Referencing an inactive Price Book will result in an error.
- This field is optional and can be set to `null`.
- The Price Book can be changed on both Draft and Activated contracts.

**Error on violation**: `INVALID_CROSS_REFERENCE_KEY` when referencing an inactive or non-existent Price Book.

---

## 13. Approval Process Interaction

**Rule**: The `InApproval` status is typically managed by Salesforce approval processes.

- Setting `Status` to `InApproval` manually (via API) is technically possible but may not trigger the expected approval process behavior.
- The recommended approach is to use the Salesforce approval process API to submit contracts for approval, which automatically manages the status transitions.
- When a contract is in `InApproval` status, editing is restricted based on the approval process configuration (e.g., record locking).
- `LastApprovedDate` is set by the approval process and is read-only.

---

## 14. Deletion and Recycle Bin

**Rule**: Deleted contracts are moved to the Recycle Bin and can be restored.

- Deleting a Contract sets `IsDeleted = true` and moves it to the Recycle Bin.
- Contracts in the Recycle Bin are retained for 15 days (by default) before permanent deletion.
- Deleted contracts can be restored using the `undelete` API operation.
- Activated contracts may be protected from deletion depending on org configuration and custom validation rules.
- Contracts with child records (e.g., Contract Line Items) may be protected from deletion unless cascade delete is configured.

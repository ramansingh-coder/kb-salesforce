# Order SOQL Query Examples

Commonly used SOQL queries for the Salesforce Order object.

---

## Basic Queries

### Retrieve a Single Order by ID

```sql
SELECT Id, OrderNumber, Name, AccountId, Status, StatusCode,
       EffectiveDate, EndDate, TotalAmount, Type
FROM Order
WHERE Id = '801Hn00000AbCdEFG'
```

### Retrieve All Fields for Full CDM Mapping

```sql
SELECT
  Id, OrderNumber, Name, AccountId, ContractId, OpportunityId,
  Pricebook2Id, OriginalOrderId, EffectiveDate, EndDate,
  Status, StatusCode, Type, Description, IsReductionOrder,
  BillingStreet, BillingCity, BillingState, BillingPostalCode,
  BillingCountry, BillingLatitude, BillingLongitude,
  ShippingStreet, ShippingCity, ShippingState, ShippingPostalCode,
  ShippingCountry, ShippingLatitude, ShippingLongitude,
  BillToContactId, ShipToContactId,
  PoNumber, PoDate, OrderReferenceNumber,
  CustomerAuthorizedById, CustomerAuthorizedDate,
  CompanyAuthorizedById, CompanyAuthorizedDate,
  ActivatedDate, ActivatedById, TotalAmount,
  OwnerId, CreatedDate, CreatedById,
  LastModifiedDate, LastModifiedById,
  IsDeleted, SystemModstamp, LastViewedDate, LastReferencedDate
FROM Order
WHERE IsDeleted = false
```

---

## Filtered Queries

### Orders by Account

```sql
SELECT Id, OrderNumber, Name, Status, EffectiveDate, EndDate, TotalAmount
FROM Order
WHERE AccountId = '001Hn00001XyZAbCD'
  AND IsDeleted = false
ORDER BY EffectiveDate DESC
```

### Orders by Status

```sql
SELECT Id, OrderNumber, Name, AccountId, EffectiveDate, TotalAmount
FROM Order
WHERE Status = 'Draft'
  AND IsDeleted = false
ORDER BY CreatedDate DESC
```

### Activated Orders

```sql
SELECT Id, OrderNumber, Name, AccountId, EffectiveDate, EndDate,
       TotalAmount, ActivatedDate, ActivatedById
FROM Order
WHERE StatusCode = 'Activated'
  AND IsDeleted = false
ORDER BY ActivatedDate DESC
```

### Orders by Contract

```sql
SELECT Id, OrderNumber, Name, Status, EffectiveDate, EndDate, TotalAmount
FROM Order
WHERE ContractId = '800Hn00000AbCdEFG'
  AND IsDeleted = false
ORDER BY EffectiveDate ASC
```

### Orders by Opportunity

```sql
SELECT Id, OrderNumber, Name, Status, EffectiveDate, TotalAmount
FROM Order
WHERE OpportunityId = '006Hn00001ABcDEFG'
  AND IsDeleted = false
```

### Orders by Type

```sql
SELECT Id, OrderNumber, Name, AccountId, Status, EffectiveDate, TotalAmount
FROM Order
WHERE Type = 'Renewal'
  AND IsDeleted = false
ORDER BY EffectiveDate ASC
```

---

## Date-Based Queries

### Orders Effective Within a Date Range

```sql
SELECT Id, OrderNumber, Name, AccountId, Status, EffectiveDate, EndDate, TotalAmount
FROM Order
WHERE EffectiveDate >= 2026-01-01
  AND EffectiveDate <= 2026-12-31
  AND IsDeleted = false
ORDER BY EffectiveDate ASC
```

### Orders Ending Soon (Next 30 Days)

```sql
SELECT Id, OrderNumber, Name, AccountId, Status, EndDate, TotalAmount
FROM Order
WHERE EndDate >= TODAY
  AND EndDate <= NEXT_N_DAYS:30
  AND StatusCode = 'Activated'
  AND IsDeleted = false
ORDER BY EndDate ASC
```

### Orders Activated in the Last 7 Days

```sql
SELECT Id, OrderNumber, Name, AccountId, ActivatedDate, ActivatedById, TotalAmount
FROM Order
WHERE ActivatedDate = LAST_N_DAYS:7
  AND IsDeleted = false
ORDER BY ActivatedDate DESC
```

### Recently Created Orders

```sql
SELECT Id, OrderNumber, Name, AccountId, Status, CreatedDate, OwnerId
FROM Order
WHERE CreatedDate = THIS_MONTH
  AND IsDeleted = false
ORDER BY CreatedDate DESC
```

### Recently Modified Orders (for Sync)

```sql
SELECT Id, OrderNumber, Name, AccountId, Status, StatusCode,
       EffectiveDate, EndDate, TotalAmount,
       LastModifiedDate, SystemModstamp
FROM Order
WHERE SystemModstamp > 2026-02-01T00:00:00Z
  AND IsDeleted = false
ORDER BY SystemModstamp ASC
```

---

## Reduction Order Queries

### All Reduction Orders

```sql
SELECT Id, OrderNumber, Name, AccountId, OriginalOrderId,
       Status, EffectiveDate, TotalAmount
FROM Order
WHERE IsReductionOrder = true
  AND IsDeleted = false
ORDER BY CreatedDate DESC
```

### Reduction Orders for a Specific Original Order

```sql
SELECT Id, OrderNumber, Name, Status, EffectiveDate, TotalAmount
FROM Order
WHERE OriginalOrderId = '801Hn00000AbCdEFG'
  AND IsReductionOrder = true
  AND IsDeleted = false
ORDER BY EffectiveDate ASC
```

---

## Relationship Queries

### Orders with Account Details

```sql
SELECT Id, OrderNumber, Name, Status, EffectiveDate, TotalAmount,
       Account.Name, Account.BillingCity, Account.BillingState
FROM Order
WHERE IsDeleted = false
ORDER BY CreatedDate DESC
LIMIT 100
```

### Orders with Contract Details

```sql
SELECT Id, OrderNumber, Name, Status, TotalAmount,
       Contract.ContractNumber, Contract.Status, Contract.StartDate, Contract.EndDate
FROM Order
WHERE ContractId != null
  AND IsDeleted = false
ORDER BY EffectiveDate DESC
```

### Orders with Owner Details

```sql
SELECT Id, OrderNumber, Name, Status, TotalAmount,
       Owner.Name, Owner.Email
FROM Order
WHERE IsDeleted = false
ORDER BY CreatedDate DESC
```

### Orders with OrderItems (Subquery)

```sql
SELECT Id, OrderNumber, Name, Status, TotalAmount,
  (SELECT Id, OrderItemNumber, Product2Id, Quantity, UnitPrice, TotalPrice
   FROM OrderItems
   ORDER BY OrderItemNumber ASC)
FROM Order
WHERE Id = '801Hn00000AbCdEFG'
```

### Orders with OrderItems and Product Details

```sql
SELECT Id, OrderNumber, Name, Status, TotalAmount,
  (SELECT Id, OrderItemNumber, Quantity, UnitPrice, TotalPrice,
          PricebookEntry.Product2.Name, PricebookEntry.Product2.ProductCode
   FROM OrderItems
   ORDER BY OrderItemNumber ASC)
FROM Order
WHERE AccountId = '001Hn00001XyZAbCD'
  AND StatusCode = 'Activated'
  AND IsDeleted = false
```

---

## Aggregate Queries

### Total Order Amount by Account

```sql
SELECT AccountId, Account.Name,
       COUNT(Id) orderCount,
       SUM(TotalAmount) totalValue
FROM Order
WHERE StatusCode = 'Activated'
  AND IsDeleted = false
GROUP BY AccountId, Account.Name
ORDER BY SUM(TotalAmount) DESC
```

### Order Count by Status

```sql
SELECT Status, COUNT(Id) orderCount
FROM Order
WHERE IsDeleted = false
GROUP BY Status
```

### Monthly Order Volume

```sql
SELECT CALENDAR_MONTH(EffectiveDate) effectiveMonth,
       CALENDAR_YEAR(EffectiveDate) effectiveYear,
       COUNT(Id) orderCount,
       SUM(TotalAmount) totalValue
FROM Order
WHERE EffectiveDate >= 2026-01-01
  AND StatusCode = 'Activated'
  AND IsDeleted = false
GROUP BY CALENDAR_YEAR(EffectiveDate), CALENDAR_MONTH(EffectiveDate)
ORDER BY CALENDAR_YEAR(EffectiveDate) ASC, CALENDAR_MONTH(EffectiveDate) ASC
```

### Order Count by Type

```sql
SELECT Type, COUNT(Id) orderCount, SUM(TotalAmount) totalValue
FROM Order
WHERE IsDeleted = false
  AND StatusCode = 'Activated'
GROUP BY Type
ORDER BY COUNT(Id) DESC
```

---

## Data Sync and Replication Queries

### Incremental Sync (Including Deletes)

```sql
SELECT Id, OrderNumber, Name, AccountId, Status, StatusCode,
       EffectiveDate, EndDate, TotalAmount, IsDeleted,
       SystemModstamp
FROM Order
WHERE SystemModstamp > 2026-02-20T00:00:00Z
ORDER BY SystemModstamp ASC
```

Note: Use `queryAll()` to include records in the Recycle Bin (`IsDeleted = true`).

### Full Data Export

```sql
SELECT
  Id, OrderNumber, Name, AccountId, ContractId, OpportunityId,
  Pricebook2Id, OriginalOrderId, EffectiveDate, EndDate,
  Status, StatusCode, Type, Description, IsReductionOrder,
  BillingStreet, BillingCity, BillingState, BillingPostalCode,
  BillingCountry, BillingLatitude, BillingLongitude,
  ShippingStreet, ShippingCity, ShippingState, ShippingPostalCode,
  ShippingCountry, ShippingLatitude, ShippingLongitude,
  BillToContactId, ShipToContactId,
  PoNumber, PoDate, OrderReferenceNumber,
  CustomerAuthorizedById, CustomerAuthorizedDate,
  CompanyAuthorizedById, CompanyAuthorizedDate,
  ActivatedDate, ActivatedById, TotalAmount,
  OwnerId, CreatedDate, CreatedById,
  LastModifiedDate, LastModifiedById, SystemModstamp
FROM Order
WHERE IsDeleted = false
ORDER BY CreatedDate ASC
```

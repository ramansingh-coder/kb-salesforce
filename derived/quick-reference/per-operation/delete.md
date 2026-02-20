# DELETE Operation -- Quick Reference

## HTTP Method and Endpoint

```
DELETE /services/data/vXX.0/sobjects/{ObjectName}/{recordId}
```

**Base URL:** `https://{instance}.my.salesforce.com`

---

## Required Headers

| Header | Value | Required |
|--------|-------|----------|
| `Authorization` | `Bearer {access_token}` | Yes |

No `Content-Type` header is needed since DELETE requests have no request body.

---

## Request Format

DELETE requests have no request body. The record ID is specified in the URL path.

---

## Response Format

### Success (HTTP 204 No Content)

A successful delete returns HTTP 204 with an empty response body.

### Error (HTTP 404 Not Found)

```json
[
  {
    "message": "entity is deleted",
    "errorCode": "ENTITY_IS_DELETED"
  }
]
```

### Error (HTTP 400 Bad Request)

```json
[
  {
    "message": "This record is referenced by other records and cannot be deleted.",
    "errorCode": "DELETE_FAILED"
  }
]
```

---

## Examples

### Delete an Account

```bash
curl -X DELETE https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Account/001xx000003ABCDEF \
  -H "Authorization: Bearer $TOKEN"
```

### Delete a Contact

```bash
curl -X DELETE https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Contact/003xx000004YYYYYY \
  -H "Authorization: Bearer $TOKEN"
```

### Delete an Opportunity

```bash
curl -X DELETE https://yourinstance.my.salesforce.com/services/data/v62.0/sobjects/Opportunity/006xx000005ZZZZZZ \
  -H "Authorization: Bearer $TOKEN"
```

---

## SObject Collections (Batch Delete)

Delete up to 200 records in a single API call:

```
DELETE /services/data/vXX.0/composite/sobjects?ids=Id1,Id2,Id3&allOrNone=false
```

```bash
curl -X DELETE "https://yourinstance.my.salesforce.com/services/data/v62.0/composite/sobjects?ids=001xx000003AAAA,001xx000003BBBB,001xx000003CCCC&allOrNone=false" \
  -H "Authorization: Bearer $TOKEN"
```

**Response:**

```json
[
  { "id": "001xx000003AAAA", "success": true, "errors": [] },
  { "id": "001xx000003BBBB", "success": true, "errors": [] },
  {
    "id": "001xx000003CCCC",
    "success": false,
    "errors": [
      {
        "statusCode": "ENTITY_IS_DELETED",
        "message": "entity is deleted",
        "fields": []
      }
    ]
  }
]
```

---

## Recycle Bin Behavior

| Aspect | Detail |
|--------|--------|
| Soft Delete | Standard DELETE moves the record to the Recycle Bin |
| Retention | Records remain in the Recycle Bin for 15 days |
| Recovery | Undelete via UI or API within the 15-day window |
| Hard Delete | Permanently deletes (bypasses Recycle Bin); requires "Bulk API Hard Delete" permission |
| Cascade | Deleting a parent may cascade-delete child records depending on relationship type |

### Cascade Delete Rules

| Relationship Type | Behavior on Parent Delete |
|-------------------|--------------------------|
| Master-Detail | Child records are cascade-deleted |
| Lookup (default) | Child records are NOT deleted; lookup field is cleared |
| Lookup (Don't Allow Deletion) | Parent delete is blocked if child records exist |
| Lookup (Clear Value) | Lookup field on children is set to null |

---

## Undelete (Recover from Recycle Bin)

Salesforce does not provide a standard REST API endpoint for undelete. Use the SOAP API or Apex:

**Apex Undelete:**

```apex
Account[] deletedAccounts = [
    SELECT Id, Name FROM Account WHERE IsDeleted = true ALL ROWS
];
undelete deletedAccounts;
```

**SOQL to Find Deleted Records:**

```sql
SELECT Id, Name, IsDeleted
FROM Account
WHERE IsDeleted = true
ALL ROWS
```

---

## Hard Delete (Bulk API Only)

Hard delete permanently removes records, bypassing the Recycle Bin. This is only available through Bulk API.

**Create a Hard Delete Job:**

```bash
curl -X POST https://yourinstance.my.salesforce.com/services/data/v62.0/jobs/ingest \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "object": "Account",
    "operation": "hardDelete",
    "contentType": "CSV",
    "lineEnding": "LF"
  }'
```

**CSV for Hard Delete (Id column only):**

```csv
Id
001xx000003ABCDEF
001xx000003GHIJKL
```

**Requirement:** The user must have the "Bulk API Hard Delete" permission.

---

## Error Handling Tips

| Error Code | Cause | Solution |
|------------|-------|----------|
| `ENTITY_IS_DELETED` | Record already deleted (in Recycle Bin) | Record is already gone; no action needed |
| `DELETE_FAILED` | Child records prevent deletion | Delete children first, or change relationship to allow cascade |
| `INSUFFICIENT_ACCESS_OR_SHARE` | User lacks delete permission | Check profile and sharing rules |
| `ENTITY_IS_LOCKED` | Record locked by approval process | Unlock or wait for approval to complete |
| `MALFORMED_ID` | Invalid record ID | Verify the ID is 15 or 18 characters |
| `NOT_FOUND` | Record does not exist | Verify the ID and object type |

### Pre-Delete Checks

Before deleting a record, verify it is safe to remove:

```sql
-- Check for child records that would be affected
SELECT Id, Name, (SELECT Id FROM Contacts), (SELECT Id FROM Opportunities)
FROM Account
WHERE Id = '001xx000003ABCDEF'
```

### Keeping an Audit Trail

Save the IDs of deleted records from the success file in case you need to undelete:

```bash
# Export IDs before deletion (for rollback)
curl "https://yourinstance.my.salesforce.com/services/data/v62.0/query/?q=SELECT+Id,Name+FROM+Account+WHERE+Id+IN+('001xx1','001xx2')" \
  -H "Authorization: Bearer $TOKEN" > pre_delete_backup.json
```

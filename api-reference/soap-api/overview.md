# Salesforce SOAP API Overview

## Introduction

The Salesforce SOAP API provides a robust, strongly-typed interface for integrating with Salesforce using the SOAP (Simple Object Access Protocol) web services standard. It is one of the oldest Salesforce APIs and remains widely used, particularly in enterprise environments with Java and .NET platforms.

---

## When to Use SOAP vs REST

| Criteria | SOAP API | REST API |
|----------|----------|----------|
| Protocol | XML/SOAP over HTTP | JSON/XML over HTTP |
| Style | RPC-based (operation-centric) | Resource-based |
| WSDL | Strongly-typed contract | No formal contract (OpenAPI optional) |
| Language support | Best with Java, .NET, PHP | Any language with HTTP support |
| Tooling | Auto-generated client stubs | Manual HTTP requests |
| Payload format | XML only | JSON (default) or XML |
| Overhead | Higher (XML envelope) | Lower (JSON) |
| Describe/Metadata | Built-in to WSDL | Separate API calls |
| Streaming | Not supported | Supported (CometD) |
| Bulk operations | Limited (200 per call) | Bulk API 2.0 available |
| Learning curve | Steeper | Easier |

### Use SOAP API When

- Your platform has strong SOAP tooling (Java with JAX-WS, .NET with WCF/ASMX)
- You need a strongly-typed contract with compile-time checks
- You are maintaining legacy integrations
- You need the describeSObject or describeGlobal operations
- Your organization has established SOAP-based integration patterns

### Use REST API When

- Building web or mobile applications
- Working with JavaScript/Node.js
- Needing lighter payloads (JSON vs XML)
- Using Bulk API for large datasets
- Building new integrations (REST is the recommended standard)

---

## SOAP API Endpoints

Salesforce provides two SOAP API endpoints corresponding to the two WSDL types:

### Enterprise WSDL Endpoint

```
https://{instance}.my.salesforce.com/services/Soap/c/{version}/{orgId}
```

- `/c/` denotes the Enterprise (custom) WSDL
- `{version}` is the API version (e.g., `62.0`)
- `{orgId}` is your 18-character Organization ID

### Partner WSDL Endpoint

```
https://{instance}.my.salesforce.com/services/Soap/u/{version}/{orgId}
```

- `/u/` denotes the Partner (universal) WSDL
- Used by ISVs and multi-tenant applications

### Login Endpoint

For initial authentication (before you know the instance):

```
Enterprise: https://login.salesforce.com/services/Soap/c/{version}
Partner:    https://login.salesforce.com/services/Soap/u/{version}
Sandbox:    https://test.salesforce.com/services/Soap/c/{version}
```

---

## Authentication: Login Call

SOAP API uses a `login()` call to authenticate and obtain a session ID.

### Login Request

```xml
<?xml version="1.0" encoding="utf-8"?>
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:urn="urn:partner.soap.sforce.com">
  <soapenv:Body>
    <urn:login>
      <urn:username>user@example.com</urn:username>
      <urn:password>passwordSECURITY_TOKEN</urn:password>
    </urn:login>
  </soapenv:Body>
</soapenv:Envelope>
```

> **Note**: The password must be concatenated with the user's security token, same as the REST API Username-Password flow.

### Login Response

```xml
<?xml version="1.0" encoding="utf-8"?>
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:sf="urn:partner.soap.sforce.com">
  <soapenv:Body>
    <sf:loginResponse>
      <sf:result>
        <sf:metadataServerUrl>https://yourinstance.my.salesforce.com/services/Soap/m/62.0/00D5g00000XXXXX</sf:metadataServerUrl>
        <sf:passwordExpired>false</sf:passwordExpired>
        <sf:sandbox>false</sf:sandbox>
        <sf:serverUrl>https://yourinstance.my.salesforce.com/services/Soap/u/62.0/00D5g00000XXXXX</sf:serverUrl>
        <sf:sessionId>00D5g00000XXXXX!AQEAQ...</sf:sessionId>
        <sf:userId>0055g00000YYYYY</sf:userId>
        <sf:userInfo>
          <sf:organizationId>00D5g00000XXXXX</sf:organizationId>
          <sf:organizationName>Your Company</sf:organizationName>
          <sf:userFullName>John Doe</sf:userFullName>
          <sf:userName>user@example.com</sf:userName>
        </sf:userInfo>
      </sf:result>
    </sf:loginResponse>
  </soapenv:Body>
</soapenv:Envelope>
```

### Key Values from Login Response

| Field | Usage |
|-------|-------|
| `serverUrl` | Base URL for all subsequent API calls |
| `sessionId` | Authentication token (used in `SessionHeader`) |
| `metadataServerUrl` | Base URL for Metadata API calls |
| `userId` | Authenticated user's ID |
| `organizationId` | Org ID |

---

## Session Management

### Session Header

All SOAP API calls after login must include the `SessionHeader`:

```xml
<soapenv:Header>
  <urn:SessionHeader>
    <urn:sessionId>00D5g00000XXXXX!AQEAQ...</urn:sessionId>
  </urn:SessionHeader>
</soapenv:Header>
```

### Session Timeout

- Default timeout: 2 hours (configurable in Setup > Session Settings)
- Session is invalidated after timeout or explicit `logout()` call
- Use `getServerTimestamp()` to check session validity

### Logout

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:urn="urn:partner.soap.sforce.com">
  <soapenv:Header>
    <urn:SessionHeader>
      <urn:sessionId>SESSION_ID</urn:sessionId>
    </urn:SessionHeader>
  </soapenv:Header>
  <soapenv:Body>
    <urn:logout/>
  </soapenv:Body>
</soapenv:Envelope>
```

### Using OAuth Tokens with SOAP API

You can use an OAuth access token instead of login():

```xml
<soapenv:Header>
  <urn:SessionHeader>
    <urn:sessionId>OAUTH_ACCESS_TOKEN</urn:sessionId>
  </urn:SessionHeader>
</soapenv:Header>
```

This avoids the login() call entirely and is the recommended approach for new integrations.

---

## SOAP Headers

### Request Headers

| Header | Description | Required |
|--------|-------------|----------|
| `SessionHeader` | Contains session ID for authentication | Yes (all calls except login) |
| `CallOptions` | Sets client identifier and default namespace | No |
| `QueryOptions` | Controls batch size for query results | No |
| `AssignmentRuleHeader` | Applies assignment rules on create/update | No |
| `MruHeader` | Controls Most Recently Used list updates | No |
| `AllowFieldTruncationHeader` | Allow long values to be truncated | No |
| `DisableFeedTrackingHeader` | Disable Chatter feed tracking for DML | No |
| `AllOrNoneHeader` | All succeed or all fail (transactional) | No |
| `DuplicateRuleHeader` | Controls duplicate rule behavior | No |
| `LocaleOptions` | Override user locale | No |
| `PackageVersionHeader` | Specify managed package versions | No |
| `EmailHeader` | Control email notifications on DML | No |
| `OwnerChangeOptions` | Control behavior when changing record owner | No |

### QueryOptions Header

Controls the number of records returned per batch:

```xml
<soapenv:Header>
  <urn:SessionHeader>
    <urn:sessionId>SESSION_ID</urn:sessionId>
  </urn:SessionHeader>
  <urn:QueryOptions>
    <urn:batchSize>500</urn:batchSize>
  </urn:QueryOptions>
</soapenv:Header>
```

- Default batch size: 200
- Maximum: 2000
- Minimum: 200

### AllOrNoneHeader

```xml
<urn:AllOrNoneHeader>
  <urn:allOrNone>true</urn:allOrNone>
</urn:AllOrNoneHeader>
```

When `true`, if any record in the batch fails, all changes are rolled back.

### AssignmentRuleHeader

```xml
<urn:AssignmentRuleHeader>
  <urn:useDefaultRule>true</urn:useDefaultRule>
</urn:AssignmentRuleHeader>
```

Or specify a particular rule:

```xml
<urn:AssignmentRuleHeader>
  <urn:assignmentRuleId>01Q5g00000XXXXX</urn:assignmentRuleId>
</urn:AssignmentRuleHeader>
```

### EmailHeader

Control whether Salesforce sends emails during DML operations:

```xml
<urn:EmailHeader>
  <urn:triggerAutoResponseEmail>false</urn:triggerAutoResponseEmail>
  <urn:triggerOtherEmail>false</urn:triggerOtherEmail>
  <urn:triggerUserEmail>false</urn:triggerUserEmail>
</urn:EmailHeader>
```

---

## Basic SOAP Operations

### create()

Create up to 200 records in a single call.

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:urn="urn:partner.soap.sforce.com"
                  xmlns:sobject="urn:sobject.partner.soap.sforce.com">
  <soapenv:Header>
    <urn:SessionHeader>
      <urn:sessionId>SESSION_ID</urn:sessionId>
    </urn:SessionHeader>
  </soapenv:Header>
  <soapenv:Body>
    <urn:create>
      <urn:sObjects>
        <sobject:type>Account</sobject:type>
        <sobject:Name>Acme Corporation</sobject:Name>
        <sobject:Industry>Technology</sobject:Industry>
        <sobject:Phone>(555) 123-4567</sobject:Phone>
      </urn:sObjects>
    </urn:create>
  </soapenv:Body>
</soapenv:Envelope>
```

**Response**:

```xml
<soapenv:Body>
  <createResponse>
    <result>
      <id>0015g00000AAAAAAA</id>
      <success>true</success>
    </result>
  </createResponse>
</soapenv:Body>
```

### update()

Update up to 200 records. Each record must include the `Id` field.

```xml
<soapenv:Body>
  <urn:update>
    <urn:sObjects>
      <sobject:type>Account</sobject:type>
      <sobject:Id>0015g00000AAAAAAA</sobject:Id>
      <sobject:Industry>Software</sobject:Industry>
      <sobject:Rating>Hot</sobject:Rating>
    </urn:sObjects>
  </urn:update>
</soapenv:Body>
```

### upsert()

Insert or update based on an external ID field. Up to 200 records.

```xml
<soapenv:Body>
  <urn:upsert>
    <urn:externalIDFieldName>External_Id__c</urn:externalIDFieldName>
    <urn:sObjects>
      <sobject:type>Account</sobject:type>
      <sobject:External_Id__c>EXT-001</sobject:External_Id__c>
      <sobject:Name>Acme Corporation</sobject:Name>
      <sobject:Industry>Technology</sobject:Industry>
    </urn:sObjects>
  </urn:upsert>
</soapenv:Body>
```

**Response** includes `created` flag:

```xml
<upsertResponse>
  <result>
    <created>false</created>
    <id>0015g00000AAAAAAA</id>
    <success>true</success>
  </result>
</upsertResponse>
```

### delete()

Delete up to 200 records by ID.

```xml
<soapenv:Body>
  <urn:delete>
    <urn:ids>0015g00000AAAAAAA</urn:ids>
    <urn:ids>0015g00000BBBBBBB</urn:ids>
  </urn:delete>
</soapenv:Body>
```

### undelete()

Restore records from the Recycle Bin.

```xml
<soapenv:Body>
  <urn:undelete>
    <urn:ids>0015g00000AAAAAAA</urn:ids>
  </urn:undelete>
</soapenv:Body>
```

### query()

Execute a SOQL query. Returns a `QueryResult` with up to `batchSize` records.

```xml
<soapenv:Body>
  <urn:query>
    <urn:queryString>SELECT Id, Name, Industry FROM Account WHERE Industry = 'Technology' LIMIT 100</urn:queryString>
  </urn:query>
</soapenv:Body>
```

**Response**:

```xml
<queryResponse>
  <result>
    <done>true</done>
    <queryLocator xsi:nil="true"/>
    <records>
      <sf:type>Account</sf:type>
      <sf:Id>0015g00000AAAAAAA</sf:Id>
      <sf:Name>Acme Corporation</sf:Name>
      <sf:Industry>Technology</sf:Industry>
    </records>
    <size>1</size>
  </result>
</queryResponse>
```

### queryMore()

Retrieve additional batches when `done` is `false`:

```xml
<soapenv:Body>
  <urn:queryMore>
    <urn:queryLocator>01g5g00000XXXXXXX-500</urn:queryLocator>
  </urn:queryMore>
</soapenv:Body>
```

### queryAll()

Like `query()` but also returns deleted and archived records:

```xml
<soapenv:Body>
  <urn:queryAll>
    <urn:queryString>SELECT Id, Name, IsDeleted FROM Account</urn:queryString>
  </urn:queryAll>
</soapenv:Body>
```

### search()

Execute a SOSL search:

```xml
<soapenv:Body>
  <urn:search>
    <urn:searchString>FIND {Acme} IN ALL FIELDS RETURNING Account(Id, Name), Contact(Id, FirstName, LastName)</urn:searchString>
  </urn:search>
</soapenv:Body>
```

### describeSObject()

Get complete metadata for an object:

```xml
<soapenv:Body>
  <urn:describeSObject>
    <urn:sObjectType>Account</urn:sObjectType>
  </urn:describeSObject>
</soapenv:Body>
```

Returns field definitions, record types, child relationships, picklist values, and more.

### describeSObjects()

Describe multiple objects in a single call (up to 100):

```xml
<soapenv:Body>
  <urn:describeSObjects>
    <urn:sObjectType>Account</urn:sObjectType>
    <urn:sObjectType>Contact</urn:sObjectType>
    <urn:sObjectType>Opportunity</urn:sObjectType>
  </urn:describeSObjects>
</soapenv:Body>
```

### describeGlobal()

List all accessible objects in the org:

```xml
<soapenv:Body>
  <urn:describeGlobal/>
</soapenv:Body>
```

### getUpdated()

Get IDs of records updated within a time range:

```xml
<soapenv:Body>
  <urn:getUpdated>
    <urn:sObjectType>Account</urn:sObjectType>
    <urn:startDate>2026-02-01T00:00:00Z</urn:startDate>
    <urn:endDate>2026-02-20T00:00:00Z</urn:endDate>
  </urn:getUpdated>
</soapenv:Body>
```

### getDeleted()

Get IDs of records deleted within a time range:

```xml
<soapenv:Body>
  <urn:getDeleted>
    <urn:sObjectType>Account</urn:sObjectType>
    <urn:startDate>2026-02-01T00:00:00Z</urn:startDate>
    <urn:endDate>2026-02-20T00:00:00Z</urn:endDate>
  </urn:getDeleted>
</soapenv:Body>
```

### retrieve()

Get specific records by ID with specific fields:

```xml
<soapenv:Body>
  <urn:retrieve>
    <urn:fieldList>Id, Name, Industry, Phone</urn:fieldList>
    <urn:sObjectType>Account</urn:sObjectType>
    <urn:ids>0015g00000AAAAAAA</urn:ids>
    <urn:ids>0015g00000BBBBBBB</urn:ids>
  </urn:retrieve>
</soapenv:Body>
```

---

## Data Types and Null Handling

### Salesforce-to-XML Type Mapping

| Salesforce Type | XML Schema Type | Example |
|-----------------|----------------|---------|
| String | `xsd:string` | `"Hello World"` |
| Boolean | `xsd:boolean` | `true`, `false` |
| Integer | `xsd:int` | `42` |
| Double | `xsd:double` | `3.14` |
| Currency | `xsd:double` | `99.99` |
| Date | `xsd:date` | `2026-02-20` |
| DateTime | `xsd:dateTime` | `2026-02-20T14:30:00.000Z` |
| ID | `tns:ID` | `0015g00000AAAAAAA` |
| Base64 | `xsd:base64Binary` | Base64-encoded data |
| Picklist | `xsd:string` | `"Technology"` |
| Reference (Lookup) | `tns:ID` | `0015g00000AAAAAAA` |

### Setting Null Values

To set a field to null, use the `fieldsToNull` element:

```xml
<urn:sObjects>
  <sobject:type>Account</sobject:type>
  <sobject:Id>0015g00000AAAAAAA</sobject:Id>
  <sobject:fieldsToNull>Phone</sobject:fieldsToNull>
  <sobject:fieldsToNull>Website</sobject:fieldsToNull>
  <sobject:Industry>Technology</sobject:Industry>
</urn:sObjects>
```

> **Important**: Simply omitting a field does NOT set it to null; it means "do not change this field." You must explicitly use `fieldsToNull` to clear a field value.

---

## API Limits

SOAP API shares the same API limits as REST API:

| Limit | Details |
|-------|---------|
| API calls per 24 hours | Based on edition and licenses |
| Records per DML call | 200 (create, update, upsert, delete) |
| Records per retrieve() | 2,000 |
| Query batch size | 200-2,000 (default 200) |
| SOQL query length | 100,000 characters |
| SOSL search length | 20,000 characters |
| Request size | 50 MB |
| Response size | No hard limit (use smaller batches if issues) |

### Checking Limits

Use the `getLimitInfo` response header or the REST API `/limits` endpoint. The SOAP API response includes limit information in the `LimitInfoHeader`:

```xml
<soapenv:Header>
  <LimitInfoHeader>
    <limitInfo>
      <current>145</current>
      <limit>15000</limit>
      <type>API REQUESTS</type>
    </limitInfo>
  </LimitInfoHeader>
</soapenv:Header>
```

---

## Error Handling in SOAP API

### SOAP Fault Response

System-level errors return a SOAP fault:

```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:sf="urn:fault.partner.soap.sforce.com">
  <soapenv:Body>
    <soapenv:Fault>
      <faultcode>sf:INVALID_LOGIN</faultcode>
      <faultstring>INVALID_LOGIN: Invalid username, password, security token; or user locked out.</faultstring>
      <detail>
        <sf:LoginFault>
          <sf:exceptionCode>INVALID_LOGIN</sf:exceptionCode>
          <sf:exceptionMessage>Invalid username, password, security token; or user locked out.</sf:exceptionMessage>
        </sf:LoginFault>
      </detail>
    </soapenv:Fault>
  </soapenv:Body>
</soapenv:Envelope>
```

### DML Operation Errors

DML errors are returned per-record in the `SaveResult`:

```xml
<createResponse>
  <result>
    <errors>
      <message>Required fields are missing: [Name]</message>
      <statusCode>REQUIRED_FIELD_MISSING</statusCode>
      <fields>Name</fields>
    </errors>
    <id xsi:nil="true"/>
    <success>false</success>
  </result>
</createResponse>
```

### Common SOAP Fault Codes

| Fault Code | Description |
|------------|-------------|
| `INVALID_LOGIN` | Bad username/password/token |
| `LOGIN_MUST_USE_SECURITY_TOKEN` | Security token required |
| `INVALID_SESSION_ID` | Session expired |
| `SERVER_UNAVAILABLE` | Salesforce maintenance/outage |
| `REQUEST_LIMIT_EXCEEDED` | API call limit reached |
| `API_CURRENTLY_DISABLED` | API not enabled |

---

## Complete SOAP API Example (curl)

### Login and Query with curl

```bash
# Step 1: Login
LOGIN_RESPONSE=$(curl -s -X POST https://login.salesforce.com/services/Soap/u/62.0 \
  -H "Content-Type: text/xml; charset=UTF-8" \
  -H "SOAPAction: login" \
  -d '<?xml version="1.0" encoding="utf-8"?>
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
                  xmlns:urn="urn:partner.soap.sforce.com">
  <soapenv:Body>
    <urn:login>
      <urn:username>user@example.com</urn:username>
      <urn:password>passwordSECURITY_TOKEN</urn:password>
    </urn:login>
  </soapenv:Body>
</soapenv:Envelope>')

# Extract session ID and server URL (using xmllint or similar)
SESSION_ID=$(echo "$LOGIN_RESPONSE" | grep -oP '<sessionId>\K[^<]+')
SERVER_URL=$(echo "$LOGIN_RESPONSE" | grep -oP '<serverUrl>\K[^<]+')

# Step 2: Query
curl -s -X POST "$SERVER_URL" \
  -H "Content-Type: text/xml; charset=UTF-8" \
  -H "SOAPAction: query" \
  -d "<?xml version=\"1.0\" encoding=\"utf-8\"?>
<soapenv:Envelope xmlns:soapenv=\"http://schemas.xmlsoap.org/soap/envelope/\"
                  xmlns:urn=\"urn:partner.soap.sforce.com\">
  <soapenv:Header>
    <urn:SessionHeader>
      <urn:sessionId>$SESSION_ID</urn:sessionId>
    </urn:SessionHeader>
  </soapenv:Header>
  <soapenv:Body>
    <urn:query>
      <urn:queryString>SELECT Id, Name, Industry FROM Account LIMIT 5</urn:queryString>
    </urn:query>
  </soapenv:Body>
</soapenv:Envelope>"
```

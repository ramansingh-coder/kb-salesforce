# Salesforce WSDL Reference

## Overview

A WSDL (Web Services Description Language) file defines the operations, data types, and messages available in a SOAP web service. Salesforce provides several WSDL files, each serving different purposes. The WSDL is used by client tools to generate strongly-typed proxy classes that simplify API interactions.

---

## Types of Salesforce WSDLs

| WSDL | Purpose | Path Indicator | Typed |
|------|---------|----------------|-------|
| **Enterprise WSDL** | Org-specific, strongly-typed | `/c/` | Strongly typed |
| **Partner WSDL** | Generic, loosely-typed | `/u/` | Loosely typed |
| **Metadata API WSDL** | Deploy/retrieve metadata | `/m/` | Strongly typed |
| **Tooling API WSDL** | Developer tools, debugging | `/T/` | Strongly typed |
| **Apex WSDL** | Execute anonymous Apex | `/s/` | Strongly typed |

---

## Downloading the Enterprise WSDL

The Enterprise WSDL is specific to your org and includes all standard and custom objects, fields, and types.

### Steps

1. Log in to Salesforce.
2. Navigate to **Setup**.
3. In the Quick Find box, type **API**.
4. Click **API** under Integrations.
5. Click **Generate Enterprise WSDL**.
6. Optionally select specific packages to include.
7. Click **Generate**.
8. Save the file as `enterprise.wsdl`.

### Alternative: Download via URL

```
https://yourinstance.my.salesforce.com/services/wsdl/enterprise
```

> **Note**: The Enterprise WSDL must be regenerated whenever you add or modify custom objects, custom fields, or record types. Each change to the schema changes the WSDL.

---

## Downloading the Partner WSDL

The Partner WSDL is generic and works across all Salesforce orgs without modification.

### Steps

1. Log in to Salesforce.
2. Navigate to **Setup > API**.
3. Click **Generate Partner WSDL**.
4. Save the file as `partner.wsdl`.

### Alternative: Download via URL

```
https://yourinstance.my.salesforce.com/services/wsdl/partner
```

---

## Enterprise WSDL vs Partner WSDL

### Comparison Table

| Feature | Enterprise WSDL | Partner WSDL |
|---------|----------------|--------------|
| **Typing** | Strongly typed | Loosely typed (generic sObject) |
| **Object definitions** | Explicit classes for each object | Generic sObject with type field |
| **Field access** | Direct property access (`account.Name`) | Key-value access (`sObject.getField("Name")`) |
| **Compile-time checks** | Yes | No |
| **Org-specific** | Yes (tied to specific org schema) | No (generic across all orgs) |
| **Custom objects/fields** | Included as typed classes | Accessed via generic sObject |
| **Regeneration needed** | After any schema change | Never (version-specific only) |
| **Best for** | Single-org integrations | ISVs, AppExchange apps, multi-org tools |
| **File size** | Large (includes all schema definitions) | Small (generic types only) |
| **Performance** | Slightly better (no type resolution) | Slightly slower (runtime type checking) |

### Enterprise WSDL Code Example (Java)

```java
// Strongly typed - compile-time checks
Account account = new Account();
account.setName("Acme Corporation");
account.setIndustry("Technology");
account.setPhone("(555) 123-4567");

SaveResult[] results = connection.create(new SObject[] { account });
```

### Partner WSDL Code Example (Java)

```java
// Loosely typed - runtime flexibility
SObject account = new SObject();
account.setType("Account");
account.setField("Name", "Acme Corporation");
account.setField("Industry", "Technology");
account.setField("Phone", "(555) 123-4567");

SaveResult[] results = connection.create(new SObject[] { account });
```

### When to Use Enterprise WSDL

- Building integration for a single Salesforce org
- Want compile-time type checking and IDE auto-complete
- Working with a fixed, known schema
- Internal enterprise integrations
- Schema changes are infrequent

### When to Use Partner WSDL

- Building AppExchange packages (ISV)
- Integration must work across multiple orgs with different schemas
- Building generic tools (data loaders, admin tools)
- Need runtime flexibility to handle unknown objects/fields
- Schema changes frequently and regenerating WSDL is impractical

---

## Generating Client Code

### Java (JAX-WS / wsimport)

```bash
# Using wsimport (included with JDK)
wsimport -d output_dir -p com.example.salesforce enterprise.wsdl

# Using Apache CXF
wsdl2java -d output_dir -p com.example.salesforce enterprise.wsdl
```

### Java (Salesforce WSC - Web Service Connector)

The recommended approach for Java is to use the Salesforce WSC library:

```bash
# Download WSC
# https://github.com/forcedotcom/wsc

# Generate Java stubs from Enterprise WSDL
java -classpath force-wsc.jar com.sforce.ws.tools.wsdlc enterprise.wsdl enterprise.jar

# Generate Java stubs from Partner WSDL
java -classpath force-wsc.jar com.sforce.ws.tools.wsdlc partner.wsdl partner.jar
```

#### Java Connection Example (Enterprise)

```java
import com.sforce.soap.enterprise.*;
import com.sforce.soap.enterprise.sobject.*;
import com.sforce.ws.*;

ConnectorConfig config = new ConnectorConfig();
config.setUsername("user@example.com");
config.setPassword("passwordSECURITY_TOKEN");
config.setAuthEndpoint("https://login.salesforce.com/services/Soap/c/62.0");

EnterpriseConnection connection = new EnterpriseConnection(config);

// Query accounts
QueryResult qr = connection.query("SELECT Id, Name FROM Account LIMIT 10");
for (SObject record : qr.getRecords()) {
    Account acct = (Account) record;
    System.out.println(acct.getName());
}
```

#### Java Connection Example (Partner)

```java
import com.sforce.soap.partner.*;
import com.sforce.soap.partner.sobject.*;
import com.sforce.ws.*;

ConnectorConfig config = new ConnectorConfig();
config.setUsername("user@example.com");
config.setPassword("passwordSECURITY_TOKEN");
config.setAuthEndpoint("https://login.salesforce.com/services/Soap/u/62.0");

PartnerConnection connection = new PartnerConnection(config);

// Query accounts
QueryResult qr = connection.query("SELECT Id, Name FROM Account LIMIT 10");
for (SObject record : qr.getRecords()) {
    System.out.println(record.getField("Name"));
}
```

### .NET (C#)

#### Using Visual Studio

1. Right-click the project in Solution Explorer.
2. Select **Add > Service Reference** (or **Connected Service**).
3. Click **Advanced > Add Web Reference**.
4. Enter the WSDL URL or browse to the local WSDL file.
5. Set the namespace (e.g., `SalesforceEnterprise`).
6. Click **Add Reference**.

#### Using svcutil.exe

```cmd
svcutil.exe enterprise.wsdl /out:SalesforceProxy.cs /namespace:*,SalesforceEnterprise
```

#### Using dotnet-svcutil (.NET Core)

```bash
dotnet tool install --global dotnet-svcutil
dotnet-svcutil enterprise.wsdl --namespace "*,SalesforceEnterprise"
```

#### C# Example

```csharp
using SalesforceEnterprise;

var client = new SforceServiceClient();
var loginResult = client.login("user@example.com", "passwordSECURITY_TOKEN");

// Set endpoint to server URL from login result
client.Endpoint.Address = new EndpointAddress(loginResult.serverUrl);

// Set session header
var sessionHeader = new SessionHeader { sessionId = loginResult.sessionId };

// Query
var queryResult = client.query(sessionHeader, null, null,
    "SELECT Id, Name FROM Account LIMIT 10");

foreach (var record in queryResult.records)
{
    var account = (Account)record;
    Console.WriteLine(account.Name);
}
```

### Python (zeep)

The `zeep` library is the most popular Python SOAP client:

```bash
pip install zeep
```

#### Partner WSDL Example

```python
from zeep import Client, Settings
from zeep.transports import Transport
from requests import Session

# Create client from Partner WSDL
settings = Settings(strict=False, xml_huge_tree=True)
client = Client('partner.wsdl', settings=settings)

# Login
login_result = client.service.login(
    username='user@example.com',
    password='passwordSECURITY_TOKEN'
)

session_id = login_result.sessionId
server_url = login_result.serverUrl

# Create a new client pointing to the instance URL
session = Session()
session.headers.update({
    'Content-Type': 'text/xml; charset=UTF-8'
})

client = Client(
    'partner.wsdl',
    settings=settings,
    transport=Transport(session=session)
)
client.service._binding_options['address'] = server_url

# Set session header
session_header = client.get_element('ns0:SessionHeader')(sessionId=session_id)

# Query
query_result = client.service.query(
    queryString='SELECT Id, Name, Industry FROM Account LIMIT 5',
    _soapheaders=[session_header]
)

for record in query_result.records:
    print(f"Account: {record.Name}")
```

#### Enterprise WSDL Example

```python
from zeep import Client, Settings

settings = Settings(strict=False, xml_huge_tree=True)
client = Client('enterprise.wsdl', settings=settings)

# Login
login_result = client.service.login(
    username='user@example.com',
    password='passwordSECURITY_TOKEN'
)

# Re-create client with instance URL
client.service._binding_options['address'] = login_result.serverUrl

session_header = client.get_element('ns0:SessionHeader')(
    sessionId=login_result.sessionId
)

# Create Account (strongly typed)
account_type = client.get_type('ns0:Account')
new_account = account_type(
    Name='Acme Corporation',
    Industry='Technology',
    Phone='(555) 123-4567'
)

result = client.service.create(
    sObjects=[new_account],
    _soapheaders=[session_header]
)

print(f"Created Account ID: {result[0].id}")
```

### PHP (SoapClient)

```php
<?php
$wsdl = 'enterprise.wsdl';
$client = new SoapClient($wsdl, [
    'trace' => true,
    'exceptions' => true,
]);

// Login
$loginResult = $client->login([
    'username' => 'user@example.com',
    'password' => 'passwordSECURITY_TOKEN'
]);

// Set endpoint and session
$client->__setLocation($loginResult->result->serverUrl);
$sessionHeader = new SoapHeader(
    'urn:enterprise.soap.sforce.com',
    'SessionHeader',
    ['sessionId' => $loginResult->result->sessionId]
);
$client->__setSoapHeaders($sessionHeader);

// Query
$queryResult = $client->query([
    'queryString' => 'SELECT Id, Name FROM Account LIMIT 5'
]);

foreach ($queryResult->result->records as $record) {
    echo $record->Name . "\n";
}
?>
```

---

## Key Complex Types

### sObject (Partner WSDL)

The generic sObject type used in the Partner WSDL:

```xml
<complexType name="sObject">
  <sequence>
    <element name="type" type="xsd:string"/>
    <element name="fieldsToNull" type="xsd:string" minOccurs="0" maxOccurs="unbounded"/>
    <element name="Id" type="tns:ID" nillable="true"/>
    <any namespace="##other" minOccurs="0" maxOccurs="unbounded" processContents="lax"/>
  </sequence>
</complexType>
```

### QueryResult

Returned by `query()` and `queryMore()`:

```xml
<complexType name="QueryResult">
  <sequence>
    <element name="done" type="xsd:boolean"/>
    <element name="queryLocator" type="tns:QueryLocator" nillable="true"/>
    <element name="records" type="tns:sObject" minOccurs="0" maxOccurs="unbounded"/>
    <element name="size" type="xsd:int"/>
  </sequence>
</complexType>
```

| Field | Description |
|-------|-------------|
| `done` | `true` if all records have been returned |
| `queryLocator` | Pass to `queryMore()` if `done` is `false` |
| `records` | Array of sObject records |
| `size` | Total number of records matching the query |

### SaveResult

Returned by `create()`, `update()`, and `upsert()`:

```xml
<complexType name="SaveResult">
  <sequence>
    <element name="errors" type="tns:Error" minOccurs="0" maxOccurs="unbounded"/>
    <element name="id" type="tns:ID" nillable="true"/>
    <element name="success" type="xsd:boolean"/>
  </sequence>
</complexType>
```

| Field | Description |
|-------|-------------|
| `success` | `true` if the operation succeeded |
| `id` | Salesforce ID of the record (null if failed) |
| `errors` | Array of Error objects (empty if success) |

### UpsertResult

Extends SaveResult with a `created` flag:

```xml
<complexType name="UpsertResult">
  <sequence>
    <element name="created" type="xsd:boolean"/>
    <element name="errors" type="tns:Error" minOccurs="0" maxOccurs="unbounded"/>
    <element name="id" type="tns:ID" nillable="true"/>
    <element name="success" type="xsd:boolean"/>
  </sequence>
</complexType>
```

### DeleteResult

Returned by `delete()`:

```xml
<complexType name="DeleteResult">
  <sequence>
    <element name="errors" type="tns:Error" minOccurs="0" maxOccurs="unbounded"/>
    <element name="id" type="tns:ID" nillable="true"/>
    <element name="success" type="xsd:boolean"/>
  </sequence>
</complexType>
```

### Error

The error type included in result objects:

```xml
<complexType name="Error">
  <sequence>
    <element name="fields" type="xsd:string" minOccurs="0" maxOccurs="unbounded"/>
    <element name="message" type="xsd:string"/>
    <element name="statusCode" type="tns:StatusCode"/>
  </sequence>
</complexType>
```

### LoginResult

Returned by `login()`:

```xml
<complexType name="LoginResult">
  <sequence>
    <element name="metadataServerUrl" type="xsd:string"/>
    <element name="passwordExpired" type="xsd:boolean"/>
    <element name="sandbox" type="xsd:boolean"/>
    <element name="serverUrl" type="xsd:string"/>
    <element name="sessionId" type="xsd:string"/>
    <element name="userId" type="tns:ID"/>
    <element name="userInfo" type="tns:GetUserInfoResult" nillable="true"/>
  </sequence>
</complexType>
```

### DescribeSObjectResult

Returned by `describeSObject()`:

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | API name of the object |
| `label` | string | Display label |
| `labelPlural` | string | Plural label |
| `keyPrefix` | string | 3-character ID prefix |
| `fields` | Field[] | Array of field definitions |
| `childRelationships` | ChildRelationship[] | Related child objects |
| `recordTypeInfos` | RecordTypeInfo[] | Available record types |
| `createable` | boolean | Can create records |
| `updateable` | boolean | Can update records |
| `deletable` | boolean | Can delete records |
| `queryable` | boolean | Can query records |
| `searchable` | boolean | Can search records |

---

## Metadata API WSDL

The Metadata API WSDL is used for deploying and retrieving metadata (Apex classes, triggers, objects, fields, page layouts, etc.).

### Downloading

1. Navigate to **Setup > API**.
2. Click **Generate Metadata WSDL**.
3. Save as `metadata.wsdl`.

Or via URL:

```
https://yourinstance.my.salesforce.com/services/wsdl/metadata
```

### Endpoint

```
https://{instance}.my.salesforce.com/services/Soap/m/{version}/{orgId}
```

### Key Operations

| Operation | Description |
|-----------|-------------|
| `deploy()` | Deploy metadata from a zip file |
| `retrieve()` | Retrieve metadata as a zip file |
| `createMetadata()` | Create metadata components |
| `updateMetadata()` | Update metadata components |
| `deleteMetadata()` | Delete metadata components |
| `listMetadata()` | List metadata of a given type |
| `describeMetadata()` | Describe available metadata types |
| `checkDeployStatus()` | Check status of a deployment |
| `checkRetrieveStatus()` | Check status of a retrieval |

### Example: List Custom Objects

```xml
<soapenv:Body>
  <met:listMetadata>
    <met:queries>
      <met:type>CustomObject</met:type>
    </met:queries>
    <met:asOfVersion>62.0</met:asOfVersion>
  </met:listMetadata>
</soapenv:Body>
```

---

## Tooling API WSDL

The Tooling API WSDL provides access to developer tools, debugging, and programmatic access to Salesforce metadata that is typically accessed through the Developer Console.

### Downloading

Navigate to:

```
https://yourinstance.my.salesforce.com/services/wsdl/tooling
```

### Endpoint

```
https://{instance}.my.salesforce.com/services/Soap/T/{version}/{orgId}
```

### Key Operations

| Operation | Description |
|-----------|-------------|
| `query()` | Query tooling objects (ApexClass, ApexTrigger, etc.) |
| `create()` | Create tooling objects |
| `update()` | Update tooling objects |
| `delete()` | Delete tooling objects |
| `executeAnonymous()` | Execute anonymous Apex code |
| `runTests()` | Run Apex tests |
| `completions()` | Code completions (IntelliSense) |

### Key Tooling Objects

| Object | Description |
|--------|-------------|
| `ApexClass` | Apex classes |
| `ApexTrigger` | Apex triggers |
| `ApexComponent` | Visualforce components |
| `ApexPage` | Visualforce pages |
| `CustomField` | Custom field definitions |
| `CustomObject` | Custom object definitions |
| `ValidationRule` | Validation rules |
| `WorkflowRule` | Workflow rules |
| `FlowDefinition` | Flow definitions |
| `ApexTestResult` | Test execution results |
| `ApexCodeCoverage` | Code coverage results |
| `TraceFlag` | Debug log trace flags |
| `ApexLog` | Debug logs |

### Example: Query Apex Classes

```xml
<soapenv:Body>
  <tooling:query>
    <tooling:queryString>SELECT Id, Name, Body, ApiVersion FROM ApexClass WHERE Name LIKE '%Controller%'</tooling:queryString>
  </tooling:query>
</soapenv:Body>
```

### Example: Execute Anonymous Apex

```xml
<soapenv:Body>
  <tooling:executeAnonymous>
    <tooling:String>
      List&lt;Account&gt; accounts = [SELECT Id, Name FROM Account LIMIT 5];
      for (Account a : accounts) {
          System.debug(a.Name);
      }
    </tooling:String>
  </tooling:executeAnonymous>
</soapenv:Body>
```

---

## WSDL Best Practices

1. **Version control your WSDLs**: Store downloaded WSDLs in your source control system.

2. **Regenerate Enterprise WSDL after schema changes**: Any time you add/modify custom objects or fields, download a fresh WSDL.

3. **Use Partner WSDL for multi-org applications**: It avoids WSDL regeneration and works across orgs.

4. **Pin to a specific API version**: Do not automatically upgrade. Test with new versions before migrating.

5. **Cache describe results**: Object metadata rarely changes; cache `describeSObject` results to reduce API calls.

6. **Use OAuth instead of login()**: Prefer OAuth tokens with the SOAP `SessionHeader` over the `login()` call for better security.

7. **Handle WSDL complexity**: Enterprise WSDLs for orgs with many custom objects can be very large (10+ MB). Some SOAP tools may struggle with large WSDLs. Consider using the Partner WSDL if this is an issue.

8. **Test with sandbox WSDLs**: Always develop and test against sandbox WSDLs first. Production WSDLs may differ if sandboxes are not fully refreshed.

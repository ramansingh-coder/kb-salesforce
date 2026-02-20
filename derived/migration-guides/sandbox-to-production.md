# Sandbox to Production Deployment Guide

## Overview

This guide covers best practices for deploying metadata and data from Salesforce sandboxes to production environments, including sandbox types, deployment tools, CI/CD patterns, testing requirements, and rollback strategies.

---

## Sandbox Types

| Sandbox Type | Data | Metadata | Refresh Interval | Storage | Best For |
|-------------|------|----------|-------------------|---------|----------|
| Developer | No data | Full copy | 1 day | 200 MB | Individual development, unit testing |
| Developer Pro | No data | Full copy | 1 day | 1 GB | Larger development, integration testing |
| Partial Copy | Sample data (template) | Full copy | 5 days | 5 GB | Testing with representative data |
| Full Copy | Full production data | Full copy | 29 days | Same as production | UAT, staging, performance testing |

### Sandbox Selection Guide

| Use Case | Recommended Sandbox |
|----------|-------------------|
| Feature development | Developer |
| Apex code development and testing | Developer or Developer Pro |
| Integration testing with external systems | Developer Pro or Partial Copy |
| Data migration testing | Partial Copy or Full Copy |
| User acceptance testing (UAT) | Full Copy |
| Performance and load testing | Full Copy |
| Staging / pre-production validation | Full Copy |
| Training | Partial Copy |

---

## Metadata vs Data

### Metadata (Configuration and Code)

Metadata represents the structure and behavior of your Salesforce org. It is deployed between environments using deployment tools.

| Metadata Type | Examples |
|---------------|---------|
| Custom Objects & Fields | Custom objects, custom fields, picklist values, page layouts |
| Apex Code | Classes, triggers, test classes |
| Lightning Components | Aura components, LWC (Lightning Web Components) |
| Flows & Process Builder | Automation definitions |
| Validation Rules | Field-level validation logic |
| Approval Processes | Approval step definitions |
| Profiles & Permission Sets | User access configurations |
| Reports & Dashboards | Reporting definitions |
| Email Templates | Template definitions |
| Custom Settings & Custom Metadata | Configuration records |
| Static Resources | Files, JavaScript libraries, CSS |

### Data (Records)

Data represents actual records stored in your org. Data is NOT deployed via metadata tools; it requires separate data migration.

| Data Type | Migration Method |
|-----------|-----------------|
| Standard object records | Data Loader, Bulk API, sf CLI |
| Custom object records | Data Loader, Bulk API, sf CLI |
| Custom Settings (list type) | Data Loader or deployment |
| Custom Metadata Types | Deployable as metadata |
| Reference/lookup data | Data Loader before go-live |

---

## Deployment Tools

### Change Sets

**Best For:** Simple deployments, admin-driven changes, orgs without CI/CD.

**How It Works:**
1. Create an Outbound Change Set in the source sandbox.
2. Add components (fields, objects, Apex classes, flows, etc.).
3. Upload the Change Set to the target org.
4. In the target org, open Inbound Change Sets and deploy.

**Change Set Process:**

```
Source Sandbox                          Target Org (Production)
+-------------------+                  +-------------------+
| 1. Create         |                  |                   |
|    Outbound       |                  |                   |
|    Change Set     |                  |                   |
|                   |                  |                   |
| 2. Add Components |                  |                   |
|                   |                  |                   |
| 3. Upload         | -- Transfer -->  | 4. Inbound        |
|                   |                  |    Change Set     |
|                   |                  |                   |
|                   |                  | 5. Validate       |
|                   |                  |    (Run Tests)    |
|                   |                  |                   |
|                   |                  | 6. Deploy         |
+-------------------+                  +-------------------+
```

**Limitations:**
- No version control
- Cannot delete components (only add or modify)
- Manual process, error-prone for complex deployments
- No rollback mechanism
- One-way (cannot pull changes back)

### Salesforce CLI (sf / sfdx)

**Best For:** Developer-driven deployments, CI/CD pipelines, source-tracked development.

**Key Commands:**

```bash
# Authenticate to an org
sf org login web --alias production --instance-url https://login.salesforce.com

# Retrieve metadata from an org
sf project retrieve start --metadata ApexClass --target-org production

# Deploy metadata to an org
sf project deploy start --source-dir force-app --target-org production

# Deploy with specific test classes
sf project deploy start --source-dir force-app --target-org production \
  --test-level RunSpecifiedTests --tests MyTestClass1 MyTestClass2

# Deploy and run all tests
sf project deploy start --source-dir force-app --target-org production \
  --test-level RunLocalTests

# Check deployment status
sf project deploy report --job-id 0Afxx000000XXXXX

# Quick deploy (after successful validation)
sf project deploy quick --job-id 0Afxx000000XXXXX --target-org production

# Validate without deploying (dry run)
sf project deploy validate --source-dir force-app --target-org production \
  --test-level RunLocalTests
```

**Project Structure (sfdx-project.json):**

```json
{
  "packageDirectories": [
    {
      "path": "force-app",
      "default": true
    }
  ],
  "namespace": "",
  "sfdcLoginUrl": "https://login.salesforce.com",
  "sourceApiVersion": "62.0"
}
```

**Metadata Source Directory Layout:**

```
force-app/
├── main/
│   └── default/
│       ├── classes/
│       │   ├── MyClass.cls
│       │   └── MyClass.cls-meta.xml
│       ├── triggers/
│       │   ├── MyTrigger.trigger
│       │   └── MyTrigger.trigger-meta.xml
│       ├── lwc/
│       │   └── myComponent/
│       │       ├── myComponent.html
│       │       ├── myComponent.js
│       │       └── myComponent.js-meta.xml
│       ├── objects/
│       │   └── MyObject__c/
│       │       ├── MyObject__c.object-meta.xml
│       │       └── fields/
│       │           └── MyField__c.field-meta.xml
│       ├── flows/
│       │   └── My_Flow.flow-meta.xml
│       └── permissionsets/
│           └── MyPermSet.permissionset-meta.xml
```

### Metadata API (Direct)

**Best For:** Programmatic deployments, custom tooling.

```bash
# Deploy a zip package
curl -X POST https://yourinstance.my.salesforce.com/services/Soap/m/62.0 \
  -H "Content-Type: text/xml" \
  -H "SOAPAction: deploy" \
  --data-binary @deploy-request.xml
```

### Third-Party Tools

| Tool | Type | Best For |
|------|------|----------|
| Gearset | DevOps platform | Comparison-based deployments, release management |
| Copado | DevOps platform | Enterprise CI/CD, multi-org management |
| Flosum | DevOps platform | Version control, release management |
| AutoRABIT | DevOps platform | CI/CD, data migration, compliance |
| VS Code + SF Extensions | IDE | Developer-centric workflow |

---

## CI/CD Patterns

### Basic CI/CD Pipeline

```
Developer commits code to Git
  |
  v
CI Server detects change (GitHub Actions, Jenkins, GitLab CI)
  |
  v
Authenticate to Salesforce sandbox (JWT or SFDX auth)
  |
  v
Deploy to Developer/QA sandbox
  |
  v
Run Apex tests
  |
  v
Tests pass? --No--> Fail build, notify developer
  |
  Yes
  |
  v
Deploy to Staging/UAT sandbox
  |
  v
Run full test suite
  |
  v
Tests pass? --No--> Fail build, notify team
  |
  Yes
  |
  v
Manual approval gate (for production)
  |
  v
Deploy to Production (with tests)
  |
  v
Post-deploy validation
```

### GitHub Actions Example

```yaml
name: Salesforce Deployment
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Salesforce CLI
        run: npm install -g @salesforce/cli

      - name: Authenticate
        run: |
          echo "${{ secrets.SFDX_AUTH_URL }}" > auth.txt
          sf org login sfdx-url --sfdx-url-file auth.txt --alias target-org

      - name: Validate Deployment
        run: |
          sf project deploy validate \
            --source-dir force-app \
            --target-org target-org \
            --test-level RunLocalTests

  deploy:
    needs: validate
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Salesforce CLI
        run: npm install -g @salesforce/cli

      - name: Authenticate
        run: |
          echo "${{ secrets.SFDX_AUTH_URL }}" > auth.txt
          sf org login sfdx-url --sfdx-url-file auth.txt --alias target-org

      - name: Deploy to Production
        run: |
          sf project deploy start \
            --source-dir force-app \
            --target-org target-org \
            --test-level RunLocalTests
```

### Branching Strategy

```
main (production)
  |
  +-- develop (integration branch)
       |
       +-- feature/JIRA-123-new-field
       +-- feature/JIRA-456-apex-trigger
       +-- bugfix/JIRA-789-fix-validation
```

| Branch | Purpose | Deploys To |
|--------|---------|------------|
| `feature/*` | Individual feature development | Developer sandbox |
| `develop` | Integration of completed features | QA / Integration sandbox |
| `release/*` | Release candidate | UAT / Staging sandbox |
| `main` | Production-ready code | Production |
| `hotfix/*` | Emergency production fixes | Production (fast-track) |

---

## Testing Requirements

### Apex Test Coverage

Salesforce requires a minimum of 75% overall Apex code coverage to deploy to production. Best practice is to target 85% or higher.

| Requirement | Value |
|-------------|-------|
| Minimum overall coverage | 75% |
| Minimum per-class coverage | No minimum (but 0% classes can block deploy) |
| Recommended target | 85%+ |
| Trigger coverage | Every trigger should have test coverage |

### Test Levels for Deployment

| Test Level | Description | When to Use |
|------------|-------------|-------------|
| `NoTestRun` | Skip all tests | Metadata-only changes (no Apex); requires special permission |
| `RunSpecifiedTests` | Run only named test classes | When you know exactly which tests cover your changes |
| `RunLocalTests` | Run all non-managed-package tests | Standard production deployments |
| `RunAllTestsInOrg` | Run every test (including managed packages) | Comprehensive validation; longer execution time |

### Test Best Practices

- Write tests for every Apex class and trigger.
- Test both positive (happy path) and negative (error) scenarios.
- Use `@isTest` annotation on test classes and methods.
- Use `Test.startTest()` and `Test.stopTest()` to reset governor limits.
- Create test data within each test method (do not rely on org data).
- Use `@TestSetup` for shared test data across methods in a class.
- Assert expected outcomes with `System.assertEquals()` and `System.assert()`.

```apex
@isTest
private class AccountTriggerTest {

    @TestSetup
    static void setup() {
        Account a = new Account(Name = 'Test Account', Industry = 'Technology');
        insert a;
    }

    @isTest
    static void testAccountInsert() {
        Test.startTest();
        Account a = new Account(Name = 'New Test Account');
        insert a;
        Test.stopTest();

        Account result = [SELECT Id, Name FROM Account WHERE Name = 'New Test Account'];
        System.assertNotEquals(null, result, 'Account should have been created');
    }
}
```

---

## Deployment Best Practices

### Pre-Deployment Checklist

- [ ] All Apex tests pass in the source sandbox
- [ ] Code coverage is at 75% or higher (target 85%+)
- [ ] All components are included in the deployment package
- [ ] Dependencies are accounted for (e.g., custom field before validation rule)
- [ ] Validate deployment before executing (dry run)
- [ ] Schedule deployment during low-usage hours
- [ ] Notify stakeholders of the deployment window
- [ ] Document all changes being deployed
- [ ] Prepare rollback plan

### Deployment Order (Dependencies)

Deploy components in dependency order:

```
1. Custom Objects and Fields
2. Record Types and Page Layouts
3. Apex Classes (utility classes first, then service classes)
4. Apex Triggers
5. Validation Rules
6. Flows and Process Builder
7. Approval Processes
8. Permission Sets and Profiles
9. Reports and Dashboards
10. Lightning Components (LWC/Aura)
```

### Validate Before Deploying

Always run a validation (dry run) before the actual deployment:

```bash
# Validate without deploying
sf project deploy validate \
  --source-dir force-app \
  --target-org production \
  --test-level RunLocalTests

# If validation succeeds, quick deploy using the validation job ID
sf project deploy quick --job-id 0Afxx000000XXXXX --target-org production
```

This separates the test execution (which can take time) from the actual deployment, reducing the production deployment window.

---

## Rollback Strategies

### Understanding Salesforce Rollback Limitations

Salesforce does not provide a native one-click rollback for deployments. Rollback strategies must be planned in advance.

### Strategy 1: Reverse Deployment

Deploy the previous version of the metadata from version control:

```bash
# Checkout the previous version
git checkout HEAD~1 -- force-app/

# Deploy the previous version
sf project deploy start --source-dir force-app --target-org production --test-level RunLocalTests
```

### Strategy 2: Destructive Changes

Remove components that were added in the failed deployment:

**destructiveChanges.xml:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types>
        <members>MyNewClass</members>
        <name>ApexClass</name>
    </types>
    <types>
        <members>MyObject__c.MyNewField__c</members>
        <name>CustomField</name>
    </types>
    <version>62.0</version>
</Package>
```

```bash
sf project deploy start \
  --metadata-dir destructive/ \
  --target-org production \
  --test-level RunLocalTests
```

### Strategy 3: Feature Flags

Use Custom Settings or Custom Metadata Types as feature flags:

```apex
// Check feature flag before executing new logic
if (Feature_Flags__c.getInstance().Enable_New_Trigger__c) {
    // New trigger logic
} else {
    // Original logic (fallback)
}
```

This allows you to disable new functionality without a deployment.

### Strategy 4: Quick Disable

For emergency situations, disable specific components via Setup:

| Component | Disable Method |
|-----------|---------------|
| Apex Trigger | Cannot disable via UI; must deploy with logic bypassed |
| Flow | Deactivate via Setup > Flows |
| Process Builder | Deactivate via Setup > Process Builder |
| Validation Rule | Deactivate via Setup > Object Manager > Validation Rules |
| Approval Process | Deactivate via Setup > Approval Processes |

---

## Post-Deployment Validation

- [ ] Verify all components deployed successfully (check deployment status)
- [ ] Run smoke tests on key business processes
- [ ] Verify new fields, objects, and layouts are visible to appropriate users
- [ ] Test automation (triggers, flows) with real-world scenarios
- [ ] Check for unexpected errors in debug logs
- [ ] Monitor Apex exception emails for 24-48 hours
- [ ] Validate integrations still function correctly
- [ ] Confirm reports and dashboards display updated data
- [ ] Communicate deployment completion to stakeholders

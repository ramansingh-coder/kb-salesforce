# Real-Time vs Batch Integration Patterns

This guide helps you decide when to use real-time versus batch integration patterns with Salesforce, including decision matrices, performance considerations, and architecture recommendations.

---

## Real-Time Patterns

Real-time patterns deliver data with low latency (seconds to minutes). They are suited for interactive applications, event-driven architectures, and scenarios where immediate data consistency matters.

### REST API

| Attribute | Detail |
|---|---|
| Direction | Inbound and Outbound |
| Latency | Milliseconds (synchronous) |
| Volume per call | 1 record (standard), up to 200 (SObject Collections), up to 25 sub-requests (Composite) |
| Protocol | HTTPS / JSON |
| Authentication | OAuth 2.0 |
| Governor limits | API request limits (per 24-hour rolling period) |

**Best for**: Single-record CRUD, application-triggered reads and writes, user-facing integrations.

### Platform Events

| Attribute | Detail |
|---|---|
| Direction | Inbound (publish to Salesforce) and Outbound (subscribe from Salesforce) |
| Latency | Seconds (asynchronous) |
| Volume | Up to 250,000 events per hour (varies by edition) |
| Protocol | CometD (long-polling) or Pub/Sub API (gRPC) |
| Delivery | At-least-once |
| Retention | 72 hours (default) with replay support |

**Best for**: Event-driven architectures, decoupled integrations, cross-system notifications.

### Change Data Capture (CDC)

| Attribute | Detail |
|---|---|
| Direction | Outbound (Salesforce publishes change events) |
| Latency | Seconds (asynchronous) |
| Volume | Up to 100,000 events per hour per object (varies by edition) |
| Protocol | CometD or Pub/Sub API (gRPC) |
| Delivery | At-least-once |
| Retention | 72 hours (default) with replay support |
| Payload | Only changed fields (for updates) |

**Best for**: Real-time data replication, syncing changes to data warehouses, audit trails.

### Streaming API (PushTopic / Generic Events)

| Attribute | Detail |
|---|---|
| Direction | Outbound |
| Latency | Seconds (asynchronous) |
| Volume | Limited by daily streaming events allocation |
| Protocol | CometD (Bayeux) |
| Status | Legacy -- prefer Platform Events or CDC for new projects |

**Best for**: Legacy integrations, simple filtered change notifications.

### Outbound Messages

| Attribute | Detail |
|---|---|
| Direction | Outbound |
| Latency | Seconds to minutes |
| Volume | Low |
| Protocol | SOAP XML |
| Trigger | Workflow Rule or Flow |
| Retry | Up to 24 hours |

**Best for**: Simple push notifications triggered by record changes, when the target accepts SOAP.

---

## Batch Patterns

Batch patterns process large volumes of data on a scheduled basis. They are suited for data migrations, warehouse loads, and periodic sync operations.

### Bulk API 2.0

| Attribute | Detail |
|---|---|
| Direction | Inbound (insert/update/upsert/delete) and Outbound (query/queryAll) |
| Latency | Minutes to hours (asynchronous) |
| Volume | Millions of records per job |
| Format | CSV |
| Concurrency | Up to 5 concurrent query jobs, 1 active ingest job per object |

**Best for**: Mass data loading, large extracts, initial migrations, nightly syncs.

### Scheduled Apex / Scheduled Jobs

| Attribute | Detail |
|---|---|
| Direction | Outbound (callout from Salesforce) or internal processing |
| Latency | Minutes (scheduled intervals) |
| Volume | Subject to Apex governor limits |
| Minimum interval | 1 hour (scheduled Apex), or more frequent via chained queueable |

**Best for**: Periodic outbound callouts, scheduled data processing within Salesforce.

### Data Loader

| Attribute | Detail |
|---|---|
| Direction | Inbound and Outbound |
| Latency | Manual or scheduled |
| Volume | Up to 5 million records per operation |
| Format | CSV |
| Interface | Desktop application or CLI |

**Best for**: Admin-driven bulk operations, one-time data loads, scheduled imports/exports.

### ETL Tools (MuleSoft, Informatica, Talend, etc.)

| Attribute | Detail |
|---|---|
| Direction | Inbound and Outbound |
| Latency | Scheduled or real-time (depends on tool) |
| Volume | High (uses Bulk API under the hood) |
| Features | Visual mapping, transformation, error handling, scheduling |

**Best for**: Complex transformations, multi-system orchestrations, enterprise integration platforms.

---

## Decision Matrix

Use this matrix to select the right pattern based on your requirements.

### By Volume and Latency

```
                    Low Latency              High Latency
                    (seconds)                (minutes/hours)
                    +-----------------------+-----------------------+
                    |                       |                       |
  Low Volume        |  REST API             |  Data Loader          |
  (< 1,000/day)     |  Outbound Messages    |  Scheduled Export     |
                    |                       |                       |
                    +-----------------------+-----------------------+
                    |                       |                       |
  Medium Volume     |  Platform Events      |  Bulk API 2.0         |
  (1K - 100K/day)   |  Change Data Capture  |  ETL Tools            |
                    |  Composite API        |                       |
                    +-----------------------+-----------------------+
                    |                       |                       |
  High Volume       |  CDC + Pub/Sub API    |  Bulk API 2.0         |
  (100K+/day)       |  (with flow control)  |  ETL Tools            |
                    |                       |  Data Loader (CLI)    |
                    +-----------------------+-----------------------+
```

### By Use Case

| Use Case | Recommended Pattern | Why |
|---|---|---|
| User creates record in external app | REST API | Synchronous, immediate feedback |
| Nightly sync to data warehouse | Bulk API 2.0 query | High volume, batch-friendly |
| Real-time replication to external DB | Change Data Capture | Only changed fields, event-driven |
| Web form submission | Web-to-Lead / Web-to-Case | Built-in, no code needed |
| Order placed in e-commerce system | Platform Events | Decoupled, async processing |
| Initial data migration | Bulk API 2.0 ingest | Designed for millions of records |
| Ad hoc report export | Reports API | Leverages existing report definitions |
| Related record creation (parent + child) | Composite API | Atomic, single API call |
| Bi-directional ongoing sync | CDC (outbound) + REST/Bulk (inbound) | Captures all changes, efficient ingest |
| External data virtualization | Salesforce Connect | No data copy needed |
| Email creates support ticket | Email-to-Case | Built-in, no code needed |

### By Complexity

| Complexity Level | Patterns |
|---|---|
| Low (no code) | Web-to-Lead, Web-to-Case, Email-to-Case, Data Loader, Outbound Messages |
| Medium (some configuration) | Platform Events, CDC, Bulk API 2.0, Scheduled Export |
| High (custom development) | REST API + custom middleware, Composite API orchestration, Streaming API, ETL pipelines |

### By Cost

| Pattern | API Calls Consumed | Additional Cost |
|---|---|---|
| REST API (single) | 1 per record | None (within limits) |
| REST API (SObject Collections) | 1 per 200 records | None |
| Composite API | 1 per 25 sub-requests | None |
| Bulk API 2.0 | 1 per job (not per record) | None |
| Platform Events | Event delivery allocations | May need add-on for high volume |
| CDC | Event delivery allocations | May need add-on for high volume |
| Salesforce Connect | No API calls | Requires license |
| Data Loader | Uses Bulk or REST API under the hood | None |
| ETL Tools | Uses Bulk or REST API under the hood | Tool licensing cost |

---

## Hybrid Approaches

Most real-world integrations combine multiple patterns. Common hybrid architectures include:

### Pattern 1: CDC + Bulk API

- **Ongoing changes**: Subscribe to CDC events for real-time replication.
- **Catch-up / reconciliation**: Run periodic Bulk API 2.0 queries to reconcile any missed events.

```
Normal flow:    Salesforce --[CDC events]--> External DB (real-time)
Reconciliation: External DB --[Bulk query]--> Salesforce (scheduled)
```

### Pattern 2: REST API + Bulk API

- **Interactive operations**: Use REST API for user-triggered single-record operations.
- **Background sync**: Use Bulk API for nightly batch operations.

```
User action:    External App --[REST API]--> Salesforce (real-time)
Nightly sync:   ETL Tool --[Bulk API 2.0]--> Salesforce (batch)
```

### Pattern 3: Platform Events + REST API

- **Event notifications**: Salesforce publishes Platform Events when important changes occur.
- **Data retrieval**: External system receives the event, then calls REST API to fetch full record details.

```
Notification:   Salesforce --[Platform Event]--> External System
Data fetch:     External System --[REST API query]--> Salesforce
```

### Pattern 4: Outbound Messages + REST API Callback

- **Trigger**: Salesforce sends an Outbound Message when a record changes.
- **Enrichment**: External system receives the message, calls back to Salesforce REST API for additional data, processes, and optionally updates Salesforce.

---

## Use Case Mapping by Object

Different Salesforce objects have different integration characteristics.

| Object | Typical Volume | Common Inbound Pattern | Common Outbound Pattern |
|---|---|---|---|
| Account | Medium | REST API / Bulk API upsert | CDC / Bulk API query |
| Contact | Medium-High | REST API / Bulk API upsert | CDC / Bulk API query |
| Opportunity | Medium | REST API / Composite API | CDC / Platform Events |
| Lead | High (marketing) | Web-to-Lead / Bulk API | CDC / Bulk API query |
| Case | Medium | Web-to-Case / Email-to-Case / REST API | CDC / Outbound Messages |
| Order | Medium | Platform Events / REST API | Platform Events / CDC |
| Campaign | Low | REST API / Data Loader | Bulk API query |
| Product2 | Low | Data Loader / REST API | Bulk API query |
| PricebookEntry | Low | Data Loader / REST API | Bulk API query |
| Contract | Low | REST API | CDC |

---

## Performance Considerations

### REST API

- Each call has HTTP overhead (connection, TLS handshake, serialization).
- Use SObject Collections (batch of 200) or Composite API (batch of 25) to reduce call count.
- Connection pooling and HTTP keep-alive improve throughput.
- Response time: typically 100-500ms per call.

### Bulk API 2.0

- Designed for throughput, not latency.
- Records are processed in chunks on the server side.
- Processing time depends on triggers, validation rules, and workflow rules on the object.
- Disable triggers/workflows during large loads if possible (using custom settings or feature flags).

### Platform Events / CDC

- Event delivery latency: typically 1-5 seconds.
- CometD long-polling has higher overhead than gRPC (Pub/Sub API).
- High event volumes may require flow control and backpressure handling.
- Monitor the event delivery metrics in Setup > Platform Events.

### General

| Factor | Impact | Mitigation |
|---|---|---|
| Triggers on target object | Slows inserts/updates | Disable during bulk loads |
| Validation rules | Causes failures if data does not comply | Validate data before sending |
| Workflow rules | Additional processing per record | Consider disabling during migration |
| Process Builder / Flows | Additional processing per record | Consider disabling during migration |
| Sharing rules | Recalculation after ownership changes | Defer sharing calculation |
| Indexes | Improve query performance | Ensure filters use indexed fields |

---

## Governor Limit Implications

### API Request Limits

| Edition | Base | Per User License | Typical Total |
|---|---|---|---|
| Enterprise | 100,000 | +1,000 | 100K - 200K |
| Unlimited | 100,000 | +5,000 | 100K - 600K |
| Performance | 100,000 | +5,000 | 100K - 600K |

### Bulk API Limits

| Limit | Value |
|---|---|
| Concurrent ingest jobs | 5,000 (open + in-progress) |
| Concurrent query jobs | 5 |
| Records per ingest job | 150,000,000 |
| File size per upload | 150 MB |
| Batches per job | Unlimited (single CSV upload) |

### Event Limits

| Limit | Value |
|---|---|
| Platform Event allocations | Varies by edition (e.g., 250K/hour for Enterprise) |
| CDC event allocations | Shared with Platform Events |
| CometD clients | 100 per org |
| Pub/Sub API subscriptions | 100 per org |

### SOQL Query Limits (REST API Context)

| Limit | Value |
|---|---|
| Records returned per query | 2,000 (use pagination for more) |
| SOQL query length | 20,000 characters |
| Timeout | 120 seconds |

---

## Architecture Diagrams

### Real-Time Bidirectional Sync

```
+------------------+                              +------------------+
|                  |  REST API / Composite API     |                  |
|  External        |  --------------------------> |  Salesforce      |
|  System          |                              |                  |
|                  |  CDC / Platform Events        |                  |
|                  |  <--------------------------  |                  |
+------------------+                              +------------------+
        |                                                 |
        v                                                 v
+------------------+                              +------------------+
|  External DB     |                              |  Salesforce DB   |
+------------------+                              +------------------+
```

### Batch ETL Architecture

```
+------------------+         +------------------+         +------------------+
|                  |  Extract|                  |  Load   |                  |
|  Salesforce      | ------> |  ETL Platform    | ------> |  Data Warehouse  |
|  (Bulk API       |  (CSV)  |  (Transform)     |         |                  |
|   query)         |         |                  |         |                  |
+------------------+         +------------------+         +------------------+
                                     |
                                     | Load (Bulk API ingest)
                                     v
                             +------------------+
                             |  Salesforce      |
                             |  (updated data)  |
                             +------------------+
```

### Event-Driven Architecture

```
+------------------+         +------------------+         +------------------+
|                  | publish |                  | trigger |                  |
|  External        | ------> |  Platform Event  | ------> |  Apex Trigger /  |
|  System          |  (REST) |  Bus             |         |  Flow            |
+------------------+         +------------------+         +------------------+
                                     |                            |
                                     | subscribe (CometD/gRPC)   | create/update
                                     v                            v
                             +------------------+         +------------------+
                             |  Another         |         |  Salesforce      |
                             |  External System |         |  Records         |
                             +------------------+         +------------------+
```

---

## Recommendation Table by Scenario

| # | Scenario | Pattern | Rationale |
|---|---|---|---|
| 1 | Mobile app creates/reads single records | REST API | Low volume, needs immediate response |
| 2 | E-commerce order sync (real-time) | Platform Events (inbound) | Decoupled, async, at-least-once delivery |
| 3 | Nightly data warehouse load | Bulk API 2.0 query | High volume, batch-optimized |
| 4 | CRM to ERP sync (ongoing) | CDC (outbound) + REST API (inbound) | Real-time change capture, targeted writes |
| 5 | Marketing automation lead import | Bulk API 2.0 ingest | High volume, batch |
| 6 | Customer portal case creation | Web-to-Case or REST API | Built-in or low-code |
| 7 | Data migration from legacy CRM | Bulk API 2.0 ingest | Millions of records, batch |
| 8 | Real-time dashboard from Salesforce data | CDC + external stream processing | Low-latency change feed |
| 9 | Periodic reconciliation | Bulk API 2.0 query + compare | Catch missed changes, verify consistency |
| 10 | Multi-object transaction (Account + Contact + Opp) | Composite API | Atomic, single call, reference chaining |
| 11 | External data lookup (no copy) | Salesforce Connect | Virtual access, no storage |
| 12 | Email support ticket creation | Email-to-Case | Built-in, no code |
| 13 | Partner data exchange | Platform Events (bidirectional) | Loosely coupled, event-driven |
| 14 | Compliance data export | Scheduled Export or Bulk API query | Full extract for archival |
| 15 | Field service mobile app | REST API (real-time reads/writes) | Interactive, low volume per user |

---

## Related Resources

- [Inbound Integration Guide](./inbound-integration.md)
- [Outbound Integration Guide](./outbound-integration.md)
- [Error Recovery Guide](./error-recovery.md)
- [Data Quality Guide](./data-quality.md)

# ANFS — Dapr Integration Implementation Notes

**Status:** documentation and source review, December 12, 2026; no runtime validation.

## 1. PostgreSQL v1 findings

- [Component specification](https://docs.dapr.io/reference/components-reference/supported-state-stores/setup-postgresql-v1/): type state.postgresql, version v1; tableName and metadataTableName accept schema-qualified names. v2 is incompatible with v1 and lacks State Query API support; no v1 deprecation plan is documented.
- [State store capability matrix](https://v1-18.docs.dapr.io/reference/components-reference/supported-state-stores/): PostgreSQL v1 supports transactions, ETags, TTL and actor state.
- [v1.18.0 migration source](https://github.com/dapr/components-contrib/blob/v1.18.0/state/postgresql/v1/migrations.go#L48-L50): value is JSONB. [Implementation](https://github.com/dapr/components-contrib/blob/v1.18.0/state/postgresql/v1/postgresql.go#L25-L43): ETag column xmin and upsert behavior. Do not expose xmin as ANFS public revision or assume a missing ETag means create-only. Qualify precise first-write, update and delete conditions and transaction conflict semantics on the selected runtime.
- [State API](https://docs.dapr.io/reference/api/state_api/): transactional state and actor store configuration. Dapr prefixes general state keys by App ID by default; actor keys also include actor type and identity. Verify actual key encoding, store configuration and TTL filtering for any direct SQL reads. No TTL for durable FileObjects.

Illustrative component (not deployed, names provisional):

```yaml
apiVersion: dapr.io/v1alpha1
kind: Component
metadata:
  name: file-state
spec:
  type: state.postgresql
  version: v1
  metadata:
    - name: connectionString
      secretKeyRef:
        name: file-state-db
        key: connectionString
    - name: tableName
      value: fileservice.state
    - name: metadataTableName
      value: fileservice.dapr_metadata
scopes:
  - fileservice
```

For each of FileService and ContentService, configure one compatible transactional and strongly consistent actor state component with actorStateStore: "true". [PostgreSQL v2 documentation](https://docs.dapr.io/reference/components-reference/supported-state-stores/setup-postgresql-v2/) recommends v2 for new applications because of performance and reliability improvements; the [capability matrix](https://docs.dapr.io/reference/components-reference/supported-state-stores/) confirms actor and transaction support. The [State API actor requirements](https://docs.dapr.io/reference/api/state_api/#configuring-state-store-for-actors) do not prescribe a universal database. PostgreSQL v2 is the preferred initial candidate if PostgreSQL is used, not a required backend; v1 is retained for authoritative document stores. v1/v2 formats are incompatible and Dapr documents no migration path. Do not share component-managed tables across versions. Actual secret store, App IDs, schema and credential provisioning remain open.

## 1.1 Store boundaries and transactions

Database-per-Service: FileService owns its logical PostgreSQL database and uses separate Dapr PostgreSQL v1 components for Workspace and FileObject documents (working names workspace-state and file-state). They have independent table/configuration boundaries but no implied separate physical database or cluster. Dapr State Transactions target exactly one named store; no cross-store ACID transaction is provided even if the stores share a PostgreSQL database. The current v0.1 model has no persisted Workspace membership list or aggregate counters, so ordinary mutations need not atomically update a Workspace document and a FileObject document. Future Workspace lifecycle or aggregate mutations must revisit this constraint.

Configure workspace-state separately from file-state with distinct tableName and metadataTableName (and appropriate credentials). The [State transaction API](https://docs.dapr.io/reference/api/state_api/) addresses POST /v1.0/state/{storeName}/transaction; operations cannot name independent stores. A Workflow/Saga, distributed lock or actor turn is not cross-store ACID. The Transactional Outbox does not provide atomic writes to two state stores either. Future same-database SQL transactions are technically possible but are not selected: any alternative would have to preserve component key encoding, ETag, transaction and event semantics. Do not bypass Dapr-managed writes by default. Qualify multi-key conditional updates within file-state, cross-store failure handling and actor recovery independently.

## 2. Query paths

[State Query API](https://docs.dapr.io/developing-applications/building-blocks/state-management/howto-state-query-api/) remains alpha; supported filters/sort/page are not a full query language. Do not assume it supports path-prefix/glob, JSONB nested-manifest reachability or stable pagination required by ANFS. Evaluate a read-only SQL query adapter against the actual store schema; bind parameters, grant only SELECT on required objects, and account for Dapr key prefixes and TTL. Keep authoritative writes behind the reviewed persistence contract. Do not use Dapr-managed table layout as a public interface.

[PostgreSQL output binding](https://docs.dapr.io/reference/components-reference/supported-bindings/postgresql/) is stable v1 and provides query and exec operations. query supports parameterized SQL with a JSON-encoded params array. Give the candidate query binding read-only DB credentials even though the component also offers exec. Evaluate query result mapping, performance and connection pooling versus a native driver. This is a candidate, not a requirement to use bindings for all SQL.

## 3. Invocation and bindings

[Service Invocation](https://docs.dapr.io/developing-applications/building-blocks/service-invocation/service-invocation-overview/) supports HTTP/gRPC, discovery, security and observability. Configure application identifiers and calls behind outbound ports, not inside use-case logic. Qualify access control, propagated Principal trust, deadlines and retry semantics. A retry of a mutation can duplicate application effects without an idempotency contract.

[Binding matrix](https://docs.dapr.io/reference/components-reference/supported-bindings) and [RabbitMQ binding](https://docs.dapr.io/reference/components-reference/supported-bindings/rabbitmq/) describe stable input/output broker integrations; Kafka is also a candidate. RGW emits its own notification envelope; [raw Pub/Sub](https://docs.dapr.io/developing-applications/building-blocks/pubsub/pubsub-raw/) supports non-CloudEvent messages. Evaluate both broker input binding and raw subscription, including acknowledgment, routing, retries, duplicate delivery and origin/key validation. Direct HTTP remains an option; do not assume a broker is required for v0.1.

The [S3 output binding](https://docs.dapr.io/reference/components-reference/supported-bindings/s3/) documents ordinary object operations; its presign-on-create behavior is not evidence that it can issue a pre-upload signed PUT with all required checksum and conditional headers. Keep the native S3 adapter for ANFS byte transfers and signing unless equivalent behavior is qualified. See [RGW implementation notes](ceph-rgw-content-implementation.md).

## 4. Qualification backlog

Verify selected runtime/component version and metadata capabilities; JSONB document round-trip and exact key representation; ETag conflicts and create-only semantics; transaction rollback and concurrent Workspace path collisions; read-only query correctness/pagination and indexes; component scopes and credential isolation; trusted invocation and lost-response handling; event delivery and actor-state recovery. No tests have been executed and no broker, driver, SQL schema or Dapr release is frozen.

# ANFS — Dapr Integration and State Stores

**Status:** architecture direction and initial component inventory; exact runtime, deployment and contracts under review.

## 1. Integration direction

Dapr is a shared infrastructure building-block runtime, not an ANFS application gateway or substitute for domain ownership. Use it through adapters following Hexagonal Architecture. MCPServer orchestrates client-facing operations; FileService and ContentService retain resource authorization and governance. Dapr sidecars and runtime dependencies are not extra ANFS application services.

| Building block | ANFS use |
|---|---|
| Service Invocation | Preferred inter-service calls, by configured App ID; HTTP/gRPC contract open |
| State Management | FileService authoritative document state |
| Actors | ContentActor inside ContentService; other actors not selected |
| Bindings | External integration, candidate RGW broker ingress and PostgreSQL read-only query adapter |
| Pub/Sub | Candidate event distribution, including raw external event subscription where appropriate |
| Jobs / actor reminders | Future scheduling and lifecycle |
| Secrets / resiliency / observability | Infrastructure credentials, bounded retries/timeouts and tracing |

Dapr workload identity and mTLS do not authenticate the end Principal. Preserve the trusted ANFS Principal in the application request; receiving services construct and enforce their own authorization context. Do not equate retries with exactly-once mutations. Retry and unknown-outcome behavior must preserve the operation identity and conditional revision.

## 2. Initial state-store inventory

| Owner | Store / backend | Role | Direction |
|---|---|---|---|
| FileService | workspace-state / Dapr state.postgresql v1 | Authoritative Workspace documents | Separate store; [semantic key and minimal document](persistence/Workspace.md) established |
| FileService | file-state / Dapr state.postgresql v1 | Authoritative FileObjects with embedded manifests and metadata | Separate store in FileService database; layout open |
| FileService | Transactional Dapr actor state store, PostgreSQL v2 preferred candidate | Runtime-required state for WorkspaceActor and FileActor; minimal operational state only | Separate logical responsibility; no duplicate FileObject or collection state |
| ContentService | Transactional Dapr actor state store, PostgreSQL v2 preferred candidate | Runtime-required actor state and minimal durable processing state when needed | Candidate backend; no second authoritative content catalog |
| ContentService | Ceph RGW / S3 | Authoritative immutable bytes; verified physical properties and observed tags | Existing direction |
| MCPServer | No dedicated durable state store initially | Client-facing orchestration | Initial stateless design; recovery responsibilities open |
| SearchService (future) | PostgreSQL + pgvector candidate | Derived lexical/semantic indexes | Deferred; no final selection |

Database-per-Service: FileService owns its logical PostgreSQL database and uses separate Dapr PostgreSQL v1 components for Workspace and FileObject documents (working names workspace-state and file-state). They have independent table/configuration boundaries but no implied separate physical database or cluster. Dapr State Transactions target exactly one named store; no cross-store ACID transaction is provided even if the stores share a PostgreSQL database. The current v0.1 model has no persisted Workspace membership list or aggregate counters, so ordinary mutations need not atomically update a Workspace document and a FileObject document. Future Workspace lifecycle or aggregate mutations must revisit this constraint.

Each actor-hosting application uses one app-scoped transactional, strongly consistent Dapr-compatible actor state store. Follow Dapr's recommended component/version for the selected backend; PostgreSQL v2 is the preferred initial candidate if PostgreSQL is used, not a mandatory backend. No State Query API is required for actor operational state.

A shared physical PostgreSQL cluster is compatible with distinct service-owned logical stores and credentials. Scope Dapr components to their owning app. Do not permit BFF or another service to query FileService tables. No physical deployment, App ID or table name is mandated. The logical Workspace and FileObject stores remain separate components.

## 3. FileService access paths

Use State Management point reads and conditional transactions for authoritative FileObject operations within file-state. Workspace definition reads use workspace-state with the canonical lowercase semantic Workspace ID as the application state key. Dapr adds its configured physical key prefix; use the same canonical ID for WorkspaceActor and membership attributes. Normalize validated input before deriving any of these identities. See [Workspace persistence model](persistence/Workspace.md). A later same-Workspace move can use one file-state transaction over the affected document keys, subject to the reviewed concurrency contract. Actor state is not part of that transaction. The deterministic logical key derives from Workspace and canonical path; encoding remains open. Store the complete JSON document including current metadata and embedded manifest map. PostgreSQL v1 persists values as JSONB. Keep API observations independent of storage ETags. ETags and transactions are useful but do not by themselves enforce Workspace-wide ancestor/descendant exclusion or create-only behavior across keys.

Dapr State Query API remains alpha and does not provide general SQL/prefix/glob semantics. Prefer evaluating a separate read-only query port inside FileService for Workspace file discovery and retained-reference queries. A PostgreSQL output binding or native SQL driver can implement it against the service-owned store. Qualify actual schema, index strategy, key prefix, TTL behavior, pagination and query performance. Only FileService controls its own persistence; no SQL write bypass of the state API is selected. Transaction and operation recovery contracts remain open.

## 4. Event integration

RGW ObjectCreated:Put can reach the ContentEventAdapter inside ContentService through direct HTTP notifications or a broker (AMQP/Kafka) plus Dapr input binding or raw Pub/Sub subscription. Select transport based on actual deployed infrastructure and delivery semantics, not on abstract preference. ContentEventAdapter validates the event and invokes ContentActor by exact identity. Neither a binding nor Pub/Sub turns an event into proof of integrity or file association.

The ordinary upload-first write does not wait for actor processing. S3 GET and signed conditional PUT remain native S3 requests; the S3 output binding is not assumed to implement the required presigned create-only capability.

[Implementation findings](implementation/dapr-integration-implementation.md) · [FileService](services/FileService.md) · [ContentService](services/ContentService.md) · [MCPServer](services/MCPServer.md)

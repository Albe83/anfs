# ANFS — Incremental Release Roadmap

| Attribute | Value |
|---|---|
| Version | 0.1 — draft for review |
| Date | December 12, 2026 |
| Status | Incremental delivery direction established; exact milestones and mode scopes proposed |
| Functional baseline | [Functional Requirements Consolidation](../functional/ANFS-functional-requirements-consolidation.md) |
| Domain baseline | [Conceptual Domain Model](../functional/ANFS-conceptual-domain-model.md) |

## 1. Delivery strategy

The first production-oriented product target is v1.0. It is not the first engineering milestone. v0.1 establishes a usable vertical slice of ANFS with the complete agreed domain structure in its simplest supported profile. Later versions add capabilities rather than repair provisional domain invariants. Product-owner direction: deliver incrementally and allow simulated dependencies to ease development. The release plan below is a proposal, not a calendar, resource commitment or frozen API.

The v0.1 integrated development environment must use genuine authoritative metadata persistence and S3-backed immutable content storage. Unit tests may substitute either, but successful in-memory tests alone do not validate the foundation. Authentication and authorization integration may be simulated through stable contracts. A development profile with simulated identity is not a production security deployment.

## 2. v0.1 — Filesystem Foundation

| Tool | Proposed initial supported intent |
|---|---|
| workspaces | Discover preconfigured authorized Workspaces |
| stat | Inspect a file or supported virtual directory descriptor |
| list | Enumerate visible children of root or implicit directory prefixes; recursive mode scope to be reviewed |
| read | Retrieve complete or bounded original bytes/text; declare limits and supported range units |
| write | Create-only or conditional full replacement; complete content before confirmation; nested paths without mkdir |
| delete | Conditional logical removal of one FileObject; never implicit recursive deletion |

No historical retrieval, separate directory persistence, ranked discovery, dedicated metadata mutation, subtree mutations, or native cross-Workspace publication is required here. The FileObject still contains current metadata and the digest-keyed manifest map; one active/retained manifest and one descriptor for a confirmed ordinary file, including an empty payload. The identity and reachability rules DM-01–DM-07 apply from the first milestone.

Authentication yields trusted Principal context, obtained and propagated by the BFF to the invoked services. MCPServer orchestrates client-facing operations directly against FileService and ContentService; no application GatewayService is required. FileService owns Workspace definitions and logical file state; it constructs and enforces delegated authorization requests for its operations. A local authorization fake used by FileService evaluates Workspace membership for explicit application actions, including denial of unauthorized targets. Static Workspace provisioning within FileService's responsibility is sufficient. No externally exposed permissive identity bypass is part of the proposal. The ordinary read flow uses FileService authorization followed by a direct S3 GET under MCPServer's scoped service identity. ContentService is not on this path. Use the descriptor digest as exact key in the single-domain foundation. The MCPServer internal design follows Hexagonal Architecture; adapters can be substituted in tests without replacing the integrated persistence validation.

Conditional writes and deletes, complete-byte verification, durable confirmation and protection against stale mutation are foundation requirements, not future hardening. The lack of a separate operation_status tool does not relax recovery semantics for exposed mutations. The exact minimal operation identity/retry contract must be settled in FR-03; loss-of-response tests must distinguish a known completed mutation from an uncertain result. Full v1.0 recovery and large-content transport validation remain later milestones. Automatic physical reclamation may be deferred by retaining immutable payloads; there is no immediate physical deletion promise.

### Foundation exit criteria (proposed)

- Discover only the Workspaces permitted by trusted Principal context; exercise allowed and denied operations.
- Create a file at a nested path without mkdir; list implied prefixes, distinguish empty root and absent paths, and reject incompatible file/prefix collisions.
- Round-trip original UTF-8 and binary bytes within declared development bounds, including an empty regular file.
- Replace content conditionally; preserve immutable old payloads and reject stale competing observations. Do not expose incomplete content.
- Delete a FileObject logically; preserve unrelated files and shared referenced payloads. Validate orphan classification over retained manifests, even if automated reclamation is disabled.
- Restart the integrated system and verify durable state; distinguish confirmed from incomplete/uncertain operations.

No exit criterion has been executed by this document.

The preferred write sequence is upload-first: independent physical creation authorization and a scoped create-only PUT, followed by logical FileService authorization and conditional commit. The successful upload result is sufficient only after qualification of checksum and immutability; otherwise establish verified readiness synchronously. Logical rejection may leave an orphan. Asynchronous object-created notifications can activate ContentActor without waiting for the logical commit. Classification, semantic ingestion and automatic reclamation are not foundation exit criteria.

## 3. Incremental milestone hypothesis

| Milestone | Added capabilities | Cumulative MCP tools |
|---|---|---:|
| v0.1 — Filesystem Foundation | workspaces, stat, list, read, write, delete | 6 |
| v0.2 — Workspace File Management | glob, move, copy (initially same-Workspace file operations) | 9 |
| v0.3 — Safe Content Mutation | edit, append, operation_status or reviewed equivalent recovery capability | 12 |
| v0.4 — Content Discovery | grep, search | 14 |
| v0.5 — Metadata and Collaboration | set_metadata; candidate native cross-Workspace file copy | 15 |
| v0.6–v0.9 — Integration and Hardening | large-content transfer, real identity/policy integration, performance, lifecycle/reliability and harness validation | 15 |
| v1.0 — Agent Native Filesystem | validated production-oriented working environment | 15 |

The intermediate version numbers, exact ordering and fifteen-tool target are working hypotheses. Correctness/security invariants apply as soon as the corresponding operation exists. The count assumes a distinct operation_status tool; its necessity remains under review. Work may be reordered when dependencies demand it.

## 4. v1.0 target

The agreed objective is a persistent working environment for agents. The proposed scope adds literal/regex grep, lexical/semantic/hybrid ranked search, complete and bounded original reads, targeted text edits, append, file copy and move, structured metadata and mutation recovery. Native cross-Workspace copy is proposed for collaboration; cross-Workspace move remains deferred. Formal copy schemas, authorization and recovery scope remain open. Search applies to supported searchable representations; no universal extractor or searchable format coverage is implied.

MCP is the proposed first production interface. FUSE, Web UI, Share & Sync and a dedicated CLI are not included in this target. Persistent empty non-root directories, binary range editing, recursive Workspace structural mutations, apply_patch, changes and operational history remain deferred. Large/binary artifact transfer outside the model context is a release dependency, not optional polishing.

Product validation scenarios: coding agent, SRE agent, persistent memory across sessions, isolated multi-agent collaboration and concurrency/recovery. Validate actual target harnesses and authorization integration before claiming production readiness.

## 5. Dependency simulation strategy

Implement interfaces and invariants early, replace simulated dependencies incrementally. A stub supplies predetermined data; a fake implements simplified functional behavior; a mock verifies interactions in automated tests. The integrated foundation may use stubs and fakes, not only interaction mocks.

| Responsibility | Proposed v0.1 treatment | Target evolution |
|---|---|---|
| FileObject persistence and Workspace path consistency | Separate Workspace and FileObject Dapr PostgreSQL v1 components in FileService database | Durable authoritative file state; query and concurrency contracts to qualify |
| Immutable content persistence | Real S3-backed storage (Ceph RGW candidate, subject to validation); ContentService governs access and verification; direct client/S3 transfers | Integrity, transfer and lifecycle hardening |
| Authentication | Stub with controlled Principal identities used by MCPServer | Real authentication integration through a common BFF contract |
| Authorization | Functional membership fake, allow and deny cases; FileService enforcement and ContentService access context to be refined | Delegated PDP, Cerbos preferred candidate |
| Workspace provisioning | Static configuration owned by FileService, persisted into workspace-state under semantic Workspace ID | Review FileService administration contract |
| Mutation coordination | Real correctness; WorkspaceActor and FileActor within FileService and ContentActor within ContentService; minimal actor state and coordination/commit contract under review | Extend per-resource governance where justified; separate coordination service not assumed |
| Event publication and consumers | Optional/test double where useful; evaluate RGW notification input binding or Pub/Sub | Reliable events and functional consumers when required |
| Search and inference | Absent | Supported discovery and inference integration |
| Content reclamation | Automated deletion deferred; retain payloads; tags may represent observed lifecycle status | Safe reclamation according to DM-07; per-content reminders/reconciliation are candidates |

Simulated dependencies must be identified by configuration/profile and cannot grant arbitrary client-supplied identity or bypass authorization. No development profile is evidence of production identity/revocation guarantees. Do not add a separately deployed microservice merely to host a stub. A service boundary is driven by ownership and operational requirements, not by the number of interfaces.

The [Architecture Overview](../architecture/README.md) records initial service names and candidate C4 boundaries. Final protocols, databases, coordination and deployment decisions belong to technical architecture.

## 6. Status and open decisions

FR-01 direction is established: incremental foundation, v1.0 product goal and replaceable simulated dependencies. Exact v0.1/v1.0 mode scope, deferral of A03-AC01, native cross-Workspace copy, binary transport, operation recovery and acceptance thresholds remain review items. Original story/tool priorities and 97 source criteria remain unchanged. No implementation or tests have been delivered.

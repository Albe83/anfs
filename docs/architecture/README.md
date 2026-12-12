# ANFS — Architecture Overview

| Attribute | Value |
|---|---|
| Version | 0.9 — architecture working draft |
| Date | December 12, 2026 |
| Status | Microservice direction established; service boundaries and naming under review |
| Scope | Service vocabulary, ownership, C4 context/container views and first component view |

## 1. Purpose

ANFS will be developed as a microservice-oriented system. This document introduces service and subsystem vocabulary independently of the domain entities. It complements the [Conceptual Domain Model](../functional/ANFS-conceptual-domain-model.md) and [Incremental Release Roadmap](../planning/ANFS-release-roadmap.md); it does not replace functional contracts or select a finished deployment topology.

A service is a candidate independently deployable application with a coherent responsibility and explicit contract. A subsystem can contain services, data stores and internal components. Not every domain entity or internal interface requires its own microservice. Use PascalCase names in architecture documents (FileService, ContentService); repository directory names, executable names, DNS names and API versioning conventions remain open.

## 2. Candidate service vocabulary

| Name | Responsibility / data ownership | v0.1 proposal |
|---|---|---|
| [FileService](services/FileService.md) | Authoritative Workspace and FileObject state, current metadata, embedded manifests, active selection, revisions and committed reference mutations. Derives the logical namespace from FileObject paths. Constructs authorization context and enforces policy decisions for its operations. | Real, with replaceable authorization provider |
| [ContentService](services/ContentService.md) | Storage control plane: ContentObject identity, digest-as-key, integrity, controlled direct S3 access and eventual physical reclamation. Does not proxy payload bytes or own FileObject references. Independently authorizes content creation; actor-driven lifecycle processing is separate from logical commits. | Real service; direct S3 data path; ContentActor candidate |
| [MCPServer](services/MCPServer.md) | First [BFF](BFF-architecture.md): MCP protocol adaptation, authentication integration, trusted Principal propagation and orchestration of direct ANFS service calls. Does not own domain state or replace service-level enforcement. | Real, with replaceable authentication dependency |
| SearchService | Derived content/metadata discovery, indexing and exact/ranked query capabilities. Search state is not authoritative logical file state. | Deferred |
| CoordinationService | Potential mutation coordination and operation recovery boundary; may use actor-based coordination. FileService remains authoritative for committed file state. | Candidate only; correctness required even if embedded elsewhere |
| Authentication Provider | Supplies a trusted Principal description, not necessarily an ANFS-owned service. | Controlled stub |
| Authorization Provider | Policy Decision Point contract: Principal, Action, Resource. FileService enforces decisions for its operations; ContentService is expected to enforce appropriate content-access decisions, with its precise policy context and delegation model open. Cerbos is preferred candidate, not final technology decision. | Functional authorization fake; ContentService integration to be refined |

[ContentActor](services/ContentActor.md) is an internal component of ContentService, not a peer service or independently deployed ANFS application. ContentService owns its actor type, lifecycle responsibilities and event adapter. Dapr virtual actors are the runtime direction; exact actor methods and infrastructure configuration remain under review. Component descriptions under services/ do not imply independent deployment. A FileActor remains a possible FileService component, not an approved design. Event publication/consumers, inference integration and garbage-collection execution are subsystem responsibilities to refine later. Garbage collection uses all retained manifest references (DM-07); ContentService cannot infer liveness solely from S3 object existence or its own metadata. FileService supplies authoritative reference information; coordination of safe physical deletion is open. Do not require a separate GarbageCollectionService in the foundation.

### Key boundary for discussion: FileService vs ContentService

FileService owns Workspaces, what each logical file means and which immutable payloads it references. Workspace is an entity; the namespace is a derived view, not an independently owned persistent entity. ContentService owns handling and integrity of those payloads. ContentManifest and ContentDescriptor are embedded values owned by FileService, not separately persisted ContentService entities. A confirmed ordinary file references complete, verified immutable content. Neither service may independently make a partial upload visible as a confirmed file.

**Product-owner direction:** ContentService is an autonomous storage control plane; S3 is the content data plane. The transferring client communicates directly with S3 for payload upload/download. ContentService determines physical object placement, governs scoped storage access and verifies content availability and integrity. It is not a payload proxy. For ordinary reads, a trusted BFF uses its own scoped S3 service identity after FileService authorization; ContentService is not invoked. In the single-storage-domain v0.1 profile the ContentDescriptor digest is used verbatim as the S3 Object Key, with endpoint and bucket configured outside the logical model. Presigned URLs remain a candidate for uploads and delegated transfers to other clients; exact signing, checksum, backend compatibility, expiry and trust mechanics remain open. A content digest alone confers no authority. ContentService is expected to use delegated policy evaluation for its own operations, potentially with Cerbos, without bypassing FileService authorization for logical resources. The preferred ordinary write is upload-first: the trusted BFF computes the digest, obtains an independently authorized create-only upload capability from ContentService, uploads directly to S3, establishes verified availability, then requests FileService to authorize and conditionally commit the FileObject. No preliminary FileService approval or ContentService-to-FileService callback is required. Denied, conflicting or abandoned logical writes may leave orphaned content; automated deletion is deferred. Persistent asynchronous RGW ObjectCreated:Put notifications are the preferred trigger for an event adapter in ContentService to invoke ContentActor by exact object identity. Dapr activates the virtual actor on demand. Event arrival is independent of file association; no event alone proves a logical commit. Duplicate and missing events, existing-object reuse without a new event, and reconciliation must be handled. Tagging, additional inspection, classification and semantic ingestion are candidate asynchronous capabilities, not v0.1 scope commitments.

### BFF architecture — established direction

Each BFF knows the ANFS services required for its client-facing operations, invokes them directly and orchestrates their capabilities on behalf of the Principal it serves. BFFs obtain trusted Principal descriptions via the authentication contract and propagate them with service requests. Resource-owning services retain authorization enforcement, invariants, authoritative state and resource lifecycle coordination. No application GatewayService is required in the current architecture; a platform API gateway, ingress or service invocation infrastructure is a separate concern. See [BFF Architecture](BFF-architecture.md). The first BFF is MCPServer. Additional BFFs are future candidates, not a v0.1 deployment commitment.

### Internal architecture — Ports and Adapters

Hexagonal Architecture is the established internal design direction, first applied to MCPServer. The application core depends on ports and contains client-facing use-case orchestration; inbound protocol adapters invoke it and outbound adapters implement external dependency contracts. Service-owned domain rules and authorization remain outside the BFF. Derive boundaries from concrete operations, avoiding speculative interfaces and mandatory class-per-component mappings. Other services should use this pattern as a reference when their internal designs are refined; no existing actor component design is silently frozen or rewritten. See [MCPServer](services/MCPServer.md).

### Dapr integration and persistence direction

Use Dapr building blocks for suitable infrastructure integrations, especially Service Invocation, State Management, Actors and Bindings; retain application orchestration, Principal propagation and resource invariants in ANFS. PostgreSQL v1 (`state.postgresql`, version `v1`) is the FileService state-store direction for authoritative FileObjects and candidate Workspace persistence. A separately scoped transactional actor state store for ContentService is required when hosting ContentActor; PostgreSQL v1 is an initial candidate. MCPServer has no dedicated durable state store by default. S3 remains the authoritative payload store; direct scoped reads and signed create-only PUTs do not traverse Dapr bindings. See [Dapr integration and state-store architecture](dapr-integration.md) and [implementation notes](implementation/dapr-integration-implementation.md). Exact component names, runtime version, query adapter, transaction/concurrency protocol and event transport remain open.

## 3. C4 views

C4 describes architecture at progressively finer levels of detail. Level 1 is system context; Level 2 zooms into applications and stores inside the system boundary. Levels 3 (components), 4 (code) and deployment/dynamic views will be added when useful. See the [official C4 model](https://c4model.com/) and its [context](https://c4model.com/diagrams/system-context) and [container](https://c4model.com/diagrams/container) guidance. C4 containers are logical deployable applications/data stores, not necessarily OCI containers or Kubernetes pods.

- [Level 1 — System Context](c4/ANFS-system-context.md)
- [Level 2 — v0.1 Container View](c4/ANFS-v0.1-containers.md)
- [Level 3 — ContentService Components](c4/ANFS-ContentService-components.md)
- [Level 3 — MCPServer Components](c4/ANFS-MCPServer-components.md)

The context view depicts the target system and its external relationships. The v0.1 container view is a candidate foundation, not a v1.0 deployment diagram. PlantUML source is authoritative for the proposed C4 views; Markdown Mermaid previews are readable structural counterparts. No native diagram-rendering or deployment validation is claimed. The ContentService L3 view records the ContentActor direction. The MCPServer L3 view introduces Ports and Adapters from read and upload-first write. Other tool flows will refine it.

## 4. Decisions to refine

| ID | Topic | Current direction |
|---|---|---|
| AR-01 | Service boundaries and vocabulary | FileService ownership of Workspace and logical file state, and FileService enforcement of delegated authorization, established by product-owner direction. ContentService control-plane responsibility and direct client-to-S3 data path established. GatewayService removed; direct BFF invocation and application orchestration established. MCPServer naming and Hexagonal Architecture direction recorded; detailed BFF and remaining service boundaries remain under review. |
| AR-02 | File vs content interaction | Upload-first BFF orchestration preferred; independent physical and logical authorization; FileService alone conditionally commits. Readiness evidence and retry protocol remain open. |
| AR-03 | Identity and policy integration | DM-06; trusted Principal supplied by authentication and propagated by BFFs to the invoked services. FileService constructs Principal–Action–Resource and enforces the PDP decision for its resources. ContentService is also expected to interact with the PDP for its own operations; resource projection, delegation, trust, and integration remain open. |
| AR-04 | Workspace ownership | Ownership direction established: FileService owns Workspace definitions and their lifecycle. Static provisioning for foundation; no independent WorkspaceService in the current architecture. Administrative operations and provisioning persistence remain open. |
| AR-05 | Mutation coordination | ContentActor is the per-content governance candidate within ContentService (Dapr virtual actors). FileActor and a separate CoordinationService remain open. Cross-service commit, operation recovery and reference/reclamation coordination are not yet selected. |
| AR-06 | Persistence, eventing and discovery | FileService: Dapr PostgreSQL v1 state store direction; separate actor state store candidate for ContentService. Dapr Service Invocation and appropriate bindings are the integration direction. SQL query adapter, concurrency, event transport, search/index contracts and deployment remain to be formalized. |
| AR-07 | Payload transfer and lifecycle | Direct scoped service GET; signed create-only PUT preferred; digest-as-key; asynchronous RGW event adapter invokes ContentActor. Ceph Tentacle 20.2.5 is the validation baseline candidate; combined protocol must pass conformance. Safe GC and future processing remain open. See [Ceph RGW validation spike](validation/ceph-rgw-validation.md) and [implementation notes](implementation/ceph-rgw-content-implementation.md). |

These identifiers are architectural review topics, not approved ADRs. Keep cross-references to DM and FR/MCP decisions; do not silently override the domain model. No implementation, deployment or infrastructure has been created.

# ANFS — FileService

| Attribute | Value |
|---|---|
| Status | Ownership, authorization and actor governance direction established; coordination and operation contracts under review |
| Architecture topics | AR-01, AR-03, AR-04, AR-05, AR-06 |
| Initial release | v0.1 — Filesystem Foundation |
| Domain reference | [Conceptual Domain Model](../../functional/ANFS-conceptual-domain-model.md) |

## 1. Responsibility

FileService is the authoritative service for the logical filesystem. It owns Workspace definitions and FileObject state. Workspace is the collection of FileObjects and governs membership and path consistency. Virtual directories derive from canonical FileObject paths; no separate domain concept or directory entity is introduced. It administers current file metadata, embedded manifest maps, active selection, descriptors and resource observations. It enforces FileObject and Workspace collection invariants, conditional mutations and the delegated authorization decision for its operations.

FileService does not administer ContentObject bytes, physical S3 storage or the ContentObject lifecycle. The preferred ordinary write is upload-first: the trusted BFF computes the digest, obtains an independently authorized create-only upload capability from ContentService, uploads directly to S3, establishes verified availability, then requests FileService to authorize and conditionally commit the FileObject. No preliminary FileService approval or ContentService-to-FileService callback is required. Denied, conflicting or abandoned logical writes may leave orphaned content; automated deletion is deferred. A successful PUT establishes primary verified availability only after the combined signed checksum and atomic create-only protocol is qualified on the selected RGW deployment. On existing-key rejection or ambiguous response, establish trusted verified availability before logical commit; existence, ETag and 412 alone are insufficient. If the combined protocol fails, require synchronous verification or a different immutable creation mechanism. Readiness evidence and retry/recovery contracts remain open. Future safe reclamation must account for every reference-creating path and in-flight operation.

## 2. Data ownership

| Concept | Responsibility |
|---|---|
| Workspace | Authoritative definition, collection consistency and lifecycle; static provisioning sufficient initially |
| FileObject | Authoritative logical identity and committed state |
| ContentManifest / ContentDescriptor | Embedded values owned by FileObject |
| Current metadata and revisions | Authoritative logical state; protected system fields |
| ContentObject | References only; payload persistence and verification outside FileService |
| Principal | Trusted request context from authentication, not an ANFS-owned identity record |
| Authorization policies | External policy decision provider; FileService enforces the decision |

A separate WorkspaceService is not part of the current service proposal. Workspace administration and provisioning details are open; ordinary file operations do not implicitly authorize Workspace creation or administration. Static provisioning does not create independent file or directory ACLs.

## 3. Authorization responsibility

**Product-owner direction:** FileService receives the trusted Principal description in its request context. It knows the application action and the target resource and therefore constructs the Principal–Action–Resource authorization request and enforces the result. FileService acts as the Policy Enforcement Point for its own operations. The Authorization Provider acts as Policy Decision Point. Cerbos remains the preferred candidate; no specific integration protocol is selected.

Authentication is responsible for producing the trusted Principal description. Each BFF obtains and propagates that description when invoking FileService on behalf of its client. Trusted downstream service calls may also propagate the appropriate delegated operation context. FileService must not accept an arbitrary caller-supplied identity as authenticated context. The mechanism by which inter-service identity and Principal propagation are trusted remains open.

Workspace identifiers are case-insensitive at the application boundary and canonical lowercase internally. FileService validates and canonicalizes them before authorization, state access, FileObject identity derivation and Actor invocation; trusted Principal Workspace membership is normalized under the same rule at the trust boundary. Case variants never identify separate Workspaces. The rule does not select FileObject path case sensitivity.

For the initial policy, ordinary file operations are scoped by Workspace membership. Resource projections are built from validated canonical targets and authoritative state, not from arbitrary user metadata. Operations targeting a prospective file use its validated destination identity; Workspace-level operations use Workspace context. Workspace discovery returns only authorized Workspaces. Listing and file discovery cannot disclose results from unauthorized Workspaces. Administrative actions are distinct from ordinary membership-based operations.

For requests with multiple logical resources, authorization covers all affected source/destination contexts as appropriate to the action. This does not approve any new recursive or cross-Workspace mutation mode. Internal reference-liveness queries must cover the relevant storage scope independently of end-user visibility; authorization of these system operations must be separately defined. They are not public digest lookup tools.

For ordinary reads, FileService returns the authorized FileObject observation or a sufficient projection including its active manifest and descriptor. A trusted MCPServer uses the descriptor identity directly as the configured S3 object's key. FileService does not issue S3 credentials, proxy bytes or invoke ContentService for this read path. Its denial or failed resolution must terminate the read before storage access.

The authorization fake in v0.1 evaluates membership and exercises both allow and deny outcomes. Replacing it with Cerbos must not require changing ownership of the file state or the caller-facing authorization semantics. Any eventual data-plane transfer must be bound to the required authorized logical resource operation; an object digest alone grants no access. Delegation and revocation mechanics remain open.

## 4. Intent and canonical identity

**Product-owner direction:** FileService owns Workspace and FileObject canonicalization, validation and deterministic identity derivation. BFFs collect and convey the requested operation and its arguments, rather than independently defining path semantics or choosing alternative destinations. Transport decoding and request-shape validation do not change logical intent. FileService applies one canonicalization policy across all callers, before resource authorization, identity derivation, state lookup or actor routing. The exact FileObject path rules (including case, separators, dot segments, Unicode and length) and technical key encoding remain open; the established Workspace ID rules are unchanged.

Persist only the canonical path as FileObject identity. Do not introduce display_path or requested_path into the authoritative document. Responses return the canonical actionable reference and may optionally echo the requested path for correlation; the exact response fields remain open. No alternate name, fuzzy resolution or automatic collision suffix may reinterpret the request.

## 5. Candidate application capabilities

These names describe intentions, not frozen RPCs, HTTP endpoints, implementation classes or MCP tool names. Scope is subject to the [Release Roadmap](../../planning/ANFS-release-roadmap.md).

| Candidate operation | Intent | Proposed release scope |
|---|---|---|
| ListWorkspaces | Discover authorized Workspace definitions | v0.1 |
| GetFile | Retrieve authorized logical state and content reference | v0.1 |
| ListFiles | Enumerate authorized paths and derived directory entries | v0.1 |
| CreateFile | Commit a new FileObject with complete immutable content | v0.1 |
| UpdateFile | Conditionally commit new file state; full content replacement initially | v0.1 |
| DeleteFile | Conditionally remove one FileObject and its logical references | v0.1 |
| MoveFile | Relocate the path-scoped identity without changing source content | Later |
| CopyFile | Create independent logical state; content may be reused | Later |
| UpdateMetadata | Update permitted user metadata without changing manifest selection | Later |
| FindContentReferences | Internal authoritative reference information for safe reclamation | Scope and mechanism open |

GetFile/ListFiles must support the relevant stat/list/read resolution behavior, including the distinction between real files and virtual directory prefixes. The table does not require distinct RPCs for these intents or a separate public operation to manipulate manifests. Exact response projections, revision/operation identity, pagination and state transitions are not decided here.

## 6. Persistence direction

FileService owns authoritative FileObjects as JSON documents persisted through Dapr State Management using the PostgreSQL v1 component (`state.postgresql`, version `v1`). Database-per-Service: FileService owns its logical PostgreSQL database and uses separate Dapr PostgreSQL v1 components for Workspace and FileObject documents (working names workspace-state and file-state). They have independent table/configuration boundaries but no implied separate physical database or cluster. Dapr State Transactions target exactly one named store; no cross-store ACID transaction is provided even if the stores share a PostgreSQL database. The current v0.1 model has no persisted Workspace membership list or aggregate counters, so ordinary mutations need not atomically update a Workspace document and a FileObject document. Future Workspace lifecycle or aggregate mutations must revisit this constraint. Workspace documents are persisted independently; initial provisioning is static configuration applied to workspace-state. The [Workspace persistence model](../persistence/Workspace.md) establishes the semantic, immutable, case-insensitive Workspace identity, canonical lowercase application state key and minimal id/metadata/tags document, with a string-to-string metadata map and an array of string tags. The [JSON Schema](../persistence/Workspace.schema.json) defines the document shape. There is no separate descriptive name. WorkspaceStatePort and WorkspaceStateAdapter are candidate names for the separate access contract. Use Dapr point reads and conditional state transactions where appropriate. Dapr state ETags are storage concurrency tokens, not automatically the public resource revision. A separate read-only query adapter within FileService is a candidate for prefix listing, glob, reference liveness and other queries beyond the alpha Dapr Query API. A PostgreSQL output binding or native driver may implement that adapter; never expose arbitrary SQL or let another service read FileService tables. Workspace path collision protection and create-only semantics across multiple keys require a reviewed concurrency contract, not just per-key ETags. See [Dapr integration](../dapr-integration.md) and [implementation notes](../implementation/dapr-integration-implementation.md).

## 7. Internal governance and Hexagonal Architecture

FileService hosts two internal virtual actor types: [WorkspaceActor](WorkspaceActor.md), identified directly by the semantic Workspace identity, and [FileActor](FileActor.md), identified by the pair of Workspace identity and canonical full path. They are components of FileService, not additional applications or independent state owners. FileActor is the per-file mutation and lifecycle/event entry point; WorkspaceActor governs structural changes to the collection (addition, removal and relocation). Neither is required for ordinary reads or queries. Content replacement and metadata changes to an existing FileObject use FileActor without WorkspaceActor. WorkspaceActor is the domain admission controller for structural mutations, including CreateFile: after FileService canonicalization and authorization, the request must pass WorkspaceActor governance before FileObject creation. Both governance responsibilities are required; the exact actor call/commit/recovery protocol remains open. This admission occurs at logical commit in the existing upload-first flow, not before content upload.

| Application intent | WorkspaceActor | FileActor |
|---|---|---|
| ListWorkspaces, GetFile, ListFiles, read-only queries | No | No |
| CreateFile | Yes | Target |
| UpdateFile (content replacement, unchanged path) | No | Target |
| DeleteFile | Yes | Target |
| MoveFile (future, same Workspace) | Yes | Affected source/destination identities; coordination open |
| CopyFile (future, new destination) | Yes | Destination; source observation validated |
| UpdateMetadata (future, unchanged path) | No | Target |
| Individual file lifecycle event | No, unless a structural mutation is requested | Target |

The application core owns domain rules and authorization enforcement. Actor entry points must not become alternative mutation paths bypassing those rules. A WorkspaceActor validation that releases its turn before the structural commit cannot establish collection consistency by itself. A candidate is to keep the WorkspaceActor turn across the short structural coordination and commit, with a consistent one-way actor call order; this is not yet a selected protocol. Deletion or relocation can race with per-file updates that bypass WorkspaceActor; stale observations, identity reuse and affected-file conditions must be enforced at commit. Do not equate actor serialization with multi-key database atomicity.

The authoritative FileObject remains a single document in the FileService state store. Do not mirror FileObjects into actor state or maintain a second collection membership list in WorkspaceActor. Both actor types share the single configured FileService Dapr actor state store for runtime and minimal operational state when needed. Each actor-hosting application uses one app-scoped transactional, strongly consistent Dapr-compatible actor state store. Follow Dapr's recommended component/version for the selected backend; PostgreSQL v2 is the preferred initial candidate if PostgreSQL is used, not a mandatory backend. No State Query API is required for actor operational state. Actor state is distinct from both authoritative document components and may share the physical PostgreSQL cluster if PostgreSQL is selected. Exact key layout, store configuration and durable coordination state remain open.

See [C4 Level 3](../c4/ANFS-FileService-components.md) for the read/mutation structure and [implementation notes](../implementation/fileservice-governance-implementation.md) for the coordination constraints to qualify.

## 8. Boundaries to refine

- Content readiness evidence and reference commit: BFF drives ordinary logical mutation; establish trusted evidence and preserve readiness (AR-02/AR-07).
- Trust and Principal propagation: request authentication between services, PDP integration, revocation and denial behavior (AR-03).
- Workspace provisioning and administrative operation contracts (AR-04).
- Mutation coordination, retry, operation recovery and concurrency enforcement (AR-05, FR-03).
- Authoritative metadata persistence, query mechanism and event production (AR-06).
- Internal liveness information and safe payload reclamation across the FileService/ContentService boundary (AR-07).

PostgreSQL v1 is the state-store direction and Dapr Service Invocation the integration direction. The initial component view and actor responsibilities are established. Exact persistence layout, API transport, coordination protocol, transaction algorithm, event contracts and implementation remain open.

[Architecture Overview](../README.md) · [v0.1 Container View](../c4/ANFS-v0.1-containers.md)

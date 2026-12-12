# ANFS — FileService

| Attribute | Value |
|---|---|
| Status | Ownership and authorization responsibility established; operation contracts under review |
| Architecture topics | AR-01, AR-03, AR-04 |
| Initial release | v0.1 — Filesystem Foundation |
| Domain reference | [Conceptual Domain Model](../../functional/ANFS-conceptual-domain-model.md) |

## 1. Responsibility

FileService is the authoritative service for the logical filesystem. It owns Workspace definitions and FileObject state. It derives the logical namespace from canonical FileObject paths, without introducing a persistent Namespace or DirectoryObject entity. It administers current file metadata, embedded manifest maps, active selection, descriptors and resource observations. It enforces file-state and namespace invariants, conditional mutations and the delegated authorization decision for its operations.

FileService does not administer ContentObject bytes, physical S3 storage or the ContentObject lifecycle. Content readiness must be established before the FileObject state is confirmed. ContentService governs direct client/S3 transfers and may invoke FileService to commit the content association once verified. This is a candidate orchestration direction under AR-02/AR-05, not a settled call sequence. FileService retains authority to authorize and conditionally commit or reject the requested FileObject mutation. The mechanism for establishing and preserving readiness across service boundaries remains AR-02/AR-07. The proposed ContentActor within ContentService may coordinate readiness and initiate the conditional mutation. FileService must preserve its own authorization and commit authority. Any future safe reclamation protocol must account for every path that creates retained references, not only uploads routed through ContentActor.

## 2. Data ownership

| Concept | Responsibility |
|---|---|
| Workspace | Authoritative definition and lifecycle; static provisioning sufficient initially |
| FileObject | Authoritative logical identity and committed state |
| ContentManifest / ContentDescriptor | Embedded values owned by FileObject |
| Namespace | Derived view of FileObject paths within a Workspace, not a separately persisted entity |
| Current metadata and revisions | Authoritative logical state; protected system fields |
| ContentObject | References only; payload persistence and verification outside FileService |
| Principal | Trusted request context from authentication, not an ANFS-owned identity record |
| Authorization policies | External policy decision provider; FileService enforces the decision |

A separate WorkspaceService is not part of the current service proposal. Workspace administration and provisioning details are open; ordinary file operations do not implicitly authorize Workspace creation or administration. Static provisioning does not create independent file or directory ACLs.

## 3. Authorization responsibility

**Product-owner direction:** FileService receives the trusted Principal description in its request context. It knows the application action and the target resource and therefore constructs the Principal–Action–Resource authorization request and enforces the result. FileService acts as the Policy Enforcement Point for its own operations. The Authorization Provider acts as Policy Decision Point. Cerbos remains the preferred candidate; no specific integration protocol is selected.

Authentication is responsible for producing the trusted Principal description. Each BFF obtains and propagates that description when invoking FileService on behalf of its client. Trusted downstream service calls may also propagate the appropriate delegated operation context. FileService must not accept an arbitrary caller-supplied identity as authenticated context. The mechanism by which inter-service identity and Principal propagation are trusted remains open.

For the initial policy, ordinary file operations are scoped by Workspace membership. Resource projections are built from validated canonical targets and authoritative state, not from arbitrary user metadata. Operations targeting a prospective file use its validated destination identity; Workspace-level operations use Workspace context. Workspace discovery returns only authorized Workspaces. Listing and file discovery cannot disclose results from unauthorized Workspaces. Administrative actions are distinct from ordinary membership-based operations.

For requests with multiple logical resources, authorization covers all affected source/destination contexts as appropriate to the action. This does not approve any new recursive or cross-Workspace mutation mode. Internal reference-liveness queries must cover the relevant storage scope independently of end-user visibility; authorization of these system operations must be separately defined. They are not public digest lookup tools.

For ordinary reads, FileService returns the authorized FileObject observation or a sufficient projection including its active manifest and descriptor. A trusted MCPServer uses the descriptor identity directly as the configured S3 object's key. FileService does not issue S3 credentials, proxy bytes or invoke ContentService for this read path. Its denial or failed resolution must terminate the read before storage access.

The authorization fake in v0.1 evaluates membership and exercises both allow and deny outcomes. Replacing it with Cerbos must not require changing ownership of the file state or the caller-facing authorization semantics. Any eventual data-plane transfer must be bound to the required authorized logical resource operation; an object digest alone grants no access. Delegation and revocation mechanics remain open.

## 4. Candidate application capabilities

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

## 5. Boundaries to refine

- Content readiness and reference commit: which service coordinates the workflow and how a verified payload remains available during a conditional commit (AR-02).
- Trust and Principal propagation: request authentication between services, PDP integration, revocation and denial behavior (AR-03).
- Workspace provisioning and administrative operation contracts (AR-04).
- Mutation coordination, retry, operation recovery and concurrency enforcement (AR-05, FR-03).
- Authoritative metadata persistence, query mechanism and event production (AR-06).
- Internal liveness information and safe payload reclamation across the FileService/ContentService boundary (AR-07).

No persistence technology, transport, internal component design, transaction algorithm or implementation is selected in this document. The C4 container view records the ownership direction; a component-level view can follow once internal responsibilities have been refined.

[Architecture Overview](../README.md) · [v0.1 Container View](../c4/ANFS-v0.1-containers.md)

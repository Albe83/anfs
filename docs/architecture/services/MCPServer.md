# ANFS — MCPServer

| Attribute | Value |
|---|---|
| Status | BFF responsibility established; Hexagonal Architecture direction; read flow agreed in principle |
| Architecture topics | AR-01, AR-02, AR-03, AR-07 |
| Initial release | v0.1 — Filesystem Foundation |
| Naming | MCPServer replaces MCPService as the working application name |

## 1. Responsibility

MCPServer is the first ANFS BFF. It adapts the MCP protocol, obtains trusted Principal context, orchestrates application operations using the appropriate ANFS services and translates outcomes into MCP results. It does not own authoritative Workspace, FileObject, content or authorization state.

Adopt Hexagonal Architecture (Ports and Adapters) for the internal design. The application core orchestrates use cases and depends on dependency contracts (ports), not on concrete protocol, transport or storage implementations. Inbound adapters invoke the application; outbound adapters implement its dependency ports. Composition/configuration binds them. Authentication integration establishes trusted request context at the inbound boundary. Domain authorization and invariants remain with the resource-owning services. A BFF need not duplicate their domain model.

## 2. First component inventory — read and write

| Component / contract | Architectural role | Responsibility |
|---|---|---|
| MCPAdapter | Inbound adapter | Protocol handling, tool discovery/exposure, request/result translation |
| ReadFile | Inbound port | Application operation with trusted Principal, Workspace and full path; supported read options subject to contract |
| ReadFileUseCase | Application core | Compose file resolution, active-content retrieval and logical read result |
| AuthenticationProvider | Outbound identity contract | Supply trusted Principal context for the inbound request |
| AuthenticationAdapter | Outbound adapter | Implement the identity contract; controlled stub initially |
| FilePort | Outbound port | Obtain authorized logical file observations |
| FileServiceClient | Outbound adapter | Implement FilePort via FileService calls, propagate trusted Principal |
| ContentReadPort | Outbound port | Retrieve original bytes from the selected content descriptor, with supported ranges |
| S3Client | Outbound adapter | Implement ContentReadPort using an S3 SDK and configured endpoint, bucket and service identity |

Names are working vocabulary, not fixed method/class names. A port is a contract, not necessarily a separate runtime component or class. Authentication integration may be called during inbound request preparation rather than by each use case. The upload-first write adds WriteFile (inbound port), WriteFileUseCase, ContentPort (creation authorization/capability issuance), ContentServiceClient, and ContentWritePort. FilePort adds create/conditional update. S3Client implements ContentReadPort and ContentWritePort; the latter consumes signed instructions, not unrestricted PUT credentials. Digest calculation is an application function, not a separate service. SearchServiceClient is deferred.

The FileServiceClient and ContentServiceClient outbound adapters use Dapr Service Invocation as the preferred inter-service integration. The ports remain transport-neutral; App IDs and routing belong to configuration. Trusted Principal propagation is an application contract, distinct from Dapr workload identity. S3Client remains a native S3 protocol adapter for direct GET and signed PUT; do not route payloads through a binding merely to use Dapr. No dedicated MCPServer state store is assumed; durable mutation outcomes must still be owned and recoverable through the eventual service contracts. See [Dapr integration](../dapr-integration.md).

FileService owns all logical Workspace and path canonicalization and FileObject identity derivation. MCPServer collects the agent's intent and forwards requested identity arguments, without independently normalizing names or selecting an alternative target. Return the canonical reference supplied by FileService; an optional response-only echo of the requested path may assist correlation, but is not a second actionable identity. The same rules apply to other BFFs.

## 3. Ordinary read flow — agreed direction

The agent supplies at least Workspace and full path. MCPServer invokes FileService on behalf of the trusted Principal. FileService resolves the canonical logical resource and enforces the applicable policy. A denied or failed resolution produces a corresponding MCP outcome without an S3 request. A successful response supplies the FileObject or a sufficient coherent projection of its active manifest, descriptor and observation identifiers.

For the v0.1 single-descriptor, single-storage-domain profile, MCPServer uses the ContentObject identity from the descriptor verbatim as S3 Object Key. Endpoint and bucket are configuration. The read adapter uses the BFF's own scoped service identity to GET the object. No separate key mapping or ContentService/ContentActor invocation is required for an ordinary read. File bytes pass from S3 through MCPServer to the MCP result when returned inline. No payload traverses FileService or ContentService. Large-content reference delivery and multi-object reconstruction remain separate contract decisions.

```mermaid
sequenceDiagram
    participant H as Agent Harness
    participant M as MCPServer
    participant F as FileService
    participant P as Authorization Provider
    participant S as S3
    H->>M: read(workspace, path)
    Note over M: Establish trusted Principal
    M->>F: Resolve file (Principal, workspace, path)
    F->>P: Authorize logical read
    P-->>F: Decision
    alt Authorized and resolved
        F-->>M: FileObject observation
        M->>S: GET exact descriptor digest key
        S-->>M: Original bytes
        M-->>H: MCP result
    else Denied or resolution failed
        F-->>M: Denial / error
        M-->>H: Corresponding MCP outcome
    end
```

This sequence is a conceptual interaction, not a frozen RPC contract. Storage failures or missing committed content must be reported as failures, not successful empty reads. Revision checks, read ranges, response budgets and binary result representations follow the shared functional contract and remain to be refined. No automatic history access is implied.

## 4. Upload-first write flow — preferred direction

The preferred ordinary write is upload-first: the trusted BFF computes the digest, obtains an independently authorized create-only upload capability from ContentService, uploads directly to S3, establishes verified availability, then requests FileService to authorize and conditionally commit the FileObject. No preliminary FileService approval or ContentService-to-FileService callback is required. Denied, conflicting or abandoned logical writes may leave orphaned content; automated deletion is deferred.

A successful PUT establishes primary verified availability only after the combined signed checksum and atomic create-only protocol is qualified on the selected RGW deployment. On existing-key rejection or ambiguous response, establish trusted verified availability before logical commit; existence, ETag and 412 alone are insufficient. If the combined protocol fails, require synchronous verification or a different immutable creation mechanism. Readiness evidence and retry/recovery contracts remain open.

```mermaid
sequenceDiagram
    participant H as Agent Harness
    participant M as MCPServer
    participant C as ContentService
    participant S as S3 / RGW
    box ContentService internals
        participant E as ContentEventAdapter
        participant A as ContentActor
    end
    participant F as FileService
    H->>M: write(workspace, path, content, mode, preconditions)
    M->>M: Compute digest
    M->>C: PrepareUpload(Principal, digest)
    C->>C: Authorize physical creation
    alt Verified existing content
        C-->>M: Verified availability
    else Create capability
        C-->>M: Signed conditional PUT + required headers
        M->>S: PUT exact bytes
        S-->>M: Upload outcome
        Note over M,S: Establish verified availability before commit
        S--)E: ObjectCreated:Put (async, successful new creation)
        E->>A: Invoke by object identity
        A->>A: Independent lifecycle processing
    end
    M->>F: CreateFile / UpdateFile (Principal, descriptor, preconditions)
    F->>F: Authorize and conditionally commit
    F-->>M: Committed / denied / conflict
    M-->>H: Logical write outcome
```

The event branch is independent of MCPServer timing; it need not complete before FileService is called. Persistent asynchronous RGW ObjectCreated:Put notifications are the preferred trigger for an event adapter in ContentService to invoke ContentActor by exact object identity. Dapr activates the virtual actor on demand. Event arrival is independent of file association; no event alone proves a logical commit. Duplicate and missing events, existing-object reuse without a new event, and reconciliation must be handled. Tagging, additional inspection, classification and semantic ingestion are candidate asynchronous capabilities, not v0.1 scope commitments. Preserve original logical intent, applicable revision and operation identity. See [RGW implementation notes](../implementation/ceph-rgw-content-implementation.md) and [RGW validation](../validation/ceph-rgw-validation.md).

## 5. Access model

Two different authorization scopes apply. FileService enforces the end Principal's logical authorization. RGW enforces the BFF service identity's infrastructure permissions. The BFF is explicitly a trusted component: its storage credential is not dynamically restricted by Cerbos to the last authorized file. The end Principal does not receive that credential or choose a raw object key to bypass file resolution.

For ordinary reads the candidate minimum S3 permission is GetObject on the relevant configured storage scope; no ListBucket, DeleteObject or governance tag mutation is needed. For write, prefer scoped create-only presigned PUT rather than standing BFF PUT permission; backend qualification remains required. Direct access does not imply unrestricted storage credentials. The selected trust transport, credential delivery, key encoding and backend conformance require technical qualification. Physical reclamation is deferred in v0.1; future GC must account for reads in flight as well as commits.

## 6. Design and test implications

Unit-test ReadFileUseCase with a fake FilePort and ContentReadPort. Verify that successful logical resolution supplies the exact descriptor identity to the content port, and denial/failure causes no content retrieval. Test MCP translation, byte/range behavior and storage failures independently at adapter boundaries. Integrated validation uses real FileService persistence and S3-backed content, not only test doubles.

Do not create a speculative shared SDK or a port for every class. Introduce ports where an application capability depends on an external contract. Common application helpers may be extracted after other BFFs or operations demonstrate a real shared need. No specific programming language, SDK, RPC protocol, package naming or source layout is frozen by this component description.

## 7. Next steps

Refine the upload-first write contract, then workspaces/stat/list/delete and remaining supported modes. Refine the ContentService interaction, port boundaries, commit/retry contracts and tool result representation from those concrete flows. The initial [C4 Level 3 view](../c4/ANFS-MCPServer-components.md) is not a complete implementation inventory.

[Architecture Overview](../README.md) · [BFF Architecture](../BFF-architecture.md) · [FileService](FileService.md) · [ContentService](ContentService.md) · [MCP Shared Contract](../../functional/mcp/shared-contract.md)

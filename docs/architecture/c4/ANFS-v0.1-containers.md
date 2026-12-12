# ANFS — C4 Level 2: v0.1 Container View

**Status:** candidate microservice foundation, not approved deployment topology. **Scope:** applications and data stores within ANFS, with immediate external client. The diagram proposes independently deployable service boundaries for review; a C4 container is not necessarily a Kubernetes pod.

[Formal PlantUML source](ANFS-v0.1-containers.puml) · [Architecture Overview](../README.md)

```mermaid
flowchart TD
    H["AI Agent Harness<br/>External software system"]
    subgraph ANFS["ANFS — System boundary (v0.1 candidate)"]
      MCP["MCPServer<br/>Application / MCP BFF<br/>Orchestration; dev authentication stub"]
      F["FileService<br/>Application / Workspace and logical file state<br/>Dev authorization fake"]
      C["ContentService<br/>Application / storage control plane<br/>Internal ContentActor; authorization TBD"]
      DB[("File State Store<br/>file-state / PostgreSQL v1 via Dapr")]
      WS[("Workspace State Store<br/>workspace-state / PostgreSQL v1 via Dapr")]
      S3[("Content Store<br/>Data store / S3 (Ceph RGW candidate)")]
      MCP -->|File operations + trusted Principal| F
      MCP -->|Content operations + trusted Principal| C
      C -.->|Future liveness observation| F
      S3 -.->|Async object-created notification| C
      F -->|Reads and commits FileObject state| DB
      F -->|Reads and provisions Workspace state| WS
      C -->|Governs object access and verifies readiness| S3
      MCP -->|Direct payload transfer; scoped service access for read| S3
    end
    H -->|MCP tools| MCP
    classDef app fill:#438dd5,color:white,stroke:#2872b8
    classDef store fill:#438dd5,color:white,stroke:#2872b8
    classDef external fill:#777,color:white,stroke:#555
    class MCP,F,C app
    class DB,WS,S3 store
    class H external
```

**Key:** blue rectangles = proposed ANFS applications; blue cylinders = ANFS-owned logical data stores; grey = external software system; solid arrows = control/dependency relationships and the direct payload path; dashed arrows = candidate inter-service coordination relationships. Exact operation protocols are not selected. Actual store hosting and deployment are separate concerns. Dapr Service Invocation is the inter-service transport direction; exact HTTP/gRPC application contracts and deployment remain TBD. The diagram abstracts sidecars and component wiring. See [Dapr integration](../dapr-integration.md) for the candidate actor store and binding options.

MCPServer is the first BFF and uses the development authentication stub; FileService uses the functional authorization fake. These are internal dependencies, not separate C4 containers. The target external authentication and policy systems in Level 1 are replaced in this development profile; they are not required runtime integrations. MCPServer orchestrates client-facing operations and propagates the trusted Principal directly to the invoked services. FileService constructs the authorization context and enforces policy decisions for operations on its resources. FileService owns Workspace and FileObject state in separate Dapr PostgreSQL v1 components within its logical database; the foundation may provision Workspace definitions statically into workspace-state. Dapr transactions are scoped to one store. Workspace governs collection consistency; virtual directories derive from FileObject paths. FileService hosts WorkspaceActor and FileActor internally, with a transactional actor state-store dependency. See the [FileService Level 3 component view](ANFS-FileService-components.md). ContentService is the storage control plane and is expected to use delegated authorization for its own operations; its development provider and logical authorization context require refinement. No extra content metadata database is assumed. The proposed internal ContentActor and supporting Dapr runtime dependencies are described in the [Level 3 component view](ANFS-ContentService-components.md); actor state infrastructure and any additional operational persistence are still under review. Ceph RGW is the candidate S3 backend, subject to conformance validation. The direct client-to-S3 data path is established; MCPServer is the candidate transferring client for the first interface. ContentService is not a payload proxy. Ordinary MCPServer reads use its scoped S3 service identity after FileService authorization, with the descriptor digest as exact key and configured bucket/endpoint. No ContentService call occurs on that path. Presigned URLs remain a candidate for upload and delegated transfers, not a finalized protocol. The preferred ordinary write is upload-first: the trusted BFF computes the digest, obtains an independently authorized create-only upload capability from ContentService, uploads directly to S3, establishes verified availability, then requests FileService to authorize and conditionally commit the FileObject. No preliminary FileService approval or ContentService-to-FileService callback is required. Denied, conflicting or abandoned logical writes may leave orphaned content; automated deletion is deferred. A successful PUT establishes primary verified availability only after the combined signed checksum and atomic create-only protocol is qualified on the selected RGW deployment. On existing-key rejection or ambiguous response, establish trusted verified availability before logical commit; existence, ETag and 412 alone are insufficient. If the combined protocol fails, require synchronous verification or a different immutable creation mechanism. Readiness evidence and retry/recovery contracts remain open. Persistent asynchronous RGW ObjectCreated:Put notifications are the preferred trigger for an event adapter in ContentService to invoke ContentActor by exact object identity. Dapr activates the virtual actor on demand. Event arrival is independent of file association; no event alone proves a logical commit. Duplicate and missing events, existing-object reuse without a new event, and reconciliation must be handled. Tagging, additional inspection, classification and semantic ingestion are candidate asynchronous capabilities, not v0.1 scope commitments.

GatewayService is removed from the current application architecture. The three v0.1 application services are MCPServer, FileService and ContentService; supporting runtime infrastructure and stores are not counted as application services. WorkspaceService is removed from the current service proposal: Workspace belongs to FileService. SearchService, CoordinationService, external inference, event broker and automated reclamation are not mandatory separate containers in this foundation. Later C4 views will introduce them where justified. All domain correctness requirements remain applicable, even when coordination is embedded and dependencies are simulated.

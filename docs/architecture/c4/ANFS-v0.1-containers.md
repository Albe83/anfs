# ANFS — C4 Level 2: v0.1 Container View

**Status:** candidate microservice foundation, not approved deployment topology. **Scope:** applications and data stores within ANFS, with immediate external client. The diagram proposes independently deployable service boundaries for review; a C4 container is not necessarily a Kubernetes pod.

[Formal PlantUML source](ANFS-v0.1-containers.puml) · [Architecture Overview](../README.md)

```mermaid
flowchart TD
    H["AI Agent Harness<br/>External software system"]
    subgraph ANFS["ANFS — System boundary (v0.1 candidate)"]
      MCP["MCPService<br/>Application / MCP adapter"]
      GW["GatewayService<br/>Application / access and coordination<br/>Dev authentication stub"]
      F["FileService<br/>Application / Workspace and logical file state<br/>Dev authorization fake"]
      C["ContentService<br/>Application / immutable content management"]
      DB[("File State Store<br/>Data store / technology TBD")]
      S3[("Content Store<br/>Data store / S3")]
      MCP -->|Invokes application operations| GW
      GW -->|Passes trusted Principal and file operation| F
      GW -->|Coordinates content operations| C
      F -->|Validates content readiness via candidate contract| C
      F -->|Reads and commits Workspace / FileObject state| DB
      C -->|Coordinates and verifies immutable payloads| S3
      MCP -.->|Candidate authorized direct payload transfer| S3
    end
    H -->|MCP tools| MCP
    classDef app fill:#438dd5,color:white,stroke:#2872b8
    classDef store fill:#438dd5,color:white,stroke:#2872b8
    classDef external fill:#777,color:white,stroke:#555
    class MCP,GW,F,C app
    class DB,S3 store
    class H external
```

**Key:** blue rectangles = proposed ANFS applications; blue cylinders = ANFS-owned logical data stores; grey = external software system; solid arrows = candidate control/dependency relationships; dashed arrow = optional direct data-plane relationship, not an approved transfer protocol. Actual store hosting and deployment are separate concerns. Internal transport is TBD unless identified (MCP/S3).

GatewayService uses the development authentication stub; FileService uses the functional authorization fake. These are internal dependencies, not separate C4 containers. The target external authentication and policy systems in Level 1 are replaced in this development profile; they are not required runtime integrations. GatewayService propagates a trusted Principal. FileService constructs the authorization context and enforces policy decisions for operations on its resources. FileService owns Workspace and FileObject state; the foundation may provision Workspace definitions statically. Namespace is derived from FileObject paths. ContentService is responsible for immutable content storage and verification; no extra content metadata database is assumed. The FileService-to-ContentService readiness dependency is a candidate control-plane contract, not a selected distributed transaction or synchronous call. The direct payload transfer is authorized and optional; it does not grant unrestricted object-store access. GatewayService-to-ContentService coordination and direct transfer are candidate relationships: neither may bypass the required FileService decision for the logical resource. The binding mechanism is open. Byte routing, service invocation ordering and deployment independence remain open.

WorkspaceService is removed from the current service proposal: Workspace belongs to FileService. SearchService, CoordinationService, external inference, event broker and automated reclamation are not mandatory separate containers in this foundation. Later C4 views will introduce them where justified. All domain correctness requirements remain applicable, even when coordination is embedded and dependencies are simulated.

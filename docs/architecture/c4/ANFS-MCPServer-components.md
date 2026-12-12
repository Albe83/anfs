# ANFS — C4 Level 3: MCPServer Components

**Status:** initial Hexagonal Architecture component view, derived from ordinary read and upload-first write. Not a complete tool inventory or deployment diagram.

[Formal PlantUML source](ANFS-MCPServer-components.puml) · [MCPServer](../services/MCPServer.md) · [Parent container view](ANFS-v0.1-containers.md)

```mermaid
flowchart TD
    H["AI Agent Harness<br/>External software system"]
    F["FileService<br/>ANFS container"]
    C["ContentService<br/>ANFS container"]
    S[("Content Store<br/>S3 / Ceph RGW candidate")]
    I["Authentication Provider<br/>External system or development fake"]
    subgraph MCP["MCPServer — Container boundary"]
        A["MCPAdapter<br/>Inbound adapter"]
        subgraph Core["Application Core"]
            R["ReadFileUseCase<br/>Inbound port: ReadFile"]
            FP["FilePort<br/>Outbound contract"]
            CP["ContentReadPort<br/>Outbound contract"]
            W["WriteFileUseCase<br/>Inbound port: WriteFile"]
            WP["ContentWritePort<br/>Outbound contract"]
            GP["ContentPort<br/>Creation capability contract"]
            R --> FP
            W --> FP
            W --> WP
            W --> GP
            R --> CP
        end
        IP["AuthenticationProvider<br/>Identity port"]
        IA["AuthenticationAdapter<br/>Outbound adapter"]
        FC["FileServiceClient<br/>Outbound adapter"]
        SC["S3Client<br/>Outbound adapter"]
        CC["ContentServiceClient<br/>Outbound adapter"]
        A -->|Trusted context + write request| W
        CC -.->|Implements| GP
        SC -.->|Implements| WP
        A -->|Trusted context + read request| R
        A -->|Establish request context| IP
        IA -.->|Implements| IP
        FC -.->|Implements| FP
        SC -.->|Implements| CP
    end
    H -->|MCP| A
    IA --> I
    FC -->|Principal + logical resource| F
    SC ==>|GET / signed create-only PUT| S
    CC -->|Principal + digest| C
    classDef core fill:#85bbf0,color:#102a43,stroke:#2872b8
    classDef adapter fill:#438dd5,color:white,stroke:#2872b8
    classDef outside fill:#777,color:white,stroke:#555
    class R,W,FP,CP,WP,GP,IP core
    class A,IA,FC,SC,CC adapter
    class H,F,S,I,C outside
```

Solid arrows show usage/dependency; dashed implementation arrows point from adapters toward the contracts they implement. Port nodes are contracts shown for explanatory clarity, not separate deployables or necessarily separate C4 components. The composition root that binds the adapters is not shown. The thick arrow is the ordinary payload path. Identity integration is represented as an adapter dependency of inbound request preparation, not a call to a mandatory standalone ANFS identity service; a local stub is sufficient for the foundation. Logical authorization happens in FileService, not in MCPServer. ContentService is invoked only on the write path shown here, not on ordinary reads.

The diagram records only responsibilities established or proposed from the read flow. Remaining use cases are not preselected. See the [read sequence and access model](../services/MCPServer.md#3-ordinary-read-flow--agreed-direction). PlantUML and Mermaid native rendering have not been verified.

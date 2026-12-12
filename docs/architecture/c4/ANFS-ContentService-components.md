# ANFS — C4 Level 3: ContentService Components

**Status:** proposed component responsibilities; not a frozen implementation or deployment view.

[Formal PlantUML source](ANFS-ContentService-components.puml) · [ContentService](../services/ContentService.md) · [ContentActor](../services/ContentActor.md) · [Parent container view](ANFS-v0.1-containers.md)

```mermaid
flowchart TD
    M["MCPServer / BFF<br/>Container; orchestrates operations and transfers"]
    F["FileService<br/>Container; authoritative file state"]
    P["Authorization Provider<br/>External PDP or development fake"]
    S[("Content Store<br/>Ceph RGW candidate / S3")]
    D["Dapr actor infrastructure<br/>Runtime + required state infrastructure"]
    subgraph CS["ContentService — Container boundary"]
        A["Content API<br/>Component; access and routing"]
        B["ContentActor<br/>Component; virtual per-content governance"]
        O["Storage adapter<br/>Component; identity-as-key, signing, verification, tags"]
        E["ContentEventAdapter<br/>Component; object-created event ingress"]
        A -->|Governance operations when needed| B
        E -->|Invoke by exact object identity| B
        B -->|Invokes storage control operations| O
    end
    M -->|Content operations + trusted Principal| A
    A -.->|Candidate policy checks| P
    B -.->|Candidate resumed-operation checks| P
    B -.->|Future liveness observation| F
    B -->|Activation, turns, reminders; candidate| D
    O -->|Storage control operations| S
    M ==>|Direct authorized payload transfer| S
    S -.->|Persistent asynchronous ObjectCreated:Put| E
    classDef component fill:#85bbf0,color:#102a43,stroke:#2872b8
    classDef outside fill:#777,color:white,stroke:#555
    class A,B,O,E component
    class M,F,P,S,D outside
```

Blue boxes identify candidate components inside ContentService; grey boxes show dependencies outside that container, including other ANFS containers. The thick arrow is the direct payload data path, not through ContentService. Ordinary MCPServer reads use scoped service credentials after FileService authorization; they invoke neither Content API nor ContentActor. The control arrows from MCPServer apply to operations that require content governance, such as the candidate write flow. Dashed arrows denote unsettled integration/coordination relationships. The Dapr actor runtime and supporting state infrastructure are shown as one logical dependency for readability, not a proposed separately implemented ANFS service or exact deployment layout. The authorization provider can be a local development fake; its placement in the diagram represents the dependency contract, not mandatory separate deployment.

ContentActor and ContentEventAdapter belong to ContentService and are not separate ANFS applications. ContentActor represents a component/type hosting virtual actor instances; the diagram intentionally does not draw an instance for each digest. The storage adapter is a candidate responsibility grouping, not a separate service or required class. The event adapter is the preferred activation boundary; transport, delivery, acknowledgment and reconciliation remain open. It does not initiate a FileObject commit. Presigning need not activate an actor. No synchronous bidirectional invocation requirement is implied. FileService alone commits file state. No automated physical reclamation is required in v0.1.

PlantUML source and Mermaid structural preview require native rendering verification. No deployment or runtime test is claimed.

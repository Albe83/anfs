# ANFS — C4 Level 3: FileService Components

**Status:** established initial governance responsibilities; component names and coordination details remain working vocabulary.

```mermaid
flowchart TD
    B["MCPServer / BFF"]
    PDP["Authorization Provider"]
    DB[("file-state / PostgreSQL v1")]
    WS[("workspace-state / PostgreSQL v1")]
    AS[("FileService Actor State Store / PostgreSQL v2 preferred candidate")]
    R["Dapr actor runtime"]
    subgraph FS["FileService"]
        API["ServiceAPIAdapter / Dapr invocation"]
        subgraph Core["Application Core"]
            UC["File and Workspace use cases"]
            DM["Domain model / canonicalization and identity"]
            W["WorkspaceActor / structural admission and governance"]
            F["FileActor / individual governance"]
            AP["AuthorizationPort"]
            SP["FileStatePort"]
            WP["WorkspaceStatePort"]
            QP["FileQueryPort"]
            UC --> DM
            UC --> AP
            UC -->|Read| SP
            UC -->|Workspace definitions| WP
            W --> WP
            UC -->|List and discovery| QP
            UC -->|Canonical authorized structural intent| W
            UC -->|Individual mutation| F
            W --> QP
            W -.->|Structural coordination; protocol open| F
            F --> SP
        end
        PA["Authorization Adapter"]
        SA["File State Adapter / Dapr"]
        WA["Workspace State Adapter / Dapr"]
        QA["Query Adapter"]
        API --> UC
        PA -.->|Implements| AP
        SA -.->|Implements| SP
        WA -.->|Implements| WP
        QA -.->|Implements| QP
    end
    B -->|Trusted Principal and requested intent| API
    PA --> PDP
    SA --> DB
    WA --> WS
    QA --> DB
    W --> R
    F --> R
    R --> AS
```

WorkspaceActor and FileActor are internal governance components, not independent deployables. The actor runtime is shown as a dependency for clarity; sidecar and component wiring are abstracted. The three stores represent distinct logical responsibilities, not necessarily different databases or clusters. workspace-state and file-state are separate components in the FileService-owned database. Dapr state transactions cannot span them. Actor state is separately scoped and its backend is not fixed. Both actors use the same app-scoped actor state store. The read-only query adapter may use a PostgreSQL binding or native driver.

Solid arrows indicate usage or application flow; dashed arrows indicate contract implementation or coordination still under design. FileService owns canonicalization in the application/domain core; no independent BFF path policy or additional deployable is introduced. WorkspaceActor acts as domain admission controller for structural mutations. The WorkspaceActor-to-FileActor relationship is conceptual, not a fixed call/commit sequence. FileService enforces authorization, verified content readiness and conditional commits for all entry points. Future event ingress/publication remains to be designed, not a separate mandatory component.

[PlantUML](ANFS-FileService-components.puml) · [FileService](../services/FileService.md) · [WorkspaceActor](../services/WorkspaceActor.md) · [FileActor](../services/FileActor.md) · [Container view](ANFS-v0.1-containers.md)

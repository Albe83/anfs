# ANFS — C4 Level 1: System Context

**Status:** target context proposal. **Scope:** ANFS as one software system. This view does not describe internal services or deployment.

[Formal PlantUML source](ANFS-system-context.puml) · [Architecture Overview](../README.md)

```mermaid
flowchart LR
    H["Agent operator<br/>Person"]
    A["AI Agent Harness<br/>External software system<br/>Runs agents and invokes tools"]
    ANFS["ANFS<br/>Software system<br/>Persistent, authorized agent filesystem"]
    I["Authentication System<br/>External software system<br/>Trusted Principal description"]
    P["Authorization System<br/>External software system<br/>Policy decisions"]
    M["Inference Platform<br/>External software system<br/>Embeddings / ranking, future"]
    H -->|Operates| A
    A -->|Uses filesystem capabilities| ANFS
    ANFS -->|Obtains trusted identity context| I
    ANFS -->|Requests authorization decisions| P
    ANFS -.->|Uses discovery inference when introduced| M
    classDef system fill:#1168bd,color:white,stroke:#0b4884
    classDef external fill:#777,color:white,stroke:#555
    class ANFS system
    class H,A,I,P,M external
```

**Key:** blue = system in scope; grey = external person/software system; solid arrows = target dependency; dashed arrows = later capability. Arrows represent directed usage/dependency, not complete request/response data flow.

The AI agent runs in its harness (e.g. OpenCode or an agent platform); no agent orchestration is assumed inside ANFS. Authentication supplies trusted Principal context; authorization evaluates Principal–Action–Resource. v0.1 can substitute these two provider dependencies using controlled stubs/fakes. Inference is not required in v0.1. ANFS-owned metadata and content stores appear at Level 2 rather than as external actors in this context view. No specific identity system or external inference provider is selected.

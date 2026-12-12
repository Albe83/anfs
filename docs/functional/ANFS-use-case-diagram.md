# ANFS — Use Case Diagram: AI Agent

| Attribute | Value |
|---|---|
| Version | 0.1 — draft for review |
| Source document | [ANFS — AI Agent User Stories](ANFS-user-stories-ai-agent.md) |
| Primary actor | AI Agent |
| Scope | ANFS as a black box |
| Status | Discovery |

## 1. Method

The use cases are derived from the 47 user stories in the source document (original Italian source blob `cf66017145cf56e3c748f5c6156c6dc008a9db1aaacc5bcdbb818992da1859a7`). They are grouped by observable agent goals, not by APIs, internal components, or technologies. Associations do not represent a chronological sequence.

Coding agents, research agents, SRE agents, document agents, and subagents are operating contexts of the same role. A second authorized agent may participate in collaboration use cases as another instance of that role. Human users and administrators are not yet modeled. The File Actors in the technical architecture are not external UML actors.

## 2. Overview diagram

```mermaid
flowchart LR
    A["«actor» AI Agent"]
    subgraph ANFS["Agent Native Filesystem"]
        direction TB
        subgraph Discovery["Access and discovery"]
            U01([Access the workspace])
            U02([Explore the filesystem])
            U03([Search content])
            U04([Inspect a resource])
            U05([Read content])
        end
        subgraph Management["Resource management"]
            U06([Create files])
            U07([Modify content])
            U08([Modify multiple files])
            U09([Organize the namespace])
            U10([Manage metadata])
            U11([Verify or recover an operation])
        end
        subgraph Collaboration["Collaboration and continuity"]
            U12([Share artifacts])
            U13([Resume work])
            U14([Store and retrieve memory])
            U15([Detect changes])
        end
    end
    A --- U01 & U02 & U03 & U04 & U05
    A --- U06 & U07 & U08 & U09 & U10 & U11
    A --- U12 & U13 & U14 & U15
```

Mermaid provides a readable representation on GitHub, not native UML use case notation. The formal model is maintained in the [standalone PlantUML source](ANFS-use-case-diagram.puml). The SVG below is derived from the same 15 use cases and associations; it is not an export from the PlantUML renderer. In case of divergence, the `.puml` source is authoritative.

![Formal UML diagram — AI Agent](ANFS-use-case-diagram.svg)

To regenerate an export with PlantUML, run `plantuml -charset UTF-8 -tsvg ANFS-use-case-diagram.puml` from this directory with PlantUML installed.

<details>
<summary>PlantUML source</summary>

```plantuml
@startuml
left to right direction
actor "AI Agent" as A
rectangle "Agent Native Filesystem" {
  package "Access and discovery" {
    usecase "UC01 — Access the workspace" as U01
    usecase "UC02 — Explore the filesystem" as U02
    usecase "UC03 — Search content" as U03
    usecase "UC04 — Inspect a resource" as U04
    usecase "UC05 — Read content" as U05
  }
  package "Resource management" {
    usecase "UC06 — Create files" as U06
    usecase "UC07 — Modify content" as U07
    usecase "UC08 — Modify multiple files" as U08
    usecase "UC09 — Organize the namespace" as U09
    usecase "UC10 — Manage metadata" as U10
    usecase "UC11 — Verify or recover an operation" as U11
  }
  package "Collaboration and continuity" {
    usecase "UC12 — Share artifacts" as U12
    usecase "UC13 — Resume work" as U13
    usecase "UC14 — Store and retrieve memory" as U14
    usecase "UC15 — Detect changes" as U15
  }
}
A -- U01
A -- U02
A -- U03
A -- U04
A -- U05
A -- U06
A -- U07
A -- U08
A -- U09
A -- U10
A -- U11
A -- U12
A -- U13
A -- U14
A -- U15
@enduml
```

</details>

## 3. Catalog and traceability

| ID | Agent goal | Observable outcome | User stories |
|---|---|---|---|
| UC01 | Access the workspace | I know the scope, capabilities, and restrictions | A01, A03 |
| UC02 | Explore the filesystem | I locate directories and paths using listing and globbing, including applicable instructions | A02, B01, B02, B07 |
| UC03 | Search content | I find exact matches, regex matches, or semantic results, with stated filters, limits, and coverage | A02, B03, B04, B05, B06, B07, B08 |
| UC04 | Inspect a resource | I know its properties, references, provenance, and available information without reading everything | C03, C06, G05 |
| UC05 | Read content | I obtain all or part of the content, including non-textual content or derived representations, with verifiable consistency | A02, C01, C02, C04, C05, C06, F06 |
| UC06 | Create files | I save new textual, binary, or large content | D01, D05 |
| UC07 | Modify content | I replace, edit, append, or update portions of content | D02, D03, D04, D07, F02 |
| UC08 | Modify multiple files | I coordinate a group of changes and know their outcome according to the stated guarantees | D06, F01, F02 |
| UC09 | Organize the namespace | I create/remove directories, move, rename, copy, or delete resources | E01, E02, E03, E04 |
| UC10 | Manage metadata | I associate and update structured information that can be used for discovery | E05, B06, C03 |
| UC11 | Verify or recover an operation | I determine the outcome, recover from uncertain results, and compare observed states | F01, F02, F03, F04, F05 |
| UC12 | Share artifacts | I publish references accessible to authorized recipients, with isolation and handover materials | G01, G02, G03 |
| UC13 | Resume work | A new session retrieves confirmed materials and understands the state of the task | H01, G03 |
| UC14 | Store and retrieve memory | I record selected knowledge, retrieve it by relevance, and distinguish temporary from durable resources | H02, H03, H04 |
| UC15 | Detect changes | I can observe relevant changes and distinguish them from previously observed events | H05 |

UC13 and UC14 are composite use cases focused on agent value: they reuse creation, modification, search, reading, and metadata capabilities. They do not imply session management, agent orchestration, or a standalone memory subsystem. UC15 remains a P2 hypothesis and does not assume a particular notification mechanism.

## 4. Cross-cutting requirements

| Story | Application |
|---|---|
| G04 | All operations, including search, listing, and reference resolution, respect the authorized scope. |
| F01 | Mutations make their outcomes observable. |
| F02 | Conditional mutations prevent silent loss of updates. |
| F03 | Mutations with uncertain outcomes can be verified or retried according to stated guarantees. |
| F04 | Errors, unavailability, and limits are distinguishable within security rules. |
| I01, I02 | Resources can be used through different tools and interfaces with stated consistency guarantees; these are not new persistence goals. |

**Coverage:** all 47 stories are represented in the catalog or cross-cutting requirements. Repeated stories indicate reuse or applicability across multiple use cases, not new requirements.

## 5. Functional detail of UC03 — Search content

```mermaid
flowchart LR
    A["«actor» AI Agent"]
    subgraph ANFS["ANFS — Discovery"]
        S([Search content])
        L([Search for exact text])
        R([Search with regex])
        V([Search by meaning])
        F([Combine criteria and filters])
        P([Explore more results])
    end
    A --- S
    L -->|generalization| S
    R -->|generalization| S
    V -->|generalization| S
    F -.->|«extend»| S
    P -.->|«extend»| S
```

The first three are specializations of the search use case. Additional filters and subsequent pages are conditional extensions when requested. Coverage and freshness are observable search guarantees, not necessarily separate operations. Globbing belongs to UC02: it searches paths, not content. Hybrid search is one possible combination of criteria, not an implementation requirement.

## 6. End-to-end scenarios

| Source scenario | Use cases involved (not a mandatory sequence) |
|---|---|
| S01 — Fix a defect | UC01, UC02, UC03, UC05, UC06, UC07, UC11 |
| S02 — Investigate an incident | UC03, UC04, UC05, UC06 |
| S03 — Process documents and produce a deliverable | UC04, UC05, UC06, UC12 |
| S04 — Two agents modify the same document | UC05, UC07, UC11 |
| S05 — Delegate and resume | UC06, UC12, UC13, UC14 |
| S06 — Attempt unauthorized access | UC01, UC03, UC04, UC05; G04 cross-cutting |

## 7. Limitations and next steps

The diagram does not prescribe an execution flow, multi-file atomicity, an API specification, or a roadmap. UML «include» relationships are not added without mandatory behavior established by the stories; authorization and correctness remain cross-cutting conditions. Historical versioning remains out of scope, as in the source document. The model is a derived proposal for review, not yet approved. The next step is to write textual use case specifications (preconditions, main flow, alternative flows, postconditions, and acceptance criteria).

## 8. Documentation convention

All formal ANFS documentation and diagram labels are maintained in English. Markdown is used for analysis, Mermaid for embedded summaries, PlantUML as the authoritative UML source, and SVG for readable diagram representations.

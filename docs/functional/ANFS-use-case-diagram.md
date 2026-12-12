# ANFS — Use Case Diagram: AI Agent

| Attribute | Value |
|---|---|
| Version | 0.1 — draft for review |
| Source document | [ANFS — AI Agent User Stories](ANFS-user-stories-ai-agent.md) |
| Primary actor | AI Agent |
| Scope | ANFS as a black box |
| Status | Discovery |

## 1. Method

The use cases are derived from the 47 user stories in the source document (original Italian source blob `cf66017145cf56e3c748f5c6156c6dc008a9db1aaacc5bcdbb818992da1859a7`). The current English individual story documents linked in the catalog below are authoritative; the original blob is retained as historical provenance only. Use cases are grouped by observable agent goals, not by APIs, internal components, or technologies. Associations do not represent a chronological sequence.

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

The standalone `.puml` file is the single maintained formal source; this document does not duplicate its contents.

## 3. Catalog and traceability

| ID / specification | Agent goal | Observable outcome | User stories |
|---|---|---|---|
| [UC01](use-cases/UC01-access-workspace.md) | Access the workspace | I know the scope, capabilities, and restrictions | [A01](user-stories/A-orientation/A01-access-the-relevant-workspace.md), [A03](user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md) |
| [UC02](use-cases/UC02-explore-filesystem.md) | Explore the filesystem | I locate directories and paths using listing and globbing, including applicable instructions | [A02](user-stories/A-orientation/A02-locate-applicable-instructions.md), [B01](user-stories/B-discovery/B01-explore-a-directory.md), [B02](user-stories/B-discovery/B02-search-by-path-pattern.md), [B07](user-stories/B-discovery/B07-explore-large-result-sets.md) |
| [UC03](use-cases/UC03-search-content.md) | Search content | I find exact matches, regex matches, or semantic results, with stated filters, limits, and coverage | [A02](user-stories/A-orientation/A02-locate-applicable-instructions.md), [B03](user-stories/B-discovery/B03-search-for-exact-text.md), [B04](user-stories/B-discovery/B04-search-using-regular-expressions.md), [B05](user-stories/B-discovery/B05-search-by-meaning.md), [B06](user-stories/B-discovery/B06-combine-discovery-criteria.md), [B07](user-stories/B-discovery/B07-explore-large-result-sets.md), [B08](user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md) |
| [UC04](use-cases/UC04-inspect-resource.md) | Inspect a resource | I know its properties, references, provenance, and available information without reading everything | [C03](user-stories/C-reading/C03-inspect-without-reading-content.md), [C06](user-stories/C-reading/C06-cite-reproducible-evidence.md), [G05](user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md) |
| [UC05](use-cases/UC05-read-content.md) | Read content | I obtain all or part of the content, including non-textual content or derived representations, with verifiable consistency | [A02](user-stories/A-orientation/A02-locate-applicable-instructions.md), [C01](user-stories/C-reading/C01-read-a-known-file.md), [C02](user-stories/C-reading/C02-read-only-a-portion.md), [C04](user-stories/C-reading/C04-access-non-textual-content.md), [C05](user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md), [C06](user-stories/C-reading/C06-cite-reproducible-evidence.md), [F06](user-stories/F-verification-recovery/F06-read-a-consistent-state-during-processing.md) |
| [UC06](use-cases/UC06-create-files.md) | Create files | I save new textual, binary, or large content | [D01](user-stories/D-content-mutation/D01-create-a-new-file.md), [D05](user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md) |
| [UC07](use-cases/UC07-modify-content.md) | Modify content | I replace, edit, append, or update portions of content | [D02](user-stories/D-content-mutation/D02-replace-content-in-full.md), [D03](user-stories/D-content-mutation/D03-make-targeted-text-modifications.md), [D04](user-stories/D-content-mutation/D04-append-information.md), [D07](user-stories/D-content-mutation/D07-modify-binary-ranges.md), [F02](user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md) |
| [UC08](use-cases/UC08-modify-multiple-files.md) | Modify multiple files | I coordinate a group of changes and know their outcome according to the stated guarantees | [D06](user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md), [F01](user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F02](user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md) |
| [UC09](use-cases/UC09-organize-namespace.md) | Organize the namespace | I create/remove directories, move, rename, copy, or delete resources | [E01](user-stories/E-resource-management/E01-create-and-remove-directories.md), [E02](user-stories/E-resource-management/E02-move-or-rename.md), [E03](user-stories/E-resource-management/E03-copy-for-experimentation.md), [E04](user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md) |
| [UC10](use-cases/UC10-manage-metadata.md) | Manage metadata | I associate and update structured information that can be used for discovery | [E05](user-stories/E-resource-management/E05-associate-structured-information.md), [B06](user-stories/B-discovery/B06-combine-discovery-criteria.md), [C03](user-stories/C-reading/C03-inspect-without-reading-content.md) |
| [UC11](use-cases/UC11-verify-recover-operation.md) | Verify or recover an operation | I determine the outcome, recover from uncertain results, and compare observed states | [F01](user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F02](user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md), [F03](user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md), [F04](user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md), [F05](user-stories/F-verification-recovery/F05-verify-changes-made.md) |
| [UC12](use-cases/UC12-share-artifacts.md) | Share artifacts | I publish references accessible to authorized recipients, with isolation and handover materials | [G01](user-stories/G-collaboration/G01-share-an-artifact.md), [G02](user-stories/G-collaboration/G02-work-in-isolation.md), [G03](user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md) |
| [UC13](use-cases/UC13-resume-work.md) | Resume work | A new session retrieves confirmed materials and understands the state of the task | [H01](user-stories/H-memory-continuity/H01-resume-after-an-interruption.md), [G03](user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md) |
| [UC14](use-cases/UC14-store-retrieve-memory.md) | Store and retrieve memory | I record selected knowledge, retrieve it by relevance, and distinguish temporary from durable resources | [H02](user-stories/H-memory-continuity/H02-retain-selective-memory.md), [H03](user-stories/H-memory-continuity/H03-retrieve-only-the-memory-i-need.md), [H04](user-stories/H-memory-continuity/H04-distinguish-temporary-materials-from-durable-knowledge.md) |
| [UC15](use-cases/UC15-detect-changes.md) | Detect changes | I can observe relevant changes and distinguish them from previously observed events | [H05](user-stories/H-memory-continuity/H05-notice-relevant-changes.md) |

UC13 and UC14 are composite use cases focused on agent value: they reuse creation, modification, search, reading, and metadata capabilities. They do not imply session management, agent orchestration, or a standalone memory subsystem. UC15 remains a P2 hypothesis and does not assume a particular notification mechanism.

**Initial phase scope (DM-02):** UC02 and UC09 include virtual directory prefixes; persistent empty non-root directory creation/removal is deferred. UC09 retains its original goal and story mapping, including E01, for traceability. See [Conceptual Domain Model](ANFS-conceptual-domain-model.md#5-logical-namespace-and-directory-representation--dm-02).

## 4. Cross-cutting requirements

| Story | Application |
|---|---|
| [G04](user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | All operations, including search, listing, and reference resolution, respect the authorized scope. |
| [F01](user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md) | Mutations make their outcomes observable. |
| [F02](user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md) | Conditional mutations prevent silent loss of updates. |
| [F03](user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md) | Mutations with uncertain outcomes can be verified or retried according to stated guarantees. |
| [F04](user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) | Errors, unavailability, and limits are distinguishable within security rules. |
| [I01](user-stories/I-interoperability/I01-use-traditional-tools-on-files.md), [I02](user-stories/I-interoperability/I02-work-through-different-interfaces.md) | Resources can be used through different tools and interfaces with stated consistency guarantees; these are not new persistence goals. |

**Traceability coverage:** all 47 stories are represented in the catalog or cross-cutting requirements. This is document mapping coverage, not implementation or acceptance-test coverage. Repeated stories indicate reuse or applicability across multiple use cases, not new requirements.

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

The [formal PlantUML source for this detail](ANFS-use-case-search.puml) represents the same relationships. The first three are specializations of the search use case. Additional filters and subsequent pages are conditional extensions when requested. Coverage and freshness are observable search guarantees, not necessarily separate operations. Globbing belongs to UC02: it searches paths, not content. Hybrid search is one possible combination of criteria, not an implementation requirement.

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

The diagram does not prescribe an execution flow, multi-file atomicity, an API specification, or a roadmap. UML «include» relationships are not added without mandatory behavior established by the stories; authorization and correctness remain cross-cutting conditions. Historical versioning remains out of scope, as in the source document. The model is a derived proposal for review, not yet approved. The [15 textual use case specifications](use-cases/README.md) and [shared business rules](business-rules/README.md) now expand the observable behavior, including alternative and exception flows, postconditions, and existing acceptance traceability. They remain drafts for review; the next gate is to resolve open functional decisions and validate the candidate interface.

## 8. Documentation convention

All formal ANFS documentation and diagram labels are maintained in English. Markdown is used for analysis, Mermaid for embedded summaries, PlantUML as the authoritative UML source, and SVG for readable diagram representations.

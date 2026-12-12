# ANFS — Agent Native Filesystem

ANFS is a proposed agent-oriented virtual filesystem. The current repository documents the functional baseline, conceptual domain model, incremental release direction, candidate MCP interface and initial microservice architecture views. It does not yet contain an implemented server or an approved API.

## Documentation

| Document | Purpose |
|---|---|
| [AI Agent User Stories Overview](docs/functional/ANFS-user-stories-ai-agent.md) | Product scope, story map, nine epic indexes, 47 user stories, acceptance scenarios and quality requirements. |
| [Use Case Diagram and Catalog](docs/functional/ANFS-use-case-diagram.md) | 15 agent-facing use cases, formal PlantUML sources and story traceability. |
| [Use Case Specifications](docs/functional/use-cases/README.md) | 15 textual black-box behavior specifications, flows, acceptance traceability and interface review. |
| [Business Rules](docs/functional/business-rules/README.md) | 15 derived shared functional rules linked to source criteria. |
| [Conceptual Domain Model](docs/functional/ANFS-conceptual-domain-model.md) | Core entities, relationships, invariants and seven established conceptual decision directions. |
| [Functional Requirements Consolidation](docs/functional/ANFS-functional-requirements-consolidation.md) | Reconciled initial scope, decision impacts, remaining contract decisions and proposed release-validation gates. |
| [Release Roadmap](docs/planning/ANFS-release-roadmap.md) | v0.1 foundation, v1.0 product target, incremental capabilities and simulation strategy. |
| [Architecture Overview](docs/architecture/README.md) | Initial service vocabulary, responsibilities and C4 system-context/container views. |
| [MCP Tool Overview](docs/functional/ANFS-MCP-tool-specification.md) | 18 candidate tools, priorities, bidirectional use-case mapping and open decisions. |
| [MCP Shared Contract](docs/functional/mcp/shared-contract.md) | Common interface semantics, error handling, consistency and recovery. |
| [Individual Tool Specifications](docs/functional/mcp/tools/) | Tool-specific functional contracts. |
| [Documentation Review](docs/functional/ANFS-documentation-review.md) | Consistency review, corrections and remaining design/validation gaps. |

## Documentation governance

All formal documentation is maintained in English. Individual user stories are authoritative for the discovered functional requirements and their acceptance criteria. The [Functional Requirements Consolidation](docs/functional/ANFS-functional-requirements-consolidation.md) records initial-phase applicability and proposed scope refinements; it does not silently delete or approve source criteria. The use-case catalog is authoritative for the derived use-case mapping. The individual use case specifications describe derived observable behavior; the business-rule catalog consolidates shared functional invariants without superseding source stories. The shared MCP contract and individual tool specifications describe the candidate interface; a tool must not redefine a functional requirement silently. The overviews and epic indexes are navigation and traceability views. PlantUML files are the authoritative formal diagram sources; Mermaid and SVG are readable representations.

The incremental release direction and microservice naming are recorded separately from the functional requirements. The C4 architecture views describe proposed boundaries, not an implemented deployment. Status remains **draft for review**. Mapping coverage is not implementation or test coverage. Open decisions require review before the affected contracts are frozen. Preserve identifiers when revising documents, and update the related mappings together.

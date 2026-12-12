# ANFS — Architecture Overview

| Attribute | Value |
|---|---|
| Version | 0.1 — initial architecture working draft |
| Date | December 12, 2026 |
| Status | Microservice direction established; service boundaries and naming under review |
| Scope | Service vocabulary, ownership and first C4 views |

## 1. Purpose

ANFS will be developed as a microservice-oriented system. This document introduces service and subsystem vocabulary independently of the domain entities. It complements the [Conceptual Domain Model](../functional/ANFS-conceptual-domain-model.md) and [Incremental Release Roadmap](../planning/ANFS-release-roadmap.md); it does not replace functional contracts or select a finished deployment topology.

A service is a candidate independently deployable application with a coherent responsibility and explicit contract. A subsystem can contain services, data stores and internal components. Not every domain entity or internal interface requires its own microservice. Use PascalCase names in architecture documents (FileService, ContentService); repository directory names, executable names, DNS names and API versioning conventions remain open.

## 2. Candidate service vocabulary

| Name | Responsibility / data ownership | v0.1 proposal |
|---|---|---|
| FileService | Authoritative logical file state: FileObject identity, namespace, current metadata, embedded manifests, active selection, resource revisions and committed reference mutations. Owns file-state persistence and enforces state/namespace preconditions. | Real |
| ContentService | Immutable ContentObject management: content addressing, verification, persistence coordination, transfer support and eventual physical reclamation. Does not own FileObject references or decide which logical files are authorized. | Real responsibility; independent service boundary proposed |
| GatewayService | Application entry point / policy enforcement boundary. Builds trusted Principal–Action–Resource context, delegates authentication/authorization decisions and routes or coordinates application requests. Does not own file state or act as a payload proxy by default. | Real, with replaceable authentication/authorization dependencies |
| MCPService | MCP-facing adapter/BFF. Maps tool requests/results to ANFS application operations. Does not become an alternative authoritative file store or policy decision point. | Real |
| SearchService | Derived content/metadata discovery, indexing and exact/ranked query capabilities. Search state is not authoritative logical file state. | Deferred |
| WorkspaceService | Potential owner of Workspace definitions and administrative lifecycle. Static Workspace configuration is sufficient for the foundation. No persistent Grant or Principal entity is implied. | Candidate only; no separate deployment yet |
| CoordinationService | Potential mutation coordination and operation recovery boundary; may use actor-based coordination. FileService remains authoritative for committed file state. | Candidate only; correctness required even if embedded elsewhere |
| Authentication Provider | Supplies a trusted Principal description, not necessarily an ANFS-owned service. | Controlled stub |
| Authorization Provider | Policy Decision Point contract: Principal, Action, Resource. Cerbos is preferred candidate, not final technology decision. | Functional Workspace-membership fake |

Event publication/consumers, inference integration and garbage-collection execution are subsystem responsibilities to refine later. Garbage collection uses all retained manifest references (DM-07); ContentService cannot infer liveness solely from S3 object existence or its own metadata. FileService supplies authoritative reference information; coordination of safe physical deletion is open. Do not require a separate GarbageCollectionService in the foundation.

### Key boundary for discussion: FileService vs ContentService

FileService owns what the file means and which immutable payloads it references. ContentService owns handling and integrity of those payloads. ContentManifest and ContentDescriptor are embedded values owned by FileService, not separately persisted ContentService entities. A confirmed ordinary file references complete, verified immutable content. Neither service may independently make a partial upload visible as a confirmed file.

Separating these responsibilities does not settle the byte-transfer topology. The existing direction is control-plane/data-plane separation: ANFS authorizes and coordinates transfers, while direct authorized access to S3 by an adapter or harness is a candidate for moving bytes without proxying them through GatewayService or FileService. ContentService could manage transfer grants and verification without proxying all payload bytes. Exact credentials, transfer protocol, hashing/verification placement, trust boundaries and whether ContentService must be separately deployed in v0.1 remain open. No uncontrolled direct access by digest is allowed.

## 3. C4 views

C4 describes architecture at progressively finer levels of detail. Level 1 is system context; Level 2 zooms into applications and stores inside the system boundary. Levels 3 (components), 4 (code) and deployment/dynamic views will be added when useful. See the [official C4 model](https://c4model.com/) and its [context](https://c4model.com/diagrams/system-context) and [container](https://c4model.com/diagrams/container) guidance. C4 containers are logical deployable applications/data stores, not necessarily OCI containers or Kubernetes pods.

- [Level 1 — System Context](c4/ANFS-system-context.md)
- [Level 2 — v0.1 Container View](c4/ANFS-v0.1-containers.md)

The context view depicts the target system and its external relationships. The v0.1 container view is a candidate foundation, not a v1.0 deployment diagram. PlantUML source is authoritative for the proposed C4 views; Markdown Mermaid previews are readable structural counterparts. No native diagram-rendering or deployment validation is claimed. No L3 diagram until the service responsibilities and interfaces are sufficiently understood.

## 4. Decisions to refine

| ID | Topic | Current direction |
|---|---|---|
| AR-01 | Service boundaries and vocabulary | FileService and ContentService are initial proposed names; GatewayService/MCPService and other candidates need review. |
| AR-02 | File vs content interaction | Explicit authority for FileObject commit and immutable payload readiness; no selected transaction or upload protocol. |
| AR-03 | Identity and policy integration | DM-06; development stubs/fakes replaceable by actual external providers. |
| AR-04 | Workspace ownership | Static provisioning for foundation; independent WorkspaceService not required by the domain. |
| AR-05 | Mutation coordination | Choose whether/how a coordination service or actor runtime is needed; no degradation of correctness. |
| AR-06 | Persistence, eventing and discovery | S3-backed immutable content direction established; exact metadata store, messaging, search/index contracts and deployment remain to be formalized. |
| AR-07 | Payload transfer and lifecycle | Control/data-plane separation candidate; authorized direct transfer, integrity and safe GC mechanics open. |

These identifiers are architectural review topics, not approved ADRs. Keep cross-references to DM and FR/MCP decisions; do not silently override the domain model. No implementation, deployment or infrastructure has been created.

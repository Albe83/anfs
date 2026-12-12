# ANFS — BFF Architecture

| Attribute | Value |
|---|---|
| Status | Product-owner direction established; detailed BFF contracts under review |
| Architecture topics | AR-01, AR-02, AR-03, AR-05 |
| Foundation BFF | MCPServer |

## 1. Responsibility

Each Backend for Frontend (BFF) is a client-facing application orchestrator specialized for the interface it serves. A BFF knows the ANFS services needed to implement its client-facing contract, invokes them directly, composes their operations and propagates the trusted representation of the Principal on whose behalf it acts.

The application GatewayService is removed from the current architecture, including the v0.1 foundation. No additional ANFS-native unified public API is assumed. Kubernetes ingress, API gateways, networking, service invocation infrastructure and other platform facilities are distinct concerns. This decision does not prohibit their use or preclude a future application entry point if an independent responsibility emerges.

## 2. Ownership

| Concern | Owner |
|---|---|
| Client-facing protocol, request/result mapping and session interaction | BFF |
| Obtaining trusted Principal context via authentication | BFF using Authentication Provider |
| Direct service invocation and composition of client-facing operations | BFF |
| Payload handling appropriate to client protocol | BFF or transferring client; direct authorized S3 access, not via a content proxy |
| Resource policy decision and enforcement | Resource-owning service with delegated PDP |
| Authoritative logical state, invariants and conditional commit | FileService |
| Content identity, controlled S3 access, verification and physical lifecycle | ContentService, candidate ContentActor |
| Derived discovery and index state | Future SearchService |
| Durable operation recovery, internal coordination and trust transport | Specific ownership and contracts to be refined |

A BFF does not become an alternative source of authoritative domain state, policy decision point, or unrestricted storage credential holder. It may translate and aggregate results but must preserve confirmed/failed/unknown outcomes and supported modes. Domain rules must not be reimplemented independently in every BFF.

## 3. Principal propagation

The BFF authenticates its client through a replaceable Authentication Provider contract and obtains the trusted Principal description. It passes the relevant trusted context when invoking each ANFS service. Downstream services construct their own resource/action projections and enforce their own delegated authorization decisions. A BFF does not grant authorization merely by forwarding attributes or claim authority over an arbitrary caller-selected Principal.

Trusted inter-service propagation, credentials, delegation when a service calls another service, identity refresh and revocation semantics are open under AR-03. The v0.1 profile can use controlled authentication stubs and functional policy fakes. This is not a production authentication deployment.

## 4. Orchestration boundary

BFF orchestration is composition of application capabilities for the client-facing operation. Resource governance is a different responsibility: services and their internal actors preserve resource-specific invariants and lifecycle independently of any BFF.

For an ordinary read, the trusted BFF invokes FileService to resolve an authorized FileObject, then retrieves its active content directly from S3 using the BFF's own scoped service identity. ContentService is not invoked. Endpoint and bucket are configuration; the descriptor digest is the exact key. The BFF must never accept an arbitrary client-selected digest as a substitute for the authorized file observation. Presigned access remains a candidate for other transfer modes. The preferred ordinary write is upload-first: the trusted BFF computes the digest, obtains an independently authorized create-only upload capability from ContentService, uploads directly to S3, establishes verified availability, then requests FileService to authorize and conditionally commit the FileObject. No preliminary FileService approval or ContentService-to-FileService callback is required. Denied, conflicting or abandoned logical writes may leave orphaned content; automated deletion is deferred. A successful PUT establishes primary verified availability only after the combined signed checksum and atomic create-only protocol is qualified on the selected RGW deployment. On existing-key rejection or ambiguous response, establish trusted verified availability before logical commit; existence, ETag and 412 alone are insufficient. If the combined protocol fails, require synchronous verification or a different immutable creation mechanism. Readiness evidence and retry/recovery contracts remain open.

Hexagonal Architecture separates application orchestration from inbound and outbound adapters; the first concrete decomposition is [MCPServer](services/MCPServer.md). Common client libraries or reusable orchestration helpers are possible if useful. No shared library, SDK, transport or additional coordination microservice is selected by this decision.

## 5. Release scope

The v0.1 application architecture consists of MCPServer, FileService and ContentService, plus necessary storage and supporting infrastructure. MCPServer is the first BFF; its first internal component view and read flow are recorded, including upload-first write; remaining interface mappings require refinement. Future FUSE, Web and Sync BFFs are candidates, not selected release commitments. SearchService remains deferred from v0.1.

See [Architecture Overview](README.md), [v0.1 Container View](c4/ANFS-v0.1-containers.md), [FileService](services/FileService.md) and [ContentService](services/ContentService.md). No implementation or deployment has been delivered.

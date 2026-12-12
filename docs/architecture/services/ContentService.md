# ANFS — ContentService

| Attribute | Value |
|---|---|
| Status | Storage control-plane responsibility established; internal operations and authorization/coordination contracts under review |
| Architecture topics | AR-01, AR-02, AR-03, AR-05, AR-07 |
| Initial release | v0.1 — Filesystem Foundation |
| Domain reference | [Conceptual Domain Model](../../functional/ANFS-conceptual-domain-model.md) |

## 1. Responsibility

**Product-owner direction:** ContentService is the control plane responsible for the identity, integrity, controlled storage access and physical lifecycle of immutable ContentObjects. Clients that handle payload bytes upload and download directly against S3. ContentService does not proxy those transfers or own the logical filesystem state.

A distinct service centralizes object placement and storage access rules and can isolate storage signing credentials from ordinary clients. [ContentActor](ContentActor.md) is part of ContentService, as is ContentEventAdapter. These are internal components, not independently deployed ANFS services. The actor runtime and its supporting infrastructure are dependencies of ContentService. Minimal application state and no dedicated content metadata database remain design goals, not a guarantee of statelessness: Dapr actor infrastructure, durable operation correlation, recovery and lifecycle coordination may require state. S3 remains authoritative for payload bytes; FileService remains authoritative for logical references.

ContentService uses Dapr Service Invocation for application integration where appropriate, and evaluates an input binding or raw Pub/Sub subscription for RGW event delivery through a compatible broker. Direct RGW HTTP notification remains a simple alternative. ContentEventAdapter stays inside ContentService regardless of transport. ContentActor requires a scoped transactional actor state store; PostgreSQL v2 is preferred if PostgreSQL is used, following Dapr's recommendation for new applications. The backend is not mandated and does not provide an authoritative duplicate content catalog. See [Dapr integration](../dapr-integration.md).

## 2. Ownership and boundaries

| Concept | Responsibility |
|---|---|
| ContentObject identity | Exact payload digest under DM-03; enforce identity and integrity rules |
| Physical placement | Determine permitted bucket/object-key mapping and storage scope |
| Immutable persistence | Govern writes and verify complete available payloads on S3 |
| Storage access | Issue scoped, time-limited access instructions; enforce content-operation policy |
| Physical lifecycle | Safe reclamation according to DM-07; automatic deletion may be deferred in v0.1 |
| Workspace, FileObject, manifest and revision | Owned by FileService; ContentService may request a conditional mutation, never modify authoritative file state directly |
| Content bytes | Stored on S3; transferred directly between S3 and the transferring client |

Content identity is not authorization. FileService authorizes the logical read, and a trusted BFF enforces the application flow using its own storage credentials; RGW enforces the BFF's infrastructure permissions rather than the end Principal's file policy. A global digest does not establish a global physical deduplication scope. For the initial single physical storage domain, the ContentObject identity is used verbatim as the S3 Object Key, with endpoint and bucket configured separately. No mapping database or key-resolution service is required. The exact hash algorithm, canonical identity encoding and future storage isolation policy remain open.

## 3. Direct transfer and storage governance

Ordinary trusted BFF reads use a scoped S3 service identity and the authorized FileObject's active descriptor, without invoking ContentService. Presigned S3 URLs remain a candidate for upload and other delegated transfer modes; they are not required for ordinary BFF reads. ContentService determines the storage destination and allowed operation, rather than accepting arbitrary bucket or key selections from an ordinary client. The client may supply a claimed digest; that claim must be verified before the content can be committed as complete.

For single-part upload, prefer SigV4 presigned PUT with exact digest key, signed If-None-Match: *, x-amz-sdk-checksum-algorithm: SHA256 and x-amz-checksum-sha256 (base64 of raw digest). SHA-256 is the validation candidate, not a final domain-wide algorithm decision. A preliminary HEAD is optional for deduplication, never the immutability mechanism. Sign both checksum headers and the conditional header. See the [implementation notes](../implementation/ceph-rgw-content-implementation.md) for the source-code findings, concrete signing contract and implementation pitfalls; see the [validation spike](../validation/ceph-rgw-validation.md) for acceptance tests. Multipart, expiry, revocation and collision handling remain open.

ContentService can use storage metadata, control operations and verification requests to govern S3 without becoming the ordinary payload data path. Exact verification placement and required mechanisms remain to be designed.

### 3.1 Candidate backend and storage-native metadata

Ceph RGW is the candidate S3 implementation. Its documented object operations, presigned access, metadata/tagging and bucket notifications motivate a storage-native control plane. The exact deployed version and configuration must pass the [Ceph RGW validation spike](../validation/ceph-rgw-validation.md), particularly signed create-only PUT and rejection of mismatched payload digests. Documentation is not evidence that the combined protocol works on the chosen backend.

Use S3 user metadata for stable content properties and consider mutable object tags for observed integrity/lifecycle hints (for example, pending, referenced, orphan-candidate). These are proposed conventions, not a frozen schema. User metadata must not be changed by rewriting immutable payloads as a routine state transition. The client must not control governance tags or claim verification through metadata. Object tags are non-authoritative projections, not a reference counter or authorization source. An orphan-candidate tag cannot authorize physical deletion, including by a bucket lifecycle rule. FileService retained-manifest reachability is authoritative (DM-07); stale/missing tags must be recoverable without changing logical file state.

Persistent asynchronous RGW ObjectCreated:Put notifications are the preferred trigger for an event adapter in ContentService to invoke ContentActor by exact object identity. Dapr activates the virtual actor on demand. Event arrival is independent of file association; no event alone proves a logical commit. Duplicate and missing events, existing-object reuse without a new event, and reconciliation must be handled. Tagging, additional inspection, classification and semantic ingestion are candidate asynchronous capabilities, not v0.1 scope commitments.

## 4. Authorization direction

FileService authorizes logical Workspace/FileObject operations. ContentService independently authorizes physical content creation and its own lifecycle operations, potentially with the same Cerbos PDP. The create-content policy receives trusted Principal and content identity; it need not know Workspace, path or FileObject revision. Permission to create bytes does not grant permission to access an existing logical resource.

MCPServer is a trusted BFF, computes the digest from the supplied bytes and consumes the scoped capability. Existing-content checks and reuse are internal to that trusted flow, not an end-Principal arbitrary digest lookup API. Principal propagation, physical creation policy and service credential scope remain open under AR-03.

## 5. Candidate operations

These are application intentions, not frozen RPCs, HTTP endpoints or MCP tools.

| Operation | Intent | Proposed scope |
|---|---|---|
| PrepareUpload | Independently authorize physical creation and return signed create-only PUT instructions or verified existing-content evidence | v0.1 preferred |
| VerifyContent | Establish verified availability when upload or existing-content evidence is insufficient | Conditional capability; not mandatory on qualified successful PUT |
| PrepareDownload | Issue scoped download instructions where delegated access is required | Optional/future; not required for ordinary BFF reads |
| StatContent | Obtain physical object properties under appropriate authorization | Review |
| ReclaimContent | Safely remove orphaned physical content | Later |

No ordinary UploadContent or DownloadContent proxy operation is proposed.

## 6. Upload-first interaction — preferred direction

The preferred ordinary write is upload-first: the trusted BFF computes the digest, obtains an independently authorized create-only upload capability from ContentService, uploads directly to S3, establishes verified availability, then requests FileService to authorize and conditionally commit the FileObject. No preliminary FileService approval or ContentService-to-FileService callback is required. Denied, conflicting or abandoned logical writes may leave orphaned content; automated deletion is deferred.

A successful PUT establishes primary verified availability only after the combined signed checksum and atomic create-only protocol is qualified on the selected RGW deployment. On existing-key rejection or ambiguous response, establish trusted verified availability before logical commit; existence, ETag and 412 alone are insufficient. If the combined protocol fails, require synchronous verification or a different immutable creation mechanism. Readiness evidence and retry/recovery contracts remain open.

Persistent asynchronous RGW ObjectCreated:Put notifications are the preferred trigger for an event adapter in ContentService to invoke ContentActor by exact object identity. Dapr activates the virtual actor on demand. Event arrival is independent of file association; no event alone proves a logical commit. Duplicate and missing events, existing-object reuse without a new event, and reconciliation must be handled. Tagging, additional inspection, classification and semantic ingestion are candidate asynchronous capabilities, not v0.1 scope commitments. See [MCPServer](MCPServer.md).

## 7. Per-content governance and physical lifecycle

ContentService hosts the ContentActor type, with Dapr virtual actors as the runtime direction, deterministically addressed by content identity and, where required, physical storage scope. The actor is a governance executor, not the owner of the file state or a payload proxy. Per-actor turn serialization is useful for short control operations, but does not itself protect transfers or independent FileService commits. No actor turn should span client upload/download. See [ContentActor](ContentActor.md) and its [C4 component view](../c4/ANFS-ContentService-components.md).

FileService owns authoritative retained manifest references; ContentService owns physical reclamation. An orphan is eligible for consideration only when no retained manifest references its content (DM-07). Reclamation must protect valid in-flight operations and concurrent reference creation. A stale zero-reference observation is insufficient. No automated collector, algorithm or retention period is selected for v0.1.

## 8. Next architectural work

The service boundary and non-proxy data path are established. ContentActor is the initial component-design direction; exact actor methods, state store, reminder use, presigning and integrity protocol, Cerbos integration, authorization context propagation, event handling, readiness evidence and safe reclamation are not finalized. No implementation or tests have been delivered.

[Architecture Overview](../README.md) · [FileService](FileService.md) · [v0.1 Container View](../c4/ANFS-v0.1-containers.md)

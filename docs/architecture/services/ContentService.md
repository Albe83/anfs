# ANFS — ContentService

| Attribute | Value |
|---|---|
| Status | Storage control-plane responsibility established; internal operations and authorization/coordination contracts under review |
| Architecture topics | AR-01, AR-02, AR-03, AR-05, AR-07 |
| Initial release | v0.1 — Filesystem Foundation |
| Domain reference | [Conceptual Domain Model](../../functional/ANFS-conceptual-domain-model.md) |

## 1. Responsibility

**Product-owner direction:** ContentService is the control plane responsible for the identity, integrity, controlled storage access and physical lifecycle of immutable ContentObjects. Clients that handle payload bytes upload and download directly against S3. ContentService does not proxy those transfers or own the logical filesystem state.

A distinct service centralizes object placement and storage access rules and can isolate storage signing credentials from ordinary clients. The proposed [ContentActor](ContentActor.md) is an internal per-content governance component. Minimal application state and no dedicated content metadata database remain design goals, not a guarantee of statelessness: Dapr actor infrastructure, durable operation correlation, recovery and lifecycle coordination may require state. S3 remains authoritative for payload bytes; FileService remains authoritative for logical references.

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

For initial single-part uploads, a candidate design uses a signed object key, checksum and conditional create-only write (such as SHA-256 checksum and If-None-Match: * where the selected S3 implementation supports them). These mechanisms and the exact headers/signing policy require validation against the chosen backend. The multipart integrity and finalization protocol, collision handling, access expiry and revocation semantics are open. A presigned URL is a scoped storage capability, not a persistent domain Grant. It does not imply immediate revocability.

ContentService can use storage metadata, control operations and verification requests to govern S3 without becoming the ordinary payload data path. Exact verification placement and required mechanisms remain to be designed.

### 3.1 Candidate backend and storage-native metadata

Ceph RGW is the candidate S3 implementation. Its documented object operations, presigned access, metadata/tagging and bucket notifications motivate a storage-native control plane. The exact deployed version and configuration must pass the [Ceph RGW validation spike](../validation/ceph-rgw-validation.md), particularly signed create-only PUT and rejection of mismatched payload digests. Documentation is not evidence that the combined protocol works on the chosen backend.

Use S3 user metadata for stable content properties and consider mutable object tags for observed integrity/lifecycle hints (for example, pending, referenced, orphan-candidate). These are proposed conventions, not a frozen schema. User metadata must not be changed by rewriting immutable payloads as a routine state transition. The client must not control governance tags or claim verification through metadata. Object tags are non-authoritative projections, not a reference counter or authorization source. An orphan-candidate tag cannot authorize physical deletion, including by a bucket lifecycle rule. FileService retained-manifest reachability is authoritative (DM-07); stale/missing tags must be recoverable without changing logical file state.

Bucket notifications may trigger verification/reconciliation; explicit client completion remains a candidate. An object-created event alone does not establish an authorized file mutation. Correlation with durable original intent, duplicate/late delivery, reuse of already existing payloads and missed notifications require a reviewed contract. See the ContentActor proposal.

## 4. Authorization direction

FileService authorizes logical Workspace/FileObject operations and owns their state. ContentService is expected to perform delegated authorization for its own content-access and lifecycle operations, potentially using the same Cerbos PDP. The detailed Principal–Action–Resource projection, trusted proof or context of logical authorization, service identity and delegation rules are open under AR-03.

A content-access request must be bound to the corresponding authorized logical operation and the specific content identity/transfer. For downloads, an arbitrary digest together with membership of some Workspace is insufficient: access must be tied to the relevant authorized FileObject/content observation. For uploads, the authorized create or replacement intent and prospective target must be established. ContentService must not disclose object existence through unauthorized digest queries. System reclamation operations need separately authorized internal scope.

Development providers may be simulated behind their real contracts. The authorization fake must support denial and must not accept arbitrary client assertions as trusted identity or proof of authorization.

## 5. Candidate operations

These are application intentions, not frozen RPCs, HTTP endpoints or MCP tools.

| Operation | Intent | Proposed scope |
|---|---|---|
| PrepareUpload | Resolve controlled object placement and issue authorized direct upload instructions | v0.1 |
| VerifyContent | Establish complete verified immutable content availability | v0.1 |
| PrepareDownload | Issue scoped download instructions where delegated access is required | Optional/future; not required for ordinary BFF reads |
| StatContent | Obtain physical object properties under appropriate authorization | Review |
| ReclaimContent | Safely remove orphaned physical content | Later |

No ordinary UploadContent or DownloadContent proxy operation is proposed.

## 6. Candidate interaction with FileService

The verified availability of a ContentObject and commitment of a FileObject are distinct outcomes. The product owner proposed exploring ContentService as the initiator of the FileService mutation after content becomes available on S3. BFFs own orchestration of their client-facing application operations and invoke ContentService and FileService directly where needed. A ContentService-owned association step may be one capability in that orchestration, not a competing general-purpose gateway. The following illustrates the internal association hypothesis; it does not select the commit initiator or transfer-completion mechanism.

1. Establish authorized logical create/replacement intent and the target observation/preconditions where applicable.
2. ContentService prepares a scoped storage transfer; the client uploads directly to S3.
3. ContentService establishes that the complete immutable content is available and verified.
4. Candidate: ContentService requests the corresponding conditional FileService mutation using trusted original intent, Principal/delegation context and verified content reference.
5. FileService authorizes and validates the mutation and commits its own manifest/active selection or rejects the request. A successful content upload alone is not successful logical file mutation.

A failed conditional commit leaves the prior FileObject unchanged; the uploaded content may be orphaned, subject to all retained references and in-flight protection. Duplicate completion, lost responses and concurrent updates must respect the eventual identified-operation/recovery contract. The exact initiator, callback or event mechanism, preconditions, trust, durable coordination and protection between content verification and commit remain AR-02/AR-05/AR-07 decisions. Do not automatically create a FileObject merely because an object appears in S3.

## 7. Per-content governance and physical lifecycle

ContentService may host Dapr virtual ContentActors, deterministically addressed by content identity and, where required, physical storage scope. The actor is a governance executor, not the owner of the file state or a payload proxy. Per-actor turn serialization is useful for short control operations, but does not itself protect transfers or independent FileService commits. No actor turn should span client upload/download. See [ContentActor](ContentActor.md) and its [C4 component view](../c4/ANFS-ContentService-components.md).

FileService owns authoritative retained manifest references; ContentService owns physical reclamation. An orphan is eligible for consideration only when no retained manifest references its content (DM-07). Reclamation must protect valid in-flight operations and concurrent reference creation. A stale zero-reference observation is insufficient. No automated collector, algorithm or retention period is selected for v0.1.

## 8. Next architectural work

The service boundary and non-proxy data path are established. ContentActor is the initial component-design direction; exact actor methods, state store, reminder use, presigning and integrity protocol, Cerbos integration, authorization context propagation, completion handling, commit initiation and safe reclamation are not finalized. No implementation or tests have been delivered.

[Architecture Overview](../README.md) · [FileService](FileService.md) · [v0.1 Container View](../c4/ANFS-v0.1-containers.md)

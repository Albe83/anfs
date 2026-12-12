# ANFS — ContentService / ContentActor

| Attribute | Value |
|---|---|
| Status | Per-content governance component direction; detailed design proposed |
| Host | [ContentService](ContentService.md) |
| Runtime candidate | Dapr virtual actors |
| Architecture topics | AR-02, AR-03, AR-05, AR-07 |
| Initial release | Candidate for v0.1 foundation |

## 1. Purpose

ContentActor represents governance of an individual immutable ContentObject. ContentService owns and hosts the actor type as an internal component; ContentActor has no separate ANFS application deployment, service endpoint or independent service identity of its own and does not participate in the ordinary payload data path. The actor coordinates short control-plane operations against S3 and the appropriate service contracts.

This direction uses the virtual actor model: activate on demand and allow inactive instances to deactivate. It does not imply a resident process or persisted application record for every S3 object.

## 2. Identity and concurrency

Derive the actor identity deterministically from the ContentObject identity and, if physical storage is partitioned, the physical storage scope. For illustration only: actor type ContentActor, actor ID sha256:<digest> in a single storage domain. The hash algorithm, encoding, scope and collision handling remain open. One physical object must not acquire multiple independent governance identities through alternate key encodings or aliases.

Actor turn-based serialization is useful for competing control operations on the same content. It is not a distributed transaction, does not serialize independent FileService mutations and does not make an S3 upload atomic with a file commit. Do not retain an actor turn across external client uploads, downloads, or unbounded waits. A completion callback, event or later request starts a new turn. Avoid synchronous callback cycles across actor/service boundaries; invocation and failure semantics remain open.

## 3. Proposed responsibilities

| Responsibility | Foundation candidate | Later / open |
|---|---|---|
| Enforce content identity as S3 key | Yes | Future physical storage scope |
| Govern content creation; prepare upload if useful | Presigning need not activate actor; ordinary read bypasses actor | Delegation, multipart and transfer expiry |
| Verify complete content and integrity | Yes | Backend conformance and full multipart digest |
| Maintain storage-native metadata/tag projections | Candidate | Schema and reconciliation |
| Activate from RGW object-created event and execute independent lifecycle work | Preferred direction | Tagging, additional inspection, classification, semantic ingestion and reconciliation |
| Inspect authoritative retained references | Candidate read-only classification | Internal liveness contract and scope |
| Coordinate physical reclamation | No automated deletion required | Safe GC, reminders and reconciliation |

ContentService is responsible for delegated authorization for its operations; the exact division between its API boundary and ContentActor, including revalidation when resuming an operation, is not decided. Actors must receive trusted context, not infer authority from a digest or actor ID. FileService remains the authority and enforcement point for logical file operations.

## 4. State ownership

| Information | Authoritative source |
|---|---|
| Exact immutable payload bytes | S3 |
| Verified physical properties | Storage evidence under ContentService verification contract |
| Retained manifest references | FileService |
| Observed operational lifecycle hints | S3 tags (derived, non-authoritative for liveness) |
| Durable authorized write intent and recovery state | Ownership and persistence to be decided |
| Scheduled governance | Candidate Dapr actor reminders |

Prefer minimal actor application state. Configure a service-scoped transactional actor state store (`actorStateStore: true`); PostgreSQL v2 is preferred if PostgreSQL is used, following Dapr's recommendation for new applications; the backend is not mandated and remains independent of FileService logical state. Dapr's actor runtime permits only one actor state store per application; this does not require a separate physical PostgreSQL cluster. Exact operational state and runtime configuration remain open. The Dapr actor runtime requires its supporting state infrastructure; this is distinct from a new authoritative content catalog. Durable correlation or recovery may need application state even if most object properties reside on S3. Neither an in-memory actor nor an S3 object tag is sufficient evidence of a committed file operation. An existing object can be reused by multiple independent write intents, so one pending tag or one object-created event cannot represent all operations.

## 5. Lifecycle coordination

The preferred ordinary write is upload-first: the trusted BFF computes the digest, obtains an independently authorized create-only upload capability from ContentService, uploads directly to S3, establishes verified availability, then requests FileService to authorize and conditionally commit the FileObject. No preliminary FileService approval or ContentService-to-FileService callback is required. Denied, conflicting or abandoned logical writes may leave orphaned content; automated deletion is deferred.

Persistent asynchronous RGW ObjectCreated:Put notifications are the preferred trigger for an event adapter in ContentService to invoke ContentActor by exact object identity. Dapr activates the virtual actor on demand. Event arrival is independent of file association; no event alone proves a logical commit. Duplicate and missing events, existing-object reuse without a new event, and reconciliation must be handled. Tagging, additional inspection, classification and semantic ingestion are candidate asynchronous capabilities, not v0.1 scope commitments.

A successful PUT establishes primary verified availability only after the combined signed checksum and atomic create-only protocol is qualified on the selected RGW deployment. On existing-key rejection or ambiguous response, establish trusted verified availability before logical commit; existence, ETag and 412 alone are insufficient. If the combined protocol fails, require synchronous verification or a different immutable creation mechanism. Readiness evidence and retry/recovery contracts remain open.

Tags such as pending, referenced, or orphan-candidate describe observed state; they are not mutually exclusive facts about concurrent operations. An object may be live while another write is pending, or logically orphaned while a valid operation protects it. Treat the observed reference state, integrity, and in-flight protection as separate concerns. Do not persist a deleted tag on a nonexistent object.

Actor reminders are a candidate for targeted lifecycle checks and deferred reconciliation. They may reduce reliance on a global sweep, but they do not prove complete coverage: objects created without a successful reminder registration, failed notifications, retries and recovery must be discoverable through a reconciliation strategy. No reminder schedule, global scan, lifecycle expiry rule or automated deletion mechanism is selected for v0.1.

Safe physical deletion requires the DM-07 predicate over all relevant retained manifests and coordination against in-flight operations and concurrent new references. All reference-creating paths (including reuse, copy and future restore) must participate in whatever protection contract is chosen. A zero-reference observation or per-actor serialization alone is insufficient. Keep payloads when that contract is not established.

## 6. Open design questions

- Actor identity encoding and physical storage scope.
- Minimal durable operation/correlation state, activation/recovery and state store.
- Content access policy, trusted delegation and authorization placement.
- Exact S3 upload integrity and conditional-write contract, and completion trigger.
- Event delivery, acknowledgment, idempotency, reconciliation and logical reference observation; the BFF owns the ordinary logical commit.
- Reference-creation/reclamation coordination and coverage of reminders/reconciliation.
- Cross-service reference and reclamation coordination; WorkspaceActor and FileActor are internal to FileService, not ContentService dependencies on the ordinary path. No separate CoordinationService is selected.

See the [implementation notes](../implementation/ceph-rgw-content-implementation.md#5-event-adapter-and-actor-activation), the [C4 component view](../c4/ANFS-ContentService-components.md), [Ceph RGW validation spike](../validation/ceph-rgw-validation.md), and [domain model](../../functional/ANFS-conceptual-domain-model.md#71-content-lifecycle-and-reclamation--dm-07).

Runtime references: [Dapr Actors overview](https://docs.dapr.io/developing-applications/building-blocks/actors/actors-overview/), [Dapr actor timers and reminders](https://docs.dapr.io/developing-applications/building-blocks/actors/actors-timers-reminders/). Runtime version and configuration require qualification; no implementation or runtime test has been performed.

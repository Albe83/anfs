# ANFS — ContentActor

| Attribute | Value |
|---|---|
| Status | Per-content governance component direction; detailed design proposed |
| Host | [ContentService](ContentService.md) |
| Runtime candidate | Dapr virtual actors |
| Architecture topics | AR-02, AR-03, AR-05, AR-07 |
| Initial release | Candidate for v0.1 foundation |

## 1. Purpose

ContentActor represents governance of an individual immutable ContentObject. ContentService hosts the actor type; it is not a separate microservice and does not participate in the ordinary payload data path. The actor coordinates short control-plane operations against S3 and the appropriate service contracts.

This direction uses the virtual actor model: activate on demand and allow inactive instances to deactivate. It does not imply a resident process or persisted application record for every S3 object.

## 2. Identity and concurrency

Derive the actor identity deterministically from the ContentObject identity and, if physical storage is partitioned, the physical storage scope. For illustration only: actor type ContentActor, actor ID sha256:<digest> in a single storage domain. The hash algorithm, encoding, scope and collision handling remain open. One physical object must not acquire multiple independent governance identities through alternate key encodings or aliases.

Actor turn-based serialization is useful for competing control operations on the same content. It is not a distributed transaction, does not serialize independent FileService mutations and does not make an S3 upload atomic with a file commit. Do not retain an actor turn across external client uploads, downloads, or unbounded waits. A completion callback, event or later request starts a new turn. Avoid synchronous callback cycles across actor/service boundaries; invocation and failure semantics remain open.

## 3. Proposed responsibilities

| Responsibility | Foundation candidate | Later / open |
|---|---|---|
| Enforce content identity as S3 key | Yes | Future physical storage scope |
| Prepare authorized direct upload; delegated download if needed | Candidate for upload; ordinary BFF reads bypass actor | Delegation, multipart and transfer expiry |
| Verify complete content and integrity | Yes | Backend conformance and full multipart digest |
| Maintain storage-native metadata/tag projections | Candidate | Schema and reconciliation |
| Initiate conditional FileService association after verification | Candidate | Original intent, authority, recovery and commit protocol |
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

Prefer minimal actor application state. The Dapr actor runtime requires its supporting state infrastructure; this is distinct from a new authoritative content catalog. Durable correlation or recovery may need application state even if most object properties reside on S3. Neither an in-memory actor nor an S3 object tag is sufficient evidence of a committed file operation. An existing object can be reused by multiple independent write intents, so one pending tag or one object-created event cannot represent all operations.

## 5. Lifecycle coordination

A BFF orchestrates the client-facing operation by calling the relevant services and propagating trusted Principal context. An initial internal control flow may prepare a transfer, release the actor turn, verify completion in a later invocation, and request a conditional FileService mutation. The precise association initiator remains open; the BFF must not bypass ContentActor governance or FileService commit authority. Successful payload storage is not successful file mutation. A rejected or unknown commit must not mark the original logical operation as completed.

Tags such as pending, referenced, or orphan-candidate describe observed state; they are not mutually exclusive facts about concurrent operations. An object may be live while another write is pending, or logically orphaned while a valid operation protects it. Treat the observed reference state, integrity, and in-flight protection as separate concerns. Do not persist a deleted tag on a nonexistent object.

Actor reminders are a candidate for targeted lifecycle checks and deferred reconciliation. They may reduce reliance on a global sweep, but they do not prove complete coverage: objects created without a successful reminder registration, failed notifications, retries and recovery must be discoverable through a reconciliation strategy. No reminder schedule, global scan, lifecycle expiry rule or automated deletion mechanism is selected for v0.1.

Safe physical deletion requires the DM-07 predicate over all relevant retained manifests and coordination against in-flight operations and concurrent new references. All reference-creating paths (including reuse, copy and future restore) must participate in whatever protection contract is chosen. A zero-reference observation or per-actor serialization alone is insufficient. Keep payloads when that contract is not established.

## 6. Open design questions

- Actor identity encoding and physical storage scope.
- Minimal durable operation/correlation state, activation/recovery and state store.
- Content access policy, trusted delegation and authorization placement.
- Exact S3 upload integrity and conditional-write contract, and completion trigger.
- FileService association protocol, retry and cross-service deadlock avoidance.
- Reference-creation/reclamation coordination and coverage of reminders/reconciliation.
- Whether a separate CoordinationService or FileActor adds value; neither is selected here.

See the [C4 component view](../c4/ANFS-ContentService-components.md), [Ceph RGW validation spike](../validation/ceph-rgw-validation.md), and [domain model](../../functional/ANFS-conceptual-domain-model.md#71-content-lifecycle-and-reclamation--dm-07).

Runtime references: [Dapr Actors overview](https://docs.dapr.io/developing-applications/building-blocks/actors/actors-overview/), [Dapr actor timers and reminders](https://docs.dapr.io/developing-applications/building-blocks/actors/actors-timers-reminders/). Runtime version and configuration require qualification; no implementation or runtime test has been performed.

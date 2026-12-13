# ANFS — FileService / FileActor

**Status:** established governance direction; event and mutation protocols open.

## 1. Responsibility

FileActor is an internal FileService component, using the Dapr virtual actor model. Its logical identity is the FileObject identity: (WorkspaceIdentity, CanonicalFullPath). FileService derives this identity after canonicalization; FileActor receives the canonical identity rather than applying a separate path policy. The exact technical encoding is open. It provides the governance point for individual FileObject mutations and future lifecycle/event handling, not merely a concurrency lock.

It administers current file state, revision and embedded content manifest selection according to the agreed domain invariants. It does not own payload bytes or provide independent logical authorization.

## 2. Scope

Create and delete participate in WorkspaceActor structural governance. ReplaceContent / UpdateFile at an unchanged path and later metadata changes use FileActor without WorkspaceActor. Later move/copy coordinate the affected identities and observations with WorkspaceActor. Ordinary point reads and list/query operations access committed state without invoking FileActor. Lifecycle events may target the actor by canonical identity; event types, publication and processing guarantees are open.

FileActor does not grant itself permission to change collection membership; structural requests must respect WorkspaceActor governance.

## 3. Identity, state and concurrency

Persist one authoritative FileObject document through FileService's FileStatePort into file-state. Do not duplicate its fields in actor state. Actor state is runtime/operational state only when required. Share the configured FileService actor state store with WorkspaceActor; choose a supported transactional and consistent backend following Dapr recommendations (PostgreSQL v2 preferred if PostgreSQL is used).

Because identity depends on path, relocation changes actor identity. Deleting and recreating a path reuses its logical identity but not its resource revision. Delayed events, stale commands and retries must not accidentally mutate a replacement FileObject. Actor serialization does not replace conditional persistence, atomic multi-resource operations or stale-observation checks. Coordinate races between structural and individual mutations using the reviewed commit protocol. No actor-to-actor callback cycle or specific transaction mechanism is selected.

Receive trusted Principal and operation context as appropriate; FileService remains the policy enforcement point. Event-triggered system operations need explicitly defined authority. No exact event schemas, retention behavior or background work are committed to v0.1.

[FileService](FileService.md) · [WorkspaceActor](WorkspaceActor.md) · [C4 Level 3](../c4/ANFS-FileService-components.md)

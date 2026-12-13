# ANFS — FileService / WorkspaceActor

**Status:** established governance direction; method signatures, coordination and storage mechanics open.

## 1. Responsibility

WorkspaceActor is an internal FileService component, using the Dapr virtual actor model. One logical actor identity corresponds to one Workspace. Use the canonical lowercase semantic Workspace ID verbatim as the Dapr Actor ID, after input validation and canonicalization, with no independent generated identifier or resolution table. Never activate separate actors for differently cased representations of the same Workspace. Actor activation does not provision a Workspace: the authoritative definition must exist in workspace-state. See [Workspace persistence model](../persistence/Workspace.md). Workspace is the collection of FileObjects and governs the consistency of that collection. WorkspaceActor governs operations that add, remove or relocate FileObjects, ensuring that the requested structural change is admissible against committed Workspace state. No separate Namespace domain concept exists.

It acts as the internal domain admission controller for structural changes, not a separate admission service, Kubernetes admission webhook, authorization provider or second persistent membership representation. FileService canonicalizes and authorizes the target before structural admission; WorkspaceActor evaluates admissibility against authoritative committed collection state.

## 2. Scope

- CreateFile: admit or reject the canonical target against collection invariants and coordinate creation through FileActor governance. A collision is not permission to overwrite or select a new name.
- DeleteFile: coordinate removal and enforce applicable collection rules.
- MoveFile (later): coordinate source and destination path changes within the supported Workspace.
- CopyFile (later): coordinate addition of a new destination FileObject.
- Ordinary reads, listings, queries, content replacement and metadata changes at unchanged paths do not invoke WorkspaceActor.

Check the same path and incompatible ancestor/descendant relationships using authoritative FileService state. Virtual directories are projections of committed paths, not entities. No implicit directory creation or persistent empty directory is introduced. Workspace administration and future recursive or cross-Workspace operations remain open.

## 3. Coordination

WorkspaceActor is responsible for a valid structural outcome, not only a yes/no precheck. Another structural mutation must not invalidate an accepted check before commit. Candidate approach: a short actor turn encompassing validation and structural coordination until the committed outcome, invoking FileActor when appropriate. Exact invocation order, atomicity, handling of concurrent point mutations, retries and recovery remain under review. Do not hold an actor turn across payload transfer or unbounded external work. A separate coordination service is not assumed.

FileService enforces logical authorization and trusted request context. No actor method bypasses these responsibilities.

## 4. State

Use workspace-state for the authoritative Workspace definition and file-state through FileService's state and read-only query ports for FileObject collection observations. Do not persist a duplicate list of FileObjects in the actor. Minimal durable coordination state may be introduced if justified by the selected recovery protocol. Both internal FileService actor types share the configured app-scoped Dapr actor state store; PostgreSQL v2 is preferred if PostgreSQL is used; the backend follows Dapr recommendations and is not mandatory. No actor-specific database or separate deployment is required.

[FileService](FileService.md) · [FileActor](FileActor.md) · [C4 Level 3](../c4/ANFS-FileService-components.md)

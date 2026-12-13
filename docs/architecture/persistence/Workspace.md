# ANFS — Workspace Persistence Model

**Status:** product-owner direction established for semantic identity and minimal document; initial validation convention proposed for implementation. No runtime tests.

## 1. Identity

A Workspace has a unique, immutable semantic string identity, for example infrastructure, shared-knowledge or sre. This is the identity itself, not a display name or an alias of a UUID. Do not introduce a second identifier or a separate name/display_name/description field in the initial document. The same identity is used by clients, Principal membership attributes, FileObject membership, the workspace-state application key and WorkspaceActor ID.

Initial validation convention (ANFS policy proposal, not a Dapr or Kubernetes requirement): 1–63 ASCII characters, lowercase letters, digits and internal hyphens, beginning and ending with a letter or digit. Candidate full-match pattern:

```text
[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?
```

Validate rather than silently normalize an invalid identity. Use exact equality. No uniqueness check against unrelated Kubernetes resources or Dapr App IDs is needed. The grammar/length convention remains subject to review; semantic immutable identity is the established decision.

## 2. Authoritative document

Store: workspace-state (Dapr state.postgresql v1, FileService-owned database).

Application key: infrastructure

JSON value:

```json
{
  "id": "infrastructure",
  "metadata": {},
  "tags": []
}
```

| Field | Type | Required | Semantics |
|---|---|---|---|
| id | string | Yes | Exact semantic Workspace identity; equals the application state key |
| metadata | Map<string, string> | Yes | String-keyed metadata with string values only; empty object allowed |
| tags | Array<string> | Yes | Collection of string tags; empty array allowed |

The machine-readable [Workspace JSON Schema](Workspace.schema.json) uses JSON Schema Draft 2020-12. The document requires id, metadata and tags, with no additional top-level properties. Metadata accepts arbitrary string keys but only string values; numbers, booleans, null, arrays and nested objects are not allowed as values. Tags are strings; ordering, uniqueness and tag normalization are not constrained at this stage. Neither metadata nor tags grants authorization. The schema includes the existing proposed identifier validation convention; it does not enforce cross-document uniqueness, identity immutability or equality with the state key. FileService enforces those invariants separately.

The identity stored in the document must agree with the application key. This is one logical identity, not a second identifier. No FileObject list, counters, quotas, ACLs, actor state or Workspace revision field is introduced. Future Workspace document mutations may require a revision/conditional update contract. Dapr storage ETags remain independent of domain fields.

## 3. Identity reuse across components

| Context | Example |
|---|---|
| Workspace ID | infrastructure |
| workspace-state application key | infrastructure |
| WorkspaceActor ID | infrastructure |
| Principal authorized Workspace value | infrastructure |
| FileObject workspace field | infrastructure |
| Illustrative FileObject logical identity | infrastructure:/knowledge/ise.md |

The last row is an illustration of the logical pair, not the selected FileObject state key or actor ID encoding. FileObject persistence and path grammar remain separate work.

## 4. Dapr compatibility findings

- [Actor overview](https://docs.dapr.io/developing-applications/building-blocks/actors/actors-overview/): Actor IDs are strings, and actors activate on demand. A simple semantic Workspace identity needs no mapping or escaping. Activation alone is not proof of an existing Workspace.
- [State API key scheme](https://docs.dapr.io/reference/api/state_api/): general state keys use App ID, double-pipe separator and application key by default. Actor state uses App ID, Actor type, Actor ID and actor state key. The semantic ID excludes these separators. [State prefix configuration](https://docs.dapr.io/developing-applications/building-blocks/state-management/howto-share-state/) documents the default appid strategy and alternatives. Do not embed the runtime prefix into domain identities.
- [Actor reminders](https://v1-20.docs.dapr.io/developing-applications/building-blocks/actors/actors-timers-reminders/): some characters unsafe in HTTP path segments (including slash) are rejected in actor IDs for reminder operations; dot and dot-dot and excessively long identifiers are also rejected. The proposed Workspace slug avoids those characters. Do not reuse the raw FileObject full path as FileActor ID without qualification; choose a safe deterministic encoding when that design is reviewed.

No runtime version is pinned by these references. Exact SDK behavior, prefixing and identifier boundary cases require verification on the selected deployment.

## 5. Membership and lifecycle

A FileObject carries its Workspace identity in its own document. The Workspace's collection is derived from committed FileObjects. No duplicate membership list is persisted. Ordinary file mutations do not update the Workspace document.

For v0.1, provision Workspace documents from static configuration owned by FileService. Check the authoritative definition before authorizing/committing operations that require an existing Workspace. ListWorkspaces exposes only authorized definitions; an internal point read can resolve a definition directly. No new public MCP tool is introduced. Do not create a Workspace implicitly when an actor activates or when a file is created. Provisioning conflict behavior, administrative changes, deletion, rename and identity reuse remain open/deferred. No destructive reconciliation of existing documents is implied by static provisioning.

## 6. Qualification backlog

Verify the same semantic value round-trips through the State API, WorkspaceActor invocation and reminder APIs, Principal membership and FileObject membership; verify case-sensitive exact equality, invalid names, matching key/value ID and duplicate provisioning behavior. Validate documents against Workspace.schema.json, including empty metadata/tags and rejection of non-string metadata values or tags. Record actual physical key prefixes and test invalid/absent Workspace rejection. No runtime verification has been executed.

[FileService](../services/FileService.md) · [WorkspaceActor](../services/WorkspaceActor.md) · [Dapr integration](../dapr-integration.md) · [Domain model](../../functional/ANFS-conceptual-domain-model.md)

# ANFS — FileService Governance Implementation Notes

**Status:** design constraints and qualification backlog; no runtime validation.

## 1. Identity and persistence

- WorkspaceActor ID and the workspace-state application key are the canonical lowercase semantic Workspace identity verbatim. Validate and canonicalize input before authorization, FileObject key derivation or actor routing. Test case variants against a single state key and a single actor identity, with duplicate provisioning unable to replace an existing Workspace. See [Workspace persistence model](../persistence/Workspace.md). Dapr's default physical state key includes the App ID and reserved separator ||; keep that separate from the domain identity.
- FileActor ID derives from the complete Workspace/path identity. [Dapr actor reminders documentation](https://docs.dapr.io/developing-applications/building-blocks/actors/actors-timers-reminders/) explicitly rejects actor IDs containing HTTP-path-unsafe characters such as slash, backslash, hash or question mark for reminders. Do not assume the raw full path can be used as an Actor ID, or that URL escaping fixes the runtime restriction. Choose a deterministic collision-safe, length-bounded encoding and qualify invocation/reminders on the selected runtime when defining FileObject persistence. No FileActor encoding is selected here.
- workspace-state and file-state are independent authoritative components in the FileService-owned database. A Dapr state transaction spans only one component. No current ordinary structural mutation requires a Workspace document update; future Workspace deletion, quotas and aggregates require separate review. Actor state cannot participate in file-state transactions.
- Dapr actor state and authoritative FileObject documents are distinct logical responsibilities. Use one configured actor state store per application for both FileService actor types. Do not copy FileObjects or membership lists into actor state.
- Read-only queries must observe committed authoritative state. Qualify transaction visibility and the query adapter against the PostgreSQL v1 component layout. No independent mutable membership index is selected.

## 2. Coordination constraints

The established structural admission responsibility belongs to WorkspaceActor, after FileService canonicalization and authorization. Create-only admission rejects an occupied canonical path or incompatible ancestor/descendant, without selecting another destination. The candidate execution path is WorkspaceActor coordination with FileActor mutation. Canonicalization rules and identity encoding are not finalized. Do not persist a display_path; optionally echo original input in the response without treating it as a separate reference. An isolated path check followed by a released actor turn is insufficient. Every structural entry point (including future events/retries) must honor the same coordination contract. A per-file actor serializes only calls to its own identity, not different paths or independent persistence writes.

A point update may race with delete or move. Validate expected revisions and resource incarnation; do not let an old actor message update a newly created file at the same path. A move spans two logical identities and requires a reviewed atomicity and concurrency protocol. Avoid synchronous callback cycles, re-entry and holding turns across content transfer. If a candidate turn-based scheme cannot ensure correctness under timeout, actor failover or uncertain commit, refine the persistence/coordination protocol before exposure. No specific locking scheme, actor reentrancy configuration, transaction API or event/outbox contract is selected.

## 3. Qualification cases

| Case | Expected outcome |
|---|---|
| Concurrent create at same path | At most one successful create; no overwrite |
| Concurrent create at ancestor and descendant | No incompatible committed paths |
| Concurrent creates in different Workspaces | Independent coordination |
| Replace contents of different files in same Workspace | No WorkspaceActor invocation required |
| Replace vs delete/recreate | Stale request cannot update new incarnation |
| Replace vs move (later) | Valid conditional outcome; no lost update |
| Structural validation followed by timeout/failover | No incompatible committed state; resolve outcome under reviewed contract |
| Duplicate/delayed lifecycle event | No unintended mutation; exact handling open |
| Read/list while mutation is in progress | Committed coherent observations, with documented pagination guarantees |

No tests executed. See [Dapr implementation notes](dapr-integration-implementation.md), [FileService](../services/FileService.md) and [shared functional contract](../../functional/mcp/shared-contract.md).

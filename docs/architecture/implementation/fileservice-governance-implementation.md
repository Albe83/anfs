# ANFS — FileService Governance Implementation Notes

**Status:** design constraints and qualification backlog; no runtime validation.

## 1. Identity and persistence

- WorkspaceActor ID derives from Workspace identity; FileActor ID derives from the complete Workspace/path identity. Choose a collision-free canonical encoding before implementation.
- workspace-state and file-state are independent authoritative components in the FileService-owned database. A Dapr state transaction spans only one component. No current ordinary structural mutation requires a Workspace document update; future Workspace deletion, quotas and aggregates require separate review. Actor state cannot participate in file-state transactions.
- Dapr actor state and authoritative FileObject documents are distinct logical responsibilities. Use one configured actor state store per application for both FileService actor types. Do not copy FileObjects or membership lists into actor state.
- Read-only queries must observe committed authoritative state. Qualify transaction visibility and the query adapter against the PostgreSQL v1 component layout. No independent mutable membership index is selected.

## 2. Coordination constraints

The candidate structural path is WorkspaceActor coordination with FileActor mutation. An isolated path check followed by a released actor turn is insufficient. Every structural entry point (including future events/retries) must honor the same coordination contract. A per-file actor serializes only calls to its own identity, not different paths or independent persistence writes.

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

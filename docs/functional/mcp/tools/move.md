# ANFS — MCP Tool: `move`

| Attribute | Value |
|---|---|
| Tool name | `move` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Move or rename a resource within a workspace without changing its content. A destination is never replaced unless explicitly requested.

**Identity semantics (DM-01):** rename and move are the same logical operation. The source and destination identify distinct FileObjects when their canonical paths differ. Successful relocation replaces the source logical identity with the destination identity while preserving content associations; no content copy or separate delete/create tool calls are implied. Path references do not inherently follow relocation. See the [conceptual domain model](../../ANFS-conceptual-domain-model.md#31-fileobject-identity--dm-01).

**Priority:** P0. **Use case:** UC09. **Stories:** [E02](../../user-stories/E-resource-management/E02-move-or-rename.md), [F01](../../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F02](../../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Source and destination workspace. |
| source | string | R | Existing source path. |
| destination | string | R | Destination path. |
| overwrite | boolean | O | Default false. |
| expected_revision | string | R | Observed source revision. |
| expected_destination_revision | string | C | Required when replacing an existing destination. |
| operation_id | string | R | Mutation identity. |

Example: `{"workspace":"sre","source":"/drafts/report.md","destination":"/reports/report.md","expected_revision":"r_9","operation_id":"op_agent_006"}`.

**Returns:** previous and new paths, affected resource outcomes, and new observation tokens.

**Acceptance:** after a successful file move the destination exposes identical content and the source no longer identifies that resource. Conflict does not silently delete either resource. Destination parent prefixes need not already exist. Reject incompatible file/descendant collisions. Under DM-02 a directory source represents a virtual subtree; moving it, if supported, relocates descendant FileObjects rather than a directory entity. Moving a directory into its descendant is invalid. If directory relocation is supported, every affected descendant's full-path identity changes consistently with its new path. Directory move atomicity, subtree concurrency, and behavior when source and destination resolve to the same canonical path remain open (MCP-D06); unsupported directory semantics must be rejected explicitly. `expected_revision` describes an observed FileObject for file moves; virtual directory prefixes do not have persisted FileObject revisions. Do not expose subtree relocation until its observation/precondition contract is defined. A same-Workspace file move preserves the retained manifest map and active content selection; destination overwrite remains explicitly constrained. No separate rename tool is needed.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal | Role |
|---|---|---|
| UC09 | Organize the namespace | Direct |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

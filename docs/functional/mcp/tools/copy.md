# ANFS — MCP Tool: `copy`

| Attribute | Value |
|---|---|
| Tool name | `copy` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Create an independent copy of a resource. Changes to the copy do not alter the original.

**Priority:** P1, proposed for initial release. **Use cases:** UC09, UC12. **Stories:** [E03](../../user-stories/E-resource-management/E03-copy-for-experimentation.md), [G01](../../user-stories/G-collaboration/G01-share-an-artifact.md), [G02](../../user-stories/G-collaboration/G02-work-in-isolation.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Source and destination workspace. |
| source | string | R | Readable source path. |
| destination | string | R | Authorized destination path. |
| recursive | boolean | O | Copy a directory subtree if supported; default false. |
| overwrite | boolean | O | Default false. |
| expected_source_revision | string | O | Constrain the source to an observed state. |
| expected_destination_revision | string | C | Required when replacing an existing destination. |
| operation_id | string | R | Mutation identity. |

Example: `{"workspace":"sre","source":"/knowledge/runbook.md","destination":"/experiments/runbook.md","expected_source_revision":"r_8","operation_id":"op_agent_007"}`.

**Returns:** destination descriptor and source observation used for copying.

**Acceptance:** initial file bytes are identical and subsequent modifications are independent; source remains unchanged; destination authorization is enforced. The destination is governed by its Workspace authorization policy; no independent FileObject ACL or persistent Grant is assumed. This candidate tool is same-Workspace only, so it does not establish a cross-Workspace publication capability. Copying produces independent logical FileObject state; immutable payload reuse is permitted, not required. Which custom metadata is copied remains open. A request to copy onto the same canonical path cannot produce an independent resource and must not be reported as a successful independent copy. Destination parent prefixes are implicit under DM-02; reject incompatible ancestor/descendant collisions. Recursive copying operates on descendant FileObjects, not directory entities, and is conditional on advertised support and defined subtree semantics.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal | Role |
|---|---|---|
| UC09 | Organize the namespace | Direct |
| UC12 | Share artifacts | Direct |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

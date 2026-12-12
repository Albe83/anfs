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

**Priority:** P0. **Use case:** UC09. **Stories:** E02, F01, F02.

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

**Acceptance:** after a successful file move the destination exposes identical content and the source no longer identifies that resource. Conflict does not silently delete either resource. Destination parents must exist. Moving a directory into its descendant is invalid. Directory move atomicity and subtree concurrency remain open; unsupported directory semantics must be rejected explicitly. No separate rename tool is needed.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal |
|---|---|
| UC09 | Organize the namespace |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

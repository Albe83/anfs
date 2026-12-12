# ANFS — MCP Tool: `mkdir`

| Attribute | Value |
|---|---|
| Tool name | `mkdir` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Create a directory so that resources can be organized, including before files exist.

**Priority:** P0. **Use case:** UC09. **Stories:** E01, G02.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Workspace scope. |
| path | string | R | New directory path. |
| parents | boolean | O | Create missing ancestors if supported; default false. |
| operation_id | string | R | Mutation identity. |

Example: `{"workspace":"sre","path":"/reports/2026","parents":true,"operation_id":"op_agent_005"}`.

**Returns:** created directory and any created ancestor references.

**Acceptance:** the new empty directory can be listed; existing incompatible resources cause a conflict; with parents false, missing parents cause an error. Parent creation behavior and rollback guarantees must be explicit. Repeating the same identified operation is not a new creation.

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

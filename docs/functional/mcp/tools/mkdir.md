# ANFS — MCP Tool: `mkdir`

| Attribute | Value |
|---|---|
| Tool name | `mkdir` |
| Version | 0.1 — draft for review |
| Status | Deferred from the initial tool set (DM-02); retained candidate contract for future review |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Phase scope:** ANFS initially derives directories from file paths. It does not persist empty non-root directories. Do not advertise this tool or report durable directory creation in the initial phase. The following candidate contract is retained solely for possible later explicit-directory support; a local adapter may emulate transient directory creation without promising persistence.

**Description:** Create a directory so that resources can be organized, including before files exist.

**Original priority:** P0; **initial exposure:** deferred by DM-02. **Use case:** UC09. **Stories:** [E01](../../user-stories/E-resource-management/E01-create-and-remove-directories.md), [G02](../../user-stories/G-collaboration/G02-work-in-isolation.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Workspace scope. |
| path | string | R | New directory path. |
| parents | boolean | O | Create missing ancestors if supported; default false. |
| operation_id | string | R | Mutation identity. |

Example: `{"workspace":"sre","path":"/reports/2026","parents":true,"operation_id":"op_agent_005"}`.

**Returns:** created directory and any created ancestor references.

**Acceptance:** the new empty directory can be listed; existing incompatible resources cause a conflict; with parents false, missing parents cause an error. Parent creation behavior, existing-directory behavior for a new operation identity, and rollback or partial-outcome guarantees must be explicit (MCP-D06). Repeating the same identified operation is not a new creation.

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

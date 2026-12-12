# ANFS — MCP Tool: `delete`

| Attribute | Value |
|---|---|
| Tool name | `delete` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Remove a file or directory from the logical namespace. Recursive removal must be explicitly requested and supported.

**Priority:** P0. **Use case:** UC09. **Stories:** E01, E04, F01–F03, H04.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Resource scope. |
| path | string | R | Resource to remove. |
| recursive | boolean | O | Default false. |
| expected_revision | string | R | Observed resource state. |
| operation_id | string | R | Mutation identity. |

Example: `{"workspace":"sre","path":"/tmp/draft.md","expected_revision":"r_22","recursive":false,"operation_id":"op_agent_008"}`.

**Returns:** removed path(s) or bounded affected-resource summary and operation outcome.

**Acceptance:** a deleted resource is no longer reachable through that path after success; unrelated resources remain unchanged. A non-empty directory is not implicitly removed recursively. Recursive deletion requires authorization over the affected resources and agreed subtree/precondition semantics. Logical deletion is not a promise of immediate physical erasure, secure wiping, or historical recovery.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal |
|---|---|
| UC09 | Organize the namespace |
| UC14 | Store and retrieve memory |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

# ANFS — MCP Tool: `operation_status`

| Attribute | Value |
|---|---|
| Tool name | `operation_status` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Check the outcome of a mutation using the operation identifier generated before submission. Use after a timeout, lost response, or explicit pending outcome.

**Priority:** P0. **Use case:** UC11. **Stories:** [F01](../../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F03](../../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md), [F04](../../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md), [H01](../../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Original operation scope. |
| operation_id | string | R | Original client-generated identifier. |

Example: `{"workspace":"sre","operation_id":"op_agent_001"}`.

**Returns:** completed, pending, failed, conflict, partial (group operations, or other explicitly supported multi-resource operations with defined partial-outcome semantics), or unknown; previously confirmed resource outcomes where authorized; applicable retry/recovery information. Unknown does not establish that no mutation occurred. These are states of the referenced mutation, not the success or failure of this status lookup. A successful lookup may return an earlier failed, conflicting, or unknown mutation outcome without being an MCP tool-execution error. The final result envelope remains open (MCP-D01).

**Acceptance:** a lost-response case can be resolved without repeating effects; an unauthorized caller receives no operation details; expired or unrecognized identities are not reported as known failures. This tool could be replaced by an equally reliable idempotent retry contract if product review establishes that it is unnecessary.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal | Role |
|---|---|---|
| UC11 | Verify or recover an operation | Direct |
| UC13 | Resume work | Supporting |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

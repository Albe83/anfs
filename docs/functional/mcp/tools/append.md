# ANFS — MCP Tool: `append`

| Attribute | Value |
|---|---|
| Tool name | `append` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Add content at the end of an existing file without replacing existing bytes. Use this for journals, notes, and additive evidence.

**Priority:** P1. **Use cases:** UC07, UC14. **Stories:** [D04](../../user-stories/D-content-mutation/D04-append-information.md), [F03](../../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md), [H02](../../user-stories/H-memory-continuity/H02-retain-selective-memory.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Resource scope. |
| path | string | R | Existing file. |
| content | ContentInput | R | Bytes to append. |
| expected_revision | string | O | Optional observed-state constraint. |
| operation_id | string | R | Mutation identity. |

Example: `{"workspace":"sre","path":"/memory/operations.md","content":{"kind":"text","text":"\n- Certificate renewal completed."},"operation_id":"op_agent_003"}`.

**Returns:** resulting resource and content revisions, appended byte count, operation outcome.

**Acceptance:** existing bytes remain unchanged; no implicit separator is inserted; two confirmed concurrent appends are both present once per operation within the recovery guarantee. Their ordering follows the actual committed sequence; no caller-time ordering is promised. Create-on-missing is not implicit.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal | Role |
|---|---|---|
| UC07 | Modify content | Direct |
| UC14 | Store and retrieve memory | Direct |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

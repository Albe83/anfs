# ANFS — MCP Tool: `edit`

| Attribute | Value |
|---|---|
| Tool name | `edit` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Modify selected portions of an existing file without resending the complete content. Supply the exact expected text and its replacement; ambiguous matches are rejected.

**Priority:** P0 for targeted text edits; binary range updates P2. **Use case:** UC07. **Stories:** [D03](../../user-stories/D-content-mutation/D03-make-targeted-text-modifications.md), [D07](../../user-stories/D-content-mutation/D07-modify-binary-ranges.md), [F02](../../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md), [F05](../../user-stories/F-verification-recovery/F05-verify-changes-made.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Resource scope. |
| path | string | R | Existing file. |
| edits | array | R | Nonempty ordered text-edit specifications. |
| expected_revision | string | R | Observed resource state. |
| operation_id | string | R | Mutation identity. |

A text edit contains `old_text` (nonempty string), `new_text` (string, may be empty), and optionally an explicit disambiguating range in a future mode. Initially a match must occur exactly once in the working content. Proposed semantics: evaluate edits in order against the intermediate content and commit once only if every edit succeeds. No partial single-file edit is exposed.

```json
{"workspace":"sre","path":"/config/settings.yaml","expected_revision":"r_8f3a12","edits":[{"old_text":"timeout: 30","new_text":"timeout: 60"}],"operation_id":"op_agent_002"}
```

**Returns:** updated descriptor, number of applied edits, and operation outcome.

**Acceptance:** only selected portions change; missing or multiple matches reject the whole request; a revision conflict preserves the other writer's content. Binary range editing is a future mode requiring an offset/length and replacement bytes; reject until explicitly supported. Text edits must preserve unaffected bytes under the supported encoding policy.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal | Role |
|---|---|---|
| UC07 | Modify content | Direct |
| UC14 | Store and retrieve memory | Supporting |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

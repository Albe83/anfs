# ANFS — MCP Tool: `apply_patch`

| Attribute | Value |
|---|---|
| Tool name | `apply_patch` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Submit related changes to multiple files and obtain the outcome of each change. Request all-or-nothing behavior only when the workspace advertises support for it.

**Priority:** P1. **Use case:** UC08. **Stories:** [D06](../../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md), [F01](../../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F02](../../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md), [F03](../../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md), [F05](../../user-stories/F-verification-recovery/F05-verify-changes-made.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Single workspace scope. |
| operations | array | R | Ordered, nonempty structured change list. |
| atomic | boolean | R | Explicit all-or-nothing requirement. |
| operation_id | string | R | Identity of the complete group. |

Initially consider create, replace, edit, and delete entries, using the same parameters and preconditions as their standalone equivalents, except that workspace and operation identity are inherited from the group. The supported action set must be advertised. Per-entry recovery identities derive from the group and entry position; their representation is not prescribed.

```json
{
  "workspace":"sre",
  "atomic":true,
  "operation_id":"op_agent_004",
  "operations":[
    {"action":"create","path":"/reports/report.md","content":{"kind":"text","text":"Report"}},
    {"action":"edit","path":"/tasks/index.md","expected_revision":"r_17","edits":[{"old_text":"Pending","new_text":"Completed"}]}
  ]
}
```

**Returns:** group status (completed, partial, failed, pending, or unknown as applicable), per-entry outcomes and resulting references. A non-atomic group may stop on failure; skipped entries must be identified. The precise dependency/failure continuation policy remains open. This includes repeated operations on the same path, how their preconditions are evaluated, and the handling of skipped or not-yet-attempted entries on recovery (MCP-D06).

**Acceptance:** if atomic is true and unavailable, reject the request before any mutation; if supported and a precondition fails, no entry is applied. If atomic is false, partial success is explicit and recoverable; retry does not repeat completed entries. This is a proposed structured patch format, not a claim of compatibility with unified diff or any harness-specific patch dialect.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal | Role |
|---|---|---|
| UC08 | Modify multiple files | Direct |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

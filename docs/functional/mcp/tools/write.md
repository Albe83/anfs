# ANFS — MCP Tool: `write`

| Attribute | Value |
|---|---|
| Tool name | `write` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Create a new file or explicitly replace an existing file in full. Use edit for targeted changes and append to add information without replacing existing content.

**Priority:** P0. **Use cases:** UC06, UC07. **Stories:** [D01](../../user-stories/D-content-mutation/D01-create-a-new-file.md), [D02](../../user-stories/D-content-mutation/D02-replace-content-in-full.md), [D05](../../user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md), [F01](../../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F02](../../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md), [F03](../../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md), [H01](../../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md), [H02](../../user-stories/H-memory-continuity/H02-retain-selective-memory.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Destination workspace. |
| path | string | R | File path. |
| mode | enum | O | create (default) or replace. |
| content | ContentInput | R | Complete new file contents. |
| content_type | string | O | Declared media type; not proof of actual format. |
| expected_revision | string | C | Required for replace; not accepted as a substitute for create-only semantics. |
| operation_id | string | R | Client-generated mutation identifier. |

Example:

```json
{"workspace":"sre","path":"/reports/incident.md","mode":"create","content":{"kind":"text","text":"# Incident report"},"operation_id":"op_agent_001"}
```

Other candidate content forms: `{"kind":"base64","data":"SGVsbG8="}` and `{"kind":"reference","ref":"transfer_123"}`. Reference acquisition is a separate open interoperability decision, not a claim that the current tool catalog already provides it.

**Returns:** completed resource descriptor/observation tokens, operation identifier and affected resource outcome, or explicit pending/failure state.

**Acceptance:** create never replaces an existing file; replace requires the observed resource state; successful content matches supplied bytes; no partial file becomes visible; retry does not duplicate effects. Under DM-02, missing parent prefixes are derived from the committed file path; no mkdir is required. Reject a destination with a conflicting file ancestor or existing descendant subtree. Oversized unsupported input fails before a confirmed mutation. A reference-based write remains conditional on the agreed transfer, authorization, integrity and completion mechanism (MCP-D04); its presence in the candidate input union does not establish end-to-end transfer support.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal | Role |
|---|---|---|
| UC06 | Create files | Direct |
| UC07 | Modify content | Direct |
| UC12 | Share artifacts | Supporting |
| UC14 | Store and retrieve memory | Supporting |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

# ANFS — MCP Tool: `read`

| Attribute | Value |
|---|---|
| Tool name | `read` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Read a known file, an exact range, or an available derived representation. Prefer bounded reads for large content; use the returned content revision to keep successive reads coherent.

**Priority:** P0 for original bytes and text; P1 for derived representations and constrained multi-read workflows. **Use case:** UC05. **Stories:** [A02](../../user-stories/A-orientation/A02-locate-applicable-instructions.md), [C01](../../user-stories/C-reading/C01-read-a-known-file.md), [C02](../../user-stories/C-reading/C02-read-only-a-portion.md), [C04](../../user-stories/C-reading/C04-access-non-textual-content.md), [C05](../../user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md), [C06](../../user-stories/C-reading/C06-cite-reproducible-evidence.md), [F05](../../user-stories/F-verification-recovery/F05-verify-changes-made.md), [F06](../../user-stories/F-verification-recovery/F06-read-a-consistent-state-during-processing.md), [H01](../../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md), [I01](../../user-stories/I-interoperability/I01-use-traditional-tools-on-files.md), [I02](../../user-stories/I-interoperability/I02-work-through-different-interfaces.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Resource scope. |
| path | string | R | File path, possibly obtained from search. |
| representation | enum | O | original (default), extracted_text, page_image, when available. |
| range | object | O | unit (line, byte, page), start, count; units must suit the representation. |
| expected_content_revision | string | O | Require consistency with previously observed bytes. |
| max_bytes | integer | O | Bound inline response. |
| delivery | enum | O | auto (default), inline, reference. |

Example: `{"workspace":"sre","path":"/knowledge/runbook.md","range":{"unit":"line","start":100,"count":50},"max_bytes":16384}`.

In the example, line 100 is included and the requested 50 lines end at line 149, if available.

**Returns:** resource and content revisions, representation, content type, returned range, actual length, EOF/continuation indicator, and original or derived content (or an authorized transfer reference). Inline textual output is text; binary output may use supported MCP media or bounded base64; an opaque reference is suitable for large transfers.

**Acceptance:** requested bytes or lines are preserved exactly within the selected representation; an empty file is valid; out-of-range behavior and EOF are explicit; if a response budget shortens a range, the returned range and remaining portion are explicit (or the request fails explicitly); a budget boundary is not reported as EOF; a stale observation constraint returns a conflict rather than silently mixing content. Derived output identifies its source and representation; unavailable extraction is explicit. Original-byte revision alone is insufficient to guarantee stable positions across re-extraction. Constrained derived reads require stable representation identity or an explicit indication that the requested consistency is unavailable. The exact representation token and request syntax remain open (MCP-D03). No arbitrary historical retrieval is implied.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal | Role |
|---|---|---|
| UC05 | Read content | Direct |
| UC11 | Verify or recover an operation | Supporting |
| UC12 | Share artifacts | Supporting |
| UC13 | Resume work | Supporting |
| UC14 | Store and retrieve memory | Supporting |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

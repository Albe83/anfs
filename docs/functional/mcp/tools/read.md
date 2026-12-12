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

**Priority:** P0 for original bytes and text; P1 for derived representations and constrained multi-read workflows. **Use case:** UC05. **Stories:** A02, C01, C02, C04–C06, F05, F06, H01, I01, I02.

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

**Returns:** resource and content revisions, representation, content type, returned range, actual length, EOF/continuation indicator, and original or derived content (or an authorized transfer reference). Inline textual output is text; binary output may use supported MCP media or bounded base64; an opaque reference is suitable for large transfers.

**Acceptance:** requested bytes or lines are preserved exactly within the selected representation; an empty file is valid; out-of-range behavior and EOF are explicit; a stale observation constraint returns a conflict rather than silently mixing content. Derived output identifies its source, and unavailable extraction is explicit. No arbitrary historical retrieval is implied.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal |
|---|---|
| UC05 | Read content |
| UC11 | Verify or recover an operation |
| UC12 | Share artifacts |
| UC13 | Resume work |
| UC14 | Store and retrieve memory |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

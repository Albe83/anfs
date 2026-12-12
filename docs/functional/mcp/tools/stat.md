# ANFS — MCP Tool: `stat`

| Attribute | Value |
|---|---|
| Tool name | `stat` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Inspect a known resource without reading its contents. Use this to obtain its type, size, metadata, provenance, and current observation tokens before reading or modifying it.

**Priority:** P0. **Use cases:** UC04, UC10, UC11. **Stories:** [C03](../../user-stories/C-reading/C03-inspect-without-reading-content.md), [C06](../../user-stories/C-reading/C06-cite-reproducible-evidence.md), [E05](../../user-stories/E-resource-management/E05-associate-structured-information.md), [F01](../../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F05](../../user-stories/F-verification-recovery/F05-verify-changes-made.md), [G05](../../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Resource scope. |
| path | string | R | Known resource path. |

Example: `{"workspace":"sre","path":"/knowledge/runbook.md"}`.

**Virtual directories (DM-02):** inspection may return a directory descriptor for the Workspace root or an authorized implied path prefix. Do not claim a persisted FileObject, file size, file timestamps, metadata or revision for that prefix. Subtree observation semantics remain open.

**Returns:** a resource descriptor, including authorized metadata and observation tokens.

**Acceptance:** no file bytes are returned; an unknown content format is identified as uncertain; an absent or inaccessible resource follows the disclosure policy. A separate exists or get_metadata tool is unnecessary.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal | Role |
|---|---|---|
| UC04 | Inspect a resource | Direct |
| UC10 | Manage metadata | Direct |
| UC11 | Verify or recover an operation | Direct |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

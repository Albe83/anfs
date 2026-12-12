# ANFS — MCP Tool: `list`

| Attribute | Value |
|---|---|
| Tool name | `list` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** List the entries of a directory to understand the workspace structure. Use glob when looking for paths by pattern rather than browsing a directory.

**Priority:** P0. **Use case:** UC02. **Stories:** [A02](../../user-stories/A-orientation/A02-locate-applicable-instructions.md), [B01](../../user-stories/B-discovery/B01-explore-a-directory.md), [B07](../../user-stories/B-discovery/B07-explore-large-result-sets.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Workspace scope. |
| path | string | R | Directory path. |
| recursive | boolean | O | Include descendants; default false. |
| include_metadata | boolean | O | Include authorized extended metadata; default false. |
| filters | object | O | Optional structured entry predicates. |
| limit | integer | O | Result-count bound. |
| cursor | string | O | Continue the listing. |

Example: `{"workspace":"sre","path":"/knowledge","recursive":false,"limit":50}`.

**Returns:** ordered entry descriptors with paths and resource types, page and coverage information.

**Acceptance:** non-recursive listing returns immediate visible children only; an empty Workspace root returns an empty collection; non-root directories are derived from visible descendant paths and are not persistent when empty; no unauthorized children or revealing counts. An invalid directory target is distinguishable where permitted.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal | Role |
|---|---|---|
| UC02 | Explore the filesystem | Direct |
| UC13 | Resume work | Supporting |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

# ANFS — MCP Tool: `glob`

| Attribute | Value |
|---|---|
| Tool name | `glob` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Find resources whose paths match a glob pattern, including recursive patterns. This searches resource names and paths, not file contents.

**Priority:** P0. **Use case:** UC02. **Stories:** [A02](../../user-stories/A-orientation/A02-locate-applicable-instructions.md), [B02](../../user-stories/B-discovery/B02-search-by-path-pattern.md), [B06](../../user-stories/B-discovery/B06-combine-discovery-criteria.md), [B07](../../user-stories/B-discovery/B07-explore-large-result-sets.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Workspace scope. |
| pattern | string | R | Absolute workspace-relative glob. |
| type | enum | O | file, directory, or any; default any. |
| include_hidden | boolean | O | Whether to include hidden entries; semantics to be finalized. |
| filters | object | O | Additional authorized metadata predicates. |
| limit | integer | O | Result-count bound. |
| cursor | string | O | Continue matching. |

Example: `{"workspace":"sre","pattern":"/knowledge/**/*.md","type":"file","limit":100}`.

**Returns:** matching paths and basic descriptors, with page and coverage fields.

**Acceptance:** `*` does not match path separators; `**` supports zero or more directory levels in recursive patterns. `/**/*.md` includes both root Markdown files and nested Markdown files. Invalid patterns are errors, not empty results. Directory matches are virtual prefixes derived within the authorized scope (DM-02), not persisted FileObjects. Do not invent directory metadata. Full glob grammar, root matching, filter applicability to virtual prefixes and hidden-entry defaults remain open.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal | Role |
|---|---|---|
| UC02 | Explore the filesystem | Direct |
| UC03 | Search content | Supporting |
| UC13 | Resume work | Supporting |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

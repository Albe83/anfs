# ANFS — MCP Tool: `workspaces`

| Attribute | Value |
|---|---|
| Tool name | `workspaces` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Discover workspaces you can access, their logical roots, supported capabilities, and applicable limits. Use this when beginning or resuming work or when the operating scope is unknown.

**Priority:** P0. **Use cases:** UC01, UC13. **Stories:** [A01](../../user-stories/A-orientation/A01-access-the-relevant-workspace.md), [A03](../../user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md), [H01](../../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| limit | integer | O | Maximum workspace descriptors returned. |
| cursor | string | O | Continue an existing listing. |

Example: `{"limit":50}`.

**Returns:** authorized canonical lowercase workspace identifiers (case-insensitive on input), root references, supported tool/mode capabilities, and declared limits. Capability information is advisory; per-resource authorization is still enforced on use.

**Acceptance:** inaccessible workspaces are not disclosed; an empty accessible set is distinct from an unavailable service; a resumed authorized session can identify the same workspace.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal | Role |
|---|---|---|
| UC01 | Access the workspace | Direct |
| UC13 | Resume work | Direct |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

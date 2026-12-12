# ANFS — MCP Tool: `set_metadata`

| Attribute | Value |
|---|---|
| Tool name | `set_metadata` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Scope (DM-02):** metadata mutation applies to FileObjects; virtual directory prefixes do not have independently persisted user metadata. Do not report a metadata mutation on such a prefix as successful. Workspace-level metadata is a separate concern.

**Description:** Set or remove structured user metadata without replacing file content. Use this to classify resources and support subsequent discovery.

**Priority:** P1, proposed for initial release. **Use case:** UC10. **Stories:** [E05](../../user-stories/E-resource-management/E05-associate-structured-information.md), [B06](../../user-stories/B-discovery/B06-combine-discovery-criteria.md), [G05](../../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md), [H02](../../user-stories/H-memory-continuity/H02-retain-selective-memory.md), [H04](../../user-stories/H-memory-continuity/H04-distinguish-temporary-materials-from-durable-knowledge.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Resource scope. |
| path | string | R | Resource to update. |
| set | object | O | User metadata keys and JSON values to assign. |
| remove | array of string | O | User metadata keys to remove. |
| expected_revision | string | R | Observed resource state. |
| operation_id | string | R | Mutation identity. |

At least one change is required. The initial candidate uses top-level key assignment/removal, not recursive JSON merging. Assigning null is distinct from removing a key. The same key cannot appear in both sets. System-reserved fields are not writable through this tool.

```json
{"workspace":"sre","path":"/memory/bgp.md","set":{"status":"validated","topic":"networking"},"remove":["temporary"],"expected_revision":"r_8","operation_id":"op_agent_009"}
```

**Returns:** updated resource revision and authorized resulting metadata; content revision remains unchanged for a metadata-only modification.

**Acceptance:** unrelated metadata remains unchanged; original bytes remain unchanged; reserved or unauthorized attributes cannot be altered; stale resource revisions produce conflicts. Metadata claiming authority does not confer permissions. Under DM-05, general metadata-only changes preserve the manifest map, active manifest and logical content revision. Workspace/path identity, manifest selection and contents, system revisions and trusted authorization attributes cannot be changed through this user metadata operation.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal | Role |
|---|---|---|
| UC10 | Manage metadata | Direct |
| UC14 | Store and retrieve memory | Supporting |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

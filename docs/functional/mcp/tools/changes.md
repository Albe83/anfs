# ANFS — MCP Tool: `changes`

| Attribute | Value |
|---|---|
| Tool name | `changes` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Discover changes relevant to a workspace or path pattern since a previous observation. Use to determine whether previously collected context needs to be refreshed.

**Priority:** P2. **Use case:** UC15. **Stories:** [H05](../../user-stories/H-memory-continuity/H05-notice-relevant-changes.md), [F06](../../user-stories/F-verification-recovery/F06-read-a-consistent-state-during-processing.md), [B08](../../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Workspace scope. |
| pattern | string | O | Path glob; default authorized workspace scope. |
| cursor | string | O | Prior observation/continuation token. |
| limit | integer | O | Maximum returned change indications. |

Example: `{"workspace":"sre","pattern":"/knowledge/**/*.md","cursor":"opaque_checkpoint","limit":100}`.

**Returns:** bounded authorized change indications (resource reference, change kind, observed token where meaningful), continuation/checkpoint information and coverage/retention limitations. Proposed initial call without a cursor obtains an observation checkpoint, not an unbounded historical feed; subsequent calls retrieve changes after that checkpoint. The final protocol must distinguish pagination from a durable observation checkpoint if needed. A checkpoint acknowledges only the portion of the change stream covered by the returned results; a page boundary must not silently skip unseen changes. The precise token fields and guarantees remain open (MCP-D09).

**Acceptance:** duplicate or delayed indications are recognizable; stale checkpoints require explicit resynchronization; deletion indications do not reveal resources the caller is not authorized to know. No complete revision history, live notification channel, or exact event-order guarantee is implied. Retention and coverage remain open.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal | Role |
|---|---|---|
| UC15 | Detect changes | Direct |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

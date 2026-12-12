# ANFS — MCP Tool: `search`

| Attribute | Value |
|---|---|
| Tool name | `search` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Retrieve content ranked by relevance to a query, optionally restricted to a path pattern or structured metadata. Use this when the exact wording or location is unknown.

**Priority:** P1, proposed for initial release as a product differentiator. **Use case:** UC03. **Stories:** B05–B08, C06, H03.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Search scope. |
| query | string | R | Natural-language or lexical query. |
| mode | enum | O | lexical, semantic, hybrid; default hybrid where supported. |
| include | string | O | Path glob restriction. |
| filters | object | O | Structured resource predicates. |
| limit | integer | O | Maximum ranked results. |
| max_bytes | integer | O | Excerpt-content budget. |
| cursor | string | O | Continue ranked results if supported. |

Example: `{"workspace":"sre","query":"How to recover from authentication failures","mode":"hybrid","include":"/knowledge/**","filters":{"metadata.status":"validated"},"limit":10}`.

**Returns:** ranked authorized references, excerpts, positions where available, observed content revision, and relevance information with declared interpretation; coverage and freshness information, including whether indexing may lag. Ranking scores are not probabilities of correctness. A score threshold or calibrated confidence is not assumed.

**Acceptance:** filters constrain all results; approximate relevance is distinguishable from an exact occurrence; lag or incomplete coverage is not disguised as absence of information; original evidence can be retrieved through read. Modes that are not supported are rejected explicitly. Quality thresholds, ranking semantics, pagination stability, and searchable formats require validation.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal |
|---|---|
| UC03 | Search content |
| UC13 | Resume work |
| UC14 | Store and retrieve memory |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

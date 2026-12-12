# ANFS — MCP Tool: `grep`

| Attribute | Value |
|---|---|
| Tool name | `grep` |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) |
| Inherited rules | [MCP Shared Contract](../shared-contract.md) |

## 1. Functional specification

**Description:** Find verifiable literal or regular-expression matches in searchable file text. Use this for exact identifiers, error strings, symbols, and textual patterns; use search for ranked relevance.

**Priority:** P0 for literal, P1 for regex. **Use case:** UC03. **Stories:** [B03](../../user-stories/B-discovery/B03-search-for-exact-text.md), [B04](../../user-stories/B-discovery/B04-search-using-regular-expressions.md), [B06](../../user-stories/B-discovery/B06-combine-discovery-criteria.md), [B07](../../user-stories/B-discovery/B07-explore-large-result-sets.md), [B08](../../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md), [C06](../../user-stories/C-reading/C06-cite-reproducible-evidence.md).

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Search scope. |
| pattern | string | R | Literal string or regex. |
| mode | enum | O | literal or regex; default literal. |
| include | string | O | Path glob restricting candidates. |
| filters | object | O | Structured predicates. |
| case_sensitive | boolean | O | Default true. |
| context_lines | integer | O | Nonnegative surrounding lines; default zero. |
| limit | integer | O | Maximum matches. |
| max_bytes | integer | O | Excerpt-content budget. |
| cursor | string | O | Continue matches. |

Example: `{"workspace":"sre","pattern":"ERR_AUTH_401","mode":"literal","include":"/logs/**/*.log","context_lines":2,"limit":20}`.

**Returns:** paths, matched text, position/range, optional surrounding excerpt, observed content revision, representation identity if applicable, page and coverage information. Position units and line numbering follow the declared text representation.

**Acceptance:** literal punctuation is not treated as regex syntax; regex matches are actual occurrences; missing or excluded content and incomplete scans are reflected in coverage without exposing unauthorized resources. No fuzzy matches are presented as exact matches. Exact matching describes the match semantics, not an unconditional freshness guarantee. Known stale matches must be identified or omitted with an appropriate coverage/freshness indication; returned evidence remains tied to its observed content revision. Define the searchable text domain (original UTF-8 text versus supported extracted representations) before release. Regex dialect and processing limits are open. A lexical full-text index alone does not satisfy this contract.

## 2. Use case traceability

The tool contributes to the following use cases directly or as a supporting capability in a composite workflow. See the [complete tool/use-case mapping](../../ANFS-MCP-tool-specification.md#6-use-case-traceability) for supporting conditions and coverage limitations.

| Use case | Agent goal | Role |
|---|---|---|
| UC03 | Search content | Direct |

## 3. References

- [MCP Tool Overview](../../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../shared-contract.md)
- [AI Agent User Stories](../../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../../ANFS-use-case-diagram.md)

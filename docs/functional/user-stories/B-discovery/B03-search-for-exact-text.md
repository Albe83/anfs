---
id: B03
epic: B
title: "Search for exact text"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H4","H6","H9"]
reference_context: "H4,H6,H9"
use_cases: ["UC03"]
mcp_tools: ["grep"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# B03 — Search for exact text

**Priority:** P0 · **Evidence:** O [H4,H6,H9]

## User Story

**As an AI Agent**, I want to find literal occurrences of text across files, so that I can locate references to errors, symbols, identifiers, or configurations.

## Acceptance Criteria

G = Given, W = When, T = Then.

### B03-AC01

- **G** `ERR_AUTH_401` occurs in three visible files; **W** I search for that string within a scope containing two of them; **T** I receive the two relevant matches, with a path and a verifiable position or excerpt.

### B03-AC02

- **G** I search for `a.b` in literal mode; **W** I execute the search; **T** the dot is not treated as a wildcard.

## Traceability

[Epic B](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC03](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Search content

**MCP tools explicitly associated in the candidate specifications:** [`grep`](../../mcp/tools/grep.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

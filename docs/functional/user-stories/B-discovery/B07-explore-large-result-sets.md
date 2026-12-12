---
id: B07
epic: B
title: "Explore large result sets"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H6","H9"]
reference_context: "H6,H9"
use_cases: ["UC02","UC03"]
mcp_tools: ["list","glob","grep","search"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# B07 — Explore large result sets

**Priority:** P0 · **Evidence:** O [H6,H9]

## User Story

**As an AI Agent**, I want to control result volume and continue exploration, so that I can respect my context budget.

## Acceptance Criteria

G = Given, W = When, T = Then.

### B07-AC01

- **G** a search finds 230 paths in an unchanged state; **W** I request pages of 100; **T** I can obtain all paths without duplicates or omissions and recognize the final page.

### B07-AC02

- **G** a search stops because of limits or errors; **W** I receive the result; **T** I can distinguish a complete result, a partial result, and no matches.

## Traceability

[Epic B](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC02](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Explore the filesystem; [UC03](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Search content

**MCP tools explicitly associated in the candidate specifications:** [`list`](../../mcp/tools/list.md), [`glob`](../../mcp/tools/glob.md), [`grep`](../../mcp/tools/grep.md), [`search`](../../mcp/tools/search.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

---
id: B04
epic: B
title: "Search using regular expressions"
priority: P1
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

# B04 — Search using regular expressions

**Priority:** P1 · **Evidence:** O [H4,H6,H9]

## User Story

**As an AI Agent**, I want to find occurrences that match a textual pattern, so that I can locate configurations and constructs without knowing every variant.

## Acceptance Criteria

G = Given, W = When, T = Then.

### B04-AC01

- **G** `timeout=30`, `timeout=60`, and `timeout=auto` exist; **W** I search for `timeout=[0-9]+`; **T** I receive the first two matches, not the third.

### B04-AC02

- **G** the pattern is invalid or exceeds search limits; **W** I submit it; **T** I receive an explicit error or partial outcome, not a misleading empty list.

## Traceability

[Epic B](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC03](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Search content

**MCP tools explicitly associated in the candidate specifications:** [`grep`](../../mcp/tools/grep.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

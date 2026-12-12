---
id: D02
epic: D
title: "Replace content in full"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H6"]
reference_context: "H6"
use_cases: ["UC07"]
mcp_tools: ["write"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# D02 — Replace content in full

**Priority:** P0 · **Evidence:** O [H6]

## User Story

**As an AI Agent**, I want to replace a file with new content, so that I can update an artifact that I have completely regenerated.

## Acceptance Criteria

G = Given, W = When, T = Then.

### D02-AC01

- **G** I have access to the file and its current state; **W** I request an authorized replacement; **T** reads after success return exactly the new content.

### D02-AC02

- **G** an update fails before being confirmed; **W** another agent reads the file; **T** it does not observe partially written content.

## Traceability

[Epic D](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC07](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Modify content

**MCP tools explicitly associated in the candidate specifications:** [`write`](../../mcp/tools/write.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

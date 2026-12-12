---
id: H03
epic: H
title: "Retrieve only the memory I need"
priority: P1
status: draft
actor: AI Agent
evidence: E
references: ["H5","H8"]
reference_context: "H5,H8 as inspiration"
use_cases: ["UC14"]
mcp_tools: ["search"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# H03 — Retrieve only the memory I need

**Priority:** P1 · **Evidence:** E [H5,H8 as inspiration]

## User Story

**As an AI Agent**, I want to select persistent information by topic and relevance, so that I do not saturate my context window with every previous experience.

## Acceptance Criteria

G = Given, W = When, T = Then.

### H03-AC01

- **G** there are 1,000 notes, only a few of which are relevant to the task; **W** I search and request a limited set; **T** I receive selected references and excerpts without loading the entire corpus.

### H03-AC02

- **G** an excerpt is insufficient; **W** I investigate the result further; **T** I can reach the authorized original content.

## Traceability

[Epic H](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC14](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Store and retrieve memory

**MCP tools explicitly associated in the candidate specifications:** [`search`](../../mcp/tools/search.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

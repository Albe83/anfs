---
id: H02
epic: H
title: "Retain selective memory"
priority: P1
status: draft
actor: AI Agent
evidence: O
references: ["H5","H8"]
reference_context: "H5,H8"
use_cases: ["UC14"]
mcp_tools: ["write","append","set_metadata"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# H02 — Retain selective memory

**Priority:** P1 · **Evidence:** O [H5,H8]

## User Story

**As an AI Agent**, I want to save experiences, decisions, and useful knowledge as persistent resources, so that I can reuse them in subsequent assignments.

## Acceptance Criteria

G = Given, W = When, T = Then.

### H02-AC01

- **G** I have solved a problem and save a note with its context; **W** I encounter a similar problem in a later session; **T** I can search for and retrieve the relevant note.

### H02-AC02

- **G** an experience proves incorrect; **W** I correct or remove the authorized note; **T** the current state reflects the correction and search converges to that state.

## Functional Notes

The filesystem does not need to decide autonomously what to memorize at every interaction.

## Traceability

[Epic H](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC14](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Store and retrieve memory

**MCP tools explicitly associated in the candidate specifications:** [`write`](../../mcp/tools/write.md), [`append`](../../mcp/tools/append.md), [`set_metadata`](../../mcp/tools/set_metadata.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

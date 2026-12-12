---
id: D06
epic: D
title: "Coordinate modifications across multiple files"
priority: P1
status: draft
actor: AI Agent
evidence: O
references: ["H6"]
reference_context: "H6"
use_cases: ["UC08"]
mcp_tools: ["apply_patch"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# D06 — Coordinate modifications across multiple files

**Priority:** P1 · **Evidence:** O [H6]

## User Story

**As an AI Agent**, I want to apply and verify related changes across several files, so that I can maintain consistency among a set of resources.

## Acceptance Criteria

G = Given, W = When, T = Then.

### D06-AC01

- **G** a change involves three files; **W** I request it as a group; **T** I obtain the outcome for each resource and can distinguish complete from partial success.

### D06-AC02

- **G** I explicitly request all-or-nothing behavior; **W** a precondition fails; **T** if that mode is supported, no file changes; otherwise, the system rejects the request before executing the group.

## Functional Notes

Multi-file atomicity is an open decision, not a requirement already guaranteed by the harnesses.

## Traceability

[Epic D](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC08](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Modify multiple files

**MCP tools explicitly associated in the candidate specifications:** [`apply_patch`](../../mcp/tools/apply_patch.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

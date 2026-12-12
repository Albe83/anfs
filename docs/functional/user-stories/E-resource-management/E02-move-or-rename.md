---
id: E02
epic: E
title: "Move or rename"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H4","H6"]
reference_context: "H4,H6"
use_cases: ["UC09"]
mcp_tools: ["move"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# E02 — Move or rename

**Priority:** P0 · **Evidence:** O [H4,H6]

## User Story

**As an AI Agent**, I want to reorganize a file without regenerating its content, so that I can make the workspace understandable.

## Acceptance Criteria

G = Given, W = When, T = Then.

### E02-AC01

- **G** the source file exists and the destination is available; **W** I move it; **T** the new path returns the same content and the old path no longer identifies it after success.

### E02-AC02

- **G** the destination is occupied; **W** I request a move without replacement; **T** I receive a conflict without losing either file.

## Traceability

[Epic E](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC09](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Organize the namespace

**MCP tools explicitly associated in the candidate specifications:** [`move`](../../mcp/tools/move.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

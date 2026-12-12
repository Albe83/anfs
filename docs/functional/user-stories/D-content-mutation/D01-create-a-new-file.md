---
id: D01
epic: D
title: "Create a new file"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H1","H4","H6"]
reference_context: "H1,H4,H6"
use_cases: ["UC06"]
mcp_tools: ["write"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# D01 — Create a new file

**Priority:** P0 · **Evidence:** O [H1,H4,H6]

## User Story

**As an AI Agent**, I want to save new content at a chosen path, so that the result of my work persists.

## Acceptance Criteria

G = Given, W = When, T = Then.

### D01-AC01

- **G** the path does not exist and is authorized; **W** I save a file; **T** I can read and locate it by path immediately after success.

### D01-AC02

- **G** the path already exists; **W** I request creation without replacement; **T** I receive a conflict and the existing file remains unchanged.

## Traceability

[Epic D](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC06](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Create files

**MCP tools explicitly associated in the candidate specifications:** [`write`](../../mcp/tools/write.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

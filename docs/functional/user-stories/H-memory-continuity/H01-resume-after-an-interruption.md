---
id: H01
epic: H
title: "Resume after an interruption"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H3","H5"]
reference_context: "H3,H5"
use_cases: ["UC13"]
mcp_tools: ["workspaces","read","write","operation_status"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# H01 — Resume after an interruption

**Priority:** P0 · **Evidence:** O [H3,H5]

## User Story

**As an AI Agent**, I want to retrieve saved files from a new authorized session or environment, so that I do not lose previously confirmed work.

## Acceptance Criteria

G = Given, W = When, T = Then.

### H01-AC01

- **G** I have saved a plan and two artifacts and the session ends; **W** I start a new authorized session; **T** I can locate and read them without relying on the original conversation.

### H01-AC02

- **G** a write was incomplete when the interruption occurred; **W** I resume the task; **T** it is not presented as a completed artifact.

## Traceability

[Epic H](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC13](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Resume work

**MCP tools explicitly associated in the candidate specifications:** [`workspaces`](../../mcp/tools/workspaces.md), [`read`](../../mcp/tools/read.md), [`write`](../../mcp/tools/write.md), [`operation_status`](../../mcp/tools/operation_status.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

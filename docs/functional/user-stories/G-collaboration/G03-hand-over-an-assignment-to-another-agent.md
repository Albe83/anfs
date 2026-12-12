---
id: G03
epic: G
title: "Hand over an assignment to another agent"
priority: P1
status: draft
actor: AI Agent
evidence: E
references: ["H5"]
reference_context: "H5 as inspiration"
use_cases: ["UC12","UC13"]
mcp_tools: []
supporting_mcp_tools: ["workspaces","list","glob","search","read","write","copy","operation_status"]
cross_cutting: ""
acceptance_criteria_count: 2
---

# G03 — Hand over an assignment to another agent

**Priority:** P1 · **Evidence:** E [H5 as inspiration]

## User Story

**As an AI Agent**, I want to leave materials, instructions, and evidence accessible to a successor, so that they can continue without reconstructing my entire conversation.

## Acceptance Criteria

G = Given, W = When, T = Then.

### G03-AC01

- **G** I have produced a plan, a report, and working materials; **W** I save a handover document with references and pending activities; **T** another authorized agent can retrieve them and distinguish completed from outstanding work.

### G03-AC02

- **G** a cited resource has changed or is inaccessible; **W** the successor verifies it; **T** they can recognize the limitation.

## Functional Notes

ANFS retains the handover; it does not assign tasks or decide which agent should execute them.

## Traceability

[Epic G](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC12](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Share artifacts; [UC13](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Resume work

**MCP tools explicitly associated in the candidate specifications:** None individually associated.

**Supporting tools inferred from the existing use-case mapping:** [`workspaces`](../../mcp/tools/workspaces.md), [`list`](../../mcp/tools/list.md), [`glob`](../../mcp/tools/glob.md), [`search`](../../mcp/tools/search.md), [`read`](../../mcp/tools/read.md), [`write`](../../mcp/tools/write.md), [`copy`](../../mcp/tools/copy.md), [`operation_status`](../../mcp/tools/operation_status.md). These are candidate compositions, not new requirements.

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

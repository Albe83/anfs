---
id: F02
epic: F
title: "Avoid overwriting others' work"
priority: P0
status: draft
actor: AI Agent
evidence: E
references: []
reference_context: ""
use_cases: ["UC07","UC08","UC11"]
mcp_tools: ["write","edit","apply_patch","move","delete"]
supporting_mcp_tools: []
cross_cutting: "Conditional mutations and concurrency across applicable tools."
acceptance_criteria_count: 2
---

# F02 — Avoid overwriting others' work

**Priority:** P0 · **Evidence:** E

## User Story

**As an AI Agent**, I want to make a modification conditional on the state I observed, so that I can avoid erasing changes made in the meantime.

## Acceptance Criteria

G = Given, W = When, T = Then.

### F02-AC01

- **G** another agent and I read the same file; **W** the other agent modifies it and I attempt to save against the previous state; **T** I receive a conflict and the other agent's content remains unchanged.

### F02-AC02

- **G** after a conflict I reread the content and reformulate the modification; **W** I save against the updated state; **T** I can complete the work if no other change invalidates the precondition.

## Traceability

[Epic F](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC07](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Modify content; [UC08](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Modify multiple files; [UC11](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Verify or recover an operation

**MCP tools explicitly associated in the candidate specifications:** [`write`](../../mcp/tools/write.md), [`edit`](../../mcp/tools/edit.md), [`apply_patch`](../../mcp/tools/apply_patch.md), [`move`](../../mcp/tools/move.md), [`delete`](../../mcp/tools/delete.md)

**Cross-cutting scope:** Conditional mutations and concurrency across applicable tools.

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

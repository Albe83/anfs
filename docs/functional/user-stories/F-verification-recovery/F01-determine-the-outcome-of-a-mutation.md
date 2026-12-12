---
id: F01
epic: F
title: "Determine the outcome of a mutation"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H1","H4","H6"]
reference_context: "H1,H4,H6"
use_cases: ["UC08","UC11"]
mcp_tools: ["stat","write","apply_patch","move","delete","operation_status"]
supporting_mcp_tools: []
cross_cutting: "Mutation outcomes across applicable tools."
acceptance_criteria_count: 2
---

# F01 — Determine the outcome of a mutation

**Priority:** P0 · **Evidence:** O [H1,H4,H6]

## User Story

**As an AI Agent**, I want to know whether an operation has completed and which resources it has changed, so that I can decide my next step based on facts.

## Acceptance Criteria

G = Given, W = When, T = Then.

### F01-AC01

- **G** I save a file; **W** I receive confirmation; **T** a subsequent authorized read returns the confirmed state or an explicitly newer state.

### F01-AC02

- **G** the operation has not completed; **W** I receive a response; **T** it is not described as a definitive success.

## Traceability

[Epic F](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC08](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Modify multiple files; [UC11](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Verify or recover an operation

**MCP tools explicitly associated in the candidate specifications:** [`stat`](../../mcp/tools/stat.md), [`write`](../../mcp/tools/write.md), [`apply_patch`](../../mcp/tools/apply_patch.md), [`move`](../../mcp/tools/move.md), [`delete`](../../mcp/tools/delete.md), [`operation_status`](../../mcp/tools/operation_status.md)

**Cross-cutting scope:** Mutation outcomes across applicable tools.

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

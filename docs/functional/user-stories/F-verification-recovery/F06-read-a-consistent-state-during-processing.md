---
id: F06
epic: F
title: "Read a consistent state during processing"
priority: P1
status: draft
actor: AI Agent
evidence: E
references: []
reference_context: ""
use_cases: ["UC05"]
mcp_tools: ["read","changes"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# F06 — Read a consistent state during processing

**Priority:** P1 · **Evidence:** E

## User Story

**As an AI Agent**, I want partial reads of a file during analysis to belong to the same content, so that I do not combine incompatible fragments.

## Acceptance Criteria

G = Given, W = When, T = Then.

### F06-AC01

- **G** I read the first part of a file and another agent replaces it; **W** I request the second part constrained to the content I observed; **T** I receive the consistent portion if available, or an explicit conflict.

### F06-AC02

- **G** I can no longer obtain that content; **W** I resume the analysis; **T** I can recognize the need to restart from the current state.

## Traceability

[Epic F](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC05](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Read content

**MCP tools explicitly associated in the candidate specifications:** [`read`](../../mcp/tools/read.md), [`changes`](../../mcp/tools/changes.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

---
id: A03
epic: A
title: "Understand capabilities and restrictions"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H1","H7"]
reference_context: "H1,H7"
use_cases: ["UC01"]
mcp_tools: ["workspaces"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# A03 — Understand capabilities and restrictions

**Priority:** P0 · **Evidence:** O [H1,H7]

## User Story

**As an AI Agent**, I want to know which operations I can attempt and what limits apply, so that I do not construct an impossible plan.

## Acceptance Criteria

G = Given, W = When, T = Then.

### A03-AC01

- **G** I can read but cannot modify an area; **W** I inspect the exposed capabilities or attempt a modification; **T** I receive an understandable outcome and the content remains unchanged.

### A03-AC02

- **G** an action requires additional authorization; **W** I request it; **T** it is not executed before authorization, and I can distinguish that condition from a temporary error where policy permits.

## Initial phase applicability — DM-06

The initial Workspace membership policy does not distinguish read-only from writable membership. A03-AC01's specific read-only scenario requires action-specific authorization and is proposed for deferral pending DF01/DF06 review. A03-AC02 and authorization-denial behavior for supported operations remain applicable. The original P0 priority and criteria are retained. See [Functional Requirements Consolidation](../../ANFS-functional-requirements-consolidation.md).

## Traceability

[Epic A](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC01](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Access the workspace

**MCP tools explicitly associated in the candidate specifications:** [`workspaces`](../../mcp/tools/workspaces.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

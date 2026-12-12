---
id: A01
epic: A
title: "Access the relevant workspace"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H1","H4","H9"]
reference_context: "H1,H4,H9"
use_cases: ["UC01"]
mcp_tools: ["workspaces"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# A01 — Access the relevant workspace

**Priority:** P0 · **Evidence:** O [H1,H4,H9]

## User Story

**As an AI Agent**, I want to know the assigned workspace and its scope, so that I do not confuse data from different assignments.

## Context

**Situation:** I receive an assignment for a project, but I do not yet know its directory tree.

## Acceptance Criteria

G = Given, W = When, T = Then.

### A01-AC01

- **G** I have access to two distinct workspaces; **W** I open the one for my task; **T** I can identify its root and distinguish its paths from those of the other workspace.

### A01-AC02

- **G** I do not have access to a workspace; **W** I attempt to explore it; **T** I obtain no confidential information about its contents.

## Traceability

[Epic A](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC01](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Access the workspace

**MCP tools explicitly associated in the candidate specifications:** [`workspaces`](../../mcp/tools/workspaces.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

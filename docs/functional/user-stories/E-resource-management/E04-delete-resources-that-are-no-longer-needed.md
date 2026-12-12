---
id: E04
epic: E
title: "Delete resources that are no longer needed"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H6"]
reference_context: "H6"
use_cases: ["UC09"]
mcp_tools: ["delete"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# E04 — Delete resources that are no longer needed

**Priority:** P0 · **Evidence:** O [H6]

## User Story

**As an AI Agent**, I want to remove specific files, so that I can keep the working environment free of obsolete or temporary materials.

## Acceptance Criteria

G = Given, W = When, T = Then.

### E04-AC01

- **G** a temporary file and a deliverable coexist; **W** I delete the temporary file; **T** it is no longer accessible through that path and the deliverable remains unchanged.

### E04-AC02

- **G** I do not have permission to delete a resource; **W** I attempt to do so; **T** the resource remains unchanged.

## Traceability

[Epic E](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC09](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Organize the namespace

**MCP tools explicitly associated in the candidate specifications:** [`delete`](../../mcp/tools/delete.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

---
id: E03
epic: E
title: "Copy for experimentation"
priority: P1
status: draft
actor: AI Agent
evidence: E
references: []
reference_context: ""
use_cases: ["UC09"]
mcp_tools: ["copy"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# E03 — Copy for experimentation

**Priority:** P1 · **Evidence:** E

## User Story

**As an AI Agent**, I want to create an independent copy of a resource, so that I can try modifications without altering the original.

## Acceptance Criteria

G = Given, W = When, T = Then.

### E03-AC01

- **G** a source file is readable; **W** I copy it to an authorized destination; **T** both return the same initial content.

### E03-AC02

- **G** I modify the copy; **W** I read the original; **T** its content remains unchanged.

## Traceability

[Epic E](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC09](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Organize the namespace

**MCP tools explicitly associated in the candidate specifications:** [`copy`](../../mcp/tools/copy.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

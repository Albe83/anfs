---
id: D04
epic: D
title: "Append information"
priority: P1
status: draft
actor: AI Agent
evidence: E
references: []
reference_context: ""
use_cases: ["UC07"]
mcp_tools: ["append"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# D04 — Append information

**Priority:** P1 · **Evidence:** E

## User Story

**As an AI Agent**, I want to append a note or evidence to a file without removing existing content, so that I can maintain an operational journal.

## Acceptance Criteria

G = Given, W = When, T = Then.

### D04-AC01

- **G** a journal contains three events; **W** I append a fourth; **T** the original three events remain identical and the new one follows the previous ones.

### D04-AC02

- **G** two authorized appends occur concurrently; **W** both are confirmed; **T** both appear once per operation, without data loss; their order is defined by the agreed semantics.

## Traceability

[Epic D](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC07](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Modify content

**MCP tools explicitly associated in the candidate specifications:** [`append`](../../mcp/tools/append.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

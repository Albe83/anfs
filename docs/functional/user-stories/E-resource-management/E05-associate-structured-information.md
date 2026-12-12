---
id: E05
epic: E
title: "Associate structured information"
priority: P1
status: draft
actor: AI Agent
evidence: E
references: []
reference_context: ""
use_cases: ["UC10"]
mcp_tools: ["stat","set_metadata"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 3
---

# E05 — Associate structured information

**Priority:** P1 · **Evidence:** E

## User Story

**As an AI Agent**, I want to associate information such as status, source, topic, and assignment with a file, so that I can locate and interpret it without inferring everything from its name.

## Acceptance Criteria

G = Given, W = When, T = Then.

### E05-AC01

- **G** a report has status `draft`; **W** I update its status to `reviewed`; **T** the new value is available for inspection without changing the report's content.

### E05-AC02

- **G** other metadata already exists; **W** I update one attribute; **T** unrelated attributes remain unchanged if I requested a partial update.

### E05-AC03

- **G** an attribute is reserved for the system; **W** I attempt to modify it without authority; **T** I receive a rejection and the attribute remains unchanged.

## Traceability

[Epic E](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC10](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Manage metadata

**MCP tools explicitly associated in the candidate specifications:** [`stat`](../../mcp/tools/stat.md), [`set_metadata`](../../mcp/tools/set_metadata.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

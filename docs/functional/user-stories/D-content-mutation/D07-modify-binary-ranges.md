---
id: D07
epic: D
title: "Modify binary ranges"
priority: P2
status: draft
actor: AI Agent
evidence: E
references: []
reference_context: ""
use_cases: ["UC07"]
mcp_tools: ["edit"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# D07 — Modify binary ranges

**Priority:** P2 · **Evidence:** E

## User Story

**As an AI Agent**, I want to update a region of a file through compatible tools, so that I can manage formats that are not suited to textual replacement.

## Acceptance Criteria

G = Given, W = When, T = Then.

### D07-AC01

- **G** a file contains 4096 known bytes; **W** I modify 16 bytes at a defined offset; **T** after saving, only that range has changed.

### D07-AC02

- **G** the modification is incompatible with available capabilities; **W** I request it; **T** I receive an explicit rejection rather than corrupted content.

## Traceability

[Epic D](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC07](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Modify content

**MCP tools explicitly associated in the candidate specifications:** [`edit`](../../mcp/tools/edit.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

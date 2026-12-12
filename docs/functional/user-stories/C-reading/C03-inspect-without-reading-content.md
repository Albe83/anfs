---
id: C03
epic: C
title: "Inspect without reading content"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H6","H9"]
reference_context: "H6,H9"
use_cases: ["UC04","UC10"]
mcp_tools: ["stat"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# C03 — Inspect without reading content

**Priority:** P0 · **Evidence:** O [H6,H9]

## User Story

**As an AI Agent**, I want to know a resource's properties before reading it, so that I can choose an appropriate way to process it.

## Acceptance Criteria

G = Given, W = When, T = Then.

### C03-AC01

- **G** a file is available; **W** I request its properties; **T** I receive at least its resource type, size, and available time-related information without receiving the file bytes.

### C03-AC02

- **G** the format cannot be identified with certainty; **W** I inspect it; **T** uncertainty is explicit and no invented type is assigned.

## Traceability

[Epic C](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC04](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Inspect a resource; [UC10](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Manage metadata

**MCP tools explicitly associated in the candidate specifications:** [`stat`](../../mcp/tools/stat.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

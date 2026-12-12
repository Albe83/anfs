---
id: C04
epic: C
title: "Access non-textual content"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H3","H6"]
reference_context: "H3,H6"
use_cases: ["UC05"]
mcp_tools: ["read"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# C04 — Access non-textual content

**Priority:** P0 · **Evidence:** O [H3,H6]

## User Story

**As an AI Agent**, I want to access images, PDFs, archives, and other binary data, so that I can forward them to the appropriate tool.

## Acceptance Criteria

G = Given, W = When, T = Then.

### C04-AC01

- **G** a PNG is accessible; **W** I request its content; **T** I can obtain the bytes or a usable reference to retrieve them without loss.

### C04-AC02

- **G** my environment cannot interpret a particular format; **W** I attempt to read it as text; **T** I receive an explicit outcome that allows me to select another tool; the original file remains available.

## Traceability

[Epic C](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC05](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Read content

**MCP tools explicitly associated in the candidate specifications:** [`read`](../../mcp/tools/read.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

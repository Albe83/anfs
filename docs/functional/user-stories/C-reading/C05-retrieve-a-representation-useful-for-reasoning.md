---
id: C05
epic: C
title: "Retrieve a representation useful for reasoning"
priority: P1
status: draft
actor: AI Agent
evidence: E
references: ["H3","H6"]
reference_context: "H3,H6 as inspiration"
use_cases: ["UC05"]
mcp_tools: ["read"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# C05 — Retrieve a representation useful for reasoning

**Priority:** P1 · **Evidence:** E [H3,H6 as inspiration]

## User Story

**As an AI Agent**, I want to obtain a textual or visual representation of a document when available, so that I can understand it without always manipulating its original format.

## Acceptance Criteria

G = Given, W = When, T = Then.

### C05-AC01

- **G** a PDF has extracted text available; **W** I request the representation; **T** I can trace it back to the document and, when available, its source page.

### C05-AC02

- **G** a scanned document has not yet been processed; **W** I request the text; **T** I recognize unavailability or incompleteness rather than receiving an invented representation.

## Traceability

[Epic C](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC05](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Read content

**MCP tools explicitly associated in the candidate specifications:** [`read`](../../mcp/tools/read.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

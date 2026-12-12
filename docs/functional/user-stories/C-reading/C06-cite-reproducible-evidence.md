---
id: C06
epic: C
title: "Cite reproducible evidence"
priority: P1
status: draft
actor: AI Agent
evidence: E
references: ["H6","H9"]
reference_context: "H6,H9 as inspiration"
use_cases: ["UC04","UC05"]
mcp_tools: ["stat","grep","search","read"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# C06 — Cite reproducible evidence

**Priority:** P1 · **Evidence:** E [H6,H9 as inspiration]

## User Story

**As an AI Agent**, I want to cite files, positions, and the state of observed content, so that others can verify my conclusions.

## Acceptance Criteria

G = Given, W = When, T = Then.

### C06-AC01

- **G** I have read part of a document; **W** I deliver a reference to the evidence; **T** an authorized subject can identify the file and locate the portion as long as the content is unchanged.

### C06-AC02

- **G** the document subsequently changes; **W** I compare the reference with the current state; **T** I can recognize that the evidence no longer refers to the same content.

## Functional Notes

This does not require retaining or retrieving historical revisions.

## Traceability

[Epic C](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC04](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Inspect a resource; [UC05](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Read content

**MCP tools explicitly associated in the candidate specifications:** [`stat`](../../mcp/tools/stat.md), [`grep`](../../mcp/tools/grep.md), [`search`](../../mcp/tools/search.md), [`read`](../../mcp/tools/read.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

---
id: H05
epic: H
title: "Notice relevant changes"
priority: P2
status: draft
actor: AI Agent
evidence: E
references: []
reference_context: ""
use_cases: ["UC15"]
mcp_tools: ["changes"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# H05 — Notice relevant changes

**Priority:** P2 · **Evidence:** E

## User Story

**As an AI Agent**, I want to be informed or be able to detect when a resource of interest changes, so that I can reassess conclusions that may no longer be valid.

## Acceptance Criteria

G = Given, W = When, T = Then.

### H05-AC01

- **G** I depend on a document and have expressed interest in its changes; **W** the document is updated; **T** I can receive or retrieve an indication of the change and identify the resource.

### H05-AC02

- **G** the event arrives multiple times or late; **W** I process it; **T** I can distinguish a previously observed change from the current state and do not need to automatically treat it as a new assignment.

## Traceability

[Epic H](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC15](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Detect changes

**MCP tools explicitly associated in the candidate specifications:** [`changes`](../../mcp/tools/changes.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

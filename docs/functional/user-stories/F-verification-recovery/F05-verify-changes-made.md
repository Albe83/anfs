---
id: F05
epic: F
title: "Verify changes made"
priority: P1
status: draft
actor: AI Agent
evidence: O
references: ["H1","H4"]
reference_context: "H1,H4"
use_cases: ["UC11"]
mcp_tools: ["stat","read","edit","apply_patch"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# F05 — Verify changes made

**Priority:** P1 · **Evidence:** O [H1,H4]

## User Story

**As an AI Agent**, I want to compare the result of my intervention with the content I observed, so that I can verify that I changed only what was requested.

## Acceptance Criteria

G = Given, W = When, T = Then.

### F05-AC01

- **G** I retain the initial and updated content; **W** I compare them; **T** I can identify the differences and attribute them to the files involved.

### F05-AC02

- **G** part of the content has not been reread or has changed again; **W** I produce a summary; **T** I do not consider verified anything I was unable to observe.

## Functional Notes

The comparison may be performed by the harness or external tools; it does not require a diff or versioning service in ANFS.

## Traceability

[Epic F](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC11](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Verify or recover an operation

**MCP tools explicitly associated in the candidate specifications:** [`stat`](../../mcp/tools/stat.md), [`read`](../../mcp/tools/read.md), [`edit`](../../mcp/tools/edit.md), [`apply_patch`](../../mcp/tools/apply_patch.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

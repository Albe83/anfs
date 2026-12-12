---
id: F04
epic: F
title: "Distinguish errors and limits"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H6","H7"]
reference_context: "H6,H7"
use_cases: ["UC11"]
mcp_tools: ["operation_status"]
supporting_mcp_tools: []
cross_cutting: "Interpretable errors and limits across all applicable tools."
acceptance_criteria_count: 2
---

# F04 — Distinguish errors and limits

**Priority:** P0 · **Evidence:** O [H6,H7]

## User Story

**As an AI Agent**, I want to receive interpretable errors, so that I can choose between retrying, alternative search, correcting the request, or escalating.

## Acceptance Criteria

G = Given, W = When, T = Then.

### F04-AC01

- **G** a resource is absent, an input is invalid, or the service is unavailable; **W** I invoke the operation; **T** I can distinguish the categories within confidentiality rules.

### F04-AC02

- **G** a result or capacity limit is exceeded; **W** I receive the response; **T** the limit is indicated and I do not erroneously infer that the result is complete.

## Traceability

[Epic F](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC11](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Verify or recover an operation

**MCP tools explicitly associated in the candidate specifications:** [`operation_status`](../../mcp/tools/operation_status.md)

**Cross-cutting scope:** Interpretable errors and limits across all applicable tools.

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

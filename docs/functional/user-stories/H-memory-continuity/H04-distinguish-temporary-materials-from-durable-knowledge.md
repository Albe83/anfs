---
id: H04
epic: H
title: "Distinguish temporary materials from durable knowledge"
priority: P1
status: draft
actor: AI Agent
evidence: E
references: []
reference_context: ""
use_cases: ["UC14"]
mcp_tools: ["delete","set_metadata"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# H04 — Distinguish temporary materials from durable knowledge

**Priority:** P1 · **Evidence:** E

## User Story

**As an AI Agent**, I want to identify which resources are provisional and which constitute knowledge to preserve, so that I can manage the workspace in a disciplined manner.

## Acceptance Criteria

G = Given, W = When, T = Then.

### H04-AC01

- **G** a draft and a deliverable are distinguishable by path or metadata; **W** I perform selective cleanup; **T** the deliverable is unaffected.

### H04-AC02

- **G** a resource is subject to a known expiration; **W** I inspect its information; **T** I can recognize the expiration and decide whether to retain its content elsewhere when authorized.

## Functional Notes

Automatic expiration is a candidate capability, not a prerequisite for making the distinction.

## Traceability

[Epic H](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC14](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Store and retrieve memory

**MCP tools explicitly associated in the candidate specifications:** [`delete`](../../mcp/tools/delete.md), [`set_metadata`](../../mcp/tools/set_metadata.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

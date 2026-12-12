---
id: I02
epic: I
title: "Work through different interfaces"
priority: P1
status: draft
actor: AI Agent
evidence: E
references: []
reference_context: ""
use_cases: []
mcp_tools: ["read"]
supporting_mcp_tools: []
cross_cutting: "Cross-interface consistency is a cross-cutting integration requirement, not established by MCP read alone."
acceptance_criteria_count: 2
---

# I02 — Work through different interfaces

**Priority:** P1 · **Evidence:** E

## User Story

**As an AI Agent**, I want to locate the same content regardless of how I access the workspace, so that I can alternate between agentic tools and traditional tools.

## Acceptance Criteria

G = Given, W = When, T = Then.

### I02-AC01

- **G** I save a file through an agentic tool; **W** I read it through a second authorized interface after success; **T** I find the same content or a clearly identifiable newer state.

### I02-AC02

- **G** a second interface modifies the file; **W** I read it through the first; **T** the result is not presented as current if it is stale.

## Traceability

[Epic I](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** Cross-cutting; no individually mapped use case.

**MCP tools explicitly associated in the candidate specifications:** [`read`](../../mcp/tools/read.md)

**Cross-cutting scope:** Cross-interface consistency is a cross-cutting integration requirement, not established by MCP read alone.

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

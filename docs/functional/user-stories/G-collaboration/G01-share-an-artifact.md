---
id: G01
epic: G
title: "Share an artifact"
priority: P1
status: draft
actor: AI Agent
evidence: E
references: ["H3","H5"]
reference_context: "H3,H5 as inspiration"
use_cases: ["UC12"]
mcp_tools: ["copy"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# G01 — Share an artifact

**Priority:** P1 · **Evidence:** E [H3,H5 as inspiration]

## User Story

**As an AI Agent**, I want to deliver a reference to a file accessible to another authorized subject, so that I can avoid duplicating content in conversations.

## Acceptance Criteria

G = Given, W = When, T = Then.

### G01-AC01

- **G** a colleague or subagent has access to a shared workspace; **W** I communicate the reference; **T** they can locate and read the artifact.

### G01-AC02

- **G** a recipient does not have access; **W** they receive the same reference; **T** they do not obtain the content merely by possessing the reference.

## Traceability

[Epic G](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC12](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Share artifacts

**MCP tools explicitly associated in the candidate specifications:** [`copy`](../../mcp/tools/copy.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

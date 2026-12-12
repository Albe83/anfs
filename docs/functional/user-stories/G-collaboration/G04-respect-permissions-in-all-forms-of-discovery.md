---
id: G04
epic: G
title: "Respect permissions in all forms of discovery"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H7"]
reference_context: "H7"
use_cases: []
mcp_tools: []
supporting_mcp_tools: []
cross_cutting: "Authorization across all use cases and tools; no individual association is required."
acceptance_criteria_count: 2
---

# G04 — Respect permissions in all forms of discovery

**Priority:** P0 · **Evidence:** O [H7]

## User Story

**As an AI Agent**, I want the authorized scope to be respected even when I search or follow references, so that I do not use information I am not authorized to know.

## Acceptance Criteria

G = Given, W = When, T = Then.

### G04-AC01

- **G** a confidential file contains a unique term; **W** I search by name, text, meaning, or metadata; **T** I receive no path, excerpt, content, or count that reveals the unauthorized resource.

### G04-AC02

- **G** access is revoked; **W** I make a new request; **T** I obtain no new data through stale search results or previous references, according to the agreed revocation policy.

## Functional Notes

Revocation cannot erase data the agent has already legitimately acquired.

## Traceability

[Epic G](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** Cross-cutting; no individually mapped use case.

**MCP tools explicitly associated in the candidate specifications:** None individually associated.

**Cross-cutting scope:** Authorization across all use cases and tools; no individual association is required.

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

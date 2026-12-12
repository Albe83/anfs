---
id: A02
epic: A
title: "Locate applicable instructions"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H2","H5","H8"]
reference_context: "H2,H5,H8"
use_cases: ["UC02","UC03","UC05"]
mcp_tools: ["list","glob","read"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# A02 — Locate applicable instructions

**Priority:** P0 · **Evidence:** O [H2,H5,H8]

## User Story

**As an AI Agent**, I want to locate documents containing instructions for the project and the specific area in which I operate, so that I can respect conventions and constraints before acting.

## Context

**Situation:** I need to modify a component that has specific rules in addition to general ones.

## Acceptance Criteria

G = Given, W = When, T = Then.

### A02-AC01

- **G** instructions exist at the root and in a subdirectory; **W** I look for instructions relevant to the path; **T** I can locate and read both, together with their respective scopes.

### A02-AC02

- **G** no instruction document is available; **W** I search for it; **T** I can distinguish an absence of results from an inability to perform the search.

## Functional Notes

The harness determines instruction precedence; file content alone does not confer authority.

## Traceability

[Epic A](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC02](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Explore the filesystem; [UC03](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Search content; [UC05](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Read content

**MCP tools explicitly associated in the candidate specifications:** [`list`](../../mcp/tools/list.md), [`glob`](../../mcp/tools/glob.md), [`read`](../../mcp/tools/read.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

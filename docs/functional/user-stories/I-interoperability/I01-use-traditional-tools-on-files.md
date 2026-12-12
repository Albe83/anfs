---
id: I01
epic: I
title: "Use traditional tools on files"
priority: P1
status: draft
actor: AI Agent
evidence: O
references: ["H1","H3","H4","H6"]
reference_context: "H1,H3,H4,H6"
use_cases: []
mcp_tools: ["read"]
supporting_mcp_tools: []
cross_cutting: "Traditional-tool interoperability is a cross-cutting integration requirement, not established by MCP read alone."
acceptance_criteria_count: 2
---

# I01 — Use traditional tools on files

**Priority:** P1 · **Evidence:** O [H1,H3,H4,H6]

## User Story

**As an AI Agent**, I want to make resources available to compilers, interpreters, parsers, and file-based utilities, so that I can use existing tools without reimplementing their functionality.

## Acceptance Criteria

G = Given, W = When, T = Then.

### I01-AC01

- **G** a project contains source files and configurations; **W** I submit it to a tool compatible with the environment; **T** the tool can read authorized files in the expected structure.

### I01-AC02

- **G** the tool produces a persistent result; **W** I save it in the workspace; **T** I can subsequently locate it using ordinary filesystem capabilities.

## Functional Notes

Command execution and the runtime environment are responsibilities of the harness; full compatibility with every application is not assumed.

## Traceability

[Epic I](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** Cross-cutting; no individually mapped use case.

**MCP tools explicitly associated in the candidate specifications:** [`read`](../../mcp/tools/read.md)

**Cross-cutting scope:** Traditional-tool interoperability is a cross-cutting integration requirement, not established by MCP read alone.

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

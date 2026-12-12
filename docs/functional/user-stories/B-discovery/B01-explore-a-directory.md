---
id: B01
epic: B
title: "Explore a directory"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H4","H6","H9"]
reference_context: "H4,H6,H9"
use_cases: ["UC02"]
mcp_tools: ["list"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# B01 — Explore a directory

**Priority:** P0 · **Evidence:** O [H4,H6,H9]

## User Story

**As an AI Agent**, I want to know the immediate children of a directory and distinguish files from subdirectories, so that I can map the project without reading every file.

## Acceptance Criteria

G = Given, W = When, T = Then.

### B01-AC01

- **G** `/project` contains files and subdirectories; **W** I request a non-recursive listing; **T** I receive the visible children without deeper descendants.

### B01-AC02

- **G** a directory is empty; **W** I explore it; **T** I receive an empty list distinguishable from a nonexistent path, subject to access policy.

## Initial phase scope — DM-02

B01-AC01 applies to virtual directory prefixes. B01-AC02 applies to an empty Workspace root in the initial phase; persistence of empty non-root directories is deferred. The original criterion remains unchanged. See [DM-02](../../ANFS-conceptual-domain-model.md#5-logical-namespace-and-directory-representation--dm-02).

## Traceability

[Epic B](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC02](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Explore the filesystem

**MCP tools explicitly associated in the candidate specifications:** [`list`](../../mcp/tools/list.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

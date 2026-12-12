---
id: E01
epic: E
title: "Create and remove directories"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H4","H6"]
reference_context: "H4,H6"
use_cases: ["UC09"]
mcp_tools: ["mkdir","delete"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# E01 — Create and remove directories

**Priority:** P0 · **Evidence:** O [H4,H6]

## User Story

**As an AI Agent**, I want to organize my materials into directories, including empty ones, so that I can separate activities, sources, and results.

## Acceptance Criteria

G = Given, W = When, T = Then.

### E01-AC01

- **G** a new directory path is available; **W** I create it; **T** I can locate it even before adding files.

### E01-AC02

- **G** a directory contains resources; **W** I request non-recursive removal; **T** its children are not implicitly deleted.

## Initial phase scope — DM-02

E01-AC01 is deferred: persistent empty non-root directories are not supported in the initial Git-inspired namespace. File creation implies ancestor prefixes. E01-AC02 remains applicable to virtual subtrees: non-recursive deletion must not implicitly remove descendants. Original P0 priority and criteria are retained for traceability; `mkdir` is a deferred candidate tool. See [DM-02](../../ANFS-conceptual-domain-model.md#5-logical-namespace-and-directory-representation--dm-02).

## Traceability

[Epic E](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC09](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Organize the namespace

**MCP tools explicitly associated in the candidate specifications:** [`mkdir`](../../mcp/tools/mkdir.md), [`delete`](../../mcp/tools/delete.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

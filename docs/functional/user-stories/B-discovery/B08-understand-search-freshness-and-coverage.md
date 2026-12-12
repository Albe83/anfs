---
id: B08
epic: B
title: "Understand search freshness and coverage"
priority: P1
status: draft
actor: AI Agent
evidence: E
references: []
reference_context: ""
use_cases: ["UC03"]
mcp_tools: ["grep","search","changes"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# B08 — Understand search freshness and coverage

**Priority:** P1 · **Evidence:** E

## User Story

**As an AI Agent**, I want to understand whether content search reflects recent changes and which resources are not searchable, so that I do not mistake an absence of results for an absence of information.

## Acceptance Criteria

G = Given, W = When, T = Then.

### B08-AC01

- **G** I have just saved a file; **W** I search for it before it becomes available through content discovery; **T** I can recognize that search may be incomplete and still locate the file by path.

### B08-AC02

- **G** a file cannot be analyzed or is excluded; **W** I search within the relevant scope; **T** coverage is not declared complete if that file was not considered, without disclosing unauthorized resources.

## Traceability

[Epic B](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC03](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Search content

**MCP tools explicitly associated in the candidate specifications:** [`grep`](../../mcp/tools/grep.md), [`search`](../../mcp/tools/search.md), [`changes`](../../mcp/tools/changes.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

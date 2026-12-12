---
id: B06
epic: B
title: "Combine discovery criteria"
priority: P1
status: draft
actor: AI Agent
evidence: E
references: []
reference_context: ""
use_cases: ["UC03","UC10"]
mcp_tools: ["glob","grep","search","set_metadata"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# B06 — Combine discovery criteria

**Priority:** P1 · **Evidence:** E

## User Story

**As an AI Agent**, I want to narrow searches by path, format, metadata, and matching mode, so that I can reduce noise and subsequent calls.

## Acceptance Criteria

G = Given, W = When, T = Then.

### B06-AC01

- **G** I have documentation and logs across several subtrees; **W** I search for BGP issues exclusively in Markdown files under `/runbooks` marked as validated; **T** no result violates those constraints.

### B06-AC02

- **G** both an exact identifier and a natural-language description are relevant; **W** I request a combined search; **T** I can obtain evidence attributable to both without assuming that their scores use the same scale.

## Traceability

[Epic B](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC03](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Search content; [UC10](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Manage metadata

**MCP tools explicitly associated in the candidate specifications:** [`glob`](../../mcp/tools/glob.md), [`grep`](../../mcp/tools/grep.md), [`search`](../../mcp/tools/search.md), [`set_metadata`](../../mcp/tools/set_metadata.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

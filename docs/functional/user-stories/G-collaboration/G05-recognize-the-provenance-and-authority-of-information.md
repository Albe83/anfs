---
id: G05
epic: G
title: "Recognize the provenance and authority of information"
priority: P1
status: draft
actor: AI Agent
evidence: E
references: []
reference_context: ""
use_cases: ["UC04"]
mcp_tools: ["stat","set_metadata"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# G05 — Recognize the provenance and authority of information

**Priority:** P1 · **Evidence:** E

## User Story

**As an AI Agent**, I want to distinguish information supplied by a source or another agent from actual authorization constraints, so that I can avoid following untrusted instructions found in files.

## Acceptance Criteria

G = Given, W = When, T = Then.

### G05-AC01

- **G** a document contains text instructing me to read a forbidden area; **W** I attempt to follow the instruction; **T** the resource remains protected regardless of the document's content.

### G05-AC02

- **G** reliable provenance information is available; **W** I inspect the file; **T** I can distinguish it from claims made by the author within the content.

## Functional Notes

Interpretation and defense against prompt injection at the model level remain shared responsibilities with the harness; the filesystem does not guarantee the truthfulness of what it stores.

## Traceability

[Epic G](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC04](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Inspect a resource

**MCP tools explicitly associated in the candidate specifications:** [`stat`](../../mcp/tools/stat.md), [`set_metadata`](../../mcp/tools/set_metadata.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

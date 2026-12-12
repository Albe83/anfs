---
id: D05
epic: D
title: "Save binary or large artifacts"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H3"]
reference_context: "H3"
use_cases: ["UC06"]
mcp_tools: ["write"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# D05 — Save binary or large artifacts

**Priority:** P0 · **Evidence:** O [H3]

## User Story

**As an AI Agent**, I want to save outputs produced by external tools without converting them into text for the model, so that I can deliver faithful artifacts.

## Acceptance Criteria

G = Given, W = When, T = Then.

### D05-AC01

- **G** a process produces an archive of a supported size; **W** I save it; **T** the content read back is identical to the original, and my conversation does not need to contain every byte.

### D05-AC02

- **G** I exceed a stated limit; **W** I attempt to save; **T** I receive an explicit outcome and no incomplete file is presented as delivered.

## Traceability

[Epic D](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC06](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Create files

**MCP tools explicitly associated in the candidate specifications:** [`write`](../../mcp/tools/write.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

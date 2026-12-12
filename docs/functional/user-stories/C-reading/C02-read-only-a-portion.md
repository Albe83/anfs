---
id: C02
epic: C
title: "Read only a portion"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H6"]
reference_context: "H6"
use_cases: ["UC05"]
mcp_tools: ["read"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 3
---

# C02 — Read only a portion

**Priority:** P0 · **Evidence:** O [H6]

## User Story

**As an AI Agent**, I want to read a textual or binary range without retrieving the entire file, so that I can investigate large content with a limited budget.

## Acceptance Criteria

G = Given, W = When, T = Then.

### C02-AC01

- **G** a log contains 100,000 lines; **W** I request lines 500–550; **T** I receive exactly that range, with numbering or references sufficient to continue.

### C02-AC02

- **G** a binary file exceeds 1 MiB; **W** I request 1024 bytes from a valid offset; **T** I obtain the requested 1024 bytes, not the entire file.

### C02-AC03

- **G** a range extends beyond the end of the file; **W** I read it; **T** I can recognize the end of the content and any portion returned.

## Traceability

[Epic C](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC05](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Read content

**MCP tools explicitly associated in the candidate specifications:** [`read`](../../mcp/tools/read.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

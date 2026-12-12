---
id: F03
epic: F
title: "Recover after a lost response"
priority: P0
status: draft
actor: AI Agent
evidence: E
references: []
reference_context: ""
use_cases: ["UC11"]
mcp_tools: ["write","append","apply_patch","delete","operation_status"]
supporting_mcp_tools: []
cross_cutting: "Idempotency and recovery across applicable mutations."
acceptance_criteria_count: 2
---

# F03 — Recover after a lost response

**Priority:** P0 · **Evidence:** E

## User Story

**As an AI Agent**, I want to ascertain or retry a request with an uncertain outcome, so that I do not duplicate modifications or abandon work that succeeded.

## Acceptance Criteria

G = Given, W = When, T = Then.

### F03-AC01

- **G** a save request is applied but its response is lost; **W** I verify the outcome or repeat the same identifiable operation; **T** I can recognize the already applied result without introducing duplicate effects.

### F03-AC02

- **G** I reuse the same operation identity with a different intent; **W** the request arrives; **T** I receive an explicit conflict.

## Traceability

[Epic F](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC11](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Verify or recover an operation

**MCP tools explicitly associated in the candidate specifications:** [`write`](../../mcp/tools/write.md), [`append`](../../mcp/tools/append.md), [`apply_patch`](../../mcp/tools/apply_patch.md), [`delete`](../../mcp/tools/delete.md), [`operation_status`](../../mcp/tools/operation_status.md)

**Cross-cutting scope:** Idempotency and recovery across applicable mutations.

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

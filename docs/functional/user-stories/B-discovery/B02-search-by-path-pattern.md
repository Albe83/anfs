---
id: B02
epic: B
title: "Search by path pattern"
priority: P0
status: draft
actor: AI Agent
evidence: O
references: ["H4","H6","H9"]
reference_context: "H4,H6,H9"
use_cases: ["UC02"]
mcp_tools: ["glob"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 3
---

# B02 — Search by path pattern

**Priority:** P0 · **Evidence:** O [H4,H6,H9]

## User Story

**As an AI Agent**, I want to locate files matching a known pattern, including recursive patterns, so that I can avoid manually traversing the tree.

## Acceptance Criteria

G = Given, W = When, T = Then.

### B02-AC01

- **G** `/README.md`, `/a/b.md`, and `/a/b.txt` exist; **W** I search for `/**/*.md`; **T** I obtain the first two paths and not the third, once per path.

### B02-AC02

- **G** files exist at different depths; **W** I search for `/*.md`; **T** I receive only Markdown files at the root.

### B02-AC03

- **G** I specify a subtree and a rule for hidden entries; **W** I search; **T** the results respect both constraints.

## Functional Notes

The full pattern syntax (case sensitivity, escaping, classes, alternatives) remains to be agreed; the examples establish the required behavior of `*` and `**`.

## Traceability

[Epic B](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC02](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Explore the filesystem

**MCP tools explicitly associated in the candidate specifications:** [`glob`](../../mcp/tools/glob.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

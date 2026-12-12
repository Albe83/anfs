---
id: G02
epic: G
title: "Work in isolation"
priority: P1
status: draft
actor: AI Agent
evidence: E
references: ["H3","H5"]
reference_context: "H3,H5 as inspiration"
use_cases: ["UC12"]
mcp_tools: ["mkdir","copy"]
supporting_mcp_tools: []
cross_cutting: ""
acceptance_criteria_count: 2
---

# G02 — Work in isolation

**Priority:** P1 · **Evidence:** E [H3,H5 as inspiration]

## User Story

**As an AI Agent**, I want to separate experimental materials from shared ones, so that I can work without compromising others' work.

## Acceptance Criteria

G = Given, W = When, T = Then.

### G02-AC01

- **G** I am assigned a private area and a shared area; **W** I create a file in the private area; **T** it does not become visible to subjects without access.

### G02-AC02

- **G** I complete the experiment; **W** I explicitly publish a result to the shared area; **T** only the published resource acquires the intended visibility.

## Authorization direction — DM-06

Private and shared areas requiring distinct visibility are separate Workspaces in the initial model, not directories with independent ACLs. The authentication system supplies the trusted Principal description, including authorized Workspace identities. Publication into a shared Workspace requires authorized source and destination operations. Native cross-Workspace copy/move remains a candidate extension; existing authorized read/write can support publication where the transfer mechanism permits it. See [DM-06](../../ANFS-conceptual-domain-model.md#8-authorization-direction--dm-06). Original story and acceptance criteria remain unchanged.

## Traceability

[Epic G](README.md) · [User Stories Overview](../../ANFS-user-stories-ai-agent.md) · [Source references](../../ANFS-user-stories-ai-agent.md#11-sources-and-traceability)

**Use cases:** [UC12](../../ANFS-use-case-diagram.md#3-catalog-and-traceability) — Share artifacts

**MCP tools explicitly associated in the candidate specifications:** [`mkdir`](../../mcp/tools/mkdir.md), [`copy`](../../mcp/tools/copy.md)

The tool mapping is informational and does not prescribe an implementation. The user story remains a black-box functional requirement. See the [MCP Tool Overview](../../ANFS-MCP-tool-specification.md) and its validation gaps.

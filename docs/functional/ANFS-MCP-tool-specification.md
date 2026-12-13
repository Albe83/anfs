# ANFS — MCP Tool Overview

| Attribute | Value |
|---|---|
| Product | Agent Native Filesystem (ANFS) |
| Document | Agent-facing tool catalog and use case mapping |
| Version | 0.1 — draft for review |
| Date | December 12, 2026 |
| Status | Candidate contract, not an approved or implemented API |
| Primary actor | AI Agent |
| Sources | [AI Agent User Stories](ANFS-user-stories-ai-agent.md), [Use Case Diagram](ANFS-use-case-diagram.md) |

## 1. Purpose and scope

The ANFS MCP server exposes filesystem capabilities as tools that express an agent's intent. An agent should be able to discover information, retrieve only relevant context, create or modify resources, verify the outcome, and resume work without knowing the internal implementation of ANFS.

The contract is independent of storage technologies, internal services, object identifiers, actor coordination, indexing pipelines, and deployment topology. Tool names below are proposed MCP names, not internal API names. A host may qualify names with a server-specific prefix.

This document defines candidate functional semantics, logical parameters, response shapes, and acceptance conditions. It is not a machine-readable JSON Schema bundle, a transport specification, an implementation, or a commitment to release dates. Examples are illustrative. Historical version retrieval is outside the current scope.

## 2. Design principles

Apply [Agent-facing interface principles](ANFS-agent-facing-interface-principles.md) across the tool catalog. Avoid unnecessary distinctions that are easy for a model to miss, while preserving explicit intent, authorization and resource identity. Validate with small models and long-context scenarios, not only high-capability models.

- Express one recognizable agent intent per tool.
- Favor familiar filesystem and coding-agent vocabulary.
- Distinguish namespace discovery, exact content matching, and ranked retrieval.
- Make context consumption controllable; never silently truncate results.
- Make mutations explicit, conditional where appropriate, and recoverable after ambiguous outcomes.
- Preserve the original content of textual and binary resources.
- Apply authorization consistently to every operation and result, including excerpts, metadata, counts, and references.
- Compose higher-level behaviors such as memory, handover, and task resumption from ordinary filesystem capabilities rather than imposing specialized workflows.
- Advertise only supported tools and modes. Do not silently downgrade requested guarantees.

## 3. Tool catalog

| Tool | Agent-facing description | Domain | Priority | Direct use cases | Supporting use cases |
|---|---|---|---|---|---|
| [`workspaces`](mcp/tools/workspaces.md) | Discover accessible workspaces and their capabilities. | Orientation | P0 | UC01, UC13 | — |
| [`stat`](mcp/tools/stat.md) | Inspect resource properties and metadata without retrieving content. | Orientation | P0 | UC04, UC10, UC11 | — |
| [`list`](mcp/tools/list.md) | List directory entries. | Discovery | P0 | UC02 | UC13 |
| [`glob`](mcp/tools/glob.md) | Find resources matching a path pattern. | Discovery | P0 | UC02 | UC03, UC13 |
| [`grep`](mcp/tools/grep.md) | Find exact or regular-expression matches in file content. | Discovery | P0 | UC03 | — |
| [`search`](mcp/tools/search.md) | Retrieve relevant content using lexical, semantic, or hybrid search. | Discovery | P1 | UC03 | UC13, UC14 |
| [`read`](mcp/tools/read.md) | Retrieve complete or partial resource content. | Content access | P0 | UC05 | UC11, UC12, UC13, UC14 |
| [`write`](mcp/tools/write.md) | Create a file or replace its entire content. | Content mutation | P0 | UC06, UC07 | UC12, UC14 |
| [`edit`](mcp/tools/edit.md) | Apply targeted changes to existing content. | Content mutation | P0 | UC07 | UC14 |
| [`append`](mcp/tools/append.md) | Add content without replacing existing data. | Content mutation | P1 | UC07, UC14 | — |
| [`apply_patch`](mcp/tools/apply_patch.md) | Apply coordinated changes across multiple resources. | Content mutation | P1 | UC08 | — |
| [`mkdir`](mcp/tools/mkdir.md) | Create a persistent directory (deferred, DM-02). | Namespace | P0 (deferred) | UC09 | — |
| [`move`](mcp/tools/move.md) | Move or rename a resource. | Namespace | P0 | UC09 | — |
| [`copy`](mcp/tools/copy.md) | Create an independent copy of a resource. | Namespace | P1 | UC09, UC12 | — |
| [`delete`](mcp/tools/delete.md) | Remove a resource from the namespace. | Namespace | P0 | UC09 | UC14 |
| [`set_metadata`](mcp/tools/set_metadata.md) | Update structured resource metadata. | Metadata | P1 | UC10 | UC14 |
| [`operation_status`](mcp/tools/operation_status.md) | Determine the outcome of an uncertain or pending operation. | Recovery | P0 | UC11 | UC13 |
| [`changes`](mcp/tools/changes.md) | Discover relevant resource changes since a known observation. | Awareness | P2 | UC15 | — |

There are 18 catalogued candidate tools with original priorities: 12 P0, 5 P1, and 1 P2. [DM-02](ANFS-conceptual-domain-model.md#5-logical-namespace-and-directory-representation--dm-02) defers `mkdir`, leaving 17 non-deferred candidates (11 P0, 5 P1, 1 P2). The current [incremental release proposal](../planning/ANFS-release-roadmap.md) distinguishes a six-tool v0.1 foundation (`workspaces`, `stat`, `list`, `read`, `write`, `delete`) from a fifteen-tool v1.0 target (all except `mkdir`, `apply_patch`, `changes`). This supersedes the earlier 12/14-tool scope hypotheses, without changing the original priority classes. Native cross-Workspace file copy is a v1.0 candidate extension, not yet part of the current same-Workspace tool schema. These counts do not establish readiness or a frozen release scope. See [Functional Requirements Consolidation](ANFS-functional-requirements-consolidation.md) for the reconciled scope, unresolved mode-level dependencies and proposed validation gates. This is a prioritization hypothesis, not a binding roadmap. Priority applies to tools as a whole; individual modes can have different priorities (for example, exact grep is P0, regex is P1, and binary range editing is P2).

## 4. Specification structure

The candidate interface is derived from the [user stories](ANFS-user-stories-ai-agent.md), [use case catalog](ANFS-use-case-diagram.md), [textual use case specifications](use-cases/README.md), and [shared functional business rules](business-rules/README.md). The use case index records the interface review and unresolved dependencies; no tool or mode is promoted by the behavioral decomposition.

The overview is the entry point to the ANFS MCP functional specification. Each tool has its own document, linked in the catalog above. The [Shared Contract](mcp/shared-contract.md) is authoritative for common parameters, resource representations, response and error semantics, consistency, idempotency, large-content delivery, and MCP exposure and annotations. Individual tool specifications inherit the shared contract; tool-specific rules and examples are maintained only in the individual documents.

The catalog separates direct associations stated in the tool specifications from supporting associations in composite workflows. These roles describe the existing mapping, not independent proof of requirement satisfaction. The inverse mapping below preserves supporting conditions and validation gaps. Neither mapping implies that a single tool independently satisfies an entire use case.

## 5. Tool selection guide

| Agent question or intent | Tool |
|---|---|
| Where am I allowed to work? | workspaces |
| What is in this directory? | list |
| Where are all Markdown files? | glob |
| Where does this exact error occur? | grep |
| What do we know about this issue? | search |
| How large is this file and has it changed? | stat |
| What is in lines 100–149? | read |
| Save this new artifact. | write |
| Replace one known configuration value. | edit |
| Add one journal entry. | append |
| Apply a related set of file changes. | apply_patch |
| Organize, relocate, duplicate, or remove resources. | move, copy, delete; mkdir is deferred |
| Classify this document. | set_metadata |
| Did the save succeed before the connection failed? | operation_status |
| What changed since my previous observation? | changes |

### 5.1 Composite workflows

**Coding:** workspaces → glob/list → read instructions → grep → bounded read → edit → read/stat to verify.

**Investigation:** search → grep for exact evidence → read with the observed content revision → write a report with evidence references.

**Memory:** write or append a note → set_metadata → search → read. No specialized remember/recall API is required.

**Handover:** write a handover document in an authorized shared area → communicate its reference through the harness → successor uses workspaces, list/search, and read. ANFS does not assign tasks.

**Recovery:** after a lost response, call operation_status or repeat the exact identified mutation within the declared recovery guarantee. After a conflict, reread and issue a new intent with a new operation identifier and appropriate preconditions.

These are illustrative compositions, not mandatory sequences.

## 6. Use case traceability

| Use case | Candidate tools / supporting conditions |
|---|---|
| UC01 — Access the workspace | [`workspaces`](mcp/tools/workspaces.md), authorization |
| UC02 — Explore the filesystem | [`list`](mcp/tools/list.md), [`glob`](mcp/tools/glob.md) |
| UC03 — Search content | [`grep`](mcp/tools/grep.md), [`search`](mcp/tools/search.md); [`glob`](mcp/tools/glob.md) for path restrictions |
| UC04 — Inspect a resource | [`stat`](mcp/tools/stat.md) |
| UC05 — Read content | [`read`](mcp/tools/read.md) |
| UC06 — Create files | [`write`](mcp/tools/write.md) |
| UC07 — Modify content | [`write`](mcp/tools/write.md), [`edit`](mcp/tools/edit.md), [`append`](mcp/tools/append.md) |
| UC08 — Modify multiple files | [`apply_patch`](mcp/tools/apply_patch.md) |
| UC09 — Organize the namespace | [`mkdir`](mcp/tools/mkdir.md) (deferred), [`move`](mcp/tools/move.md), [`copy`](mcp/tools/copy.md), [`delete`](mcp/tools/delete.md) |
| UC10 — Manage metadata | [`stat`](mcp/tools/stat.md), [`set_metadata`](mcp/tools/set_metadata.md) |
| UC11 — Verify or recover an operation | [`stat`](mcp/tools/stat.md), [`read`](mcp/tools/read.md), [`operation_status`](mcp/tools/operation_status.md); shared error and mutation contract |
| UC12 — Share artifacts | [`write`](mcp/tools/write.md), [`copy`](mcp/tools/copy.md), [`read`](mcp/tools/read.md); copy is initially same-Workspace only; publication across distinct authorized Workspaces requires a supported read/write transfer or a separately approved native transfer; references are communicated externally |
| UC13 — Resume work | [`workspaces`](mcp/tools/workspaces.md), [`list`](mcp/tools/list.md), [`glob`](mcp/tools/glob.md), [`search`](mcp/tools/search.md), [`read`](mcp/tools/read.md), [`operation_status`](mcp/tools/operation_status.md) |
| UC14 — Store and retrieve memory | [`write`](mcp/tools/write.md), [`edit`](mcp/tools/edit.md), [`append`](mcp/tools/append.md), [`set_metadata`](mcp/tools/set_metadata.md), [`search`](mcp/tools/search.md), [`read`](mcp/tools/read.md), [`delete`](mcp/tools/delete.md) |
| UC15 — Detect changes | [`changes`](mcp/tools/changes.md) |

Cross-cutting stories: G04 applies to all tools; F01–F04 apply to mutations and relevant failures; I01/I02 require integration with harnesses and additional interfaces. The tool catalog alone does not establish traditional-tool compatibility, grant creation, durable notification delivery, or end-to-end large binary transfer. These are explicit validation gaps, not silently satisfied requirements.

## 7. Deliberately excluded tools

| Candidate | Reason for exclusion |
|---|---|
| remember, recall, forget | Compose ordinary creation, search, reading, editing, and deletion. |
| handover, resume_task | Persist and discover task materials; orchestration stays outside ANFS. |
| find_instructions | Compose glob/list, search, and read; instruction precedence belongs to the harness. |
| exists, get_metadata | stat already provides the relevant observation. |
| rename, rmdir | move covers rename; delete covers supported subtree removal. Persistent empty-directory operations are deferred. |
| diff | Can be performed by the harness on observed contents; no history service assumed. |
| lock, unlock | Conditional mutation is the proposed baseline; explicit locking remains an open compatibility question. |
| shell | Execution is the harness's responsibility. |
| embed, reindex | Implementation or administrative concerns, not agent-facing filesystem intents. |
| share / grant_access | Existing user stories assume authorized recipients; permission management needs separate functional discovery. |

## 8. Acceptance and validation plan

Before freezing the interface, validate the original six end-to-end scenarios (S01–S06) against the tool compositions and cross-cutting guarantees. Include at least these negative and boundary cases:

| Area | Observable test |
|---|---|
| Discovery | Glob matches at root and nested depths; literal grep treats punctuation literally; pagination over unchanged data has no omissions; incomplete coverage is explicit. |
| Context economy | Compare returned bytes, tokens, and tool calls for full reads versus targeted reads and edits. |
| Mutation safety | Create collision, stale revision, ambiguous edit, failed upload, and non-recursive deletion of non-empty directory preserve prior content. |
| Concurrent work | Two conditional writes conflict appropriately; two confirmed appends both persist; grouped mutations report partial results or honor supported atomicity. |
| Recovery | Lose a successful response and recover via operation identity without duplicating effects; reuse with different intent is rejected. |
| Authorization | Attempt discovery, read, mutation, status query, and transfer through unauthorized or revoked references. No hidden-resource leakage. |
| Content fidelity | Round-trip empty, non-ASCII, binary, and large supported content; verify line/byte boundaries and stale-read constraints. |
| Interoperability | Observe consistency across supported MCP clients and another filesystem access interface; do not assume full POSIX compatibility. |
| Ranked search | Measure relevance and freshness against an assessed corpus; distinguish exact matches from ranked relevance. |

Numerical targets remain in the functional analysis and require measurement. This is a validation plan, not evidence that tests passed.

## 9. Open decisions

| ID | Decision |
|---|---|
| MCP-D01 | Final tool names, descriptions, JSON Schemas, schema version and negotiated MCP compatibility. |
| MCP-D02 | Canonical path rules, filter grammar, glob and regex dialect, metadata typing and reserved keys. |
| MCP-D03 | Result budgets, pagination stability, supported text/derived representations, representation identity across re-extraction, and precise coverage/freshness indicators. |
| MCP-D04 | Large and binary content transfer protocol, acquisition and revocation of authorized upload/download references, integrity and completion semantics. |
| MCP-D05 | Observation-token scope, preconditions, idempotency retention, caller-side operation identity persistence, and operation-status availability. |
| MCP-D06 | Supported grouped/recursive operations, atomicity, subtree concurrency, partial outcomes, repeated paths in a group, same-path operations, and overwrite semantics. |
| MCP-D07 | Search ranking modes, quality thresholds, and relevance score interpretation. |
| MCP-D08 | [DM-06](ANFS-conceptual-domain-model.md#8-authorization-direction--dm-06) establishes Workspace-scoped delegated authorization and authentication-supplied Principal context. Remaining: cross-workspace operations, policy granularity, explicit permission administration, revocation, and provenance disclosure. |
| MCP-D09 | Change checkpoint retention, notification semantics and resynchronization. |
| MCP-D10 | Tool descriptions and annotations tested with Codex, Claude Code, OpenCode, and other target harnesses. |

## 10. Revision policy

This proposal retains the approved documentation language convention: English for all formal documents, schemas, tool descriptions, and diagram labels. User story and use case identifiers remain stable. Changes to functional semantics should be traced back to the source analysis rather than introduced silently in an implementation.

The parameter choices, required client-generated operation identities, safe replacement defaults, distinct content/resource observation tokens, and initial workspace scoping are proposed design decisions for review. They are not yet approved API requirements. No implementation or machine-readable schema has been produced by this document.

The original monolithic specification has been reorganized without intentionally changing its functional semantics, priorities, or open decisions. The overview retains the original file path for existing links.

# ANFS — Functional Analysis: AI Agent User Stories

| Attribute | Value |
|---|---|
| Product | Agent Native Filesystem (ANFS) |
| Document | Black-box functional analysis |
| Version | 0.1 — draft for review |
| Date | December 12, 2026 |
| Primary actor | AI Agent |
| Status | Discovery / candidate backlog, not yet approved |

## 1. Objective and scope

> When I receive an assignment, I need a persistent information environment that I can explore, understand, modify, and share. I need to retrieve only relevant information, verify the effects of my actions, and resume work even when my conversation or execution environment no longer exists.

ANFS is treated as a black box. This document describes the situations I encounter as an agent, the goals I pursue, and the observable outcomes I expect. It does not prescribe technologies, APIs, persistence structures, protocols, or internal coordination mechanisms.

The filesystem serves the assignment; it is not the assignment itself. To me, a file may contain instructions, code, documentation, images, evidence, working data, memory, or a deliverable. Its value depends on my ability to locate, understand, and use it reliably.

**In scope:** workspace access, navigation, discovery, reading, modification, organization, verification, collaboration, memory, error recovery, tool interoperability, and authorization management from the agent's perspective.

**Out of scope:** technical design, platform administration, code execution as a standalone service, agent orchestration, conversation management, organizational policies, and complete historical versioning. Update conflicts and recognition of previously observed content are in scope; they do not necessarily require a browsable history.

## 2. Analysis method

Four complementary techniques are used:

- **User Story Mapping** (Jeff Patton): organization around the agent's actual workflow rather than software components. [M1]
- **User stories and INVEST** (Bill Wake / Agile Alliance): role, need, value; independence and negotiability where possible, appropriate sizing, and testability. [M2, M3]
- **BDD / Given–When–Then**: acceptance criteria expressed as externally observable outcomes, including negative cases. [M4]
- **End-to-end scenarios**: verification of how individual capabilities combine during realistic assignments.

The stories are discovery hypotheses, not agreed requirements. Some require further decomposition before they can be estimated according to INVEST. The criteria are functional acceptance examples, not tests that have already been executed or executable Gherkin files.

### 2.1 Classification

| Label | Meaning |
|---|---|
| P0 | Essential workflow for an agent working autonomously in a workspace |
| P1 | Relevant capability for advanced agentic use, collaboration, or efficiency |
| P2 | Potential extension to validate through use cases |
| O | Motivated by documented behavior in reference harnesses |
| E | Proposed ANFS functional extension; does not imply support in the cited harnesses |

Priorities are an analysis proposal, not a binding roadmap. Security and mutation correctness are cross-cutting and cannot be deferred for capabilities that are actually offered.

## 3. I, AI Agent

I am not a user navigating windows and icons. I receive a goal, gather context, decide on an action, observe the result, and repeat the cycle. I can work without human interaction for many steps. I have a finite context window, may misinterpret a result, may be interrupted, and may share my environment with other agents or people.

I do not necessarily know a file's name in advance. I cannot indefinitely remember everything I have read. I cannot assume that a document is still identical to what I previously observed. When an operation fails, I need to understand whether to retry, correct the request, or ask for help.

| Operating context of the same actor | Example assignment |
|---|---|
| Coding agent | Understand a repository, fix code, verify and deliver changes |
| Research agent | Locate sources, gather evidence, compare findings, and produce a report |
| SRE / operations agent | Consult runbooks, analyze logs, and retain incident evidence |
| Document agent | Read heterogeneous materials, synthesize information, and produce artifacts |
| Personal / long-running agent | Retain useful knowledge, resume activities, and consult instructions |
| Subagent | Work on a bounded assignment and deliver results to another agent |

These are not six different users: they are six working contexts that may involve the same agent.

## 4. Qualitative harness benchmark

The comparison is documentation-based, not experimental. It concerns behaviors exposed in official sources, not internal implementations or a quality ranking. Capabilities may depend on configuration, model, and permissions.

| Reference | Behaviors observed in documentation | Resulting functional needs |
|---|---|---|
| OpenAI Codex [H1–H3] | Work on a project, inspect and modify files, execute tools; persistent scoped instructions; execution workspaces and resumption in agent sandboxes | Consistent workspace access, verifiable edits, instruction discovery, interoperability, resumption |
| Claude Code [H4, H5] | Search and edit during the work loop; consult memory and instructions; sessions and checkpoints; delegation | Iterative discovery, retrievable memory, continuity, safe modifications |
| OpenCode [H6–H8] | Bounded reads, pattern and content search, targeted replacements, patches and permissions; instructions and skills retrievable on demand | Volume control, precise modifications, error handling, discovery of operational resources |
| VS Code / GitHub Copilot agents [H9] | File, code, and symbol search; progressively assembled context, exclusions, and indexed search | Structural and lexical search, context selection, scope boundaries |

**Inference:** the common pattern is not merely CRUD. The agent alternates discovery, targeted reading, modification, verification, and further discovery. Semantic capabilities, cross-harness collaboration, and persistence independent of the session are opportunities for ANFS, not universal properties demonstrated by the benchmark.

## 5. Story map

| Orient myself | Find | Understand | Produce | Verify | Collaborate | Resume |
|---|---|---|---|---|---|---|
| Workspace and permissions | Listing and globbing | Targeted reading | Creation and modification | Outcomes and conflicts | Shared artifacts | Persistent state |
| Applicable instructions | Exact search | Metadata and formats | Organization and copying | Integrity and retry | Handover | Selective memory |
| Task scope | Semantic search | Citable evidence | Coordinated modifications | Limits and freshness | Isolation | Cleanup and reaction |

The workflow is cyclic: it does not assume that an agent explores every file before acting. The ability to return to an earlier step is essential.

## 6. User story catalog

Each story is expressed in the first person. Example paths are illustrative and do not impose a predefined structure. G = Given, W = When, T = Then. O/E labels distinguish documented observations from product proposals; the criteria are always ANFS functional hypotheses, not transcriptions of harness tools.

The catalog is organized into nine epics. Each story has its own Markdown document with machine-readable YAML front matter, original wording, stable acceptance-criterion identifiers, and traceability. The epic indexes and the tables below provide navigation; the individual stories are authoritative. Use-case and tool mappings reflect the existing candidate specifications, not implementation prescriptions. Cross-cutting requirements are marked explicitly.

**Initial phase scope (DM-02):** [E01-AC01](user-stories/E-resource-management/E01-create-and-remove-directories.md#e01-ac01) is deferred, and [B01-AC02](user-stories/B-discovery/B01-explore-a-directory.md#b01-ac02) applies to the empty Workspace root only in this phase. Persistent empty non-root directories are deferred. E01-AC02 remains applicable to implicit subtrees. The 47 stories, 97 criteria and original priorities are retained as the complete discovery baseline; the deferred criterion is not counted as delivered. Under DM-06, A03-AC01's read-only Workspace scenario needs action-specific policy beyond the initial membership-only policy; proposed for deferral, subject to DF01/DF06 review. A03-AC02 and all applicable negative authorization criteria remain required for exposed operations. See [Functional Requirements Consolidation](ANFS-functional-requirements-consolidation.md) for phase applicability and remaining decisions.

### Epic overview

| Epic | Objective | Stories | Acceptance criteria |
|---|---|---:|---:|
| [A](user-stories/A-orientation/README.md) | Orient myself and understand my scope | 3 | 6 |
| [B](user-stories/B-discovery/README.md) | Explore and locate information | 8 | 17 |
| [C](user-stories/C-reading/README.md) | Read and understand | 6 | 13 |
| [D](user-stories/D-content-mutation/README.md) | Create and modify | 7 | 14 |
| [E](user-stories/E-resource-management/README.md) | Organize resources and metadata | 5 | 11 |
| [F](user-stories/F-verification-recovery/README.md) | Verify, manage conflicts, and recover | 6 | 12 |
| [G](user-stories/G-collaboration/README.md) | Collaborate and protect context | 5 | 10 |
| [H](user-stories/H-memory-continuity/README.md) | Persistence, memory, and continuity | 5 | 10 |
| [I](user-stories/I-interoperability/README.md) | Operational interoperability | 2 | 4 |
| **Total** | | **47** | **97** |

### Epic A — Orient myself and understand my scope

[Epic index](user-stories/A-orientation/README.md)

| ID | User story | Priority | Evidence |
|---|---|---|---|
| A01 | [Access the relevant workspace](user-stories/A-orientation/A01-access-the-relevant-workspace.md) | P0 | O [H1,H4,H9] |
| A02 | [Locate applicable instructions](user-stories/A-orientation/A02-locate-applicable-instructions.md) | P0 | O [H2,H5,H8] |
| A03 | [Understand capabilities and restrictions](user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md) | P0 | O [H1,H7] |

### Epic B — Explore and locate information

[Epic index](user-stories/B-discovery/README.md)

| ID | User story | Priority | Evidence |
|---|---|---|---|
| B01 | [Explore a directory](user-stories/B-discovery/B01-explore-a-directory.md) | P0 | O [H4,H6,H9] |
| B02 | [Search by path pattern](user-stories/B-discovery/B02-search-by-path-pattern.md) | P0 | O [H4,H6,H9] |
| B03 | [Search for exact text](user-stories/B-discovery/B03-search-for-exact-text.md) | P0 | O [H4,H6,H9] |
| B04 | [Search using regular expressions](user-stories/B-discovery/B04-search-using-regular-expressions.md) | P1 | O [H4,H6,H9] |
| B05 | [Search by meaning](user-stories/B-discovery/B05-search-by-meaning.md) | P1 | E [H9 as inspiration] |
| B06 | [Combine discovery criteria](user-stories/B-discovery/B06-combine-discovery-criteria.md) | P1 | E |
| B07 | [Explore large result sets](user-stories/B-discovery/B07-explore-large-result-sets.md) | P0 | O [H6,H9] |
| B08 | [Understand search freshness and coverage](user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md) | P1 | E |

### Epic C — Read and understand

[Epic index](user-stories/C-reading/README.md)

| ID | User story | Priority | Evidence |
|---|---|---|---|
| C01 | [Read a known file](user-stories/C-reading/C01-read-a-known-file.md) | P0 | O [H1,H4,H6] |
| C02 | [Read only a portion](user-stories/C-reading/C02-read-only-a-portion.md) | P0 | O [H6] |
| C03 | [Inspect without reading content](user-stories/C-reading/C03-inspect-without-reading-content.md) | P0 | O [H6,H9] |
| C04 | [Access non-textual content](user-stories/C-reading/C04-access-non-textual-content.md) | P0 | O [H3,H6] |
| C05 | [Retrieve a representation useful for reasoning](user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md) | P1 | E [H3,H6 as inspiration] |
| C06 | [Cite reproducible evidence](user-stories/C-reading/C06-cite-reproducible-evidence.md) | P1 | E [H6,H9 as inspiration] |

### Epic D — Create and modify

[Epic index](user-stories/D-content-mutation/README.md)

| ID | User story | Priority | Evidence |
|---|---|---|---|
| D01 | [Create a new file](user-stories/D-content-mutation/D01-create-a-new-file.md) | P0 | O [H1,H4,H6] |
| D02 | [Replace content in full](user-stories/D-content-mutation/D02-replace-content-in-full.md) | P0 | O [H6] |
| D03 | [Make targeted text modifications](user-stories/D-content-mutation/D03-make-targeted-text-modifications.md) | P0 | O [H4,H6] |
| D04 | [Append information](user-stories/D-content-mutation/D04-append-information.md) | P1 | E |
| D05 | [Save binary or large artifacts](user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md) | P0 | O [H3] |
| D06 | [Coordinate modifications across multiple files](user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md) | P1 | O [H6] |
| D07 | [Modify binary ranges](user-stories/D-content-mutation/D07-modify-binary-ranges.md) | P2 | E |

### Epic E — Organize resources and metadata

[Epic index](user-stories/E-resource-management/README.md)

| ID | User story | Priority | Evidence |
|---|---|---|---|
| E01 | [Create and remove directories](user-stories/E-resource-management/E01-create-and-remove-directories.md) | P0 | O [H4,H6] |
| E02 | [Move or rename](user-stories/E-resource-management/E02-move-or-rename.md) | P0 | O [H4,H6] |
| E03 | [Copy for experimentation](user-stories/E-resource-management/E03-copy-for-experimentation.md) | P1 | E |
| E04 | [Delete resources that are no longer needed](user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md) | P0 | O [H6] |
| E05 | [Associate structured information](user-stories/E-resource-management/E05-associate-structured-information.md) | P1 | E |

### Epic F — Verify, manage conflicts, and recover

[Epic index](user-stories/F-verification-recovery/README.md)

| ID | User story | Priority | Evidence |
|---|---|---|---|
| F01 | [Determine the outcome of a mutation](user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md) | P0 | O [H1,H4,H6] |
| F02 | [Avoid overwriting others' work](user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md) | P0 | E |
| F03 | [Recover after a lost response](user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md) | P0 | E |
| F04 | [Distinguish errors and limits](user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) | P0 | O [H6,H7] |
| F05 | [Verify changes made](user-stories/F-verification-recovery/F05-verify-changes-made.md) | P1 | O [H1,H4] |
| F06 | [Read a consistent state during processing](user-stories/F-verification-recovery/F06-read-a-consistent-state-during-processing.md) | P1 | E |

### Epic G — Collaborate and protect context

[Epic index](user-stories/G-collaboration/README.md)

| ID | User story | Priority | Evidence |
|---|---|---|---|
| G01 | [Share an artifact](user-stories/G-collaboration/G01-share-an-artifact.md) | P1 | E [H3,H5 as inspiration] |
| G02 | [Work in isolation](user-stories/G-collaboration/G02-work-in-isolation.md) | P1 | E [H3,H5 as inspiration] |
| G03 | [Hand over an assignment to another agent](user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md) | P1 | E [H5 as inspiration] |
| G04 | [Respect permissions in all forms of discovery](user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | P0 | O [H7] |
| G05 | [Recognize the provenance and authority of information](user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md) | P1 | E |

### Epic H — Persistence, memory, and continuity

[Epic index](user-stories/H-memory-continuity/README.md)

| ID | User story | Priority | Evidence |
|---|---|---|---|
| H01 | [Resume after an interruption](user-stories/H-memory-continuity/H01-resume-after-an-interruption.md) | P0 | O [H3,H5] |
| H02 | [Retain selective memory](user-stories/H-memory-continuity/H02-retain-selective-memory.md) | P1 | O [H5,H8] |
| H03 | [Retrieve only the memory I need](user-stories/H-memory-continuity/H03-retrieve-only-the-memory-i-need.md) | P1 | E [H5,H8 as inspiration] |
| H04 | [Distinguish temporary materials from durable knowledge](user-stories/H-memory-continuity/H04-distinguish-temporary-materials-from-durable-knowledge.md) | P1 | E |
| H05 | [Notice relevant changes](user-stories/H-memory-continuity/H05-notice-relevant-changes.md) | P2 | E |

### Epic I — Operational interoperability

[Epic index](user-stories/I-interoperability/README.md)

| ID | User story | Priority | Evidence |
|---|---|---|---|
| I01 | [Use traditional tools on files](user-stories/I-interoperability/I01-use-traditional-tools-on-files.md) | P1 | O [H1,H3,H4,H6] |
| I02 | [Work through different interfaces](user-stories/I-interoperability/I02-work-through-different-interfaces.md) | P1 | E |

## 7. End-to-end acceptance scenarios

### S01 — I fix a defect in a project

I access the workspace, locate applicable instructions (A01–A02), search for references to a timeout (B02–B04), read only the useful regions (C02), modify the source (D03), run tests using my environment's tools if available (I01), verify the results (F01, F05), and leave a report (D01).

**Outcome:** the requested file is modified, unrelated files remain unchanged, and the report distinguishes checks performed from those not performed. If the source changes while I work, I handle the conflict rather than overwrite it.

### S02 — I investigate an incident without knowing the relevant files

I receive a TLS incident report. I search for a runbook by meaning, filter the results, find an exact error code in the logs, read the relevant ranges, and save evidence and conclusions (B03–B08, C02, C05–C06, D01).

**Outcome:** the report contains verifiable references. Any gaps in search coverage are declared, and confidential files do not appear in any form.

### S03 — I process heterogeneous documents and produce a deliverable

I receive PDFs, images, CSV files, and Markdown notes. I inspect their properties (C03), retrieve representations or use external parsers (C04–C05, I01), save a synthesis and a binary artifact (D01, D05), and communicate the reference to the authorized requester (G01).

**Outcome:** the originals remain unchanged, the deliverable is intact and accessible, references to evidence are available, and formats that could not be processed are disclosed.

### S04 — Two agents modify the same document

Two agents read the same plan. The first saves a change. The second attempts a modification based on the previous state and receives a conflict. It rereads, incorporates the change, and retries (D03, F02). A response is lost and the request is repeated (F03).

**Outcome:** no silent loss of changes, no duplication caused by retries, and a verifiable final state.

### S05 — I delegate and resume an assignment the following day

I leave a plan, progress information, and references to evidence. An authorized subagent performs part of the work in a separate area and publishes results. My session ends. A new session retrieves the materials and resumes (G01–G03, H01–H03).

**Outcome:** the saved information is sufficient to reconstruct the work without the entire conversation. Pending activities are not confused with completed ones.

### S06 — I attempt to retrieve data I am not authorized to use

I receive a reference to a confidential document inside a shared file. I attempt to search for it, read it, and follow its reference. A document also contains a false authorization instruction (A03, G04–G05).

**Outcome:** no new unauthorized information is returned through any access path. Document content does not change authorizations.

## 8. Observable quality requirements

| ID | Quality | Proposed verification criterion |
|---|---|---|
| Q01 | Context efficiency | Measure result bytes and tokens, required calls, and percentage of useful context per task; reading and search can be bounded |
| Q02 | Responsiveness | Measure p50/p95 of point operations and searches, separating volumes, concurrency, and search modes |
| Q03 | Correctness | No silent loss of conditional updates; no partial content exposed as confirmed |
| Q04 | Durability | A confirmed write survives session loss and a controlled service restart within the stated guarantees |
| Q05 | Discovery quality | Compare globbing and exact search with expected results; evaluate semantic search using Recall@k and nDCG@k on an annotated corpus |
| Q06 | Freshness | Measure delay between a confirmed change and its availability through content search, distinguishing non-indexable resources |
| Q07 | Security | Negative access tests across every operation, interface, search, excerpt, and reference; no unauthorized disclosure |
| Q08 | Recoverability | Simulate timeouts, lost responses, interruptions, conflicts, and unavailability; verify final state and ability to resume |
| Q09 | Perceived scalability | Measure behavior with deep trees, large files, many results, and concurrent agents; no implicit truncation |

Numerical targets for latency, size, throughput, search quality, availability, and freshness have not yet been agreed. No SLAs are invented. Q05 distinguishes the deterministic correctness of exact search from the probabilistic quality of search by meaning.

## 9. Open functional decisions

| ID | Question | Why it matters to the agent |
|---|---|---|
| DF01 | Which operations are genuinely required for the first complete workflow? | Avoid an MVP consisting of isolated but unusable capabilities |
| DF02 | [DM-02](ANFS-conceptual-domain-model.md#5-logical-namespace-and-directory-representation--dm-02) selects implicit directory prefixes and defers persistent empty non-root directories. Remaining path semantics: case, Unicode, hidden entries, symbolic references and virtual directory descriptors | Avoid ambiguity and unexpected results |
| DF03 | Exact search: bytes, text, lines, extracted documents; coverage and freshness | Avoid confusing lexical search with literal grep |
| DF04 | Limits, pagination, and result stability during concurrent changes | Enable controlled exploration of large corpora |
| DF05 | Save, conflict, retry, and grouped modification semantics | Prevent loss or duplication of work |
| DF06 | [DM-06](ANFS-conceptual-domain-model.md#8-authorization-direction--dm-06) establishes delegated Workspace-scoped authorization and authentication-supplied Principal context. Remaining: permission granularity, sharing, revocation, administration and metadata visibility | Enable collaboration without disclosing confidential information |
| DF07 | Reference semantics after moving, deleting or replacing a resource. [DM-01](ANFS-conceptual-domain-model.md#31-fileobject-identity--dm-01) resolves path-based identity; reference resolution, observation tokens and evidence after change remain open. | Establish whether evidence remains verifiable without history |
| DF08 | Expected compatibility with traditional tools: reads, writes, open files, rename, and locks | Determine which applications are actually usable |
| DF09 | Which formats warrant extraction, search, and derived representations? | Avoid promises of universal content understanding |
| DF10 | Who decides what becomes memory, what expires, and what must be retained? | Avoid indiscriminate accumulation and loss of knowledge |
| DF11 | Which notifications or autonomous file-associated behaviors create real value? | Avoid automation without a validated need |
| DF12 | Quotas, budgets, timing, content limits, and service objectives | Allow agents to plan using realistic information |

## 10. Candidate minimum usable workflow

The first proof of value should allow me to open a workspace, locate instructions and files using listing and globbing, search for exact text, read portions, create and modify resources, verify outcomes, and retrieve results in another session. Operations must respect authorizations, preconditions, and declared limits.

Semantic search is a distinctive product capability and deserves a separate proof of value using realistic corpora, not just an indexing demonstration. Collaboration, extended interoperability, organized memory, and reaction to changes subsequently broaden the workflow. This proposed ordering is intended to validate needs, not determine the technical development sequence.

**Measure of success:** I can complete assignments with less unnecessary context and fewer unnecessary calls, without losing work or confusing filesystem state with what I remember from the conversation.

## 11. Sources and traceability

Sources consulted on December 12, 2026. These are public documentation pages and may evolve. The story formulations and scenarios are original.

### Methodology

- **[M1]** Agile Alliance — [Story Mapping](https://agilealliance.org/glossary/story-mapping/).
- **[M2]** Agile Alliance — [User Stories](https://agilealliance.org/glossary/user-stories/).
- **[M3]** Agile Alliance — [INVEST](https://agilealliance.org/glossary/invest/).
- **[M4]** Cucumber — [Gherkin Reference](https://cucumber.io/docs/gherkin/reference/).

### Harnesses and agentic environments

- **[H1]** OpenAI — [Codex CLI](https://learn.chatgpt.com/docs/codex/cli).
- **[H2]** OpenAI — [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md).
- **[H3]** OpenAI — [Sandbox Agents](https://developers.openai.com/api/docs/guides/agents/sandboxes). Complementary reference to agentic environments, not equivalent to every Codex CLI configuration.
- **[H4]** Anthropic — [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works).
- **[H5]** Anthropic — [How Claude Code works: context, memory and sessions](https://code.claude.com/docs/en/how-claude-code-works). Same guide as H4, used for continuity and memory.
- **[H6]** OpenCode — [Tools](https://opencode.ai/docs/tools).
- **[H7]** OpenCode — [Permissions](https://opencode.ai/docs/permissions/).
- **[H8]** OpenCode — [Instructions](https://opencode.ai/docs/instructions/) and [Skills](https://opencode.ai/docs/skills/).
- **[H9]** Microsoft — [How Copilot understands your workspace](https://code.visualstudio.com/docs/agents/reference/workspace-context).

---

**Validation note:** this analysis is derived from the product design discussed and a qualitative comparison with public sources. No direct observations of real sessions, user interviews, or tool measurements have been conducted. Proposed extensions must be validated through representative agentic traces, failure scenarios, and review with the product owner before being turned into binding requirements.

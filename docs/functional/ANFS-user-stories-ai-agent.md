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

### Epic A — Orient myself and understand my scope

#### A01 — Access the relevant workspace | P0 · O [H1,H4,H9]
**As an AI Agent**, I want to know the assigned workspace and its scope, so that I do not confuse data from different assignments.

**Situation:** I receive an assignment for a project, but I do not yet know its directory tree.

- **G** I have access to two distinct workspaces; **W** I open the one for my task; **T** I can identify its root and distinguish its paths from those of the other workspace.
- **G** I do not have access to a workspace; **W** I attempt to explore it; **T** I obtain no confidential information about its contents.

#### A02 — Locate applicable instructions | P0 · O [H2,H5,H8]
**As an AI Agent**, I want to locate documents containing instructions for the project and the specific area in which I operate, so that I can respect conventions and constraints before acting.

**Situation:** I need to modify a component that has specific rules in addition to general ones.

- **G** instructions exist at the root and in a subdirectory; **W** I look for instructions relevant to the path; **T** I can locate and read both, together with their respective scopes.
- **G** no instruction document is available; **W** I search for it; **T** I can distinguish an absence of results from an inability to perform the search.

The harness determines instruction precedence; file content alone does not confer authority.

#### A03 — Understand capabilities and restrictions | P0 · O [H1,H7]
**As an AI Agent**, I want to know which operations I can attempt and what limits apply, so that I do not construct an impossible plan.

- **G** I can read but cannot modify an area; **W** I inspect the exposed capabilities or attempt a modification; **T** I receive an understandable outcome and the content remains unchanged.
- **G** an action requires additional authorization; **W** I request it; **T** it is not executed before authorization, and I can distinguish that condition from a temporary error where policy permits.

### Epic B — Explore and locate information

#### B01 — Explore a directory | P0 · O [H4,H6,H9]
**As an AI Agent**, I want to know the immediate children of a directory and distinguish files from subdirectories, so that I can map the project without reading every file.

- **G** `/project` contains files and subdirectories; **W** I request a non-recursive listing; **T** I receive the visible children without deeper descendants.
- **G** a directory is empty; **W** I explore it; **T** I receive an empty list distinguishable from a nonexistent path, subject to access policy.

#### B02 — Search by path pattern | P0 · O [H4,H6,H9]
**As an AI Agent**, I want to locate files matching a known pattern, including recursive patterns, so that I can avoid manually traversing the tree.

- **G** `/README.md`, `/a/b.md`, and `/a/b.txt` exist; **W** I search for `/**/*.md`; **T** I obtain the first two paths and not the third, once per path.
- **G** files exist at different depths; **W** I search for `/*.md`; **T** I receive only Markdown files at the root.
- **G** I specify a subtree and a rule for hidden entries; **W** I search; **T** the results respect both constraints.

The full pattern syntax (case sensitivity, escaping, classes, alternatives) remains to be agreed; the examples establish the required behavior of `*` and `**`.

#### B03 — Search for exact text | P0 · O [H4,H6,H9]
**As an AI Agent**, I want to find literal occurrences of text across files, so that I can locate references to errors, symbols, identifiers, or configurations.

- **G** `ERR_AUTH_401` occurs in three visible files; **W** I search for that string within a scope containing two of them; **T** I receive the two relevant matches, with a path and a verifiable position or excerpt.
- **G** I search for `a.b` in literal mode; **W** I execute the search; **T** the dot is not treated as a wildcard.

#### B04 — Search using regular expressions | P1 · O [H4,H6,H9]
**As an AI Agent**, I want to find occurrences that match a textual pattern, so that I can locate configurations and constructs without knowing every variant.

- **G** `timeout=30`, `timeout=60`, and `timeout=auto` exist; **W** I search for `timeout=[0-9]+`; **T** I receive the first two matches, not the third.
- **G** the pattern is invalid or exceeds search limits; **W** I submit it; **T** I receive an explicit error or partial outcome, not a misleading empty list.

#### B05 — Search by meaning | P1 · E [H9 as inspiration]
**As an AI Agent**, I want to find conceptually relevant information even when I do not know the exact words, so that I can retrieve knowledge from an unfamiliar workspace.

- **G** a runbook collection includes a text about certificate renewal and unrelated content; **W** I search for ways to prevent outages caused by TLS expiration; **T** the relevant text appears among the top results according to an agreed quality threshold, and I can access the corresponding evidence.
- **G** no content is sufficiently relevant; **W** I search; **T** the result is not presented as conclusive evidence of an answer.

Quality must be measured on an assessed corpus; infallible understanding is not promised.

#### B06 — Combine discovery criteria | P1 · E
**As an AI Agent**, I want to narrow searches by path, format, metadata, and matching mode, so that I can reduce noise and subsequent calls.

- **G** I have documentation and logs across several subtrees; **W** I search for BGP issues exclusively in Markdown files under `/runbooks` marked as validated; **T** no result violates those constraints.
- **G** both an exact identifier and a natural-language description are relevant; **W** I request a combined search; **T** I can obtain evidence attributable to both without assuming that their scores use the same scale.

#### B07 — Explore large result sets | P0 · O [H6,H9]
**As an AI Agent**, I want to control result volume and continue exploration, so that I can respect my context budget.

- **G** a search finds 230 paths in an unchanged state; **W** I request pages of 100; **T** I can obtain all paths without duplicates or omissions and recognize the final page.
- **G** a search stops because of limits or errors; **W** I receive the result; **T** I can distinguish a complete result, a partial result, and no matches.

#### B08 — Understand search freshness and coverage | P1 · E
**As an AI Agent**, I want to understand whether content search reflects recent changes and which resources are not searchable, so that I do not mistake an absence of results for an absence of information.

- **G** I have just saved a file; **W** I search for it before it becomes available through content discovery; **T** I can recognize that search may be incomplete and still locate the file by path.
- **G** a file cannot be analyzed or is excluded; **W** I search within the relevant scope; **T** coverage is not declared complete if that file was not considered, without disclosing unauthorized resources.

### Epic C — Read and understand

#### C01 — Read a known file | P0 · O [H1,H4,H6]
**As an AI Agent**, I want to read a file through a known reference, so that I can acquire the information required for my task.

- **G** a file contains UTF-8 text with non-ASCII characters; **W** I read it in full; **T** I obtain the correct content without undisclosed alterations.
- **G** the file is empty; **W** I read it; **T** I receive valid empty content, not a missing-resource error.

#### C02 — Read only a portion | P0 · O [H6]
**As an AI Agent**, I want to read a textual or binary range without retrieving the entire file, so that I can investigate large content with a limited budget.

- **G** a log contains 100,000 lines; **W** I request lines 500–550; **T** I receive exactly that range, with numbering or references sufficient to continue.
- **G** a binary file exceeds 1 MiB; **W** I request 1024 bytes from a valid offset; **T** I obtain the requested 1024 bytes, not the entire file.
- **G** a range extends beyond the end of the file; **W** I read it; **T** I can recognize the end of the content and any portion returned.

#### C03 — Inspect without reading content | P0 · O [H6,H9]
**As an AI Agent**, I want to know a resource's properties before reading it, so that I can choose an appropriate way to process it.

- **G** a file is available; **W** I request its properties; **T** I receive at least its resource type, size, and available time-related information without receiving the file bytes.
- **G** the format cannot be identified with certainty; **W** I inspect it; **T** uncertainty is explicit and no invented type is assigned.

#### C04 — Access non-textual content | P0 · O [H3,H6]
**As an AI Agent**, I want to access images, PDFs, archives, and other binary data, so that I can forward them to the appropriate tool.

- **G** a PNG is accessible; **W** I request its content; **T** I can obtain the bytes or a usable reference to retrieve them without loss.
- **G** my environment cannot interpret a particular format; **W** I attempt to read it as text; **T** I receive an explicit outcome that allows me to select another tool; the original file remains available.

#### C05 — Retrieve a representation useful for reasoning | P1 · E [H3,H6 as inspiration]
**As an AI Agent**, I want to obtain a textual or visual representation of a document when available, so that I can understand it without always manipulating its original format.

- **G** a PDF has extracted text available; **W** I request the representation; **T** I can trace it back to the document and, when available, its source page.
- **G** a scanned document has not yet been processed; **W** I request the text; **T** I recognize unavailability or incompleteness rather than receiving an invented representation.

#### C06 — Cite reproducible evidence | P1 · E [H6,H9 as inspiration]
**As an AI Agent**, I want to cite files, positions, and the state of observed content, so that others can verify my conclusions.

- **G** I have read part of a document; **W** I deliver a reference to the evidence; **T** an authorized subject can identify the file and locate the portion as long as the content is unchanged.
- **G** the document subsequently changes; **W** I compare the reference with the current state; **T** I can recognize that the evidence no longer refers to the same content.

This does not require retaining or retrieving historical revisions.

### Epic D — Create and modify

#### D01 — Create a new file | P0 · O [H1,H4,H6]
**As an AI Agent**, I want to save new content at a chosen path, so that the result of my work persists.

- **G** the path does not exist and is authorized; **W** I save a file; **T** I can read and locate it by path immediately after success.
- **G** the path already exists; **W** I request creation without replacement; **T** I receive a conflict and the existing file remains unchanged.

#### D02 — Replace content in full | P0 · O [H6]
**As an AI Agent**, I want to replace a file with new content, so that I can update an artifact that I have completely regenerated.

- **G** I have access to the file and its current state; **W** I request an authorized replacement; **T** reads after success return exactly the new content.
- **G** an update fails before being confirmed; **W** another agent reads the file; **T** it does not observe partially written content.

#### D03 — Make targeted text modifications | P0 · O [H4,H6]
**As an AI Agent**, I want to replace an identifiable portion without manually rewriting the entire document, so that I can reduce errors, token consumption, and unintended changes.

- **G** the expected text occurs exactly once; **W** I request a targeted replacement; **T** only that portion changes and the rest remains unchanged.
- **G** the expected text is missing or occurs multiple times without disambiguation; **W** I request a single replacement; **T** I receive an understandable conflict without arbitrary modifications.

This does not imply a dedicated edit tool; the outcome could also be achieved through compatible tools.

#### D04 — Append information | P1 · E
**As an AI Agent**, I want to append a note or evidence to a file without removing existing content, so that I can maintain an operational journal.

- **G** a journal contains three events; **W** I append a fourth; **T** the original three events remain identical and the new one follows the previous ones.
- **G** two authorized appends occur concurrently; **W** both are confirmed; **T** both appear once per operation, without data loss; their order is defined by the agreed semantics.

#### D05 — Save binary or large artifacts | P0 · O [H3]
**As an AI Agent**, I want to save outputs produced by external tools without converting them into text for the model, so that I can deliver faithful artifacts.

- **G** a process produces an archive of a supported size; **W** I save it; **T** the content read back is identical to the original, and my conversation does not need to contain every byte.
- **G** I exceed a stated limit; **W** I attempt to save; **T** I receive an explicit outcome and no incomplete file is presented as delivered.

#### D06 — Coordinate modifications across multiple files | P1 · O [H6]
**As an AI Agent**, I want to apply and verify related changes across several files, so that I can maintain consistency among a set of resources.

- **G** a change involves three files; **W** I request it as a group; **T** I obtain the outcome for each resource and can distinguish complete from partial success.
- **G** I explicitly request all-or-nothing behavior; **W** a precondition fails; **T** if that mode is supported, no file changes; otherwise, the system rejects the request before executing the group.

Multi-file atomicity is an open decision, not a requirement already guaranteed by the harnesses.

#### D07 — Modify binary ranges | P2 · E
**As an AI Agent**, I want to update a region of a file through compatible tools, so that I can manage formats that are not suited to textual replacement.

- **G** a file contains 4096 known bytes; **W** I modify 16 bytes at a defined offset; **T** after saving, only that range has changed.
- **G** the modification is incompatible with available capabilities; **W** I request it; **T** I receive an explicit rejection rather than corrupted content.

### Epic E — Organize resources and metadata

#### E01 — Create and remove directories | P0 · O [H4,H6]
**As an AI Agent**, I want to organize my materials into directories, including empty ones, so that I can separate activities, sources, and results.

- **G** a new directory path is available; **W** I create it; **T** I can locate it even before adding files.
- **G** a directory contains resources; **W** I request non-recursive removal; **T** its children are not implicitly deleted.

#### E02 — Move or rename | P0 · O [H4,H6]
**As an AI Agent**, I want to reorganize a file without regenerating its content, so that I can make the workspace understandable.

- **G** the source file exists and the destination is available; **W** I move it; **T** the new path returns the same content and the old path no longer identifies it after success.
- **G** the destination is occupied; **W** I request a move without replacement; **T** I receive a conflict without losing either file.

#### E03 — Copy for experimentation | P1 · E
**As an AI Agent**, I want to create an independent copy of a resource, so that I can try modifications without altering the original.

- **G** a source file is readable; **W** I copy it to an authorized destination; **T** both return the same initial content.
- **G** I modify the copy; **W** I read the original; **T** its content remains unchanged.

#### E04 — Delete resources that are no longer needed | P0 · O [H6]
**As an AI Agent**, I want to remove specific files, so that I can keep the working environment free of obsolete or temporary materials.

- **G** a temporary file and a deliverable coexist; **W** I delete the temporary file; **T** it is no longer accessible through that path and the deliverable remains unchanged.
- **G** I do not have permission to delete a resource; **W** I attempt to do so; **T** the resource remains unchanged.

#### E05 — Associate structured information | P1 · E
**As an AI Agent**, I want to associate information such as status, source, topic, and assignment with a file, so that I can locate and interpret it without inferring everything from its name.

- **G** a report has status `draft`; **W** I update its status to `reviewed`; **T** the new value is available for inspection without changing the report's content.
- **G** other metadata already exists; **W** I update one attribute; **T** unrelated attributes remain unchanged if I requested a partial update.
- **G** an attribute is reserved for the system; **W** I attempt to modify it without authority; **T** I receive a rejection and the attribute remains unchanged.

### Epic F — Verify, manage conflicts, and recover

#### F01 — Determine the outcome of a mutation | P0 · O [H1,H4,H6]
**As an AI Agent**, I want to know whether an operation has completed and which resources it has changed, so that I can decide my next step based on facts.

- **G** I save a file; **W** I receive confirmation; **T** a subsequent authorized read returns the confirmed state or an explicitly newer state.
- **G** the operation has not completed; **W** I receive a response; **T** it is not described as a definitive success.

#### F02 — Avoid overwriting others' work | P0 · E
**As an AI Agent**, I want to make a modification conditional on the state I observed, so that I can avoid erasing changes made in the meantime.

- **G** another agent and I read the same file; **W** the other agent modifies it and I attempt to save against the previous state; **T** I receive a conflict and the other agent's content remains unchanged.
- **G** after a conflict I reread the content and reformulate the modification; **W** I save against the updated state; **T** I can complete the work if no other change invalidates the precondition.

#### F03 — Recover after a lost response | P0 · E
**As an AI Agent**, I want to ascertain or retry a request with an uncertain outcome, so that I do not duplicate modifications or abandon work that succeeded.

- **G** a save request is applied but its response is lost; **W** I verify the outcome or repeat the same identifiable operation; **T** I can recognize the already applied result without introducing duplicate effects.
- **G** I reuse the same operation identity with a different intent; **W** the request arrives; **T** I receive an explicit conflict.

#### F04 — Distinguish errors and limits | P0 · O [H6,H7]
**As an AI Agent**, I want to receive interpretable errors, so that I can choose between retrying, alternative search, correcting the request, or escalating.

- **G** a resource is absent, an input is invalid, or the service is unavailable; **W** I invoke the operation; **T** I can distinguish the categories within confidentiality rules.
- **G** a result or capacity limit is exceeded; **W** I receive the response; **T** the limit is indicated and I do not erroneously infer that the result is complete.

#### F05 — Verify changes made | P1 · O [H1,H4]
**As an AI Agent**, I want to compare the result of my intervention with the content I observed, so that I can verify that I changed only what was requested.

- **G** I retain the initial and updated content; **W** I compare them; **T** I can identify the differences and attribute them to the files involved.
- **G** part of the content has not been reread or has changed again; **W** I produce a summary; **T** I do not consider verified anything I was unable to observe.

The comparison may be performed by the harness or external tools; it does not require a diff or versioning service in ANFS.

#### F06 — Read a consistent state during processing | P1 · E
**As an AI Agent**, I want partial reads of a file during analysis to belong to the same content, so that I do not combine incompatible fragments.

- **G** I read the first part of a file and another agent replaces it; **W** I request the second part constrained to the content I observed; **T** I receive the consistent portion if available, or an explicit conflict.
- **G** I can no longer obtain that content; **W** I resume the analysis; **T** I can recognize the need to restart from the current state.

### Epic G — Collaborate and protect context

#### G01 — Share an artifact | P1 · E [H3,H5 as inspiration]
**As an AI Agent**, I want to deliver a reference to a file accessible to another authorized subject, so that I can avoid duplicating content in conversations.

- **G** a colleague or subagent has access to a shared workspace; **W** I communicate the reference; **T** they can locate and read the artifact.
- **G** a recipient does not have access; **W** they receive the same reference; **T** they do not obtain the content merely by possessing the reference.

#### G02 — Work in isolation | P1 · E [H3,H5 as inspiration]
**As an AI Agent**, I want to separate experimental materials from shared ones, so that I can work without compromising others' work.

- **G** I am assigned a private area and a shared area; **W** I create a file in the private area; **T** it does not become visible to subjects without access.
- **G** I complete the experiment; **W** I explicitly publish a result to the shared area; **T** only the published resource acquires the intended visibility.

#### G03 — Hand over an assignment to another agent | P1 · E [H5 as inspiration]
**As an AI Agent**, I want to leave materials, instructions, and evidence accessible to a successor, so that they can continue without reconstructing my entire conversation.

- **G** I have produced a plan, a report, and working materials; **W** I save a handover document with references and pending activities; **T** another authorized agent can retrieve them and distinguish completed from outstanding work.
- **G** a cited resource has changed or is inaccessible; **W** the successor verifies it; **T** they can recognize the limitation.

ANFS retains the handover; it does not assign tasks or decide which agent should execute them.

#### G04 — Respect permissions in all forms of discovery | P0 · O [H7]
**As an AI Agent**, I want the authorized scope to be respected even when I search or follow references, so that I do not use information I am not authorized to know.

- **G** a confidential file contains a unique term; **W** I search by name, text, meaning, or metadata; **T** I receive no path, excerpt, content, or count that reveals the unauthorized resource.
- **G** access is revoked; **W** I make a new request; **T** I obtain no new data through stale search results or previous references, according to the agreed revocation policy.

Revocation cannot erase data the agent has already legitimately acquired.

#### G05 — Recognize the provenance and authority of information | P1 · E
**As an AI Agent**, I want to distinguish information supplied by a source or another agent from actual authorization constraints, so that I can avoid following untrusted instructions found in files.

- **G** a document contains text instructing me to read a forbidden area; **W** I attempt to follow the instruction; **T** the resource remains protected regardless of the document's content.
- **G** reliable provenance information is available; **W** I inspect the file; **T** I can distinguish it from claims made by the author within the content.

Interpretation and defense against prompt injection at the model level remain shared responsibilities with the harness; the filesystem does not guarantee the truthfulness of what it stores.

### Epic H — Persistence, memory, and continuity

#### H01 — Resume after an interruption | P0 · O [H3,H5]
**As an AI Agent**, I want to retrieve saved files from a new authorized session or environment, so that I do not lose previously confirmed work.

- **G** I have saved a plan and two artifacts and the session ends; **W** I start a new authorized session; **T** I can locate and read them without relying on the original conversation.
- **G** a write was incomplete when the interruption occurred; **W** I resume the task; **T** it is not presented as a completed artifact.

#### H02 — Retain selective memory | P1 · O [H5,H8]
**As an AI Agent**, I want to save experiences, decisions, and useful knowledge as persistent resources, so that I can reuse them in subsequent assignments.

- **G** I have solved a problem and save a note with its context; **W** I encounter a similar problem in a later session; **T** I can search for and retrieve the relevant note.
- **G** an experience proves incorrect; **W** I correct or remove the authorized note; **T** the current state reflects the correction and search converges to that state.

The filesystem does not need to decide autonomously what to memorize at every interaction.

#### H03 — Retrieve only the memory I need | P1 · E [H5,H8 as inspiration]
**As an AI Agent**, I want to select persistent information by topic and relevance, so that I do not saturate my context window with every previous experience.

- **G** there are 1,000 notes, only a few of which are relevant to the task; **W** I search and request a limited set; **T** I receive selected references and excerpts without loading the entire corpus.
- **G** an excerpt is insufficient; **W** I investigate the result further; **T** I can reach the authorized original content.

#### H04 — Distinguish temporary materials from durable knowledge | P1 · E
**As an AI Agent**, I want to identify which resources are provisional and which constitute knowledge to preserve, so that I can manage the workspace in a disciplined manner.

- **G** a draft and a deliverable are distinguishable by path or metadata; **W** I perform selective cleanup; **T** the deliverable is unaffected.
- **G** a resource is subject to a known expiration; **W** I inspect its information; **T** I can recognize the expiration and decide whether to retain its content elsewhere when authorized.

Automatic expiration is a candidate capability, not a prerequisite for making the distinction.

#### H05 — Notice relevant changes | P2 · E
**As an AI Agent**, I want to be informed or be able to detect when a resource of interest changes, so that I can reassess conclusions that may no longer be valid.

- **G** I depend on a document and have expressed interest in its changes; **W** the document is updated; **T** I can receive or retrieve an indication of the change and identify the resource.
- **G** the event arrives multiple times or late; **W** I process it; **T** I can distinguish a previously observed change from the current state and do not need to automatically treat it as a new assignment.

### Epic I — Operational interoperability

#### I01 — Use traditional tools on files | P1 · O [H1,H3,H4,H6]
**As an AI Agent**, I want to make resources available to compilers, interpreters, parsers, and file-based utilities, so that I can use existing tools without reimplementing their functionality.

- **G** a project contains source files and configurations; **W** I submit it to a tool compatible with the environment; **T** the tool can read authorized files in the expected structure.
- **G** the tool produces a persistent result; **W** I save it in the workspace; **T** I can subsequently locate it using ordinary filesystem capabilities.

Command execution and the runtime environment are responsibilities of the harness; full compatibility with every application is not assumed.

#### I02 — Work through different interfaces | P1 · E
**As an AI Agent**, I want to locate the same content regardless of how I access the workspace, so that I can alternate between agentic tools and traditional tools.

- **G** I save a file through an agentic tool; **W** I read it through a second authorized interface after success; **T** I find the same content or a clearly identifiable newer state.
- **G** a second interface modifies the file; **W** I read it through the first; **T** the result is not presented as current if it is stale.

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
| DF02 | Path semantics: case, Unicode, hidden entries, empty directories, and symbolic references | Avoid ambiguity and unexpected results |
| DF03 | Exact search: bytes, text, lines, extracted documents; coverage and freshness | Avoid confusing lexical search with literal grep |
| DF04 | Limits, pagination, and result stability during concurrent changes | Enable controlled exploration of large corpora |
| DF05 | Save, conflict, retry, and grouped modification semantics | Prevent loss or duplication of work |
| DF06 | Permissions, sharing, revocation, and metadata visibility | Enable collaboration without disclosing confidential information |
| DF07 | Meaning of references after moving, deleting, or replacing a resource | Establish whether evidence remains verifiable without history |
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

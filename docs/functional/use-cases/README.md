# ANFS — Use Case Specifications

| Attribute | Value |
|---|---|
| Version | 0.1 — draft for review |
| Date | December 12, 2026 |
| Scope | Observable functional behavior from the AI Agent perspective |
| Source baseline | [e13481cc](https://github.com/Albe83/anfs/commit/e13481cc791f93ee1422ebb67ea9f8a3a4aaa5b558bc818dd36e37c121f6c901) |

## Purpose

The 15 textual use case specifications complement the [use-case catalog and UML diagrams](../ANFS-use-case-diagram.md). Each describes actor, goal, trigger, preconditions, main success scenario, alternative and exception flows, success/minimal-failure postconditions, applicable rules, existing acceptance criteria, candidate interfaces and open decisions. They remain black-box descriptions and do not mandate MCP, data models or deployment choices. Individual stories and their original criteria remain authoritative; these specifications are derived drafts.

## Specification catalog

| ID | Goal | Source stories | Direct MCP tools | Supporting MCP tools |
|---|---|---|---|---|
| [UC01](UC01-access-workspace.md) | Access the workspace | [A01](../user-stories/A-orientation/A01-access-the-relevant-workspace.md), [A03](../user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md) | `workspaces` | — |
| [UC02](UC02-explore-filesystem.md) | Explore the filesystem | [A02](../user-stories/A-orientation/A02-locate-applicable-instructions.md), [B01](../user-stories/B-discovery/B01-explore-a-directory.md), [B02](../user-stories/B-discovery/B02-search-by-path-pattern.md), [B07](../user-stories/B-discovery/B07-explore-large-result-sets.md) | `list`, `glob` | — |
| [UC03](UC03-search-content.md) | Search content | [A02](../user-stories/A-orientation/A02-locate-applicable-instructions.md), [B03](../user-stories/B-discovery/B03-search-for-exact-text.md), [B04](../user-stories/B-discovery/B04-search-using-regular-expressions.md), [B05](../user-stories/B-discovery/B05-search-by-meaning.md), [B06](../user-stories/B-discovery/B06-combine-discovery-criteria.md), [B07](../user-stories/B-discovery/B07-explore-large-result-sets.md), [B08](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md) | `grep`, `search` | `glob` |
| [UC04](UC04-inspect-resource.md) | Inspect a resource | [C03](../user-stories/C-reading/C03-inspect-without-reading-content.md), [C06](../user-stories/C-reading/C06-cite-reproducible-evidence.md), [G05](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md) | `stat` | — |
| [UC05](UC05-read-content.md) | Read content | [A02](../user-stories/A-orientation/A02-locate-applicable-instructions.md), [C01](../user-stories/C-reading/C01-read-a-known-file.md), [C02](../user-stories/C-reading/C02-read-only-a-portion.md), [C04](../user-stories/C-reading/C04-access-non-textual-content.md), [C05](../user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md), [C06](../user-stories/C-reading/C06-cite-reproducible-evidence.md), [F06](../user-stories/F-verification-recovery/F06-read-a-consistent-state-during-processing.md) | `read` | — |
| [UC06](UC06-create-files.md) | Create files | [D01](../user-stories/D-content-mutation/D01-create-a-new-file.md), [D05](../user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md) | `write` | — |
| [UC07](UC07-modify-content.md) | Modify content | [D02](../user-stories/D-content-mutation/D02-replace-content-in-full.md), [D03](../user-stories/D-content-mutation/D03-make-targeted-text-modifications.md), [D04](../user-stories/D-content-mutation/D04-append-information.md), [D07](../user-stories/D-content-mutation/D07-modify-binary-ranges.md), [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md) | `write`, `edit`, `append` | — |
| [UC08](UC08-modify-multiple-files.md) | Modify multiple files | [D06](../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md), [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md) | `apply_patch` | — |
| [UC09](UC09-organize-namespace.md) | Organize the namespace | [E01](../user-stories/E-resource-management/E01-create-and-remove-directories.md), [E02](../user-stories/E-resource-management/E02-move-or-rename.md), [E03](../user-stories/E-resource-management/E03-copy-for-experimentation.md), [E04](../user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md) | `mkdir` (deferred), `move`, `copy`, `delete` | — |
| [UC10](UC10-manage-metadata.md) | Manage metadata | [E05](../user-stories/E-resource-management/E05-associate-structured-information.md), [B06](../user-stories/B-discovery/B06-combine-discovery-criteria.md), [C03](../user-stories/C-reading/C03-inspect-without-reading-content.md) | `stat`, `set_metadata` | — |
| [UC11](UC11-verify-recover-operation.md) | Verify or recover an operation | [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md), [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md), [F05](../user-stories/F-verification-recovery/F05-verify-changes-made.md) | `stat`, `operation_status` | `read` |
| [UC12](UC12-share-artifacts.md) | Share artifacts | [G01](../user-stories/G-collaboration/G01-share-an-artifact.md), [G02](../user-stories/G-collaboration/G02-work-in-isolation.md), [G03](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md) | `copy` | `read`, `write` |
| [UC13](UC13-resume-work.md) | Resume work | [H01](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md), [G03](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md) | `workspaces` | `list`, `glob`, `search`, `read`, `operation_status` |
| [UC14](UC14-store-retrieve-memory.md) | Store and retrieve memory | [H02](../user-stories/H-memory-continuity/H02-retain-selective-memory.md), [H03](../user-stories/H-memory-continuity/H03-retrieve-only-the-memory-i-need.md), [H04](../user-stories/H-memory-continuity/H04-distinguish-temporary-materials-from-durable-knowledge.md) | `append` | `search`, `read`, `write`, `edit`, `delete`, `set_metadata` |
| [UC15](UC15-detect-changes.md) | Detect changes | [H05](../user-stories/H-memory-continuity/H05-notice-relevant-changes.md) | `changes` | — |

**Initial namespace scope (DM-02):** UC02 and UC09 operate on virtual directory prefixes. UC06 creates nested files without prior mkdir. Persistent empty non-root directories and mkdir are deferred; the original requirement and candidate mapping remain traceable. See the [conceptual domain model](../ANFS-conceptual-domain-model.md#5-logical-namespace-and-directory-representation--dm-02).

## Shared business rules and coverage

[Business Rules Catalog](../business-rules/README.md): 15 proposed rules with stable identifiers and linked source criteria. All 47 stories and 97 existing acceptance criteria are represented across use-case source mappings and shared rule traceability. Cross-cutting stories [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md), [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md), [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md), [I01](../user-stories/I-interoperability/I01-use-traditional-tools-on-files.md), [I02](../user-stories/I-interoperability/I02-work-through-different-interfaces.md) retain their original scope; they are not forced into new standalone use cases. This is traceability, not acceptance-test coverage.

## Interface review and unresolved decisions

The new use case flows were compared with the existing candidate tool catalog and reviewed shared contract. No additional MCP tool is required merely by the decomposition; a capability gap is not a decision to implement a new tool. The following items must be resolved before freezing affected contracts.

| Area | Use cases | Consequence for the candidate interface | Existing decisions |
|---|---|---|---|
| Workspace and authorization | UC01, UC04, UC12, UC13 | Existing scopes, authorization and revocation remain prerequisites. Access grant/provisioning and cross-workspace transfer are not defined by current tools. | DF06, MCP-D08 |
| Discovery | UC02, UC03, UC10, UC14 | Define path grammar, exact text domain, filter semantics, coverage/freshness and pagination. Ranked and exact evidence remain distinct. Combined evidence may be composed, not necessarily a single hybrid API. | DF02–DF04, MCP-D02, MCP-D03, MCP-D07 |
| Content and representations | UC04, UC05, UC06, UC07 | Define coherent observation identity, derived representation identity, bounds, and a complete authorized binary transfer mechanism. Existing read/write reference fields do not close the transfer gap. | DF07–DF09, MCP-D03, MCP-D04, MCP-D05 |
| Mutation recovery | UC06–UC11, UC13, UC14 | Decide operation identity generation and persistence, result envelope, scope and recovery window, and supported preconditions. Status lookup is a candidate mechanism, not the only permitted realization. | DF05, MCP-D01, MCP-D05 |
| Groups and namespace | UC08, UC09 | Atomicity, subtree semantics, repeated paths, same-path cases and partial outcomes remain unresolved. Unsupported guarantees must be rejected explicitly. | DF02, DF05, MCP-D06 |
| Continuity and memory | UC12–UC14 | No mandatory remember, recall, handover or task-management tools. Existing authorized primitives compose workflows; validate actual harness integration. | DF08, DF10, MCP-D08, MCP-D10 |
| Change awareness | UC15 | P2: choose supported observation/checkpoint semantics, retention, deduplication and recovery; no assumed live event channel. | DF11, MCP-D09 |

The existing 18-tool catalog and original priorities are retained; DM-02 defers mkdir from initial exposure. The [Functional Requirements Consolidation](../ANFS-functional-requirements-consolidation.md) records DM-01–DM-07 impacts, mode-level scope limits and the remaining product/contract decisions. It does not claim delivery or approve a release. The UCS portion of GAP-08 in the historical [Documentation Consistency Review](../ANFS-documentation-review.md#4-remaining-design-and-validation-gaps) has now been drafted; review, decision closure, JSON Schema and harness validation remain open. No P0/P1/P2 mode is promoted by this document.

## Next review gate

Review derived behavioral flows and rules with the product owner, resolve open decisions affecting the chosen first usable workflow, and only then freeze interface schemas. Continue to treat the six end-to-end scenarios and nine quality requirements as validation inputs, not evidence of passed tests.

## References

- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [MCP Tool Overview](../ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](../mcp/shared-contract.md)
- [Business Rules](../business-rules/README.md)

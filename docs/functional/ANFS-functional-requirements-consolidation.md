# ANFS — Functional Requirements Consolidation

| Attribute | Value |
|---|---|
| Version | 0.1 — draft for product-owner review |
| Date | December 12, 2026 |
| Reviewed baseline | [f57d9ff9](https://github.com/Albe83/anfs/commit/f57d9ff9dafd4f145e2994b6ac0e7f66ea2670993304c62340171bb7c9f6e914) |
| Domain baseline | [Conceptual Domain Model v0.8](ANFS-conceptual-domain-model.md) |
| Status | Functional reconciliation; release and API decisions still open |

## 1. Purpose and evidence

Consolidate the discovered requirements against DM-01–DM-07 before formalizing the MCP interface. This is not a technical architecture, implementation plan, approved release scope or acceptance-test report. The original stories and criteria remain authoritative for discovery; this document records their applicability to the initial domain profile and proposes the remaining scope decisions.

Review inputs: all 47 individual user stories and their 97 Given–When–Then criteria, the 15 textual use-case specifications, 15 shared business rules, the 18 candidate MCP tool specifications, shared contract, overviews and conceptual decision register. Story criterion headings and declared counts were checked against the individual documents: 24 P0, 21 P1 and 2 P2 stories. No source criteria were deleted or rewritten during this reconciliation. The original catalog has 12 P0, 5 P1 and 1 P2 tools; mkdir is already deferred by DM-02, leaving 17 non-deferred candidates (11 P0, 5 P1 and 1 P2). No new tool or priority promotion is approved here.

## 2. Domain-to-functional impact

| Decision | Consolidated observable consequence | Affected analysis |
|---|---|---|
| DM-01 — FileObject identity | Workspace-scoped canonical path identifies a file. Move and rename are one operation. An old path need not follow relocation; stale conditional mutations must not modify a recreated file. | E02, F02, C06; UC09, UC11; BR-004, BR-010, BR-011; move, stat, read |
| DM-02 — Workspace path consistency | Directories are implicit prefixes, root always exists, nested creation needs no mkdir, incompatible file/prefix collisions are rejected. No persistent empty non-root directory. | B01, B02, D01, E01; UC02, UC06, UC09; BR-010; list, glob, stat, write, move, copy, delete |
| DM-03 — Content identity | Immutable byte-addressed objects; logical reads and mutations preserve bytes and do not expose physical object identity as authority. | C01, C02, D02, D03, D05, E03; BR-003, BR-008, BR-011 |
| DM-04 — Embedded manifest | One descriptor for a confirmed ordinary file initially, even when its payload has zero bytes. Multi-object storage and zero-descriptor semantics remain deferred. | C01, C04, D05, D07; UC05–UC07; BR-003, BR-008 |
| DM-05 — History-ready map | One active and retained manifest initially. No historical read or restore tool; metadata-only mutation preserves manifest and content observation. Resource revisions are independent from manifest identities. | C03, C06, E05, F02, F05, F06; UC04, UC07, UC10, UC11; BR-004, BR-007, BR-011 |
| DM-06 — Authorization | Trusted Principal supplied by authentication; delegated decision over action and resource, initially scoped to Workspace membership. Private/shared isolation uses separate Workspaces; references do not confer access. | A01, A03, G01–G05; UC01, UC12, UC13; BR-001, BR-007, BR-013 |
| DM-07 — Lifecycle | All retained manifest references preserve payload liveness. Removal of a FileObject from its Workspace does not imply immediate physical deletion. Reclamation cannot invalidate confirmed or protected in-flight content. | D05, E03, E04, F01, F03, H04; UC06–UC09, UC11, UC14; BR-002, BR-003, BR-008, BR-010 |

## 3. Initial-profile applicability and exceptions

| Source requirement | Disposition | Reason / required treatment |
|---|---|---|
| E01-AC01 — create a persistent empty directory | Deferred by DM-02 | Retain source story and priority; mkdir is not an initial tool. |
| B01-AC02 — list an existing empty directory | Restricted by DM-02 | Empty Workspace root remains listable; empty non-root directories are not persisted. A vanished prefix is absent, subject to disclosure policy. |
| A03-AC01 — read-only area | Proposed deferral; product-owner scope review | Membership alone does not distinguish read/write. Keep original P0 criterion; do not claim it is met or silently introduce action-specific permissions. Capability discovery, refusal of unauthorized actions, A03-AC02 and applicable G04/E04-AC02 negative tests remain required. |
| E01-AC02 — safe non-recursive removal | Applicable | No implicit descendant removal. Explicit recursive deletion/relocation is conditional on a separate subtree contract. |
| E02-AC01/02 — file move | Applicable | File move preserves content; collisions preserve existing resources. Directory move is not implied by these criteria. |
| C01-AC02 — empty file | Applicable | Exactly one active manifest and descriptor referring to a zero-byte payload. Empty collections are not an ordinary empty-file result. |
| C06-AC02, F06 — changed evidence / coherent read | Applicable | Identify mismatch; provide consistent content if available or explicit conflict/unavailability. No historical retrieval promise. |
| G01–G03 — publication and handover | Applicable, conditional integration | Authorized shared Workspace and recipient; cross-Workspace publication uses supported read/write or later approved native transfer. Same-Workspace copy does not change isolation. |
| D07, H05 — binary range mutation and change awareness | P2 candidates, not initial baseline | Neither requires block storage or historical read. Explicit rejection/limitations apply when unsupported. |
| I01, I02 — traditional and additional interfaces | Integration validation remains open | No universal POSIX compatibility, local empty-directory persistence or cross-interface guarantee beyond actually supported adapters. |

Other criteria retain their original scope, priority and mode-dependent applicability. P1 or P2 modes are not guaranteed solely because a tool exists. The above dispositions are not an implementation-coverage percentage. In particular, P0 large/binary artifact transfer remains unresolved.

## 4. Incremental release profile — DF01 / FR-01

**Product-owner direction:** separate the v0.1 engineering foundation from the v1.0 usable product target. Deliver the domain invariants from the foundation and extend capabilities incrementally. External dependencies may be simulated behind their real contracts during development. The [Release Roadmap](../planning/ANFS-release-roadmap.md) is the current release-scope proposal and supersedes the earlier 12/14-tool release hypotheses, without changing original story or tool priorities.

| Milestone | Candidate scope | Tools |
|---|---|---:|
| v0.1 — Filesystem Foundation | workspaces, stat, list, read, write, delete | 6 |
| v1.0 — Agent Native Filesystem | Foundation plus glob, grep, search, edit, append, move, copy, set_metadata, operation_status | 15 |
| Beyond v1.0 / deferred | apply_patch, changes, mkdir (DM-02) | 3 |

The v1.0 product objective is agreed in principle: an agent can use ANFS as a persistent working environment for real tasks. Exact tool/mode scope, intermediate milestone numbering and contract details remain review proposals. The v0.1 integrated system must exercise actual FileObject and immutable ContentObject persistence, Workspace path semantics, authorization decisions, confirmed-state correctness and conditional mutation. Development-only authentication stubs and authorization fakes can satisfy the test profile, not the production authentication integration.

The v1.0 candidate adds literal/regex grep, ranked lexical/semantic/hybrid discovery, targeted text edits, append, metadata, native cross-Workspace file copy and explicit recovery. The existing native copy contract remains same-Workspace until MCP-D08 and the required interface/recovery semantics are refined. File move remains same-Workspace. No recursive mutation, historical retrieval, binary range mutation, general derived representation API, FUSE, Web UI or dedicated memory/orchestration tools are proposed for v1.0. Large/binary transfer remains a v1.0 dependency; bounded original-byte I/O is required in the foundation. The exact foundation delivery limits, minimal idempotency/recovery implementation and safe delete policy remain open. No automatic GC is required in the development foundation; it must never delete referenced content.

A03-AC01's read-only Workspace scenario remains proposed for deferral. No original requirement is deleted or claimed delivered. Detailed mode semantics, final schemas and release acceptance must still be reviewed.

## 5. Use-case disposition

| Use case | Consolidation outcome | Outstanding dependency |
|---|---|---|
| UC01 Access workspace | Trusted membership-based scope | DF06 policy granularity, A03-AC01 review |
| UC02 Explore filesystem | Implicit directory prefixes in Workspace | DF02 path/filter grammar, DF04 |
| UC03 Search content | Current content, exact vs ranked | DF03, DF04, DF09, MCP-D07 |
| UC04 Inspect resource | File vs virtual directory descriptors | DF02, DF07, metadata/provenance |
| UC05 Read content | Current logical bytes and coherent observations | DF07, DF09, MCP-D03–D05 |
| UC06 Create files | Nested creation, complete verified bytes | DF05, MCP-D04–D05 |
| UC07 Modify content | Logical replacement, immutable payloads | DF05, supported edit/append modes |
| UC08 Modify multiple files | Conditional group support | MCP-D06 |
| UC09 Organize files within a Workspace | Unified move/rename, no persistent mkdir | DF02, DF07, MCP-D06 |
| UC10 Manage metadata | Current metadata independent of manifest | MCP-D02, MCP-D08 |
| UC11 Verify/recover | Observable outcomes independent of physical storage | DF05, MCP-D05 |
| UC12 Share artifacts | Authorized separate private/shared Workspaces | MCP-D04, MCP-D08 |
| UC13 Resume work | Confirmed current resources survive sessions | Recovery and harness validation |
| UC14 Store/retrieve memory | Compose ordinary filesystem/discovery capabilities | DF10, MCP-D07, supported modes |
| UC15 Detect changes | P2, no automatic history or event guarantees | DF11, MCP-D09 |

All fifteen business rules remain applicable under their stated antecedents. BR-001, BR-003, BR-007 and BR-010 now explicitly record the domain application. No rule IDs, original story criteria or priority classifications are removed.

## 6. Remaining decisions — proposed review sequence

The domain decisions do not freeze the public contract. Resolve the following topics in order of dependency; the ordering is a recommendation, not a product decision.

| Review package | Decisions | Outcome needed before freezing affected contract |
|---|---|---|
| FR-01 — Incremental release scope | DF01, DF06, DF08 | Direction established: foundation v0.1, incremental delivery, v1.0 product target and replaceable simulated dependencies. Review exact tool/mode scope, read-only scenario deferral, native cross-Workspace copy and adapter scope. |
| FR-02 — Workspace path and resource semantics | DF02, DF07, MCP-D02, MCP-D06 | Canonical paths, case/Unicode/hidden entries/symbolic references, virtual directory descriptors, collision and same-path behavior, file vs subtree modes, overwrite semantics and references after move/recreation. |
| FR-03 — Mutations, observations and recovery | DF05, DF07, MCP-D05, MCP-D06 | Resource/content observation semantics, conditional writes, identified operations, recovery window, result envelope, supported group/subtree guarantees. |
| FR-04 — Content access, transfer and discovery | DF03, DF04, DF09, DF12, MCP-D03, MCP-D04, MCP-D07 | Exact searchable representation, bounded ranges, pagination, coverage/freshness, binary transfer and validation, ranked quality and declared limits. |
| FR-05 — Authorization and collaboration contract | DF06, MCP-D04, MCP-D08 | Trusted scope behavior, denial disclosure, revocation guarantees, destination/source checks, publication capability, provenance. Technical authentication/Cerbos integration remains deferred. |
| FR-06 — Extensions and interoperability | DF08, DF10, DF11, MCP-D09, MCP-D10 | Adapter behavior, memory policy, optional change checkpoints and harness validation; no automatic promotion. |
| FR-07 — Formal MCP specification | MCP-D01, MCP-D10 | Final descriptions, machine-readable input/output schemas, error/annotation semantics and supported protocol compatibility after relevant preceding decisions. |

DF12 numerical budgets and quality targets may require experiments. Do not invent thresholds or freeze limits unsupported by workload evidence.

## 7. Release-validation gates (proposed)

Apply the [agent-facing interface principles](ANFS-agent-facing-interface-principles.md) to exposed contracts and qualification scenarios. Include small-model and long-context tests with visually similar references, exact canonical target resolution and explicit ambiguity/conflict outcomes. These supplement existing validation gates; no original acceptance criterion is replaced.

These are validation scenarios, not new source acceptance criteria or executed tests. The final specification must map them to concrete contracts and tests.

| Gate | Scenario / required evidence | Sources |
|---|---|---|
| VG-01 | Workspace discovery, unauthorized scope and reference denial across every exposed interface, no path/excerpt/count leakage | A01, A03, G04; BR-001, BR-013 |
| VG-02 | Nested creation without mkdir, empty root, distinct empty byte file, file/prefix collisions and no implicit descendant deletion | B01, B02, C01, D01, E01; BR-008, BR-010 |
| VG-03 | Save/read original UTF-8 and binary bytes, bounded ranges and complete authorized large-artifact transfer | C01–C04, D05; BR-003, BR-008, BR-009 |
| VG-04 | Targeted edits, stale write conflict, lost response, different-intent reuse and consistent post-confirmation state | D02, D03, F01–F04; BR-002–BR-005 |
| VG-05 | Exact literal matching, declared search scope/freshness, bounded pagination; ranked relevance validation for search if exposed | B02–B08; BR-006, BR-009 |
| VG-06 | Move with old-path absence, independent copy if exposed, selective logical deletion and no payload loss through reuse/reclamation | E02–E04, H04; BR-008, BR-010; DM-07 |
| VG-07 | Resume an interrupted task, evidence mismatch and distinguish incomplete from confirmed artifacts | C06, F05, F06, H01; BR-003, BR-011, BR-014 |
| VG-08 | Metadata-only change does not change content; authorized publication and recipient reference verification, when exposed | E05, G01–G03, G05; BR-001, BR-007 |
| VG-09 | Supported recursive/group modes, declared guarantees or explicit rejection; additional interfaces if offered | D06, E01, I01, I02; BR-012, BR-014 |

The first full P0 workflow cannot be called complete while large/binary transfer, safe recovery, exact discovery or authorization behavior remains unspecified or unvalidated.

## 8. Review status and next step

The reconciliation preserves the seven domain directions, the complete discovered functional baseline and the candidate interface catalog. No technical storage schema, hash algorithm, transaction mechanism, authorization engine integration, garbage collection mechanism or server implementation has been selected here.

This review checked individual story counts and criterion text, use-case behavior, tool contracts, the shared rules and decision register against the domain direction. It is not a new exhaustive link/anchor audit, one-to-one criterion-to-executable-test mapping, rendered UML validation, or functional test run. The prior [Documentation Consistency Review](ANFS-documentation-review.md) remains historical evidence and should not be read as the current release count.

Next: refine the v0.1 profile and remaining functional contracts. Initial service responsibility and C4 views may evolve in parallel in [Architecture Overview](../architecture/README.md), but they do not freeze internal protocols, persistent schemas or public API semantics.

## 9. References

- [Conceptual Domain Model](ANFS-conceptual-domain-model.md)
- [User Stories Overview](ANFS-user-stories-ai-agent.md)
- [Use Case Specifications](use-cases/README.md)
- [Business Rules](business-rules/README.md)
- [MCP Tool Overview](ANFS-MCP-tool-specification.md)
- [MCP Shared Contract](mcp/shared-contract.md)

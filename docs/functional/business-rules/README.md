# ANFS — Functional Business Rules

| Attribute | Value |
|---|---|
| Version | 0.1 — draft for review |
| Status | Derived candidate invariants; not an approved policy or implementation |
| Scope | Observable ANFS behavior, independent of interface and architecture |

These rules consolidate the intent of the existing user stories and reviewed candidate contract. They do not supersede individual stories or settle open decisions. Rules apply conditionally to supported modes, authorized scopes and declared guarantees. Nothing here requires historical versioning, a particular authorization mechanism, physical erasure, universal POSIX compatibility or mandatory push notifications.

## Rule catalog

| Rule | Title | Applicable use cases |
|---|---|---|
| [BR-001](#br-001) | Authorized scope | [UC01](../use-cases/UC01-access-workspace.md), [UC02](../use-cases/UC02-explore-filesystem.md), [UC03](../use-cases/UC03-search-content.md), [UC04](../use-cases/UC04-inspect-resource.md), [UC05](../use-cases/UC05-read-content.md), [UC06](../use-cases/UC06-create-files.md), [UC07](../use-cases/UC07-modify-content.md), [UC08](../use-cases/UC08-modify-multiple-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC10](../use-cases/UC10-manage-metadata.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC12](../use-cases/UC12-share-artifacts.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md), [UC15](../use-cases/UC15-detect-changes.md) |
| [BR-002](#br-002) | Observable confirmed mutations | [UC06](../use-cases/UC06-create-files.md), [UC07](../use-cases/UC07-modify-content.md), [UC08](../use-cases/UC08-modify-multiple-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC10](../use-cases/UC10-manage-metadata.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC12](../use-cases/UC12-share-artifacts.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md) |
| [BR-003](#br-003) | No incomplete content presented as complete | [UC06](../use-cases/UC06-create-files.md), [UC07](../use-cases/UC07-modify-content.md), [UC08](../use-cases/UC08-modify-multiple-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md) |
| [BR-004](#br-004) | Conditional mutation correctness | [UC07](../use-cases/UC07-modify-content.md), [UC08](../use-cases/UC08-modify-multiple-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC10](../use-cases/UC10-manage-metadata.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC14](../use-cases/UC14-store-retrieve-memory.md) |
| [BR-005](#br-005) | Identified operation recovery | [UC06](../use-cases/UC06-create-files.md), [UC07](../use-cases/UC07-modify-content.md), [UC08](../use-cases/UC08-modify-multiple-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC10](../use-cases/UC10-manage-metadata.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md) |
| [BR-006](#br-006) | Explicit search coverage and freshness | [UC02](../use-cases/UC02-explore-filesystem.md), [UC03](../use-cases/UC03-search-content.md), [UC10](../use-cases/UC10-manage-metadata.md), [UC14](../use-cases/UC14-store-retrieve-memory.md) |
| [BR-007](#br-007) | Metadata and provenance do not confer authority | [UC04](../use-cases/UC04-inspect-resource.md), [UC10](../use-cases/UC10-manage-metadata.md), [UC12](../use-cases/UC12-share-artifacts.md), [UC14](../use-cases/UC14-store-retrieve-memory.md) |
| [BR-008](#br-008) | Content fidelity | [UC05](../use-cases/UC05-read-content.md), [UC06](../use-cases/UC06-create-files.md), [UC07](../use-cases/UC07-modify-content.md), [UC09](../use-cases/UC09-organize-namespace.md) |
| [BR-009](#br-009) | Bounded and interpretable results | [UC01](../use-cases/UC01-access-workspace.md), [UC02](../use-cases/UC02-explore-filesystem.md), [UC03](../use-cases/UC03-search-content.md), [UC05](../use-cases/UC05-read-content.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md), [UC15](../use-cases/UC15-detect-changes.md) |
| [BR-010](#br-010) | Safe namespace intent | [UC06](../use-cases/UC06-create-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC12](../use-cases/UC12-share-artifacts.md), [UC14](../use-cases/UC14-store-retrieve-memory.md) |
| [BR-011](#br-011) | Evidence and consistent observations | [UC03](../use-cases/UC03-search-content.md), [UC04](../use-cases/UC04-inspect-resource.md), [UC05](../use-cases/UC05-read-content.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC12](../use-cases/UC12-share-artifacts.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md), [UC15](../use-cases/UC15-detect-changes.md) |
| [BR-012](#br-012) | Declared multi-resource guarantees | [UC08](../use-cases/UC08-modify-multiple-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC11](../use-cases/UC11-verify-recover-operation.md) |
| [BR-013](#br-013) | Distinguishable failures | [UC01](../use-cases/UC01-access-workspace.md), [UC02](../use-cases/UC02-explore-filesystem.md), [UC03](../use-cases/UC03-search-content.md), [UC04](../use-cases/UC04-inspect-resource.md), [UC05](../use-cases/UC05-read-content.md), [UC06](../use-cases/UC06-create-files.md), [UC07](../use-cases/UC07-modify-content.md), [UC08](../use-cases/UC08-modify-multiple-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC10](../use-cases/UC10-manage-metadata.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC12](../use-cases/UC12-share-artifacts.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md), [UC15](../use-cases/UC15-detect-changes.md) |
| [BR-014](#br-014) | Persistence across sessions and interfaces | [UC01](../use-cases/UC01-access-workspace.md), [UC05](../use-cases/UC05-read-content.md), [UC06](../use-cases/UC06-create-files.md), [UC12](../use-cases/UC12-share-artifacts.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md) |
| [BR-015](#br-015) | Explicit change observation | [UC15](../use-cases/UC15-detect-changes.md) |

## BR-001

**Authorized scope**

Every operation and returned field respects the authorized scope and agreed revocation policy. Names, excerpts, counts, metadata, previous references and operation details must not disclose unauthorized resources. Possession of a logical reference or instructions in a document do not grant rights. Revocation does not erase previously acquired information.

**Domain application (DM-06):** the initial scope is Workspace membership supplied through the trusted Principal context. No independent directory/file ACL is assumed. Authorization decisions must cover the actual action and canonical target, including discovery, transfers and retries. A digest or manifest reference does not confer authority.

**Source stories and criteria:**

| Story | Existing acceptance criteria |
|---|---|
| [A01](../user-stories/A-orientation/A01-access-the-relevant-workspace.md) — Access the relevant workspace | [A01-AC01](../user-stories/A-orientation/A01-access-the-relevant-workspace.md#a01-ac01), [A01-AC02](../user-stories/A-orientation/A01-access-the-relevant-workspace.md#a01-ac02) |
| [A03](../user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md) — Understand capabilities and restrictions | [A03-AC01](../user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md#a03-ac01), [A03-AC02](../user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md#a03-ac02) |
| [G01](../user-stories/G-collaboration/G01-share-an-artifact.md) — Share an artifact | [G01-AC01](../user-stories/G-collaboration/G01-share-an-artifact.md#g01-ac01), [G01-AC02](../user-stories/G-collaboration/G01-share-an-artifact.md#g01-ac02) |
| [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) — Respect permissions in all forms of discovery | [G04-AC01](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac01), [G04-AC02](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac02) |
| [G05](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md) — Recognize the provenance and authority of information | [G05-AC01](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md#g05-ac01), [G05-AC02](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md#g05-ac02) |

**Applicable use cases:** [UC01](../use-cases/UC01-access-workspace.md), [UC02](../use-cases/UC02-explore-filesystem.md), [UC03](../use-cases/UC03-search-content.md), [UC04](../use-cases/UC04-inspect-resource.md), [UC05](../use-cases/UC05-read-content.md), [UC06](../use-cases/UC06-create-files.md), [UC07](../use-cases/UC07-modify-content.md), [UC08](../use-cases/UC08-modify-multiple-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC10](../use-cases/UC10-manage-metadata.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC12](../use-cases/UC12-share-artifacts.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md), [UC15](../use-cases/UC15-detect-changes.md).

## BR-002

**Observable confirmed mutations**

A confirmed mutation is durable within declared guarantees. Subsequent authorized point reads observe the confirmed state or an explicitly newer state. Search freshness is separate. Identify affected resources or their bounded summary.

**Source stories and criteria:**

| Story | Existing acceptance criteria |
|---|---|
| [D01](../user-stories/D-content-mutation/D01-create-a-new-file.md) — Create a new file | [D01-AC01](../user-stories/D-content-mutation/D01-create-a-new-file.md#d01-ac01), [D01-AC02](../user-stories/D-content-mutation/D01-create-a-new-file.md#d01-ac02) |
| [D02](../user-stories/D-content-mutation/D02-replace-content-in-full.md) — Replace content in full | [D02-AC01](../user-stories/D-content-mutation/D02-replace-content-in-full.md#d02-ac01), [D02-AC02](../user-stories/D-content-mutation/D02-replace-content-in-full.md#d02-ac02) |
| [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md) — Determine the outcome of a mutation | [F01-AC01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac01), [F01-AC02](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac02) |
| [H01](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md) — Resume after an interruption | [H01-AC01](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md#h01-ac01), [H01-AC02](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md#h01-ac02) |
| [I02](../user-stories/I-interoperability/I02-work-through-different-interfaces.md) — Work through different interfaces | [I02-AC01](../user-stories/I-interoperability/I02-work-through-different-interfaces.md#i02-ac01), [I02-AC02](../user-stories/I-interoperability/I02-work-through-different-interfaces.md#i02-ac02) |

**Applicable use cases:** [UC06](../use-cases/UC06-create-files.md), [UC07](../use-cases/UC07-modify-content.md), [UC08](../use-cases/UC08-modify-multiple-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC10](../use-cases/UC10-manage-metadata.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC12](../use-cases/UC12-share-artifacts.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md).

## BR-003

**No incomplete content presented as complete**

Never expose partially written bytes as a confirmed file or describe an unfinished artifact or mutation as complete. Distinguish pending, partial (where permitted), failed and unknown outcomes from completion. A lost response does not itself prove failure.

**Domain application (DM-04, DM-05, DM-07):** confirmed ordinary files have complete payload content through one selected manifest and descriptor in the initial profile. Empty payloads are valid; absent manifests or descriptor entries are not confirmed empty files. Physical reclamation must not invalidate committed references or supported in-flight operations.

**Source stories and criteria:**

| Story | Existing acceptance criteria |
|---|---|
| [D02](../user-stories/D-content-mutation/D02-replace-content-in-full.md) — Replace content in full | [D02-AC01](../user-stories/D-content-mutation/D02-replace-content-in-full.md#d02-ac01), [D02-AC02](../user-stories/D-content-mutation/D02-replace-content-in-full.md#d02-ac02) |
| [D05](../user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md) — Save binary or large artifacts | [D05-AC01](../user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md#d05-ac01), [D05-AC02](../user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md#d05-ac02) |
| [D06](../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md) — Coordinate modifications across multiple files | [D06-AC01](../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md#d06-ac01), [D06-AC02](../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md#d06-ac02) |
| [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md) — Determine the outcome of a mutation | [F01-AC01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac01), [F01-AC02](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac02) |
| [H01](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md) — Resume after an interruption | [H01-AC01](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md#h01-ac01), [H01-AC02](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md#h01-ac02) |

**Applicable use cases:** [UC06](../use-cases/UC06-create-files.md), [UC07](../use-cases/UC07-modify-content.md), [UC08](../use-cases/UC08-modify-multiple-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md).

## BR-004

**Conditional mutation correctness**

When a mutation is constrained to an observed state, a conflicting state must not be silently overwritten. A rejected precondition preserves the competing state. Reconciliation requires a new observation and intent. Observation tokens must distinguish a deleted resource from a replacement created at the same path.

**Source stories and criteria:**

| Story | Existing acceptance criteria |
|---|---|
| [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md) — Avoid overwriting others' work | [F02-AC01](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md#f02-ac01), [F02-AC02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md#f02-ac02) |

**Applicable use cases:** [UC07](../use-cases/UC07-modify-content.md), [UC08](../use-cases/UC08-modify-multiple-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC10](../use-cases/UC10-manage-metadata.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC14](../use-cases/UC14-store-retrieve-memory.md).

## BR-005

**Identified operation recovery**

Within declared guarantees, verification or repetition of the same identified intent must not duplicate effects. Reuse for a different intent conflicts. Resolve a recorded same-intent outcome before rechecking original mutation preconditions, subject to current authorization. Expired or unknown outcomes do not prove that no effects occurred.

**Source stories and criteria:**

| Story | Existing acceptance criteria |
|---|---|
| [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md) — Recover after a lost response | [F03-AC01](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac01), [F03-AC02](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac02) |
| [D04](../user-stories/D-content-mutation/D04-append-information.md) — Append information | [D04-AC01](../user-stories/D-content-mutation/D04-append-information.md#d04-ac01), [D04-AC02](../user-stories/D-content-mutation/D04-append-information.md#d04-ac02) |

**Applicable use cases:** [UC06](../use-cases/UC06-create-files.md), [UC07](../use-cases/UC07-modify-content.md), [UC08](../use-cases/UC08-modify-multiple-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC10](../use-cases/UC10-manage-metadata.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md).

## BR-006

**Explicit search coverage and freshness**

Distinguish no matches, incomplete coverage and unavailable search. Scope includes explicitly requested filters; do not silently omit eligible unsearchable or unindexed resources from a completeness claim. Known stale evidence must be marked or omitted with appropriate coverage/freshness information. Exact matching is distinct from ranked relevance.

**Source stories and criteria:**

| Story | Existing acceptance criteria |
|---|---|
| [A02](../user-stories/A-orientation/A02-locate-applicable-instructions.md) — Locate applicable instructions | [A02-AC01](../user-stories/A-orientation/A02-locate-applicable-instructions.md#a02-ac01), [A02-AC02](../user-stories/A-orientation/A02-locate-applicable-instructions.md#a02-ac02) |
| [B03](../user-stories/B-discovery/B03-search-for-exact-text.md) — Search for exact text | [B03-AC01](../user-stories/B-discovery/B03-search-for-exact-text.md#b03-ac01), [B03-AC02](../user-stories/B-discovery/B03-search-for-exact-text.md#b03-ac02) |
| [B04](../user-stories/B-discovery/B04-search-using-regular-expressions.md) — Search using regular expressions | [B04-AC01](../user-stories/B-discovery/B04-search-using-regular-expressions.md#b04-ac01), [B04-AC02](../user-stories/B-discovery/B04-search-using-regular-expressions.md#b04-ac02) |
| [B07](../user-stories/B-discovery/B07-explore-large-result-sets.md) — Explore large result sets | [B07-AC01](../user-stories/B-discovery/B07-explore-large-result-sets.md#b07-ac01), [B07-AC02](../user-stories/B-discovery/B07-explore-large-result-sets.md#b07-ac02) |
| [B08](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md) — Understand search freshness and coverage | [B08-AC01](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md#b08-ac01), [B08-AC02](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md#b08-ac02) |

**Applicable use cases:** [UC02](../use-cases/UC02-explore-filesystem.md), [UC03](../use-cases/UC03-search-content.md), [UC10](../use-cases/UC10-manage-metadata.md), [UC14](../use-cases/UC14-store-retrieve-memory.md).

## BR-007

**Metadata and provenance do not confer authority**

Distinguish user metadata and document assertions from reliable system provenance where available. Metadata changes do not modify bytes; reserved fields cannot be changed without authority. Claims within resources do not grant rights or establish truth.

**Domain application (DM-05):** general metadata updates preserve the manifest map and active selection. Intrinsic content properties must describe the selected content; identity, manifest and authorization fields are not user metadata.

**Source stories and criteria:**

| Story | Existing acceptance criteria |
|---|---|
| [C03](../user-stories/C-reading/C03-inspect-without-reading-content.md) — Inspect without reading content | [C03-AC01](../user-stories/C-reading/C03-inspect-without-reading-content.md#c03-ac01), [C03-AC02](../user-stories/C-reading/C03-inspect-without-reading-content.md#c03-ac02) |
| [E05](../user-stories/E-resource-management/E05-associate-structured-information.md) — Associate structured information | [E05-AC01](../user-stories/E-resource-management/E05-associate-structured-information.md#e05-ac01), [E05-AC02](../user-stories/E-resource-management/E05-associate-structured-information.md#e05-ac02), [E05-AC03](../user-stories/E-resource-management/E05-associate-structured-information.md#e05-ac03) |
| [G05](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md) — Recognize the provenance and authority of information | [G05-AC01](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md#g05-ac01), [G05-AC02](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md#g05-ac02) |

**Applicable use cases:** [UC04](../use-cases/UC04-inspect-resource.md), [UC10](../use-cases/UC10-manage-metadata.md), [UC12](../use-cases/UC12-share-artifacts.md), [UC14](../use-cases/UC14-store-retrieve-memory.md).

## BR-008

**Content fidelity**

Preserve original bytes in supported reads and saves, including empty and binary files. Targeted edits preserve unrelated bytes, append preserves prior content, and copying produces independent content. Derived representations identify their source and do not replace original bytes.

**Source stories and criteria:**

| Story | Existing acceptance criteria |
|---|---|
| [C01](../user-stories/C-reading/C01-read-a-known-file.md) — Read a known file | [C01-AC01](../user-stories/C-reading/C01-read-a-known-file.md#c01-ac01), [C01-AC02](../user-stories/C-reading/C01-read-a-known-file.md#c01-ac02) |
| [C02](../user-stories/C-reading/C02-read-only-a-portion.md) — Read only a portion | [C02-AC01](../user-stories/C-reading/C02-read-only-a-portion.md#c02-ac01), [C02-AC02](../user-stories/C-reading/C02-read-only-a-portion.md#c02-ac02), [C02-AC03](../user-stories/C-reading/C02-read-only-a-portion.md#c02-ac03) |
| [C04](../user-stories/C-reading/C04-access-non-textual-content.md) — Access non-textual content | [C04-AC01](../user-stories/C-reading/C04-access-non-textual-content.md#c04-ac01), [C04-AC02](../user-stories/C-reading/C04-access-non-textual-content.md#c04-ac02) |
| [C05](../user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md) — Retrieve a representation useful for reasoning | [C05-AC01](../user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md#c05-ac01), [C05-AC02](../user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md#c05-ac02) |
| [D02](../user-stories/D-content-mutation/D02-replace-content-in-full.md) — Replace content in full | [D02-AC01](../user-stories/D-content-mutation/D02-replace-content-in-full.md#d02-ac01), [D02-AC02](../user-stories/D-content-mutation/D02-replace-content-in-full.md#d02-ac02) |
| [D03](../user-stories/D-content-mutation/D03-make-targeted-text-modifications.md) — Make targeted text modifications | [D03-AC01](../user-stories/D-content-mutation/D03-make-targeted-text-modifications.md#d03-ac01), [D03-AC02](../user-stories/D-content-mutation/D03-make-targeted-text-modifications.md#d03-ac02) |
| [D04](../user-stories/D-content-mutation/D04-append-information.md) — Append information | [D04-AC01](../user-stories/D-content-mutation/D04-append-information.md#d04-ac01), [D04-AC02](../user-stories/D-content-mutation/D04-append-information.md#d04-ac02) |
| [D05](../user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md) — Save binary or large artifacts | [D05-AC01](../user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md#d05-ac01), [D05-AC02](../user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md#d05-ac02) |
| [D07](../user-stories/D-content-mutation/D07-modify-binary-ranges.md) — Modify binary ranges | [D07-AC01](../user-stories/D-content-mutation/D07-modify-binary-ranges.md#d07-ac01), [D07-AC02](../user-stories/D-content-mutation/D07-modify-binary-ranges.md#d07-ac02) |
| [E03](../user-stories/E-resource-management/E03-copy-for-experimentation.md) — Copy for experimentation | [E03-AC01](../user-stories/E-resource-management/E03-copy-for-experimentation.md#e03-ac01), [E03-AC02](../user-stories/E-resource-management/E03-copy-for-experimentation.md#e03-ac02) |

**Applicable use cases:** [UC05](../use-cases/UC05-read-content.md), [UC06](../use-cases/UC06-create-files.md), [UC07](../use-cases/UC07-modify-content.md), [UC09](../use-cases/UC09-organize-namespace.md).

## BR-009

**Bounded and interpretable results**

Respect stated count and content budgets, with actual ranges, continuation and coverage or explicit limit errors. On unchanged state, supported pagination must not omit or duplicate eligible results. A response budget boundary is not EOF. Limits do not masquerade as empty or complete results.

**Source stories and criteria:**

| Story | Existing acceptance criteria |
|---|---|
| [B07](../user-stories/B-discovery/B07-explore-large-result-sets.md) — Explore large result sets | [B07-AC01](../user-stories/B-discovery/B07-explore-large-result-sets.md#b07-ac01), [B07-AC02](../user-stories/B-discovery/B07-explore-large-result-sets.md#b07-ac02) |
| [C02](../user-stories/C-reading/C02-read-only-a-portion.md) — Read only a portion | [C02-AC01](../user-stories/C-reading/C02-read-only-a-portion.md#c02-ac01), [C02-AC02](../user-stories/C-reading/C02-read-only-a-portion.md#c02-ac02), [C02-AC03](../user-stories/C-reading/C02-read-only-a-portion.md#c02-ac03) |
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) — Distinguish errors and limits | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) |
| [H03](../user-stories/H-memory-continuity/H03-retrieve-only-the-memory-i-need.md) — Retrieve only the memory I need | [H03-AC01](../user-stories/H-memory-continuity/H03-retrieve-only-the-memory-i-need.md#h03-ac01), [H03-AC02](../user-stories/H-memory-continuity/H03-retrieve-only-the-memory-i-need.md#h03-ac02) |

**Applicable use cases:** [UC01](../use-cases/UC01-access-workspace.md), [UC02](../use-cases/UC02-explore-filesystem.md), [UC03](../use-cases/UC03-search-content.md), [UC05](../use-cases/UC05-read-content.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md), [UC15](../use-cases/UC15-detect-changes.md).

## BR-010

**Safe namespace intent**

Create-only operations never overwrite an occupied destination; a move without replacement preserves both resources on conflict. Non-recursive removal must not implicitly remove children. A copy is independent of its source. Unrelated resources must remain unaffected by selective deletion or cleanup.

**Domain application (DM-01, DM-02, DM-07):** directories are implicit path prefixes; absent parents alone do not prevent nested file creation. A file path cannot also be a directory prefix. Move changes the path-based identity; copy creates independent logical state. Namespace deletion removes logical references, not necessarily shared physical bytes. No persistent empty non-root directory is promised initially.

**Source stories and criteria:**

| Story | Existing acceptance criteria |
|---|---|
| [D01](../user-stories/D-content-mutation/D01-create-a-new-file.md) — Create a new file | [D01-AC01](../user-stories/D-content-mutation/D01-create-a-new-file.md#d01-ac01), [D01-AC02](../user-stories/D-content-mutation/D01-create-a-new-file.md#d01-ac02) |
| [E01](../user-stories/E-resource-management/E01-create-and-remove-directories.md) — Create and remove directories | [E01-AC01](../user-stories/E-resource-management/E01-create-and-remove-directories.md#e01-ac01), [E01-AC02](../user-stories/E-resource-management/E01-create-and-remove-directories.md#e01-ac02) |
| [E02](../user-stories/E-resource-management/E02-move-or-rename.md) — Move or rename | [E02-AC01](../user-stories/E-resource-management/E02-move-or-rename.md#e02-ac01), [E02-AC02](../user-stories/E-resource-management/E02-move-or-rename.md#e02-ac02) |
| [E03](../user-stories/E-resource-management/E03-copy-for-experimentation.md) — Copy for experimentation | [E03-AC01](../user-stories/E-resource-management/E03-copy-for-experimentation.md#e03-ac01), [E03-AC02](../user-stories/E-resource-management/E03-copy-for-experimentation.md#e03-ac02) |
| [E04](../user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md) — Delete resources that are no longer needed | [E04-AC01](../user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md#e04-ac01), [E04-AC02](../user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md#e04-ac02) |
| [H04](../user-stories/H-memory-continuity/H04-distinguish-temporary-materials-from-durable-knowledge.md) — Distinguish temporary materials from durable knowledge | [H04-AC01](../user-stories/H-memory-continuity/H04-distinguish-temporary-materials-from-durable-knowledge.md#h04-ac01), [H04-AC02](../user-stories/H-memory-continuity/H04-distinguish-temporary-materials-from-durable-knowledge.md#h04-ac02) |

**Applicable use cases:** [UC06](../use-cases/UC06-create-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC12](../use-cases/UC12-share-artifacts.md), [UC14](../use-cases/UC14-store-retrieve-memory.md).

## BR-011

**Evidence and consistent observations**

Evidence identifies the resource and observed content or representation, with usable position where applicable. When that state changes, detect mismatch rather than presenting different bytes as the same observation. Constrained reads return consistent available content or explicit conflict/unavailability; historical retrieval is not guaranteed. Derived view identity distinguishes changed representations of unchanged bytes.

**Source stories and criteria:**

| Story | Existing acceptance criteria |
|---|---|
| [C05](../user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md) — Retrieve a representation useful for reasoning | [C05-AC01](../user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md#c05-ac01), [C05-AC02](../user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md#c05-ac02) |
| [C06](../user-stories/C-reading/C06-cite-reproducible-evidence.md) — Cite reproducible evidence | [C06-AC01](../user-stories/C-reading/C06-cite-reproducible-evidence.md#c06-ac01), [C06-AC02](../user-stories/C-reading/C06-cite-reproducible-evidence.md#c06-ac02) |
| [F05](../user-stories/F-verification-recovery/F05-verify-changes-made.md) — Verify changes made | [F05-AC01](../user-stories/F-verification-recovery/F05-verify-changes-made.md#f05-ac01), [F05-AC02](../user-stories/F-verification-recovery/F05-verify-changes-made.md#f05-ac02) |
| [F06](../user-stories/F-verification-recovery/F06-read-a-consistent-state-during-processing.md) — Read a consistent state during processing | [F06-AC01](../user-stories/F-verification-recovery/F06-read-a-consistent-state-during-processing.md#f06-ac01), [F06-AC02](../user-stories/F-verification-recovery/F06-read-a-consistent-state-during-processing.md#f06-ac02) |

**Applicable use cases:** [UC03](../use-cases/UC03-search-content.md), [UC04](../use-cases/UC04-inspect-resource.md), [UC05](../use-cases/UC05-read-content.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC12](../use-cases/UC12-share-artifacts.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md), [UC15](../use-cases/UC15-detect-changes.md).

## BR-012

**Declared multi-resource guarantees**

Grouped or recursive changes report actual outcomes and guarantees. If a requested all-or-nothing mode is unsupported, reject it before applying any entry. If supported, failed preconditions must leave the group unapplied. Otherwise identify applied, failed, skipped or unresolved work as appropriate; recovery must not duplicate completed effects within its guarantee.

**Source stories and criteria:**

| Story | Existing acceptance criteria |
|---|---|
| [D06](../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md) — Coordinate modifications across multiple files | [D06-AC01](../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md#d06-ac01), [D06-AC02](../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md#d06-ac02) |
| [E01](../user-stories/E-resource-management/E01-create-and-remove-directories.md) — Create and remove directories | [E01-AC01](../user-stories/E-resource-management/E01-create-and-remove-directories.md#e01-ac01), [E01-AC02](../user-stories/E-resource-management/E01-create-and-remove-directories.md#e01-ac02) |
| [E02](../user-stories/E-resource-management/E02-move-or-rename.md) — Move or rename | [E02-AC01](../user-stories/E-resource-management/E02-move-or-rename.md#e02-ac01), [E02-AC02](../user-stories/E-resource-management/E02-move-or-rename.md#e02-ac02) |
| [E03](../user-stories/E-resource-management/E03-copy-for-experimentation.md) — Copy for experimentation | [E03-AC01](../user-stories/E-resource-management/E03-copy-for-experimentation.md#e03-ac01), [E03-AC02](../user-stories/E-resource-management/E03-copy-for-experimentation.md#e03-ac02) |
| [E04](../user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md) — Delete resources that are no longer needed | [E04-AC01](../user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md#e04-ac01), [E04-AC02](../user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md#e04-ac02) |
| [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md) — Determine the outcome of a mutation | [F01-AC01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac01), [F01-AC02](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac02) |
| [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md) — Recover after a lost response | [F03-AC01](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac01), [F03-AC02](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac02) |

**Applicable use cases:** [UC08](../use-cases/UC08-modify-multiple-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC11](../use-cases/UC11-verify-recover-operation.md).

## BR-013

**Distinguishable failures**

Invalid requests, absence, conflicts, permission restrictions, capacity limits and temporary unavailability are distinguishable within confidentiality rules. Reject unsupported modes or guarantees explicitly rather than silently substituting different semantics. A successful status lookup may report a failed earlier mutation.

**Source stories and criteria:**

| Story | Existing acceptance criteria |
|---|---|
| [A03](../user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md) — Understand capabilities and restrictions | [A03-AC01](../user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md#a03-ac01), [A03-AC02](../user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md#a03-ac02) |
| [B04](../user-stories/B-discovery/B04-search-using-regular-expressions.md) — Search using regular expressions | [B04-AC01](../user-stories/B-discovery/B04-search-using-regular-expressions.md#b04-ac01), [B04-AC02](../user-stories/B-discovery/B04-search-using-regular-expressions.md#b04-ac02) |
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) — Distinguish errors and limits | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) |
| [D07](../user-stories/D-content-mutation/D07-modify-binary-ranges.md) — Modify binary ranges | [D07-AC01](../user-stories/D-content-mutation/D07-modify-binary-ranges.md#d07-ac01), [D07-AC02](../user-stories/D-content-mutation/D07-modify-binary-ranges.md#d07-ac02) |

**Applicable use cases:** [UC01](../use-cases/UC01-access-workspace.md), [UC02](../use-cases/UC02-explore-filesystem.md), [UC03](../use-cases/UC03-search-content.md), [UC04](../use-cases/UC04-inspect-resource.md), [UC05](../use-cases/UC05-read-content.md), [UC06](../use-cases/UC06-create-files.md), [UC07](../use-cases/UC07-modify-content.md), [UC08](../use-cases/UC08-modify-multiple-files.md), [UC09](../use-cases/UC09-organize-namespace.md), [UC10](../use-cases/UC10-manage-metadata.md), [UC11](../use-cases/UC11-verify-recover-operation.md), [UC12](../use-cases/UC12-share-artifacts.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md), [UC15](../use-cases/UC15-detect-changes.md).

## BR-014

**Persistence across sessions and interfaces**

Confirmed artifacts remain discoverable to an authorized later session within stated guarantees. Supported interfaces expose the same confirmed state or an explicitly newer state; stale results must not masquerade as current. Execution environment, orchestration and universal application compatibility are not ANFS guarantees.

**Source stories and criteria:**

| Story | Existing acceptance criteria |
|---|---|
| [H01](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md) — Resume after an interruption | [H01-AC01](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md#h01-ac01), [H01-AC02](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md#h01-ac02) |
| [G03](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md) — Hand over an assignment to another agent | [G03-AC01](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md#g03-ac01), [G03-AC02](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md#g03-ac02) |
| [I01](../user-stories/I-interoperability/I01-use-traditional-tools-on-files.md) — Use traditional tools on files | [I01-AC01](../user-stories/I-interoperability/I01-use-traditional-tools-on-files.md#i01-ac01), [I01-AC02](../user-stories/I-interoperability/I01-use-traditional-tools-on-files.md#i01-ac02) |
| [I02](../user-stories/I-interoperability/I02-work-through-different-interfaces.md) — Work through different interfaces | [I02-AC01](../user-stories/I-interoperability/I02-work-through-different-interfaces.md#i02-ac01), [I02-AC02](../user-stories/I-interoperability/I02-work-through-different-interfaces.md#i02-ac02) |

**Applicable use cases:** [UC01](../use-cases/UC01-access-workspace.md), [UC05](../use-cases/UC05-read-content.md), [UC06](../use-cases/UC06-create-files.md), [UC12](../use-cases/UC12-share-artifacts.md), [UC13](../use-cases/UC13-resume-work.md), [UC14](../use-cases/UC14-store-retrieve-memory.md).

## BR-015

**Explicit change observation**

For supported change awareness, identify relevant resources and distinguish duplicate or delayed indications from previously observed changes and current state. Do not silently skip unseen changes at a continuation boundary. Unsupported or expired observation scope requires an explicit limitation or resynchronization. A change does not constitute a new task.

**Source stories and criteria:**

| Story | Existing acceptance criteria |
|---|---|
| [H05](../user-stories/H-memory-continuity/H05-notice-relevant-changes.md) — Notice relevant changes | [H05-AC01](../user-stories/H-memory-continuity/H05-notice-relevant-changes.md#h05-ac01), [H05-AC02](../user-stories/H-memory-continuity/H05-notice-relevant-changes.md#h05-ac02) |

**Applicable use cases:** [UC15](../use-cases/UC15-detect-changes.md).

## Governance

Keep rule identifiers stable. Changes require review of affected stories, use cases and interface contracts. Rules express functional expectations rather than test results. The [Use Case Specifications Index](../use-cases/README.md) records current mapping and unresolved dependencies.

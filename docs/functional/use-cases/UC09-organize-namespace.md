---
id: UC09
title: "Organize the namespace"
status: draft
actor: AI Agent
source_stories: ["E01","E02","E03","E04"]
supporting_stories: ["F02","G04","F01","F03","F04"]
business_rules: ["BR-001","BR-002","BR-003","BR-004","BR-005","BR-008","BR-010","BR-012","BR-013"]
direct_mcp_tools: ["mkdir","move","copy","delete"]
supporting_mcp_tools: []
source_acceptance_criteria: ["E01-AC01","E01-AC02","E02-AC01","E02-AC02","E03-AC01","E03-AC02","E04-AC01","E04-AC02"]
open_decisions: ["DF02","DF05","DF06","DF07","DF08","MCP-D02","MCP-D05","MCP-D06","MCP-D08"]
quality_requirements: ["Q02","Q03","Q04","Q07","Q08","Q09"]
---

# UC09 — Organize the namespace

**Version:** 0.1 — draft for review. **Scope:** ANFS as a black box. This derived specification describes observable behavior, not an API or implementation. Conditional modes are not approved merely because they appear here.

## 1. Goal and actors

**Primary actor:** AI Agent.

**Observable goal:** I create/remove directories, move, rename, copy, or delete resources.

**Trigger:** The agent needs to create directories, move or rename resources, duplicate material, or remove obsolete resources.

## 2. Preconditions

- Workspace and source/destination paths, as applicable, are identified.
- The agent supplies the namespace intent and relevant observations under supported mutation semantics.

Authorization and request validity are evaluated in the flows; these preconditions do not suppress negative acceptance cases.

## 3. Main success scenario (M)

1. The agent selects a namespace action and identifies relevant paths and required constraints.
2. ANFS resolves paths, validates scope, authorization and applicable source/destination preconditions.
3. ANFS checks type, collisions and whether recursive or multi-resource semantics are supported where requested.
4. ANFS applies the namespace change according to declared guarantees.
5. ANFS returns the outcome and affected references; the agent can inspect the resulting namespace.

**Related stories:** [E01](../user-stories/E-resource-management/E01-create-and-remove-directories.md), [E02](../user-stories/E-resource-management/E02-move-or-rename.md), [E03](../user-stories/E-resource-management/E03-copy-for-experimentation.md), [E04](../user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md).

## 4. Alternative flows

### UC09-A01 — Create directory

**At step(s):** 3–5.

Deferred in the initial phase (DM-02; E01-AC01). Creating a file at a nested path implicitly exposes its ancestor prefixes; no standalone directory is persisted. Retain the original empty-directory flow for possible later explicit-directory support.

**Related stories:** [E01](../user-stories/E-resource-management/E01-create-and-remove-directories.md).

### UC09-A02 — Move or rename

**At step(s):** 3–5.

Move to the intended available destination without changing content. Under [DM-01](../ANFS-conceptual-domain-model.md#31-fileobject-identity--dm-01), rename and move are one relocation operation: the canonical path-based identity changes, and content associations remain unchanged. After success the old path no longer identifies the moved resource. If directory relocation is supported, affected descendants also acquire their new path identities; subtree guarantees remain open. Do not overwrite an occupied destination unless explicitly requested, authorized and constrained.

**Related stories:** [E02](../user-stories/E-resource-management/E02-move-or-rename.md).

### UC09-A03 — Independent copy

**At step(s):** 3–5.

Create an authorized destination with identical initial bytes; later modifications to the copy do not change the original. Destination access is governed by destination policy; custom metadata-copy behavior remains open.

**Related stories:** [E03](../user-stories/E-resource-management/E03-copy-for-experimentation.md).

### UC09-A04 — Remove file or empty directory

**At step(s):** 3–5.

Remove the selected file without affecting unrelated resources; unused ancestor prefixes disappear when their last descendant is removed. Persistent empty non-root directory removal is deferred (DM-02). Logical removal is not a promise of physical erasure.

**Related stories:** [E01](../user-stories/E-resource-management/E01-create-and-remove-directories.md), [E04](../user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md).

### UC09-A05 — Explicit recursive operation

**At step(s):** 3–5.

Apply only if subtree scope, authorization and supported concurrency/outcome semantics are established; otherwise reject the mode.

**Related stories:** [E01](../user-stories/E-resource-management/E01-create-and-remove-directories.md), [E02](../user-stories/E-resource-management/E02-move-or-rename.md), [E03](../user-stories/E-resource-management/E03-copy-for-experimentation.md), [E04](../user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md).

## 5. Exception flows

### UC09-E01 — Destination collision

**At step(s):** 2–3.

For a no-replacement request reject without losing either resource.

**Related stories:** [E02](../user-stories/E-resource-management/E02-move-or-rename.md).

### UC09-E02 — Non-empty directory, non-recursive removal

**At step(s):** 3.

Reject without implicitly deleting children.

**Related stories:** [E01](../user-stories/E-resource-management/E01-create-and-remove-directories.md).

### UC09-E03 — Unauthorized, invalid or stale resource state

**At step(s):** 2–3.

Reject within disclosure policy; preserve unauthorized/competing resources.

**Related stories:** [E04](../user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md), [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md), [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md).

### UC09-E04 — Unsupported or unresolved multi-resource action

**At step(s):** 3–5.

Reject unsupported guarantees before execution; report actual outcome under supported semantics and use UC11 for uncertainty.

**Related stories:** [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

## 6. Postconditions

**Success:** The intended logical namespace is observable after confirmation; content and unrelated resources are preserved according to the selected action.

**Minimal guarantee on failure:** Rejected collisions and non-recursive removals do not silently destroy resources. Partial or unknown multi-resource outcomes are explicit where applicable.

## 7. Applicable business rules

- [BR-001](../business-rules/README.md#br-001) — Authorized scope
- [BR-002](../business-rules/README.md#br-002) — Observable confirmed mutations
- [BR-003](../business-rules/README.md#br-003) — No incomplete content presented as complete
- [BR-004](../business-rules/README.md#br-004) — Conditional mutation correctness
- [BR-005](../business-rules/README.md#br-005) — Identified operation recovery
- [BR-008](../business-rules/README.md#br-008) — Content fidelity
- [BR-010](../business-rules/README.md#br-010) — Safe namespace intent
- [BR-012](../business-rules/README.md#br-012) — Declared multi-resource guarantees
- [BR-013](../business-rules/README.md#br-013) — Distinguishable failures

The rules apply wherever their antecedents hold. In particular authorization and failure disclosure apply throughout, not only in the listed exception branches.

## 8. Acceptance traceability

The individual stories remain authoritative for their Given–When–Then criteria. The table maps existing criteria to related behavioral flows at story level; it does not create new criteria or assert one-to-one executable test coverage. M denotes the main success scenario.

| Source story | Existing acceptance criteria | Related flows |
|---|---|---|
| [E01](../user-stories/E-resource-management/E01-create-and-remove-directories.md) — Create and remove directories | [E01-AC01](../user-stories/E-resource-management/E01-create-and-remove-directories.md#e01-ac01), [E01-AC02](../user-stories/E-resource-management/E01-create-and-remove-directories.md#e01-ac02) | M, UC09-A01, UC09-A04, UC09-A05, UC09-E02 |
| [E02](../user-stories/E-resource-management/E02-move-or-rename.md) — Move or rename | [E02-AC01](../user-stories/E-resource-management/E02-move-or-rename.md#e02-ac01), [E02-AC02](../user-stories/E-resource-management/E02-move-or-rename.md#e02-ac02) | M, UC09-A02, UC09-A05, UC09-E01 |
| [E03](../user-stories/E-resource-management/E03-copy-for-experimentation.md) — Copy for experimentation | [E03-AC01](../user-stories/E-resource-management/E03-copy-for-experimentation.md#e03-ac01), [E03-AC02](../user-stories/E-resource-management/E03-copy-for-experimentation.md#e03-ac02) | M, UC09-A03, UC09-A05 |
| [E04](../user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md) — Delete resources that are no longer needed | [E04-AC01](../user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md#e04-ac01), [E04-AC02](../user-stories/E-resource-management/E04-delete-resources-that-are-no-longer-needed.md#e04-ac02) | M, UC09-A04, UC09-A05, UC09-E03 |

**Supporting and cross-cutting stories referenced by flows:**

| Story | Criteria | Related flows |
|---|---|---|
| [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md) | [F02-AC01](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md#f02-ac01), [F02-AC02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md#f02-ac02) | UC09-E03 |
| [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | [G04-AC01](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac01), [G04-AC02](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac02) | UC09-E03 |
| [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md) | [F01-AC01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac01), [F01-AC02](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac02) | UC09-E04 |
| [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md) | [F03-AC01](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac01), [F03-AC02](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac02) | UC09-E04 |
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) | UC09-E04 |

Additional rule-level traceability, including interoperability requirements, is recorded in the business-rule catalog.

## 9. Candidate interface mapping

**Direct MCP tools:** [`mkdir`](../mcp/tools/mkdir.md) (deferred in the initial phase), [`move`](../mcp/tools/move.md), [`copy`](../mcp/tools/copy.md), [`delete`](../mcp/tools/delete.md)

**Supporting MCP tools:** None.

The mapping follows the existing [MCP Tool Overview](../ANFS-MCP-tool-specification.md). Other interfaces may realize the same behavior; no MCP invocation is mandated by this specification.

## 10. Open decisions and quality considerations

**Open decisions:** DF02, DF05, DF06, DF07, DF08, MCP-D02, MCP-D05, MCP-D06, MCP-D08. See the [functional decision register](../ANFS-user-stories-ai-agent.md#9-open-functional-decisions) and [MCP decision register](../ANFS-MCP-tool-specification.md#9-open-decisions).

**Quality requirements:** Q02, Q03, Q04, Q07, Q08, Q09. See the [quality requirements](../ANFS-user-stories-ai-agent.md#8-observable-quality-requirements). Numerical targets and implementation validation remain open.

## 11. References

- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [Use Case Specifications Index](README.md)
- [Business Rules](../business-rules/README.md)
- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Documentation Consistency Review](../ANFS-documentation-review.md)

---
id: UC10
title: "Manage metadata"
status: draft
actor: AI Agent
source_stories: ["E05","B06","C03"]
supporting_stories: ["G05","F02","F04","B08","F01"]
business_rules: ["BR-001","BR-002","BR-004","BR-005","BR-006","BR-007","BR-013"]
direct_mcp_tools: ["stat","set_metadata"]
supporting_mcp_tools: []
source_acceptance_criteria: ["E05-AC01","E05-AC02","E05-AC03","B06-AC01","B06-AC02","C03-AC01","C03-AC02"]
open_decisions: ["DF06","DF12","MCP-D02","MCP-D03","MCP-D05","MCP-D08"]
quality_requirements: ["Q03","Q05","Q06","Q07"]
---

# UC10 — Manage metadata

**Version:** 0.1 — draft for review. **Scope:** ANFS as a black box. This derived specification describes observable behavior, not an API or implementation. Conditional modes are not approved merely because they appear here.

## 1. Goal and actors

**Primary actor:** AI Agent.

**Observable goal:** I associate and update structured information that can be used for discovery.

**Trigger:** The agent needs to classify resources or modify structured properties for inspection and discovery.

## 2. Preconditions

- The resource and intended metadata change or inspection are identified.
- Field definitions, reserved attributes and permissions are subject to agreed policy.

Authorization and request validity are evaluated in the flows; these preconditions do not suppress negative acceptance cases.

## 3. Main success scenario (M)

1. The agent identifies the resource and inspects authorized properties if needed.
2. The agent requests an identified change to selected metadata with applicable observed-state constraint.
3. ANFS validates authorization, field validity, reserved-field rules and preconditions.
4. ANFS updates only requested metadata according to declared update semantics, preserving original content.
5. ANFS confirms resulting metadata and state; the agent can inspect it and use supported filters after applicable convergence.

**Related stories:** [E05](../user-stories/E-resource-management/E05-associate-structured-information.md), [B06](../user-stories/B-discovery/B06-combine-discovery-criteria.md), [C03](../user-stories/C-reading/C03-inspect-without-reading-content.md).

## 4. Alternative flows

### UC10-A01 — Inspect metadata only

**At step(s):** 1.

Return authorized properties without file bytes through UC04. Unknown format and unavailable properties are explicit.

**Related stories:** [C03](../user-stories/C-reading/C03-inspect-without-reading-content.md).

### UC10-A02 — Partial metadata update

**At step(s):** 2–4.

Change specified attributes without modifying unrelated attributes or content. Candidate assignment/removal semantics are defined in the tool contract.

**Related stories:** [E05](../user-stories/E-resource-management/E05-associate-structured-information.md).

### UC10-A03 — Use metadata in discovery

**At step(s):** 5.

Apply supported predicates together with path and other criteria; results must satisfy requested constraints, subject to declared freshness/coverage.

**Related stories:** [B06](../user-stories/B-discovery/B06-combine-discovery-criteria.md).

## 5. Exception flows

### UC10-E01 — Reserved or unauthorized field

**At step(s):** 3.

Reject and preserve protected attribute; metadata cannot grant access.

**Related stories:** [E05](../user-stories/E-resource-management/E05-associate-structured-information.md), [G05](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md).

### UC10-E02 — Stale state or invalid value

**At step(s):** 3.

Return explicit conflict/validation outcome without silent overwrite.

**Related stories:** [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

### UC10-E03 — Search metadata not yet current

**At step(s):** 5.

Point inspection reflects the confirmed change or an explicitly newer state; search lag remains explicit.

**Related stories:** [B08](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md), [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md).

## 6. Postconditions

**Success:** Authorized selected metadata is inspectable and available to supported discovery; content remains unchanged.

**Minimal guarantee on failure:** No unauthorized field or unrelated content is modified; uncertainty is explicit.

## 7. Applicable business rules

- [BR-001](../business-rules/README.md#br-001) — Authorized scope
- [BR-002](../business-rules/README.md#br-002) — Observable confirmed mutations
- [BR-004](../business-rules/README.md#br-004) — Conditional mutation correctness
- [BR-005](../business-rules/README.md#br-005) — Identified operation recovery
- [BR-006](../business-rules/README.md#br-006) — Explicit search coverage and freshness
- [BR-007](../business-rules/README.md#br-007) — Metadata and provenance do not confer authority
- [BR-013](../business-rules/README.md#br-013) — Distinguishable failures

The rules apply wherever their antecedents hold. In particular authorization and failure disclosure apply throughout, not only in the listed exception branches.

## 8. Acceptance traceability

The individual stories remain authoritative for their Given–When–Then criteria. The table maps existing criteria to related behavioral flows at story level; it does not create new criteria or assert one-to-one executable test coverage. M denotes the main success scenario.

| Source story | Existing acceptance criteria | Related flows |
|---|---|---|
| [E05](../user-stories/E-resource-management/E05-associate-structured-information.md) — Associate structured information | [E05-AC01](../user-stories/E-resource-management/E05-associate-structured-information.md#e05-ac01), [E05-AC02](../user-stories/E-resource-management/E05-associate-structured-information.md#e05-ac02), [E05-AC03](../user-stories/E-resource-management/E05-associate-structured-information.md#e05-ac03) | M, UC10-A02, UC10-E01 |
| [B06](../user-stories/B-discovery/B06-combine-discovery-criteria.md) — Combine discovery criteria | [B06-AC01](../user-stories/B-discovery/B06-combine-discovery-criteria.md#b06-ac01), [B06-AC02](../user-stories/B-discovery/B06-combine-discovery-criteria.md#b06-ac02) | M, UC10-A03 |
| [C03](../user-stories/C-reading/C03-inspect-without-reading-content.md) — Inspect without reading content | [C03-AC01](../user-stories/C-reading/C03-inspect-without-reading-content.md#c03-ac01), [C03-AC02](../user-stories/C-reading/C03-inspect-without-reading-content.md#c03-ac02) | M, UC10-A01 |

**Supporting and cross-cutting stories referenced by flows:**

| Story | Criteria | Related flows |
|---|---|---|
| [G05](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md) | [G05-AC01](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md#g05-ac01), [G05-AC02](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md#g05-ac02) | UC10-E01 |
| [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md) | [F02-AC01](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md#f02-ac01), [F02-AC02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md#f02-ac02) | UC10-E02 |
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) | UC10-E02 |
| [B08](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md) | [B08-AC01](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md#b08-ac01), [B08-AC02](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md#b08-ac02) | UC10-E03 |
| [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md) | [F01-AC01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac01), [F01-AC02](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac02) | UC10-E03 |

Additional rule-level traceability, including interoperability requirements, is recorded in the business-rule catalog.

## 9. Candidate interface mapping

**Direct MCP tools:** [`stat`](../mcp/tools/stat.md), [`set_metadata`](../mcp/tools/set_metadata.md)

**Supporting MCP tools:** None.

The mapping follows the existing [MCP Tool Overview](../ANFS-MCP-tool-specification.md). Other interfaces may realize the same behavior; no MCP invocation is mandated by this specification.

## 10. Open decisions and quality considerations

**Open decisions:** DF06, DF12, MCP-D02, MCP-D03, MCP-D05, MCP-D08. See the [functional decision register](../ANFS-user-stories-ai-agent.md#9-open-functional-decisions) and [MCP decision register](../ANFS-MCP-tool-specification.md#9-open-decisions).

**Quality requirements:** Q03, Q05, Q06, Q07. See the [quality requirements](../ANFS-user-stories-ai-agent.md#8-observable-quality-requirements). Numerical targets and implementation validation remain open.

## 11. References

- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [Use Case Specifications Index](README.md)
- [Business Rules](../business-rules/README.md)
- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Documentation Consistency Review](../ANFS-documentation-review.md)

---
id: UC08
title: "Modify multiple files"
status: draft
actor: AI Agent
source_stories: ["D06","F01","F02"]
supporting_stories: ["F03","F04","G04"]
business_rules: ["BR-001","BR-002","BR-003","BR-004","BR-005","BR-012","BR-013"]
direct_mcp_tools: ["apply_patch"]
supporting_mcp_tools: []
source_acceptance_criteria: ["D06-AC01","D06-AC02","F01-AC01","F01-AC02","F02-AC01","F02-AC02"]
open_decisions: ["DF05","DF06","DF12","MCP-D05","MCP-D06"]
quality_requirements: ["Q03","Q04","Q07","Q08","Q09"]
---

# UC08 — Modify multiple files

**Version:** 0.1 — draft for review. **Scope:** ANFS as a black box. This derived specification describes observable behavior, not an API or implementation. Conditional modes are not approved merely because they appear here.

## 1. Goal and actors

**Primary actor:** AI Agent.

**Observable goal:** I coordinate a group of changes and know their outcome according to the stated guarantees.

**Trigger:** The agent needs to coordinate related changes across several resources and know their respective outcomes.

## 2. Preconditions

- Intended resources, changes and required group guarantees are known.
- Group capability and requested atomicity depend on advertised support and open decisions.

Authorization and request validity are evaluated in the flows; these preconditions do not suppress negative acceptance cases.

## 3. Main success scenario (M)

1. The agent describes a group of intended changes, applicable observations and required guarantees.
2. ANFS validates the request and determines whether the requested group semantics are supported.
3. ANFS checks authorization and applicable preconditions under declared group semantics.
4. ANFS applies changes according to the supported guarantee.
5. ANFS reports overall and individual outcomes, including incomplete or skipped entries where relevant.
6. The agent verifies results and, if necessary, reconciles or recovers using UC11.

**Related stories:** [D06](../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md), [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md).

## 4. Alternative flows

### UC08-A01 — Supported non-atomic group

**At step(s):** 2–5.

Apply according to declared ordering and failure policy; report successful, failed, skipped or unresolved entries. Partial success is explicit.

**Related stories:** [D06](../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md), [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md).

### UC08-A02 — Requested and supported all-or-nothing group

**At step(s):** 2–5.

If advertised and all relevant preconditions succeed, apply all changes under that guarantee. If a precondition fails, no entry is applied.

**Related stories:** [D06](../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md), [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md).

### UC08-A03 — Recover after ambiguous group response

**At step(s):** 5–6.

Resolve known group and entry outcomes within the recovery guarantee without reapplying completed effects. Reconcile unresolved work explicitly.

**Related stories:** [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md).

## 5. Exception flows

### UC08-E01 — Atomic guarantee unsupported

**At step(s):** 2.

Reject before applying any entry; do not silently downgrade.

**Related stories:** [D06](../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md).

### UC08-E02 — Precondition conflict or failure during group

**At step(s):** 3–5.

Preserve competing updates. With supported atomic mode no entry is applied on failed preconditions; otherwise return per-entry outcomes under the declared guarantee.

**Related stories:** [D06](../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md), [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md).

### UC08-E03 — Invalid, unauthorized or unresolved group

**At step(s):** 2–5.

Report appropriate disclosure-safe outcome. Distinguish partial effects from complete success.

**Related stories:** [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md), [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md).

## 6. Postconditions

**Success:** The agent knows overall and individual outcomes under declared group semantics; confirmed effects are observable.

**Minimal guarantee on failure:** Unsupported atomic requests produce no changes. Other failures preserve the guarantees actually offered and disclose known partial or unknown outcomes.

## 7. Applicable business rules

- [BR-001](../business-rules/README.md#br-001) — Authorized scope
- [BR-002](../business-rules/README.md#br-002) — Observable confirmed mutations
- [BR-003](../business-rules/README.md#br-003) — No incomplete content presented as complete
- [BR-004](../business-rules/README.md#br-004) — Conditional mutation correctness
- [BR-005](../business-rules/README.md#br-005) — Identified operation recovery
- [BR-012](../business-rules/README.md#br-012) — Declared multi-resource guarantees
- [BR-013](../business-rules/README.md#br-013) — Distinguishable failures

The rules apply wherever their antecedents hold. In particular authorization and failure disclosure apply throughout, not only in the listed exception branches.

## 8. Acceptance traceability

The individual stories remain authoritative for their Given–When–Then criteria. The table maps existing criteria to related behavioral flows at story level; it does not create new criteria or assert one-to-one executable test coverage. M denotes the main success scenario.

| Source story | Existing acceptance criteria | Related flows |
|---|---|---|
| [D06](../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md) — Coordinate modifications across multiple files | [D06-AC01](../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md#d06-ac01), [D06-AC02](../user-stories/D-content-mutation/D06-coordinate-modifications-across-multiple-files.md#d06-ac02) | M, UC08-A01, UC08-A02, UC08-E01, UC08-E02 |
| [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md) — Determine the outcome of a mutation | [F01-AC01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac01), [F01-AC02](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac02) | M, UC08-A01, UC08-A03, UC08-E03 |
| [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md) — Avoid overwriting others' work | [F02-AC01](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md#f02-ac01), [F02-AC02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md#f02-ac02) | M, UC08-A02, UC08-E02 |

**Supporting and cross-cutting stories referenced by flows:**

| Story | Criteria | Related flows |
|---|---|---|
| [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md) | [F03-AC01](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac01), [F03-AC02](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac02) | UC08-A03 |
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) | UC08-E03 |
| [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | [G04-AC01](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac01), [G04-AC02](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac02) | UC08-E03 |

Additional rule-level traceability, including interoperability requirements, is recorded in the business-rule catalog.

## 9. Candidate interface mapping

**Direct MCP tools:** [`apply_patch`](../mcp/tools/apply_patch.md)

**Supporting MCP tools:** None.

The mapping follows the existing [MCP Tool Overview](../ANFS-MCP-tool-specification.md). Other interfaces may realize the same behavior; no MCP invocation is mandated by this specification.

## 10. Open decisions and quality considerations

**Open decisions:** DF05, DF06, DF12, MCP-D05, MCP-D06. See the [functional decision register](../ANFS-user-stories-ai-agent.md#9-open-functional-decisions) and [MCP decision register](../ANFS-MCP-tool-specification.md#9-open-decisions).

**Quality requirements:** Q03, Q04, Q07, Q08, Q09. See the [quality requirements](../ANFS-user-stories-ai-agent.md#8-observable-quality-requirements). Numerical targets and implementation validation remain open.

## 11. References

- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [Use Case Specifications Index](README.md)
- [Business Rules](../business-rules/README.md)
- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Documentation Consistency Review](../ANFS-documentation-review.md)

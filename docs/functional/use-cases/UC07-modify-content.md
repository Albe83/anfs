---
id: UC07
title: "Modify content"
status: draft
actor: AI Agent
source_stories: ["D02","D03","D04","D07","F02"]
supporting_stories: ["F03","G04","F04","F01"]
business_rules: ["BR-001","BR-002","BR-003","BR-004","BR-005","BR-008","BR-013"]
direct_mcp_tools: ["write","edit","append"]
supporting_mcp_tools: []
source_acceptance_criteria: ["D02-AC01","D02-AC02","D03-AC01","D03-AC02","D04-AC01","D04-AC02","D07-AC01","D07-AC02","F02-AC01","F02-AC02"]
open_decisions: ["DF05","DF07","DF12","MCP-D03","MCP-D04","MCP-D05","MCP-D06"]
quality_requirements: ["Q01","Q02","Q03","Q04","Q07","Q08"]
---

# UC07 — Modify content

**Version:** 0.1 — draft for review. **Scope:** ANFS as a black box. This derived specification describes observable behavior, not an API or implementation. Conditional modes are not approved merely because they appear here.

## 1. Goal and actors

**Primary actor:** AI Agent.

**Observable goal:** I replace, edit, append, or update portions of content.

**Trigger:** The agent needs to replace, edit, append to, or update a portion of existing file content.

## 2. Preconditions

- The target and intended change are identified.
- For conditional modification, an observed resource state is available. Append may use its own additive semantics.
- Binary range editing and append are candidate modes with different priorities.

Authorization and request validity are evaluated in the flows; these preconditions do not suppress negative acceptance cases.

## 3. Main success scenario (M)

1. The agent identifies the target and obtains the relevant observation when the change requires it.
2. The agent submits an identifiable modification intent and applicable state constraint.
3. ANFS validates authorization, target state, mode and required preconditions, resolving a recorded same-intent outcome under the recovery contract when relevant.
4. ANFS applies the modification with the declared single-resource guarantees, without exposing incomplete bytes as confirmed.
5. ANFS returns the mutation outcome and resulting resource observation.
6. The agent can read confirmed content or verify the outcome using UC11.

**Related stories:** [D02](../user-stories/D-content-mutation/D02-replace-content-in-full.md), [D03](../user-stories/D-content-mutation/D03-make-targeted-text-modifications.md), [D04](../user-stories/D-content-mutation/D04-append-information.md), [D07](../user-stories/D-content-mutation/D07-modify-binary-ranges.md), [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md).

## 4. Alternative flows

### UC07-A01 — Full replacement

**At step(s):** 2–4.

Replace entire content under the applicable observed-state constraint. After confirmation reads expose new bytes or an explicitly newer state.

**Related stories:** [D02](../user-stories/D-content-mutation/D02-replace-content-in-full.md), [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md).

### UC07-A02 — Targeted text change

**At step(s):** 2–4.

Identify expected text unambiguously; apply requested edits with declared ordering and single-file guarantee. Preserve unaffected bytes.

**Related stories:** [D03](../user-stories/D-content-mutation/D03-make-targeted-text-modifications.md).

### UC07-A03 — Append

**At step(s):** 2–4.

Preserve preceding bytes. Where append is supported, concurrent confirmed additions both occur once per identified intent within the recovery guarantee, ordered by declared commit semantics.

**Related stories:** [D04](../user-stories/D-content-mutation/D04-append-information.md).

### UC07-A04 — Binary range update

**At step(s):** 2–4.

If supported, modify only the specified range; this P2 mode requires agreed offset, length and replacement semantics.

**Related stories:** [D07](../user-stories/D-content-mutation/D07-modify-binary-ranges.md).

### UC07-A05 — Reconcile conflicting observation

**At step(s):** 3–6.

After conflict the agent rereads and reformulates the intent using updated state, and submits a new identified operation.

**Related stories:** [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md).

### UC07-A06 — Uncertain response

**At step(s):** 5.

Use UC11 to verify or recover the same identified intent; do not infer failure merely from a lost response.

**Related stories:** [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md).

## 5. Exception flows

### UC07-E01 — Target absent or unauthorized

**At step(s):** 3.

Return a disclosure-safe outcome; no unauthorized modification.

**Related stories:** [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

### UC07-E02 — Stale observed state

**At step(s):** 3.

Report conflict and preserve competing update.

**Related stories:** [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md).

### UC07-E03 — Missing or ambiguous edit match

**At step(s):** 3–4.

Reject without arbitrary substitution or partial single-file change.

**Related stories:** [D03](../user-stories/D-content-mutation/D03-make-targeted-text-modifications.md).

### UC07-E04 — Unsupported binary update or failed write

**At step(s):** 3–4.

Reject unsupported semantics explicitly. A failed/incomplete replacement must not expose partially written bytes.

**Related stories:** [D02](../user-stories/D-content-mutation/D02-replace-content-in-full.md), [D07](../user-stories/D-content-mutation/D07-modify-binary-ranges.md).

### UC07-E05 — Pending or unknown completion

**At step(s):** 5.

Identify uncertainty; recover using UC11 within stated guarantees.

**Related stories:** [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md).

## 6. Postconditions

**Success:** The intended confirmed modification is observable. Targeted changes preserve unrelated bytes; prior content remains intact for append.

**Minimal guarantee on failure:** Rejected preconditions and ambiguous edits preserve existing content. Uncertain completion is not represented as definite failure or success.

## 7. Applicable business rules

- [BR-001](../business-rules/README.md#br-001) — Authorized scope
- [BR-002](../business-rules/README.md#br-002) — Observable confirmed mutations
- [BR-003](../business-rules/README.md#br-003) — No incomplete content presented as complete
- [BR-004](../business-rules/README.md#br-004) — Conditional mutation correctness
- [BR-005](../business-rules/README.md#br-005) — Identified operation recovery
- [BR-008](../business-rules/README.md#br-008) — Content fidelity
- [BR-013](../business-rules/README.md#br-013) — Distinguishable failures

The rules apply wherever their antecedents hold. In particular authorization and failure disclosure apply throughout, not only in the listed exception branches.

## 8. Acceptance traceability

The individual stories remain authoritative for their Given–When–Then criteria. The table maps existing criteria to related behavioral flows at story level; it does not create new criteria or assert one-to-one executable test coverage. M denotes the main success scenario.

| Source story | Existing acceptance criteria | Related flows |
|---|---|---|
| [D02](../user-stories/D-content-mutation/D02-replace-content-in-full.md) — Replace content in full | [D02-AC01](../user-stories/D-content-mutation/D02-replace-content-in-full.md#d02-ac01), [D02-AC02](../user-stories/D-content-mutation/D02-replace-content-in-full.md#d02-ac02) | M, UC07-A01, UC07-E04 |
| [D03](../user-stories/D-content-mutation/D03-make-targeted-text-modifications.md) — Make targeted text modifications | [D03-AC01](../user-stories/D-content-mutation/D03-make-targeted-text-modifications.md#d03-ac01), [D03-AC02](../user-stories/D-content-mutation/D03-make-targeted-text-modifications.md#d03-ac02) | M, UC07-A02, UC07-E03 |
| [D04](../user-stories/D-content-mutation/D04-append-information.md) — Append information | [D04-AC01](../user-stories/D-content-mutation/D04-append-information.md#d04-ac01), [D04-AC02](../user-stories/D-content-mutation/D04-append-information.md#d04-ac02) | M, UC07-A03 |
| [D07](../user-stories/D-content-mutation/D07-modify-binary-ranges.md) — Modify binary ranges | [D07-AC01](../user-stories/D-content-mutation/D07-modify-binary-ranges.md#d07-ac01), [D07-AC02](../user-stories/D-content-mutation/D07-modify-binary-ranges.md#d07-ac02) | M, UC07-A04, UC07-E04 |
| [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md) — Avoid overwriting others' work | [F02-AC01](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md#f02-ac01), [F02-AC02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md#f02-ac02) | M, UC07-A01, UC07-A05, UC07-E02 |

**Supporting and cross-cutting stories referenced by flows:**

| Story | Criteria | Related flows |
|---|---|---|
| [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md) | [F03-AC01](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac01), [F03-AC02](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac02) | UC07-A06, UC07-E05 |
| [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | [G04-AC01](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac01), [G04-AC02](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac02) | UC07-E01 |
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) | UC07-E01 |
| [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md) | [F01-AC01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac01), [F01-AC02](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac02) | UC07-E05 |

Additional rule-level traceability, including interoperability requirements, is recorded in the business-rule catalog.

## 9. Candidate interface mapping

**Direct MCP tools:** [`write`](../mcp/tools/write.md), [`edit`](../mcp/tools/edit.md), [`append`](../mcp/tools/append.md)

**Supporting MCP tools:** None.

The mapping follows the existing [MCP Tool Overview](../ANFS-MCP-tool-specification.md). Other interfaces may realize the same behavior; no MCP invocation is mandated by this specification.

## 10. Open decisions and quality considerations

**Open decisions:** DF05, DF07, DF12, MCP-D03, MCP-D04, MCP-D05, MCP-D06. See the [functional decision register](../ANFS-user-stories-ai-agent.md#9-open-functional-decisions) and [MCP decision register](../ANFS-MCP-tool-specification.md#9-open-decisions).

**Quality requirements:** Q01, Q02, Q03, Q04, Q07, Q08. See the [quality requirements](../ANFS-user-stories-ai-agent.md#8-observable-quality-requirements). Numerical targets and implementation validation remain open.

## 11. References

- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [Use Case Specifications Index](README.md)
- [Business Rules](../business-rules/README.md)
- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Documentation Consistency Review](../ANFS-documentation-review.md)

---
id: UC11
title: "Verify or recover an operation"
status: draft
actor: AI Agent
source_stories: ["F01","F02","F03","F04","F05"]
supporting_stories: ["G04"]
business_rules: ["BR-001","BR-002","BR-003","BR-004","BR-005","BR-009","BR-011","BR-012","BR-013"]
direct_mcp_tools: ["stat","operation_status"]
supporting_mcp_tools: ["read"]
source_acceptance_criteria: ["F01-AC01","F01-AC02","F02-AC01","F02-AC02","F03-AC01","F03-AC02","F04-AC01","F04-AC02","F05-AC01","F05-AC02"]
open_decisions: ["DF05","DF06","DF07","DF12","MCP-D01","MCP-D05","MCP-D06","MCP-D10"]
quality_requirements: ["Q03","Q04","Q07","Q08"]
---

# UC11 — Verify or recover an operation

**Version:** 0.1 — draft for review. **Scope:** ANFS as a black box. This derived specification describes observable behavior, not an API or implementation. Conditional modes are not approved merely because they appear here.

## 1. Goal and actors

**Primary actor:** AI Agent.

**Observable goal:** I determine the outcome, recover from uncertain results, and compare observed states.

**Trigger:** The agent receives a mutation result, loses a response, encounters a conflict, or needs to verify effects before reporting completion.

## 2. Preconditions

- The agent has an operation reference, observed state, or enough context to inspect intended effects.
- Recovery through operation identity requires the original intent and a valid declared recovery window.

Authorization and request validity are evaluated in the flows; these preconditions do not suppress negative acceptance cases.

## 3. Main success scenario (M)

1. The agent identifies the mutation or resource whose outcome needs verification.
2. ANFS checks authorization and returns known operation outcomes and/or authorized current state using the available verification capability.
3. The agent distinguishes completion, pending work, conflict, failure, partial outcome or unknown state as applicable.
4. For a confirmed mutation the agent inspects or reads resulting resources, distinguishing confirmed state from an explicitly newer state.
5. The agent records only verified effects and decides whether to reconcile, safely retry, continue or escalate.

**Related stories:** [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md), [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md), [F05](../user-stories/F-verification-recovery/F05-verify-changes-made.md).

## 4. Alternative flows

### UC11-A01 — Confirmed mutation

**At step(s):** 2–4.

Return or verify recorded outcome; subsequent authorized point access exposes confirmed state or an explicitly newer state.

**Related stories:** [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md).

### UC11-A02 — Lost response, same intent

**At step(s):** 2–5.

Within declared guarantee resolve recorded outcome or safely retry the same identified intent without duplicate effects. Resolve recorded completion before reevaluating original resource preconditions, subject to authorization.

**Related stories:** [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md).

### UC11-A03 — Concurrent change

**At step(s):** 3–5.

A stale conditional operation conflicts without overwriting competing state. The agent rereads, reconciles and submits a new identified intent if appropriate.

**Related stories:** [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md).

### UC11-A04 — Compare observed changes

**At step(s):** 4–5.

Use retained initial and updated content to identify differences. The harness may compare externally; ANFS need not provide historical version retrieval or a dedicated diff operation.

**Related stories:** [F05](../user-stories/F-verification-recovery/F05-verify-changes-made.md).

## 5. Exception flows

### UC11-E01 — Operation identity reused for different intent

**At step(s):** 2.

Reject with a conflict; do not execute the different request using prior identity.

**Related stories:** [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md).

### UC11-E02 — Unknown, expired or pending outcome

**At step(s):** 2–3.

Distinguish uncertainty from known failure or confirmed completion. Do not presume safe replay outside declared guarantee.

**Related stories:** [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md).

### UC11-E03 — Authorization restriction, absence, invalid input, limit or outage

**At step(s):** 2–4.

Return interpretable, disclosure-safe error or incomplete outcome. Do not reveal protected operation details.

**Related stories:** [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md), [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md).

### UC11-E04 — Unobserved or subsequently changed content

**At step(s):** 4–5.

Mark the limitation; do not consider unverified portions or intervening changes verified.

**Related stories:** [F05](../user-stories/F-verification-recovery/F05-verify-changes-made.md).

## 6. Postconditions

**Success:** The agent has an interpretable authorized outcome or explicitly recognizes uncertainty, and can decide next action without inventing success.

**Minimal guarantee on failure:** Unknown, incomplete and unverified effects are not misrepresented. Recovery must not duplicate effects within its stated guarantee.

## 7. Applicable business rules

- [BR-001](../business-rules/README.md#br-001) — Authorized scope
- [BR-002](../business-rules/README.md#br-002) — Observable confirmed mutations
- [BR-003](../business-rules/README.md#br-003) — No incomplete content presented as complete
- [BR-004](../business-rules/README.md#br-004) — Conditional mutation correctness
- [BR-005](../business-rules/README.md#br-005) — Identified operation recovery
- [BR-009](../business-rules/README.md#br-009) — Bounded and interpretable results
- [BR-011](../business-rules/README.md#br-011) — Evidence and consistent observations
- [BR-012](../business-rules/README.md#br-012) — Declared multi-resource guarantees
- [BR-013](../business-rules/README.md#br-013) — Distinguishable failures

The rules apply wherever their antecedents hold. In particular authorization and failure disclosure apply throughout, not only in the listed exception branches.

## 8. Acceptance traceability

The individual stories remain authoritative for their Given–When–Then criteria. The table maps existing criteria to related behavioral flows at story level; it does not create new criteria or assert one-to-one executable test coverage. M denotes the main success scenario.

| Source story | Existing acceptance criteria | Related flows |
|---|---|---|
| [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md) — Determine the outcome of a mutation | [F01-AC01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac01), [F01-AC02](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac02) | M, UC11-A01, UC11-E02 |
| [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md) — Avoid overwriting others' work | [F02-AC01](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md#f02-ac01), [F02-AC02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md#f02-ac02) | M, UC11-A03 |
| [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md) — Recover after a lost response | [F03-AC01](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac01), [F03-AC02](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac02) | M, UC11-A02, UC11-E01, UC11-E02 |
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) — Distinguish errors and limits | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) | M, UC11-E03 |
| [F05](../user-stories/F-verification-recovery/F05-verify-changes-made.md) — Verify changes made | [F05-AC01](../user-stories/F-verification-recovery/F05-verify-changes-made.md#f05-ac01), [F05-AC02](../user-stories/F-verification-recovery/F05-verify-changes-made.md#f05-ac02) | M, UC11-A04, UC11-E04 |

**Supporting and cross-cutting stories referenced by flows:**

| Story | Criteria | Related flows |
|---|---|---|
| [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | [G04-AC01](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac01), [G04-AC02](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac02) | UC11-E03 |

Additional rule-level traceability, including interoperability requirements, is recorded in the business-rule catalog.

## 9. Candidate interface mapping

**Direct MCP tools:** [`stat`](../mcp/tools/stat.md), [`operation_status`](../mcp/tools/operation_status.md)

**Supporting MCP tools:** [`read`](../mcp/tools/read.md)

The mapping follows the existing [MCP Tool Overview](../ANFS-MCP-tool-specification.md). Other interfaces may realize the same behavior; no MCP invocation is mandated by this specification.

## 10. Open decisions and quality considerations

**Open decisions:** DF05, DF06, DF07, DF12, MCP-D01, MCP-D05, MCP-D06, MCP-D10. See the [functional decision register](../ANFS-user-stories-ai-agent.md#9-open-functional-decisions) and [MCP decision register](../ANFS-MCP-tool-specification.md#9-open-decisions).

**Quality requirements:** Q03, Q04, Q07, Q08. See the [quality requirements](../ANFS-user-stories-ai-agent.md#8-observable-quality-requirements). Numerical targets and implementation validation remain open.

## 11. References

- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [Use Case Specifications Index](README.md)
- [Business Rules](../business-rules/README.md)
- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Documentation Consistency Review](../ANFS-documentation-review.md)

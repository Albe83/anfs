---
id: UC15
title: "Detect changes"
status: draft
actor: AI Agent
source_stories: ["H05"]
supporting_stories: ["F04","G04"]
business_rules: ["BR-001","BR-009","BR-011","BR-013","BR-015"]
direct_mcp_tools: ["changes"]
supporting_mcp_tools: []
source_acceptance_criteria: ["H05-AC01","H05-AC02"]
open_decisions: ["DF06","DF11","DF12","MCP-D08","MCP-D09"]
quality_requirements: ["Q06","Q07","Q08","Q09"]
---

# UC15 — Detect changes

**Version:** 0.1 — draft for review. **Scope:** ANFS as a black box. This derived specification describes observable behavior, not an API or implementation. Conditional modes are not approved merely because they appear here.

## 1. Goal and actors

**Primary actor:** AI Agent.

**Observable goal:** I can observe relevant changes and distinguish them from previously observed events.

**Trigger:** The agent has an interest in a resource or scope and wants to identify relevant changes since a previous observation.

## 2. Preconditions

- The change-awareness mode is advertised as supported; UC15 remains a P2 candidate.
- The agent has an authorized scope and, for continuation, an observation reference/checkpoint within the declared guarantee.

Authorization and request validity are evaluated in the flows; these preconditions do not suppress negative acceptance cases.

## 3. Main success scenario (M)

1. The agent identifies scope of interest and establishes or supplies a previous observation.
2. ANFS validates authorization and observation scope/retention limits.
3. ANFS retrieves or makes available relevant authorized change indications under declared semantics.
4. ANFS identifies resources, applicable change kind and observation/continuation information within stated bounds.
5. The agent distinguishes new indications from previously observed or delayed ones and checks current state with UC04/UC05 when needed.

**Related stories:** [H05](../user-stories/H-memory-continuity/H05-notice-relevant-changes.md).

## 4. Alternative flows

### UC15-A01 — Establish observation

**At step(s):** 1–2.

Establish a supported starting observation or expression of interest. The mechanism may be query-based or notification-based; no mandatory push mechanism is implied.

**Related stories:** [H05](../user-stories/H-memory-continuity/H05-notice-relevant-changes.md).

### UC15-A02 — Receive relevant change

**At step(s):** 3–5.

Identify resource and make the change recognizable. The agent decides whether to reassess its conclusions.

**Related stories:** [H05](../user-stories/H-memory-continuity/H05-notice-relevant-changes.md).

### UC15-A03 — Duplicate or delayed indication

**At step(s):** 4–5.

Make the indication distinguishable from prior observations and current state; it need not initiate a new task.

**Related stories:** [H05](../user-stories/H-memory-continuity/H05-notice-relevant-changes.md).

## 5. Exception flows

### UC15-E01 — Unsupported change mode, invalid or expired observation

**At step(s):** 2.

Return explicit unsupported/retention limitation and, where supported, a way to resynchronize. Do not imply complete history.

**Related stories:** [H05](../user-stories/H-memory-continuity/H05-notice-relevant-changes.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

### UC15-E02 — Revoked or unauthorized change

**At step(s):** 3–4.

Return no protected change details; deletion indications obey the same disclosure policy.

**Related stories:** [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md).

### UC15-E03 — Incomplete page or coverage

**At step(s):** 3–4.

Expose continuation/coverage limitation; do not advance observation past unseen changes without declaring the gap.

**Related stories:** [H05](../user-stories/H-memory-continuity/H05-notice-relevant-changes.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

## 6. Postconditions

**Success:** The agent obtains authorized indications or recognizable absence/limitation and can decide whether to refresh observations.

**Minimal guarantee on failure:** No complete history, exact ordering or automatic task creation is implied; unavailable or incomplete change information is explicit.

## 7. Applicable business rules

- [BR-001](../business-rules/README.md#br-001) — Authorized scope
- [BR-009](../business-rules/README.md#br-009) — Bounded and interpretable results
- [BR-011](../business-rules/README.md#br-011) — Evidence and consistent observations
- [BR-013](../business-rules/README.md#br-013) — Distinguishable failures
- [BR-015](../business-rules/README.md#br-015) — Explicit change observation

The rules apply wherever their antecedents hold. In particular authorization and failure disclosure apply throughout, not only in the listed exception branches.

## 8. Acceptance traceability

The individual stories remain authoritative for their Given–When–Then criteria. The table maps existing criteria to related behavioral flows at story level; it does not create new criteria or assert one-to-one executable test coverage. M denotes the main success scenario.

| Source story | Existing acceptance criteria | Related flows |
|---|---|---|
| [H05](../user-stories/H-memory-continuity/H05-notice-relevant-changes.md) — Notice relevant changes | [H05-AC01](../user-stories/H-memory-continuity/H05-notice-relevant-changes.md#h05-ac01), [H05-AC02](../user-stories/H-memory-continuity/H05-notice-relevant-changes.md#h05-ac02) | M, UC15-A01, UC15-A02, UC15-A03, UC15-E01, UC15-E03 |

**Supporting and cross-cutting stories referenced by flows:**

| Story | Criteria | Related flows |
|---|---|---|
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) | UC15-E01, UC15-E03 |
| [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | [G04-AC01](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac01), [G04-AC02](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac02) | UC15-E02 |

Additional rule-level traceability, including interoperability requirements, is recorded in the business-rule catalog.

## 9. Candidate interface mapping

**Direct MCP tools:** [`changes`](../mcp/tools/changes.md)

**Supporting MCP tools:** None.

The mapping follows the existing [MCP Tool Overview](../ANFS-MCP-tool-specification.md). Other interfaces may realize the same behavior; no MCP invocation is mandated by this specification.

## 10. Open decisions and quality considerations

**Open decisions:** DF06, DF11, DF12, MCP-D08, MCP-D09. See the [functional decision register](../ANFS-user-stories-ai-agent.md#9-open-functional-decisions) and [MCP decision register](../ANFS-MCP-tool-specification.md#9-open-decisions).

**Quality requirements:** Q06, Q07, Q08, Q09. See the [quality requirements](../ANFS-user-stories-ai-agent.md#8-observable-quality-requirements). Numerical targets and implementation validation remain open.

## 11. References

- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [Use Case Specifications Index](README.md)
- [Business Rules](../business-rules/README.md)
- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Documentation Consistency Review](../ANFS-documentation-review.md)

---
id: UC01
title: "Access the workspace"
status: draft
actor: AI Agent
source_stories: ["A01","A03"]
supporting_stories: ["G04","F04"]
business_rules: ["BR-001","BR-009","BR-013","BR-014"]
direct_mcp_tools: ["workspaces"]
supporting_mcp_tools: []
source_acceptance_criteria: ["A01-AC01","A01-AC02","A03-AC01","A03-AC02"]
open_decisions: ["DF01","DF06","DF12","MCP-D02","MCP-D08","MCP-D10"]
quality_requirements: ["Q01","Q07","Q09"]
---

# UC01 — Access the workspace

**Version:** 0.1 — draft for review. **Scope:** ANFS as a black box. This derived specification describes observable behavior, not an API or implementation. Conditional modes are not approved merely because they appear here.

## 1. Goal and actors

**Primary actor:** AI Agent.

**Observable goal:** I know the scope, capabilities, and restrictions.

**Trigger:** The agent receives a new assignment, resumes an assignment, or lacks a known operating scope.

## 2. Preconditions

- The agent can present a recognized identity or receive an explicit authentication/access outcome.
- Workspace provisioning and the policy governing access are outside this use case.

Authorization and request validity are evaluated in the flows; these preconditions do not suppress negative acceptance cases.

## 3. Main success scenario (M)

1. The agent requests the available operating scopes.
2. ANFS determines the workspaces visible to the agent according to current authorization.
3. ANFS returns distinguishable workspace identifiers and roots, applicable capabilities and stated restrictions.
4. The agent selects the intended workspace for subsequent operations.

**Related stories:** [A01](../user-stories/A-orientation/A01-access-the-relevant-workspace.md), [A03](../user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md).

## 4. Alternative flows

### UC01-A01 — Multiple workspaces

**At step(s):** 3.

Return distinguishable identities and roots. The agent selects the assigned workspace rather than confusing resources with those in another scope.

**Related stories:** [A01](../user-stories/A-orientation/A01-access-the-relevant-workspace.md).

### UC01-A02 — Restricted capabilities

**At step(s):** 3.

Expose applicable capabilities and additional authorization restrictions where permitted. Under DM-06, the initial membership-only policy does not promise read-only Workspace membership; the specific A03-AC01 scenario requires finer policy and is proposed for deferral. Actual authorization is enforced on use; capability information is advisory.

**Related stories:** [A03](../user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md).

### UC01-A03 — No accessible workspace

**At step(s):** 2–3.

Return a recognizable empty authorized set distinct from service failure.

**Related stories:** [A01](../user-stories/A-orientation/A01-access-the-relevant-workspace.md), [A03](../user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md).

## 5. Exception flows

### UC01-E01 — Inaccessible workspace or additional authorization required

**At step(s):** 2–3.

Return no confidential workspace details. Do not execute restricted actions. Distinguish authorization requirements from temporary failure where disclosure policy permits.

**Related stories:** [A01](../user-stories/A-orientation/A01-access-the-relevant-workspace.md), [A03](../user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md), [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md).

### UC01-E02 — Discovery unavailable

**At step(s):** 2–3.

Report unavailability rather than a successful empty set.

**Related stories:** [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

## 6. Postconditions

**Success:** The agent knows its authorized operating scope and relevant limitations. Discovery does not grant access.

**Minimal guarantee on failure:** No additional permission is granted; no inaccessible workspace contents are disclosed.

## 7. Applicable business rules

- [BR-001](../business-rules/README.md#br-001) — Authorized scope
- [BR-009](../business-rules/README.md#br-009) — Bounded and interpretable results
- [BR-013](../business-rules/README.md#br-013) — Distinguishable failures
- [BR-014](../business-rules/README.md#br-014) — Persistence across sessions and interfaces

The rules apply wherever their antecedents hold. In particular authorization and failure disclosure apply throughout, not only in the listed exception branches.

## 8. Acceptance traceability

The individual stories remain authoritative for their Given–When–Then criteria. The table maps existing criteria to related behavioral flows at story level; it does not create new criteria or assert one-to-one executable test coverage. M denotes the main success scenario.

| Source story | Existing acceptance criteria | Related flows |
|---|---|---|
| [A01](../user-stories/A-orientation/A01-access-the-relevant-workspace.md) — Access the relevant workspace | [A01-AC01](../user-stories/A-orientation/A01-access-the-relevant-workspace.md#a01-ac01), [A01-AC02](../user-stories/A-orientation/A01-access-the-relevant-workspace.md#a01-ac02) | M, UC01-A01, UC01-A03, UC01-E01 |
| [A03](../user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md) — Understand capabilities and restrictions | [A03-AC01](../user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md#a03-ac01), [A03-AC02](../user-stories/A-orientation/A03-understand-capabilities-and-restrictions.md#a03-ac02) | M, UC01-A02, UC01-A03, UC01-E01 |

**Supporting and cross-cutting stories referenced by flows:**

| Story | Criteria | Related flows |
|---|---|---|
| [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | [G04-AC01](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac01), [G04-AC02](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac02) | UC01-E01 |
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) | UC01-E02 |

Additional rule-level traceability, including interoperability requirements, is recorded in the business-rule catalog.

## 9. Candidate interface mapping

**Direct MCP tools:** [`workspaces`](../mcp/tools/workspaces.md)

**Supporting MCP tools:** None.

The mapping follows the existing [MCP Tool Overview](../ANFS-MCP-tool-specification.md). Other interfaces may realize the same behavior; no MCP invocation is mandated by this specification.

## 10. Open decisions and quality considerations

**Open decisions:** DF01, DF06, DF12, MCP-D02, MCP-D08, MCP-D10. See the [functional decision register](../ANFS-user-stories-ai-agent.md#9-open-functional-decisions) and [MCP decision register](../ANFS-MCP-tool-specification.md#9-open-decisions).

**Quality requirements:** Q01, Q07, Q09. See the [quality requirements](../ANFS-user-stories-ai-agent.md#8-observable-quality-requirements). Numerical targets and implementation validation remain open.

## 11. References

- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [Use Case Specifications Index](README.md)
- [Business Rules](../business-rules/README.md)
- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Documentation Consistency Review](../ANFS-documentation-review.md)

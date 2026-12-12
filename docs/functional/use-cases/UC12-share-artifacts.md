---
id: UC12
title: "Share artifacts"
status: draft
actor: AI Agent
source_stories: ["G01","G02","G03"]
supporting_stories: ["G04","F04"]
business_rules: ["BR-001","BR-002","BR-007","BR-010","BR-011","BR-013","BR-014"]
direct_mcp_tools: ["copy"]
supporting_mcp_tools: ["read","write"]
source_acceptance_criteria: ["G01-AC01","G01-AC02","G02-AC01","G02-AC02","G03-AC01","G03-AC02"]
open_decisions: ["DF06","DF07","DF08","MCP-D04","MCP-D08"]
quality_requirements: ["Q03","Q04","Q07","Q08"]
---

# UC12 — Share artifacts

**Version:** 0.1 — draft for review. **Scope:** ANFS as a black box. This derived specification describes observable behavior, not an API or implementation. Conditional modes are not approved merely because they appear here.

## 1. Goal and actors

**Primary actor:** AI Agent. A second authorized AI Agent or recipient participates as a reference consumer; human roles and administration are outside the modeled scope.

**Observable goal:** I publish references accessible to authorized recipients, with isolation and handover materials.

**Trigger:** The agent needs to make an artifact or handover available to another authorized subject while keeping private working materials isolated.

## 2. Preconditions

- An authorized shared Workspace and intended recipients exist under an external access policy. Under DM-06, private and shared areas requiring different authorization are separate Workspaces; directories within one Workspace are not isolation boundaries.
- The agent has a resource or handover material to publish; granting permissions is not defined by this use case.

Authorization and request validity are evaluated in the flows; these preconditions do not suppress negative acceptance cases.

## 3. Main success scenario (M)

1. The agent identifies materials to share and intended authorized shared scope.
2. The agent creates a selected artifact in the shared Workspace, transfers it using authorized read/write if supported, or identifies an already accessible artifact. Native copy is currently same-Workspace only; cross-Workspace copy/move is an open extension. Do not imply that a same-Workspace copy changes visibility.
3. ANFS confirms the artifact/reference and enforces destination access policy.
4. The agent communicates the reference through its environment; ANFS need not provide messaging or task assignment.
5. The recipient resolves the reference through its own authorized access and retrieves the artifact.

**Related stories:** [G01](../user-stories/G-collaboration/G01-share-an-artifact.md), [G02](../user-stories/G-collaboration/G02-work-in-isolation.md), [G03](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md).

## 4. Alternative flows

### UC12-A01 — Isolated experimentation

**At step(s):** 2–3.

Keep experiments in an authorized private Workspace; publish only explicitly selected results into an authorized shared Workspace. Publication must authorize both source and destination; native cross-Workspace copy/move remains outside the initial MCP contract. Existing authorized read/write may support publication where the content transfer mechanism permits it.

**Related stories:** [G02](../user-stories/G-collaboration/G02-work-in-isolation.md).

### UC12-A02 — Handover document

**At step(s):** 2–5.

Persist references, evidence, completed and outstanding activities as ordinary resources. The recipient retrieves them through its authorized workspace.

**Related stories:** [G03](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md).

### UC12-A03 — Changed or unavailable handover material

**At step(s):** 5.

The recipient checks current observations and identifies changed or inaccessible references, without assuming previous evidence is still current.

**Related stories:** [G03](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md).

## 5. Exception flows

### UC12-E01 — Unauthorized publication destination

**At step(s):** 2–3.

Reject; private materials are not implicitly published.

**Related stories:** [G02](../user-stories/G-collaboration/G02-work-in-isolation.md), [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md).

### UC12-E02 — Recipient lacks access or access was revoked

**At step(s):** 5.

Possession of the reference does not grant access; disclose no new protected content under the agreed revocation policy.

**Related stories:** [G01](../user-stories/G-collaboration/G01-share-an-artifact.md), [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md).

### UC12-E03 — Reference cannot be resolved consistently

**At step(s):** 5.

Return a disclosure-safe limitation; do not invent missing or obsolete evidence.

**Related stories:** [G03](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

## 6. Postconditions

**Success:** The selected confirmed artifact is available to recipients already authorized for its scope; other materials remain private.

**Minimal guarantee on failure:** Sharing does not elevate permissions, disclose unrelated private material or imply successful delivery to an unauthorized recipient.

## 7. Applicable business rules

- [BR-001](../business-rules/README.md#br-001) — Authorized scope
- [BR-002](../business-rules/README.md#br-002) — Observable confirmed mutations
- [BR-007](../business-rules/README.md#br-007) — Metadata and provenance do not confer authority
- [BR-010](../business-rules/README.md#br-010) — Safe namespace intent
- [BR-011](../business-rules/README.md#br-011) — Evidence and consistent observations
- [BR-013](../business-rules/README.md#br-013) — Distinguishable failures
- [BR-014](../business-rules/README.md#br-014) — Persistence across sessions and interfaces

The rules apply wherever their antecedents hold. In particular authorization and failure disclosure apply throughout, not only in the listed exception branches.

## 8. Acceptance traceability

The individual stories remain authoritative for their Given–When–Then criteria. The table maps existing criteria to related behavioral flows at story level; it does not create new criteria or assert one-to-one executable test coverage. M denotes the main success scenario.

| Source story | Existing acceptance criteria | Related flows |
|---|---|---|
| [G01](../user-stories/G-collaboration/G01-share-an-artifact.md) — Share an artifact | [G01-AC01](../user-stories/G-collaboration/G01-share-an-artifact.md#g01-ac01), [G01-AC02](../user-stories/G-collaboration/G01-share-an-artifact.md#g01-ac02) | M, UC12-E02 |
| [G02](../user-stories/G-collaboration/G02-work-in-isolation.md) — Work in isolation | [G02-AC01](../user-stories/G-collaboration/G02-work-in-isolation.md#g02-ac01), [G02-AC02](../user-stories/G-collaboration/G02-work-in-isolation.md#g02-ac02) | M, UC12-A01, UC12-E01 |
| [G03](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md) — Hand over an assignment to another agent | [G03-AC01](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md#g03-ac01), [G03-AC02](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md#g03-ac02) | M, UC12-A02, UC12-A03, UC12-E03 |

**Supporting and cross-cutting stories referenced by flows:**

| Story | Criteria | Related flows |
|---|---|---|
| [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | [G04-AC01](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac01), [G04-AC02](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac02) | UC12-E01, UC12-E02 |
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) | UC12-E03 |

Additional rule-level traceability, including interoperability requirements, is recorded in the business-rule catalog.

## 9. Candidate interface mapping

**Direct MCP tools:** [`copy`](../mcp/tools/copy.md) for same-Workspace duplication only; native cross-Workspace publication remains open. The supported read/write workflow may publish an artifact into a different authorized Workspace without a new tool.

**Supporting MCP tools:** [`read`](../mcp/tools/read.md), [`write`](../mcp/tools/write.md)

The mapping follows the existing [MCP Tool Overview](../ANFS-MCP-tool-specification.md). Other interfaces may realize the same behavior; no MCP invocation is mandated by this specification.

## 10. Open decisions and quality considerations

**Open decisions:** DF06, DF07, DF08, MCP-D04, MCP-D08. See the [functional decision register](../ANFS-user-stories-ai-agent.md#9-open-functional-decisions) and [MCP decision register](../ANFS-MCP-tool-specification.md#9-open-decisions).

**Quality requirements:** Q03, Q04, Q07, Q08. See the [quality requirements](../ANFS-user-stories-ai-agent.md#8-observable-quality-requirements). Numerical targets and implementation validation remain open.

## 11. References

- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [Use Case Specifications Index](README.md)
- [Business Rules](../business-rules/README.md)
- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Documentation Consistency Review](../ANFS-documentation-review.md)

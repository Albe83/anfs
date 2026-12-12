---
id: UC13
title: "Resume work"
status: draft
actor: AI Agent
source_stories: ["H01","G03"]
supporting_stories: ["F03","G04","F04"]
business_rules: ["BR-001","BR-002","BR-003","BR-005","BR-009","BR-011","BR-013","BR-014"]
direct_mcp_tools: ["workspaces"]
supporting_mcp_tools: ["list","glob","search","read","operation_status"]
source_acceptance_criteria: ["H01-AC01","H01-AC02","G03-AC01","G03-AC02"]
open_decisions: ["DF05","DF06","DF07","DF08","DF10","MCP-D03","MCP-D05","MCP-D08"]
quality_requirements: ["Q01","Q04","Q06","Q07","Q08"]
---

# UC13 — Resume work

**Version:** 0.1 — draft for review. **Scope:** ANFS as a black box. This derived specification describes observable behavior, not an API or implementation. Conditional modes are not approved merely because they appear here.

## 1. Goal and actors

**Primary actor:** AI Agent.

**Observable goal:** A new session retrieves confirmed materials and understands the state of the task.

**Trigger:** A new authorized session begins after an interruption, a handover, or loss of the previous conversation/runtime.

## 2. Preconditions

- The new session has an authorized identity and a way to identify relevant workspace.
- The earlier agent saved materials or handover information as ordinary persistent resources.

Authorization and request validity are evaluated in the flows; these preconditions do not suppress negative acceptance cases.

## 3. Main success scenario (M)

1. The agent identifies the relevant authorized workspace using UC01.
2. The agent locates saved plans, working files, deliverables and handover through supported namespace and discovery operations.
3. ANFS returns confirmed materials or explicit limitations, and the agent reads relevant portions.
4. The agent verifies references and distinguishes completed artifacts from incomplete, missing, changed or inaccessible work.
5. The agent reconstructs task context and decides which work to resume; task scheduling remains outside ANFS.

**Related stories:** [H01](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md), [G03](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md).

## 4. Alternative flows

### UC13-A01 — Resume after loss of conversation

**At step(s):** 2–4.

Locate and read previously confirmed materials without relying on the original conversation or runtime.

**Related stories:** [H01](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md).

### UC13-A02 — Resume from another agent's handover

**At step(s):** 2–5.

Retrieve handover, evidence and pending activities; distinguish completed and outstanding work based on saved materials.

**Related stories:** [G03](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md).

### UC13-A03 — Recover uncertain save

**At step(s):** 4.

If original identified operation and recovery scope are available, use UC11; otherwise inspect current resources and recognize uncertainty.

**Related stories:** [H01](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md), [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md).

## 5. Exception flows

### UC13-E01 — Interrupted or incomplete save

**At step(s):** 2–4.

Do not present unfinished content as a completed artifact.

**Related stories:** [H01](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md).

### UC13-E02 — Changed or inaccessible reference

**At step(s):** 3–4.

Identify the limitation and do not assume unavailable evidence is current.

**Related stories:** [G03](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md), [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md).

### UC13-E03 — Workspace or discovery unavailable

**At step(s):** 1–3.

Report the limitation, not an assertion that prior work never existed.

**Related stories:** [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

## 6. Postconditions

**Success:** The new agent accesses confirmed materials and reconstructs task context to the extent the prior agent persisted it.

**Minimal guarantee on failure:** The agent receives explicit limitations and does not mistake incomplete or unavailable work for confirmed deliverables.

## 7. Applicable business rules

- [BR-001](../business-rules/README.md#br-001) — Authorized scope
- [BR-002](../business-rules/README.md#br-002) — Observable confirmed mutations
- [BR-003](../business-rules/README.md#br-003) — No incomplete content presented as complete
- [BR-005](../business-rules/README.md#br-005) — Identified operation recovery
- [BR-009](../business-rules/README.md#br-009) — Bounded and interpretable results
- [BR-011](../business-rules/README.md#br-011) — Evidence and consistent observations
- [BR-013](../business-rules/README.md#br-013) — Distinguishable failures
- [BR-014](../business-rules/README.md#br-014) — Persistence across sessions and interfaces

The rules apply wherever their antecedents hold. In particular authorization and failure disclosure apply throughout, not only in the listed exception branches.

## 8. Acceptance traceability

The individual stories remain authoritative for their Given–When–Then criteria. The table maps existing criteria to related behavioral flows at story level; it does not create new criteria or assert one-to-one executable test coverage. M denotes the main success scenario.

| Source story | Existing acceptance criteria | Related flows |
|---|---|---|
| [H01](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md) — Resume after an interruption | [H01-AC01](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md#h01-ac01), [H01-AC02](../user-stories/H-memory-continuity/H01-resume-after-an-interruption.md#h01-ac02) | M, UC13-A01, UC13-A03, UC13-E01 |
| [G03](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md) — Hand over an assignment to another agent | [G03-AC01](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md#g03-ac01), [G03-AC02](../user-stories/G-collaboration/G03-hand-over-an-assignment-to-another-agent.md#g03-ac02) | M, UC13-A02, UC13-E02 |

**Supporting and cross-cutting stories referenced by flows:**

| Story | Criteria | Related flows |
|---|---|---|
| [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md) | [F03-AC01](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac01), [F03-AC02](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac02) | UC13-A03 |
| [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | [G04-AC01](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac01), [G04-AC02](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac02) | UC13-E02 |
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) | UC13-E03 |

Additional rule-level traceability, including interoperability requirements, is recorded in the business-rule catalog.

## 9. Candidate interface mapping

**Direct MCP tools:** [`workspaces`](../mcp/tools/workspaces.md)

**Supporting MCP tools:** [`list`](../mcp/tools/list.md), [`glob`](../mcp/tools/glob.md), [`search`](../mcp/tools/search.md), [`read`](../mcp/tools/read.md), [`operation_status`](../mcp/tools/operation_status.md)

The mapping follows the existing [MCP Tool Overview](../ANFS-MCP-tool-specification.md). Other interfaces may realize the same behavior; no MCP invocation is mandated by this specification.

## 10. Open decisions and quality considerations

**Open decisions:** DF05, DF06, DF07, DF08, DF10, MCP-D03, MCP-D05, MCP-D08. See the [functional decision register](../ANFS-user-stories-ai-agent.md#9-open-functional-decisions) and [MCP decision register](../ANFS-MCP-tool-specification.md#9-open-decisions).

**Quality requirements:** Q01, Q04, Q06, Q07, Q08. See the [quality requirements](../ANFS-user-stories-ai-agent.md#8-observable-quality-requirements). Numerical targets and implementation validation remain open.

## 11. References

- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [Use Case Specifications Index](README.md)
- [Business Rules](../business-rules/README.md)
- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Documentation Consistency Review](../ANFS-documentation-review.md)

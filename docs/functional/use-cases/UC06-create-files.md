---
id: UC06
title: "Create files"
status: draft
actor: AI Agent
source_stories: ["D01","D05"]
supporting_stories: ["F01","F03","F04","G04"]
business_rules: ["BR-001","BR-002","BR-003","BR-005","BR-008","BR-010","BR-013","BR-014"]
direct_mcp_tools: ["write"]
supporting_mcp_tools: []
source_acceptance_criteria: ["D01-AC01","D01-AC02","D05-AC01","D05-AC02"]
open_decisions: ["DF05","DF06","DF08","DF12","MCP-D04","MCP-D05","MCP-D08"]
quality_requirements: ["Q02","Q03","Q04","Q07","Q08","Q09"]
---

# UC06 — Create files

**Version:** 0.1 — draft for review. **Scope:** ANFS as a black box. This derived specification describes observable behavior, not an API or implementation. Conditional modes are not approved merely because they appear here.

## 1. Goal and actors

**Primary actor:** AI Agent.

**Observable goal:** I save new textual, binary, or large content.

**Trigger:** The agent has generated new content or an artifact that must survive the current execution/session.

## 2. Preconditions

- The intended workspace, destination and creation intent are known.
- Content can be supplied through a supported method.
- Under DM-02, parent prefixes need not exist before file creation; reject incompatible file-ancestor or descendant-subtree collisions.

Authorization and request validity are evaluated in the flows; these preconditions do not suppress negative acceptance cases.

## 3. Main success scenario (M)

1. The agent selects a destination and provides new content, with an identifiable mutation intent under the declared recovery contract.
2. ANFS validates authorization, destination availability, supported delivery and limits.
3. ANFS accepts the complete intended bytes and applies create-only semantics.
4. ANFS confirms completed creation and resulting reference/state, or returns an explicit non-completed outcome.
5. The agent can locate and read the confirmed resource; content discovery may converge later.

**Related stories:** [D01](../user-stories/D-content-mutation/D01-create-a-new-file.md), [D05](../user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md).

## 4. Alternative flows

### UC06-A01 — Create textual or empty content

**At step(s):** 2–3.

Persist supplied supported bytes exactly, including an empty file.

**Related stories:** [D01](../user-stories/D-content-mutation/D01-create-a-new-file.md), [D05](../user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md).

### UC06-A02 — Create binary or large artifact

**At step(s):** 2–3.

Use a supported delivery mechanism that avoids requiring all bytes in the conversation; completed content must round-trip identically. Transfer is an open release dependency.

**Related stories:** [D05](../user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md).

### UC06-A03 — Lost or pending response

**At step(s):** 4.

Use UC11 to determine the outcome or recover the same intent within the declared guarantee.

**Related stories:** [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md), [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md).

## 5. Exception flows

### UC06-E01 — Occupied destination

**At step(s):** 2.

Reject create-only request without changing the existing file; replacement is a distinct intent in UC07.

**Related stories:** [D01](../user-stories/D-content-mutation/D01-create-a-new-file.md).

### UC06-E02 — Limit, interrupted transfer or invalid content input

**At step(s):** 2–3.

Return explicit failure or unresolved/pending outcome as appropriate; never present incomplete bytes as a delivered file.

**Related stories:** [D05](../user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

### UC06-E03 — Namespace collision or unauthorized destination

**At step(s):** 2.

Report the allowed error category; reject incompatible namespace collisions and unauthorized creation. A missing parent prefix alone is not an error.

**Related stories:** [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

## 6. Postconditions

**Success:** A new confirmed file is accessible by its path, with supplied content intact and an observable outcome.

**Minimal guarantee on failure:** No existing file is silently overwritten and no incomplete artifact is reported as completed. UC11 governs uncertainty.

## 7. Applicable business rules

- [BR-001](../business-rules/README.md#br-001) — Authorized scope
- [BR-002](../business-rules/README.md#br-002) — Observable confirmed mutations
- [BR-003](../business-rules/README.md#br-003) — No incomplete content presented as complete
- [BR-005](../business-rules/README.md#br-005) — Identified operation recovery
- [BR-008](../business-rules/README.md#br-008) — Content fidelity
- [BR-010](../business-rules/README.md#br-010) — Safe namespace intent
- [BR-013](../business-rules/README.md#br-013) — Distinguishable failures
- [BR-014](../business-rules/README.md#br-014) — Persistence across sessions and interfaces

The rules apply wherever their antecedents hold. In particular authorization and failure disclosure apply throughout, not only in the listed exception branches.

## 8. Acceptance traceability

The individual stories remain authoritative for their Given–When–Then criteria. The table maps existing criteria to related behavioral flows at story level; it does not create new criteria or assert one-to-one executable test coverage. M denotes the main success scenario.

| Source story | Existing acceptance criteria | Related flows |
|---|---|---|
| [D01](../user-stories/D-content-mutation/D01-create-a-new-file.md) — Create a new file | [D01-AC01](../user-stories/D-content-mutation/D01-create-a-new-file.md#d01-ac01), [D01-AC02](../user-stories/D-content-mutation/D01-create-a-new-file.md#d01-ac02) | M, UC06-A01, UC06-E01 |
| [D05](../user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md) — Save binary or large artifacts | [D05-AC01](../user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md#d05-ac01), [D05-AC02](../user-stories/D-content-mutation/D05-save-binary-or-large-artifacts.md#d05-ac02) | M, UC06-A01, UC06-A02, UC06-E02 |

**Supporting and cross-cutting stories referenced by flows:**

| Story | Criteria | Related flows |
|---|---|---|
| [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md) | [F01-AC01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac01), [F01-AC02](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac02) | UC06-A03 |
| [F03](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md) | [F03-AC01](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac01), [F03-AC02](../user-stories/F-verification-recovery/F03-recover-after-a-lost-response.md#f03-ac02) | UC06-A03 |
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) | UC06-E02, UC06-E03 |
| [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | [G04-AC01](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac01), [G04-AC02](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac02) | UC06-E03 |

Additional rule-level traceability, including interoperability requirements, is recorded in the business-rule catalog.

## 9. Candidate interface mapping

**Direct MCP tools:** [`write`](../mcp/tools/write.md)

**Supporting MCP tools:** None.

The mapping follows the existing [MCP Tool Overview](../ANFS-MCP-tool-specification.md). Other interfaces may realize the same behavior; no MCP invocation is mandated by this specification.

## 10. Open decisions and quality considerations

**Open decisions:** DF05, DF06, DF08, DF12, MCP-D04, MCP-D05, MCP-D08. See the [functional decision register](../ANFS-user-stories-ai-agent.md#9-open-functional-decisions) and [MCP decision register](../ANFS-MCP-tool-specification.md#9-open-decisions).

**Quality requirements:** Q02, Q03, Q04, Q07, Q08, Q09. See the [quality requirements](../ANFS-user-stories-ai-agent.md#8-observable-quality-requirements). Numerical targets and implementation validation remain open.

## 11. References

- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [Use Case Specifications Index](README.md)
- [Business Rules](../business-rules/README.md)
- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Documentation Consistency Review](../ANFS-documentation-review.md)

---
id: UC05
title: "Read content"
status: draft
actor: AI Agent
source_stories: ["A02","C01","C02","C04","C05","C06","F06"]
supporting_stories: ["G04","F04"]
business_rules: ["BR-001","BR-008","BR-009","BR-011","BR-013","BR-014"]
direct_mcp_tools: ["read"]
supporting_mcp_tools: []
source_acceptance_criteria: ["A02-AC01","A02-AC02","C01-AC01","C01-AC02","C02-AC01","C02-AC02","C02-AC03","C04-AC01","C04-AC02","C05-AC01","C05-AC02","C06-AC01","C06-AC02","F06-AC01","F06-AC02"]
open_decisions: ["DF02","DF04","DF07","DF08","DF09","DF12","MCP-D03","MCP-D04","MCP-D05","MCP-D08"]
quality_requirements: ["Q01","Q02","Q03","Q07","Q09"]
---

# UC05 — Read content

**Version:** 0.1 — draft for review. **Scope:** ANFS as a black box. This derived specification describes observable behavior, not an API or implementation. Conditional modes are not approved merely because they appear here.

## 1. Goal and actors

**Primary actor:** AI Agent.

**Observable goal:** I obtain all or part of the content, including non-textual content or derived representations, with verifiable consistency.

**Trigger:** The agent needs content, a bounded range, a usable non-textual artifact, or a representation of evidence.

## 2. Preconditions

- The agent has an intended resource reference and a content/representation selection.
- A requested representation, range unit or transfer mechanism may require an advertised capability.

Authorization and request validity are evaluated in the flows; these preconditions do not suppress negative acceptance cases.

## 3. Main success scenario (M)

1. The agent requests original content or a supported representation, optionally with range, budget and observed-content constraint.
2. ANFS resolves the reference and checks authorization and the observation constraint.
3. ANFS determines available content/representation and the actual range to return.
4. ANFS returns exact selected content or a usable authorized transfer reference, source identity, actual range and continuation/end information as applicable.
5. The agent consumes the result or retrieves the next portion, preserving the observation constraint when consistency is required.

**Related stories:** [A02](../user-stories/A-orientation/A02-locate-applicable-instructions.md), [C01](../user-stories/C-reading/C01-read-a-known-file.md), [C02](../user-stories/C-reading/C02-read-only-a-portion.md), [C04](../user-stories/C-reading/C04-access-non-textual-content.md), [C05](../user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md), [C06](../user-stories/C-reading/C06-cite-reproducible-evidence.md), [F06](../user-stories/F-verification-recovery/F06-read-a-consistent-state-during-processing.md).

## 4. Alternative flows

### UC05-A01 — Full or empty content

**At step(s):** 3–4.

Return unchanged supported text/bytes, including non-ASCII text and valid empty content. Empty content is not a missing resource.

**Related stories:** [C01](../user-stories/C-reading/C01-read-a-known-file.md).

### UC05-A02 — Bounded line or byte range

**At step(s):** 3–5.

Return the requested available range under declared boundaries; identify actual length and end of content. If limited by budget, return explicit continuation or a limit error, not false EOF.

**Related stories:** [C02](../user-stories/C-reading/C02-read-only-a-portion.md).

### UC05-A03 — Non-textual or large content

**At step(s):** 3–4.

Return original bytes or a usable authorized transfer reference without forcing all bytes into the model context. Availability depends on a defined transfer capability.

**Related stories:** [C04](../user-stories/C-reading/C04-access-non-textual-content.md).

### UC05-A04 — Derived representation

**At step(s):** 3–4.

Return available extracted text or other supported view with traceable source and positions when available. Preserve original bytes and identify extraction incompleteness.

**Related stories:** [C05](../user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md).

### UC05-A05 — Evidence and coherent continuation

**At step(s):** 4–5.

Retain identity of observed content/representation, position and scope. Subsequent constrained reads return consistent available content or explicit mismatch.

**Related stories:** [C06](../user-stories/C-reading/C06-cite-reproducible-evidence.md), [F06](../user-stories/F-verification-recovery/F06-read-a-consistent-state-during-processing.md).

### UC05-A06 — Read applicable instructions

**At step(s):** 5.

Retrieve root and nested documents identified through UC02/UC03. The harness determines precedence.

**Related stories:** [A02](../user-stories/A-orientation/A02-locate-applicable-instructions.md).

## 5. Exception flows

### UC05-E01 — Missing, forbidden or revoked reference

**At step(s):** 2.

Return a disclosure-safe outcome; no protected content is delivered.

**Related stories:** [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

### UC05-E02 — Observed content or representation no longer available

**At step(s):** 2–3.

Return explicit conflict or unavailability. The agent may restart from the current state; historical retention is not promised.

**Related stories:** [C06](../user-stories/C-reading/C06-cite-reproducible-evidence.md), [F06](../user-stories/F-verification-recovery/F06-read-a-consistent-state-during-processing.md).

### UC05-E03 — Unsupported format or unavailable extraction

**At step(s):** 3.

Return an interpretable outcome; original content remains available to authorized callers through a supported method. Never fabricate a representation.

**Related stories:** [C04](../user-stories/C-reading/C04-access-non-textual-content.md), [C05](../user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md).

### UC05-E04 — Invalid range or exceeded limits

**At step(s):** 3–4.

Return an explicit range/limit outcome; distinguish a valid range ending at EOF from a response shortened by a budget.

**Related stories:** [C02](../user-stories/C-reading/C02-read-only-a-portion.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

## 6. Postconditions

**Success:** Requested content or an explicitly bounded portion is available with identity and completeness information needed to continue or cite it.

**Minimal guarantee on failure:** No protected, invented or incoherently combined content is presented as a successful read.

## 7. Applicable business rules

- [BR-001](../business-rules/README.md#br-001) — Authorized scope
- [BR-008](../business-rules/README.md#br-008) — Content fidelity
- [BR-009](../business-rules/README.md#br-009) — Bounded and interpretable results
- [BR-011](../business-rules/README.md#br-011) — Evidence and consistent observations
- [BR-013](../business-rules/README.md#br-013) — Distinguishable failures
- [BR-014](../business-rules/README.md#br-014) — Persistence across sessions and interfaces

The rules apply wherever their antecedents hold. In particular authorization and failure disclosure apply throughout, not only in the listed exception branches.

## 8. Acceptance traceability

The individual stories remain authoritative for their Given–When–Then criteria. The table maps existing criteria to related behavioral flows at story level; it does not create new criteria or assert one-to-one executable test coverage. M denotes the main success scenario.

| Source story | Existing acceptance criteria | Related flows |
|---|---|---|
| [A02](../user-stories/A-orientation/A02-locate-applicable-instructions.md) — Locate applicable instructions | [A02-AC01](../user-stories/A-orientation/A02-locate-applicable-instructions.md#a02-ac01), [A02-AC02](../user-stories/A-orientation/A02-locate-applicable-instructions.md#a02-ac02) | M, UC05-A06 |
| [C01](../user-stories/C-reading/C01-read-a-known-file.md) — Read a known file | [C01-AC01](../user-stories/C-reading/C01-read-a-known-file.md#c01-ac01), [C01-AC02](../user-stories/C-reading/C01-read-a-known-file.md#c01-ac02) | M, UC05-A01 |
| [C02](../user-stories/C-reading/C02-read-only-a-portion.md) — Read only a portion | [C02-AC01](../user-stories/C-reading/C02-read-only-a-portion.md#c02-ac01), [C02-AC02](../user-stories/C-reading/C02-read-only-a-portion.md#c02-ac02), [C02-AC03](../user-stories/C-reading/C02-read-only-a-portion.md#c02-ac03) | M, UC05-A02, UC05-E04 |
| [C04](../user-stories/C-reading/C04-access-non-textual-content.md) — Access non-textual content | [C04-AC01](../user-stories/C-reading/C04-access-non-textual-content.md#c04-ac01), [C04-AC02](../user-stories/C-reading/C04-access-non-textual-content.md#c04-ac02) | M, UC05-A03, UC05-E03 |
| [C05](../user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md) — Retrieve a representation useful for reasoning | [C05-AC01](../user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md#c05-ac01), [C05-AC02](../user-stories/C-reading/C05-retrieve-a-representation-useful-for-reasoning.md#c05-ac02) | M, UC05-A04, UC05-E03 |
| [C06](../user-stories/C-reading/C06-cite-reproducible-evidence.md) — Cite reproducible evidence | [C06-AC01](../user-stories/C-reading/C06-cite-reproducible-evidence.md#c06-ac01), [C06-AC02](../user-stories/C-reading/C06-cite-reproducible-evidence.md#c06-ac02) | M, UC05-A05, UC05-E02 |
| [F06](../user-stories/F-verification-recovery/F06-read-a-consistent-state-during-processing.md) — Read a consistent state during processing | [F06-AC01](../user-stories/F-verification-recovery/F06-read-a-consistent-state-during-processing.md#f06-ac01), [F06-AC02](../user-stories/F-verification-recovery/F06-read-a-consistent-state-during-processing.md#f06-ac02) | M, UC05-A05, UC05-E02 |

**Supporting and cross-cutting stories referenced by flows:**

| Story | Criteria | Related flows |
|---|---|---|
| [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | [G04-AC01](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac01), [G04-AC02](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac02) | UC05-E01 |
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) | UC05-E01, UC05-E04 |

Additional rule-level traceability, including interoperability requirements, is recorded in the business-rule catalog.

## 9. Candidate interface mapping

**Direct MCP tools:** [`read`](../mcp/tools/read.md)

**Supporting MCP tools:** None.

The mapping follows the existing [MCP Tool Overview](../ANFS-MCP-tool-specification.md). Other interfaces may realize the same behavior; no MCP invocation is mandated by this specification.

## 10. Open decisions and quality considerations

**Open decisions:** DF02, DF04, DF07, DF08, DF09, DF12, MCP-D03, MCP-D04, MCP-D05, MCP-D08. See the [functional decision register](../ANFS-user-stories-ai-agent.md#9-open-functional-decisions) and [MCP decision register](../ANFS-MCP-tool-specification.md#9-open-decisions).

**Quality requirements:** Q01, Q02, Q03, Q07, Q09. See the [quality requirements](../ANFS-user-stories-ai-agent.md#8-observable-quality-requirements). Numerical targets and implementation validation remain open.

## 11. References

- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [Use Case Specifications Index](README.md)
- [Business Rules](../business-rules/README.md)
- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Documentation Consistency Review](../ANFS-documentation-review.md)

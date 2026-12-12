---
id: UC04
title: "Inspect a resource"
status: draft
actor: AI Agent
source_stories: ["C03","C06","G05"]
supporting_stories: ["G04","F04"]
business_rules: ["BR-001","BR-007","BR-011","BR-013"]
direct_mcp_tools: ["stat"]
supporting_mcp_tools: []
source_acceptance_criteria: ["C03-AC01","C03-AC02","C06-AC01","C06-AC02","G05-AC01","G05-AC02"]
open_decisions: ["DF02","DF06","DF07","DF09","MCP-D02","MCP-D05","MCP-D08"]
quality_requirements: ["Q01","Q02","Q03","Q07"]
---

# UC04 — Inspect a resource

**Version:** 0.1 — draft for review. **Scope:** ANFS as a black box. This derived specification describes observable behavior, not an API or implementation. Conditional modes are not approved merely because they appear here.

## 1. Goal and actors

**Primary actor:** AI Agent.

**Observable goal:** I know its properties, references, provenance, and available information without reading everything.

**Trigger:** The agent needs properties, provenance, or an observation of state before reading, citing, or modifying content.

## 2. Preconditions

- The agent has a workspace and known resource reference.
- Properties may be unavailable, uncertain or restricted by policy.

Authorization and request validity are evaluated in the flows; these preconditions do not suppress negative acceptance cases.

## 3. Main success scenario (M)

1. The agent requests inspection without requesting file bytes.
2. ANFS resolves the reference and checks authorization.
3. ANFS obtains visible type, size if applicable, available time-related properties, state identity and permitted metadata/provenance.
4. ANFS returns properties and identifies uncertainty or unavailable fields without transferring file content.
5. The agent chooses how to read, cite or modify the resource based on the observed state.

**Related stories:** [C03](../user-stories/C-reading/C03-inspect-without-reading-content.md), [C06](../user-stories/C-reading/C06-cite-reproducible-evidence.md), [G05](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md).

## 4. Alternative flows

### UC04-A01 — Unknown format

**At step(s):** 3–4.

Return known facts and explicit format uncertainty rather than inventing a content type.

**Related stories:** [C03](../user-stories/C-reading/C03-inspect-without-reading-content.md).

### UC04-A02 — Compare prior evidence

**At step(s):** 5.

Compare available content identity with the prior observation. Identify changed evidence without implying access to an old version.

**Related stories:** [C06](../user-stories/C-reading/C06-cite-reproducible-evidence.md).

### UC04-A03 — Inspect provenance

**At step(s):** 3–5.

Distinguish available reliable system provenance from user metadata or author assertions; instructions do not grant permissions.

**Related stories:** [G05](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md).

## 5. Exception flows

### UC04-E01 — Missing or unauthorized resource

**At step(s):** 2.

Return a disclosure-safe outcome; no hidden properties or bytes are returned.

**Related stories:** [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

### UC04-E02 — Property unavailable

**At step(s):** 3.

Mark unavailable or unknown properties instead of fabricating them.

**Related stories:** [C03](../user-stories/C-reading/C03-inspect-without-reading-content.md), [G05](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md).

## 6. Postconditions

**Success:** The agent has authorized properties and observation information sufficient for the next operation, or an explicit limitation.

**Minimal guarantee on failure:** The resource is unchanged and no protected information is disclosed.

## 7. Applicable business rules

- [BR-001](../business-rules/README.md#br-001) — Authorized scope
- [BR-007](../business-rules/README.md#br-007) — Metadata and provenance do not confer authority
- [BR-011](../business-rules/README.md#br-011) — Evidence and consistent observations
- [BR-013](../business-rules/README.md#br-013) — Distinguishable failures

The rules apply wherever their antecedents hold. In particular authorization and failure disclosure apply throughout, not only in the listed exception branches.

## 8. Acceptance traceability

The individual stories remain authoritative for their Given–When–Then criteria. The table maps existing criteria to related behavioral flows at story level; it does not create new criteria or assert one-to-one executable test coverage. M denotes the main success scenario.

| Source story | Existing acceptance criteria | Related flows |
|---|---|---|
| [C03](../user-stories/C-reading/C03-inspect-without-reading-content.md) — Inspect without reading content | [C03-AC01](../user-stories/C-reading/C03-inspect-without-reading-content.md#c03-ac01), [C03-AC02](../user-stories/C-reading/C03-inspect-without-reading-content.md#c03-ac02) | M, UC04-A01, UC04-E02 |
| [C06](../user-stories/C-reading/C06-cite-reproducible-evidence.md) — Cite reproducible evidence | [C06-AC01](../user-stories/C-reading/C06-cite-reproducible-evidence.md#c06-ac01), [C06-AC02](../user-stories/C-reading/C06-cite-reproducible-evidence.md#c06-ac02) | M, UC04-A02 |
| [G05](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md) — Recognize the provenance and authority of information | [G05-AC01](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md#g05-ac01), [G05-AC02](../user-stories/G-collaboration/G05-recognize-the-provenance-and-authority-of-information.md#g05-ac02) | M, UC04-A03, UC04-E02 |

**Supporting and cross-cutting stories referenced by flows:**

| Story | Criteria | Related flows |
|---|---|---|
| [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | [G04-AC01](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac01), [G04-AC02](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac02) | UC04-E01 |
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) | UC04-E01 |

Additional rule-level traceability, including interoperability requirements, is recorded in the business-rule catalog.

## 9. Candidate interface mapping

**Direct MCP tools:** [`stat`](../mcp/tools/stat.md)

**Supporting MCP tools:** None.

The mapping follows the existing [MCP Tool Overview](../ANFS-MCP-tool-specification.md). Other interfaces may realize the same behavior; no MCP invocation is mandated by this specification.

## 10. Open decisions and quality considerations

**Open decisions:** DF02, DF06, DF07, DF09, MCP-D02, MCP-D05, MCP-D08. See the [functional decision register](../ANFS-user-stories-ai-agent.md#9-open-functional-decisions) and [MCP decision register](../ANFS-MCP-tool-specification.md#9-open-decisions).

**Quality requirements:** Q01, Q02, Q03, Q07. See the [quality requirements](../ANFS-user-stories-ai-agent.md#8-observable-quality-requirements). Numerical targets and implementation validation remain open.

## 11. References

- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [Use Case Specifications Index](README.md)
- [Business Rules](../business-rules/README.md)
- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Documentation Consistency Review](../ANFS-documentation-review.md)

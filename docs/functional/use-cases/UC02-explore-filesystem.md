---
id: UC02
title: "Explore the filesystem"
status: draft
actor: AI Agent
source_stories: ["A02","B01","B02","B07"]
supporting_stories: ["F04","G04"]
business_rules: ["BR-001","BR-006","BR-009","BR-013"]
direct_mcp_tools: ["list","glob"]
supporting_mcp_tools: []
source_acceptance_criteria: ["A02-AC01","A02-AC02","B01-AC01","B01-AC02","B02-AC01","B02-AC02","B02-AC03","B07-AC01","B07-AC02"]
open_decisions: ["DF02","DF04","DF06","DF12","MCP-D02","MCP-D03"]
quality_requirements: ["Q01","Q02","Q05","Q07","Q09"]
---

# UC02 — Explore the filesystem

**Version:** 0.1 — draft for review. **Scope:** ANFS as a black box. This derived specification describes observable behavior, not an API or implementation. Conditional modes are not approved merely because they appear here.

## 1. Goal and actors

**Primary actor:** AI Agent.

**Observable goal:** I locate directories and paths using listing and globbing, including applicable instructions.

**Trigger:** The agent needs to understand an unfamiliar directory, find paths, or locate applicable instruction documents.

## 2. Preconditions

- An intended workspace has been identified, or the agent first establishes scope using UC01.
- The agent supplies a directory or path-selection intent; exact path grammar remains open.

Authorization and request validity are evaluated in the flows; these preconditions do not suppress negative acceptance cases.

## 3. Main success scenario (M)

1. The agent selects the workspace and directory or path pattern, optionally with a result bound.
2. ANFS validates the path/pattern and determines the authorized namespace scope.
3. ANFS enumerates eligible directory entries or matching paths, respecting depth and requested filters.
4. ANFS returns bounded, distinguishable file/directory results with continuation and coverage information where relevant.
5. The agent uses the paths for further exploration or requests content through UC05.

**Related stories:** [A02](../user-stories/A-orientation/A02-locate-applicable-instructions.md), [B01](../user-stories/B-discovery/B01-explore-a-directory.md), [B02](../user-stories/B-discovery/B02-search-by-path-pattern.md), [B07](../user-stories/B-discovery/B07-explore-large-result-sets.md).

## 4. Alternative flows

### UC02-A01 — List immediate children

**At step(s):** 3.

Return visible immediate children only, including virtual prefixes derived from authorized FileObjects. An empty Workspace root returns an empty listing, distinguishable from a nonexistent path within the disclosure policy. Persistent empty non-root directories are deferred under DM-02 (B01-AC02 partial initial scope).

**Related stories:** [B01](../user-stories/B-discovery/B01-explore-a-directory.md).

### UC02-A02 — Glob by path

**At step(s):** 3.

Apply the path pattern: recursive matching includes zero or more levels; non-recursive wildcard does not cross a path separator. Respect requested subtree and hidden-entry policy; return each path once under unchanged state.

**Related stories:** [B02](../user-stories/B-discovery/B02-search-by-path-pattern.md).

### UC02-A03 — Paginate

**At step(s):** 4–5.

For supported continuation on unchanged state, return all eligible paths without duplicates or omissions and identify the final page.

**Related stories:** [B07](../user-stories/B-discovery/B07-explore-large-result-sets.md).

### UC02-A04 — Locate instructions

**At step(s):** 5.

Locate applicable root and nested instruction documents and retain their path scope. UC05 retrieves content; the harness interprets precedence.

**Related stories:** [A02](../user-stories/A-orientation/A02-locate-applicable-instructions.md).

## 5. Exception flows

### UC02-E01 — Invalid pattern or nonexistent/non-directory target

**At step(s):** 2.

Return a distinguishable error where permitted, not a misleading successful empty listing.

**Related stories:** [B01](../user-stories/B-discovery/B01-explore-a-directory.md), [B02](../user-stories/B-discovery/B02-search-by-path-pattern.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

### UC02-E02 — Limit, invalid continuation or incomplete exploration

**At step(s):** 3–4.

Return explicit partial/unknown coverage or a limit/continuation error. Do not claim completion.

**Related stories:** [B07](../user-stories/B-discovery/B07-explore-large-result-sets.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

### UC02-E03 — Unauthorized or revoked scope

**At step(s):** 2–4.

Do not expose hidden paths, counts or metadata.

**Related stories:** [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md).

## 6. Postconditions

**Success:** The agent obtains authorized paths or a reliable empty/partial outcome and knows whether exploration can continue.

**Minimal guarantee on failure:** No protected namespace information is disclosed; failure or incomplete enumeration is not represented as complete.

## 7. Applicable business rules

- [BR-001](../business-rules/README.md#br-001) — Authorized scope
- [BR-006](../business-rules/README.md#br-006) — Explicit search coverage and freshness
- [BR-009](../business-rules/README.md#br-009) — Bounded and interpretable results
- [BR-013](../business-rules/README.md#br-013) — Distinguishable failures

The rules apply wherever their antecedents hold. In particular authorization and failure disclosure apply throughout, not only in the listed exception branches.

## 8. Acceptance traceability

The individual stories remain authoritative for their Given–When–Then criteria. The table maps existing criteria to related behavioral flows at story level; it does not create new criteria or assert one-to-one executable test coverage. M denotes the main success scenario.

| Source story | Existing acceptance criteria | Related flows |
|---|---|---|
| [A02](../user-stories/A-orientation/A02-locate-applicable-instructions.md) — Locate applicable instructions | [A02-AC01](../user-stories/A-orientation/A02-locate-applicable-instructions.md#a02-ac01), [A02-AC02](../user-stories/A-orientation/A02-locate-applicable-instructions.md#a02-ac02) | M, UC02-A04 |
| [B01](../user-stories/B-discovery/B01-explore-a-directory.md) — Explore a directory | [B01-AC01](../user-stories/B-discovery/B01-explore-a-directory.md#b01-ac01), [B01-AC02](../user-stories/B-discovery/B01-explore-a-directory.md#b01-ac02) | M, UC02-A01, UC02-E01 |
| [B02](../user-stories/B-discovery/B02-search-by-path-pattern.md) — Search by path pattern | [B02-AC01](../user-stories/B-discovery/B02-search-by-path-pattern.md#b02-ac01), [B02-AC02](../user-stories/B-discovery/B02-search-by-path-pattern.md#b02-ac02), [B02-AC03](../user-stories/B-discovery/B02-search-by-path-pattern.md#b02-ac03) | M, UC02-A02, UC02-E01 |
| [B07](../user-stories/B-discovery/B07-explore-large-result-sets.md) — Explore large result sets | [B07-AC01](../user-stories/B-discovery/B07-explore-large-result-sets.md#b07-ac01), [B07-AC02](../user-stories/B-discovery/B07-explore-large-result-sets.md#b07-ac02) | M, UC02-A03, UC02-E02 |

**Supporting and cross-cutting stories referenced by flows:**

| Story | Criteria | Related flows |
|---|---|---|
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) | UC02-E01, UC02-E02 |
| [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | [G04-AC01](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac01), [G04-AC02](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac02) | UC02-E03 |

Additional rule-level traceability, including interoperability requirements, is recorded in the business-rule catalog.

## 9. Candidate interface mapping

**Direct MCP tools:** [`list`](../mcp/tools/list.md), [`glob`](../mcp/tools/glob.md)

**Supporting MCP tools:** None.

The mapping follows the existing [MCP Tool Overview](../ANFS-MCP-tool-specification.md). Other interfaces may realize the same behavior; no MCP invocation is mandated by this specification.

## 10. Open decisions and quality considerations

**Open decisions:** DF02, DF04, DF06, DF12, MCP-D02, MCP-D03. See the [functional decision register](../ANFS-user-stories-ai-agent.md#9-open-functional-decisions) and [MCP decision register](../ANFS-MCP-tool-specification.md#9-open-decisions).

**Quality requirements:** Q01, Q02, Q05, Q07, Q09. See the [quality requirements](../ANFS-user-stories-ai-agent.md#8-observable-quality-requirements). Numerical targets and implementation validation remain open.

## 11. References

- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [Use Case Specifications Index](README.md)
- [Business Rules](../business-rules/README.md)
- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Documentation Consistency Review](../ANFS-documentation-review.md)

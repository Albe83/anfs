---
id: UC03
title: "Search content"
status: draft
actor: AI Agent
source_stories: ["A02","B03","B04","B05","B06","B07","B08"]
supporting_stories: ["F04","G04"]
business_rules: ["BR-001","BR-006","BR-009","BR-011","BR-013"]
direct_mcp_tools: ["grep","search"]
supporting_mcp_tools: ["glob"]
source_acceptance_criteria: ["A02-AC01","A02-AC02","B03-AC01","B03-AC02","B04-AC01","B04-AC02","B05-AC01","B05-AC02","B06-AC01","B06-AC02","B07-AC01","B07-AC02","B08-AC01","B08-AC02"]
open_decisions: ["DF03","DF04","DF06","DF09","DF12","MCP-D02","MCP-D03","MCP-D07"]
quality_requirements: ["Q01","Q02","Q05","Q06","Q07","Q09"]
---

# UC03 — Search content

**Version:** 0.1 — draft for review. **Scope:** ANFS as a black box. This derived specification describes observable behavior, not an API or implementation. Conditional modes are not approved merely because they appear here.

## 1. Goal and actors

**Primary actor:** AI Agent.

**Observable goal:** I find exact matches, regex matches, or semantic results, with stated filters, limits, and coverage.

**Trigger:** The agent needs evidence or relevant information without knowing which files contain it.

## 2. Preconditions

- The intended workspace and search scope are known.
- The requested query and matching intent are supplied. Supported searchable representations and limits must be declared.

Authorization and request validity are evaluated in the flows; these preconditions do not suppress negative acceptance cases.

## 3. Main success scenario (M)

1. The agent submits a query, matching intent, optional path/property filters and bounds.
2. ANFS validates the request and identifies the authorized filtered search domain.
3. ANFS evaluates the supported matching mode, distinguishing actual occurrences from ranked relevance.
4. ANFS returns bounded results with references, verifiable positions or excerpts, observed content identity and coverage/freshness information as applicable.
5. The agent selects results, continues supported pagination, or retrieves source evidence with UC05.

**Related stories:** [A02](../user-stories/A-orientation/A02-locate-applicable-instructions.md), [B03](../user-stories/B-discovery/B03-search-for-exact-text.md), [B04](../user-stories/B-discovery/B04-search-using-regular-expressions.md), [B05](../user-stories/B-discovery/B05-search-by-meaning.md), [B06](../user-stories/B-discovery/B06-combine-discovery-criteria.md), [B07](../user-stories/B-discovery/B07-explore-large-result-sets.md), [B08](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md).

## 4. Alternative flows

### UC03-A01 — Literal search

**At step(s):** 3.

Match actual literal text in the declared searchable domain; punctuation is literal and results respect scope. Return positions or verifiable excerpts.

**Related stories:** [B03](../user-stories/B-discovery/B03-search-for-exact-text.md).

### UC03-A02 — Regex search

**At step(s):** 3.

Apply the supported expression dialect. Return actual matches rather than approximate relevance.

**Related stories:** [B04](../user-stories/B-discovery/B04-search-using-regular-expressions.md).

### UC03-A03 — Search by meaning

**At step(s):** 3–4.

Return ranked candidate evidence with declared score interpretation; weak relevance is not conclusive evidence. Quality thresholds need an assessed corpus.

**Related stories:** [B05](../user-stories/B-discovery/B05-search-by-meaning.md).

### UC03-A04 — Combine criteria

**At step(s):** 2–4.

Apply path, format and metadata constraints. When combining exact and natural-language evidence, distinguish matching bases and avoid assuming comparable scores. The agent may compose searches; a dedicated hybrid algorithm is not mandatory.

**Related stories:** [B06](../user-stories/B-discovery/B06-combine-discovery-criteria.md).

### UC03-A05 — Continue exploration

**At step(s):** 4–5.

For supported continuation, preserve completeness under unchanged state; distinguish page completion from domain coverage.

**Related stories:** [B07](../user-stories/B-discovery/B07-explore-large-result-sets.md).

### UC03-A06 — Find instructions or newly saved content

**At step(s):** 4–5.

Retain instruction scope. If content discovery has not caught up with a confirmed save, indicate freshness/coverage limitations; the agent may locate the file by path through UC02/UC04.

**Related stories:** [A02](../user-stories/A-orientation/A02-locate-applicable-instructions.md), [B08](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md).

## 5. Exception flows

### UC03-E01 — Invalid pattern or unsupported mode

**At step(s):** 2–3.

Reject explicitly without substituting the requested semantics or presenting an empty result as success.

**Related stories:** [B04](../user-stories/B-discovery/B04-search-using-regular-expressions.md), [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md).

### UC03-E02 — Unsearchable, unindexed, stale or incomplete evidence

**At step(s):** 3–4.

Declare incomplete/unknown coverage as appropriate. Mark known stale evidence or omit it with a freshness indication; never invent an excerpt.

**Related stories:** [A02](../user-stories/A-orientation/A02-locate-applicable-instructions.md), [B07](../user-stories/B-discovery/B07-explore-large-result-sets.md), [B08](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md).

### UC03-E03 — No matches or insufficient relevance

**At step(s):** 4.

Distinguish valid empty results from unavailable/incomplete search. Do not claim that a ranked result proves an answer.

**Related stories:** [A02](../user-stories/A-orientation/A02-locate-applicable-instructions.md), [B05](../user-stories/B-discovery/B05-search-by-meaning.md), [B07](../user-stories/B-discovery/B07-explore-large-result-sets.md).

### UC03-E04 — Unauthorized or revoked result

**At step(s):** 2–5.

Exclude protected information, including revealing counts; recheck authorization on continuation and evidence retrieval.

**Related stories:** [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md).

## 6. Postconditions

**Success:** The agent receives scoped evidence or an interpretable empty/partial result. Exact and ranked results are distinguishable.

**Minimal guarantee on failure:** Unsupported or incomplete search is explicit; no unauthorized resource or invented evidence is returned.

## 7. Applicable business rules

- [BR-001](../business-rules/README.md#br-001) — Authorized scope
- [BR-006](../business-rules/README.md#br-006) — Explicit search coverage and freshness
- [BR-009](../business-rules/README.md#br-009) — Bounded and interpretable results
- [BR-011](../business-rules/README.md#br-011) — Evidence and consistent observations
- [BR-013](../business-rules/README.md#br-013) — Distinguishable failures

The rules apply wherever their antecedents hold. In particular authorization and failure disclosure apply throughout, not only in the listed exception branches.

## 8. Acceptance traceability

The individual stories remain authoritative for their Given–When–Then criteria. The table maps existing criteria to related behavioral flows at story level; it does not create new criteria or assert one-to-one executable test coverage. M denotes the main success scenario.

| Source story | Existing acceptance criteria | Related flows |
|---|---|---|
| [A02](../user-stories/A-orientation/A02-locate-applicable-instructions.md) — Locate applicable instructions | [A02-AC01](../user-stories/A-orientation/A02-locate-applicable-instructions.md#a02-ac01), [A02-AC02](../user-stories/A-orientation/A02-locate-applicable-instructions.md#a02-ac02) | M, UC03-A06, UC03-E02, UC03-E03 |
| [B03](../user-stories/B-discovery/B03-search-for-exact-text.md) — Search for exact text | [B03-AC01](../user-stories/B-discovery/B03-search-for-exact-text.md#b03-ac01), [B03-AC02](../user-stories/B-discovery/B03-search-for-exact-text.md#b03-ac02) | M, UC03-A01 |
| [B04](../user-stories/B-discovery/B04-search-using-regular-expressions.md) — Search using regular expressions | [B04-AC01](../user-stories/B-discovery/B04-search-using-regular-expressions.md#b04-ac01), [B04-AC02](../user-stories/B-discovery/B04-search-using-regular-expressions.md#b04-ac02) | M, UC03-A02, UC03-E01 |
| [B05](../user-stories/B-discovery/B05-search-by-meaning.md) — Search by meaning | [B05-AC01](../user-stories/B-discovery/B05-search-by-meaning.md#b05-ac01), [B05-AC02](../user-stories/B-discovery/B05-search-by-meaning.md#b05-ac02) | M, UC03-A03, UC03-E03 |
| [B06](../user-stories/B-discovery/B06-combine-discovery-criteria.md) — Combine discovery criteria | [B06-AC01](../user-stories/B-discovery/B06-combine-discovery-criteria.md#b06-ac01), [B06-AC02](../user-stories/B-discovery/B06-combine-discovery-criteria.md#b06-ac02) | M, UC03-A04 |
| [B07](../user-stories/B-discovery/B07-explore-large-result-sets.md) — Explore large result sets | [B07-AC01](../user-stories/B-discovery/B07-explore-large-result-sets.md#b07-ac01), [B07-AC02](../user-stories/B-discovery/B07-explore-large-result-sets.md#b07-ac02) | M, UC03-A05, UC03-E02, UC03-E03 |
| [B08](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md) — Understand search freshness and coverage | [B08-AC01](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md#b08-ac01), [B08-AC02](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md#b08-ac02) | M, UC03-A06, UC03-E02 |

**Supporting and cross-cutting stories referenced by flows:**

| Story | Criteria | Related flows |
|---|---|---|
| [F04](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md) | [F04-AC01](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac01), [F04-AC02](../user-stories/F-verification-recovery/F04-distinguish-errors-and-limits.md#f04-ac02) | UC03-E01 |
| [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | [G04-AC01](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac01), [G04-AC02](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac02) | UC03-E04 |

Additional rule-level traceability, including interoperability requirements, is recorded in the business-rule catalog.

## 9. Candidate interface mapping

**Direct MCP tools:** [`grep`](../mcp/tools/grep.md), [`search`](../mcp/tools/search.md)

**Supporting MCP tools:** [`glob`](../mcp/tools/glob.md)

The mapping follows the existing [MCP Tool Overview](../ANFS-MCP-tool-specification.md). Other interfaces may realize the same behavior; no MCP invocation is mandated by this specification.

## 10. Open decisions and quality considerations

**Open decisions:** DF03, DF04, DF06, DF09, DF12, MCP-D02, MCP-D03, MCP-D07. See the [functional decision register](../ANFS-user-stories-ai-agent.md#9-open-functional-decisions) and [MCP decision register](../ANFS-MCP-tool-specification.md#9-open-decisions).

**Quality requirements:** Q01, Q02, Q05, Q06, Q07, Q09. See the [quality requirements](../ANFS-user-stories-ai-agent.md#8-observable-quality-requirements). Numerical targets and implementation validation remain open.

## 11. References

- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [Use Case Specifications Index](README.md)
- [Business Rules](../business-rules/README.md)
- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Documentation Consistency Review](../ANFS-documentation-review.md)

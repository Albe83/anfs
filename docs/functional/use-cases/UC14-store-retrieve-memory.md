---
id: UC14
title: "Store and retrieve memory"
status: draft
actor: AI Agent
source_stories: ["H02","H03","H04"]
supporting_stories: ["G04","F01","B08","F02"]
business_rules: ["BR-001","BR-002","BR-003","BR-004","BR-005","BR-006","BR-007","BR-009","BR-010","BR-011","BR-013","BR-014"]
direct_mcp_tools: ["append"]
supporting_mcp_tools: ["search","read","write","edit","delete","set_metadata"]
source_acceptance_criteria: ["H02-AC01","H02-AC02","H03-AC01","H03-AC02","H04-AC01","H04-AC02"]
open_decisions: ["DF06","DF07","DF09","DF10","DF12","MCP-D03","MCP-D05","MCP-D07","MCP-D08"]
quality_requirements: ["Q01","Q04","Q05","Q06","Q07","Q08"]
---

# UC14 — Store and retrieve memory

**Version:** 0.1 — draft for review. **Scope:** ANFS as a black box. This derived specification describes observable behavior, not an API or implementation. Conditional modes are not approved merely because they appear here.

## 1. Goal and actors

**Primary actor:** AI Agent.

**Observable goal:** I record selected knowledge, retrieve it by relevance, and distinguish temporary from durable resources.

**Trigger:** The agent identifies reusable knowledge, needs relevant past information, or must correct/clean up previously saved material.

## 2. Preconditions

- An authorized persistent workspace exists.
- The agent or harness decides what knowledge to retain and how to classify it; no autonomous memory subsystem is assumed.

Authorization and request validity are evaluated in the flows; these preconditions do not suppress negative acceptance cases.

## 3. Main success scenario (M)

1. The agent identifies selected knowledge and relevant context.
2. The agent saves or updates it as ordinary persistent resources, optionally with metadata or an explicit organizational convention.
3. ANFS confirms resulting resources under applicable mutation guarantees.
4. In a later task the agent submits a bounded discovery query or resolves a known reference.
5. ANFS returns authorized relevant references/excerpts or explicit coverage limitations; the agent reads source content if needed.
6. The agent uses, corrects or removes information through ordinary filesystem operations according to its authority and retention policy.

**Related stories:** [H02](../user-stories/H-memory-continuity/H02-retain-selective-memory.md), [H03](../user-stories/H-memory-continuity/H03-retrieve-only-the-memory-i-need.md), [H04](../user-stories/H-memory-continuity/H04-distinguish-temporary-materials-from-durable-knowledge.md).

## 4. Alternative flows

### UC14-A01 — Store selected experience

**At step(s):** 1–3.

Save a note with enough context to retrieve it in later work. Use ordinary creation/edit/append and metadata where supported.

**Related stories:** [H02](../user-stories/H-memory-continuity/H02-retain-selective-memory.md).

### UC14-A02 — Retrieve limited relevant memory

**At step(s):** 4–5.

Return a bounded set of relevant references/excerpts; the agent can deepen an insufficient excerpt by reading authorized original content.

**Related stories:** [H03](../user-stories/H-memory-continuity/H03-retrieve-only-the-memory-i-need.md).

### UC14-A03 — Correct obsolete knowledge

**At step(s):** 6.

Correct or remove authorized notes; current point state reflects the change and search converges under declared freshness guarantees.

**Related stories:** [H02](../user-stories/H-memory-continuity/H02-retain-selective-memory.md).

### UC14-A04 — Distinguish provisional and durable materials

**At step(s):** 2–6.

Use path or metadata conventions to classify drafts and deliverables; selective cleanup leaves durable materials intact. If known expiration applies, expose it so the agent can choose authorized retention. Automatic expiration is not assumed.

**Related stories:** [H04](../user-stories/H-memory-continuity/H04-distinguish-temporary-materials-from-durable-knowledge.md).

## 5. Exception flows

### UC14-E01 — Unauthorized or incomplete memory mutation

**At step(s):** 2–3.

Apply ordinary authorization and mutation rules; do not confirm incomplete resources.

**Related stories:** [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md), [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md).

### UC14-E02 — Insufficient relevance or incomplete/stale discovery

**At step(s):** 4–5.

Return a bounded, interpretable outcome and coverage/freshness limits. Do not claim irrelevant or stale knowledge is a verified answer.

**Related stories:** [H03](../user-stories/H-memory-continuity/H03-retrieve-only-the-memory-i-need.md), [B08](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md).

### UC14-E03 — Conflicting update or protected cleanup target

**At step(s):** 6.

Preserve competing/protected content and unrelated durable materials; reconcile if appropriate.

**Related stories:** [H04](../user-stories/H-memory-continuity/H04-distinguish-temporary-materials-from-durable-knowledge.md), [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md).

## 6. Postconditions

**Success:** Selected knowledge is persistent and retrievable within supported discovery guarantees; corrections and cleanup affect only intended resources.

**Minimal guarantee on failure:** No unauthorized memory access or silent destruction of unrelated material occurs. Retrieval uncertainty remains explicit.

## 7. Applicable business rules

- [BR-001](../business-rules/README.md#br-001) — Authorized scope
- [BR-002](../business-rules/README.md#br-002) — Observable confirmed mutations
- [BR-003](../business-rules/README.md#br-003) — No incomplete content presented as complete
- [BR-004](../business-rules/README.md#br-004) — Conditional mutation correctness
- [BR-005](../business-rules/README.md#br-005) — Identified operation recovery
- [BR-006](../business-rules/README.md#br-006) — Explicit search coverage and freshness
- [BR-007](../business-rules/README.md#br-007) — Metadata and provenance do not confer authority
- [BR-009](../business-rules/README.md#br-009) — Bounded and interpretable results
- [BR-010](../business-rules/README.md#br-010) — Safe namespace intent
- [BR-011](../business-rules/README.md#br-011) — Evidence and consistent observations
- [BR-013](../business-rules/README.md#br-013) — Distinguishable failures
- [BR-014](../business-rules/README.md#br-014) — Persistence across sessions and interfaces

The rules apply wherever their antecedents hold. In particular authorization and failure disclosure apply throughout, not only in the listed exception branches.

## 8. Acceptance traceability

The individual stories remain authoritative for their Given–When–Then criteria. The table maps existing criteria to related behavioral flows at story level; it does not create new criteria or assert one-to-one executable test coverage. M denotes the main success scenario.

| Source story | Existing acceptance criteria | Related flows |
|---|---|---|
| [H02](../user-stories/H-memory-continuity/H02-retain-selective-memory.md) — Retain selective memory | [H02-AC01](../user-stories/H-memory-continuity/H02-retain-selective-memory.md#h02-ac01), [H02-AC02](../user-stories/H-memory-continuity/H02-retain-selective-memory.md#h02-ac02) | M, UC14-A01, UC14-A03 |
| [H03](../user-stories/H-memory-continuity/H03-retrieve-only-the-memory-i-need.md) — Retrieve only the memory I need | [H03-AC01](../user-stories/H-memory-continuity/H03-retrieve-only-the-memory-i-need.md#h03-ac01), [H03-AC02](../user-stories/H-memory-continuity/H03-retrieve-only-the-memory-i-need.md#h03-ac02) | M, UC14-A02, UC14-E02 |
| [H04](../user-stories/H-memory-continuity/H04-distinguish-temporary-materials-from-durable-knowledge.md) — Distinguish temporary materials from durable knowledge | [H04-AC01](../user-stories/H-memory-continuity/H04-distinguish-temporary-materials-from-durable-knowledge.md#h04-ac01), [H04-AC02](../user-stories/H-memory-continuity/H04-distinguish-temporary-materials-from-durable-knowledge.md#h04-ac02) | M, UC14-A04, UC14-E03 |

**Supporting and cross-cutting stories referenced by flows:**

| Story | Criteria | Related flows |
|---|---|---|
| [G04](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md) | [G04-AC01](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac01), [G04-AC02](../user-stories/G-collaboration/G04-respect-permissions-in-all-forms-of-discovery.md#g04-ac02) | UC14-E01 |
| [F01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md) | [F01-AC01](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac01), [F01-AC02](../user-stories/F-verification-recovery/F01-determine-the-outcome-of-a-mutation.md#f01-ac02) | UC14-E01 |
| [B08](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md) | [B08-AC01](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md#b08-ac01), [B08-AC02](../user-stories/B-discovery/B08-understand-search-freshness-and-coverage.md#b08-ac02) | UC14-E02 |
| [F02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md) | [F02-AC01](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md#f02-ac01), [F02-AC02](../user-stories/F-verification-recovery/F02-avoid-overwriting-others-work.md#f02-ac02) | UC14-E03 |

Additional rule-level traceability, including interoperability requirements, is recorded in the business-rule catalog.

## 9. Candidate interface mapping

**Direct MCP tools:** [`append`](../mcp/tools/append.md)

**Supporting MCP tools:** [`search`](../mcp/tools/search.md), [`read`](../mcp/tools/read.md), [`write`](../mcp/tools/write.md), [`edit`](../mcp/tools/edit.md), [`delete`](../mcp/tools/delete.md), [`set_metadata`](../mcp/tools/set_metadata.md)

The mapping follows the existing [MCP Tool Overview](../ANFS-MCP-tool-specification.md). Other interfaces may realize the same behavior; no MCP invocation is mandated by this specification.

## 10. Open decisions and quality considerations

**Open decisions:** DF06, DF07, DF09, DF10, DF12, MCP-D03, MCP-D05, MCP-D07, MCP-D08. See the [functional decision register](../ANFS-user-stories-ai-agent.md#9-open-functional-decisions) and [MCP decision register](../ANFS-MCP-tool-specification.md#9-open-decisions).

**Quality requirements:** Q01, Q04, Q05, Q06, Q07, Q08. See the [quality requirements](../ANFS-user-stories-ai-agent.md#8-observable-quality-requirements). Numerical targets and implementation validation remain open.

## 11. References

- [Use Case Catalog](../ANFS-use-case-diagram.md)
- [Use Case Specifications Index](README.md)
- [Business Rules](../business-rules/README.md)
- [User Stories Overview](../ANFS-user-stories-ai-agent.md)
- [Documentation Consistency Review](../ANFS-documentation-review.md)

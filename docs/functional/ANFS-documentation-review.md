# ANFS — Documentation Consistency Review

| Attribute | Value |
|---|---|
| Date | December 12, 2026 |
| Scope | Functional documentation, formal diagrams, and candidate MCP interface |
| Reviewed baseline | [c6e9e271](https://github.com/Albe83/anfs/commit/c6e9e271a36d14a132aa9c20cc9e603ef02797ca22ca6ce0d217ad6ee6e7801b) |
| Status | Documentation consistency reviewed; product and implementation decisions remain open |
| Language | English |

## 1. Review conclusion

The functional baseline is structurally coherent: 47 user stories in nine epics, 97 stable acceptance criteria, 15 use cases, and 18 candidate MCP tools. The decomposition preserved the original functional content. The candidate interface is suitable for further review, not yet for unconditional API freeze or implementation acceptance.

The review distinguishes **documentary consistency** (identifiers, links, classifications, and traceability), **contract coherence** (compatible observable semantics), and **functional validation** (evidence that a real implementation meets the requirements). Only the first two are addressed here. No server, schema bundle, benchmark run, or acceptance-test execution exists in the reviewed baseline.

## 2. Checks performed

| Check | Result |
|---|---|
| Individual story texts compared against the pre-split English baseline at commit 5420069a | 47/47 preserved, including contextual and functional notes; formatting-only decomposition allowed |
| Acceptance criterion text and stable identifiers | 97/97 preserved; unique within each story |
| Story titles, priorities and evidence classification | 47/47 consistent; P0: 24, P1: 21, P2: 2 |
| Story front matter traceability | 47/47 matched the existing use-case mapping and explicit tool-story associations, with inferred support and cross-cutting scope distinguished |
| Epic indexes and overview | Nine indexes; 47 stories and 97 criteria accounted for |
| Individual tool specifications compared against the original monolithic candidate contract at commit 13255cdb | 18/18 preserved before the corrections in this review |
| Tool priorities and use-case coverage | 12 P0, 5 P1, 1 P2; all 15 use cases mapped. This is traceability, not delivery coverage. |
| General use-case diagram | All 15 identifiers and labels agree across the catalog, Mermaid, PlantUML and SVG; PlantUML associations checked |
| Local file links | Story and epic link targets checked against repository paths; new navigation and references use existing or newly added paths |
| MCP reference | The official dated Tools specification was consulted for the input/output schema, structured result and tool error distinction. A final negotiated protocol version has not been selected. |

The front matter was checked using its current simple key/value and JSON-compatible array representation, not a general-purpose YAML parser. External harness references were not re-audited for currency, and the diagrams were not rendered through PlantUML during this review.

## 3. Corrected findings

| ID | Severity | Finding and correction |
|---|---|---|
| REV-01 | Medium | The root README did not expose the functional documentation. Added navigation and explicit documentation authority and English-language conventions. |
| REV-02 | Medium | The use-case catalog and tool documents referred to story identifiers without direct navigation to the individual documents. Added links while preserving the original associations and stable identifiers. |
| REV-03 | Medium | The tool/use-case mapping mixed direct and supporting associations. The overview and individual tool traceability tables now label those roles using the pre-existing tool specifications and composite mappings. Removed an accidental hyperlink from the UC15 title. |
| REV-04 | Low | The inline PlantUML source duplicated the standalone formal source. The standalone file is now the sole maintained source, and UC03 has a corresponding formal detail source. |
| REV-05 | Medium | The append example encoded a literal backslash-n instead of a newline. Corrected the JSON example; its decoded content begins with a newline. The result also identifies both resource and content revisions. |
| REV-06 | High | Mutation recovery could be misread as rechecking the current revision before resolving a previously recorded successful operation. Clarified same-intent recovery, authorization, ordering of outcome resolution, and the prevention of stale resource tokens authorizing a delete/recreate replacement. No new mutation mechanism is selected. |
| REV-07 | High | A bounded read could be misread as fully satisfying a requested range or reaching EOF. Clarified the actual returned range, continuation and explicit failure semantics; fixed the 50-line example interpretation. |
| REV-08 | High | Search coverage could be mistaken for complete coverage of all requested resources even when some were unindexed or unsupported. Clarified coverage within the authorized filtered scope, known stale evidence, and advertised default search modes. Exact grep semantics do not imply unconditional freshness. |
| REV-09 | High | The transfer-reference language conflated a logical reference and a delegated credential. Clarified the distinction and recorded revocation, scope, integrity and completion as unresolved release dependencies. |
| REV-10 | Medium | The status lookup could conflate a failed earlier mutation with failure of the current lookup. Clarified the two outcomes and the dependency on a final result envelope. Clarified conditional support for partial multi-resource outcomes, grouped operation ordering and same-path behavior. |
| REV-11 | High | Original-byte identity alone cannot guarantee stable positions in a regenerated derived representation. Clarified the need for stable representation identity or an explicit indication that consistent retrieval is unavailable. The exact token and schema remain undecided. |

Severity indicates the impact of the ambiguity if implemented incorrectly, not a vulnerability observed in a deployed system. The corrections clarify existing functional intent; no story text, acceptance criterion, tool identifier, priority, or use-case association has been intentionally changed. Candidate contract refinements remain subject to product review.

## 4. Remaining design and validation gaps

| ID | Priority before affected capability is frozen | Related requirements | Remaining work |
|---|---|---|---|
| GAP-01 | Release dependency for the full P0 content contract | C04, D05, G04; MCP-D04, MCP-D08 | Define how a harness obtains, consumes and produces authorized large-content transfer references, with integrity, completion, expiry and revocation semantics. Inline text/base64 alone is insufficient for the large-artifact workflow. |
| GAP-02 | Release dependency for safe mutation/recovery | F01–F04, D04; MCP-D01, MCP-D05 | Decide how operation identities are generated and retained by harnesses, the recovery window, result envelope, retry behavior after expiration, and observation-token scope. Test response loss and concurrent writes. |
| GAP-03 | Release dependency for the exact discovery contract | B03, B04, B07, B08; MCP-D02, MCP-D03 | Define searchable text domain, literal/regex behavior, coverage, freshness, and stable pagination. A lexical full-text index is not equivalent to exact grep. Measure the required behavior against representative files. |
| GAP-04 | Release dependency for supported range/derived modes | C02, C05, C06, F06; MCP-D03 | Define byte/line/page boundaries, budget semantics and stable representation references. Separate original bytes from extracted or rendered views. |
| GAP-05 | Release dependency for affected multi-resource modes | D06, E01, E02, E03, E04; MCP-D06 | Decide atomicity, subtree preconditions, partial outcomes, failure propagation, overwrite and same-path behavior. Reject unsupported guarantees before execution. |
| GAP-06 | Product decision and integration validation | G01–G05, I01, I02; MCP-D08, DF08 | Clarify workspace/permission provisioning, cross-workspace transfer and traditional-tool interoperability. The catalog assumes preexisting authorized areas; it does not define an access-grant tool or prove POSIX/FUSE compatibility. |
| GAP-07 | P1/P2 capability validation | B05, H03, H05; MCP-D07, MCP-D09 | Evaluate ranked search quality and freshness, then define change checkpoint, deduplication, retention and resynchronization semantics. |
| GAP-08 | Documentation and specification maturity | All use cases; MCP-D01, MCP-D10 | Write the 15 textual use-case specifications, review functional decisions with the product owner, produce machine-readable MCP schemas, and validate actual harness behavior. |

The proposed 13-tool baseline (P0 plus search) and 15-tool first meaningful release (plus copy and set_metadata) remain hypotheses. In particular, declaring a tool P0 does not imply that every mode is P0 or that the associated functional gap has been closed.

## 5. Document ownership and future consistency checks

| Source | Authoritative for |
|---|---|
| [Individual user stories](ANFS-user-stories-ai-agent.md#6-user-story-catalog) | Functional intent and stable acceptance criteria |
| [Use-case catalog](ANFS-use-case-diagram.md#3-catalog-and-traceability) | Derived use-case associations; cross-cutting requirements are recorded separately |
| [MCP Tool Overview](ANFS-MCP-tool-specification.md) | Catalog, priorities, and direct/supporting mapping |
| [Shared Contract](mcp/shared-contract.md) | Cross-cutting candidate interface semantics |
| Individual tool specifications | Tool-specific functional contracts and examples |
| PlantUML sources | Formal diagram models; Mermaid and SVG are readable views |

A future automated documentation validator should parse YAML and Markdown, detect dangling relative links and anchors, ensure identifier uniqueness and consistency, compare forward/reverse traceability and count acceptance criteria, validate JSON examples against the finalized schemas, and render/check PlantUML outputs. This review used one-off checks and does not add a validator or CI pipeline.

## 6. Review limitations

- The general SVG was generated independently of the PlantUML renderer in the earlier work. Its model labels were checked; native rendering, visual layout and UML conformance were not tested. The new UC03 detail has a formal PlantUML source but no rendered SVG.
- No claims of implementation readiness, security certification, actual harness interoperability, or test coverage follow from the document checks.
- No architecture decisions about Dapr, PostgreSQL, S3, actor coordination, or deployment were introduced. The documentation remains a black-box functional baseline with candidate interface semantics.
- The six end-to-end scenarios and nine quality requirements remain intact; their execution and quantitative targets are not validated.

See the [repository documentation index](../../README.md) for the current entry points.

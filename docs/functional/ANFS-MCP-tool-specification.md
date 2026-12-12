# ANFS — MCP Tool Specification

| Attribute | Value |
|---|---|
| Product | Agent Native Filesystem (ANFS) |
| Document | Agent-facing functional interface specification |
| Version | 0.1 — draft for review |
| Date | December 12, 2026 |
| Status | Candidate contract, not an approved or implemented API |
| Primary actor | AI Agent |
| Sources | [AI Agent User Stories](ANFS-user-stories-ai-agent.md), [Use Case Diagram](ANFS-use-case-diagram.md) |

## 1. Purpose and scope

The ANFS MCP server exposes filesystem capabilities as tools that express an agent's intent. An agent should be able to discover information, retrieve only relevant context, create or modify resources, verify the outcome, and resume work without knowing the internal implementation of ANFS.

The contract is independent of storage technologies, internal services, object identifiers, actor coordination, indexing pipelines, and deployment topology. Tool names below are proposed MCP names, not internal API names. A host may qualify names with a server-specific prefix.

This document defines candidate functional semantics, logical parameters, response shapes, and acceptance conditions. It is not a machine-readable JSON Schema bundle, a transport specification, an implementation, or a commitment to release dates. Examples are illustrative. Historical version retrieval is outside the current scope.

## 2. Design principles

- Express one recognizable agent intent per tool.
- Favor familiar filesystem and coding-agent vocabulary.
- Distinguish namespace discovery, exact content matching, and ranked retrieval.
- Make context consumption controllable; never silently truncate results.
- Make mutations explicit, conditional where appropriate, and recoverable after ambiguous outcomes.
- Preserve the original content of textual and binary resources.
- Apply authorization consistently to every operation and result, including excerpts, metadata, counts, and references.
- Compose higher-level behaviors such as memory, handover, and task resumption from ordinary filesystem capabilities rather than imposing specialized workflows.
- Advertise only supported tools and modes. Do not silently downgrade requested guarantees.

## 3. Tool catalog

| Tool | Agent-facing description | Domain | Priority |
|---|---|---|---|
| `workspaces` | Discover accessible workspaces and their capabilities. | Orientation | P0 |
| `stat` | Inspect resource properties and metadata without retrieving content. | Orientation | P0 |
| `list` | List directory entries. | Discovery | P0 |
| `glob` | Find resources matching a path pattern. | Discovery | P0 |
| `grep` | Find exact or regular-expression matches in file content. | Discovery | P0 |
| `search` | Retrieve relevant content using lexical, semantic, or hybrid search. | Discovery | P1 |
| `read` | Retrieve complete or partial resource content. | Content access | P0 |
| `write` | Create a file or replace its entire content. | Content mutation | P0 |
| `edit` | Apply targeted changes to existing content. | Content mutation | P0 |
| `append` | Add content without replacing existing data. | Content mutation | P1 |
| `apply_patch` | Apply coordinated changes across multiple resources. | Content mutation | P1 |
| `mkdir` | Create a directory. | Namespace | P0 |
| `move` | Move or rename a resource. | Namespace | P0 |
| `copy` | Create an independent copy of a resource. | Namespace | P1 |
| `delete` | Remove a resource from the namespace. | Namespace | P0 |
| `set_metadata` | Update structured resource metadata. | Metadata | P1 |
| `operation_status` | Determine the outcome of an uncertain or pending operation. | Recovery | P0 |
| `changes` | Discover relevant resource changes since a known observation. | Awareness | P2 |

There are 18 candidate tools: 12 P0, 5 P1, and 1 P2. The P0 set plus `search` forms a proposed 13-tool initial functional baseline. Adding `copy` and `set_metadata` produces the proposed 15-tool first meaningful release. This is a prioritization hypothesis, not a binding roadmap. Priority applies to tools as a whole; individual modes can have different priorities (for example, exact grep is P0, regex is P1, and binary range editing is P2).

## 4. Shared contract

### 4.1 Conventions and types

Notation in parameter tables: **R** = required, **O** = optional, **C** = conditionally required. Defaults below are proposed. All strings and identifiers are UTF-8 unless specified otherwise.

| Field / type | Proposed semantics |
|---|---|
| `workspace: string` | Opaque workspace identifier, never inferred from a path. Explicit on scoped calls. |
| `path: string` | Absolute workspace-relative logical path, rooted at `/`. Not a host path or storage key. |
| `revision: string` | Opaque resource-state token. Changes on observable resource mutations; not a historical version identifier. |
| `expected_revision: string` | Preconditions for modifying the exact observed resource state. Not a request to retrieve history. |
| `content_revision: string` | Opaque identifier of observed file bytes, used for coherent reads and evidence. Metadata-only updates need not change it. |
| `expected_content_revision: string` | Require the selected content to match a prior observation, or report a conflict. |
| `operation_id: string` | Client-generated identifier for a logical mutation, chosen before submission; reuse only for the same intent. |
| `limit: integer` | Positive maximum number of returned entries, subject to declared server limits. |
| `cursor: string` | Opaque continuation token scoped to the original query and authorized caller. |
| `max_bytes: integer` | Positive response-content budget, distinct from a result-count limit. Exact wire/token budgets are open. |
| `filters: object` | Structured metadata and resource-property predicates; never raw SQL or arbitrary executable expressions. |
| `ContentInput` | Tagged union: inline UTF-8 text, inline base64 bytes, or an authorized transfer reference. |
| `ResourceRef` | Workspace and path, optionally with revision/content revision and a position or range. |

The initial path proposal uses a single canonical slash-separated representation, rejects traversal beyond the workspace root, and resolves authorization against the canonical resource. The complete rules for case sensitivity, Unicode normalization, hidden entries, symbolic references, and directory behavior remain open (DF02). No client should rely on unagreed semantics.

The root cannot be removed, moved, or overwritten through ordinary file tools. Cross-workspace move/copy is not part of this initial contract. Sharing across existing authorized areas remains possible within a workspace. Any future cross-workspace transfer requires explicit authorization and semantics.

For text reads and edits, offsets and line boundaries must have a documented meaning. Candidate convention: line and page numbers are one-based; byte offsets are zero-based; count specifies length; byte ranges refer to original bytes, not base64 characters. Text operations do not silently normalize line endings or encoding. Non-UTF-8 text handling is an open format policy.

### 4.2 Common resource representation

A resource descriptor may contain:

```json
{
  "workspace": "sre",
  "path": "/knowledge/runbook.md",
  "type": "file",
  "size": 18340,
  "content_type": "text/markdown",
  "revision": "r_8f3a12",
  "content_revision": "c_927a",
  "modified_at": "2026-12-12T10:00:00Z",
  "metadata": {
    "status": "validated",
    "topic": "networking"
  }
}
```

Fields applicable only to file content are absent for directories. Unavailable properties are omitted or explicitly marked unknown, never fabricated. System-derived provenance and timestamps are distinguishable from user-supplied metadata. Metadata disclosure is permission-sensitive. A resource descriptor does not grant access.

### 4.3 Results and pagination

Use a structured JSON object as the logical result, including for collection results. This shape is compatible with older clients that require structured results to be objects. A successful discovery response can look like:

```json
{
  "status": "ok",
  "items": [],
  "page": {
    "has_more": false,
    "next_cursor": null
  },
  "coverage": "complete"
}
```

Collection tools return stable ordering under unchanged state. Continuation tokens are bound to query parameters and authorization scope. No duplicates or omissions are permitted under an unchanged state; if concurrent mutations make that guarantee unavailable, report the limitation or invalidate the cursor. Every continuation rechecks authorization.

Distinguish page completion (whether another page exists) from search coverage (whether the eligible search domain was fully considered). Proposed coverage values: `complete`, `partial`, `unknown`, interpreted only within the caller's authorized scope. Zero matches is not an error and does not imply complete coverage. Ranked-search coverage is coverage of the available searchable domain, not a guarantee of exhaustive semantic recall.

Text and excerpts are bounded by declared limits; return continuation information or an explicit limit error. A byte budget is not a tokenizer-specific guarantee. Numeric defaults and maximum sizes are to be established through agentic workload measurements.

A mutation result can look like:

```json
{
  "status": "completed",
  "operation_id": "op_agent_001",
  "resources": [
    {
      "workspace": "sre",
      "path": "/reports/incident.md",
      "action": "created",
      "revision": "r_19b",
      "content_revision": "c_a34"
    }
  ]
}
```

A completed mutation is durable within the declared service guarantees and visible to subsequent authorized point reads unless a newer state has intervened. Search may converge later. For a delete, return a deletion outcome rather than a live resource revision. Do not present an incomplete write or a pending operation as completed.

### 4.4 Concurrency, idempotency, and recovery

All mutation tools accept a client-generated `operation_id`; it is required in this candidate contract. The operation identity is scoped to the authenticated principal and workspace. Reusing an identifier with a different logical request returns a conflict. Authorization is checked on retries and status queries; a previously authorized result must not become a disclosure channel after revocation.

Existing-resource replacements, targeted edits, moves, deletes, and metadata updates require a matching `expected_revision` in the proposed safe baseline. Explicit overwrites also require the observed destination revision. Create-only operations require that the destination does not exist. Append uses its own atomic addition semantics and does not require the caller to have read the preceding bytes; an optional revision constraint may be used when the caller needs it.

For recursive namespace operations, a source revision alone does not establish that descendants are unchanged. Recursive operations require separately defined subtree consistency and conflict semantics; until supported, reject requests requiring such guarantees. Do not claim multi-resource atomicity solely from per-resource preconditions.

Idempotency is a bounded service guarantee: publish the recovery window and distinguish unknown/expired identities from known failures. Do not assume safe repetition after the window. An operation that was applied but lost its response must not be duplicated by a retry within the guarantee.

### 4.5 Error taxonomy

Errors have a machine-readable code and concise agent-facing message; safe details and retry guidance are optional.

| Code | Meaning / expected agent behavior |
|---|---|
| `NOT_FOUND` | Resource unavailable or nonexistent; verify the reference. |
| `ALREADY_EXISTS` | Create-only destination is occupied; choose another path or explicitly request replacement. |
| `PERMISSION_DENIED` | Operation is not authorized, where disclosure is permitted. |
| `REVISION_CONFLICT` | A resource differs from the observed state; reread and reconcile. |
| `AMBIGUOUS_MATCH` | Target text is not uniquely identified; refine the edit. |
| `MATCH_NOT_FOUND` | Expected edit text does not exist; reread. |
| `INVALID_ARGUMENT` | Request is malformed or inconsistent; correct it. |
| `INVALID_PATTERN` | Glob or regex is invalid; correct the pattern. |
| `NOT_A_DIRECTORY` | Directory operation targets a different resource type. |
| `DIRECTORY_NOT_EMPTY` | Non-recursive removal targets a non-empty directory. |
| `LIMIT_EXCEEDED` | A declared resource, result, or processing limit is exceeded. |
| `UNSUPPORTED_OPERATION` | Requested mode or guarantee is unavailable; choose a supported alternative. |
| `CURSOR_INVALID` | Continuation is invalid or expired; restart discovery. |
| `IDEMPOTENCY_CONFLICT` | Operation identifier reused for a different intent. |
| `TEMPORARILY_UNAVAILABLE` | Temporary failure; retry according to guidance and operation semantics. |
| `OUTCOME_UNKNOWN` | Completion cannot be established; query status or safely retry within the guarantee. |

Example logical error:

```json
{
  "status": "error",
  "error": {
    "code": "REVISION_CONFLICT",
    "message": "The resource changed since it was observed.",
    "retryable": false
  }
}
```

Here, retryable means repeating the same arguments without remediation is appropriate. It does not mean the underlying task cannot be completed. The server may mask existence-sensitive errors to prevent unauthorized discovery. Error details must not disclose hidden resources, secrets, or internal storage identifiers.

### 4.6 Large content and representations

Inline text is useful for model-generated documents and targeted reasoning. Binary data and large artifacts must not require every byte to pass through the model context. The candidate contract includes transfer references that an authorized harness can consume or produce, subject to resource scope, expiry, integrity, and finalization rules.

The transfer protocol itself is not specified here. An implementation must not claim complete support for C04 or D05 for large artifacts until an end-to-end transfer mechanism is available. The reference is not permission by itself, and an arbitrary URL supplied by an agent is not a trusted transfer reference.

Derived text or page representations are optional capabilities; they must identify their source content and indicate unavailable or incomplete extraction. They never replace original bytes. Position references identify the representation to which they apply.

## 5. Tool specifications

The descriptions below are intended as starting points for the model-visible MCP descriptions. Each tool inherits applicable common rules. Inputs are logical parameters, not finalized JSON Schemas. Examples omit optional fields unless useful.

### 5.1 workspaces

**Description:** Discover workspaces you can access, their logical roots, supported capabilities, and applicable limits. Use this when beginning or resuming work or when the operating scope is unknown.

**Priority:** P0. **Use cases:** UC01, UC13. **Stories:** A01, A03, H01.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| limit | integer | O | Maximum workspace descriptors returned. |
| cursor | string | O | Continue an existing listing. |

Example: `{"limit":50}`.

**Returns:** authorized workspace identifiers, display names where available, root references, supported tool/mode capabilities, and declared limits. Capability information is advisory; per-resource authorization is still enforced on use.

**Acceptance:** inaccessible workspaces are not disclosed; an empty accessible set is distinct from an unavailable service; a resumed authorized session can identify the same workspace.

### 5.2 stat

**Description:** Inspect a known resource without reading its contents. Use this to obtain its type, size, metadata, provenance, and current observation tokens before reading or modifying it.

**Priority:** P0. **Use cases:** UC04, UC10, UC11. **Stories:** C03, C06, E05, F01, F05, G05.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Resource scope. |
| path | string | R | Known resource path. |

Example: `{"workspace":"sre","path":"/knowledge/runbook.md"}`.

**Returns:** a resource descriptor, including authorized metadata and observation tokens.

**Acceptance:** no file bytes are returned; an unknown content format is identified as uncertain; an absent or inaccessible resource follows the disclosure policy. A separate exists or get_metadata tool is unnecessary.

### 5.3 list

**Description:** List the entries of a directory to understand the workspace structure. Use glob when looking for paths by pattern rather than browsing a directory.

**Priority:** P0. **Use case:** UC02. **Stories:** A02, B01, B07.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Workspace scope. |
| path | string | R | Directory path. |
| recursive | boolean | O | Include descendants; default false. |
| include_metadata | boolean | O | Include authorized extended metadata; default false. |
| filters | object | O | Optional structured entry predicates. |
| limit | integer | O | Result-count bound. |
| cursor | string | O | Continue the listing. |

Example: `{"workspace":"sre","path":"/knowledge","recursive":false,"limit":50}`.

**Returns:** ordered entry descriptors with paths and resource types, page and coverage information.

**Acceptance:** non-recursive listing returns immediate visible children only; an empty directory returns an empty collection; no unauthorized children or revealing counts. An invalid directory target is distinguishable where permitted.

### 5.4 glob

**Description:** Find resources whose paths match a glob pattern, including recursive patterns. This searches resource names and paths, not file contents.

**Priority:** P0. **Use case:** UC02. **Stories:** A02, B02, B06, B07.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Workspace scope. |
| pattern | string | R | Absolute workspace-relative glob. |
| type | enum | O | file, directory, or any; default any. |
| include_hidden | boolean | O | Whether to include hidden entries; semantics to be finalized. |
| filters | object | O | Additional authorized metadata predicates. |
| limit | integer | O | Result-count bound. |
| cursor | string | O | Continue matching. |

Example: `{"workspace":"sre","pattern":"/knowledge/**/*.md","type":"file","limit":100}`.

**Returns:** matching paths and basic descriptors, with page and coverage fields.

**Acceptance:** `*` does not match path separators; `**` supports zero or more directory levels in recursive patterns. `/**/*.md` includes both root Markdown files and nested Markdown files. Invalid patterns are errors, not empty results. Full glob grammar and hidden-entry defaults remain open.

### 5.5 grep

**Description:** Find verifiable literal or regular-expression matches in searchable file text. Use this for exact identifiers, error strings, symbols, and textual patterns; use search for ranked relevance.

**Priority:** P0 for literal, P1 for regex. **Use case:** UC03. **Stories:** B03, B04, B06, B07, B08, C06.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Search scope. |
| pattern | string | R | Literal string or regex. |
| mode | enum | O | literal or regex; default literal. |
| include | string | O | Path glob restricting candidates. |
| filters | object | O | Structured predicates. |
| case_sensitive | boolean | O | Default true. |
| context_lines | integer | O | Nonnegative surrounding lines; default zero. |
| limit | integer | O | Maximum matches. |
| max_bytes | integer | O | Excerpt-content budget. |
| cursor | string | O | Continue matches. |

Example: `{"workspace":"sre","pattern":"ERR_AUTH_401","mode":"literal","include":"/logs/**/*.log","context_lines":2,"limit":20}`.

**Returns:** paths, matched text, position/range, optional surrounding excerpt, observed content revision, representation identity if applicable, page and coverage information. Position units and line numbering follow the declared text representation.

**Acceptance:** literal punctuation is not treated as regex syntax; regex matches are actual occurrences; missing or excluded content and incomplete scans are reflected in coverage without exposing unauthorized resources. No fuzzy matches presented as exact matches. Define the searchable text domain (original UTF-8 text versus supported extracted representations) before release. Regex dialect and processing limits are open. A lexical full-text index alone does not satisfy this contract.

### 5.6 search

**Description:** Retrieve content ranked by relevance to a query, optionally restricted to a path pattern or structured metadata. Use this when the exact wording or location is unknown.

**Priority:** P1, proposed for initial release as a product differentiator. **Use case:** UC03. **Stories:** B05–B08, C06, H03.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Search scope. |
| query | string | R | Natural-language or lexical query. |
| mode | enum | O | lexical, semantic, hybrid; default hybrid where supported. |
| include | string | O | Path glob restriction. |
| filters | object | O | Structured resource predicates. |
| limit | integer | O | Maximum ranked results. |
| max_bytes | integer | O | Excerpt-content budget. |
| cursor | string | O | Continue ranked results if supported. |

Example: `{"workspace":"sre","query":"How to recover from authentication failures","mode":"hybrid","include":"/knowledge/**","filters":{"metadata.status":"validated"},"limit":10}`.

**Returns:** ranked authorized references, excerpts, positions where available, observed content revision, and relevance information with declared interpretation; coverage and freshness information, including whether indexing may lag. Ranking scores are not probabilities of correctness. A score threshold or calibrated confidence is not assumed.

**Acceptance:** filters constrain all results; approximate relevance is distinguishable from an exact occurrence; lag or incomplete coverage is not disguised as absence of information; original evidence can be retrieved through read. Modes that are not supported are rejected explicitly. Quality thresholds, ranking semantics, pagination stability, and searchable formats require validation.

### 5.7 read

**Description:** Read a known file, an exact range, or an available derived representation. Prefer bounded reads for large content; use the returned content revision to keep successive reads coherent.

**Priority:** P0 for original bytes and text; P1 for derived representations and constrained multi-read workflows. **Use case:** UC05. **Stories:** A02, C01, C02, C04–C06, F05, F06, H01, I01, I02.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Resource scope. |
| path | string | R | File path, possibly obtained from search. |
| representation | enum | O | original (default), extracted_text, page_image, when available. |
| range | object | O | unit (line, byte, page), start, count; units must suit the representation. |
| expected_content_revision | string | O | Require consistency with previously observed bytes. |
| max_bytes | integer | O | Bound inline response. |
| delivery | enum | O | auto (default), inline, reference. |

Example: `{"workspace":"sre","path":"/knowledge/runbook.md","range":{"unit":"line","start":100,"count":50},"max_bytes":16384}`.

**Returns:** resource and content revisions, representation, content type, returned range, actual length, EOF/continuation indicator, and original or derived content (or an authorized transfer reference). Inline textual output is text; binary output may use supported MCP media or bounded base64; an opaque reference is suitable for large transfers.

**Acceptance:** requested bytes or lines are preserved exactly within the selected representation; an empty file is valid; out-of-range behavior and EOF are explicit; a stale observation constraint returns a conflict rather than silently mixing content. Derived output identifies its source, and unavailable extraction is explicit. No arbitrary historical retrieval is implied.

### 5.8 write

**Description:** Create a new file or explicitly replace an existing file in full. Use edit for targeted changes and append to add information without replacing existing content.

**Priority:** P0. **Use cases:** UC06, UC07. **Stories:** D01, D02, D05, F01–F03, H01, H02.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Destination workspace. |
| path | string | R | File path. |
| mode | enum | O | create (default) or replace. |
| content | ContentInput | R | Complete new file contents. |
| content_type | string | O | Declared media type; not proof of actual format. |
| expected_revision | string | C | Required for replace; not accepted as a substitute for create-only semantics. |
| operation_id | string | R | Client-generated mutation identifier. |

Example:

```json
{"workspace":"sre","path":"/reports/incident.md","mode":"create","content":{"kind":"text","text":"# Incident report"},"operation_id":"op_agent_001"}
```

Other candidate content forms: `{"kind":"base64","data":"SGVsbG8="}` and `{"kind":"reference","ref":"transfer_123"}`. Reference acquisition is a separate open interoperability decision, not a claim that the current tool catalog already provides it.

**Returns:** completed resource descriptor/observation tokens, operation identifier and affected resource outcome, or explicit pending/failure state.

**Acceptance:** create never replaces an existing file; replace requires the observed resource state; successful content matches supplied bytes; no partial file becomes visible; retry does not duplicate effects. Parents must already exist in the baseline (use mkdir). Oversized unsupported input fails before a confirmed mutation.

### 5.9 edit

**Description:** Modify selected portions of an existing file without resending the complete content. Supply the exact expected text and its replacement; ambiguous matches are rejected.

**Priority:** P0 for targeted text edits; binary range updates P2. **Use case:** UC07. **Stories:** D03, D07, F02, F05.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Resource scope. |
| path | string | R | Existing file. |
| edits | array | R | Nonempty ordered text-edit specifications. |
| expected_revision | string | R | Observed resource state. |
| operation_id | string | R | Mutation identity. |

A text edit contains `old_text` (nonempty string), `new_text` (string, may be empty), and optionally an explicit disambiguating range in a future mode. Initially a match must occur exactly once in the working content. Proposed semantics: evaluate edits in order against the intermediate content and commit once only if every edit succeeds. No partial single-file edit is exposed.

```json
{"workspace":"sre","path":"/config/settings.yaml","expected_revision":"r_8f3a12","edits":[{"old_text":"timeout: 30","new_text":"timeout: 60"}],"operation_id":"op_agent_002"}
```

**Returns:** updated descriptor, number of applied edits, and operation outcome.

**Acceptance:** only selected portions change; missing or multiple matches reject the whole request; a revision conflict preserves the other writer's content. Binary range editing is a future mode requiring an offset/length and replacement bytes; reject until explicitly supported. Text edits must preserve unaffected bytes under the supported encoding policy.

### 5.10 append

**Description:** Add content at the end of an existing file without replacing existing bytes. Use this for journals, notes, and additive evidence.

**Priority:** P1. **Use cases:** UC07, UC14. **Stories:** D04, F03, H02.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Resource scope. |
| path | string | R | Existing file. |
| content | ContentInput | R | Bytes to append. |
| expected_revision | string | O | Optional observed-state constraint. |
| operation_id | string | R | Mutation identity. |

Example: `{"workspace":"sre","path":"/memory/operations.md","content":{"kind":"text","text":"\\n- Certificate renewal completed."},"operation_id":"op_agent_003"}`.

**Returns:** resulting revision, appended byte count, operation outcome.

**Acceptance:** existing bytes remain unchanged; no implicit separator is inserted; two confirmed concurrent appends are both present once per operation within the recovery guarantee. Their ordering follows the actual committed sequence; no caller-time ordering is promised. Create-on-missing is not implicit.

### 5.11 apply_patch

**Description:** Submit related changes to multiple files and obtain the outcome of each change. Request all-or-nothing behavior only when the workspace advertises support for it.

**Priority:** P1. **Use case:** UC08. **Stories:** D06, F01–F03, F05.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Single workspace scope. |
| operations | array | R | Ordered, nonempty structured change list. |
| atomic | boolean | R | Explicit all-or-nothing requirement. |
| operation_id | string | R | Identity of the complete group. |

Initially consider create, replace, edit, and delete entries, using the same parameters and preconditions as their standalone equivalents, except that workspace and operation identity are inherited from the group. The supported action set must be advertised. Per-entry recovery identities derive from the group and entry position; their representation is not prescribed.

```json
{
  "workspace":"sre",
  "atomic":true,
  "operation_id":"op_agent_004",
  "operations":[
    {"action":"create","path":"/reports/report.md","content":{"kind":"text","text":"Report"}},
    {"action":"edit","path":"/tasks/index.md","expected_revision":"r_17","edits":[{"old_text":"Pending","new_text":"Completed"}]}
  ]
}
```

**Returns:** group status (completed, partial, failed, pending, or unknown as applicable), per-entry outcomes and resulting references. A non-atomic group may stop on failure; skipped entries must be identified. The precise dependency/failure continuation policy remains open.

**Acceptance:** if atomic is true and unavailable, reject the request before any mutation; if supported and a precondition fails, no entry is applied. If atomic is false, partial success is explicit and recoverable; retry does not repeat completed entries. This is a proposed structured patch format, not a claim of compatibility with unified diff or any harness-specific patch dialect.

### 5.12 mkdir

**Description:** Create a directory so that resources can be organized, including before files exist.

**Priority:** P0. **Use case:** UC09. **Stories:** E01, G02.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Workspace scope. |
| path | string | R | New directory path. |
| parents | boolean | O | Create missing ancestors if supported; default false. |
| operation_id | string | R | Mutation identity. |

Example: `{"workspace":"sre","path":"/reports/2026","parents":true,"operation_id":"op_agent_005"}`.

**Returns:** created directory and any created ancestor references.

**Acceptance:** the new empty directory can be listed; existing incompatible resources cause a conflict; with parents false, missing parents cause an error. Parent creation behavior and rollback guarantees must be explicit. Repeating the same identified operation is not a new creation.

### 5.13 move

**Description:** Move or rename a resource within a workspace without changing its content. A destination is never replaced unless explicitly requested.

**Priority:** P0. **Use case:** UC09. **Stories:** E02, F01, F02.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Source and destination workspace. |
| source | string | R | Existing source path. |
| destination | string | R | Destination path. |
| overwrite | boolean | O | Default false. |
| expected_revision | string | R | Observed source revision. |
| expected_destination_revision | string | C | Required when replacing an existing destination. |
| operation_id | string | R | Mutation identity. |

Example: `{"workspace":"sre","source":"/drafts/report.md","destination":"/reports/report.md","expected_revision":"r_9","operation_id":"op_agent_006"}`.

**Returns:** previous and new paths, affected resource outcomes, and new observation tokens.

**Acceptance:** after a successful file move the destination exposes identical content and the source no longer identifies that resource. Conflict does not silently delete either resource. Destination parents must exist. Moving a directory into its descendant is invalid. Directory move atomicity and subtree concurrency remain open; unsupported directory semantics must be rejected explicitly. No separate rename tool is needed.

### 5.14 copy

**Description:** Create an independent copy of a resource. Changes to the copy do not alter the original.

**Priority:** P1, proposed for initial release. **Use cases:** UC09, UC12. **Stories:** E03, G01, G02.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Source and destination workspace. |
| source | string | R | Readable source path. |
| destination | string | R | Authorized destination path. |
| recursive | boolean | O | Copy a directory subtree if supported; default false. |
| overwrite | boolean | O | Default false. |
| expected_source_revision | string | O | Constrain the source to an observed state. |
| expected_destination_revision | string | C | Required when replacing an existing destination. |
| operation_id | string | R | Mutation identity. |

Example: `{"workspace":"sre","source":"/knowledge/runbook.md","destination":"/experiments/runbook.md","expected_source_revision":"r_8","operation_id":"op_agent_007"}`.

**Returns:** destination descriptor and source observation used for copying.

**Acceptance:** initial file bytes are identical and subsequent modifications are independent; source remains unchanged; destination authorization is enforced. Destination ACLs must be determined by destination policy, not accidentally inherited from a source grant. Which custom metadata is copied remains open. Recursive copying is conditional on advertised support and defined subtree semantics.

### 5.15 delete

**Description:** Remove a file or directory from the logical namespace. Recursive removal must be explicitly requested and supported.

**Priority:** P0. **Use case:** UC09. **Stories:** E01, E04, F01–F03, H04.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Resource scope. |
| path | string | R | Resource to remove. |
| recursive | boolean | O | Default false. |
| expected_revision | string | R | Observed resource state. |
| operation_id | string | R | Mutation identity. |

Example: `{"workspace":"sre","path":"/tmp/draft.md","expected_revision":"r_22","recursive":false,"operation_id":"op_agent_008"}`.

**Returns:** removed path(s) or bounded affected-resource summary and operation outcome.

**Acceptance:** a deleted resource is no longer reachable through that path after success; unrelated resources remain unchanged. A non-empty directory is not implicitly removed recursively. Recursive deletion requires authorization over the affected resources and agreed subtree/precondition semantics. Logical deletion is not a promise of immediate physical erasure, secure wiping, or historical recovery.

### 5.16 set_metadata

**Description:** Set or remove structured user metadata without replacing file content. Use this to classify resources and support subsequent discovery.

**Priority:** P1, proposed for initial release. **Use case:** UC10. **Stories:** E05, B06, G05, H02, H04.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Resource scope. |
| path | string | R | Resource to update. |
| set | object | O | User metadata keys and JSON values to assign. |
| remove | array of string | O | User metadata keys to remove. |
| expected_revision | string | R | Observed resource state. |
| operation_id | string | R | Mutation identity. |

At least one change is required. The initial candidate uses top-level key assignment/removal, not recursive JSON merging. Assigning null is distinct from removing a key. The same key cannot appear in both sets. System-reserved fields are not writable through this tool.

```json
{"workspace":"sre","path":"/memory/bgp.md","set":{"status":"validated","topic":"networking"},"remove":["temporary"],"expected_revision":"r_8","operation_id":"op_agent_009"}
```

**Returns:** updated resource revision and authorized resulting metadata; content revision remains unchanged for a metadata-only modification.

**Acceptance:** unrelated metadata remains unchanged; original bytes remain unchanged; reserved or unauthorized attributes cannot be altered; stale resource revisions produce conflicts. Metadata claiming authority does not confer permissions.

### 5.17 operation_status

**Description:** Check the outcome of a mutation using the operation identifier generated before submission. Use after a timeout, lost response, or explicit pending outcome.

**Priority:** P0. **Use case:** UC11. **Stories:** F01, F03, F04, H01.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Original operation scope. |
| operation_id | string | R | Original client-generated identifier. |

Example: `{"workspace":"sre","operation_id":"op_agent_001"}`.

**Returns:** completed, pending, failed, conflict, partial (group operations only), or unknown; previously confirmed resource outcomes where authorized; applicable retry/recovery information. Unknown does not establish that no mutation occurred.

**Acceptance:** a lost-response case can be resolved without repeating effects; an unauthorized caller receives no operation details; expired or unrecognized identities are not reported as known failures. This tool could be replaced by an equally reliable idempotent retry contract if product review establishes that it is unnecessary.

### 5.18 changes

**Description:** Discover changes relevant to a workspace or path pattern since a previous observation. Use to determine whether previously collected context needs to be refreshed.

**Priority:** P2. **Use case:** UC15. **Stories:** H05, F06, B08.

| Input | Type | Req. | Meaning |
|---|---|---|---|
| workspace | string | R | Workspace scope. |
| pattern | string | O | Path glob; default authorized workspace scope. |
| cursor | string | O | Prior observation/continuation token. |
| limit | integer | O | Maximum returned change indications. |

Example: `{"workspace":"sre","pattern":"/knowledge/**/*.md","cursor":"opaque_checkpoint","limit":100}`.

**Returns:** bounded authorized change indications (resource reference, change kind, observed token where meaningful), continuation/checkpoint information and coverage/retention limitations. Proposed initial call without a cursor obtains an observation checkpoint, not an unbounded historical feed; subsequent calls retrieve changes after that checkpoint. The final protocol must distinguish pagination from a durable observation checkpoint if needed.

**Acceptance:** duplicate or delayed indications are recognizable; stale checkpoints require explicit resynchronization; deletion indications do not reveal resources the caller is not authorized to know. No complete revision history, live notification channel, or exact event-order guarantee is implied. Retention and coverage remain open.

## 6. MCP exposure and annotations

Each supported tool should have a concise model-visible description, an input schema, and an output schema for its logical structured result. Use structured result content where supported and a concise compatible textual representation for clients that need it. Report tool-execution failures as tool errors (MCP `isError`); protocol-level failures remain protocol errors. The final output schema must accommodate the agreed success/error representation and be validated against the negotiated MCP revision and SDK.

Candidate annotations:

| Tool group | readOnlyHint | destructiveHint | idempotentHint |
|---|---|---|---|
| workspaces, stat, list, glob, grep, search, read, operation_status, changes | true | not applicable | not applicable |
| write, edit, apply_patch, move, copy, delete, set_metadata | false | true | false |
| mkdir, append | false | false | false |

These hints are conservative at tool level: for example, write may replace content and copy may overwrite a destination. Mutations have conditional, bounded deduplication semantics; do not advertise unconditional idempotence simply because operation identifiers exist. Review append's additive classification and mkdir parent behavior against the actual implementation. Set openWorldHint according to deployed integration boundaries; do not assume it is false merely because ANFS exposes a filesystem. Annotations are hints, not authorization or approval enforcement.

References: [MCP tool annotations guidance](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/), [MCP Go SDK — server tool integration](https://go.sdk.modelcontextprotocol.io/server/). Protocol version, schema dialect compatibility, client support for structured results and media/reference delivery, and any task-based invocation are implementation validation topics.

## 7. Tool selection guide

| Agent question or intent | Tool |
|---|---|
| Where am I allowed to work? | workspaces |
| What is in this directory? | list |
| Where are all Markdown files? | glob |
| Where does this exact error occur? | grep |
| What do we know about this issue? | search |
| How large is this file and has it changed? | stat |
| What is in lines 100–150? | read |
| Save this new artifact. | write |
| Replace one known configuration value. | edit |
| Add one journal entry. | append |
| Apply a related set of file changes. | apply_patch |
| Organize, relocate, duplicate, or remove resources. | mkdir, move, copy, delete |
| Classify this document. | set_metadata |
| Did the save succeed before the connection failed? | operation_status |
| What changed since my previous observation? | changes |

### 7.1 Composite workflows

**Coding:** workspaces → glob/list → read instructions → grep → bounded read → edit → read/stat to verify.

**Investigation:** search → grep for exact evidence → read with the observed content revision → write a report with evidence references.

**Memory:** write or append a note → set_metadata → search → read. No specialized remember/recall API is required.

**Handover:** write a handover document in an authorized shared area → communicate its reference through the harness → successor uses workspaces, list/search, and read. ANFS does not assign tasks.

**Recovery:** after a lost response, call operation_status or repeat the exact identified mutation within the declared recovery guarantee. After a conflict, reread and issue a new intent with a new operation identifier and appropriate preconditions.

These are illustrative compositions, not mandatory sequences.

## 8. Use case traceability

| Use case | Candidate tools / supporting conditions |
|---|---|
| UC01 — Access the workspace | workspaces, authorization |
| UC02 — Explore the filesystem | list, glob |
| UC03 — Search content | grep, search; glob for path restrictions |
| UC04 — Inspect a resource | stat |
| UC05 — Read content | read |
| UC06 — Create files | write |
| UC07 — Modify content | write, edit, append |
| UC08 — Modify multiple files | apply_patch |
| UC09 — Organize the namespace | mkdir, move, copy, delete |
| UC10 — Manage metadata | stat, set_metadata |
| UC11 — Verify or recover an operation | stat, read, operation_status; shared error and mutation contract |
| UC12 — Share artifacts | write, copy, read; preexisting authorized areas and externally communicated references |
| UC13 — Resume work | workspaces, list, glob, search, read, operation_status |
| UC14 — Store and retrieve memory | write, edit, append, set_metadata, search, read, delete |
| UC15 — Detect changes | changes |

Cross-cutting stories: G04 applies to all tools; F01–F04 apply to mutations and relevant failures; I01/I02 require integration with harnesses and additional interfaces. The tool catalog alone does not establish traditional-tool compatibility, grant creation, durable notification delivery, or end-to-end large binary transfer. These are explicit validation gaps, not silently satisfied requirements.

## 9. Deliberately excluded tools

| Candidate | Reason for exclusion |
|---|---|
| remember, recall, forget | Compose ordinary creation, search, reading, editing, and deletion. |
| handover, resume_task | Persist and discover task materials; orchestration stays outside ANFS. |
| find_instructions | Compose glob/list, search, and read; instruction precedence belongs to the harness. |
| exists, get_metadata | stat already provides the relevant observation. |
| rename, rmdir | move and delete cover the corresponding intent. |
| diff | Can be performed by the harness on observed contents; no history service assumed. |
| lock, unlock | Conditional mutation is the proposed baseline; explicit locking remains an open compatibility question. |
| shell | Execution is the harness's responsibility. |
| embed, reindex | Implementation or administrative concerns, not agent-facing filesystem intents. |
| share / grant_access | Existing user stories assume authorized recipients; permission management needs separate functional discovery. |

## 10. Acceptance and validation plan

Before freezing the interface, validate the original six end-to-end scenarios (S01–S06) against the tool compositions and cross-cutting guarantees. Include at least these negative and boundary cases:

| Area | Observable test |
|---|---|
| Discovery | Glob matches at root and nested depths; literal grep treats punctuation literally; pagination over unchanged data has no omissions; incomplete coverage is explicit. |
| Context economy | Compare returned bytes, tokens, and tool calls for full reads versus targeted reads and edits. |
| Mutation safety | Create collision, stale revision, ambiguous edit, failed upload, and non-recursive deletion of non-empty directory preserve prior content. |
| Concurrent work | Two conditional writes conflict appropriately; two confirmed appends both persist; grouped mutations report partial results or honor supported atomicity. |
| Recovery | Lose a successful response and recover via operation identity without duplicating effects; reuse with different intent is rejected. |
| Authorization | Attempt discovery, read, mutation, status query, and transfer through unauthorized or revoked references. No hidden-resource leakage. |
| Content fidelity | Round-trip empty, non-ASCII, binary, and large supported content; verify line/byte boundaries and stale-read constraints. |
| Interoperability | Observe consistency across supported MCP clients and another filesystem access interface; do not assume full POSIX compatibility. |
| Ranked search | Measure relevance and freshness against an assessed corpus; distinguish exact matches from ranked relevance. |

Numerical targets remain in the functional analysis and require measurement. This is a validation plan, not evidence that tests passed.

## 11. Open decisions

| ID | Decision |
|---|---|
| MCP-D01 | Final tool names, descriptions, JSON Schemas, schema version and negotiated MCP compatibility. |
| MCP-D02 | Canonical path rules, filter grammar, glob and regex dialect, metadata typing and reserved keys. |
| MCP-D03 | Result budgets, pagination stability, supported text/derived representations, and precise coverage/freshness indicators. |
| MCP-D04 | Large and binary content transfer protocol, acquisition of authorized upload/download references, integrity and completion semantics. |
| MCP-D05 | Observation-token scope, preconditions, idempotency retention, and operation-status availability. |
| MCP-D06 | Supported grouped/recursive operations, atomicity, subtree concurrency, and overwrite semantics. |
| MCP-D07 | Search ranking modes, quality thresholds, and relevance score interpretation. |
| MCP-D08 | Cross-workspace operations, explicit sharing/permission administration, revocation, and provenance disclosure. |
| MCP-D09 | Change checkpoint retention, notification semantics and resynchronization. |
| MCP-D10 | Tool descriptions and annotations tested with Codex, Claude Code, OpenCode, and other target harnesses. |

## 12. Revision policy

This proposal retains the approved documentation language convention: English for all formal documents, schemas, tool descriptions, and diagram labels. User story and use case identifiers remain stable. Changes to functional semantics should be traced back to the source analysis rather than introduced silently in an implementation.

The parameter choices, required client-generated operation identities, safe replacement defaults, distinct content/resource observation tokens, and initial workspace scoping are proposed design decisions for review. They are not yet approved API requirements. No implementation or machine-readable schema has been produced by this document.

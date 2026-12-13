# ANFS — MCP Shared Contract

| Attribute | Value |
|---|---|
| Product | Agent Native Filesystem (ANFS) |
| Version | 0.1 — draft for review |
| Status | Candidate contract, not an approved or implemented API |
| Entry point | [MCP Tool Overview](../ANFS-MCP-tool-specification.md) |
| Scope | Common rules inherited by all applicable tool specifications |

This document centralizes the cross-cutting interface contract. Read it together with the individual tool specification; tool-specific requirements refine the common rules where explicitly stated. All defaults and design decisions remain proposals for review.

## 1. Shared contract

BFFs collect requested Workspace and path arguments as intent; FileService owns canonicalization and logical identity derivation across interfaces. The canonical reference returned by FileService is actionable. A requested-path echo in a response is an optional correlation aid, not an independent identity or persisted display_path. The exact echo field and FileObject path rules remain open. Create-only admission must reject canonical target collisions, not silently choose another name or replace an existing file.

All agent-facing contracts follow [Agent-facing interface principles](../ANFS-agent-facing-interface-principles.md): minimize avoidable ambiguity for small models and long-context degradation, return canonical actionable references, distinguish outcomes explicitly, and never resolve an ambiguous mutation by guessing. Preserve resource semantics, authorization and conditional mutation guarantees. Workspace case-insensitivity is established; do not infer path case-insensitivity from it.

### 1.1 Conventions and types

Notation in parameter tables: **R** = required, **O** = optional, **C** = conditionally required. Defaults below are proposed. All strings and identifiers are UTF-8 unless specified otherwise.

| Field / type | Proposed semantics |
|---|---|
| `workspace: string` | Unique immutable semantic Workspace identifier (e.g. `infrastructure`), case-insensitive on input, canonical lowercase on output, never inferred from a path. Explicit on scoped calls. No separate display name or opaque ID. |
| `path: string` | Absolute workspace-relative logical path, rooted at `/`. Not a host path or storage key. |
| `revision: string` | Opaque resource-state token. Changes on observable resource mutations; a token from a deleted resource must not authorize modification of a newly created resource at the same path. Not a historical version identifier. |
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

The initial path proposal uses a single canonical slash-separated representation, rejects traversal beyond the workspace root, and resolves authorization against the canonical resource. Workspace identifier case-insensitivity is established independently of FileObject paths. Validate and canonicalize the Workspace identifier before authorization and resource resolution. The complete rules for FileObject path case sensitivity, Unicode normalization, hidden entries, symbolic references, and remaining path details remain open (DF02). No client should rely on unagreed semantics.

Per [DM-01](../ANFS-conceptual-domain-model.md#31-fileobject-identity--dm-01), logical FileObject identity is the Workspace-scoped canonical full path or its deterministic derivation. A move (including rename) changes the logical identity, not the underlying content. A path reference does not inherently follow relocation. Revision tokens are separate from logical identity and must not authorize stale mutations of a resource recreated at the same path. Exact canonicalization, key encoding, reference resolution and observation-token representation remain open.

Per [DM-03](../ANFS-conceptual-domain-model.md#61-contentobject-identity--dm-03), a ContentObject is identified by a cryptographic digest of its exact immutable payload bytes. This internal content identity is distinct from the opaque `content_revision` of a logical file (which may comprise multiple ContentObjects) and from `revision`, which constrains resource state. The digest does not authorize access, prove a successful upload by itself, or imply cross-workspace deduplication or history. Hash algorithm, transfer verification, physical storage scope and lifecycle remain open.

Per [DM-02](../ANFS-conceptual-domain-model.md#5-logical-namespace-and-directory-representation--dm-02), each Workspace derives virtual directories from its committed FileObject paths. The Workspace root always exists; non-root directories disappear when their last descendant is removed. No persistent directory marker or prior parent creation is required. File paths and directory prefixes cannot collide. Creating at a nested path is a single-file mutation, not a group of ancestor creations. The candidate mkdir tool and persistent empty non-root directories are deferred. Virtual directory descriptors do not imply persisted metadata or file revisions; unsupported fields are absent. A supported subtree mutation needs separately defined observation and outcome semantics; no synthetic directory revision is assumed.

Per [DM-04](../ANFS-conceptual-domain-model.md#62-embedded-content-manifest--dm-04), a FileObject embeds ContentManifest values containing ordered ContentDescriptors. The initial regular-file profile requires one active and retained manifest with exactly one descriptor referring to a complete immutable ContentObject, including for zero-byte files. An empty descriptor collection is distinct from a zero-byte file and reserved for future semantics; it is not a directory, a supported empty-file creation mode, or a confirmed incomplete transfer. Multi-object layouts are not initially supported. The manifest is internal to the FileObject; ordinary file tools continue to expose logical content, not manifest manipulation or individual object digests. The opaque logical content observation remains independent of descriptor encoding and future layout choices.

Per [DM-05](../ANFS-conceptual-domain-model.md#63-content-history-and-manifest-identity--dm-05), the FileObject maintains an embedded digest-keyed manifest map, an explicit active key and optional predecessor references. The initial profile retains only one manifest; no historical read, restore or history-management tool is introduced. General metadata changes do not modify manifest identity, and resource revision remains independent of manifest identity. A successful content mutation exposes a consistent active selection and manifest map. The internal manifest digest is not necessarily the logical content observation token. A missing active manifest or empty descriptor array is reserved and must not be interpreted as a successful empty regular-file read. Canonicalization, retention and future history operations remain open.

Per [DM-06](../ANFS-conceptual-domain-model.md#8-authorization-direction--dm-06), the initial authorization boundary is Workspace. The authentication system supplies the trusted Principal description, including authorized Workspace identities; authorization is delegated using Principal, Action and Resource. For ordinary file operations, the initial policy evaluates membership of the target FileObject's Workspace in that list. Workspace-scoped discovery is restricted to authorized Workspaces. Resource projections are built from canonical validated targets; Principal attributes are not client-controlled. No persistent Grant entity or file/directory ACL is required. Administrative authorization, policy granularity, Cerbos integration and revocation mechanics remain open. Manifests and payload digests do not confer independent access.

Per [DM-07](../ANFS-conceptual-domain-model.md#71-content-lifecycle-and-reclamation--dm-07), a ContentObject is logically orphaned only when no descriptor in any retained manifest of any FileObject references it. All retained manifests count, not just active manifests; the relevant physical storage scope must be considered independently of caller authorization. Logical deletion or content replacement removes only the appropriate references. Physical reclamation must preserve content needed by retained manifests and valid in-flight operations, and cannot rely on stale zero-reference observations. Garbage collection is internal; no tool for direct deletion of a ContentObject is introduced, and no immediate physical erasure is promised.

The initial membership-only policy does not promise a read-only Workspace role; A03-AC01's specific read-only scenario requires further policy granularity and is proposed for deferral, without weakening authorization checks for supported operations. The root cannot be removed, moved, or overwritten through ordinary file tools. Private and shared areas requiring different authorization are distinct Workspaces, not directory ACLs. Cross-workspace move/copy is not part of this initial contract; future cross-workspace transfer requires explicit authorization of source and destination and declared semantics. Publication using existing authorized read/write is possible where supported content transfer permits it. References do not grant access.

For text reads and edits, offsets and line boundaries must have a documented meaning. Candidate convention: line and page numbers are one-based; byte offsets are zero-based; count specifies length; byte ranges refer to original bytes, not base64 characters. Text operations do not silently normalize line endings or encoding. Non-UTF-8 text handling is an open format policy.

### 1.2 Common resource representation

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

Fields applicable only to file content are absent for virtual directories; do not fabricate persisted directory metadata, timestamps or FileObject revisions. Unavailable properties are omitted or explicitly marked unknown, never fabricated. System-derived provenance and timestamps are distinguishable from user-supplied metadata. Metadata disclosure is permission-sensitive. A resource descriptor does not grant access.

**Initial content and metadata profile:** file reads, discovery and inspection describe the selected active logical content, not a manifest-history query. A zero-byte payload is a valid file; an empty manifest map or empty descriptor array is reserved. User metadata cannot modify Workspace/path identity, manifest map, active selection, resource revision or trusted authorization/provenance attributes. General metadata changes preserve the manifest selection and content observation; content-intrinsic properties describe the selected content. Virtual directory descriptors do not supply a persisted FileObject revision. No recursive mutation may use a fabricated directory revision to satisfy a subtree precondition (MCP-D06).

### 1.3 Results and pagination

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

Distinguish page completion (whether another page exists) from search coverage (whether the eligible search domain was fully considered). Proposed coverage values: `complete`, `partial`, `unknown`, interpreted only within the caller's authorized scope. Zero matches is not an error and does not imply complete coverage. Coverage is relative to the authorized scope after explicitly requested filters. Resources within that scope that cannot be searched, are not yet indexed, or were not considered because of processing limits must not be silently treated as covered. Ranked-search coverage is not a guarantee of exhaustive semantic recall. A known stale content match must be identified as stale or omitted with an appropriate coverage/freshness indication; a reference must not imply that an old excerpt is the current resource content.

Text and excerpts are bounded by declared limits; return continuation information or an explicit limit error. A byte budget is not a tokenizer-specific guarantee. For a requested range, any response shortened by a budget must identify the actual returned range and the remaining portion or fail explicitly; it must not claim to satisfy the entire range. The exact wire-size overhead and UTF-8/representation boundary policy remain open. Numeric defaults and maximum sizes are to be established through agentic workload measurements.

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

### 1.4 Concurrency, idempotency, and recovery

All mutation tools accept a client-generated `operation_id`; it is required in this candidate contract. The operation identity is scoped to the authenticated principal and workspace. Reusing an identifier with a different logical request (including the tool and its intent-defining arguments) returns a conflict. The harness must retain the operation identifier and original intent across the supported recovery window if it expects to recover a lost response. Authorization is checked on retries and status queries; a previously authorized result must not become a disclosure channel after revocation. After authorization and same-intent validation, an already recorded outcome must be resolved before rechecking mutation preconditions against the current resource: a successful retry may otherwise falsely conflict with the revision created by its own first execution. An incomplete operation is not permission to apply its effects again.

Existing-resource replacements, targeted edits, moves, deletes, and metadata updates require a matching `expected_revision` in the proposed safe baseline. For move/copy, explicit replacement of an existing destination requires `expected_destination_revision`; for write in replace mode the target is the destination and `expected_revision` supplies that precondition. Copy has an optional source constraint as specified in its own document. Create-only operations require that the destination does not exist. Append uses its own atomic addition semantics and does not require the caller to have read the preceding bytes; an optional revision constraint may be used when the caller needs it.

For recursive Workspace structural operations, a source revision alone does not establish that descendants are unchanged. Recursive operations require separately defined subtree consistency and conflict semantics; until supported, reject requests requiring such guarantees. Do not claim multi-resource atomicity solely from per-resource preconditions. If a Workspace structural operation can affect multiple resources (for example, relocating an implicit subtree), its supported partial-outcome or rollback semantics must be established before exposure.

Idempotency is a bounded service guarantee: publish the recovery window and distinguish unknown/expired identities from known failures. Do not assume safe repetition after the window. An operation that was applied but lost its response must not be duplicated by a retry within the guarantee.

### 1.5 Error taxonomy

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

### 1.6 Large content and representations

Inline text is useful for model-generated documents and targeted reasoning. Binary data and large artifacts must not require every byte to pass through the model context. The candidate contract includes transfer references that an authorized harness can consume or produce, subject to resource scope, expiry, integrity, and finalization rules.

The transfer protocol itself is not specified here. An implementation must not claim complete support for C04 or D05 for large artifacts until an end-to-end transfer mechanism is available. A logical resource reference does not grant access, and an arbitrary URL supplied by an agent is not a trusted transfer reference. A delegated transfer credential, if used, is a separate authorization mechanism. Its scope, lifetime, access checks and revocation behavior must satisfy the agreed policy; a previously issued bearer URL is not assumed to be instantly revocable. This is an open release dependency for G04, C04 and D05 (MCP-D04 and MCP-D08).

Derived text or page representations are optional capabilities; they must identify their source content and indicate unavailable or incomplete extraction. They never replace original bytes. Position references identify the representation to which they apply. Original-byte identity alone cannot guarantee stable positions across a changed extraction pipeline. A constrained read of a derived view must use a stable representation identity or report that consistency is unavailable; the precise representation token and request syntax remain open (MCP-D03).

## 2. MCP exposure and annotations

Each supported tool should have a concise model-visible description, an input schema, and an output schema for its logical structured result. Use structured result content where supported and a concise compatible textual representation for clients that need it. Report tool-execution failures as tool errors (MCP `isError`); protocol-level failures remain protocol errors. The final output schema must define successful structured results; error payload validation and serialization must follow the negotiated MCP revision and SDK. A successful operation-status lookup reporting an earlier failed or unknown mutation is not itself a failed tool invocation. Distinguish the invocation outcome from the observed mutation outcome. The exact envelope fields remain to be finalized under MCP-D01.

Candidate annotations:

| Tool group | readOnlyHint | destructiveHint | idempotentHint |
|---|---|---|---|
| workspaces, stat, list, glob, grep, search, read, operation_status, changes | true | not applicable | not applicable |
| write, edit, apply_patch, move, copy, delete, set_metadata | false | true | false |
| mkdir, append | false | false | false |

These hints are conservative at tool level: for example, write may replace content and copy may overwrite a destination. Mutations have conditional, bounded deduplication semantics; do not advertise unconditional idempotence simply because operation identifiers exist. Review append's additive classification against the actual implementation. The mkdir annotation is retained only for the deferred candidate tool. Set openWorldHint according to deployed integration boundaries; do not assume it is false merely because ANFS exposes a filesystem. Annotations are hints, not authorization or approval enforcement.

References: [MCP specification — Tools, revision 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/server/tools) (compatibility reference, not a protocol version decision), [MCP tool annotations guidance](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/), [MCP Go SDK — server tool integration](https://go.sdk.modelcontextprotocol.io/server/). Protocol version, schema dialect compatibility, client support for structured results and media/reference delivery, and any task-based invocation are implementation validation topics.

## 3. References

- [MCP Tool Overview and traceability](../ANFS-MCP-tool-specification.md)
- [AI Agent User Stories](../ANFS-user-stories-ai-agent.md)
- [Use Case Diagram](../ANFS-use-case-diagram.md)

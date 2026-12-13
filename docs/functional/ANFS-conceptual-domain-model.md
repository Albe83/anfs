# ANFS — Conceptual Domain Model

| Attribute | Value |
|---|---|
| Version | 0.12 — draft for review |
| Date | December 12, 2026 |
| Scope | Core domain concepts, relationships and invariants |
| Status | Product-owner direction with explicit candidate refinements and open decisions |

## 1. Purpose

ANFS separates authorization scope, logical file identity and immutable content. This model establishes vocabulary and cardinalities before selecting persistent schemas, service responsibilities, APIs or physical content layouts. S3-backed immutable content is an explicit design direction. No object-key scheme, database mapping, manifest encoding or garbage-collection algorithm is specified.

## 2. Domain model

```mermaid
classDiagram
    class Principal
    class Workspace
    class FileObject
    class ContentManifest
    class ContentDescriptor
    class ContentObject
    Principal ..> Workspace : authorized scope
    Workspace "1" *-- "0..*" FileObject : owns
    FileObject "1" *-- "0..*" ContentManifest : embeds keyed by digest
    FileObject "0..1" --> "0..1" ContentManifest : active
    ContentManifest "0..*" --> "0..1" ContentManifest : previous (logical reference)
    ContentManifest "1" *-- "0..*" ContentDescriptor : contains
    ContentDescriptor "0..*" --> "1" ContentObject : identifies
```

[Formal PlantUML source](ANFS-conceptual-domain-model.puml). The diagram includes the externally supplied Principal authorization context (DM-06) and the ContentObject reachability relationship (DM-07). The Principal-to-Workspace dependency expresses authorized scope, not an ANFS-owned persistent association. Composition expresses exclusive logical FileObject membership and embedded manifest/descriptor ownership, not a prescribed deletion transaction or physical storage relationship. Manifests are immutable embedded values identified by digest within their owning FileObject; descriptors are embedded values. Neither has a separate persistence lifecycle or public API. The active association selects a member of the owning map, not a separately stored manifest. The previous association is logical ancestry and does not guarantee retention of the predecessor. The initial regular-file profile requires one retained manifest and one descriptor.

## 3. Core entities

| Concept | Definition | Responsibility |
|---|---|---|
| Principal | Authenticated subject and its trusted authorization attributes, supplied by the authentication system. | Initially describes the authorized Workspace identities. It may represent an agent, human or application; it is not a Dapr Actor or an ANFS-owned persistent entity. |
| Workspace | A collection of zero or more FileObjects, each identified by its canonical full path within the Workspace. The Workspace has a unique, immutable, case-insensitive semantic string identity represented canonically in lowercase. | Governs the consistency and membership of the collection and establishes the authorization scope. |
| FileObject | A logical filesystem resource belonging to exactly one Workspace, identified by its canonical full path within that Workspace. | Holds the metadata needed to locate and organize the resource, inspect its state and operate on it; embeds a digest-keyed map of ContentManifests and selects the active manifest. |
| ContentManifest | An immutable embedded value describing one logical content state. | Identified by a digest of its canonical value, including its predecessor reference; contains ContentDescriptors. No independent storage or public API. |
| ContentDescriptor | An embedded value describing a reference to one ContentObject. | Identifies the immutable payload by digest; additional descriptor properties and encoding remain to be specified. |
| ContentObject | An immutable content-addressed payload persisted on S3. | Represents the stored bytes, identified by a cryptographic digest of those bytes. It has no intrinsic logical file path or independent workspace grant. |

A FileObject is the central domain entity. Path-related metadata and user metadata belong conceptually to the FileObject, not to the underlying content payload. The FileObject may expose properties derived from its content. This is not a decision about which attributes must be stored versus computed.

**Workspace identity (product-owner direction):** use a unique semantic string, such as `infrastructure`, as the Workspace identity. It is immutable, case-insensitive on input and represented canonically in lowercase. Case variants identify the same Workspace; no two Workspaces can differ only by letter case. It is not an alias for an opaque UUID. No separate display name is needed initially. Workspace metadata is a collection of string key/value pairs; tags are a collection of strings. Neither supplies authorization. Principal membership and FileObject membership refer to the canonical identity directly. Validate and canonicalize Workspace identifiers before authorization or resource identity derivation. FileObject path case sensitivity remains open. Exact validation grammar is a technical refinement; see [Workspace persistence model](../architecture/persistence/Workspace.md). Workspace rename and deletion/reuse semantics are deferred.

### 3.1 FileObject identity — DM-01

**Decision (product-owner direction):** the identity of a FileObject is its full path, or a deterministic derivation of it. Because paths are scoped to a Workspace, the complete logical identity is the pair `(WorkspaceIdentity, CanonicalFullPath)`. An independent, location-stable FileObject identifier is not the primary domain identity.

For example, `sre:/knowledge/cisco/ise.md` is an illustrative representation, not a normative serialization. The Workspace identity is a semantic string; FileObject path canonicalization and deterministic composite-key representation remain technical/conceptual follow-up decisions (DF02, MCP-D02). Any encoding must preserve distinct logical identities without ambiguity. Only the canonical full path is part of the FileObject model; no separate display_path or requested_path is persisted. An optional response-only echo of the original request is a presentation concern, not domain state.

Rename and move are one Workspace structural operation: replace the source logical identity with the destination logical identity. Rename changes the final path component; move changes the parent path, and either may change both. The existing `move` operation covers both. ContentObject associations are preserved; no payload copy is required solely because of relocation. This describes the logical result, not a sequence of separate delete/create calls or a selected transaction mechanism.

A successful directory relocation changes the full-path identity of every affected descendant. Atomicity, subtree preconditions and supported recursive semantics remain open (MCP-D06). A same-path request does not change identity; its response semantics remain open.

A path reference does not inherently follow a relocated FileObject. The old path no longer identifies the moved resource after success; it may later identify a different resource. Redirects, aliases and reference-resolution guarantees beyond this baseline remain open (DF07). A path identity alone cannot distinguish deletion/recreation or intervening state changes. Resource-state observation tokens remain separate and must prevent a stale conditional mutation from targeting a recreated resource (BR-004, MCP-D05). No additional stable primary identifier or version history is implied.

Principal denotes the security subject, independently of the AI Agent use-case actor and any internal Dapr Actor. The authentication system supplies the trusted Principal description; identity mapping, attribute acquisition and refresh remain architectural decisions (DM-06).

## 4. Relationships and multiplicities

| Relationship | Multiplicity | Status |
|---|---|---|
| Workspace → FileObject | 0..* | Product-owner direction |
| FileObject → Workspace | Exactly 1 | Product-owner direction |
| FileObject → ContentManifest | 0..* | Digest-keyed embedded map (DM-05); exactly one retained manifest for initial ordinary files |
| FileObject → active ContentManifest | 0..1 | Selects a member of its map; exactly one for initial ordinary files |
| ContentManifest → previous ContentManifest | 0..1 | Optional logical predecessor identity, not a guarantee of historical availability |
| ContentManifest → ContentDescriptor | 0..* | General model; initial regular-file profile requires exactly one descriptor |
| ContentDescriptor → ContentObject | Exactly 1 | Content-addressed reference, not payload ownership |
| FileObject → ContentObject | 0..* (derived through manifests) | Initial ordinary-file profile has one active manifest with one descriptor; zero-reference semantics reserved |
| ContentObject → FileObject | 0..* | Derived from all retained manifest descriptors; zero references identifies a logical orphan (DM-07). Physical reuse scope remains open. |
| Principal → authorized Workspace identities | 0..* | Trusted authorization context provided by the authentication system (DM-06), not a persistent ANFS Grant relation |

A FileObject does not belong to multiple workspaces. Sharing content does not mean sharing the same logical FileObject. The reverse ContentObject multiplicity permits, but does not require, deduplication and copy-on-write. ContentObject existence without a live reference is not an entitlement to retain it indefinitely.

<a id="5-logical-namespace-and-directory-representation--dm-02"></a>

## 5. Workspace path consistency and directory representation — DM-02

**Decision (product-owner direction, initial phase):** adopt a Git-inspired implicit directory representation within each Workspace. Persist FileObjects for files, not directories. A non-root directory is a virtual projection of the proper path prefixes of committed FileObjects. No DirectoryObject, directory-marker FileObject, or persistent empty directory is required. Workspace is the domain concept; do not introduce Namespace as a separate entity, alias, or governance responsibility. Directory representation does not imply Git trees or Git object formats. Workspace governs the permitted membership of FileObjects and their canonical paths. Structural mutations add, remove or relocate FileObjects; changes to an existing FileObject's content or metadata do not change collection membership. These are domain responsibilities, not a prescribed persistence model or transaction algorithm.

The Workspace root `/` exists even when the Workspace contains no files. The first file at a nested path makes its ancestor prefixes visible; removing or moving the last descendant makes the now-unused non-root prefixes disappear. A zero-byte file remains a regular file, not a directory.

For example, the following three committed FileObjects imply three virtual directories:

```text
/project/src/main.py
/project/src/utils.py
/project/docs/README.md
```

The Workspace exposes the virtual directories `/project`, `/project/src` and `/project/docs` without persisting independent directory entities. Creating a file at an authorized nested path does not require prior parent creation. A path occupied by a file cannot also be a directory prefix: creation or relocation must reject incompatible ancestor/descendant collisions within the same Workspace.

List, glob and stat may expose virtual directory descriptors; these do not imply persisted directory metadata, a FileObject identity or a file revision. Subtree observation/precondition semantics are a separate open decision. A directory move/copy/delete, if supported, acts on affected FileObjects under the requested path prefix, not on a directory entity. The non-recursive removal protection remains applicable. Subtree atomicity, concurrency and result reporting remain open (MCP-D06). Workspace discovery operations must derive directory visibility within the authorized scope.

The general FileObject-to-ContentObject association remains 0..* through embedded manifests (DM-04, DM-05). In the initial regular-file profile, a confirmed file has one active and retained manifest with exactly one descriptor referencing a valid ContentObject, including a zero-byte payload. A manifest with zero descriptors is structurally distinct from a regular file with empty bytes; its potential semantics are reserved. Zero references do not represent directories under DM-02, and unresolved uploads must not be presented as confirmed files.

**Phase scope:** E01-AC01 (persist an empty directory) is deferred. B01-AC02 remains applicable to the empty Workspace root; persistent empty non-root directories are deferred. E01-AC02 (do not implicitly delete descendants) remains applicable. Original story text, priority and criterion identifiers are retained for traceability. The candidate `mkdir` specification is retained but excluded from the initial exposed tool set. A client adapter may emulate local directory creation, but such an operation must not claim durable creation in ANFS. An ordinary placeholder file is possible without introducing special marker semantics.

The precise canonical path grammar, symbolic-reference policy, directory descriptor fields, optional future explicit directories and recursive operation guarantees remain open.

## 6. Content associations and immutability

ContentObject bytes are immutable after successful persistence. Modifying logical file content changes the FileObject's content association to newly persisted immutable content; it does not mutate an existing payload. ContentObject identity is content-addressed under DM-03; physical reuse of identical payloads is a separate optimization.

### 6.1 ContentObject identity — DM-03

**Decision (product-owner direction):** the identity of a ContentObject is derived deterministically from the cryptographic digest of its exact payload bytes. It is independent of Workspace, FileObject identity, path, user metadata and upload time. A digest identifies a content payload, not its authorization scope or the logical file that references it.

The recommended candidate identifier is an algorithm-qualified digest, expressed conceptually as `(HashAlgorithm, Digest(ContentBytes))`. For example, `sha256:<digest>` follows a convention similar to OCI. SHA-256 is the proposed initial algorithm, not an approved algorithm or serialization requirement. The algorithm, encoding, collision-handling policy, integrity verification and S3 object-key mapping remain to be defined.

Identical byte sequences hashed with the same algorithm produce the same identity. A changed byte sequence must be treated as distinct content; an actual digest collision must not silently alias different payloads. Hash the exact bytes represented by the ContentObject, not a path, metadata, S3 ETag, or a transport-specific representation. Any storage transformation must preserve and verify that payload identity.

A successful content association must refer to complete, verified immutable content. A claimed digest alone is not proof of integrity or authorization. The upload, verification and commit protocol remains open (MCP-D04).

Content addressing enables reuse, copy-on-write and deduplication but does not establish a global physical content pool, a cross-workspace deduplication policy, a reference-counting mechanism, or a retention policy. The same content identity may be represented in physically isolated storage domains. Authorization must be evaluated against the logical FileObject and its Workspace; possession or knowledge of a digest must not confer access or disclose another workspace's contents.

FileObject identity, resource-state revision, logical content observation and individual ContentObject identity are distinct concepts. In a raw single-object layout the digest may underpin a logical content observation; in a multi-object layout the logical byte stream and its component payload identities must be distinguished. The MCP observation token remains opaque. Resource revisions must also distinguish intervening mutations and deletion/recreation even when the bytes are identical. Content addressing does not imply version history.

The zero-byte payload is a valid content-addressable object with a digest of the empty byte sequence. Under DM-02, a zero-byte regular file remains distinct from an absent path; no directory marker is needed.

### 6.2 Embedded content manifest — DM-04

**Decision (product-owner direction):** select the embedded-manifest option (C). Each FileObject embeds ContentManifest values (organized in a map under DM-05), each with an ordered collection of ContentDescriptors referring to immutable ContentObjects. Each manifest is part of the FileObject's state, not an independently persisted ManifestObject on S3. Descriptors contain references, not payload bytes. This adopts the structural idea of OCI descriptors without requiring OCI compatibility.

The general collection cardinality is 0..*. The initial profile limits it to at most one descriptor, and a confirmed ordinary file must have exactly one descriptor referring to a complete, verified payload. An empty regular file uses a descriptor referring to a zero-byte ContentObject. An active manifest with an empty descriptor collection is structurally distinguishable from a zero-byte file, and from a FileObject with no manifest. Its specific meaning, creation conditions, read behavior and exposure through interfaces remain reserved for a future decision. The model does not introduce a new public resource kind or allow ordinary write operations to create payload-free files. It does not interpret such a state as a directory or an incomplete upload.

| Descriptor count | Interpretation |
|---|---|
| 0 | No associated content; reserved for future semantics, not an ordinary zero-byte file or an implicit directory |
| 1, zero-byte payload | Valid empty regular file |
| 1, non-empty payload | Valid ordinary file under the initial profile |
| 2 or more | Reserved for future supported layouts; not permitted by the initial profile |

```mermaid
flowchart LR
    F[FileObject] --> M[Embedded ContentManifest]
    M --> D1[ContentDescriptor 1]
    D1 --> C1[ContentObject 1]
    M -. Future layout .-> D2[ContentDescriptor 2..N]
    D2 -. References .-> CN[ContentObjects]
```

A layout discriminator is a recommended schema refinement. The `objects` collection remains an array: future ordered block layouts may reuse the same ContentObject at different logical positions. Cardinality refers to descriptor entries, not distinct physical objects. Ordering, repeated references, offsets, logical size, logical-content identity and reconstruction rules must be defined before a multi-object layout is supported. No concatenation, chunking or history interpretation follows merely from the presence of the array.

Content layout and content history remain independent axes. A future chunked or segmented layout could describe one logical file state using multiple descriptors. Historical states are represented by distinct manifest entries (DM-05), not by interpreting the descriptor array as history.

### 6.3 Content history and manifest identity — DM-05

**Decision (approved product-owner direction):** the FileObject embeds a map of immutable ContentManifest values keyed by their deterministic, cryptographic content identity. The FileObject selects its active manifest explicitly. Each manifest contains an optional predecessor identity identifying the manifest it supersedes; a numeric version counter and an embedded identifier field are unnecessary. Map ordering has no semantic significance. General FileObject metadata is current-state metadata and is not versioned by this model.

The approved conceptual structure is:

- `manifests`: map from ManifestIdentity to ContentManifest, general cardinality 0..*.
- `active_manifest`: optional reference to the key of a manifest in the same map.
- `previous`: optional predecessor ManifestIdentity within each manifest value.
- `objects`: ordered array of ContentDescriptors within each manifest, general cardinality 0..*.

ManifestIdentity is derived from the canonical representation of the entire manifest value, including its predecessor, layout and ordered descriptor array. It is not stored redundantly inside the value. Identical canonical values under the same algorithm yield identical identifiers; different predecessor identities can distinguish manifests with identical payloads. Canonicalization, hash algorithm, domain separation/encoding and collision handling remain to be specified. A digest collision must not silently overwrite a different value. A manifest is immutable in the sense that any change to its canonical value requires a correspondingly different identity; no independent storage entity is introduced.

An illustrative initial regular FileObject (field names, layout identifier and digest strings are not a finalized schema):

```json
{
  "workspace": "sre",
  "path": "/knowledge/cisco/ise.md",
  "revision": "r_0001",
  "metadata": {
    "status": "draft"
  },
  "active_manifest": "sha256:m001...",
  "manifests": {
    "sha256:m001...": {
      "previous": null,
      "layout": "raw-v1",
      "objects": [
        {
          "digest": "sha256:aaa...",
          "size": 18340
        }
      ]
    }
  }
}
```

**Initial profile:** retain at most one manifest and at most one descriptor in each manifest; a confirmed ordinary file requires exactly one of each. No operational version history or block layout is exposed. With history disabled, replacement may construct the new sole manifest with `previous: null`, replacing the previous map entry and selecting the new active key in the same confirmed FileObject state. This is the proposed baseline predecessor convention, not a finalized retention algorithm. Metadata-only changes update FileObject state without changing the manifest. Revisions for concurrency remain independent from manifest identity, including when a resource is recreated or a mutation returns to identical content.

An empty map with no active manifest, a selected manifest with an empty descriptor array, and a selected manifest referring to a zero-byte payload are distinct structural states. Only the last is a supported empty regular file in the initial profile. The meanings and exposure of the first two states remain reserved. Neither represents a persisted directory or successful incomplete transfer.

A future history-enabled FileObject can retain multiple manifest entries with one active key:

```json
{
  "active_manifest": "sha256:m003...",
  "manifests": {
    "sha256:m001...": {
      "previous": null,
      "layout": "raw-v1",
      "objects": [{"digest": "sha256:aaa...", "size": 18340}]
    },
    "sha256:m002...": {
      "previous": "sha256:m001...",
      "layout": "raw-v1",
      "objects": [{"digest": "sha256:bbb...", "size": 19452}]
    },
    "sha256:m003...": {
      "previous": "sha256:m002...",
      "layout": "raw-v1",
      "objects": [{"digest": "sha256:ccc...", "size": 21104}]
    }
  }
}
```

These abbreviated digest strings illustrate relationships only. The history-enabled example is not an initial supported API or a storage schema.

The active key must resolve within the owning map. If no active key is present, no current content is selected. Predecessor references express logical ancestry, not authority to retrieve content. Retention may eventually remove predecessors; the treatment of missing predecessors, retention boundaries and historical traversal remains open. Do not rewrite an immutable manifest under its existing digest to truncate history. Branching, restore by switching the active key versus creating a successor with reused payloads, and copy/delete history policy are future decisions. No chronological guarantee or complete audit trail follows from ancestry alone. Manifest identity is not an event identifier.

Content-intrinsic properties must correspond to the selected manifest or be derived from its descriptors and logical content. General user metadata is not rolled back with content; the policy for stale annotations following content changes remains open. Content addressing and history do not authorize direct access to payloads or historical states. The existing logical content observation token remains opaque and is not required to equal ManifestIdentity: different manifests may describe identical bytes.

A confirmed mutation replaces or updates the manifest map and active selection as part of one consistent observable FileObject state; all content referenced by a confirmed regular file must be complete before confirmation. Copying produces independent FileObject state while potentially sharing immutable payloads. Historical manifest references, if enabled in the future, must be considered in content reclamation (DM-07). Full historical retrieval remains outside the current functional baseline. Storage transaction mechanisms and the future history API are not specified here.

## 7. Effects of common operations

| Operation | Logical effect | Content effect |
|---|---|---|
| Rename or move within a workspace | Replace the source path-based FileObject identity with the destination identity; rename is a special case of move. | Existing content remains unchanged. |
| Update metadata | Change authorized FileObject properties. | Original bytes remain unchanged. |
| Replace or edit content | Update the logical association and observable resource state. | Persist new immutable bytes or reuse an identical payload. |
| Copy | Create an independent FileObject. | May reference the same immutable payload initially; later modifications are independent. |
| Delete | Remove the FileObject from its Workspace. | Do not assume immediate physical erasure; other references may still exist. |

A resource-state observation and content-state observation are distinct (see the [MCP Shared Contract](mcp/shared-contract.md)). Content immutability does not imply historical version access or indefinite retention of unreferenced content. Logical FileObject identity changes on relocation; content identity is independent.

### 7.1 Content lifecycle and reclamation — DM-07

**Decision (product-owner direction):** a ContentObject is logically orphaned when no ContentDescriptor in any retained ContentManifest of any FileObject references its identity. All retained manifests count, irrespective of active selection, predecessor-chain reachability, Workspace membership or the caller's authorization scope. A retained historical manifest therefore keeps its referenced content live. Removing the active selection alone does not remove a reference.

The conceptual liveness predicate is:

```text
Live(content_id) =
  exists file in FileObjects,
         manifest in file.manifests.values(),
         descriptor in manifest.objects:
    descriptor.content_identity == content_id

Orphan(content_id) = not Live(content_id)
```

This predicate describes logical reachability, not an implementation query or a requirement to maintain reference counts. In a physically shared content pool, all FileObjects whose descriptors resolve to that pool must be considered, including those in different Workspaces. If the same digest is represented in independently isolated storage domains, reclamation of a particular physical representation must be evaluated against the references that depend on that representation. Physical reuse and isolation policy remain open under DM-03.

Copy may add references to the same immutable payload; a move preserves its content references. Replacing content in the initial single-manifest profile removes references no longer retained. Metadata-only changes do not affect reachability. Deleting a FileObject removes its manifest references, and a future retention policy removes the references of the discarded manifests. A repeated descriptor or a reference in any other retained manifest prevents orphaning.

Logical orphaning establishes eligibility for garbage collection, not an instruction to delete immediately. A newly uploaded payload awaiting association may have no committed FileObject reference. An orphan may become live again before reclamation. The physical deletion mechanism must therefore protect valid in-flight uploads, reads, transfers and reference commits, and ensure that deletion cannot invalidate a concurrently established committed reference. A stale observation of zero references is insufficient to guarantee safe deletion. These are implementation correctness requirements; no additional persistent domain entity, lease mechanism, reference counter, retention interval, scan strategy, execution cadence or transaction protocol is selected by this decision.

Physical deletion is distinct from removing a FileObject from a Workspace and is not a promise of immediate secure erasure. ANFS does not expose a separate user operation for deleting a ContentObject by digest. Future history retention determines which manifests remain part of the live set; garbage collection does not independently select which versions to retain.

## 8. Authorization direction — DM-06

**Decision (approved product-owner direction):** delegate authorization decisions through a Principal–Action–Resource contract. Workspace remains the initial authorization boundary. The authentication system supplies the trusted Principal description, including the identities of Workspaces the Principal is authorized to access. ANFS does not need to own a persistent Principal or Grant entity, or maintain Workspace, directory or FileObject ACLs in the initial model. Cerbos is the preferred candidate policy decision point; the engine selection, integration and concrete policies will be refined during technical architecture.

For a FileObject operation, Resource is a trusted projection of the target FileObject, including its Workspace identity. Action describes the requested application operation. A prospective FileObject projection can describe a creation destination before a file exists. Workspace-scoped operations may use a Workspace projection instead. No independently authorizable ContentManifest or ContentObject is introduced.

Illustrative authorization context (not a finalized endpoint or Cerbos request schema):

```json
{
  "principal": {
    "id": "agent:sre",
    "attr": {
      "workspaces": ["infrastructure", "shared-knowledge"]
    }
  },
  "action": "read",
  "resource": {
    "kind": "fileobject",
    "id": "infrastructure:/knowledge/cisco/ise.md",
    "attr": {
      "workspace": "infrastructure"
    }
  }
}
```

The proposed initial ordinary-file policy is membership of the resource's Workspace identity in the Principal's authorized Workspace list. The equivalent Workspace-level check uses the target Workspace identity. Application actions are explicit, even if the initial policy grants the same set of supported ordinary file operations to every member. Administrative actions and any future permission granularity require separately defined policies; Workspace membership does not automatically grant administration. Absence of an applicable authorization is not permission. The examples do not select a token format, attribute schema, authentication protocol or actual Cerbos policy.

Principal attributes must originate from the trusted authentication system, not unverified client-supplied values. Resource attributes must correspond to the canonical target and authoritative ANFS state or validated prospective destination. Authorization must apply to the actual operation and all affected resources, including queries, retries, status, references and transfers. Access to one FileObject does not grant access to another FileObject that happens to refer to the same immutable payload. Knowledge of a digest is not authorization.

**Collaboration:** independent private and shared Workspaces are the initial isolation mechanism. Shared Workspaces are those accessible to multiple authorized Principals, not a separate entity or a special file ACL. A reference does not grant access; recipients resolve it under their own Principal context. Distinct directories within one Workspace do not provide authorization isolation. Publication from a private Workspace to a shared Workspace requires separately authorized source and destination operations. The existing MCP copy/move contracts remain same-Workspace in the initial baseline; extending them across Workspaces is a candidate refinement, not a newly approved tool or guarantee. Existing authorized read/write can support publication where the applicable transfer mechanism permits it. The details of cross-Workspace transfer and publication remain open (DF06, MCP-D08).

Future policy refinement may use additional trusted Principal and Resource attributes or action-specific permissions without requiring a new primary FileObject identity. Authentication provider, membership source, attribute freshness and revocation, policy availability and enforcement, resource projections, administrative lifecycle, direct transfer credentials and physical content isolation remain open. No policy implementation or validated Cerbos configuration is delivered by this decision.

## 9. Invariants and candidate refinements

### Product-owner direction

- A Workspace may contain zero or more FileObjects; every FileObject belongs to exactly one Workspace.
- Workspace is the initial authorization boundary. Authorization is delegated using Principal, Action and Resource; the authentication system supplies the trusted Principal description, including authorized Workspace identities. ANFS does not require persistent Grant or Principal entities or file/directory ACLs (DM-06).
- A FileObject is identified by its Workspace and canonical full path (or a deterministic derivation). Rename and move are the same logical relocation operation.
- A FileObject contains the metadata needed for path-related and resource operations, and may reference zero or more ContentObjects.
- A ContentObject represents immutable file content persisted on S3 and is identified by a cryptographic digest of its exact payload bytes.
- FileObject embeds a digest-keyed map of immutable ContentManifest values, selects the active manifest by key, and supports an optional predecessor reference in each manifest. Each manifest contains an ordered array of 0..* descriptors (DM-04, DM-05).
- The initial ordinary-file profile requires one retained, active manifest and one descriptor. General metadata is not versioned; historical content and multi-object layouts are not initially exposed. Empty collections are reserved and distinct from a zero-byte payload.
- Initial directories are virtual path prefixes; the Workspace root always exists. No persistent empty non-root directory or directory-marker FileObject is required (DM-02).

- A ContentObject is logically orphaned only when no descriptor in any retained manifest of any FileObject references it. Orphan status permits consideration for reclamation, not immediate physical deletion (DM-07).

### Candidate refinements for review

- Cerbos is the preferred candidate for delegated policy evaluation; concrete membership policies, authorization context schemas and integration mechanisms remain to be refined.
- ContentObjects may be referenced by multiple FileObjects; the scope of reuse is undecided.
- An explicit layout discriminator and descriptor fields such as digest and payload size are candidate schema refinements; zero-reference semantics and future multi-object reconstruction remain open.
- Garbage collection strategy, transient-reference protection and physical deletion scheduling remain technical decisions.

## 10. Conceptual decision register

DM-01 and DM-03 are decided at the domain-identity level. DM-02 is decided for the initial Workspace path-consistency profile. DM-04 selects the embedded manifest and initial single-descriptor profile. DM-05 approves the digest-keyed manifest map, active selection and predecessor model with history disabled in the initial phase. DM-06 establishes the delegated authorization direction and authentication-supplied Principal context. DM-07 establishes the reachability criterion for logical orphaning. All seven conceptual decisions have an established direction; remaining details are tracked below.

| ID | Decision | Relationship to existing analysis |
|---|---|---|
| DM-01 | **Decided:** Workspace-scoped canonical full path (or deterministic derivation) is FileObject identity; move and rename are unified. Canonicalization, key encoding, reference resolution and state-observation semantics remain open. | DF02, DF07, MCP-D02, MCP-D05, MCP-D06 |
| DM-02 | **Decided for initial phase:** implicit directory prefixes, virtual root, no persistent directory objects or empty non-root directories. Persistent mkdir deferred; virtual descriptor and subtree semantics remain open. | DF02, DF08, B01, E01, C01, UC02, UC09, MCP-D06 |
| DM-03 | **Decided:** cryptographic digest of the exact ContentObject payload determines its identity. Algorithm and encoding, integrity/collision handling, physical reuse/deduplication scope and content lifetime remain open. | E03, BR-008, DF07, MCP-D04, MCP-D08, DM-07 |
| DM-04 | **Decided:** embedded ContentManifest value object with 0..* descriptors; initial profile limits cardinality to one, with exactly one for ordinary files including zero-byte files. Empty arrays are distinct and reserved. Layout encoding, zero-reference semantics, multi-object reconstruction and logical-content identity remain open. | C01, C02, D05, D07, BR-008, MCP-D03, MCP-D04, DM-05, DM-07 |
| DM-05 | **Decided:** digest-keyed embedded manifest map, explicit active key and optional predecessor identity; general metadata remains current-state only. Initial profile retains one manifest, without historical retrieval. Canonicalization, retention, restore, branching and history-aware copy/delete semantics remain open. | DM-04, DM-07, DF07, F06, MCP-D05 |
| DM-06 | **Direction approved:** delegated Principal–Action–Resource authorization, initial Workspace membership policy, trusted Principal description supplied by authentication, no required persistent Principal/Grant or file/directory ACLs. Cerbos is the preferred candidate. Policy granularity, authentication integration, revocation, administration and cross-Workspace publication remain open. | G01–G04, UC12, DF06, MCP-D04, MCP-D08 |
| DM-07 | **Decided:** logical orphaning occurs only when no descriptor in any retained manifest of any FileObject references the ContentObject. Orphaning is distinct from safe physical deletion. Physical storage scope, garbage collection mechanism, in-flight protection and retention/scheduling remain open. | D05, F01, F03, MCP-D04, MCP-D05 |

Candidate refinements still require reconciliation with the functional requirements. DM-01 and DM-03 record identity decisions; DM-02 records the initial Workspace path-consistency scope; DM-04 records the embedded-manifest choice; DM-05 records the approved history-ready map and initial single-manifest profile; DM-06 records the approved authorization direction, with technical details deferred; DM-07 records the logical orphaning criterion, with safe reclamation mechanics deferred. The manifest structure does not create new publicly supported resource types or change the current tool set. The original acceptance criteria and candidate catalog remain traceable, while persistent empty-directory support and mkdir exposure are explicitly deferred.

## 11. Related documentation

- [User Stories Overview](ANFS-user-stories-ai-agent.md)
- [Use Case Specifications](use-cases/README.md)
- [Business Rules](business-rules/README.md)
- [UC09 — Organize files within a Workspace (original use-case identifier retained)](use-cases/UC09-organize-namespace.md)
- [UC12 — Share artifacts](use-cases/UC12-share-artifacts.md)
- [MCP Shared Contract](mcp/shared-contract.md)

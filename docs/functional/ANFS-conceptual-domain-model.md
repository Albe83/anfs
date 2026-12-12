# ANFS — Conceptual Domain Model

| Attribute | Value |
|---|---|
| Version | 0.5 — draft for review |
| Date | December 12, 2026 |
| Scope | Core domain concepts, relationships and invariants |
| Status | Product-owner direction with explicit candidate refinements and open decisions |

## 1. Purpose

ANFS separates authorization scope, logical file identity and immutable content. This model establishes vocabulary and cardinalities before selecting persistent schemas, service responsibilities, APIs or physical content layouts. S3-backed immutable content is an explicit design direction. No object-key scheme, database mapping, manifest encoding or garbage-collection algorithm is specified.

## 2. Domain model

```mermaid
classDiagram
    class Actor
    class Grant
    class Workspace
    class FileObject
    class ContentManifest
    class ContentDescriptor
    class ContentObject
    Actor "1" -- "0..*" Grant : receives
    Workspace "1" -- "0..*" Grant : scopes
    Workspace "1" *-- "0..*" FileObject : owns
    FileObject "1" *-- "1" ContentManifest : embeds
    ContentManifest "1" *-- "0..*" ContentDescriptor : contains
    ContentDescriptor "0..*" --> "1" ContentObject : identifies
```

[Formal PlantUML source](ANFS-conceptual-domain-model.puml). The diagram includes candidate Grant reification and reverse ContentObject multiplicity, distinguished from the product-owner direction below. Composition expresses exclusive logical FileObject membership and embedded manifest/descriptor ownership, not a prescribed deletion transaction or physical storage relationship. The manifest and descriptors are value objects, not independently addressable entities. The general effective FileObject-to-ContentObject association is 0..* through the manifest; the initial regular-file profile constrains the number of descriptors to one.

## 3. Core entities

| Concept | Definition | Responsibility |
|---|---|---|
| Actor | Subject receiving authorization to act on a workspace. | Represents the security principal for an operation. It is not a Dapr Actor or other internal runtime component. |
| Grant | Candidate representation of an authorization relationship between an Actor and a Workspace. | Expresses permitted operations within that workspace. Its exact permissions, inheritance, expiration, revocation and storage representation are open. |
| Workspace | A collection of zero or more FileObjects. | Defines a logical namespace and, in the initial model, the root of authorization. |
| FileObject | A logical filesystem resource belonging to exactly one Workspace, identified by its canonical full path within that Workspace. | Holds the metadata needed to locate and organize the resource, inspect its state and operate on it; embeds a ContentManifest describing zero or more ContentObject references. |
| ContentManifest | An embedded value object describing the FileObject's content associations. | Contains a collection of ContentDescriptors; has no independent identity, API, or lifecycle. |
| ContentDescriptor | An embedded value describing a reference to one ContentObject. | Identifies the immutable payload by digest; additional descriptor properties and encoding remain to be specified. |
| ContentObject | An immutable content-addressed payload persisted on S3. | Represents the stored bytes, identified by a cryptographic digest of those bytes. It has no intrinsic logical file path or independent workspace grant. |

A FileObject is the central domain entity. Namespace metadata and user metadata belong conceptually to the FileObject, not to the underlying content payload. The FileObject may expose properties derived from its content. This is not a decision about which attributes must be stored versus computed.

### 3.1 FileObject identity — DM-01

**Decision (product-owner direction):** the identity of a FileObject is its full path, or a deterministic derivation of it. Because paths are scoped to a Workspace, the complete logical identity is the pair `(WorkspaceIdentity, CanonicalFullPath)`. An independent, location-stable FileObject identifier is not the primary domain identity.

For example, `sre:/knowledge/cisco/ise.md` is an illustrative representation, not a normative serialization. Canonicalization rules, Workspace identity encoding and the deterministic key representation remain technical/conceptual follow-up decisions (DF02, MCP-D02). Any encoding must preserve distinct logical identities without ambiguity.

Rename and move are one namespace operation: replace the source logical identity with the destination logical identity. Rename changes the final path component; move changes the parent path, and either may change both. The existing `move` operation covers both. ContentObject associations are preserved; no payload copy is required solely because of relocation. This describes the logical result, not a sequence of separate delete/create calls or a selected transaction mechanism.

A successful directory relocation changes the full-path identity of every affected descendant. Atomicity, subtree preconditions and supported recursive semantics remain open (MCP-D06). A same-path request does not change identity; its response semantics remain open.

A path reference does not inherently follow a relocated FileObject. The old path no longer identifies the moved resource after success; it may later identify a different resource. Redirects, aliases and reference-resolution guarantees beyond this baseline remain open (DF07). A path identity alone cannot distinguish deletion/recreation or intervening state changes. Resource-state observation tokens remain separate and must prevent a stale conditional mutation from targeting a recreated resource (BR-004, MCP-D05). No additional stable primary identifier or version history is implied.

The distinction between Actor and Grant is conceptual. Identity provider, human/service/agent identity mapping, group grants and internal authorization representation are not selected here.

## 4. Relationships and multiplicities

| Relationship | Multiplicity | Status |
|---|---|---|
| Workspace → FileObject | 0..* | Product-owner direction |
| FileObject → Workspace | Exactly 1 | Product-owner direction |
| FileObject → ContentManifest | Exactly 1 | Decided: embedded value object (DM-04) |
| ContentManifest → ContentDescriptor | 0..* | General model; initial regular-file profile requires exactly one descriptor |
| ContentDescriptor → ContentObject | Exactly 1 | Content-addressed reference, not payload ownership |
| FileObject → ContentObject | 0..* (derived through manifest) | General domain cardinality; initial profile allows at most one descriptor; zero-reference semantics reserved |
| ContentObject → FileObject | 0..* | Candidate: immutable content reuse and temporarily/unreferenced content; sharing scope remains open |
| Actor → Grant | 0..* | Candidate representation of workspace authorization |
| Workspace → Grant | 0..* | Candidate representation of workspace authorization |
| Grant → Actor and Workspace | Exactly one of each | Candidate; group or composite grants may require refinement |

A FileObject does not belong to multiple workspaces. Sharing content does not mean sharing the same logical FileObject. The reverse ContentObject multiplicity permits, but does not require, deduplication and copy-on-write. ContentObject existence without a live reference is not an entitlement to retain it indefinitely.

## 5. Logical namespace and directory representation — DM-02

**Decision (product-owner direction, initial phase):** adopt a Git-inspired implicit namespace. Persist FileObjects for files, not directories. A non-root directory is a virtual projection of the proper path prefixes of committed FileObjects. No DirectoryObject, directory-marker FileObject, or persistent empty directory is required. This is a namespace design, not a decision to implement Git trees or Git object formats.

The Workspace root `/` exists even when the Workspace contains no files. The first file at a nested path makes its ancestor prefixes visible; removing or moving the last descendant makes the now-unused non-root prefixes disappear. A zero-byte file remains a regular file, not a directory.

For example, the following three committed FileObjects imply three virtual directories:

```text
/project/src/main.py
/project/src/utils.py
/project/docs/README.md
```

The namespace contains `/project`, `/project/src` and `/project/docs` without persisting independent directory entities. Creating a file at an authorized nested path does not require prior parent creation. A path occupied by a file cannot also be a directory prefix: creation or relocation must reject incompatible ancestor/descendant collisions within the same Workspace.

List, glob and stat may expose virtual directory descriptors; these do not imply persisted directory metadata, a FileObject identity or a file revision. Subtree observation/precondition semantics are a separate open decision. A directory move/copy/delete, if supported, acts on affected FileObjects under the requested path prefix, not on a directory entity. The non-recursive removal protection remains applicable. Subtree atomicity, concurrency and result reporting remain open (MCP-D06). Namespace discovery must derive directory visibility within the authorized scope.

The general FileObject-to-ContentObject association remains 0..* through the embedded manifest (DM-04). In the initial regular-file profile, a confirmed file has exactly one descriptor referencing a valid ContentObject, including a zero-byte payload. A manifest with zero descriptors is structurally distinct from a regular file with empty bytes; its potential semantics are reserved. Zero references do not represent directories under DM-02, and unresolved uploads must not be presented as confirmed files.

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

**Decision (product-owner direction):** select the embedded-manifest option (C). Each FileObject contains a ContentManifest value object with a collection of ContentDescriptors referring to immutable ContentObjects. The manifest is part of the FileObject's metadata/state, not an independently persisted or addressable ManifestObject on S3. Descriptors contain references, not payload bytes. This adopts the structural idea of OCI descriptors without requiring OCI compatibility.

The general collection cardinality is 0..*. The initial profile limits it to at most one descriptor, and a confirmed ordinary file must have exactly one descriptor referring to a complete, verified payload. An empty regular file uses a descriptor referring to a zero-byte ContentObject. A FileObject with an empty descriptor collection is structurally distinguishable from a zero-byte file. Its specific meaning, creation conditions, read behavior and exposure through interfaces remain reserved for a future decision. The model does not introduce a new public resource kind or allow ordinary write operations to create payload-free files. It does not interpret such a state as a directory or an incomplete upload.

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

A layout discriminator is a recommended schema refinement so that future descriptor collections can be interpreted unambiguously. For illustration only, a single-object layout could use the following embedded representation:

```json
{
  "workspace": "sre",
  "path": "/knowledge/runbook.md",
  "content": {
    "layout": "raw-v1",
    "objects": [
      {
        "digest": "sha256:<digest>",
        "size": 18340
      }
    ]
  }
}
```

An empty array (`"objects": []`) is structurally different from an array with a descriptor whose payload size is zero. The illustration does not approve field names, algorithm, serialization, or an API for creating zero-reference FileObjects.

A descriptor collection is not necessarily a set of unique digests: future ordered block layouts may reuse the same ContentObject at different logical positions. Cardinality refers to descriptor entries, not the number of distinct physical objects. Ordering, repeated references, offsets, logical size, logical-content identity and reconstruction rules must be defined by any future multi-object layout before it is supported. No concatenation, chunking or history interpretation is assumed merely because an array exists.

Content layout and content history remain independent axes. A future chunked or segmented layout could describe one logical file state using multiple descriptors. A versioning model could retain several historical manifest states, but the array itself is not a version history. DM-05 remains open; full historical retrieval remains outside the current functional baseline. An external immutable manifest could be considered in a later evolution, but it is not the selected initial model.

A confirmed mutation replaces or updates the embedded manifest as part of the observable FileObject state; all referenced content must be complete before confirmation. Copying can duplicate the embedded value while preserving independent FileObject state and potentially sharing immutable payloads. Storage transactions, integrity verification, reuse boundaries and reclamation remain to be specified.

## 7. Effects of common operations

| Operation | Logical effect | Content effect |
|---|---|---|
| Rename or move within a workspace | Replace the source path-based FileObject identity with the destination identity; rename is a special case of move. | Existing content remains unchanged. |
| Update metadata | Change authorized FileObject properties. | Original bytes remain unchanged. |
| Replace or edit content | Update the logical association and observable resource state. | Persist new immutable bytes or reuse an identical payload. |
| Copy | Create an independent FileObject. | May reference the same immutable payload initially; later modifications are independent. |
| Delete | Remove the FileObject from the logical namespace. | Do not assume immediate physical erasure; other references may still exist. |

A resource-state observation and content-state observation are distinct (see the [MCP Shared Contract](mcp/shared-contract.md)). Content immutability does not imply historical version access or indefinite retention of unreferenced content. Logical FileObject identity changes on relocation; content identity is independent.

## 8. Authorization implications

The initial authorization root is Workspace. An Actor receives grants for operations on FileObjects belonging to a Workspace. Grants are evaluated for the logical operation and its scope, not merely for possession of an underlying S3 object identifier. If content is reused across FileObjects, access to one logical resource does not grant access to another logical resource's namespace or metadata.

**Consistency issue to resolve:** current UC12 and G02 describe isolated private and shared areas, and the MCP contract presently assumes same-workspace copy/move and leaves cross-workspace transfer open. Workspace-only authorization cannot implement distinct visibility for two directories inside one workspace without an additional policy mechanism. Private and shared workspaces are a natural candidate alternative, but publication between them would require a separately defined authorized cross-workspace operation. Do not silently add per-file ACLs or cross-workspace tools. Reconcile DF06 and MCP-D08 before freezing those contracts.

The shared content pool's physical scope, per-workspace isolation or deduplication boundaries, direct transfer credentials, and revocation semantics are open. This model does not authorize direct S3 access on the basis of an object identifier.

## 9. Invariants and candidate refinements

### Product-owner direction

- A Workspace may contain zero or more FileObjects; every FileObject belongs to exactly one Workspace.
- Workspace is the initial authorization root for operations on its FileObjects.
- A FileObject is identified by its Workspace and canonical full path (or a deterministic derivation). Rename and move are the same logical relocation operation.
- A FileObject contains the metadata needed for logical namespace and resource operations, and may reference zero or more ContentObjects.
- A ContentObject represents immutable file content persisted on S3 and is identified by a cryptographic digest of its exact payload bytes.
- FileObject embeds a ContentManifest value object containing 0..* ContentDescriptors. The initial ordinary-file profile requires exactly one descriptor; zero entries are reserved and distinct from a zero-byte payload. Multiple entries do not yet imply a supported layout or history semantics (DM-04).
- Initial directories are virtual path prefixes; the Workspace root always exists. No persistent empty non-root directory or directory-marker FileObject is required (DM-02).

### Candidate refinements for review

- A Grant represents a subject/workspace/operation relationship.
- ContentObjects may be referenced by multiple FileObjects; the scope of reuse is undecided.
- An explicit layout discriminator and descriptor fields such as digest and payload size are candidate schema refinements; zero-reference semantics and future multi-object reconstruction remain open.
- Namespace deletion and physical content reclamation are distinct concerns.

## 10. Conceptual decision register

DM-01 and DM-03 are decided at the domain-identity level. DM-02 is decided for the initial namespace phase. DM-04 selects the embedded manifest and initial single-descriptor profile. Remaining details are tracked below; other conceptual decisions remain open.

| ID | Decision | Relationship to existing analysis |
|---|---|---|
| DM-01 | **Decided:** Workspace-scoped canonical full path (or deterministic derivation) is FileObject identity; move and rename are unified. Canonicalization, key encoding, reference resolution and state-observation semantics remain open. | DF02, DF07, MCP-D02, MCP-D05, MCP-D06 |
| DM-02 | **Decided for initial phase:** implicit directory prefixes, virtual root, no persistent directory objects or empty non-root directories. Persistent mkdir deferred; virtual descriptor and subtree semantics remain open. | DF02, DF08, B01, E01, C01, UC02, UC09, MCP-D06 |
| DM-03 | **Decided:** cryptographic digest of the exact ContentObject payload determines its identity. Algorithm and encoding, integrity/collision handling, physical reuse/deduplication scope and content lifetime remain open. | E03, BR-008, DF07, MCP-D04, MCP-D08, DM-07 |
| DM-04 | **Decided:** embedded ContentManifest value object with 0..* descriptors; initial profile limits cardinality to one, with exactly one for ordinary files including zero-byte files. Empty arrays are distinct and reserved. Layout encoding, zero-reference semantics, multi-object reconstruction and logical-content identity remain open. | C01, C02, D05, D07, BR-008, MCP-D03, MCP-D04, DM-05, DM-07 |
| DM-05 | Current content only versus retained history; if retained, version identity and retention. | DF07, F06; historical retrieval currently out of scope |
| DM-06 | Grant semantics and workspace-only authorization versus isolated/shared-area requirements and authorized workspace-to-workspace publication. | G01–G04, UC12, DF06, MCP-D08 |
| DM-07 | Unreferenced immutable content reclamation, incomplete transfers and safe reference lifetime. | D05, F01, F03, MCP-D04, MCP-D05 |

Candidate refinements still require reconciliation with the functional requirements. DM-01 and DM-03 record identity decisions; DM-02 records the initial namespace scope; DM-04 records the embedded-manifest choice. The manifest structure does not create new publicly supported resource types or change the current tool set. The original acceptance criteria and candidate catalog remain traceable, while persistent empty-directory support and mkdir exposure are explicitly deferred.

## 11. Related documentation

- [User Stories Overview](ANFS-user-stories-ai-agent.md)
- [Use Case Specifications](use-cases/README.md)
- [Business Rules](business-rules/README.md)
- [UC09 — Organize the namespace](use-cases/UC09-organize-namespace.md)
- [UC12 — Share artifacts](use-cases/UC12-share-artifacts.md)
- [MCP Shared Contract](mcp/shared-contract.md)

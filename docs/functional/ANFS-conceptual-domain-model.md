# ANFS — Conceptual Domain Model

| Attribute | Value |
|---|---|
| Version | 0.1 — draft for review |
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
    class ContentObject
    Actor "1" -- "0..*" Grant : receives
    Workspace "1" -- "0..*" Grant : scopes
    Workspace "1" *-- "0..*" FileObject : owns
    FileObject "0..*" -- "0..*" ContentObject : references
```

[Formal PlantUML source](ANFS-conceptual-domain-model.puml). The diagram includes candidate Grant reification and reverse ContentObject multiplicity, distinguished from the product-owner direction below. Composition expresses exclusive logical FileObject membership, not a prescribed deletion transaction or a physical storage relationship.

## 3. Core entities

| Concept | Definition | Responsibility |
|---|---|---|
| Actor | Subject receiving authorization to act on a workspace. | Represents the security principal for an operation. It is not a Dapr Actor or other internal runtime component. |
| Grant | Candidate representation of an authorization relationship between an Actor and a Workspace. | Expresses permitted operations within that workspace. Its exact permissions, inheritance, expiration, revocation and storage representation are open. |
| Workspace | A collection of zero or more FileObjects. | Defines a logical namespace and, in the initial model, the root of authorization. |
| FileObject | A logical filesystem resource belonging to exactly one Workspace. | Holds the metadata needed to locate and organize the resource, inspect its state and operate on it; references zero or more ContentObjects. |
| ContentObject | An immutable content payload persisted on S3. | Represents the stored bytes. It has no intrinsic logical file path or independent workspace grant. |

A FileObject is the central domain entity. Namespace metadata and user metadata belong conceptually to the FileObject, not to the underlying content payload. The FileObject may expose properties derived from its content. This is not a decision about which attributes must be stored versus computed.

The distinction between Actor and Grant is conceptual. Identity provider, human/service/agent identity mapping, group grants and internal authorization representation are not selected here.

## 4. Relationships and multiplicities

| Relationship | Multiplicity | Status |
|---|---|---|
| Workspace → FileObject | 0..* | Product-owner direction |
| FileObject → Workspace | Exactly 1 | Product-owner direction |
| FileObject → ContentObject | 0..* | Product-owner direction; interpretation of multiplicity remains open |
| ContentObject → FileObject | 0..* | Candidate: immutable content reuse and temporarily/unreferenced content; sharing scope remains open |
| Actor → Grant | 0..* | Candidate representation of workspace authorization |
| Workspace → Grant | 0..* | Candidate representation of workspace authorization |
| Grant → Actor and Workspace | Exactly one of each | Candidate; group or composite grants may require refinement |

A FileObject does not belong to multiple workspaces. Sharing content does not mean sharing the same logical FileObject. The reverse ContentObject multiplicity permits, but does not require, deduplication and copy-on-write. ContentObject existence without a live reference is not an entitlement to retain it indefinitely.

## 5. Logical namespace and directory representation

The product-owner direction is to avoid introducing a separate DirectoryObject entity at this stage. A FileObject with no associated ContentObject is a candidate representation of a directory marker. Non-empty directories may also be represented by the same marker plus descendant paths; directory emptiness is a property of the namespace, not of its content-reference count.

A distinction is necessary between:

| Logical resource | Associated ContentObjects | Meaning |
|---|---|---|
| Directory marker | 0 | No file payload; may have zero or more descendant paths |
| Empty regular file | 1 | A valid immutable zero-byte payload in the candidate raw layout |
| Non-empty regular file | 1 | A valid immutable payload in the candidate raw layout |
| Multi-content regular file | 2..* | Interpretation requires an explicitly defined layout/history model |

The zero-byte payload is not the absence of a payload. This convention is a candidate refinement, needed to distinguish valid empty regular files (C01) from empty directories (E01).

A separate DirectoryObject class is unnecessary for this representation. Whether to store an explicit resource-kind discriminator in FileObject metadata, infer it from association cardinality, or permit additional namespace states remains open. Pending uploads or unresolved writes must not be interpreted as confirmed directory markers.

A directory marker can have descendants even though it has no ContentObjects. Conversely, an empty directory must remain discoverable without descendants. Whether non-empty parent directories must have explicit markers or may be inferred from paths remains open (DF02). The workspace root may be a virtual namespace root; it need not be a FileObject. Path uniqueness within a workspace and non-conflicting file/directory paths are candidate namespace invariants, not a chosen indexing scheme.

## 6. Content associations and immutability

ContentObject bytes are immutable after successful persistence. Modifying logical file content changes the FileObject's content association to newly persisted immutable content; it does not mutate an existing payload. Reusing an identical immutable payload is a possible optimization, not a requirement to use content-addressable storage.

A FileObject can associate with more than one ContentObject. Cardinality alone cannot determine what those references mean. At least two independent design axes exist:

| Axis | Question |
|---|---|
| Content layout | How are the bytes of a single logical file state represented: one raw object or multiple blocks/chunks? |
| Content history | Does the FileObject retain only its current logical content state or multiple historical states? |

These axes can be combined but must not be conflated.

```mermaid
flowchart TD
    F[FileObject]
    F --> R[Single raw content]
    F -. Candidate .-> M[Manifest-like content description]
    R --> C1[ContentObject]
    M --> C2[ContentObject A]
    M --> C3[ContentObject B]
    M --> C4[ContentObject N]
```

A manifest-like description inspired by OCI is a possible extension. It could identify an ordered block layout, describe a logical content version, or refer to several layouts if history is later introduced. An ordered block layout needs enough information to reconstruct exact logical bytes; historical versions need a distinct state identity and selection semantics. The manifest's entity status, persistence location, descriptors, ordering and encoding are deliberately undecided. The analogy does not establish OCI compatibility.

The candidate initial raw layout uses one ContentObject per regular file, including zero-byte files. This is a recommended starting point rather than an approved restriction. Multi-object storage and version history remain independent open decisions. Full historical version retrieval remains outside the current functional baseline.

## 7. Effects of common operations

| Operation | Logical effect | Content effect |
|---|---|---|
| Rename or move within a workspace | Change FileObject namespace metadata. Whether persistent logical identity survives rename is still open. | Existing content remains unchanged. |
| Update metadata | Change authorized FileObject properties. | Original bytes remain unchanged. |
| Replace or edit content | Update the logical association and observable resource state. | Persist new immutable bytes or reuse an identical payload. |
| Copy | Create an independent FileObject. | May reference the same immutable payload initially; later modifications are independent. |
| Delete | Remove the FileObject from the logical namespace. | Do not assume immediate physical erasure; other references may still exist. |

A resource-state observation and content-state observation are distinct (see the [MCP Shared Contract](mcp/shared-contract.md)). Content immutability does not itself imply historical version access, stable logical identity across rename, or indefinite retention of unreferenced content.

## 8. Authorization implications

The initial authorization root is Workspace. An Actor receives grants for operations on FileObjects belonging to a Workspace. Grants are evaluated for the logical operation and its scope, not merely for possession of an underlying S3 object identifier. If content is reused across FileObjects, access to one logical resource does not grant access to another logical resource's namespace or metadata.

**Consistency issue to resolve:** current UC12 and G02 describe isolated private and shared areas, and the MCP contract presently assumes same-workspace copy/move and leaves cross-workspace transfer open. Workspace-only authorization cannot implement distinct visibility for two directories inside one workspace without an additional policy mechanism. Private and shared workspaces are a natural candidate alternative, but publication between them would require a separately defined authorized cross-workspace operation. Do not silently add per-file ACLs or cross-workspace tools. Reconcile DF06 and MCP-D08 before freezing those contracts.

The shared content pool's physical scope, per-workspace isolation or deduplication boundaries, direct transfer credentials, and revocation semantics are open. This model does not authorize direct S3 access on the basis of an object identifier.

## 9. Invariants and candidate refinements

### Product-owner direction

- A Workspace may contain zero or more FileObjects; every FileObject belongs to exactly one Workspace.
- Workspace is the initial authorization root for operations on its FileObjects.
- A FileObject contains the metadata needed for logical namespace and resource operations, and may reference zero or more ContentObjects.
- A ContentObject represents immutable file content persisted on S3.
- Multiple content references do not yet imply any specific layout or history semantics.

### Candidate refinements for review

- A Grant represents a subject/workspace/operation relationship.
- ContentObjects may be referenced by multiple FileObjects; the scope of reuse is undecided.
- Directory markers have no content references; a zero-byte regular file has an explicit zero-byte payload under the raw layout.
- Each namespace path identifies at most one logical resource within a workspace.
- Namespace deletion and physical content reclamation are distinct concerns.

## 10. Open conceptual decisions

| ID | Decision | Relationship to existing analysis |
|---|---|---|
| DM-01 | FileObject identity: path-based or stable identity independent of location; rename and delete/recreate semantics. | DF02, DF07, MCP-D05 |
| DM-02 | Directory markers, explicit/inferred parents, resource-kind discriminator and root representation. | DF02, E01, C01, UC09 |
| DM-03 | ContentObject identity, reuse/deduplication scope and content lifetime. | E03, BR-008, DF07 |
| DM-04 | Raw versus manifest/block layout; ordered reconstruction and content identity. | C02, D05, D07, MCP-D03, MCP-D04 |
| DM-05 | Current content only versus retained history; if retained, version identity and retention. | DF07, F06; historical retrieval currently out of scope |
| DM-06 | Grant semantics and workspace-only authorization versus isolated/shared-area requirements and authorized workspace-to-workspace publication. | G01–G04, UC12, DF06, MCP-D08 |
| DM-07 | Unreferenced immutable content reclamation, incomplete transfers and safe reference lifetime. | D05, F01, F03, MCP-D04, MCP-D05 |

The conceptual model must be reconciled with the existing functional requirements before any candidate refinement is approved. No functional requirement or tool contract is changed by this document.

## 11. Related documentation

- [User Stories Overview](ANFS-user-stories-ai-agent.md)
- [Use Case Specifications](use-cases/README.md)
- [Business Rules](business-rules/README.md)
- [UC09 — Organize the namespace](use-cases/UC09-organize-namespace.md)
- [UC12 — Share artifacts](use-cases/UC12-share-artifacts.md)
- [MCP Shared Contract](mcp/shared-contract.md)

# ANFS — Ceph RGW Content Implementation Notes

| Attribute | Value |
|---|---|
| Status | Documentary and source-code feasibility findings; runtime conformance pending |
| Reviewed | December 12, 2026 |
| Source baseline | Ceph Tentacle v20.2.5 |
| Owners | ContentService (including ContentActor and ContentEventAdapter); MCPServer storage adapter |
| Related architecture | AR-02, AR-03, AR-05, AR-07 |

## 1. Purpose and scope

Preserve the technical discoveries from the upload-first design review so implementers do not have to repeat the investigation. This is implementation guidance and a qualification baseline, not a passed integration test, selected SDK, final hash algorithm or frozen deployment configuration. Read the [validation spike](../validation/ceph-rgw-validation.md) for the test matrix and record actual results there.

ContentActor and ContentEventAdapter are internal components of ContentService, not separately deployed ANFS services. MCPServer drives the ordinary logical write; FileService alone authorizes and commits the FileObject.

## 2. Source-code findings

The following findings refer to the **v20.2.5 tag**, not the moving main branch.

| Finding | Source |
|---|---|
| RGW reads the HTTP conditional-write header into if_nomatch. | [rgw_rest_s3.cc:2796–2797](https://github.com/ceph/ceph/blob/v20.2.5/src/rgw/rgw_rest_s3.cc#L2796-L2797) |
| The checksum implementation recognizes SHA256 and reads the algorithm selector from x-amz-checksum-algorithm or x-amz-sdk-checksum-algorithm. | [rgw_cksum_pipe.h:30–85](https://github.com/ceph/ceph/blob/v20.2.5/src/rgw/rgw_cksum_pipe.h#L30-L85) |
| RGW's checksum filter reads the expected value from the algorithm-specific header and compares it with the computed armored checksum. | [rgw_cksum_pipe.h:193–210](https://github.com/ceph/ceph/blob/v20.2.5/src/rgw/rgw_cksum_pipe.h#L193-L210) |
| PUT processing constructs a checksum filter before payload processing; do not assume the presence of a checksum value header alone proves that the filter runs. | [rgw_op.cc:4672–4726](https://github.com/ceph/ceph/blob/v20.2.5/src/rgw/rgw_op.cc#L4672-L4726) |
| A supplied checksum mismatch returns ERR_BAD_DIGEST before object completion. The successful path passes checksum attributes and conditional headers to processor->complete. | [rgw_op.cc:4883–4966](https://github.com/ceph/ceph/blob/v20.2.5/src/rgw/rgw_op.cc#L4883-L4966) |
| Notification publication is reserved before upload processing and committed after object completion. This is not an end-to-end guarantee that an actor received or processed the event. | [rgw_op.cc:4546–4554](https://github.com/ceph/ceph/blob/v20.2.5/src/rgw/rgw_op.cc#L4546-L4554), [4987–4991](https://github.com/ceph/ceph/blob/v20.2.5/src/rgw/rgw_op.cc#L4987-L4991) |

The code confirms relevant parsing, verification and completion paths. It does not by itself prove atomic behavior under concurrent requests, every signature validation path, or production topology consistency. Those remain runtime qualification cases.

Use a patched Ceph release. See the [Tentacle 20.2.5 release notes](https://ceph.com/en/news/blog/2026/v20-2-5-tentacle-released/) and [CVE-2026-54330](https://docs.ceph.com/en/latest/security/CVE-2026-54330/) regarding unauthorized header injection with presigned requests. Verify the actual installed build and applicable security fixes; 20.2.5 is the review baseline, not a permanent version pin.

## 3. Candidate single-part upload contract

Compute the digest over the **exact original payload bytes**, after decoding the MCP input representation and without text normalization or implicit newline insertion. SHA-256 is the qualification candidate. For the initial single storage domain, use the canonical algorithm-qualified identity verbatim as the key.

Illustrative language-independent derivation:

```text
raw_digest = SHA256(payload_bytes)       # 32 raw bytes
object_key = "sha256:" + HEX(raw_digest)
checksum_header = BASE64(raw_digest)    # not base64 of the hex string
```

The ContentService signing adapter receives trusted Principal context and the content identity, independently authorizes physical creation, validates canonical identity encoding, derives the checksum value from that identity and selects the configured bucket. Do not accept a separately caller-chosen checksum or destination inconsistent with the identity.

Candidate request (illustrative; actual URL includes the SigV4 query and proper key encoding):

```http
PUT /anfs-content/sha256:<hex-digest>
If-None-Match: *
x-amz-sdk-checksum-algorithm: SHA256
x-amz-checksum-sha256: <base64-of-raw-digest>

<exact payload bytes>
```

The SDK-generated presigned URL must bind the method, destination and required header values. Inspect X-Amz-SignedHeaders for if-none-match, x-amz-sdk-checksum-algorithm and x-amz-checksum-sha256 (in addition to host and any other required headers). Preserve the signed request and exact header values in the upload adapter. Qualify the SDK's real generated request rather than assuming options or an HTTP wrapper preserve the signature. Do not confuse x-amz-content-sha256 (SigV4 payload handling) with x-amz-checksum-sha256 (object integrity).

Candidate capability response: URL plus method, required headers and expiry; exact response schema is open. Do not log full presigned URLs or credentials. A presigned capability delegates a constrained request under the signing identity, not an end-Principal S3 account. MCPServer's ordinary service credential needs scoped GetObject; the candidate upload uses the signed PUT, not unrestricted standing PUT permissions.

Use a non-versioned bucket in the initial qualification profile. A preliminary HEAD may avoid redundant uploads but is not a concurrency control. The storage layer must enforce create-only semantics at commit; neither a ContentActor turn nor a HEAD-then-PUT sequence is sufficient. Prevent alternative write paths (including copy, multipart completion, metadata replacement and other credentials) from bypassing the immutable-key contract. The exact policy/configuration is a qualification item.

## 4. Handling outcomes

| Storage outcome | Application handling |
|---|---|
| Successful qualified PUT | Verified availability may be accepted under the reviewed trusted readiness-evidence contract; request FileService create/conditional update. |
| Existing-key conditional failure (candidate HTTP 412) | Resolve verified reuse. Existence alone does not establish exact bytes; verify against trusted provenance/checksum or rehash if required. No overwrite. |
| Concurrent conflict (if backend returns HTTP 409) | Resolve actual state and retry according to the reviewed operation contract; never fall back to unconditional PUT. |
| Checksum mismatch, invalid signature, denied or expired capability | Do not commit the FileObject from this failed transfer. |
| Timeout, lost response or uncertain upload result | Resolve verified availability before the logical commit. Do not infer success or failure from the timeout. |
| FileService denial or stale revision after successful upload | Leave the existing logical state unchanged. Retain the content; it may be orphaned, not automatically safe to delete. |

Status codes are candidates until actual RGW responses are recorded. ETag is not the ContentObject digest. The readiness evidence accepted by FileService and operation-id recovery are still open. In a system where all physical writes are qualified and controlled, existing verified objects may be reused without re-reading all bytes, but that trust invariant must be established. If the combined signed checksum/create-only protocol fails qualification, require synchronous verification or another reviewed immutable creation mechanism before logical commit.

Single-part SHA-256 is not a multipart protocol. A composite multipart checksum must not be interpreted as the SHA-256 of the entire original payload. Multipart finalization and integrity remain separate design work.

## 5. Event adapter and actor activation

[RGW bucket notifications](https://docs.ceph.com/en/latest/radosgw/notifications/) document HTTP, AMQP and Kafka destinations and persistent asynchronous notifications. Use ObjectCreated:Put for the initial single-part flow; add CompleteMultipartUpload only with the multipart contract. The event transport and integration with Dapr remain open.

Preferred internal path:

```text
Ceph RGW ObjectCreated:Put
  -> ContentService.ContentEventAdapter
  -> validate origin, event type and configured storage scope
  -> interpret event object key using actual RGW event encoding
  -> invoke ContentService.ContentActor(actor_id = canonical object identity)
  -> Dapr virtual actor activation / idempotent lifecycle processing
```

Verify the actual notification envelope, key encoding and escaping (including the colon in the digest key); do not assume that a wire-encoded key equals the canonical actor ID or decode twice. Authenticate the event ingress and reject events outside the configured scope. Treat event metadata as a trigger, not as proof of byte integrity or logical file association.

The notification may arrive before or after logical commit. Existing-object reuse may not emit a new creation event. Duplicate deliveries, retries and missed notifications require idempotent processing and reconciliation. Test queue saturation and failure behavior; persistent asynchronous delivery does not mean that uploading can never be affected by notification infrastructure. Acknowledge delivery according to the selected transport and durable processing contract; no exact-once guarantee is assumed.

ContentActor is not responsible for completing the ordinary logical write. Inspection, tagging, classification and semantic ingestion may execute independently after verified creation, subject to future design. Tag mutations must not rewrite payload bytes; tags are observed state, not authoritative liveness or authorization. No automatic reclamation in v0.1.

## 6. Handoff and qualification checklist

- [ ] Record deployed RGW build, configuration, SDK version and notification mode.
- [ ] Inspect generated signed headers; exercise valid request and omitted/changed header, key and method.
- [ ] Upload wrong bytes with the original expected digest; prove rejection and no visible object at the target key.
- [ ] Test simultaneous create-only requests and preserve the original bytes; record actual status codes.
- [ ] Exercise empty/binary content, exact key round-trip, successful PUT followed by GET/HEAD, existing-key reuse and lost response.
- [ ] Verify credential scope and absence of alternate overwrite/delete/tagging paths for ordinary BFF access.
- [ ] Verify event encoding, origin checks, duplicate/retry behavior, actor identity and failure/reconciliation paths.
- [ ] Record evidence in [RGW validation spike](../validation/ceph-rgw-validation.md) (RGW-01 through RGW-13 as applicable).

No runtime test has been executed. This document consolidates the previous source investigation and makes its implementation implications explicit; it does not select the SDK, event broker, state store or production release.

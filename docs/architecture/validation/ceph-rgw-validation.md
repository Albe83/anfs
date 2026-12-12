# ANFS — Ceph RGW Technology Validation Spike

**Status:** documentary/source feasibility reviewed; runtime tests planned, not executed. **Owner:** ContentService technical design (AR-07). **Milestone:** qualify the foundation storage contract before implementing its production-shaped transfer path.

Ceph RGW is the candidate S3 backend. Its documented API offers useful storage primitives, but the selected Ceph release, build, configuration, client SDK and signing strategy must be tested together. Do not infer integrity enforcement from the ability to store a checksum header, an ETag or an object metadata value. No minimum release is selected by this document.

## Documentary/source verification — December 12, 2026

Positive feasibility review, not runtime conformance. Use Tentacle 20.2.5 as the initial qualification candidate (not a frozen deployment decision). Its [release notes](https://ceph.com/en/news/blog/2026/v20-2-5-tentacle-released/) include conditional-write and SigV4 fixes. [CVE-2026-54330](https://docs.ceph.com/en/latest/security/CVE-2026-54330/) documents unsigned-header injection and the patched versions; avoid unpatched releases. The 20.2.5 code reads the conditional header ([rgw_rest_s3.cc](https://github.com/ceph/ceph/blob/v20.2.5/src/rgw/rgw_rest_s3.cc#L2796-L2797)), recognizes SHA256 and compares expected vs computed checksum ([rgw_cksum_pipe.h](https://github.com/ceph/ceph/blob/v20.2.5/src/rgw/rgw_cksum_pipe.h#L193-L210)), rejects mismatch before final object completion and passes conditional headers into completion ([rgw_op.cc](https://github.com/ceph/ceph/blob/v20.2.5/src/rgw/rgw_op.cc#L4883-L4966)). The checksum algorithm header selects the checksum filter; do not rely on the checksum value header alone. [RGW consistency](https://docs.ceph.com/en/latest/dev/radosgw/bucket_index/) documents read-after-write. [Notifications](https://docs.ceph.com/en/latest/radosgw/notifications/) document HTTP/AMQP/Kafka and persistent asynchronous delivery with retries; queue saturation can cause 503, and notification failure must be handled.

Candidate signed request: PUT exact digest key, If-None-Match: *, x-amz-sdk-checksum-algorithm: SHA256, x-amz-checksum-sha256: base64(raw digest). Verify all three headers occur in SignedHeaders; exact SDK usage and gateway behavior remain to be tested. No unsigned header substitution, ETag or preliminary HEAD may replace integrity/atomic immutability. Use a single storage domain and non-versioned bucket as the initial test profile, not a final policy. No actual RGW endpoint or credentials were available for runtime tests.

The companion [implementation notes](../implementation/ceph-rgw-content-implementation.md) preserve the source inspection, candidate request construction, failure handling and event integration guidance for implementers. This spike remains the test/evidence register; it does not assert passed runtime tests.

## 1. Foundation cases

| ID | Test | Expected evidence |
|---|---|---|
| RGW-01 | Candidate presigned PUT and delegated GET for a controlled bucket/key; tamper with key, method, required signed headers and expiry | Intended request succeeds; altered or expired requests denied; no end-Principal bucket credentials; ordinary BFF read uses its own service identity instead |
| RGW-02 | Signed single-part upload with exact expected payload digest, including empty and binary payloads; alter bytes but keep claimed digest | Correct bytes accepted; incorrect bytes rejected before object visibility; identify actual enforcement mechanism and trusted evidence |
| RGW-03 | Concurrent signed conditional create-only writes to one key; repeat and attempt different bytes on existing key; remove or alter conditional header | Existing bytes preserved; document precise return codes and retry behavior; enforce non-overwrite on every authorized write path |
| RGW-04 | HeadObject and bounded GET on verified content; exercise MCPServer's scoped read identity with exact algorithm-qualified digest as key | Correct size and original bytes; identify trustworthy checksum representation, range and empty-file behavior; key round-trips without a mapping layer |
| RGW-05 | Create stable user metadata, then read metadata; attempt tampering with governance fields | Required properties round-trip; client cannot assert trusted verification or alter governance fields outside authorized contract |
| RGW-06 | Get/PutObjectTagging under governance credentials; change tags without rewriting the payload | Tags change; original bytes/digest remain unchanged; ordinary upload/download delegation cannot mutate governance tags |
| RGW-07 | Existing-content reuse and failed logical commit | Verified content can be reused without overwrite; failed commit leaves file unchanged; observed tag state is not authoritative |
| RGW-08 | Interrupted upload and expired access | No incomplete payload can be confirmed as file content; document expiry and actual revocation limits |

For the direct ordinary read path, test RGW-04 together with the read-role restrictions of RGW-12 in the foundation. The application must also test that a FileService denial causes no S3 request; the storage policy does not itself enforce the Principal's logical file authorization.

Record exact request/response, selected software versions, checksum types, signed headers and test evidence. A failed RGW-02 or RGW-03 blocks the proposed direct-write protocol until a different integrity/immutability mechanism is agreed. No fallback proxy or staging mechanism is selected here.

## 2. Follow-on cases

| ID | Test | Expected evidence |
|---|---|---|
| RGW-09 | Multipart upload and completion, mismatched digest, abandoned parts and conditional completion | Full-payload identity independently verified; composite checksum not assumed equal to whole-payload SHA-256; existing object preserved |
| RGW-10 | Persistent asynchronous ObjectCreated:Put and multipart completion notifications; duplicates, delay, loss and queue saturation | Document delivery/ordering, event fields, correlation limits and recovery; no automatic file commit from object presence |
| RGW-11 | Tag/list behavior and lifecycle configuration | Establish enumeration cost, tag filter availability and safe candidate discovery; no automatic expiration of referenced or in-flight content |
| RGW-12 | Policy/credential isolation, storage scope and direct transfer permissions | Scoped BFF GetObject works; end Principals have no direct credentials or arbitrary digest lookup; BFF read role cannot list the bucket, mutate tags or delete content. Additional write privileges require separate review. |
| RGW-13 | Actor recovery and reconciliation after lost completion or tag update | Logical file state remains authoritative; operation recovery does not depend on receiving exactly one S3 event |

Follow-on cases may be brought forward if required by the foundation's selected contract. Automated physical deletion remains disabled until safe reclamation is designed.

## 3. References and limitations

- [Ceph RGW S3 API](https://docs.ceph.com/en/latest/radosgw/s3/)
- [Ceph RGW object operations](https://docs.ceph.com/en/latest/radosgw/s3/objectops/)
- [Ceph RGW bucket policies](https://docs.ceph.com/en/latest/radosgw/bucketpolicy/)
- [Ceph RGW bucket notifications](https://docs.ceph.com/en/latest/radosgw/notifications/)

These are documentation starting points, not proof of support in a deployed version. The precise RGW version, supported conditional-write/checksum combinations, notification semantics and object tagging behavior must be recorded during execution. No result, performance threshold or backend approval is asserted here.

[ContentService](../services/ContentService.md) · [ContentActor](../services/ContentActor.md) · [Architecture Overview](../README.md)

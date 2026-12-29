# DWN Conformance Test Vectors

Language-agnostic, deterministic JSON conformance test vectors for the
[Decentralized Web Node Specification](https://dwn-spec.pages.dev).

All cryptographic identities use offline `did:jwk` keys defined in
[`identities.json`](./identities.json) (**test keys only — never use in
production**), so an implementation in any language can verify every signature,
CID, ciphertext, and stateful scenario with zero network access.

## Files

| File | Coverage |
|---|---|
| [`identities.json`](./identities.json) | Deterministic offline `did:jwk` test identities (`Ed25519` + derived `X25519`, `secp256k1`, `P-256`) with full JWKs and DID documents |
| [`cids.json`](./cids.json) | Canonical DAG-CBOR bytes (including UTF-8 byte-length key sorting), Message CIDs (with embedded delegated grant `encodedData` preserved), Entry/Record IDs, and Data CIDs across the 262,144-byte `raw` / UnixFS `dag-pb` boundary (with exact leaf CIDs and root `dag-pb` block bytes) |
| [`uri-and-time.json`](./uri-and-time.json) | Microsecond UTC calendar timestamps (leap years, invalid dates, precision) and canonical WHATWG module/schema URIs |
| [`signatures.json`](./signatures.json) | General JWS signing/verification (`EdDSA`, `ES256K`, `ES256`) plus tampering, `descriptorCid` mismatch, `alg`/`crv` mismatch, unknown `#fragment`, and unresolvable DID errors (`GeneralJwsVerifierGetPublicKeyNotFound`) |
| [`encryption.json`](./encryption.json) | Ed25519→X25519 conversion, hierarchical unclamped HKDF-SHA-256 module/path key derivation, `A256CTR` (including 128-bit counter wrap), `X25519-HKDF-SHA256+A256KW` wrapping (`modulePath`, `roleAudience`, `seal`), `wrappedGrantKey` (`enbox/wrapped-grant-key@1`), and an end-to-end encrypted DWN scenario (`$encryption/audience`, `$encryption/delivery`, role read, grant key) |
| [`public-audience.json`](./public-audience.json) | `$publishable` / `$publicAudience` crypto vectors (`publicAudienceSeal` and `publicAudience` wrapping/decryption) plus stateful scenarios covering publish/withdraw disclosure, encrypted metadata-only mutation rejection (`400`), scoped anonymous `publicAudience: true` serving (`Read`/`Query`/`Count`), and live subscription delivery/delete/withdrawal termination |
| [`records.json`](./records.json) | 8 stateful scenarios: write/read/update/immutability, timestamp & CID-tie conflict resolution, dataless initial (`204`) & complete `0`-byte (`202`) writes, delete/tombstone/prune, `$squash` & backstop (`409`), `$recordLimit` visibility projection, filters/sorting/unsigned visibility (including Draft 2020-12 range and `datePublished` filter rejections), and `ownerSignature` + `attestation` |
| [`modules.json`](./modules.json) | 5 stateful scenarios: configure & published/unpublished query, `$role` assignment/revocation (strict non-fallback), `$tags`/`$immutable`/`$size`, composition (`uses` + `$ref` + cross-module role + cross-module prune), and module upgrades (`ModulesConfigureEncryptionPolicyImmutable`) |
| [`permissions.json`](./permissions.json) | 4 stateful scenarios: direct grants & required `module` tag, delegated grants & `conditions.publication`, validity window `[dateCreated, dateExpires)`, and grant revocation (with required grantee `recipient`) & partial record purge |
| [`messages.json`](./messages.json) | `streamId` derivation plus stateful scenarios for `MessagesQuery` paging (`limit`, `cursor`, `drained`, `fingerprint`), `MessagesRead`, `410 ProgressGap`, module-filter expansion, and role-authorized feeds |

## Stateful Scenario Format

Scenario files (`records.json`, `modules.json`, `permissions.json`, `messages.json`, and `encryption.json`'s `scenario`) contain independent scenarios that each begin from a **fresh, empty DWN**:

- `tenant`: target tenant DID for every step in the scenario.
- `steps[]`: ordered operations executed sequentially:
  - `operation`: `"processMessage"`.
  - `message`: complete JSON DWN message.
  - `dataBase64Url`: unpadded base64url payload bytes (when present; `""` with `dataPresent: true` denotes a complete 0-byte record stream; omit both or set `dataPresent: false` for a dataless write).
  - `messageCid` (optional): expected Message CID of `step.message`.
  - `expect`: assertions on the node's reply (`status.code`, `status.errorCode`, `status.info`, `entryRecordId`, `entryMessageCid`, `entryRecordIds`, `entryMessageCids`, `hasInitialWrite`, `hasRecordsDelete`, `hasEntry`, `dataBase64Url`, `firstEntryEncodedData`, `count`, `roleRecordId`, `modules`, `drained`, `hasCursor`, `hasFingerprint`, `error`).

## Companion Vector Suites

- **DWN Sync Protocol**: [`enboxorg/dwn-sync-spec/test-vectors`](https://github.com/enboxorg/dwn-sync-spec/tree/main/test-vectors)
- **DWN Transport Protocol**: [`enboxorg/dwn-transport-spec/test-vectors`](https://github.com/enboxorg/dwn-transport-spec/tree/main/test-vectors)
- **Enbox Connect Protocol**: [`enboxorg/web5-connect-spec/test-vectors`](https://github.com/enboxorg/web5-connect-spec/tree/main/test-vectors)

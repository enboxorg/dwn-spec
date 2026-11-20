
Decentralized Web Node
==================

**Specification Status:** Draft

**Latest Draft:**
  https://dwn-spec.pages.dev
<!-- -->

**Editors:**
~ [Liran Cohen](https://www.linkedin.com/in/itsliran/) (Enbox)
~ [Andor Kesselman](https://www.linkedin.com/in/andorsk/)
~ [Daniel Buchner](https://www.linkedin.com/in/dbuchner/) (Block)
~ [Tobias Looker](https://www.linkedin.com/in/tplooker) (Mattr)

**Contributors:**
~ [Henry Tsai](https://www.linkedin.com/in/henry-tsai-6b884014/) (Microsoft)
~ [XinAn Xu](https://www.linkedin.com/in/xinan-xu-b868a326/) (Microsoft)
~ [Moe Jangda](https://www.linkedin.com/in/moejangda/) (Block)
~ [Alan Karp](https://github.com/alanhkarp)

**Participate:**
~ [GitHub repo](https://github.com/enboxorg/dwn-spec)
~ [File a bug](https://github.com/enboxorg/dwn-spec/issues)
~ [Commit history](https://github.com/enboxorg/dwn-spec/commits/main)

------------------------------------

## Abstract

A Decentralized Web Node (DWN) is a personal data store and message relay that
an entity uses to store, discover, and exchange data bound to a Decentralized
Identifier (DID). Applications describe their data with [[ref:Modules]]:
declarative definitions of record types, hierarchy, access rules, and
encryption policy that every node enforces the same way.

This specification defines what a single node does with a single message: the
message formats, how messages are signed and authorized, how records and
modules are stored and conflict-resolved, how permissions are granted and
delegated, how records are encrypted, and how the node exposes its state for
reading, querying, and subscribing.

## Status of This Document

Decentralized Web Node is a _DRAFT_ specification under development by
[Enbox](https://enbox.org). It is derived from the original
[DIF Decentralized Web Node specification](https://identity.foundation/decentralized-web-node/spec/)
and describes the behavior implemented by `@enbox/dwn-sdk-js` in
[enboxorg/enbox](https://github.com/enboxorg/enbox). Where this document and
that implementation disagree, the implementation is authoritative and the
difference is a defect in this document.

This specification is deliberately limited to the node itself. The rest of the
system is specified in companion documents:

- [DWN Transport Protocol](https://dwn-transport-spec.pages.dev) — how messages reach a node: endpoint discovery, the JSON-RPC envelope, HTTP and WebSocket bindings, tenant registration, and the local node profile.
- [DWN Sync Protocol](https://dwn-sync-spec.pages.dev) — how several nodes serving one DID converge: replication fingerprints, replicated message admission, role-authorized context bootstrap, and the reconciliation protocol.
- [Enbox Connect Protocol](https://web5-connect-spec.pages.dev) — how an application obtains delegated access from a wallet.

Feedback is welcome as
[GitHub Issues](https://github.com/enboxorg/dwn-spec/issues).

The key words "****MUST****", "****MUST NOT****", "****REQUIRED****",
"****SHOULD****", "****SHOULD NOT****", "****RECOMMENDED****", "****MAY****",
and "****OPTIONAL****" in this document are to be interpreted as described in
[[spec:RFC2119]].

## Terminology

[[def:Decentralized Web Node, Decentralized Web Nodes, DWN, Node, Nodes]]
~ A data store and message processor that holds messages on behalf of one or
more [[ref:Tenants]].

[[def:Decentralized Identifier, Decentralized Identifiers, DID]]
~ A self-controlled identifier that resolves to a DID document listing the
identifier's public keys and service endpoints.

[[def:Tenant, Tenants]]
~ The DID whose data a message is addressed to. Every stored message belongs to
exactly one tenant, and the tenant has full authority over its own data. A node
****MAY**** refuse to serve a DID that is not an active tenant.

[[def:Signer]]
~ The DID that produced a message's `authorization.signature`, taken from the
`kid` of that signature.

[[def:Author]]
~ The DID on whose behalf a message is made. The author is the [[ref:Signer]],
unless the message carries an `authorDelegatedGrant`, in which case the author
is the signer of that grant (the grantor).

[[def:Requester]]
~ The [[ref:Signer]] of a message: the DID whose own authority a request
exercises (distinct from the [[ref:Author]] when the message carries an
`authorDelegatedGrant`).

[[def:Recipient]]
~ The DID named in the `recipient` property of a `RecordsWrite` descriptor.
Recipients can read the records addressed to them, and a role record assigns
its role to its recipient.

[[def:Record, Records]]
~ A unit of application data. A record is created by an [[ref:Initial Write]],
changed by later writes, and ended by a delete. Every record belongs to a
[[ref:Module]] and has a position in a parent-child hierarchy.

[[def:Record ID, Record IDs]]
~ The permanent identifier of a record: the [[ref:Entry ID]] of its
[[ref:Initial Write]].

[[def:Entry ID]]
~ The [[ref:CID]] of a `RecordsWrite` descriptor combined with the message's
[[ref:Author]]. See [Record and Entry IDs](#record-and-entry-ids).

[[def:Initial Write]]
~ The first `RecordsWrite` of a record: the one whose [[ref:Entry ID]] equals
its [[ref:Record ID]]. A node keeps the initial write for as long as it keeps
the record, because it fixes the record's immutable properties.

[[def:Latest State]]
~ The single message that currently represents a record (its newest
`RecordsWrite`, or its `RecordsDelete`) or a module (its newest
`ModulesConfigure`). `RecordsQuery`, `RecordsCount`, and `ModulesQuery` return
only latest-state messages; the [[ref:Message Feed]] also contains retained
historical messages.

[[def:Context ID]]
~ The path of [[ref:Record IDs]] from a root record down to a given record,
joined with `/`. See [Context IDs](#context-ids).

[[def:Module, Modules]]
~ A declarative definition, identified by a URI, of the record types an
application uses, how they nest, who may act on them, and how they are
encrypted. Earlier drafts called modules "protocols".

[[def:Module Path]]
~ The position of a record type inside a module's structure, written as type
names joined with `/` (for example `thread/reply`).

[[def:Role]]
~ A capability that a module assigns to a DID by means of a role record: a
record at a module path declared with `$role: true`, whose recipient holds the
role within the record's parent context.

[[def:Permission Grant, Permission Grants]]
~ A record in the built-in Permissions module in which a grantor allows a
grantee to perform one kind of operation, within a scope, until an expiry
time.

[[def:Delegated Grant]]
~ A [[ref:Permission Grant]] marked `delegated: true`. Its grantee may sign
messages *as* the grantor by embedding the grant in the message.

[[def:Attestation]]
~ An additional signature over a `RecordsWrite` descriptor by a party other
than the author, vouching for the record.

[[def:CID, Content Identifier]]
~ A self-describing content hash. Unless stated otherwise, a CID in this
specification is a version 1 CID with the DAG-CBOR codec and a SHA-256
multihash, written in its base32 string form.

[[def:Message Feed]]
~ The per-tenant, commit-ordered sequence of stored state-changing messages
(`RecordsWrite`, `RecordsDelete`, `ModulesConfigure`) that the Messages
interface reads and subscribes to.

[[def:Stream ID]]
~ The identifier of a tenant's [[ref:Message Feed]] on a node. It is the first
8 bytes of `SHA-256(UTF-8(tenant DID))`, written as 16 lowercase hexadecimal
characters.

[[def:Stream Epoch]]
~ An opaque identifier of one continuous generation of a node's message
store. A node ****MUST**** change it whenever positions issued earlier can no
longer be honored, for example after a destructive reset. Epochs are compared
for equality only and ****SHOULD**** be random UUIDs.

[[def:Progress Token, Progress Tokens]]
~ A position in a [[ref:Message Feed]]:
`{ streamId, epoch, position, messageCid? }`. See
[Progress Tokens](#progress-tokens).

## Topology

<img src="images/topology.svg" style="display: block; margin: 0 auto; padding: 1em 0; width: 100%; max-width: 1000px;" />

## Technical Stack

| Layer | Defined by | Description |
|-------|------------|-------------|
| **Identity** | DID methods | DID resolution ([[spec:DID-CORE]]). The reference implementation resolves `did:dht`, `did:jwk`, `did:key` (`Ed25519` and `secp256k1`), and `did:web` |
| **Signing** | This document | General JWS with `Ed25519`, `secp256k1`, or `P-256` keys |
| **Encryption** | This document | `A256CTR` content encryption, `X25519-HKDF-SHA256+A256KW` key wrapping, hierarchical key derivation, role audiences |
| **Interfaces** | This document | `Records`, `Modules`, and `Messages` |
| **Authorization** | This document | Tenant authority, delegation, permission grants, and module rules |
| **Storage** | This document (behavior only) | Message and data storage with a commit-ordered [[ref:Message Feed]] |
| **Transport** | [DWN Transport Protocol](https://dwn-transport-spec.pages.dev) | DID `#dwn` service endpoint discovery, JSON-RPC over HTTP and WebSocket, registration, and local node profile |
| **Replication** | [DWN Sync Protocol](https://dwn-sync-spec.pages.dev) | Convergence of several nodes serving one DID, and shared-context following |
| **Delegation handshake** | [Enbox Connect Protocol](https://web5-connect-spec.pages.dev) | Wallet-to-application grant and key issuance |

## Protocol Parameters

The following protocol parameters and bounds are fixed for interoperable nodes:

| Parameter | Value | Description |
|-----------|-------|-------------|
| `OBJECT_CID_CODEC` | CIDv1 (`0x01`), `dag-cbor` (`0x71`), `sha2-256` (`0x12`, 32 bytes), base32 | Format of object, descriptor, entry, record, and message CIDs |
| `DATA_RAW_CID_CODEC` | CIDv1 (`0x01`), `raw` (`0x55`), `sha2-256` (`0x12`, 32 bytes), base32 | Data CID format when `0 <= dataSize <= 262,144` bytes |
| `DATA_UNIXFS_CID_CODEC` | CIDv1 (`0x01`), `dag-pb` (`0x70`), `sha2-256` (`0x12`, 32 bytes), base32 | Data CID format when `dataSize > 262,144` bytes (`DATA_CHUNK_SIZE = 262,144`, `MAX_DAG_PB_LINKS = 174`) |
| `INLINE_DATA_MAX_SIZE` | `30,000` bytes | Largest `dataSize` stored inline as `encodedData` |
| `MAX_RECORD_NESTING_DEPTH` | `10` | Maximum depth of `structure` and maximum segments in a [[ref:Context ID]] |
| `MAX_CONTEXT_ID_LENGTH` | `600` characters | Maximum character length of a `contextId` or `modulePath` scope |
| `MAX_RECORD_LIMIT` | `1,000` | Largest allowed `$recordLimit.max` |
| `MAX_RECORD_TAGS` | `10` | Maximum tags on one record, and maximum items in one array-valued tag |
| `MAX_MODULE_USES` | `10` | Maximum entries in a module definition's `uses` map |
| `CONTENT_ENCRYPTION_ALGORITHM` | `A256CTR` | Content encryption cipher (32-byte CEK, 16-byte big-endian modulo-$2^{128}$ counter) |
| `KEY_WRAP_ALGORITHM` | `X25519-HKDF-SHA256+A256KW` | Ephemeral X25519 ECDH + HKDF-SHA-256 + RFC 3394 AES-256 Key Wrap |
| `PERMISSIONS_MODULE_URI` | `https://identity.foundation/dwn/permissions` | Built-in Permissions module URI |
| `ENCRYPTION_MODULE_URI` | `https://identity.foundation/dwn/modules/encryption` | Built-in Encryption module URI |

## Common Functions

The procedures below are defined once and referenced throughout this document.

### Timestamps

Every timestamp in a message is a UTC instant with microsecond precision:
`YYYY-MM-DDTHH:MM:SS.ffffffZ`. Any other form, including a different fractional
precision or a non-`Z` offset, fails schema validation with status `400`.

In addition to matching the pattern above, `descriptor.messageTimestamp`,
`RecordsWrite` `dateCreated` and `datePublished`, and `Permissions` `grant`
`dateExpires` (when written) ****MUST**** name a real calendar date and time
(the leap second `23:59:60` is accepted); invalid calendar dates are rejected
with status `400`. Because the format is fixed-width UTC, timestamps are
compared as strings.

### Module and Schema URIs

To normalize a `module` or `schema` URI string `u`:

1. If `u` matches `^[^:]+:(\/{2})?[^/].*`, let `raw = u`; otherwise let `raw = "http://" + u`.
2. Parse `raw` using the [WHATWG URL](https://url.spec.whatwg.org/) parser. If parsing fails, reject with status `400`.
3. Set the URL's `search` and `hash` to the empty string, serialize `href`, and remove every trailing `/` character.

Every `module` or `schema` URI in a message ****MUST**** already equal its
normalized form; otherwise the message is rejected with status `400` (on
`RecordsRead`, `filter.module` and `filter.schema` are matched literally
without pre-normalization).

### Content Identifiers

All [[ref:CID]] strings use CIDv1 encoded in lowercase unpadded RFC 4648
`base32` (multibase prefix `b`). Three CID constructions are used:

1. **Object CID.** Encodes a JSON object using canonical [DAG-CBOR](https://ipld.io/specs/codecs/dag-cbor/spec/) and hashes the bytes with SHA-256 (`0x12`, 32-byte digest) into a CIDv1 (`0x01`) with codec `dag-cbor` (`0x71`):
   - Map keys ****MUST**** be sorted by UTF-8 byte length ascending, then bytewise UTF-8 (RFC 8949 §4.2.1 deterministic map ordering — not lexicographical character order).
   - JSON numbers with zero fractional part (`1`, `1.0`, `0`, `-0`) within the IEEE-754 safe integer range ****MUST**** be encoded as CBOR integers (major type 0 or 1; `-0` encodes as `0x00`). Fractional numbers encode as 64-bit IEEE-754 `float64` (`0xfb`).
   - `undefined`, `NaN`, and `Infinity` are forbidden; absent optional properties ****MUST**** be omitted rather than set to `null`.
2. **Message CID.** The Object CID of the message with **only its top-level `encodedData` property removed**. If the message embeds `authorDelegatedGrant` or `ownerDelegatedGrant` inside `authorization`, the embedded grant's `encodedData` remains intact when computing the outer message's CID; when computing `delegatedGrantId` of that grant on its own, the grant is top-level so its `encodedData` is removed.
3. **Data CID.** Identifies a record's stored data bytes:
   - When `0 <= dataSize <= 262,144` bytes (including `0` bytes, whose CID is `bafkreihdwdcefgh4dqkjv67uzcmw7ojee6xedzdetojuzjevtenxquvyku`), the Data CID is a CIDv1 with codec `raw` (`0x55`) over `SHA-256(bytes)`.
   - When `dataSize > 262,144` bytes, the Data CID is the root CIDv1 with codec `dag-pb` (`0x70`) and SHA-256 of a balanced [UnixFS](https://github.com/ipfs/specs/blob/main/UNIXFS.md) v1 file tree:
     - Input bytes are split into fixed `262,144`-byte chunks (the final chunk holds the remainder), each hashed as a `raw` (`0x55`) CIDv1 leaf block.
     - Leaves are grouped left-to-right into `dag-pb` parent nodes of at most `174` children, repeating level by level until one root remains, so that **every leaf sits at the same depth** (for example, 175 chunks produce a root with two `dag-pb` children of 174 leaves and 1 leaf).
     - Each `dag-pb` `PBNode` serializes protobuf field `2` (`Links`) **before** field `1` (`Data`). Every `PBLink` contains field `1` (`Hash`: the 36-byte binary CIDv1 without multibase prefix), field `2` (`Name`: empty string `""`, wire bytes `0x12 0x00`, always present), and field `3` (`Tsize`: varint cumulative serialized byte length of the child block plus all blocks beneath it).
     - `PBNode.Data` is a UnixFS message with field `1` (`Type = 2`, `File`, wire bytes `0x08 0x02`), field `3` (`filesize`: varint logical data bytes beneath this node), and field `4` (`blocksizes`: unpacked proto2 repeated `uint64`, tag `0x20` per child link, giving each child's logical data byte count).

### Lexicographical Ordering

Wherever strings (timestamps, CIDs, record IDs, grant IDs, or string tag bounds)
are ordered or compared, comparison uses UTF-16 code-unit order (identical to
ASCII and UTF-8 byte order for all ASCII strings such as timestamps and CIDs).

## Message Model

Every operation on a [[ref:Decentralized Web Node]] is one message, processed
for one [[ref:Tenant]], producing one reply. Messages are never batched.

### Message Structure

```json
{
  "descriptor": {
    "interface": "Records",
    "method": "Query",
    "messageTimestamp": "2026-01-15T10:30:00.000000Z",
    "filter": { "module": "https://example.com/modules/social", "modulePath": "thread" }
  },
  "authorization": { "signature": { "payload": "...", "signatures": [ { "protected": "...", "signature": "..." } ] } }
}
```

- `descriptor` ****MUST**** be present and ****MUST**** contain:
  - `interface` — `Records`, `Modules`, or `Messages`.
  - `method` — a method of that interface (see the table below).
  - `messageTimestamp` — when the message was made, as a [timestamp](#timestamps).
  - the additional properties defined for that method.
- `authorization` carries the message's signatures (see [Message Authorization](#message-authorization)). It is required for every method except those that can serve public data anonymously.
- A `RecordsWrite` additionally carries `recordId`, `contextId`, and optionally `attestation` and `encryption` at the top level.

Each method has a JSON Schema (see [JSON Schemas](#json-schemas)). A message
that does not validate against the schema for its interface and method, or that
carries a property the schema does not define, is rejected with status `400`.

| Interface  | Method      | Purpose |
|------------|-------------|---------|
| `Records`  | `Write`     | Create or update a record |
| `Records`  | `Delete`    | Delete a record, optionally with all its descendants |
| `Records`  | `Read`      | Read one record and its data |
| `Records`  | `Query`     | List records matching a filter |
| `Records`  | `Count`     | Count records matching a filter |
| `Records`  | `Subscribe` | List records and receive later changes |
| `Modules`  | `Configure` | Install or update a module definition |
| `Modules`  | `Query`     | List installed module definitions |
| `Messages` | `Read`      | Read any stored message by its CID |
| `Messages` | `Query`     | Page through the [[ref:Message Feed]] |
| `Messages` | `Subscribe` | Receive the [[ref:Message Feed]] as it grows |

### Inline Data

A node keeps the data of a record whose `dataSize` is **`30,000` bytes or less**
(`INLINE_DATA_MAX_SIZE`) together with the message, and returns it as an
unpadded base64url `encodedData` property (the empty string `""` when
`dataSize` is `0`) wherever it returns that message in a query, feed, or
subscription. Larger data is kept separately and is returned only by a read.

`encodedData` is never part of a message's CID or of anything that is signed. A
client ****MUST NOT**** send top-level `encodedData` inside a `RecordsWrite`;
record data is supplied alongside the message by the transport. The one
exception is a permission grant embedded in another message's `authorization`,
which is always sent with its `encodedData` (see [Delegation](#delegation)).

### Message Authorization

#### The `authorization` Object

```json
{
  "signature": { "payload": "<base64url>", "signatures": [ { "protected": "<base64url>", "signature": "<base64url>" } ] },
  "authorDelegatedGrant": { },
  "ownerSignature": { },
  "ownerDelegatedGrant": { }
}
```

| Property | Allowed on | Meaning |
|----------|------------|---------|
| `signature` | every signed message | The [[ref:Signer]]'s signature over the message. ****REQUIRED**** whenever `authorization` is present |
| `authorDelegatedGrant` | all `Records` methods, `ModulesConfigure`, `MessagesQuery`, `MessagesSubscribe` | The [[ref:Delegated Grant]] under which the signer acts for the [[ref:Author]] (on `MessagesQuery` and `MessagesSubscribe`, used only when acting for a role holder in a [role-authorized feed](#role-authorized-feeds)) |
| `ownerSignature` | `RecordsWrite` | The tenant's signature adopting a record that someone else authored |
| `ownerDelegatedGrant` | `RecordsWrite` | The [[ref:Delegated Grant]] under which `ownerSignature` was made by a delegate of the tenant |

`ownerSignature` ****MUST NOT**** be present without `signature`.

#### Signatures

Each signature is an [[spec:RFC7515]] General JWS with these constraints:

- `signatures` ****MUST**** contain exactly one entry.
- The entry's `protected` header ****MUST**** contain `kid`, the DID URL (`<did>#<fragment>`) of a verification method of the signing DID, and a string `alg`.
- `payload` ****MUST**** be the base64url encoding of a JSON object: the [signature payload](#signature-payloads).
- The signature is computed over the ASCII string `<protected>.<payload>`.

To verify a signature a node resolves the DID that precedes `#` in `kid`,
searches top-level `didDocument.verificationMethod` for the first entry whose
`id` matches `kid` (either equal to `kid` or as a relative `#<fragment>` suffix
of `kid`), validates that entry against `jwk-verification-method.json`
(`id`, `type` equal to `JsonWebKey` or `JsonWebKey2020`, `controller`,
`publicKeyJwk`, and no additional properties), and verifies the signature
bytes against `publicKeyJwk.crv`:

| Key curve | `alg` | Signature encoding & verification |
|-----------|-------|-----------------------------------|
| `Ed25519` | `EdDSA` | 64-byte Ed25519 signature ([[spec:RFC8032]]), verified with ZIP-215 cofactored verification rules |
| `secp256k1` | `ES256K` | 64-byte ECDSA `r \|\| s` over `SHA-256(signingInput)`. Signers emit low-`S`; verifiers ****MUST**** accept both low-`S` and high-`S` (`DER` is rejected) |
| `P-256` | `ES256` | 64-byte ECDSA `r \|\| s` over `SHA-256(signingInput)` (or ASN.1 `DER` when decoded length is not 64 bytes). Signers emit low-`S` `r \|\| s`; verifiers ****MUST**** accept both low-`S` and high-`S` |

If the DID cannot be resolved or has no matching key, the message is rejected
with status `401` and error code `GeneralJwsVerifierGetPublicKeyNotFound`; the
reply's `status.info.publicKeyFailure` is `didResolution` or
`verificationMethodNotFound` (along with `didResolutionError` and `errorCause`
when reported by the resolver).

#### Signature Payloads

The signature payload ties the signature to the message.

| Property | Present | Meaning |
|----------|---------|---------|
| `descriptorCid` | always | The object CID of the message's `descriptor` |
| `permissionGrantId` | when a `Records` or `Modules` message invokes a [[ref:Permission Grant]] | The grant's [[ref:Record ID]] |
| `permissionGrantIds` | when a `Messages` message invokes grants | The grants' [[ref:Record IDs]] |
| `delegatedGrantId` | when the signature is made under a [[ref:Delegated Grant]] | The message CID of the embedded grant |
| `moduleRole` | when the author invokes a [[ref:Role]] | The role, as the composing module spells it (for example `thread/participant` or `core:notebook/editor`) |

The payload of a `RecordsWrite` author signature additionally contains:

| Property | Present | Meaning |
|----------|---------|---------|
| `recordId` | always | The message's `recordId` |
| `contextId` | always | The message's `contextId` |
| `attestationCid` | when the message has an `attestation` | The object CID of `attestation` |
| `encryptionCid` | if and only if the message has `encryption` | The object CID of `encryption` |

An `ownerSignature` payload contains only `descriptorCid` and, when made by a
delegate, `delegatedGrantId`.

A node rejects with status `400` a message whose payload does not match the
message it signs:

- `descriptorCid` ****MUST**** equal the CID of the descriptor.
- A grant invocation ****MUST**** appear identically in the descriptor and in the author's signature payload. `Records` and `Modules` messages use `permissionGrantId`. `Messages` messages use `permissionGrantIds`, a non-empty array of distinct IDs sorted in ascending order, even for a single grant. A message ****MUST NOT**** use both.
- `moduleRole` appears only in the signature payload.
- For a `RecordsWrite`, `recordId` and `contextId` ****MUST**** equal the message's top-level values, `attestationCid` (when present) and `encryptionCid` ****MUST**** equal the CIDs of the properties they name, and `encryptionCid` ****MUST**** be absent when the message has no `encryption`.

A writer ****MUST**** include `attestationCid` whenever it attaches an
attestation.

#### Delegation

A [[ref:Delegated Grant]] lets its grantee sign as its grantor. To use one, the
grantee:

1. embeds the complete grant record, including its `encodedData`, as `authorDelegatedGrant`, and
2. puts the grant's message CID in the signature payload as `delegatedGrantId`.

The [[ref:Author]] of the message is then the grant's signer rather than the
message's [[ref:Signer]]. A node rejects the message with status `400` unless
the embedded grant is marked `delegated: true`, names the message's signer as
its `recipient`, and has the message CID given in `delegatedGrantId`. The
embedded grant and `delegatedGrantId` ****MUST**** be present together or not
at all.

The node verifies the grant's own signature and then evaluates it as a
[[ref:Permission Grant]] from the author to the signer (see
[Evaluating a Grant](#evaluating-a-grant)): it must be active, unrevoked, and
its scope must cover the operation. A delegated grant establishes only *who the
author is*. The author must still be allowed to perform the operation on the
tenant's node, by the same rules as if the author had signed directly.

`ownerDelegatedGrant` works the same way for `ownerSignature`: it must be a
delegated grant to the signer of `ownerSignature`, bound by the
`delegatedGrantId` of the owner signature's payload.

These rules apply to every message that can be signed by a delegate.

#### Owner Signature

A tenant can keep, in its own node, a record that someone else authored and
that the node would not otherwise accept. The tenant adds an `ownerSignature`
to the author's `RecordsWrite`. If the signer of `ownerSignature` (or, with
`ownerDelegatedGrant`, its grantor) is the tenant, the write is authorized. If
it names anyone else the write is rejected with status `401`.

Adding an owner signature changes the message CID but not the record: the
[[ref:Record ID]], [[ref:Entry ID]], and author are unaffected.

#### Attestation

A `RecordsWrite` ****MAY**** carry an `attestation`: a General JWS with exactly
one signature, whose payload is the JSON object
`{ "descriptorCid": "<cid>" }` and nothing else. A node verifies the signature
and that `descriptorCid` matches the descriptor. An attestation grants no
access. The attesting DID can be queried for with the `attester` filter.

### Processing a Message

A node processes a message addressed to a tenant as follows.

1. If the tenant is not an active tenant of the node, reply `401`.
2. If `descriptor.interface` or `descriptor.method` is missing, or the message does not validate against its JSON Schema, reply `400`.
3. Process the message as its method defines. Unless a method states otherwise the order is: validate the message's internal consistency (`400`), verify its signatures (`401`), authorize it (`401`), then act on it.

The checks that apply to authorization, in the order a node considers them, are
the same across `Records` and `Modules` methods (`Messages` methods check the
[[ref:Signer]] directly; see [Authorizing Messages Requests](#authorizing-messages-requests)):

1. **The tenant itself.** A message whose [[ref:Author]] is the tenant is authorized.
2. **A permission grant.** A message that invokes a grant from the tenant is authorized if the grant is valid and its scope covers the operation.
3. **Module rules.** Otherwise the message is authorized only if the governing module's `$actions` allow the author, or a role the author invokes, to perform the operation.

Individual methods add public and participant access (for example, anyone can
read a published record) and state the exact order where it matters.

### Replies

Every reply contains a `status`. Replies to accepted `RecordsWrite` (`202` and
`204`), `RecordsDelete` (`202`), and `ModulesConfigure` (`202`) messages also
contain `position`, the [[ref:Progress Token]] at which the message entered the
[[ref:Message Feed]]. Method-specific properties are defined with each method.

```json
{
  "status": {
    "code": 409,
    "detail": "ModuleAuthorizationSquashBackstop: incoming message timestamp ...",
    "errorCode": "ModuleAuthorizationSquashBackstop",
    "info": { "squashFloorTimestamp": "2026-06-01T00:00:00.000000Z" }
  }
}
```

- `code` — an integer from the table below.
- `detail` — a human-readable description. Whenever `errorCode` is set, `detail` ****MUST**** begin with `"<errorCode>: "` (both `status.errorCode` and the `"<errorCode>: "` prefix are relied on by clients and replication).
- `errorCode` — ****OPTIONAL**** in general, and ****REQUIRED**** for the conditions in [Error Codes](#error-codes).
- `info` — ****OPTIONAL****. A flat object of string, number, or boolean values that accompany an `errorCode`.

| Code | Meaning | Returned for |
|------|---------|--------------|
| `200` | The read, query, count, or subscription succeeded | `Read`, `Query`, `Count`, `Subscribe` |
| `202` | The message was accepted and stored | `Write`, `Delete`, `Configure` |
| `204` | An initial write was accepted without its data (`isLatestBaseState: false`) | `Write` |
| `400` | The message is malformed, inconsistent, or not valid for the current state | any |
| `401` | The message is not authenticated or not authorized, or the tenant is not active | any |
| `404` | No matching record or message exists, or a broad `RecordsRead` found no readable match, or a `RecordsRead` matched a readable deleted record | `Read`, `Delete` |
| `409` | A `Write` or `Delete` lost to newer or equal state, or the identical message CID is already stored (`Write`, `Delete`, `Configure`) | `Write`, `Delete`, `Configure` |
| `410` | The record's data is not held by this node, or a [[ref:Progress Token]] can no longer be resumed | `RecordsRead`, `MessagesQuery`, `Subscribe` |
| `500` | The node failed internally | any |
| `501` | The node does not support subscriptions | `Subscribe` |


## Records Interface

The Records interface stores application data. Every [[ref:Record]] belongs to
a [[ref:Module]], which decides what the record may contain, where it may sit,
and who may act on it.

### Record Model

#### Record and Entry IDs

The [[ref:Entry ID]] of a `RecordsWrite` is the object CID of its descriptor
with one added property, `author`, set to the message's [[ref:Author]]:

```
entryId = CID({ ...descriptor, author })
```

The [[ref:Record ID]] of a record is the Entry ID of its
[[ref:Initial Write]]. A `RecordsWrite` is therefore an initial write exactly
when its Entry ID equals its `recordId`, and every later write of the same
record carries the same `recordId` with a different Entry ID.

#### Context IDs

A [[ref:Context ID]] locates a record in the hierarchy:

- A record with no parent has `contextId` equal to its `recordId`.
- A record with a parent has `contextId` equal to the parent's `contextId`, then `/`, then its own `recordId`.

| Record | `recordId` | `contextId` |
|--------|-----------|-------------|
| Thread | `abc` | `abc` |
| Reply to the thread | `def` | `abc/def` |
| Reaction to the reply | `ghi` | `abc/def/ghi` |

A `contextId` ****MUST**** match `^[a-zA-Z0-9]+(\/[a-zA-Z0-9]+)*$`, be at most
600 characters long, and have at most 10 segments.

Wherever this specification says a context ID or module path is *within* a
given value, it means the two are equal or the candidate begins with the value
followed by `/`. Matching never splits a segment: `abc` contains `abc/def` but
not `abcdef`.

#### Ordering

Messages for the same record are ordered by `messageTimestamp`. Two messages
with the same timestamp are ordered by their message CIDs, compared as strings;
the greater CID is newer. The same ordering applies to `ModulesConfigure`
messages for the same module.

#### What a Node Keeps

For each record a node keeps at most:

- the [[ref:Initial Write]], without its data once it has been superseded;
- the [[ref:Latest State]], which is the newest `RecordsWrite` or a `RecordsDelete`; and
- when the latest state is a `RecordsDelete`, the newest `RecordsWrite` stored for the record, without its data. It preserves the tags and publication state of the record's newest write (including a replicated write whose timestamp is newer than the delete), so the tombstone stays visible to the same filters across arrival orders.

Every other superseded message is discarded when it is replaced, together with
any data no remaining message refers to. Replacing the latest state is atomic:
a reader never sees two latest states for one record.

A message's standing as latest state is reported as `isLatestBaseState`
wherever the [[ref:Message Feed]] is read.

### `RecordsWrite`

`RecordsWrite` creates a record or replaces its current state.

```json
{
  "recordId": "bafyrei...",
  "contextId": "bafyrei.../bafyrei...",
  "descriptor": {
    "interface": "Records",
    "method": "Write",
    "module": "https://example.com/modules/social",
    "modulePath": "thread/reply",
    "parentId": "bafyrei...",
    "recipient": "did:example:bob",
    "schema": "https://example.com/schemas/reply",
    "dataFormat": "application/json",
    "dataCid": "bafkrei...",
    "dataSize": 1024,
    "dateCreated": "2026-01-15T10:30:00.000000Z",
    "messageTimestamp": "2026-01-15T10:30:00.000000Z",
    "tags": { "category": "general", "priority": 1 }
  },
  "authorization": { },
  "attestation": { },
  "encryption": { }
}
```

#### Properties

- `recordId` — ****REQUIRED****. The [[ref:Record ID]].
- `contextId` — ****REQUIRED****. The record's [[ref:Context ID]].
- `descriptor` — ****REQUIRED****. See the table below.
- `authorization` — ****REQUIRED****.
- `attestation` — ****OPTIONAL****. See [Attestation](#attestation).
- `encryption` — present when and only when the record's type sets `encryptionRequired: true` or `modulePath` is `$encryption/delivery`. See [Encryption](#encryption).

| Descriptor property | Required | May change in an update | Description |
|---------------------|----------|-------------------------|-------------|
| `module` | yes | no | Normalized URI of the record's module |
| `modulePath` | yes | no | The record's [[ref:Module Path]], matching `^[a-zA-Z]+(\/[a-zA-Z]+)*$` (or `$encryption/audience` or `$encryption/delivery`) |
| `dataFormat` | yes | yes | Media type of the data. For an encrypted record, the media type of the plaintext |
| `dataCid` | yes | yes | Data CID of the stored bytes (the ciphertext, for an encrypted record) |
| `dataSize` | yes | yes | Non-negative byte length of the stored bytes |
| `dateCreated` | yes | no | When the record was created |
| `messageTimestamp` | yes | yes | When this write was made. On an initial write it ****MUST**** equal `dateCreated` |
| `parentId` | for nested paths | no | [[ref:Record ID]] of the parent record |
| `recipient` | no | no | A DID the record is addressed to |
| `schema` | no | no | Normalized URI naming the data's schema |
| `tags` | no | yes | 1 to 10 named values. Each value is a string, a number, a boolean, or an array of 1 to 10 strings or of 1 to 10 numbers |
| `published` | no | yes | `true` makes the record readable by anyone |
| `datePublished` | with `published: true` | yes | When the record was published. ****MUST**** be absent unless `published` is `true` |
| `permissionGrantId` | no | no | The [[ref:Permission Grant]] the author invokes |
| `squash` | no | no | Only the value `true` is allowed. See [Squash](#squash) |

An update ****MUST**** repeat every property that may not change exactly as it
appears in the initial write, including the absence of an optional property.
An update that differs is rejected with status `400`
(`RecordsWriteImmutablePropertyChanged`).

#### Record Data

The transport delivers a record's data stream next to its `RecordsWrite`. A node
checks the bytes it receives against `dataCid` and `dataSize` and rejects a
mismatch with status `400`. An empty (`0`-byte) record supplied with an empty
data stream (`dataSize: 0`) is a complete write (`202`, stored with
`encodedData: ""`).

A write ****MAY**** arrive with **no data stream**:

- An **initial write without a data stream** is stored in the feed (`isLatestBaseState: false`) and is not yet the record's [[ref:Latest State]]: the record cannot be read or queried yet, though it serves as an ancestor for child records. The node replies `204` with `position`. Submitting the identical message again, this time with a valid data stream, completes the record at a new feed `position` and replies `202` (or `400` if the supplied data fails integrity or payload validation). Completion is only possible while that initial write is the only message stored for the record.
- An **update without a data stream** is accepted only when its `dataCid` and `dataSize` equal those of the record's current write and the node holds that data; the record then keeps its data. Otherwise the update is rejected with status `400`.

#### Validation Against the Module

A node finds the module definition that governs a write (see
[Which Definition Governs](#which-definition-governs)) and rejects the write
with status `400` unless all of the following hold.

- The module is installed, and `modulePath` names a record type declared in its structure. A path that names a `$ref` attachment point is never writable, even by the tenant.
- `schema` equals the type's `schema` when the type declares one, and `dataFormat` is one of the type's `dataFormats` when the type declares them.
- `encryption` is present if the type sets `encryptionRequired: true` and absent otherwise, and it contains the key entries the module requires (see [Required Key Entries](#required-key-entries)).
- The record has the parent its path requires. A top-level path takes no `parentId`. A nested path requires a `parentId` naming an existing record at the parent path, in the module that defines the parent, that has not been pruned; and `contextId` ****MUST**** be that parent's `contextId` followed by `/` and the `recordId`. A root record's `contextId` ****MUST**** equal its `recordId`.
- If the path is a role path, `recipient` is present, and no other current role record at the same path and in the same parent context already names that recipient.
- `dataSize` is within the path's `$size`.
- `tags` satisfy the path's `$tags`.
- The write is an initial write if the path is `$immutable`.
- If `squash` is `true`, the path allows squash and the write is an initial write.

Writes to the built-in modules and to the reserved `$encryption` paths have
further rules, given in [Permissions](#permissions) and
[Encryption](#encryption).

#### Write Authorization

After verifying every signature on the message, a node authorizes a write by
the first rule that applies:

1. If the message has an `ownerSignature` whose owner is not the tenant, reject it.
2. If the record is at a reserved `$encryption` path, apply [Encryption Control](#encryption-control) authorization and nothing else.
3. If the message has an `authorDelegatedGrant` or an `ownerDelegatedGrant`, each must be a valid `Records`/`Write` grant whose scope and conditions cover the record. Reject the message if either is not.
4. If the message has an `ownerSignature` (whose owner is the tenant), accept it.
5. If the author is the tenant, accept it.
6. If the message invokes a `permissionGrantId`, accept it exactly when that is a valid `Records`/`Write` grant from the tenant to the author whose scope and conditions cover the record.
7. Otherwise accept it exactly when the module's `$actions` allow it (see [Evaluating Module Rules](#evaluating-module-rules)).

A message that is not accepted is rejected with status `401`.

#### Write Processing

A node processes a `RecordsWrite` in this order and stops at the first step
that produces a reply.

1. Check the message's internal consistency: the signature payloads, the attestation, the `encryption` envelope, the timestamps, the URI normalization, the delegated-grant bindings, and the rules above for `messageTimestamp` and for a root `contextId`. On failure reply `400`.
2. If a message with the same message CID is already stored for the record, either validate the supplied data (`400` on failure) and complete a sole dataless initial write as described in [Record Data](#record-data) (`202` with new `position`), or reply `409`.
3. If the write is an update and the record's initial write is not stored, reply `400` (`RecordsWriteGetInitialWriteNotFound`).
4. Validate the write against its module structure, type, encryption entries, parent, role uniqueness, size, tags, immutability, and squash eligibility (or, at `$encryption/*` paths, inline size, tags, role, and audience existence). On failure reply `400`.
5. Verify the signatures and authorize the write. On failure reply `401`.
6. If the write is an update, compare it with the initial write. If a property that may not change differs, reply `400` (`RecordsWriteImmutablePropertyChanged`).
7. If the path allows squash and the write's `messageTimestamp` is not strictly later than that of the newest live squash record at the same path and parent, reply `409` (`ModuleAuthorizationSquashBackstop`; see [Squash](#squash)).
8. If the write is not newer than every message stored for the record, reply `409`.
9. If the newest message stored for the record is a `RecordsDelete`, reply `400` (`RecordsWriteNotAllowedAfterDelete`). A deleted record cannot be written again.
10. Run built-in module and `$encryption` pre-checks, validate the data stream against `dataCid`, `dataSize`, and built-in/control payload schemas (`400` on failure), and atomically store the message (`isLatestBaseState: false` for a dataless initial write, `isLatestBaseState: true` otherwise), discarding what it supersedes.
11. If `squash` is `true`, durably purge the sibling records it supersedes. If the write revokes a permission grant, remove the messages the revocation invalidates (see [Revoking a Grant](#revoking-a-grant)).
12. Reply `204` with `position` for an initial write without a data stream, or `202` with `position` otherwise.

Because step 8 compares message CIDs when timestamps are equal, a re-signed
copy of an initial write (for example one to which the tenant added an
`ownerSignature`) can replace the stored copy when its CID is greater and no
newer write exists.

### `RecordsDelete`

`RecordsDelete` ends a record, leaving a tombstone.

```json
{
  "descriptor": {
    "interface": "Records",
    "method": "Delete",
    "messageTimestamp": "2026-01-15T12:00:00.000000Z",
    "recordId": "bafyrei...",
    "prune": false
  },
  "authorization": { }
}
```

- `recordId` — ****REQUIRED****. The record to delete.
- `prune` — ****REQUIRED****. `true` also destroys every descendant of the record.
- `permissionGrantId` — ****OPTIONAL****.
- `authorization` — ****REQUIRED****.

#### Which Message Wins

Deletes are resolved so that every node reaches the same result whatever order
messages arrive in:

1. A delete always wins over a write, whatever their timestamps.
2. Between two deletes, a delete with `prune: true` wins over one with `prune: false`, whatever their timestamps.
3. Between two deletes with the same `prune` value, the newer wins.

A delete that loses to the tombstone already stored is answered with `409`.

#### Delete Processing

1. Check the message's internal consistency. On failure reply `400`.
2. Verify the signature. On failure reply `401`.
3. If no message is stored for `recordId`, reply `404`.
4. If the delete loses to an existing tombstone, reply `409`.
5. If the record is at a reserved `$encryption` path, reply `400`. Encryption control records cannot be deleted.
6. Authorize the delete by the first rule that applies. On failure reply `401`.
   1. If the message has an `authorDelegatedGrant`, it must be a valid `Records`/`Delete` grant whose scope covers the record. Otherwise reject.
   2. If the author is the tenant, accept.
   3. If the message invokes a `permissionGrantId`, accept exactly when that is a valid `Records`/`Delete` grant from the tenant to the author whose scope covers the record.
   4. Otherwise accept exactly when the module's `$actions` allow it (see [Evaluating Module Rules](#evaluating-module-rules)).
7. Store the delete as the record's latest state, keeping the retained writes described in [What a Node Keeps](#what-a-node-keeps) and discarding the record's data. Reply `202` with `position`.
8. If `prune` is `true`, permanently remove every descendant of the record: all messages and data of every record whose `parentId` chain leads to it, in any module. No tombstones are left for the descendants.

Deleting and pruning are durable operations: a node that stops part-way
through ****MUST**** finish them when it restarts.

A record that has been deleted without `prune` still serves as a parent, so
children written before the delete remain valid and can still be replicated. A
pruned record does not: writes that name it as their parent are rejected. In
either case a deleted role record no longer confers its role.

### `RecordsRead`

`RecordsRead` returns one record together with its data.

```json
{
  "descriptor": {
    "interface": "Records",
    "method": "Read",
    "messageTimestamp": "2026-01-15T10:30:00.000000Z",
    "filter": { "recordId": "bafyrei..." }
  }
}
```

- `filter` — ****REQUIRED****. A [`RecordsFilter`](#recordsfilter).
- `dateSort` — ****OPTIONAL****. Which matching record to return when several match (see [Sorting](#sorting)). The default is `updatedDescending`: the most recently written.
- `permissionGrantId` — ****OPTIONAL****.
- `includeReplicationSupport` — ****OPTIONAL****. Defined by the [DWN Sync Protocol](https://dwn-sync-spec.pages.dev).
- `authorization` — ****OPTIONAL****. A published record can be read without it.

A read that combines `filter.published: false` with a `published…` sort is
rejected with status `400`.

#### Selecting the Record

A read whose filter names a `recordId` is a **point read**. It considers that
record only, and fails with `401` if the requester may not read it.

Any other read is a **broad read**. The node walks the matching records in sort
order and returns the first one the requester may read, skipping records the
requester is not authorized for or that are hidden by a
[record limit](#record-limits). A broad read that finds nothing readable
replies `404`; it never reveals that unreadable records matched.

Both kinds of read consider deleted records as well as live ones.

#### Read Reply

**A live record** — status `200`:

```json
{
  "status": { "code": 200, "detail": "OK" },
  "entry": {
    "recordsWrite": { },
    "initialWrite": { },
    "data": "<the record's data>"
  }
}
```

- `entry.recordsWrite` is the record's current write, without `encodedData`.
- `entry.initialWrite` is present when the current write is an update.
- `entry.data` is the record's data. How it is carried is defined by the transport.

**A deleted record** — status `404`, returned only to a requester who was
allowed to read the record:

```json
{
  "status": { "code": 404, "detail": "Not Found" },
  "entry": { "recordsDelete": { }, "initialWrite": { } }
}
```

**No matching record** — status `404` with no `entry`. A point read of a record
hidden by a [record limit](#record-limits) gets the same reply.

**Data not held** — status `410`, when the node holds the record's message but
not its data. The reply contains `entry.recordsWrite` so the requester can
fetch the data from another node serving the same DID.

When the requester invoked a role, the reply also contains `roleRecordId`, the
[[ref:Record ID]] of the role record that authorized the read.

#### Read Authorization

A node authorizes a read of a record by the first rule that applies:

1. If the record is at a reserved `$encryption` path, apply [Encryption Control](#encryption-control-read-access) rules and nothing else.
2. If the message has an `authorDelegatedGrant`, it must be a valid `Records`/`Read` grant whose scope covers the record. Otherwise reject.
3. If `includeReplicationSupport` is `true`, evaluate rule 4 before this rule so the invoked role and `roleRecordId` are resolved even when the author is the tenant or the record is published. Otherwise, if the author is the tenant, or the record is published, accept.
4. If the author invokes a role, accept exactly when the module's `$actions` allow that role to `read` the record.
5. If the author is the record's author or its recipient, accept.
6. If the message invokes a `permissionGrantId`, accept exactly when that is a valid `Records`/`Read` grant from the tenant to the author whose scope covers the record.
7. Otherwise accept exactly when the module's `$actions` allow the author to `read` the record.

A deleted record is authorized using the write that preceded its deletion, so
a record that was published when it was deleted stays visible as deleted.

### `RecordsQuery`

`RecordsQuery` lists the live records that match a filter.

```json
{
  "descriptor": {
    "interface": "Records",
    "method": "Query",
    "messageTimestamp": "2026-01-15T10:30:00.000000Z",
    "filter": { "module": "https://example.com/modules/social", "modulePath": "thread" },
    "dateSort": "createdDescending",
    "pagination": { "limit": 25 }
  },
  "authorization": { }
}
```

- `filter` — ****REQUIRED****. A [`RecordsFilter`](#recordsfilter).
- `dateSort` — ****OPTIONAL****. See [Sorting](#sorting). The default is `createdAscending`.
- `pagination` — ****OPTIONAL****. See [Pagination](#pagination).
- `permissionGrantId` — ****OPTIONAL****.
- `authorization` — ****OPTIONAL****. Without it, only published records are returned.

#### RecordsFilter

A filter is an object with at least one of the following properties. A record
matches when it satisfies all of them.

| Property | Value | Matches records |
|----------|-------|-----------------|
| `recordId` | string | with that [[ref:Record ID]] |
| `module` | string | in that module (normalized URI) |
| `modulePath` | string | at exactly that [[ref:Module Path]] |
| `contextId` | string | whose [[ref:Context ID]] is within that value |
| `parentId` | string, or non-empty array of distinct strings | whose parent is (one of) the given record(s) |
| `author` | DID, or array of DIDs | authored by (one of) the given DID(s) |
| `recipient` | DID, or array of DIDs | addressed to (one of) the given DID(s) |
| `attester` | DID | attested by that DID |
| `schema` | string | with that schema (normalized URI) |
| `dataFormat` | string | with that data format |
| `dataCid` | string | with that data CID |
| `dataSize` | number range | whose data size is in the range |
| `published` | boolean | that are, or are not, published |
| `tags` | object | whose tags match every listed tag filter |
| `dateCreated` | date range | created in the range |
| `datePublished` | date range | published in the range |
| `dateUpdated` | date range | whose current write was made in the range |

- A **date range** is `{ "from": <timestamp>, "to": <timestamp> }` with at least one bound. `from` is inclusive (`>=`) and `to` is exclusive (`<`).
- A **number range** or **string range** is an object with at least one of `gt`, `gte`, `lt`, `lte`. `gt` and `gte` cannot be combined, nor can `lt` and `lte`.
- A **tag filter** is an exact value (string, number, or boolean), a prefix `{ "startsWith": "<string>" }`, or a number or string range. A filter on an array-valued tag matches when any item matches.
- An empty array for `author` or `recipient` is ignored.

The following combinations are rejected with status `400` on `RecordsQuery`,
`RecordsCount`, and `RecordsSubscribe` (items 1 and 2 also apply to
`RecordsRead`):

1. `datePublished` together with `published: false` (enforced by schema). A `datePublished` filter implies `published: true`.
2. `published: false` combined with a `published…` sort (on methods that take `dateSort`).
3. A `contextId` with more than 10 segments.
4. A `modulePath` with more than one segment, unless the filter also has a `parentId` or a `contextId`. A query for nested records must say which parent or context it is about. (This does not apply to the reserved `$encryption` paths or to the `RecordsSubscribe` snapshot exception below.)
5. Invoking a `moduleRole` without a `modulePath` in `filter` (by contrast, a point `RecordsRead` with `{ "recordId": "…" }` ****MAY**** invoke a `moduleRole` without `modulePath`).
6. A `module` or `schema` that is not normalized.

#### Sorting

| `dateSort` | Order |
|------------|-------|
| `createdAscending`, `createdDescending` | by `dateCreated` |
| `publishedAscending`, `publishedDescending` | by `datePublished`; only published records are returned |
| `updatedAscending`, `updatedDescending` | by `messageTimestamp` of the current write |

Records with equal sort timestamps are tie-broken by `messageCid` **in the same
direction** (`ascending` or `descending`) as `dateSort`.

#### Pagination

- `pagination.limit` — the largest number of entries to return, at least 1. Without it, every match is returned.
- `pagination.cursor` — the `cursor` from the previous page's reply.

A pagination cursor is an object `{ "messageCid": "<cid>", "value": "<timestamp>" }`
naming the last entry of a page and its sort value. The next page starts
strictly after `(value, messageCid)` in the sort's direction. A client
****MUST**** treat it as opaque and return it unchanged.

#### Query Reply

```json
{
  "status": { "code": 200, "detail": "OK" },
  "entries": [ { "recordId": "...", "descriptor": { }, "encodedData": "...", "initialWrite": { } } ],
  "cursor": { "messageCid": "bafyrei...", "value": "2026-01-15T10:30:00.000000Z" }
}
```

- `entries` — the matching records' current `RecordsWrite` messages, in sort order. An entry includes `encodedData` when the record's data is small enough to be [kept inline](#inline-data), and `initialWrite` (without data) when the current write is an update. `entries` is an empty array when nothing matches.
- `cursor` — present when more entries follow.

Deleted records and initial writes that are still waiting for their data are
never returned.

#### What a Requester Sees

- **No `authorization`.** Only published records. A query that asks for unpublished records only (`published: false`) is rejected with status `401`.
- **The tenant** (as author, directly or through a delegate). Every matching record.
- **Anyone else.** The published matches, plus the unpublished matches that
  - the author authored,
  - are addressed to the author,
  - the author's invoked `permissionGrantId` covers, or
  - the author's invoked role may `read`.

A signed query is rejected with status `401` if its signature, its
`authorDelegatedGrant`, its invoked grant, or its invoked role is not valid for
the query:

- An `authorDelegatedGrant` or invoked `permissionGrantId` must be a valid `Records`/`Read` grant whose scope contains the filter: the filter's `module` must equal the scope's `module`, and if the scope has a `modulePath` or `contextId`, the filter's must be within it.
- An invoked role requires `module` and `modulePath` in the filter. The module's `$actions` at that path must allow the role to `read`, and the author must hold the role in the context the filter's `contextId` selects.

Module rules that grant `read` to `author`, `recipient`, or `anyone` do not
widen what a query returns; they apply to `RecordsRead` only.

Queries never return records hidden by a [record limit](#record-limits), and
apply the [Encryption Control](#encryption-control-read-access) visibility rules
to records at reserved `$encryption` paths.

### `RecordsCount`

`RecordsCount` returns how many records a `RecordsQuery` with the same filter
would return to the same requester. Its descriptor has `filter` and optional
`permissionGrantId`; it takes no sort or pagination. All filter and
authorization rules of `RecordsQuery` apply.

```json
{ "status": { "code": 200, "detail": "OK" }, "count": 42 }
```

### `RecordsSubscribe`

`RecordsSubscribe` delivers changes to the records that match a filter. It
takes the same descriptor as `RecordsQuery`, plus an optional `cursor`, and the
same filter and authorization rules apply. It has two modes.

- **Snapshot mode** (no `cursor`). The node starts delivering changes and replies with the current matching records, exactly as `RecordsQuery` would, including `dateSort` and `pagination`. No change made after the reply is missed.
- **Cursor mode** (`cursor` is a [[ref:Progress Token]]). The node replays the matching changes stored after that position, signals the end of the replay, and then delivers new changes. `dateSort` and `pagination` are ignored and the reply has no `entries`.

A subscription that sets `pagination.limit`, has no `cursor`, and does not
invoke a nested role ****MAY**** use a nested `modulePath` without a `parentId`
or `contextId`.

Each change is the `RecordsWrite` or `RecordsDelete` that changed a matching
record. The delivery format, cursor mode, and failure handling are shared with
`MessagesSubscribe` and are defined in [Subscriptions](#subscriptions).

Before delivering a change, a node:

1. re-validates the authority the subscription was opened with, as described in [Subscriptions](#subscriptions); and
2. drops a `RecordsWrite` the requester could not obtain from a query at that moment: one hidden by a [record limit](#record-limits) or by the [Encryption Control](#encryption-control-read-access) rules.

### Squash

A squash replaces many records with one. It suits paths that accumulate
records, such as a log of edits that is periodically compacted into a
snapshot.

A squash is a `RecordsWrite` with `squash: true`.

- The path ****MUST**** declare `$squash: true`. Otherwise the write is rejected with status `400` (`ModuleAuthorizationSquashNotEnabled`).
- The write ****MUST**** be an initial write. Otherwise it is rejected with status `400` (`ModuleAuthorizationSquashNotInitialWrite`).
- When module rules decide the authorization, the rule ****MUST**** grant the `squash` action. Being allowed to `create` does not allow a squash.

When a squash is stored, the node permanently removes every other record (both
live records and tombstones) at the same module path and under the same parent
whose newest message has a `messageTimestamp` strictly earlier than (`<`) the
squash's. All messages and data of those records are removed and no tombstones
are left. A node that stops part-way through ****MUST**** finish the removal
when it restarts.

Because `squash` is immutable and valid only on an initial write, a squash
record cannot be updated in place (`400`); it is superseded by writing a newer
squash record or removed with `RecordsDelete`.

While a live squash record exists, it acts as a temporal floor. A node rejects
with status `409` and error code `ModuleAuthorizationSquashBackstop` any write
at that path and under that parent whose `messageTimestamp` is less than or
equal to (`<=`) that of the newest live squash record there. The reply's
`status.info.squashFloorTimestamp` gives the floor. Deleting the squash record
removes its floor.

Nodes that receive the squash through replication perform the same removal, so
the removed records need no individual deletes.


## Modules Interface

The Modules interface installs and lists [[ref:Module]] definitions. A record
can only be written under a module that the tenant has installed, with two
exceptions that every node provides without installation and that cannot be
reconfigured:

- the **Permissions module**, `https://identity.foundation/dwn/permissions` (see [Permissions](#permissions)), and
- the **Encryption module**, `https://identity.foundation/dwn/modules/encryption` (see [Grant Keys](#grant-keys)).

### `ModulesConfigure`

`ModulesConfigure` installs a module definition, or a new version of one.

```json
{
  "descriptor": {
    "interface": "Modules",
    "method": "Configure",
    "messageTimestamp": "2026-01-15T10:30:00.000000Z",
    "definition": { }
  },
  "authorization": { }
}
```

- `definition` — ****REQUIRED****. A [module definition](#module-definitions).
- `permissionGrantId` — ****OPTIONAL****.
- `authorization` — ****REQUIRED****.

A node keeps every `ModulesConfigure` it accepts for a module, not only the
newest, because a record is always judged by the definition that was in force
when the record was written (see
[Which Definition Governs](#which-definition-governs)). The newest is the
module's [[ref:Latest State]].

#### Configure Processing

1. Validate the definition against the rules in [Module Definitions](#module-definitions). On failure reply `400`.
2. Verify the signature and authorize the message. The author ****MUST**** be the tenant, or invoke a valid `Modules`/`Configure` grant from the tenant whose scope covers the module. A signer acting under an `authorDelegatedGrant` needs a valid `Modules`/`Configure` delegated grant covering the module. On failure reply `401`.
3. Resolve the definition's dependencies as they stood at the message's `messageTimestamp`: every module named in `uses` must be installed, and every reference into it must resolve (see [Composition](#composition)). On failure reply `400`.
4. If the identical message is already stored, reply `409`.
5. Check that the definition does not change the encryption policy of a path that already holds records (see [Changing an Installed Module](#changing-an-installed-module)). On failure reply `400`.
6. If the message is newer than every stored configuration of the module, check it against the definitions currently installed and against the modules that depend on it (see [Changing an Installed Module](#changing-an-installed-module)). On failure reply `400`.
7. Store the message and reply `202` with `position`. If it is the newest it becomes the module's latest state; otherwise it is kept as history.
8. Re-examine the module's stored records against the definitions now in force (see [Changing an Installed Module](#changing-an-installed-module)).

### Module Definitions

```json
{
  "module": "https://example.com/modules/social",
  "published": true,
  "uses": { "core": "https://example.com/modules/core" },
  "$keyAgreement": { "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "hSDwCYkwp1R0i33ctD73Wg2_Og0mOBr066SpjqqbTmo" } },
  "types": {
    "thread": { "schema": "https://example.com/schemas/thread", "dataFormats": ["application/json"] },
    "reply":  { "dataFormats": ["application/json"], "encryptionRequired": true },
    "participant": { "dataFormats": ["application/json"] }
  },
  "structure": {
    "thread": {
      "$actions": [ { "who": "anyone", "can": ["create"] } ],
      "participant": {
        "$role": true,
        "$keyAgreement": { "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "3p7bfXt9wbTTW2HC7OQ1Nz-DQ8hbeGdNrfx-FG-IK08" } },
        "$actions": [ { "who": "author", "of": "thread", "can": ["create", "delete"] } ]
      },
      "reply": {
        "$size": { "max": 5000 },
        "$keyAgreement": { "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "m3HsJL1iLplza9_c3fM4c3B8Q4u8m1p4yQ6wR9vL2nM" } },
        "$actions": [ { "role": "thread/participant", "can": ["create", "read", "update", "delete"] } ]
      }
    }
  }
}
```

| Property | Required | Description |
|----------|----------|-------------|
| `module` | yes | The module's normalized URI |
| `published` | yes | Whether the definition can be listed without authorization |
| `types` | yes | The record types, by name. Names ****MUST NOT**** begin with `$`, and names used in `RecordsWrite` paths ****MUST**** consist of ASCII letters (`[a-zA-Z]+`) |
| `structure` | yes | Where each type may appear, as nested [rule sets](#rule-sets) |
| `uses` | no | Up to 10 other modules this one builds on, by alias (see [Composition](#composition)) |
| `$keyAgreement` | when any type is encrypted | The module's encryption public key (see [Encryption](#encryption)) |

The name `$encryption` is reserved. A definition that uses it as a type name or
anywhere in `structure` is rejected (`ModulesConfigureReservedEncryptionControlPath`).

#### Types

Each entry of `types` describes one record type:

- `schema` — ****OPTIONAL****. Normalized URI. Records of this type ****MUST**** declare this `schema`.
- `dataFormats` — ****OPTIONAL****. A non-empty array. Records of this type ****MUST**** declare one of these as their `dataFormat`.
- `encryptionRequired` — ****OPTIONAL****. When `true`, every record of this type ****MUST**** be encrypted. When absent or `false`, no record of this type may be.

A type with neither `schema` nor `dataFormats` accepts any.

#### Rule Sets

`structure` is a tree. Each key that does not begin with `$` names a type and
holds that type's rule set at that position; the key's position gives the
[[ref:Module Path]]. A record written at path `thread/reply` is a `reply` whose
parent is a `thread`. The tree may be at most 10 levels deep, and every key
****MUST**** name an entry of `types` (except [attachment points](#composition),
whose keys ****MUST**** also consist of ASCII letters `[a-zA-Z]+` so child
paths remain writable).

A rule set may contain these directives:

| Directive | Value | Effect |
|-----------|-------|--------|
| `$actions` | non-empty array of rules | Who may do what to records at this path. See [Action Rules](#action-rules) |
| `$role` | boolean (`true`) | When `true`, records at this path are role records. See [Roles](#roles) |
| `$size` | `{ "min"?: n, "max"?: n }` | Non-negative bounds on `dataSize`, in bytes (`min` defaults to `0`). When both are present, `max` ****MUST NOT**** be less than `min` |
| `$tags` | non-empty object | Constraints on the record's `tags`. See [Tag Rules](#tag-rules) |
| `$immutable` | boolean (`true`) | When `true`, records at this path cannot be updated. They can still be deleted |
| `$recordLimit` | `{ "max": n }` | Only the first `n` (`1`..`1000`) live records under each parent are visible. See [Record Limits](#record-limits) |
| `$squash` | `true` | Records at this path can be squashed. See [Squash](#squash) |
| `$keyAgreement` | `{ "publicKeyJwk": … }` | The encryption public key for this path. ****REQUIRED**** on every path whose type is encrypted, and on every role path granted `read` on an encrypted path |
| `$delivery` | `"direct"` or `"subscribe"` | A routing hint for servers. It has no effect on how a node processes messages; see the [DWN Transport Protocol](https://dwn-transport-spec.pages.dev) |
| `$ref` | `"alias:path"` | Makes this key an attachment point into another module. See [Composition](#composition) |

A path with no `$actions` can be written only by the tenant and by holders of
permission grants.

#### Action Rules

Each entry of `$actions` grants a list of actions to a subject. The subject is
either an actor or a role:

```json
{ "who": "anyone", "can": ["read"] }
{ "who": "author", "of": "thread", "can": ["create", "update"] }
{ "who": "recipient", "of": "thread", "can": ["read"] }
{ "who": "recipient", "can": ["co-update"] }
{ "role": "thread/participant", "can": ["create", "read"] }
```

- `who: "anyone"` — everyone, including unsigned requests.
- `who: "author", of: P` — the author of the record at path `P`.
- `who: "recipient", of: P` — the recipient of the record at path `P`.
- `who: "recipient"` with no `of` — the recipient of the record being acted on.
- `role: R` — a holder of the [[ref:Role]] at path `R` who invokes it.

`P` is this rule set's own path or the path of one of its ancestors, so that
"the record at path `P`" is the record itself or one of its ancestors.

| Action | Allows |
|--------|--------|
| `create` | Writing a new record |
| `read` | Reading the record. See [Evaluating Module Rules](#evaluating-module-rules) for how this applies to queries |
| `update` | Updating a record one authored oneself |
| `co-update` | Updating a record, whoever authored it |
| `delete` | Deleting a record one authored oneself |
| `co-delete` | Deleting a record, whoever authored it |
| `prune` | Deleting, with its descendants, a record one authored oneself |
| `co-prune` | Deleting, with its descendants, a record, whoever authored it |
| `squash` | Writing a [squash](#squash) record |

A definition is rejected if its rules break any of these constraints:

1. A rule for `anyone` ****MUST NOT**** have `of`. A rule for `author` ****MUST**** have `of`.
2. A rule for `recipient` without `of` ****MAY**** grant only `co-update`, `co-delete`, and `co-prune`.
3. `of` ****MUST**** name the rule set's own path or an ancestor's.
4. `role` ****MUST**** name a role path whose parent is the rule set's own path or an ancestor's, or a top-level role path. A role path nested beneath another role path cannot be referenced.
5. A rule that grants `update`, `delete`, or `prune` ****MUST**** also grant `create`.
6. One rule set ****MUST NOT**** contain two rules for the same role, or two rules for the same combination of `who` and `of`.
7. A path whose type is encrypted ****MUST NOT**** grant `read` to `anyone`, and every role it grants `read` to ****MUST**** have a `$keyAgreement` on its role path.
8. A role path ****MUST NOT**** grant `create` or `squash` to `anyone`.

#### Roles

A path declared with `$role: true` holds role records. A role record assigns
the role to its `recipient`:

- A role record ****MUST**** have a `recipient`.
- A top-level role path assigns a role that holds everywhere in the module. A nested role path assigns a role that holds within the role record's parent: a `thread/participant` record makes its recipient a participant of that one thread.
- A recipient holds a given role at most once in a given parent. A second role record for the same recipient, path, and parent is rejected with status `400` (`ModuleAuthorizationDuplicateRoleRecipient`).
- Deleting the role record ends the role.
- A role path ****MUST NOT**** declare `$recordLimit`.

To act under a role, an author names it in the signature payload's
`moduleRole`. A role is never applied implicitly.

#### Tag Rules

`$tags` is a non-empty object that constrains the `tags` of records at a path:

- `$requiredTags` — an array of tag names that ****MUST**** be present.
- `$allowUndefinedTags` — when `true`, tags not described here are allowed. The default is `false`.
- any other key — the name of a tag, with a schema for its value.

A tag schema uses a small subset of JSON Schema: `type` (`string`, `number`,
`integer`, `boolean`, or `array`), `enum`, `minimum`, `maximum`,
`exclusiveMinimum`, `exclusiveMaximum`, `minLength`, `maxLength` (measured in
UTF-16 code units), and, for arrays, `items`, `contains`, `minItems`,
`maxItems`, `uniqueItems`, `minContains`, and `maxContains`. `items` and
`contains` describe strings, numbers, or integers. Regular-expression `pattern`
is not supported and is not evaluated.

#### Record Limits

`$recordLimit: { "max": n }` limits how many live records at a path are visible
under each parent. `n` ****MUST**** be an integer from 1 to 1000.

The limit does not reject or remove anything when a record is written. It
applies when records are read:

1. Take the live (`isLatestBaseState: true`) `RecordsWrite` messages at the path and group them by parent (deleted tombstones do not occupy slots). Records at a top-level path form one group.
2. Order each group by `dateCreated`, oldest first, breaking ties by `recordId` in ascending order.
3. Only the first `n` records of each group are visible.

`RecordsRead` (for live records), `RecordsQuery`, `RecordsCount`, and
`RecordsSubscribe` snapshots filter out non-occupant writes before applying any
query filter, sort, or pagination; during live `RecordsSubscribe` delivery,
non-occupant `RecordsWrite` events are dropped (`RecordsDelete` events are
still delivered, and deleting an occupant makes the `(n+1)`-th record visible to
subsequent reads/queries without emitting a synthetic `RecordsWrite` event).
Updating a record does not change its place.

The limit that applies is taken from the definition in force at the
`messageTimestamp` of the read, query, count, or subscribe message.

#### Composition

A module can extend records defined by another module.

`uses` names up to 10 other modules under local aliases:

```json
"uses": { "core": "https://example.com/modules/notes/core/v1" }
```

- An alias ****MUST**** match `^[a-zA-Z][a-zA-Z0-9_-]*$`.
- A module ****MUST NOT**** name itself, name the same module under two aliases, or take part in a cycle of `uses`.
- Every module named in `uses` ****MUST**** already be installed.

Anywhere a rule names a path (`of`, `role`), it can name a path in a used
module as `alias:path` (for example `core:notebook/editor`), or in `of` name a
local `$ref` attachment key directly.

A top-level key of `structure` can be an **attachment point**: a key whose rule
set has `$ref` naming a record path in a used module, with local types nested
beneath it.

```json
"structure": {
  "note": {
    "$ref": "core:notebook/note",
    "comment": { "$actions": [ { "role": "core:notebook/editor", "can": ["create", "read"] } ] }
  }
}
```

Here a `comment` is a record of *this* module, at module path `note/comment`,
whose parent is a `notebook/note` record of the `core` module.

- An attachment point is not a record. Nothing can be written at its path, and it adds no segment to a [[ref:Context ID]]: the comment's `contextId` is its parent note's `contextId` followed by its own `recordId`.
- A `$ref` ****MUST**** appear only at the top level of `structure`, ****MUST**** have at least one child type, and ****MUST NOT**** be combined with any other directive except `$actions`, which has no effect there.
- The key of an attachment point need not be a declared type. If it is, some real path in the module ****MUST**** also use that type.
- Two attachment points in one module ****MUST NOT**** resolve to the same record path.
- The target may itself be reached through an attachment point of the used module. Neither the target nor any of its ancestors may allow squash.
- Counting the ancestors contributed by other modules, no record may be nested more than 10 levels deep.

Composition confers no access. Using a module does not let its participants
act on the composing module's records, or the reverse, and no rules are
inherited: the composing module states its own `$actions`, referring to the
used module's roles and records where it wants to honor them.

A record's `module` is always the module that declares its type, and its
`modulePath` is the path as that module declares it. A `prune` removes
descendants in every module.

#### Which Definition Governs

A message is judged by the module definition that was in force at the
message's own `messageTimestamp`:

- the stored `ModulesConfigure` for that module with the greatest `messageTimestamp` that is not later than the message's; or
- if every stored configuration is later than the message, the earliest one.

The modules it uses are resolved the same way at the same timestamp. For a
`RecordsWrite` the message is the write; for a read, query, count, subscribe,
or delete it is that request, not the record it concerns.

If no configuration of the module is stored, a write under it is rejected with
status `400` (`ModuleAuthorizationModuleNotFound`).

#### Evaluating Module Rules

When neither tenant authority nor a permission grant authorizes a message, the
node consults the `$actions` of the record's path:

1. If the path has no `$actions`, deny.
2. Determine which actions would allow the operation:

   | Operation | Allowed by |
   |-----------|------------|
   | Initial write | `create` |
   | Initial write with `squash: true` | `squash` |
   | Update, by the record's author | `update` or `co-update` |
   | Update, by anyone else | `co-update` |
   | Delete without `prune`, by the record's author | `delete` or `co-delete` |
   | Delete without `prune`, by anyone else | `co-delete` |
   | Delete with `prune`, by the record's author | `prune` or `co-prune` |
   | Delete with `prune`, by anyone else | `co-prune` |
   | Read, query, count, subscribe | `read` |

   The record's author is the author of its [[ref:Initial Write]].

3. Allow the operation if any rule grants one of those actions to a subject that matches the message:
   - If the message invokes a role, the author ****MUST**** hold that role (a current role record — or, for replicated ancestry closures, a non-tombstoned ancestry-only initial role write — at the role's path names the author as `recipient` within the role's context); otherwise reject immediately without falling back to other rules. When the role is held, allow if a `role` rule naming that role grants the action. The context of a nested role is the leading part of the record's `contextId` that identifies the role's parent; for a query it is taken from the filter's `contextId`. A top-level role has no context.
   - Otherwise, a rule for `anyone` always matches; a `recipient` rule without `of` matches if the author is the record's recipient; and an `author` or `recipient` rule with `of` matches if the author is the author, or the recipient, of the record at that path among the record's ancestors and itself.
4. Otherwise deny.

A message denied here is rejected with status `401`.

For `RecordsQuery`, `RecordsCount`, and `RecordsSubscribe` only a `role` rule
is consulted, and only when the author invokes that role. For those methods the
other subjects are served by the fixed visibility rules in
[What a Requester Sees](#what-a-requester-sees).

#### Changing an Installed Module

Installing a newer definition under an existing URI changes the rules for
messages made from then on. Three safeguards keep stored data coherent.

**Encryption policy cannot change under existing records.** If the new
definition changes `encryptionRequired` for any type, then for every path it
still declares, the stored records at that path ****MUST**** already agree with
the new policy. Otherwise the message is rejected with status `400`
(`ModulesConfigureEncryptionPolicyImmutable`). To change whether a type is
encrypted, publish the module under a new URI.

**The shape other things depend on cannot change.** When a new definition
becomes the newest for its URI:

- An alias in `uses` ****MAY**** be removed if unused, but ****MUST NOT**** be renamed or pointed at a different module (`ModulesConfigureInvalidUsesUpdate`).
- A path that continues to exist ****MUST NOT**** change between being a record path and being an attachment point.
- An attachment point ****MUST NOT**** be renamed to a different key targeting the same physical parent, and an attachment point that continues to exist or still has records stored beneath it ****MUST**** keep its `$ref` and the record path and ancestry it resolves to. A new attachment point ****MUST NOT**** be introduced at a path that already has records beneath it.
- For every installed module that depends on this one, directly or through other modules: every path of that module must still resolve; every attachment point must resolve to a target with the same module, path, ancestry, role and squash status, schema, data formats, and encryption requirement; and every `of` and `role` reference must resolve to the same record or role as before.

A definition that breaks one of these is rejected with status `400`
(`ModulesConfigureIncompatibleContractUpdate`). Changes that leave these
unchanged, such as different `$size`, `$tags`, `$recordLimit`, new
`$keyAgreement` keys, or different `$actions` that resolve to the same roles
and records, are accepted.

These checks apply only to a definition that becomes the newest. An older
definition arriving late, for example through replication, is checked only
against the modules it used at its own time and is stored as history.

**Stored records are re-examined.** After storing any configuration, a node
re-checks each stored record of that module against the definition that now
governs the record's creation time. It checks only what the definition alone
decides: that the path is a record path, the type's schema, data format and
encryption requirement, the presence of the required key entries, a role
record's recipient, `$size`, `$tags`, squash eligibility, and that some rule
could have allowed its creation. A record that conclusively fails is removed
from the node, without a tombstone and without affecting its descendants, each
of which is examined on its own. A record whose validity cannot be decided, for
example because a dependency is missing, is kept.

### `ModulesQuery`

`ModulesQuery` lists the newest installed definition of each module, or of one
module.

```json
{
  "descriptor": {
    "interface": "Modules",
    "method": "Query",
    "messageTimestamp": "2026-01-15T10:30:00.000000Z",
    "filter": { "module": "https://example.com/modules/social" }
  }
}
```

- `filter` — ****OPTIONAL****. When present it ****MUST**** contain `module`, a normalized module URI.
- `permissionGrantId` — ****OPTIONAL****.
- `authorization` — ****OPTIONAL****.

```json
{ "status": { "code": 200, "detail": "OK" }, "entries": [ { "descriptor": { }, "authorization": { } } ] }
```

`entries` are the matching `ModulesConfigure` messages.

- If the author is the tenant, or invokes a valid `Modules`/`Query` grant from the tenant whose scope covers the filter, all matching definitions are returned.
- If the message is unsigned, is signed by someone with no grant, or invokes an otherwise valid grant whose `module` differs from the filter's, only definitions with `published: true` are returned.
- Any other failure, such as an invalid signature or an expired or revoked grant, is rejected with status `401`.

The built-in modules are not listed unless explicitly configured.

### Module Examples

<tab-panels selected-index="0">
<nav>
  <button type="button">Simple Module</button>
  <button type="button">Module With Roles</button>
  <button type="button">Module With Tags</button>
  <button type="button">Encryption-Required Module</button>
  <button type="button">Collaborative Document (Squash)</button>
  <button type="button">Composed Extension Module</button>
</nav>

<section>

::: example Simple Module - Image Storage

```json
{
  "module": "https://example.com/modules/image-storage",
  "published": true,
  "types": {
    "image": {
      "schema": "https://example.com/schemas/image",
      "dataFormats": ["image/png", "image/jpeg", "image/gif"]
    },
    "metadata": {
      "schema": "https://example.com/schemas/metadata",
      "dataFormats": ["application/json"]
    }
  },
  "structure": {
    "image": {
      "$size": { "max": 500000000 },
      "metadata": {
        "$size": { "max": 100000 }
      }
    }
  }
}
```
:::
</section>

<section>

::: example Module With Roles - Image Sharing

```json
{
  "module": "https://example.com/modules/image-sharing",
  "published": true,
  "types": {
    "image": {
      "schema": "https://example.com/schemas/image",
      "dataFormats": ["image/png", "image/jpeg", "image/gif"]
    },
    "metadata": {
      "schema": "https://example.com/schemas/metadata",
      "dataFormats": ["application/json"]
    },
    "viewer": {
      "dataFormats": ["application/json"]
    },
    "writer": {
      "dataFormats": ["application/json"]
    }
  },
  "structure": {
    "viewer": { "$role": true },
    "writer": { "$role": true },
    "image": {
      "$size": { "max": 500000000 },
      "$actions": [
        { "role": "viewer", "can": ["read"] },
        { "role": "writer", "can": ["create", "update", "delete"] }
      ],
      "metadata": {
        "$size": { "max": 100000 },
        "$actions": [
          { "role": "viewer", "can": ["read"] },
          { "who": "author", "of": "image", "can": ["create", "update", "delete"] }
        ]
      }
    }
  }
}
```
:::
</section>

<section>

::: example Module With Tags - Task Management

```json
{
  "module": "https://example.com/modules/tasks",
  "published": true,
  "types": {
    "task": {
      "schema": "https://example.com/schemas/task",
      "dataFormats": ["application/json"]
    }
  },
  "structure": {
    "task": {
      "$tags": {
        "$requiredTags": ["status"],
        "$allowUndefinedTags": false,
        "status": {
          "type": "string",
          "enum": ["todo", "in-progress", "done"]
        },
        "priority": {
          "type": "number",
          "minimum": 1,
          "maximum": 5
        }
      },
      "$actions": [
        { "who": "anyone", "can": ["create", "update", "delete"] }
      ]
    }
  }
}
```
:::
</section>

<section>

::: example Encryption-Required Module - Secure Messaging

```json
{
  "module": "https://example.com/modules/secure-chat",
  "published": true,
  "$keyAgreement": {
    "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "hSDwCYkwp1R0i33ctD73Wg2_Og0mOBr066SpjqqbTmo" }
  },
  "types": {
    "thread": {
      "dataFormats": ["application/json"]
    },
    "message": {
      "schema": "https://example.com/schemas/message",
      "dataFormats": ["application/json"],
      "encryptionRequired": true
    },
    "participant": {
      "dataFormats": ["application/json"]
    }
  },
  "structure": {
    "thread": {
      "$actions": [
        { "who": "anyone", "can": ["create"] }
      ],
      "participant": {
        "$role": true,
        "$keyAgreement": {
          "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "3p7bfXt9wbTTW2HC7OQ1Nz-DQ8hbeGdNrfx-FG-IK08" }
        },
        "$actions": [
          { "who": "author", "of": "thread", "can": ["create", "delete"] }
        ]
      },
      "message": {
        "$keyAgreement": {
          "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "m3HsJL1iLplza9_c3fM4c3B8Q4u8m1p4yQ6wR9vL2nM" }
        },
        "$actions": [
          { "role": "thread/participant", "can": ["create", "read"] }
        ]
      }
    }
  }
}
```
:::
</section>

<section>

::: example Collaborative Document (Squash) - Multi-Party Editing

```json
{
  "module": "https://example.com/modules/collab-doc",
  "published": true,
  "types": {
    "document": {
      "schema": "https://example.com/schemas/document-meta",
      "dataFormats": ["application/json"]
    },
    "collaborator": {
      "dataFormats": ["application/json"]
    },
    "editor": {
      "dataFormats": ["application/json"]
    },
    "patch": {
      "dataFormats": [
        "application/merge-patch+json",
        "application/json",
        "application/x-automerge",
        "application/x-loro"
      ]
    }
  },
  "structure": {
    "document": {
      "$actions": [
        { "who": "anyone", "can": ["create", "update", "delete"] }
      ],
      "collaborator": {
        "$role": true,
        "$actions": [
          { "who": "author", "of": "document", "can": ["create", "delete"] }
        ]
      },
      "editor": {
        "$role": true,
        "$actions": [
          { "who": "author", "of": "document", "can": ["create", "delete"] }
        ]
      },
      "patch": {
        "$immutable": true,
        "$squash": true,
        "$recordLimit": { "max": 1000 },
        "$actions": [
          { "role": "document/collaborator", "can": ["create", "read"] },
          { "role": "document/editor", "can": ["create", "read", "squash"] }
        ]
      }
    }
  }
}
```
:::

</section>

<section>

::: example Composed Extension Module - Note Discussion

```json
{
  "module": "https://example.com/modules/notes/discussion/v1",
  "published": true,
  "uses": {
    "core": "https://example.com/modules/notes/core/v1"
  },
  "$keyAgreement": {
    "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "hSDwCYkwp1R0i33ctD73Wg2_Og0mOBr066SpjqqbTmo" }
  },
  "types": {
    "comment": {
      "dataFormats": ["application/json"],
      "encryptionRequired": true
    }
  },
  "structure": {
    "note": {
      "$ref": "core:notebook/note",
      "comment": {
        "$keyAgreement": {
          "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "3p7bfXt9wbTTW2HC7OQ1Nz-DQ8hbeGdNrfx-FG-IK08" }
        },
        "$actions": [
          { "role": "core:notebook/editor", "can": ["create", "read", "update", "delete"] }
        ]
      }
    }
  }
}
```
:::

</section>
</tab-panels>


## Messages Interface

The Messages interface gives access to the messages a node stores, whatever
interface they belong to. It exists for replication, backup, and audit: a
client that can read a tenant's [[ref:Message Feed]] can reconstruct the
tenant's data on another node.

### The Message Feed

Every `RecordsWrite`, `RecordsDelete`, and `ModulesConfigure` a node stores for
a tenant has a place in that tenant's [[ref:Message Feed]].

- Each stored message has a **position**: a positive integer, assigned in the order messages are committed. Positions only grow and are never reused.
- A message that is removed, because it was superseded, purged, or pruned, leaves the feed. Positions therefore have gaps, and a gap means nothing.
- A message that stops being its record's [[ref:Latest State]] but is retained keeps its position.
- When an initial write that was stored without data [receives its data](#record-data), its entry moves to a new position at the head of the feed, so that a reader who has already passed the old position still learns that the record is now complete.

#### Progress Tokens

A [[ref:Progress Token]] names a position in a tenant's feed on one node:

```json
{ "streamId": "8f3a…", "epoch": "6d1e…", "position": "42", "messageCid": "bafyrei..." }
```

- `streamId` — the feed's [[ref:Stream ID]].
- `epoch` — the node's [[ref:Stream Epoch]].
- `position` — a non-negative integer as a decimal string. Position `"0"` precedes every message.
- `messageCid` — ****OPTIONAL****. Present when the token names the entry at that position; absent when the token is only a high-water mark.

Positions ****MUST**** be compared as integers, never as strings, and only
between tokens with the same `streamId` and `epoch`. A client ****MUST****
return a token exactly as it received it, and ****MUST NOT**** present a token
issued by one node to another.

When a request presents a token the node cannot resume from, the node replies
with status `410` and an `error` object:

```json
{
  "status": { "code": 410, "detail": "Progress token gap" },
  "error": {
    "code": "ProgressGap",
    "reason": "epoch_mismatch",
    "requested": { },
    "oldestAvailable": { },
    "latestAvailable": { }
  }
}
```

| `reason` | The token… |
|----------|------------|
| `stream_mismatch` | has a `streamId` that is not this tenant's |
| `epoch_mismatch` | was issued in a different epoch |
| `token_too_new` | has a position beyond the head of the feed |
| `message_mismatch` | names a `messageCid` while **another** message now occupies `position` with a different `messageCid`. If the entry at `position` was removed or moved (vacating `position`), there is no mismatch and resumption succeeds |
| `token_too_old` | is older than the node can replay. Reserved; a node that keeps its whole feed never returns it |

`requested` is the token presented; `oldestAvailable` and `latestAvailable` are
tokens for the oldest position the node can replay from and for the head.

### Authorizing Messages Requests

A Messages request is authorized in one of three ways.

**As the tenant.** A request signed directly by the tenant itself (`signer === tenant`, with no `authorDelegatedGrant`) has access to the whole feed.

**With permission grants.** Any other [[ref:Requester]] (including a delegate of the tenant) invokes one or more
`Messages`/`Read` grants issued by the tenant to the requester, by listing
their IDs in `permissionGrantIds`. Every listed grant ****MUST**** be valid; if
any is not, the request is rejected with status `401`. What a grant gives
access to depends on its scope:

| Grant scope | Covers | Data |
|-------------|--------|------|
| No `module` | Every message | Included |
| `module` only | That module's records and configurations, the permission records about that module, the [grant key](#grant-keys) records for that module, and the module's [encryption control](#encryption-control) records | Included |
| `module` with `modulePath` or `contextId` | Only the module's records within that path or context | **Not included** |

A grant narrowed to a path or context exposes messages but never record data,
module configurations, or records of the built-in modules. On `MessagesQuery`
and `MessagesSubscribe`, if any filter of the request is covered only by path-
or context-narrowed grants, the entire request is served without record data and
without auxiliary filter expansion.

**With a role.** See [Role-Authorized Feeds](#role-authorized-feeds).

### `MessagesRead`

`MessagesRead` returns one stored message by its message CID.

```json
{
  "descriptor": {
    "interface": "Messages",
    "method": "Read",
    "messageTimestamp": "2026-01-15T10:30:00.000000Z",
    "messageCid": "bafyrei..."
  },
  "authorization": { }
}
```

- `messageCid` — ****REQUIRED****. A syntactically invalid CID is rejected with status `400`.
- `permissionGrantIds` — ****OPTIONAL****.
- `authorization` — ****REQUIRED****. `MessagesRead` cannot be signed by a delegate.

```json
{
  "status": { "code": 200, "detail": "OK" },
  "entry": { "messageCid": "bafyrei...", "message": { }, "data": "<the record's data>" }
}
```

A node verifies the signature (`401`), looks up the message (`404` if it is not
stored), and then authorizes the request (`401`). The request is authorized if
it is signed by the tenant, or if at least one invoked grant covers the
message:

- A `RecordsWrite` is covered according to its `module`, `modulePath`, and `contextId`. A `RecordsDelete` is covered according to the newest retained write of the record it deletes.
- A `ModulesConfigure` is covered by a grant with no `module`, or with that `module` and no `modulePath` or `contextId`.
- A record of the Permissions module is covered through the module named in the scope of the permission it concerns; a record of the Encryption module through its `module` tag. Neither is covered by a grant narrowed to a path or context.

`entry.data` is present when the message is a `RecordsWrite`, the node holds
its data, and the request is not limited to messages without data.

### `MessagesQuery`

`MessagesQuery` reads a page of the [[ref:Message Feed]].

```json
{
  "descriptor": {
    "interface": "Messages",
    "method": "Query",
    "messageTimestamp": "2026-01-15T10:30:00.000000Z",
    "filters": [ { "module": "https://example.com/modules/social" } ],
    "cursor": { "streamId": "8f3a…", "epoch": "6d1e…", "position": "42", "messageCid": "bafyrei..." },
    "limit": 100
  },
  "authorization": { }
}
```

- `filters` — ****REQUIRED****. An array of [`MessagesFilter`](#messagesfilter) objects. An entry is returned if it matches any filter. An empty array asks for the whole feed, which only the tenant or a grant with no `module` allows.
- `cursor` — ****OPTIONAL****. A [[ref:Progress Token]]. Only entries after its position are returned.
- `limit` — ****OPTIONAL****. The largest number of entries to return. A non-negative integer.
- `cidsOnly` — ****OPTIONAL****. When `true`, entries omit the messages themselves.
- `permissionGrantIds` — ****OPTIONAL****.
- `authorization` — ****REQUIRED****.

#### MessagesFilter

A filter is an object with at least one of these properties, all of which an
entry must satisfy:

| Property | Matches messages |
|----------|------------------|
| `interface` | of that interface |
| `method` | of that method: `Write`, `Delete`, or `Configure` |
| `module` | of that module (normalized URI) |
| `modulePath` | of records at exactly that module path |
| `modulePathPrefix` | of records whose module path is within that value. Cannot be combined with `modulePath` |
| `contextIdPrefix` | of records whose context ID is within that value |
| `messageTimestamp` | made in that date range (`from` inclusive, `to` exclusive) |

A grant-authorized request is rejected with status `401` unless every filter is
covered by one of its grants: the filter's `module` must equal the grant's
`module` when the grant has one, and the filter's `modulePath` (or
`modulePathPrefix`) or `contextIdPrefix` must be within the grant's
`modulePath` or `contextId` when the grant has one.

For a non-role request served with data (the tenant, or grants where no filter
relies solely on a path- or context-narrowed grant), each filter that names a
non-built-in `module` also expands (as additional `OR` branches, regardless of
`interface` or `method` on the primary filter, inheriting `filter.messageTimestamp`
when present) to match:

- Permissions module records carrying `tags.module == filter.module`,
- Encryption module records carrying `tags.module == filter.module`, and
- when the filter sets `modulePath`, `modulePathPrefix`, or `contextIdPrefix`, that module's `ModulesConfigure` messages.

#### Feed Reply

```json
{
  "status": { "code": 200, "detail": "OK" },
  "entries": [
    {
      "seq": "43",
      "messageCid": "bafyrei...",
      "isLatestBaseState": true,
      "module": "https://example.com/modules/social",
      "message": { },
      "encodedData": "<base64url>"
    }
  ],
  "cursor": { "streamId": "8f3a…", "epoch": "6d1e…", "position": "43", "messageCid": "bafyrei..." },
  "drained": true
}
```

- `entries` — the matching entries after `cursor`, in ascending position.
  - `seq` — the entry's position.
  - `messageCid` — the message's CID.
  - `isLatestBaseState` — whether the message is currently its record's or module's [[ref:Latest State]].
  - `module` — the message's module, when it has one.
  - `message` — the message, without `encodedData`. Omitted when `cidsOnly` is `true`.
  - `encodedData` — the record's [inline data](#inline-data), for a `RecordsWrite` that has it. Omitted when `cidsOnly` is `true` and when the request is served without record data.
  - `initialWrite` — only in [role-authorized feeds](#role-authorized-feeds).
- `cursor` — where to continue from. It is a high-water mark: the head of the feed when `drained` is `true`, and otherwise the position of the last entry returned. It can lie beyond the last entry returned when later positions did not match the filters, in which case it has no `messageCid`.
- `drained` — `true` when the node reached the head of the feed as it stood when the query began.
- `fingerprint` — ****OPTIONAL****. Defined by the [DWN Sync Protocol](https://dwn-sync-spec.pages.dev).

Querying an empty feed without a `cursor` returns no entries, `drained: true`,
and a `cursor` at position `"0"`. A `cursor` that cannot be resumed produces
the [`ProgressGap`](#progress-tokens) reply.

### `MessagesSubscribe`

`MessagesSubscribe` delivers [[ref:Message Feed]] entries as they are
committed. Its descriptor has `filters`, optional `cursor`, and optional
`permissionGrantIds`, with the same meaning and authorization as in
`MessagesQuery`.

```json
{
  "status": { "code": 200, "detail": "OK" },
  "subscription": { "id": "bafyrei..." },
  "head": { "streamId": "8f3a…", "epoch": "6d1e…", "position": "43", "messageCid": "bafyrei..." }
}
```

- Without `cursor`, only messages committed after the subscription opens are delivered. With `cursor`, the messages stored after that position are replayed first.
- `head` — ****OPTIONAL****. The head of the feed, observed after the subscription became active, or the position-`"0"` token for an empty feed. Every message after `head` is delivered by the subscription. A node provides it on a best-effort basis to the tenant and to grant-authorized subscribers.
- `fingerprint` — ****OPTIONAL****. Defined by the [DWN Sync Protocol](https://dwn-sync-spec.pages.dev).

Delivery, cursor mode, and failure handling are defined in
[Subscriptions](#subscriptions). A subscription served without record data
delivers its events without `encodedData`.

### Role-Authorized Feeds

A participant who holds a [[ref:Role]] in someone else's context can read that
context's feed without a grant. A `MessagesQuery` or `MessagesSubscribe` is
role-authorized when it is not signed by the tenant, lists no
`permissionGrantIds`, and names a `moduleRole` in its signature payload.

- `filters` ****MUST**** be non-empty. Every filter ****MUST**** have `interface: "Records"`, a `module`, an exact `modulePath`, and a `contextIdPrefix`, and all filters ****MUST**** share the same `module` and `contextIdPrefix`.
- For every filter, the module's `$actions` at that path must grant `read` to the invoked role, and the author must hold the role, through a current role record, in the context the `contextIdPrefix` selects.
- The request ****MAY**** be signed by a delegate of the role holder under an `authorDelegatedGrant`. That grant must be a valid `Messages`/`Read` grant from the author covering the filters; if it is narrowed to a path or context, the feed is served without record data.

A role-authorized feed contains exactly what its filters match. It never
includes module configurations or built-in module records, and the reserved
`$encryption` paths cannot be requested. The reply contains `roleRecordId`, the
[[ref:Record ID]] of the role record that authorized it. Entries for
`RecordsDelete` messages carry `initialWrite`, the deleted record's initial
write (without `encodedData`, and omitted when `cidsOnly` is `true`). A
role-authorized `MessagesSubscribe` reply has no `head` or `fingerprint`, and
the subscription ends when the role record is deleted.

Requests that fail these rules are rejected with status `401`.

## Subscriptions

`RecordsSubscribe` and `MessagesSubscribe` share one delivery model. Support
for subscriptions is optional: a node without it replies with status `501`.

A successful reply contains `subscription.id`, which is the message CID of the
subscribe message. Opening a subscription with a message identical to one that
is already open replaces the earlier subscription. How a subscription is
carried and closed is defined by the
[DWN Transport Protocol](https://dwn-transport-spec.pages.dev).

### Subscription Messages

A subscription delivers a sequence of messages, one at a time and in feed
order. There are three kinds.

**`event`** — a stored message that matches the subscription.

```json
{
  "type": "event",
  "cursor": { "streamId": "8f3a…", "epoch": "6d1e…", "position": "44", "messageCid": "bafyrei..." },
  "seq": "44",
  "messageCid": "bafyrei...",
  "isLatestBaseState": true,
  "module": "https://example.com/modules/social",
  "encodedData": "<base64url>",
  "event": { "message": { }, "initialWrite": { } }
}
```

- `cursor` — the [[ref:Progress Token]] of this event. A client that has fully processed the event can resume after it by opening a subscription with this `cursor`.
- `event.message` — the message, without `encodedData`.
- `event.initialWrite` — the record's initial write, without data, when the message is an update or a `RecordsDelete`.
- `encodedData` — the record's [inline data](#inline-data), when it has any.
- `seq`, `messageCid`, `isLatestBaseState`, `module` — as in a [`MessagesQuery` entry](#feed-reply).

**`eose`** — end of stored events. Sent once, in cursor mode only, when the
replay is complete.

```json
{ "type": "eose", "cursor": { "streamId": "8f3a…", "epoch": "6d1e…", "position": "44", "messageCid": "bafyrei..." } }
```

**`error`** — the subscription has failed and is closed. No further messages
follow.

```json
{
  "type": "error",
  "cursor": { "streamId": "8f3a…", "epoch": "6d1e…", "position": "45" },
  "error": { "code": "RecordsSubscribeDeliveryAuthorizationFailed", "detail": "subscription authorization failed during delivery" }
}
```

A client ****MUST NOT**** treat the `cursor` of an `error` as a position it has
processed.

### Cursor Mode

When a subscribe message has a `cursor`, the node:

1. Checks that the cursor can be resumed, and otherwise replies with the [`ProgressGap`](#progress-tokens) reply instead of opening a subscription.
2. Notes the head of the feed. This is the replay boundary.
3. Delivers, as `event` messages, the stored entries after the cursor up to the boundary that match the subscription.
4. Delivers `eose`. Its `cursor` is the boundary, or the request's own cursor if the feed is empty.
5. Delivers entries committed after the boundary, as they are committed.

Replayed events can arrive before the reply to the subscribe message.

If the feed stops being resumable while a subscription is open, the node
delivers an `error` with code `ProgressGap` and closes the subscription.

### Authority Is Re-Checked on Delivery

A subscription is authorized when it opens, against the subscribe message's
`messageTimestamp`. Authority can end while the subscription is open, so
before delivering each event a node checks again, against the current time,
whatever the subscription relies on: each invoked grant, an
`authorDelegatedGrant`, and the role record behind an invoked role.

If the check fails, the node delivers an `error` and closes the subscription.

| Error code | Meaning |
|------------|---------|
| `RecordsSubscribeDeliveryAuthorizationFailed`, `MessagesSubscribeDeliveryAuthorizationFailed` | The authority is gone: a grant expired or was revoked, or the role was removed. Reopening will not help |
| `RecordsSubscribeDeliveryFailed`, `MessagesSubscribeDeliveryFailed` | The check could not be completed. For `RecordsSubscribe` this includes a grant that is not yet active. The client may reopen |
| `RecordsSubscribeProjectionFailed` | The node could not decide whether a record is visible under a [record limit](#record-limits) |
| `ProgressGap` | The feed is no longer resumable from the subscription's position |

Subscriptions that rely only on the tenant's own authority, and anonymous
subscriptions to published records, are not re-checked.


## Permissions

A tenant lets other DIDs act on its node with [[ref:Permission Grants]].
Requests, grants, and revocations are ordinary records of the built-in
**Permissions module**, `https://identity.foundation/dwn/permissions`, which
every node provides and enforces without installation.

```json
{
  "module": "https://identity.foundation/dwn/permissions",
  "published": true,
  "types": {
    "request":    { "dataFormats": ["application/json"] },
    "grant":      { "dataFormats": ["application/json"] },
    "revocation": { "dataFormats": ["application/json"] }
  },
  "structure": {
    "request": {
      "$immutable": true,
      "$size": { "max": 10000 },
      "$actions": [ { "who": "anyone", "can": ["create"] } ]
    },
    "grant": {
      "$immutable": true,
      "$size": { "max": 10000 },
      "$actions": [ { "who": "recipient", "of": "grant", "can": ["read"] } ],
      "revocation": {
        "$immutable": true,
        "$size": { "max": 10000 },
        "$actions": [ { "who": "anyone", "can": ["read"] } ]
      }
    }
  }
}
```

Read as module rules, this says: anyone may send a request; only the tenant, or
someone the tenant has authorized to write here, may issue a grant or a
revocation; a grant can be read by its grantee; a revocation can be read by
anyone. All three are immutable.

The data of each record is a JSON object. A node validates it when the record
is written and rejects an invalid one with status `400`.

### Permission Requests

A request is a record at module path `request`. Its data is:

- `scope` — ****REQUIRED****. The [scope](#permission-scopes) requested.
- `delegated` — ****REQUIRED****. Whether a [[ref:Delegated Grant]] is requested.
- `description` — ****OPTIONAL****.
- `conditions` — ****OPTIONAL****. See [Conditions](#conditions).

### Permission Grants

A grant is a record at module path `grant`.

| Fact about the grant | Taken from |
|----------------------|------------|
| Grant ID | The record's `recordId` |
| Grantor | The [[ref:Signer]] of the record |
| Grantee | `descriptor.recipient` |
| Start of validity | `descriptor.dateCreated` |

Its data is:

- `scope` — ****REQUIRED****. The [scope](#permission-scopes) granted.
- `dateExpires` — ****REQUIRED****. A timestamp. The grant is not valid at or after it.
- `delegated` — ****OPTIONAL****. `true` makes this a [[ref:Delegated Grant]] (see [Delegation](#delegation)).
- `conditions` — ****OPTIONAL****. See [Conditions](#conditions).
- `requestId` — ****OPTIONAL****. The `recordId` of the request this answers.
- `description` — ****OPTIONAL****.
- `connectSession` — ****OPTIONAL****. Display information about the session that created the grant, defined by the [Enbox Connect Protocol](https://web5-connect-spec.pages.dev). It has no effect on authorization.

A grant conveys authority only. It never contains key material; keys for
encrypted data are delivered separately (see [Grant Keys](#grant-keys)).

### Permission Scopes

A scope names one interface and method, and optionally narrows it.

| `interface` | `method` | `module` | `modulePath` / `contextId` | Authorizes |
|-------------|----------|----------|----------------------------|------------|
| `Records` | `Read` | required | optional | `RecordsRead`, `RecordsQuery`, `RecordsCount`, `RecordsSubscribe` |
| `Records` | `Write` | required | optional | `RecordsWrite` |
| `Records` | `Delete` | required | optional | `RecordsDelete` |
| `Messages` | `Read` | optional | optional, with `module` | `MessagesRead`, `MessagesQuery`, `MessagesSubscribe` |
| `Modules` | `Configure` | optional | — | `ModulesConfigure` |
| `Modules` | `Query` | optional | — | `ModulesQuery` |

No other combinations exist. In particular there are no `Query`, `Subscribe`,
or `Count` scopes: `Read` covers them.

- `module`, when present, ****MUST**** be a normalized URI. A scope without `module` covers every module.
- `modulePath` and `contextId` are mutually exclusive, each at most 600 characters, and each requires `module`.
- A scope with `modulePath` covers records whose module path is [within](#context-ids) it. A scope with `contextId` covers records whose context ID is within it.

### Conditions

```json
{ "publication": "Required" }
```

`conditions.publication` constrains writes made under the grant: `"Required"`
means the record ****MUST**** be published, and `"Prohibited"` means it
****MUST NOT**** be.

### Module Tag

A request or grant whose scope has a `module` ****MUST**** carry the tag
`module` with the same value. A revocation ****MUST**** carry the tag `module`
with the value of the revoked grant's scope `module`, and no `module` tag when
that scope has none. A node rejects records that break this with status `400`.

The tag is what lets a module-scoped view of the [[ref:Message Feed]] include
the permission records about that module.

### Evaluating a Grant

Whenever a message relies on a grant, whether invoked by ID or embedded as a
delegated grant, the node checks all of the following. A grant invoked by ID
must be stored on the node as the latest state of a `grant` record; otherwise
it is treated as missing.

1. **Parties.** The grantor and grantee are the ones the message requires. For an invoked grant the grantor is the tenant and the grantee is the message's author (for `Messages` requests, its [[ref:Requester]]). For a delegated grant the grantor is the message's author and the grantee is its signer.
2. **Time.** With `t` the message's `messageTimestamp`, the grant is not yet valid if `t` is earlier than its start of validity, and expired if `t` is at or after `dateExpires`.
3. **Revocation.** The grant is revoked if the node holds, among the grantor's records, a revocation of it whose `messageTimestamp` is at or before `t`.
4. **Method.** The scope's `interface` and `method` authorize the message's method, per the table above.
5. **Scope.** The scope covers what the message acts on: the record written, read, or deleted; the module configured; or the filter of a query (see the individual methods).
6. **Conditions.** For a write, the grant's conditions are met.

A message that relies on a grant failing any check is rejected with status
`401`. For an open subscription the same checks are repeated at delivery time
with the current time as `t` (see [Subscriptions](#subscriptions)).

### Revoking a Grant

A revocation is a record at module path `grant/revocation` whose `parentId` is
the grant's ID. Its data is an object with an optional `description`.

A revocation takes effect from its own `messageTimestamp`. When a node accepts
one, it also removes every stored `Records` message that invoked the revoked
grant and whose record was created at or after that time. Messages made under
the grant before it was revoked are kept.


## Encryption

Records are encrypted individually, by the client that writes them. A node
stores and serves ciphertext; it never holds the keys and cannot read an
encrypted record. What a node does do is check that an encrypted record is
addressed to the keys its module requires, so that everyone entitled to read
the record is able to.

Encryption has two layers:

1. The record's data is encrypted with a random content encryption key (CEK).
2. The CEK is wrapped, once per intended audience, to an X25519 public key.

The wrapped keys travel in the `RecordsWrite` message's `encryption` property.
The ciphertext is the record's data, so `dataCid` and `dataSize` describe the
ciphertext, while `dataFormat` and `schema` describe the plaintext.

Whether a record is encrypted is decided by its type. If the type sets
`encryptionRequired: true` the record ****MUST**** have `encryption`; otherwise
it ****MUST NOT****. Because `encryption` lies outside the descriptor, the
author's signature covers it through `encryptionCid` (see
[Signature Payloads](#signature-payloads)).

### Algorithms

| Purpose | Identifier | Definition |
|---------|------------|------------|
| Content encryption | `A256CTR` | AES-256 in counter mode ([NIST SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final)) with a 32-byte CEK. The 16-byte initialization vector is the initial counter block, incremented as a **128-bit big-endian unsigned integer modulo $2^{128}$** per 16-byte block |
| Key wrapping | `X25519-HKDF-SHA256+A256KW` | Described below |

To wrap a 32-byte key `K` to a recipient's X25519 public key:

1. Generate a fresh ephemeral X25519 key pair.
2. Compute the shared secret `Z = X25519(ephemeral private key, recipient public key)` ([[spec:RFC7748]]). If `Z` is all zero bytes, fail.
3. Derive a 32-byte key-encryption key: `KEK = HKDF-SHA-256(IKM = Z, salt = empty, info, L = 32)` ([[spec:RFC5869]]).
4. `encryptedKey = AES-256 Key Wrap(KEK, K)` ([[spec:RFC3394]]).

The result is the ephemeral public key and `encryptedKey`. Unwrapping reverses
the steps with the recipient's private key.

`info` binds the wrap to its purpose. It is the UTF-8 encoding of a JSON array
serialized without whitespace, where `<alg>` is the string
`X25519-HKDF-SHA256+A256KW`:

| Purpose | `info` |
|---------|--------|
| A `modulePath` key entry, and a wrapped grant key | `["<alg>","modulePath","<keyId>"]` |
| A `roleAudience` key entry | `["<alg>","roleAudience","<module>","<rolePath>","<keyId>"]` |
| The seal on an audience private key | `["<alg>","seal","<module>","<rolePath>","<contextId>","<audienceKeyId>"]` |

A **key ID** is the [[spec:RFC7638]] JWK thumbprint of an X25519 public key
(SHA-256 over the members `crv`, `kty`, `x`), base64url-encoded: 43
characters.

### The `encryption` Property

```json
{
  "algorithm": "A256CTR",
  "initializationVector": "<base64url, 16 bytes>",
  "keyEncryption": [
    {
      "algorithm": "X25519-HKDF-SHA256+A256KW",
      "derivationScheme": "modulePath",
      "keyId": "<key ID>",
      "ephemeralPublicKey": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
      "encryptedKey": "<base64url>"
    },
    {
      "algorithm": "X25519-HKDF-SHA256+A256KW",
      "derivationScheme": "roleAudience",
      "module": "https://example.com/modules/chat",
      "rolePath": "chat/member",
      "keyId": "<key ID>",
      "ephemeralPublicKey": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
      "encryptedKey": "<base64url>"
    }
  ]
}
```

- `algorithm` — ****MUST**** be `A256CTR`.
- `initializationVector` — ****MUST**** decode to exactly 16 bytes.
- `keyEncryption` — a non-empty array. Each entry wraps the same CEK to one public key:
  - `algorithm` — ****MUST**** be `X25519-HKDF-SHA256+A256KW`.
  - `derivationScheme` — `modulePath` or `roleAudience`.
  - `keyId` — the key ID of the public key the CEK is wrapped to.
  - `ephemeralPublicKey`, `encryptedKey` — the result of the wrap.
  - `module`, `rolePath` — on a `roleAudience` entry only: the module that defines the role, and the role's path in that module.

### Module Keys

Every identity has a root X25519 key: the key of the first `keyAgreement`
verification method in its DID document. If that key is an `Ed25519` key, it is
converted to `X25519` first:

- **Public key:** the Montgomery birational map $u = (1 + y)(1 - y)^{-1} \pmod{2^{255} - 19}$ ([[spec:RFC7748]]).
- **Private key:** `h = SHA-512(ed25519Seed)`, taking the first 32 bytes `h[0..31]` clamped per [[spec:RFC8032]] (`h[0] &= 248; h[31] &= 127; h[31] |= 64`).

From the 32-byte root private key an identity derives one key for each module,
and one for each path within it, by walking a derivation path one segment at a
time:

```
key = root private key (32 bytes)
for each segment of the derivation path:
    key = HKDF-SHA-256(IKM = key, salt = empty, info = UTF-8(segment), L = 32)
```

Segments ****MUST NOT**** be empty. **Intermediate 32-byte `HKDF-SHA-256`
outputs (and `privateKeyJwk.d` in grant key payloads) are kept unclamped** and
fed verbatim as `IKM` into subsequent child derivation steps; [[spec:RFC7748]]
scalar clamping is applied only inside X25519 public-key and ECDH shared-secret
operations.

| Key | Derivation path |
|-----|-----------------|
| Module key | `["modulePath", <module URI>]` |
| Path key | `["modulePath", <module URI>, <path segment>, …]` — the module key's path followed by each segment of the module path |

Because derivation is a chain, whoever holds the key for a path can derive the
key for any path beneath it, and no one can go the other way.

The tenant publishes the public halves in its module definition: the module
key as the top-level `$keyAgreement`, and each path key as the `$keyAgreement`
of that path's rule set. Records beneath an attachment point use the composing
module's URI and the path as that module declares it, including the attachment
point's name.

Installing a definition with new `$keyAgreement` keys changes the keys used
from then on. Existing records are unaffected: a reader finds the right key by
`keyId`.

### Required Key Entries

A node rejects with status `400` an encrypted record whose `keyEncryption` does
not contain, at least:

1. **The path key.** A `modulePath` entry whose `keyId` is the key ID of the `$keyAgreement` of the record's path. This lets the tenant, and anyone the tenant gives the path key to, read the record.
2. **One role audience per reading role.** For each rule at the record's path that grants `read` to a role, a `roleAudience` entry naming that role's owning module URI (`module`) and local path in that module (`rolePath`, without any `uses` alias prefix), whose `keyId` belongs to a stored [audience record](#audience-records) on the tenant's node for that role and the record's [role context](#role-context) (matching any stored audience for that tuple, including rotated-away historical audiences). This lets the role's holders read the record.

Other parties named by `author` or `recipient` rules are not given key entries.

#### Role Context

Members of a role differ from one parent to another, so each parent has its own
audience. The **role context** of a record, for a given role, is the leading
part of the record's `contextId` that identifies the role's parent: as many
segments as the role record has ancestors. For a top-level role it is the empty
string.

For a record at `chat/message` with `contextId` `A/M`, read by role
`chat/member`, the role context is `A`.

### Encrypting and Decrypting

To write an encrypted record, a client:

1. Generates a random 32-byte CEK and a random 16-byte initialization vector, and encrypts the data with `A256CTR`.
2. Computes `dataCid` and `dataSize` over the ciphertext.
3. Wraps the CEK to each key required by [Required Key Entries](#required-key-entries), publishing an audience first where a role does not yet have one.
4. Signs the message with the CID of the `encryption` property in `encryptionCid`.

To read one, a client:

1. Verifies the ciphertext against `dataCid` and `dataSize`.
2. Finds a `keyEncryption` entry for a key it holds, matching by `keyId`:
   - for a `modulePath` entry, a key derived from its own root key, or from a [grant key](#grant-keys) for the record's path or a path above it;
   - for a `roleAudience` entry, the audience private key, obtained from a [delivery record](#delivery-records) or by opening the audience's seal.
3. Unwraps the CEK and decrypts the data.

A client ****MUST**** check that the public key of any key it derives or
receives has the expected `keyId` before using it.

### Encryption Control

Role audiences are managed with two kinds of records stored under the
**role-defining module's** URI (even when the role is referenced from a
composing module via `uses`), at reserved module paths that no definition can
declare:

- `$encryption/audience` — publishes an audience's public key, and its private key sealed for the tenant.
- `$encryption/delivery` — hands the audience's private key to one holder of the role.

Both kinds are **root-level** `RecordsWrite` messages (`descriptor.parentId`
omitted and top-level `contextId` equal to `recordId`, despite the two-segment
`modulePath`). Both obey these rules, and a write that breaks one is rejected
with status `400`:

- They are immutable and cannot be deleted.
- They ****MUST NOT**** be published.
- Their data ****MUST**** accompany the write and be at most 30,000 bytes.
- They carry the string tags `module`, `rolePath`, `contextId`, and `keyId`, which identify the audience. `module` ****MUST**** equal the record's own `descriptor.module`; `rolePath` ****MUST**** be a local role path of that module that has a `$keyAgreement`; and `tags.contextId` ****MUST**** be a [role context](#role-context) for that role (`""` for a top-level role, or the role's parent `contextId` for a nested role — distinct from the control record's own top-level `contextId`).

#### Audience Records

An audience record is plaintext JSON. It ****MUST NOT**** have `encryption`.

```json
{
  "module": "https://example.com/modules/chat",
  "rolePath": "chat/member",
  "contextId": "<role context>",
  "keyId": "<key ID of publicKeyJwk>",
  "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
  "sealedPrivateKey": {
    "algorithm": "X25519-HKDF-SHA256+A256KW",
    "derivationScheme": "seal",
    "keyId": "<key ID of the role path's $keyAgreement>",
    "ephemeralPublicKey": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
    "encryptedKey": "<base64url>"
  }
}
```

- `module`, `rolePath`, `contextId`, and `keyId` ****MUST**** equal the record's tags.
- `keyId` ****MUST**** be the key ID of `publicKeyJwk`.
- `sealedPrivateKey` is the audience's 32-byte private key wrapped to the role path's `$keyAgreement` key, using the `seal` form of `info`. Its `keyId` ****MUST**** be the key ID of that `$keyAgreement` key. A node checks this `keyId`; it cannot check the sealed contents.

The seal lets the tenant, and delegates holding the role path's key, recover
the audience private key at any time, in order to deliver it to role holders
who join later.

#### Delivery Records

A delivery record gives the audience private key to one role holder. It
****MUST**** have `encryption`, and:

- `recipient` ****MUST**** be the role holder.
- In addition to the common tags it ****MUST**** carry `recipientAuthority` with the value `roleHolder`.
- An audience record with the same `module`, `rolePath`, `contextId`, and `keyId` ****MUST**** already be stored.
- The recipient ****MUST**** hold the role in that context.

Its data is encrypted to the *recipient's own* path key for the role path, as a
single `modulePath` key entry. The plaintext is:

```json
{
  "module": "https://example.com/modules/chat",
  "rolePath": "chat/member",
  "contextId": "<role context>",
  "keyId": "<audience key ID>",
  "keyMaterial": {
    "algorithm": "X25519-HKDF-SHA256+A256KW",
    "derivationScheme": "roleAudience",
    "keyId": "<audience key ID>",
    "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
    "privateKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>", "d": "<base64url>" }
  }
}
```

A recipient ****MUST**** verify, before using the key, that the payload matches
the record's tags, that `privateKeyJwk` and `publicKeyJwk` are a pair with that
`keyId`, and that `publicKeyJwk` is the one in the stored audience record.

#### Writing Control Records

A control record may be written by whoever may assign the role it concerns:

- the tenant (including via `ownerSignature` or `ownerDelegatedGrant`);
- a DID that invokes, by `permissionGrantId`, a valid `Records`/`Write` grant from the tenant that is not narrowed to a `contextId` and whose scope covers the role path; or
- a DID to which the role path's `$actions` grant `create`, evaluated as for a role record written in that role context.

A delegate may write on behalf of any of these under a valid `Records`/`Write`
delegated grant that is not narrowed to a `contextId` and whose scope covers the
role path. Any other write is rejected with status `401`. These rules replace
the ordinary [write authorization](#write-authorization) for control records.

#### Encryption Control Read Access

Control records are never published. Beyond that:

- **The tenant** may read all of them.
- **An unsigned request** may read none.
- **A delivery record** may be read by its recipient and by its author. It may also be read by a requester who invokes a valid `Records`/`Read` grant that is not narrowed to a context, where the delivery's recipient is that grant's grantor or grantee and the grant [covers](#grant-key-coverage) the role path. This lets a role holder's delegate fetch the role holder's key.
- **An audience record** may be read by any signed requester who identifies it exactly: by `recordId` in a `RecordsRead`, or in any method by a filter with `module`, `modulePath: "$encryption/audience"`, and tags `module`, `rolePath`, `contextId`, and optionally `keyId`. Listing audience records with any other filter requires a valid `Records`/`Read` grant not narrowed to a `contextId` covering the role path, or the authority to write control records for that role.

Several audience records can exist for the same role and context. A query,
count, or subscription that is not an exact lookup by `recordId` or by all four
tags returns only the **current** one, chosen by this order:

1. records signed by the tenant before others;
2. then the earliest `dateCreated`;
3. then the lowest `recordId`.

Writers use the current audience. Older audiences remain readable by exact
lookup, so records encrypted to them stay decryptable. Since the current
audience never changes once the tenant has published one, removing a member
does not cut that member off from later records in the same context; a new
context is needed for that.

### Grant Keys

A [[ref:Permission Grant]] gives its grantee authority but no keys. To let a
grantee read encrypted records, the grantor also gives it the relevant module
or path private key, in a record of the built-in **Encryption module**,
`https://identity.foundation/dwn/modules/encryption`:

```json
{
  "module": "https://identity.foundation/dwn/modules/encryption",
  "published": true,
  "types": {
    "grantKey": {
      "dataFormats": ["application/json"],
      "encryptionRequired": true,
      "schema": "https://identity.foundation/dwn/json-schemas/encryption/grant-key.json"
    },
    "wrappedGrantKey": {
      "dataFormats": ["application/json"],
      "schema": "https://identity.foundation/dwn/json-schemas/encryption/wrapped-grant-key-envelope.json"
    }
  },
  "structure": {
    "grantKey": {
      "$immutable": true,
      "$actions": [
        { "who": "anyone", "can": ["create"] },
        { "who": "recipient", "of": "grantKey", "can": ["read"] }
      ],
      "$tags": {
        "$requiredTags": ["grantId", "module", "keyId"],
        "$allowUndefinedTags": false,
        "grantId": { "type": "string" },
        "module": { "type": "string" },
        "modulePath": { "type": "string" },
        "keyId": { "type": "string", "minLength": 43, "maxLength": 43, "pattern": "^[A-Za-z0-9_-]{43}$" }
      }
    },
    "wrappedGrantKey": {
      "$immutable": true,
      "$actions": [
        { "who": "anyone", "can": ["create"] },
        { "who": "recipient", "of": "wrappedGrantKey", "can": ["read"] }
      ],
      "$tags": {
        "$requiredTags": ["grantId", "module", "keyId"],
        "$allowUndefinedTags": false,
        "grantId": { "type": "string" },
        "module": { "type": "string" },
        "modulePath": { "type": "string" },
        "keyId": { "type": "string", "minLength": 43, "maxLength": 43, "pattern": "^[A-Za-z0-9_-]{43}$" }
      }
    }
  }
}
```

Although the definition lets anyone create these records, a node accepts one
only under the conditions listed below, which tie it to a grant. (The `pattern`
keyword on `keyId` in this built-in definition is descriptive only; it is not
evaluated at runtime and is forbidden in user-installed `ModulesConfigure`
definitions, and as a built-in core module it does not carry `$keyAgreement`.)

The two types carry the same key in two packagings:

- `grantKey` is an ordinary encrypted record. Its single `modulePath` key entry is addressed to the *grantee's* path key for derivation path `["modulePath", "https://identity.foundation/dwn/modules/encryption", "grantKey"]`.
- `wrappedGrantKey` is a plaintext record (at most 30,000 bytes) whose data is a self-contained envelope wrapped directly to the grantee's root X25519 key. It serves grantees whose derived keys the grantor cannot learn.

```json
{
  "format": "enbox/wrapped-grant-key@1",
  "keyEncryption": {
    "algorithm": "X25519-HKDF-SHA256+A256KW",
    "keyId": "<key ID of the grantee's root key>",
    "ephemeralPublicKey": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
    "encryptedKey": "<base64url>"
  },
  "contentEncryption": { "algorithm": "A256CTR", "initializationVector": "<base64url, 16 bytes>" },
  "ciphertext": "<base64url>"
}
```

The envelope's CEK is wrapped with the `modulePath` form of `info`. In both
packagings the plaintext is:

```json
{
  "grantId": "<grant ID>",
  "scope": { "scheme": "modulePath", "module": "https://example.com/modules/chat", "modulePath": "chat/message" },
  "keyMaterial": {
    "algorithm": "X25519-HKDF-SHA256+A256KW",
    "derivationScheme": "modulePath",
    "derivationPath": ["modulePath", "https://example.com/modules/chat", "chat", "message"],
    "keyId": "<key ID>",
    "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
    "privateKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>", "d": "<base64url>" }
  }
}
```

For a module key, `scope.modulePath` is omitted and `derivationPath` is
`["modulePath", "<module URI>"]`.

A grant key record carries the tags `grantId`, `module`, `keyId`, and, for a
path key, `modulePath`. A node accepts one only if:

1. a `grantKey` has `encryption` and a `wrappedGrantKey` does not, and a `wrappedGrantKey`'s data is a valid envelope;
2. the grant named by `grantId` is stored on the node and is valid, as defined in [Evaluating a Grant](#evaluating-a-grant), at the record's `messageTimestamp`;
3. the record's author is the grant's grantor and its `recipient` is the grant's grantee; and
4. the grant [covers](#grant-key-coverage) the key delivered.

#### Grant Key Coverage

Only `Records`/`Read` and `Records`/`Write` grants with a `module` and without
a `contextId` can have grant keys, and only for their own `module`.

| Grant | Covers |
|-------|--------|
| `Records`/`Read`, no `modulePath` | The module key and every path key of the module |
| `Records`/`Read`, with `modulePath` | The path keys within that path; and the key of any role path of the same module that a rule within that path grants `read` to, provided the role path has a `$keyAgreement` |
| `Records`/`Write` | Only the keys of role paths that have a `$keyAgreement`, and that are within the grant's `modulePath` when it has one |

A read grant gets role-path keys so that its holder can open delivery records
and audience seals for the roles that read what it may read. A write grant gets
them so that its holder can publish audiences and deliver their keys.


## Appendix

### JSON Schemas

The wire format of every message, module definition, permission payload,
signature payload, and encryption structure is given by the JSON Schemas
(Draft 2020-12) in
[`schemas/json-schemas/`](https://github.com/enboxorg/dwn-spec/tree/main/schemas/json-schemas).
They are identical to the schemas the reference implementation validates
against, and are normative for the shape of messages. Rules that a schema
cannot express are stated in this document.

| Area | Schema files (under `schemas/json-schemas/`) |
|------|----------------------------------------------|
| Shared definitions | `definitions.json`, `general-jws.json`, `jwk-verification-method.json`, `jwk/general-jwk.json`, `jwk/public-jwk.json` |
| Authorization | `authorization.json`, `authorization-delegated-grant.json`, `authorization-owner.json`, `signature-payloads/generic-signature-payload.json`, `signature-payloads/records-write-signature-payload.json` |
| Records | `interface-methods/records-write.json`, `interface-methods/records-write-unidentified.json`, `interface-methods/records-write-data-encoded.json`, `interface-methods/records-delete.json`, `interface-methods/records-read.json`, `interface-methods/records-query.json`, `interface-methods/records-count.json`, `interface-methods/records-subscribe.json`, `interface-methods/records-filter.json`, `interface-methods/number-range-filter.json`, `interface-methods/string-range-filter.json`, `interface-methods/pagination-cursor.json` |
| Modules | `interface-methods/modules-configure.json`, `interface-methods/modules-query.json`, `interface-methods/module-definition.json`, `interface-methods/module-rule-set.json` |
| Messages | `interface-methods/messages-read.json`, `interface-methods/messages-query.json`, `interface-methods/messages-subscribe.json`, `interface-methods/messages-filter.json`, `interface-methods/progress-token.json` |
| Permissions | `permissions/permission-request-data.json`, `permissions/permission-grant-data.json`, `permissions/permission-revocation-data.json`, `permissions/permission-scope.json`, `permissions/permissions-definitions.json`, `permissions/scopes.json` |
| Encryption | `encryption/audience.json`, `encryption/wrapped-grant-key-envelope.json` |

`records-write.json` is the schema for a `RecordsWrite` sent to a node.
`records-write-data-encoded.json` is the same message with a required
`encodedData`, used for permission grants embedded in `authorization`.

Implementers loading these schemas ****MUST**** note two validator rules:

1. **Register by `$id`, not file path.** Cross-schema `$ref` URIs resolve against each file's `$id` (`https://identity.foundation/dwn/json-schemas/...`), which does not always mirror the subdirectory path (for example `definitions.json` has `$id` `.../defs.json`, `permission-revocation-data.json` has `.../permission-revoke-data.json`, and `interface-methods/*.json` use root-level `$id`s).
2. **Draft 2020-12 `unevaluatedProperties` and legacy `dependencies`.** `records-write.json` and `records-write-data-encoded.json` rely on Draft 2020-12 `unevaluatedProperties: false`, while `authorization-owner.json`, `records-write-unidentified.json`, `records-filter.json`, `number-range-filter.json`, and `string-range-filter.json` also use the Draft-07 `dependencies` keyword. Validators in languages whose Draft 2020-12 mode ignores `dependencies` ****MUST**** enable `dependencies` or enforce those property-dependency rules explicitly.

### Error Codes

`status.errorCode` (and the matching `"<errorCode>: "` prefix of `status.detail`)
names the exact reason a message was refused. Most codes are diagnostic. The
ones below are relied on by clients, and by replication to tell a message that
is merely early from one that is wrong, so an implementation ****MUST****
return them (in both `status.errorCode` and the `"<errorCode>: "` prefix of
`status.detail`), with the given status, in the given situation.

| `errorCode` | Status | Situation |
|-------------|--------|-----------|
| `GeneralJwsVerifierGetPublicKeyNotFound` | `401` | A signer's DID could not be resolved, or has no matching key. `status.info.publicKeyFailure` says which |
| `GrantAuthorizationGrantMissing` | `401` | An invoked grant is not stored on the node |
| `GrantAuthorizationGrantNotYetActive` | `401` | A grant is used before its start of validity |
| `GrantAuthorizationGrantExpired` | `401` | A grant is used at or after `dateExpires` |
| `GrantAuthorizationGrantRevoked` | `401` | A grant is used at or after its revocation |
| `ModuleAuthorizationMatchingRoleRecordNotFound` | `401` | The author does not hold the role it invoked |
| `ModuleAuthorizationParentNotFoundConstructingRecordChain` | `401` | An ancestor of the record is not stored (`detail` includes `ID <recordId>`) |
| `ModuleAuthorizationModuleNotFound` | `400` / `401` | The record's module is not installed (`400` on `RecordsWrite`; `401` when encountered during `Delete`, point `Read`, or role-authorized `Query`/`Count`/`Subscribe`) |
| `ModulesConfigureComposedModuleNotInstalled` | `400` | A module named in `uses` is not installed (`detail` includes `composed module '<uri>'`) |
| `ModuleAuthorizationParentRecordNotFound` | `400` | The record's parent is not stored, or has been pruned (`detail` includes `parent record '<recordId>' in module '<uri>'`) |
| `RecordsWriteGetInitialWriteNotFound` | `400` | An update arrived for a record whose initial write is not stored |
| `RecordsWriteMissingDataInPrevious`, `RecordsWriteMissingEncodedDataInPrevious` | `400` | An update without data arrived, and the node does not hold the data it refers to |
| `RecordsWriteDataCidMismatch`, `RecordsWriteDataSizeMismatch` | `400` | The data does not match `dataCid` or `dataSize` |
| `RecordsWriteNotAllowedAfterDelete` | `400` | A write arrived for a deleted record |
| `RecordsReadReplicationSupportUnsupported` | `400` | A `RecordsRead` requested `includeReplicationSupport: true` without a valid context-scoped role or within the support bundle bounds |
| `ModuleAuthorizationEncryptionRoleAudienceMissing` | `400` | A `roleAudience` key entry names an audience the node does not hold |
| `EncryptionControlValidateDeliveryAudienceMissing` | `400` | A delivery record names an audience the node does not hold |
| `EncryptionControlValidateDeliveryRecipientRoleRecordMissing` | `400` | A delivery record's recipient does not hold the role |
| `ModuleAuthorizationSquashBackstop` | `409` | A write is not later than the squash floor. `status.info.squashFloorTimestamp` gives the floor |

A write or delete that simply loses to newer state is answered with status
`409`, detail `Conflict`, and no `errorCode`.

## References

### Normative References

[[spec]]

[RFC 7517 — JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517)
~ M. Jones. May 2015.

[RFC 8037 — CFRG Elliptic Curve Diffie-Hellman (ECDH) and Signatures in JOSE](https://www.rfc-editor.org/rfc/rfc8037)
~ I. Liusvaara. January 2017.

[RFC 8949 — Concise Binary Object Representation (CBOR)](https://www.rfc-editor.org/rfc/rfc8949)
~ C. Bormann, P. Hoffman. December 2020.

[FIPS 186-5 — Digital Signature Standard (DSS)](https://csrc.nist.gov/pubs/fips/186-5/final)
~ National Institute of Standards and Technology. February 2023. (`P-256` ECDSA.)

[SEC 2: Recommended Elliptic Curve Domain Parameters, Version 2.0](https://www.secg.org/sec2-v2.pdf)
~ Certicom Research. January 2010. (`secp256k1` curve parameters.)

[NIST SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final)
~ Recommendation for Block Cipher Modes of Operation: Methods and Techniques.

[CID Specification](https://github.com/multiformats/cid)
~ Self-describing content identifiers.

[DAG-CBOR](https://ipld.io/specs/codecs/dag-cbor/spec/)
~ The codec used for object CIDs.

[UnixFS](https://github.com/ipfs/specs/blob/main/UNIXFS.md)
~ The file format used for data CIDs of data larger than one chunk.

[WHATWG URL](https://url.spec.whatwg.org/)
~ URL parsing and serialization, used to normalize module and schema URIs.

[JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12/json-schema-core)
~ The schema language of the files in `schemas/json-schemas/`.

### Companion Specifications

[DWN Transport Protocol](https://dwn-transport-spec.pages.dev)
~ Endpoint discovery, the JSON-RPC envelope, HTTP and WebSocket bindings, registration, and the local node profile.

[DWN Sync Protocol](https://dwn-sync-spec.pages.dev)
~ Replication fingerprints, replicated message admission, context bootstrap, and reconciliation.

[Enbox Connect Protocol](https://web5-connect-spec.pages.dev)
~ Delegated access from a wallet to an application.

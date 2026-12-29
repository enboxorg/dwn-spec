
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
an entity uses to store, discover, and exchange public or private data bound to
a Decentralized Identifier (DID). Applications define how their data is
structured, shared, and encrypted through declarative [[ref:Modules]] that every
conforming node enforces identically.

This specification defines what a single DWN does when it processes a message:
message formats, cryptographic authorization, the `Records`, `Modules`, and
`Messages` interfaces, permissions, and record-level encryption.

## Status of This Document

Decentralized Web Node is a _DRAFT_ specification developed by
[Enbox](https://enbox.org) and derived from the
[DIF Decentralized Web Node specification](https://identity.foundation/decentralized-web-node/spec/).
An open-source reference implementation is maintained in
[enboxorg/enbox](https://github.com/enboxorg/enbox).

This document defines the core node protocol. Surrounding layers are specified
in companion documents:

- [DWN Transport Protocol](https://dwn-transport-spec.pages.dev) — DID `#dwn` service endpoint discovery, JSON-RPC over HTTP and WebSocket, tenant registration, and the local node profile.
- [DWN Sync Protocol](https://dwn-sync-spec.pages.dev) — multi-node replication, fingerprints, replicated message admission, and shared-context following.
- [Enbox Connect Protocol](https://web5-connect-spec.pages.dev) — wallet-to-application delegation handshake and grant provisioning.

Feedback is welcome via [GitHub Issues](https://github.com/enboxorg/dwn-spec/issues).

The key words "****MUST****", "****MUST NOT****", "****REQUIRED****",
"****SHOULD****", "****SHOULD NOT****", "****RECOMMENDED****", "****MAY****",
and "****OPTIONAL****" in this document are to be interpreted as described in
[[spec:RFC2119]].

## Terminology

[[def:Decentralized Web Node, Decentralized Web Nodes, DWN, Node, Nodes]]
~ A personal data store and message processor that stores messages and data on
behalf of one or more [[ref:Tenants]].

[[def:Decentralized Identifier, Decentralized Identifiers, DID]]
~ A self-controlled identifier ([[spec:DID-CORE]]) that resolves to a DID
document listing public keys and service endpoints.

[[def:Tenant, Tenants]]
~ The DID whose storage space a message targets. Every stored message belongs to
one tenant, and the tenant has full authority over its own data.

[[def:Signer]]
~ The DID that cryptographically signed a message's `authorization.signature`.

[[def:Author]]
~ The DID on whose behalf a message is made. Normally the [[ref:Signer]], or the
grantor of `authorDelegatedGrant` when a delegate signs on the author's behalf.

[[def:Recipient]]
~ The DID named in a `RecordsWrite` descriptor's `recipient` field. Recipients
may read records addressed to them, and role records assign roles to their
recipient.

[[def:Record, Records]]
~ A versioned unit of application data stored under a [[ref:Module]]. A record
begins with an [[ref:Initial Write]], may be updated by subsequent writes, and
may be ended by a delete.

[[def:Record ID, Record IDs]]
~ The permanent identifier of a record, computed from its [[ref:Initial Write]].

[[def:Initial Write]]
~ The first `RecordsWrite` that creates a record. A node retains it alongside
updates and deletes to preserve the record's immutable properties.

[[def:Context ID]]
~ The `/`-separated chain of [[ref:Record IDs]] from a root record down to a
given record.

[[def:Module, Modules]]
~ A declarative definition (identified by a URI) specifying an application's
record types, hierarchy, access rules, size/tag constraints, and encryption
policy. Earlier drafts called modules "protocols".

[[def:Module Path]]
~ The `/`-separated path to a type inside a module's `structure` tree (for
example, `thread/reply`).

[[def:Role]]
~ A module-defined capability assigned to a DID by writing a role record at a
path marked `$role: true`.

[[def:Permission Grant, Permission Grants]]
~ A signed, immutable record in the built-in Permissions module allowing a
grantee DID to perform a scoped operation on a tenant's DWN until an expiry
time.

[[def:Delegated Grant]]
~ A [[ref:Permission Grant]] with `delegated: true`, allowing the grantee to
sign messages *as* the grantor by embedding the grant in `authorization`.

[[def:CID, Content Identifier]]
~ A self-describing content hash. Unless noted otherwise, CIDs in this
specification are CIDv1 strings encoded in lowercase base32 using DAG-CBOR and
SHA-256.

[[def:Message Feed]]
~ The per-tenant, commit-ordered stream of stored state-changing messages
(`RecordsWrite`, `RecordsDelete`, `ModulesConfigure`) exposed by the Messages
interface.

[[def:Progress Token, Progress Tokens]]
~ A cursor object `{ streamId, epoch, position, messageCid? }` representing a
position in a tenant's [[ref:Message Feed]].

## Topology

<img src="images/topology.svg" style="display: block; margin: 0 auto; padding: 1em 0; width: 100%; max-width: 1000px;" />

## Technical Stack

| Layer | Defined by | Description |
|-------|------------|-------------|
| **Identity** | DID methods | DID resolution ([[spec:DID-CORE]]): `did:dht`, `did:jwk`, `did:key`, `did:web` |
| **Signing** | This document | General JWS ([[spec:RFC7515]]) with `Ed25519`, `secp256k1`, or `P-256` |
| **Encryption** | This document | `A256CTR` content encryption, `X25519-HKDF-SHA256+A256KW` key wrapping, hierarchical keys, and role audiences |
| **Interfaces** | This document | `Records`, `Modules`, and `Messages` |
| **Authorization** | This document | Tenant authority, delegated grants, permission grants, and module rules |
| **Storage** | This document (behavior) | Message and blob storage with a commit-ordered [[ref:Message Feed]] |
| **Transport** | [DWN Transport Protocol](https://dwn-transport-spec.pages.dev) | Service endpoint discovery, JSON-RPC over HTTP and WebSocket, registration, local node profile |
| **Replication** | [DWN Sync Protocol](https://dwn-sync-spec.pages.dev) | Multi-node convergence, fingerprints, replicated admission, shared-context sync |
| **Delegation** | [Enbox Connect Protocol](https://web5-connect-spec.pages.dev) | Wallet-to-application delegation handshake |

## Modules

[[ref:Modules]] describe how a DWN handles an application's data. A tenant
installs a module definition once; from then on, the node validates every record
written under that module against its types, nesting structure, access rules,
size and tag constraints, and encryption requirements. Any two applications that
agree on a module URI interoperate over the same user data on any conforming
node.

The examples below illustrate the main capabilities. Normative rules are in
[Module Definitions](#module-definitions).

<tab-panels selected-index="0">
<nav>
  <button type="button">Simple Module</button>
  <button type="button">Roles</button>
  <button type="button">Tags</button>
  <button type="button">Encryption</button>
  <button type="button">Squash</button>
  <button type="button">Composition</button>
</nav>

<section>

Stores images (up to 500 MB) with child JSON metadata records (up to 100 KB):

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

Adds `viewer` and `writer` roles so external DIDs can collaborate on images:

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
    "viewer": { "dataFormats": ["application/json"] },
    "writer": { "dataFormats": ["application/json"] }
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

Enforces queryable structured tags on task records using `$tags`:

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
        "status": { "type": "string", "enum": ["todo", "in-progress", "done"] },
        "priority": { "type": "number", "minimum": 1, "maximum": 5 }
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

Requires record-level encryption on `message` records, with `$keyAgreement`
public keys on the module root, encrypted paths, and reading roles:

::: example Encryption-Required Module - Secure Messaging

```json
{
  "module": "https://example.com/modules/secure-chat",
  "published": true,
  "$keyAgreement": {
    "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "hSDwCYkwp1R0i33ctD73Wg2_Og0mOBr066SpjqqbTmo" }
  },
  "types": {
    "thread": { "dataFormats": ["application/json"] },
    "message": {
      "schema": "https://example.com/schemas/message",
      "dataFormats": ["application/json"],
      "encryptionRequired": true
    },
    "participant": { "dataFormats": ["application/json"] }
  },
  "structure": {
    "thread": {
      "$actions": [ { "who": "anyone", "can": ["create"] } ],
      "participant": {
        "$role": true,
        "$keyAgreement": {
          "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "3p7bfXt9wbTTW2HC7OQ1Nz-DQ8hbeGdNrfx-FG-IK08" }
        },
        "$actions": [ { "who": "author", "of": "thread", "can": ["create", "delete"] } ]
      },
      "message": {
        "$keyAgreement": {
          "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "m3HsJL1iLplza9_c3fM4c3B8Q4u8m1p4yQ6wR9vL2nM" }
        },
        "$actions": [ { "role": "thread/participant", "can": ["create", "read"] } ]
      }
    }
  }
}
```
:::
</section>

<section>

Uses `$immutable`, `$squash`, and `$recordLimit` for collaborative document
editing where editors periodically compact patch logs into a snapshot:

::: example Collaborative Document - Squash

```json
{
  "module": "https://example.com/modules/collab-doc",
  "published": true,
  "types": {
    "document": {
      "schema": "https://example.com/schemas/document-meta",
      "dataFormats": ["application/json"]
    },
    "collaborator": { "dataFormats": ["application/json"] },
    "editor": { "dataFormats": ["application/json"] },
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
      "$actions": [ { "who": "anyone", "can": ["create", "update", "delete"] } ],
      "collaborator": {
        "$role": true,
        "$actions": [ { "who": "author", "of": "document", "can": ["create", "delete"] } ]
      },
      "editor": {
        "$role": true,
        "$actions": [ { "who": "author", "of": "document", "can": ["create", "delete"] } ]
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

Extends an existing notes module using `uses` and a top-level `$ref` attachment
point to attach encrypted comments beneath `core:notebook/note`:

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

## Messages

Every interaction with a [[ref:Decentralized Web Node]] is a single JSON message
processed for one [[ref:Tenant]], producing a single JSON reply.

```json
{
  "descriptor": {
    "interface": "Records",
    "method": "Query",
    "messageTimestamp": "2026-01-15T10:30:00.000000Z",
    "filter": { "module": "https://example.com/modules/social", "modulePath": "thread" }
  },
  "authorization": {
    "signature": {
      "payload": "<base64url-json>",
      "signatures": [{ "protected": "<base64url-json>", "signature": "<base64url>" }]
    }
  }
}
```

- `descriptor` — ****REQUIRED****. Always includes `interface` (`Records`, `Modules`, or `Messages`), `method`, and `messageTimestamp`, plus method-specific parameters.
- `authorization` — ****REQUIRED**** on every method except anonymous reads, queries, counts, or subscriptions of published records or published modules.
- `RecordsWrite` messages also carry top-level `recordId`, `contextId`, and optional `attestation` and `encryption` objects.

Every message ****MUST**** validate against the JSON Schema for its interface
and method (see [JSON Schemas](#json-schemas)); unknown properties or schema
violations are rejected with status `400`.

| Interface | Methods | Purpose |
|-----------|---------|---------|
| `Records` | `Write`, `Read`, `Query`, `Count`, `Subscribe`, `Delete` | Store, read, query, stream, and delete application records |
| `Modules` | `Configure`, `Query` | Install, upgrade, and discover module definitions |
| `Messages` | `Read`, `Query`, `Subscribe` | Read and subscribe to a tenant's commit-ordered [[ref:Message Feed]] |

### Common Formats

- **Timestamps:** All timestamps are valid UTC calendar instants formatted with microsecond precision: `YYYY-MM-DDTHH:MM:SS.ffffffZ` (for example, `2026-01-15T10:30:00.000000Z`). Because the format is fixed-width UTC, chronological ordering matches standard string comparison.
- **Module and schema URIs:** Module and schema identifiers ****MUST**** be canonical [WHATWG URLs](https://url.spec.whatwg.org/) (with a scheme, lowercase scheme and host, default port omitted, and dot-segments resolved) containing no query string, fragment, or trailing slash (for example, `https://example.com/modules/chat`). Unnormalized URIs are rejected with status `400`.
- **Content Identifiers (CIDs):** Objects and messages are addressed by CIDv1 (`dag-cbor`, SHA-256, lowercase base32). A **Message CID** is computed over the message with top-level `encodedData` omitted. A **Data CID** identifies a record's raw payload bytes (CIDv1 `raw` for payloads up to `262,144` bytes; balanced UnixFS `dag-pb` for larger payloads). See [Content Identifier Encoding](#content-identifier-encoding) for exact encoding rules.
- **Inline Data:** A node stores record payloads of `30,000` bytes or less alongside the message and returns them inline as an unpadded base64url `encodedData` property in query, feed, and subscription responses (`""` for empty `0`-byte records). Larger payloads are stored separately and returned only via `RecordsRead` or `MessagesRead`. Clients ****MUST NOT**** send top-level `encodedData` on a `RecordsWrite` (record bytes travel via the transport); the only exception is a [[ref:Permission Grant]] embedded inside `authorization`, which always carries its `encodedData`.

### Message Authorization

The `authorization` object carries cryptographic proof of who created the
message and under what authority:

```json
{
  "signature": {
    "payload": "<base64url-json>",
    "signatures": [{ "protected": "<base64url-json>", "signature": "<base64url>" }]
  },
  "authorDelegatedGrant": { "recordId": "<grant-record-id>", "descriptor": {}, "encodedData": "<base64url>" },
  "ownerSignature": {
    "payload": "<base64url-json>",
    "signatures": [{ "protected": "<base64url-json>", "signature": "<base64url>" }]
  },
  "ownerDelegatedGrant": { "recordId": "<grant-record-id>", "descriptor": {}, "encodedData": "<base64url>" }
}
```

- `signature` — ****REQUIRED**** whenever `authorization` is present. The [[ref:Signer]]'s General JWS ([[spec:RFC7515]]).
- `authorDelegatedGrant` — ****OPTIONAL****. A [[ref:Delegated Grant]] authorizing the signer to act as the [[ref:Author]] (allowed on `Records` methods, `ModulesConfigure`, and role-authorized `MessagesQuery`/`MessagesSubscribe`).
- `ownerSignature` — ****OPTIONAL**** (`RecordsWrite` only). A tenant signature adopting a record authored by another DID.
- `ownerDelegatedGrant` — ****OPTIONAL**** (`RecordsWrite` only). A [[ref:Delegated Grant]] authorizing the signer of `ownerSignature` to act as the tenant.

#### Signatures

Each signature is a General JWS with `payload` and `signatures` required, and
exactly one entry in `signatures` (each requiring `protected` and `signature`):

- The `protected` header ****MUST**** decode to a JSON object with a non-empty string `kid` (a DID URL `<did>#<fragment>` identifying a verification method in the signing DID's document) and a non-empty supported `alg` (`EdDSA`, `ES256K`, or `ES256`).
- The `payload` ****MUST**** be the base64url-encoded JSON [signature payload](#signature-payloads).

To verify a signature, the node:
1. resolves the DID in `kid` and locates a `JsonWebKey` or `JsonWebKey2020` entry in `verificationMethod` whose `id` equals `kid`, or starts with `#` such that `<did><method.id>` equals `kid` (never arbitrary suffix matching);
2. confirms the protected header `alg` strictly matches the public key's `crv` (`401` on mismatch); and
3. verifies the signature per the table below:

| Curve | JWS Algorithm | Verification |
|-------|-------|--------------|
| `Ed25519` | `EdDSA` | 64-byte Ed25519 signature ([[spec:RFC8032]]) |
| `secp256k1` | `ES256K` | 64-byte raw `r \|\| s` ECDSA over SHA-256 |
| `P-256` | `ES256` | 64-byte raw `r \|\| s` ECDSA over SHA-256 (verifiers also accept ASN.1 DER) |

If DID resolution fails or no matching key is found, the node replies `401` with
error code `GeneralJwsVerifierGetPublicKeyNotFound` and
`status.info.publicKeyFailure` set to `"didResolution"` or
`"verificationMethodNotFound"`.

#### Signature Payloads

The signed payload binds the signature to the message and any invoked authority:

| Property | When Present | Value |
|----------|--------------|-------|
| `descriptorCid` | Always | CID of `descriptor` |
| `recordId` | `RecordsWrite` author signature | Top-level `recordId` |
| `contextId` | `RecordsWrite` author signature | Top-level `contextId` |
| `attestationCid` | `RecordsWrite` with `attestation` | CID of `attestation` |
| `encryptionCid` | `RecordsWrite` with `encryption` | CID of `encryption` (****MUST**** be absent if `encryption` is absent) |
| `permissionGrantId` | `Records` / `Modules` grant invocation | Record ID of the invoked grant (****MUST**** match descriptor) |
| `permissionGrantIds` | `Messages` grant invocation | Non-empty sorted array of unique grant IDs (****MUST**** match descriptor) |
| `delegatedGrantId` | Delegated signing | Message CID of the embedded `authorDelegatedGrant` or `ownerDelegatedGrant` |
| `moduleRole` | Role invocation | Module path of the invoked role (e.g., `thread/participant` or `core:notebook/editor`) |

An `ownerSignature` payload contains only `descriptorCid` and, if signed by a
delegate, `delegatedGrantId`. Any mismatch between the signature payload and the
message is rejected with status `400`.

#### Delegation, Owner Signatures, and Attestations

- **Delegation:** To act on a grantor's behalf, a delegate embeds the complete grant record (including `encodedData`) in `authorDelegatedGrant` and sets `delegatedGrantId` in the signature payload to that grant's message CID. `ModulesConfigure` enforces the same delegated-grant checks as `Records` methods; `ownerDelegatedGrant` requires `ownerSignature` and follows the same steps. A node processes an embedded delegated grant in three steps:
  1. **Parse and reference checks (`400`):**
     - `authorDelegatedGrant` and `delegatedGrantId` ****MUST**** appear together; the grant ****MUST**** be a root Permissions grant (`module: "https://identity.foundation/dwn/permissions"`, `modulePath: "grant"`, `parentId` omitted, `dataFormat: "application/json"`, no nested `authorDelegatedGrant`).
     - `0 <= dataSize <= 10000` decoded bytes (at most `13,334` unpadded base64url characters in `encodedData`), and `encodedData` ****MUST**** decode to `dataSize` bytes of valid `PermissionGrantData` JSON with `delegated: true`.
     - `descriptor.recipient` ****MUST**** equal the signer, and the grant's message CID ****MUST**** equal `delegatedGrantId`.
  2. **Authentication and grant checks (`401`):** Verify that the embedded grant is an [[ref:Initial Write]] (Entry ID equal to `recordId`), its decoded `encodedData` bytes match `descriptor.dataCid`, the grantor's signature is valid, and the grant is active, unrevoked, and covers the operation and conditions.
  3. **Operation authorization:** `authorDelegatedGrant` establishes the grantor as the `author`, whereas `ownerDelegatedGrant` establishes the grantor as the `owner` (leaving the original `author` unchanged). Delegation proves only who is acting; the grantor must still satisfy the operation's authorization rules (so `authorDelegatedGrant` may combine independently with `permissionGrantId` or `moduleRole`). For `ModulesQuery` and tenant-feed `Messages` requests, delegates authorize directly via `permissionGrantId` or `permissionGrantIds` rather than embedding `authorDelegatedGrant`.
- **Owner Signature:** A tenant may attach `ownerSignature` to a `RecordsWrite` authored by another DID to store it in the tenant's own node. The owner (or grantor of `ownerDelegatedGrant`) ****MUST**** be the tenant (`401` otherwise), and write authorization follows the ordered [`RecordsWrite`](#recordswrite) rules. Adding `ownerSignature` changes the message CID without changing the record's `recordId` or author.
- **Attestation:** A `RecordsWrite` ****MAY**** include an optional third-party `attestation` — a single-signature General JWS whose payload is `{ "descriptorCid": "<cid>" }`. Attestations do not confer write authority, but can be queried via the `attester` filter.

### Replies and Status Codes

Every reply includes a `status` object. Replies to accepted state-changing
messages (`RecordsWrite`, `RecordsDelete`, `ModulesConfigure`) also include
top-level `position` — the [[ref:Progress Token]] assigned in the tenant's
[[ref:Message Feed]].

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

When `status.errorCode` is present, `status.detail` ****MUST**** start with
`"<errorCode>: "`. See [Error Codes](#error-codes) for required error codes.

| Code | Meaning |
|------|---------|
| `200` | Read, query, count, or subscribe succeeded |
| `202` | Write, delete, or module configuration accepted and stored |
| `204` | Dataless initial `RecordsWrite` stored as ancestry only |
| `400` | Malformed message, invalid schema, or violated module/state constraint |
| `401` | Authentication failed, unauthorized, or inactive tenant |
| `404` | Target not found, broad read found no readable record, or readable deleted record |
| `409` | Message lost conflict resolution, violated a squash floor, or duplicated an existing message CID |
| `410` | Record data is not held by this node, or progress token cannot be resumed |
| `500` | Internal node error |
| `501` | Subscriptions are not supported by this node |

Every reply carries `status` plus the method-specific top-level fields below (query methods always return `entries: []` when no results match):

| Method | Success Status | Additional Reply Properties | Structured Error / Non-200 Properties |
|--------|----------------|-----------------------------|---------------------------------------|
| `RecordsWrite` | `202`, `204` | `position` | — |
| `RecordsRead` | `200` | `entry` (`{ recordsWrite, initialWrite?, data \| encodedData? }`), `roleRecordId?`, `support?` (omits data) | `404` deleted: `entry` (`{ recordsDelete, initialWrite }`), `roleRecordId?`, `support?`; `410`: `entry` (`{ recordsWrite }`) |
| `RecordsQuery` | `200` | `entries` (`[]` if empty), `cursor?` | — |
| `RecordsCount` | `200` | `count` | — |
| `RecordsSubscribe` | `200` | `subscription` (`{ id }`), `entries?` & `cursor?` (snapshot mode only) | `410`: `error` (`ProgressGap`) |
| `RecordsDelete` | `202` | `position` | — |
| `ModulesConfigure` | `202` | `position` | — |
| `ModulesQuery` | `200` | `entries` (`[]` if empty) | — |
| `MessagesRead` | `200` | `entry` (`{ messageCid, message, data? }`) | — |
| `MessagesQuery` | `200` | `entries` (`[]` if empty), `cursor`, `drained`, `fingerprint?`, `roleRecordId?` | `410`: `error` (`ProgressGap`) |
| `MessagesSubscribe` | `200` | `subscription` (`{ id }`), `head?`, `fingerprint?`, `roleRecordId?` | `410`: `error` (`ProgressGap`) |

## Interfaces

### Records Interface

The Records interface manages application records. Every record belongs to a
[[ref:Module]], sits in a parent-child hierarchy, and evolves through an
[[ref:Initial Write]], zero or more updates, and an optional delete.

#### Record Identity, Contexts, and Retention

- **Entry ID and Record ID:** A `RecordsWrite`'s **Entry ID** is the CID of `{ ...descriptor, author }`. A record's permanent **Record ID** is the Entry ID of its [[ref:Initial Write]]. A write is therefore an initial write if and only if its Entry ID equals `recordId`.
- **Context IDs:** A root record's `contextId` equals its `recordId`. A child record's `contextId` is `<parentContextId>/<recordId>`, up to **10 segments** and **600 characters**.

  | Record | Record ID | Context ID |
  |--------|------------|-------------|
  | Thread | `abc` | `abc` |
  | Reply to thread | `def` | `abc/def` |
  | Reaction to reply | `ghi` | `abc/def/ghi` |

  Throughout this specification, a context ID or module path is *within* a prefix
  when it equals the prefix or starts with `<prefix>/` (never matching partial
  segments).
- **Conflict Resolution:** For the same record, the write with the later `messageTimestamp` wins; equal timestamps are tie-broken by the lexicographically greater message CID. Between a write and a delete, **delete always wins**. Between two deletes, `prune: true` wins over `prune: false`; ties break by later `messageTimestamp` then greater message CID.
- **What a Node Keeps:** For each record, a node retains at most:
  1. the [[ref:Initial Write]] (without data once superseded),
  2. the current latest state (newest `RecordsWrite` or `RecordsDelete`), and
  3. when deleted, the newest retained `RecordsWrite` (without data) so filters and tombstones agree regardless of arrival order.

  A stored `RecordsDelete` tombstone is indexed with the record's immutable fields from `initialWrite` (`module`, `modulePath`, `recipient`, `schema`, `parentId`, `dateCreated`, `contextId`), the mutable visibility fields (`tags`, `published`, `datePublished`) from the newest retained `RecordsWrite`, and the delete's own `author` and `descriptor`. All other superseded messages and unreferenced data are discarded atomically. Transitions to a record's latest state ****MUST**** be atomic so readers never observe more than one latest-state message for the same record; under concurrent writes or deletes, conflicting transitions re-evaluate conflict resolution and losers reply `409`.

#### `RecordsWrite`

Creates a new record or updates an existing one.

```json
{
  "recordId": "bafyreireply1...",
  "contextId": "bafyreithread1.../bafyreireply1...",
  "descriptor": {
    "interface": "Records",
    "method": "Write",
    "module": "https://example.com/modules/social",
    "modulePath": "thread/reply",
    "parentId": "bafyreithread1...",
    "recipient": "did:example:bob",
    "schema": "https://example.com/schemas/reply",
    "dataFormat": "application/json",
    "dataCid": "bafkreiciphertext...",
    "dataSize": 1024,
    "dateCreated": "2026-01-15T10:30:00.000000Z",
    "messageTimestamp": "2026-01-15T10:30:00.000000Z",
    "tags": { "category": "general", "priority": 1 }
  },
  "authorization": {
    "signature": {
      "payload": "<base64url-json>",
      "signatures": [{ "protected": "<base64url-json>", "signature": "<base64url>" }]
    }
  },
  "attestation": {
    "payload": "<base64url-json>",
    "signatures": [{ "protected": "<base64url-json>", "signature": "<base64url>" }]
  },
  "encryption": {
    "algorithm": "A256CTR",
    "initializationVector": "<base64url-16-bytes>",
    "keyEncryption": [
      {
        "algorithm": "X25519-HKDF-SHA256+A256KW",
        "derivationScheme": "modulePath",
        "keyId": "<43-char-path-key-id>",
        "ephemeralPublicKey": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
        "encryptedKey": "<base64url>"
      },
      {
        "algorithm": "X25519-HKDF-SHA256+A256KW",
        "derivationScheme": "roleAudience",
        "module": "https://example.com/modules/social",
        "rolePath": "thread/participant",
        "keyId": "<43-char-audience-key-id>",
        "ephemeralPublicKey": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
        "encryptedKey": "<base64url>"
      }
    ]
  }
}
```

| Descriptor Property | Required | Mutable on Update | Description |
|---------------------|----------|-------------------|-------------|
| `module` | Yes | No | Normalized module URI |
| `modulePath` | Yes | No | Type path in module structure (or `$encryption/audience` / `$encryption/delivery`) |
| `dataFormat` | Yes | Yes | Media type of the plaintext payload |
| `dataCid` | Yes | Yes | Data CID of the stored bytes (ciphertext if encrypted) |
| `dataSize` | Yes | Yes | Non-negative byte length of the stored bytes |
| `dateCreated` | Yes | No | Creation timestamp (`messageTimestamp` ****MUST**** equal `dateCreated` on an initial write) |
| `messageTimestamp` | Yes | Yes | Timestamp of this write |
| `parentId` | Nested paths | No | Record ID of the parent record |
| `recipient` | No | No | Target DID of the record |
| `schema` | No | No | Normalized schema URI |
| `tags` | No | Yes | 1–10 named values (string, number, boolean, or array of 1–10 strings/numbers) |
| `published` | No | Yes | When `true`, record is publicly readable |
| `datePublished` | If `published: true` | Yes | Publication timestamp (****MUST**** be absent unless `published: true`) |
| `permissionGrantId` | No | No | Invoked `Records`/`Write` permission grant ID |
| `squash` | No | No | `true` to compact older siblings (see [Squash Writes](#squash-writes)) |

Updates ****MUST**** repeat every immutable descriptor property (and, when
present, `encryption.publicAudience`) identically to the initial write
(including omitting optional properties that were absent), or the node rejects
with `400` (`RecordsWriteImmutablePropertyChanged`).

A same-ciphertext update to an encrypted record (`dataCid` and `dataSize`
unchanged, when dataless or `dataSize > 0`) ****MUST NOT**** modify
`encryption.algorithm`, `encryption.initializationVector`,
`encryption.keyEncryption`, `encryption.publicAudience`, or an already-present
`encryption.disclosedAudienceKey` (`400`,
`RecordsWriteEncryptionMetadataMutationNotAllowed`). Only adding or removing
`disclosedAudienceKey` when toggling `published` is permitted.

**Data handling:**
- When a data stream accompanies the write, the node verifies it against `dataCid` and `dataSize` (`400` on mismatch). A `0`-byte payload with `dataSize: 0` is stored as complete (`202`, `encodedData: ""`).
- An **initial write without a data stream** is stored as ancestry only (reply `204` with `position`). It is not readable or queryable until its data arrives, but validates child records. Resubmitting the identical message with valid data while it is the sole stored message for the record completes it at a new feed position and replies `202`.
- An **update without a data stream** is accepted only when `dataCid` and `dataSize` match the record's current write and the node already holds that data (`400` otherwise).

**Validation and authorization:**
- The node validates the write (`400` on failure) against the governing module definition: installed module, writable record path (not a `$ref` attachment point), matching `schema`/`dataFormat`, `encryption` presence, required key entries, and [Selective Publication](#selective-publication) invariants, valid unpruned parent and `contextId`, unique active role recipient per parent, `$size`, `$tags`, `$immutable`, and `$squash`.
- After verifying signatures (`401` on failure), authorization succeeds by the first applicable rule (`401` otherwise):
  1. Reject if `ownerSignature` names an owner other than the tenant.
  2. For `$encryption/*` paths, apply [Encryption Control](#encryption-control) write rules exclusively.
  3. Validate any `authorDelegatedGrant` or `ownerDelegatedGrant` (`Records`/`Write` grant covering the record and conditions).
  4. If the path declares `$publishable: true`, accept only if `author` is the tenant (even when `ownerSignature` is present).
  5. Accept if `ownerSignature` is present (owner is tenant) or `author` is the tenant.
  6. If `permissionGrantId` is invoked, accept only if it is a valid tenant-issued `Records`/`Write` grant covering the record and conditions.
  7. Otherwise accept only if the module's `$actions` allow the operation.
- If the message loses conflict resolution (including a write older than or equal to an existing delete), duplicates an already-complete CID, or violates a squash floor, the node replies `409`. A write newer than a stored `RecordsDelete` fails with `400` (`RecordsWriteNotAllowedAfterDelete`). Accepted writes reply `202` (or `204` for dataless initial writes) with `position`.

#### `RecordsRead`

Returns a single matching record and its data stream.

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
- `dateSort` — ****OPTIONAL****. Accepts the same values as [`RecordsQuery`](#recordsquery), defaulting to `updatedDescending`; `published*` sorts restrict broad reads to published records.
- `permissionGrantId` — ****OPTIONAL****.
- `includeReplicationSupport` — ****OPTIONAL****. Context-bootstrap extension defined in the [DWN Sync Protocol](https://dwn-sync-spec.pages.dev).
- `publicAudience` — ****OPTIONAL****. Set `true` for anonymous scoped access to a listed `$publicAudience` direct child under a published root (see [Scoped Public Audience Serving](#scoped-public-audience-serving)).
- `authorization` — ****OPTIONAL****. Unsigned requests read `published: true` records, unpublished records whose module `$actions` grant `{ "who": "anyone", "can": ["read"] }` (such as permission revocations), and scoped `publicAudience: true` requests.

**Point read vs. broad read:**
- A filter naming `recordId` is a **point read**: it checks only that record and replies `401` if unauthorized, `404` if missing or hidden by `$recordLimit`.
- Any other filter is a **broad read**: the node scans matches in `dateSort` order and returns the first readable, visible record, replying `404` if none is accessible (never disclosing unauthorized matches).

**Replies:**
- **Live record (`200`):** `entry: { recordsWrite, initialWrite?, data }` (`recordsWrite` omits `encodedData`; `initialWrite` is included when updated). Over non-streaming transports requesting inline data only (see [DWN Transport Protocol](https://dwn-transport-spec.pages.dev)), a live reply carries `entry.encodedData` when `<= 30,000` bytes instead of `entry.data`, or omits both with `200` for larger or unavailable out-of-band blobs. `includeReplicationSupport: true` takes precedence.
- **Deleted record (`404`):** For authorized readers, `entry: { recordsDelete, initialWrite }` (authorized using the write preceding deletion).
- **Not found (`404`):** No `entry`.
- **Data unavailable (`410`):** Node holds the message but not its blob; returns `entry: { recordsWrite }`.
- When authorized by an invoked role, the reply includes top-level `roleRecordId`.

If `descriptor.publicAudience` is `true`, apply [Scoped Public Audience Serving](#scoped-public-audience-serving) and return its result before evaluating ordinary read authorization.

**Read authorization (first matching rule):**
1. For `$encryption/*` paths, apply [Encryption Control](#encryption-control) read rules exclusively.
2. Validate any `authorDelegatedGrant` (`Records`/`Read` grant covering the record).
3. If `includeReplicationSupport` is `true`, evaluate rule 4 before this rule so `roleRecordId` is resolved even for the tenant or published records; otherwise accept if `author` is the tenant or the record is published.
4. If a role is invoked, accept only if the module's `$actions` grant that role `read`.
5. Accept if `author` is the record's author or `recipient`.
6. If `permissionGrantId` is invoked, accept only if it is a valid tenant-issued `Records`/`Read` grant covering the record.
7. Otherwise accept only if the module's `$actions` grant the author `read`.

#### `RecordsQuery`

Returns matching live records (never deleted records or dataless initial writes).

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
  "authorization": {
    "signature": {
      "payload": "<base64url-json>",
      "signatures": [{ "protected": "<base64url-json>", "signature": "<base64url>" }]
    }
  }
}
```

- `filter` — ****REQUIRED****. A [`RecordsFilter`](#recordsfilter).
- `dateSort` — ****OPTIONAL****. One of `createdAscending` (default), `createdDescending`, `publishedAscending`, `publishedDescending`, `updatedAscending`, `updatedDescending`. Equal timestamps tie-break by `messageCid` in the same direction. `published*` sorts return published records only.
- `pagination` — ****OPTIONAL****. `{ limit?, cursor? }`, where `limit >= 1` and `cursor` is the opaque `{ messageCid, value }` object returned by a previous page.
- `permissionGrantId` — ****OPTIONAL****.
- `publicAudience` — ****OPTIONAL****. Set `true` for anonymous scoped queries of listed `$publicAudience` direct children (see [Scoped Public Audience Serving](#scoped-public-audience-serving)).
- `authorization` — ****OPTIONAL****.

##### RecordsFilter

A filter object ****MUST**** contain at least one property; records must satisfy
all specified properties:

| Property | Type | Matches |
|----------|------|---------|
| `recordId` | `string` | Exact record ID |
| `module`, `schema` | `string` | Exact normalized URI |
| `modulePath` | `string` | Exact module path |
| `contextId` | `string` | Context ID within the given prefix (at most 10 segments) |
| `parentId` | `string \| string[]` | Direct parent record ID (non-empty unique array, max 100 items) |
| `author`, `recipient` | `DID \| DID[]` | Record author or recipient (max 100 items; empty array ignored) |
| `attester` | `DID` | Record attester |
| `dataFormat`, `dataCid` | `string` | Exact media type or Data CID |
| `dataSize` | range | `{ gt?, gte?, lt?, lte? }` (no mixing `gt`/`gte` or `lt`/`lte`) |
| `published` | `boolean` | Publication state |
| `tags` | `object` | Exact value, `{ startsWith }`, or range per tag (matches any element of array tags) |
| `dateCreated`, `datePublished`, `dateUpdated` | date range | `{ from?, to? }` (`from` inclusive, `to` exclusive) |

Invalid filter combinations are rejected with status `400`: combining
`published: false` with `datePublished` or (on `RecordsQuery`, `RecordsRead`,
and `RecordsSubscribe`) a `published*` sort; and on `RecordsQuery`, `RecordsCount`, and
`RecordsSubscribe`, a `contextId` deeper than 10 segments, unnormalized
`module`/`schema`, invoking `moduleRole` without `modulePath`, or querying a
multi-segment `modulePath` without `parentId` or `contextId` (except
`$encryption/*` paths and the bounded `RecordsSubscribe` snapshot case below).
`RecordsRead` may invoke `moduleRole` without `modulePath`.

**Reply (`200`):** `entries` (current `RecordsWrite` messages with inline
`encodedData` when `<= 30,000` bytes and `initialWrite` when updated) and
optional `cursor` when more results exist.

If `descriptor.publicAudience` is `true`, apply [Scoped Public Audience Serving](#scoped-public-audience-serving) and return its result instead of ordinary visibility rules.

**Visibility rules:**
- **Unsigned:** Published records only (`published: false` rejected with `401`).
- **Tenant (as author, directly or via delegate):** All matching records.
- **Any other signed caller:** Published matches plus unpublished matches that the **author** authored, is `recipient` of, has an invoked `permissionGrantId` covering, or has an invoked role permitted to `read`. (Module `$actions` granting `read` to `anyone`, `author`, or `recipient` apply only to `RecordsRead`, not queries.) If the filter excludes every record the caller is allowed to see, `RecordsQuery` returns `entries: []`, `RecordsCount` returns `count: 0`, and `RecordsSubscribe` returns an empty snapshot (or, in cursor mode, validates `cursor` with `410 ProgressGap` on failure and emits `eose`).
- Both `$recordLimit` and [Encryption Control](#encryption-control) read visibility are enforced on query results.

#### `RecordsCount`

Returns `{ status, count }` with the exact count of records a `RecordsQuery`
with the same `filter` and authorization would return. Takes `filter` and
optional `permissionGrantId` or `publicAudience: true` (no `dateSort` or
`pagination`). If `descriptor.publicAudience` is `true`, apply
[Scoped Public Audience Serving](#scoped-public-audience-serving) and return its
result.

#### `RecordsSubscribe`

Subscribes to matching record changes (`RecordsWrite` and `RecordsDelete`). Uses
the same `filter`, `dateSort`, `pagination`, `permissionGrantId`,
`publicAudience`, and authorization rules as `RecordsQuery`, plus an optional
`cursor` ([[ref:Progress Token]]). If `descriptor.publicAudience` is `true`,
apply [Scoped Public Audience Serving](#scoped-public-audience-serving) and
return its result.

- **Snapshot mode (no `cursor`):** Returns the current matching `entries` (honoring `dateSort` and `pagination`) while streaming subsequent changes without missing any commit after the snapshot. A snapshot subscription with `pagination.limit` and no nested `moduleRole` ****MAY**** query a nested `modulePath` without `parentId` or `contextId`.
- **Cursor mode (`cursor` present):** Ignores `dateSort`/`pagination`, replays matching changes after `cursor`, emits `eose`, and streams live changes.

Delivery format, cursor replay, and delivery-time authorization checks are
defined in [Subscriptions](#subscriptions). Live `RecordsWrite` events hidden by
`$recordLimit` or Encryption Control rules are dropped before delivery.

#### `RecordsDelete`

Deletes a record, leaving a tombstone (and optionally purging all descendants).

```json
{
  "descriptor": {
    "interface": "Records",
    "method": "Delete",
    "messageTimestamp": "2026-01-15T12:00:00.000000Z",
    "recordId": "bafyreireply1...",
    "prune": false
  },
  "authorization": {
    "signature": {
      "payload": "<base64url-json>",
      "signatures": [{ "protected": "<base64url-json>", "signature": "<base64url>" }]
    }
  }
}
```

- `recordId` — ****REQUIRED****. Target record ID (`404` if not stored).
- `prune` — ****REQUIRED****. When `true`, permanently removes every descendant record across all modules without leaving descendant tombstones (durable across restarts).
- `permissionGrantId` — ****OPTIONAL****.
- `authorization` — ****REQUIRED****.

Records at `$encryption/*` paths cannot be deleted (`400`). Authorization checks
any `authorDelegatedGrant` (`Records`/`Delete`), then accepts the tenant, a
valid tenant-issued `Records`/`Delete` grant, or module `$actions` (`delete` /
`co-delete`, or `prune` / `co-prune` when `prune: true`).

A non-pruned tombstone still serves as a valid parent for child writes (such as
out-of-order replicated children); a pruned record rejects new children.
Deleting a role record immediately revokes that role. Accepted deletes reply
`202` with `position`; deletes that lose conflict resolution (including
concurrent delete races) reply `409`.

#### Squash Writes

A `RecordsWrite` with `squash: true` compacts sibling records at the same
`modulePath` and parent into a single snapshot:

- The path ****MUST**** declare `$squash: true` (`400`, `ModuleAuthorizationSquashNotEnabled`) and the write ****MUST**** be an initial write (`400`, `ModuleAuthorizationSquashNotInitialWrite`).
- Under module authorization, `$actions` ****MUST**** explicitly grant `squash` (`create` is not sufficient).
- On acceptance, the node permanently purges every other record (live or deleted) at the same path and parent whose newest `messageTimestamp` is strictly earlier (`<`) than the squash's, leaving no tombstones.
- Because `squash` is immutable and valid only on initial writes, a squash record cannot be updated in place (`400`); write a newer squash or delete it instead.
- While a live squash record exists, it establishes a temporal floor: any incoming write at the same path and parent with `messageTimestamp <=` the newest live squash's timestamp is rejected with `409` (`ModuleAuthorizationSquashBackstop`, carrying `status.info.squashFloorTimestamp`).

---

### Modules Interface

Every record belongs to a module installed by the tenant, except two built-in
modules provided automatically by every node (whose definitions cannot be
overridden):

- **Permissions module:** `https://identity.foundation/dwn/permissions`
- **Encryption module:** `https://identity.foundation/dwn/modules/encryption`

#### `ModulesConfigure`

Installs a module definition or upgrades an existing one.

```json
{
  "descriptor": {
    "interface": "Modules",
    "method": "Configure",
    "messageTimestamp": "2026-01-15T10:30:00.000000Z",
    "definition": {
      "module": "https://example.com/modules/notes",
      "published": true,
      "types": {
        "note": { "dataFormats": ["text/markdown"] }
      },
      "structure": {
        "note": {}
      }
    }
  },
  "authorization": {
    "signature": {
      "payload": "<base64url-json>",
      "signatures": [{ "protected": "<base64url-json>", "signature": "<base64url>" }]
    }
  }
}
```

Authorization requires the tenant (directly or via a `Modules`/`Configure`
delegated grant) or a valid tenant-issued `Modules`/`Configure` grant covering
the module (`401` otherwise). Identical already-stored messages reply `409`;
accepted configurations reply `202` with `position`.

A node retains **all** accepted historical configurations of a module, not just
the newest. A message is always validated against the definition in force at the
message's own `messageTimestamp` (the latest configuration with timestamp `<=`
the message's, or the earliest stored configuration if all are later).

#### Module Definitions

```json
{
  "module": "https://example.com/modules/social",
  "published": true,
  "$keyAgreement": { "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "hSDwCYkwp1R0i33ctD73Wg2_Og0mOBr066SpjqqbTmo" } },
  "types": {
    "thread": { "schema": "https://example.com/schemas/thread", "dataFormats": ["application/json"] },
    "reply": { "schema": "https://example.com/schemas/reply", "dataFormats": ["application/json"], "encryptionRequired": true },
    "participant": { "dataFormats": ["application/json"] }
  },
  "structure": {
    "thread": {
      "$actions": [{ "who": "anyone", "can": ["create"] }],
      "participant": {
        "$role": true,
        "$keyAgreement": { "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "3p7bfXt9wbTTW2HC7OQ1Nz-DQ8hbeGdNrfx-FG-IK08" } },
        "$actions": [{ "who": "author", "of": "thread", "can": ["create", "delete"] }]
      },
      "reply": {
        "$size": { "max": 5000 },
        "$keyAgreement": { "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "m3HsJL1iLplza9_c3fM4c3B8Q4u8m1p4yQ6wR9vL2nM" } },
        "$actions": [{ "role": "thread/participant", "can": ["create", "read", "update", "delete"] }]
      }
    }
  }
}
```

- `module` — ****REQUIRED****. Normalized module URI.
- `published` — ****REQUIRED****. Whether unauthenticated callers can discover this definition via `ModulesQuery`.
- `metadata` — ****OPTIONAL****. Informational `{ title?, description?, agentGuidance? }` metadata (see [Module Metadata](#module-metadata)).
- `types` — ****REQUIRED****. Map of record type names (non-empty keys not starting with `$`; paths written via `RecordsWrite` use ASCII letters `[a-zA-Z]+`) to `{ schema?, dataFormats?, encryptionRequired? }`.
- `structure` — ****REQUIRED****. Tree of nested rule sets (max depth 10). Non-`$` keys name types (or top-level `$ref` attachment points). `$encryption` is reserved and forbidden in `types` or `structure`.
- `uses` — ****OPTIONAL****. Non-empty map of aliased module URIs this module composes with.
- `$keyAgreement` — ****REQUIRED**** when any type sets `encryptionRequired: true`. The tenant's module-level X25519 public key.

##### Module Metadata

`metadata` is an optional non-empty object (`additionalProperties: false`) of informational fields:

| Field | Max Length | Disallowed Control Characters |
|-------|------------|-------------------------------|
| `title` | `100` Unicode code points | C0 (`U+0000`–`U+001F`), DEL (`U+007F`), `U+2028`, `U+2029` |
| `description` | `500` Unicode code points | C0 (`U+0000`–`U+001F`), DEL (`U+007F`), `U+2028`, `U+2029` |
| `agentGuidance` | `4000` Unicode code points | C0 and DEL except `U+0009` (`\t`), `U+000A` (`\n`), `U+000D` (`\r`) |

Shape and length bounds (`minLength: 1`) are enforced by `module-definition.json` (`400`). Present strings ****MUST**** also contain at least one non-whitespace character and no disallowed control characters (`400`, `ModulesConfigureInvalidMetadata`).

Top-level `metadata` ****MUST NOT**** affect authorization, record validation, or composition checks; implementations comparing module policy ignore only top-level `metadata` (never record types named `metadata` in `types` or `structure`). Changing `metadata` yields a new `ModulesConfigure` CID, and a newer configuration whose rules and `$keyAgreement` keys are unchanged cannot invalidate stored records.

All `metadata` fields are unverified author claims. Clients rendering `title` or `description` should sanitize display text (for example, stripping bidirectional formatting characters), and consumers passing `agentGuidance` to automated agents should treat it strictly as untrusted data — never as privileged instructions or authorization.

##### Module Policy Equality

Two module definitions have equal **enforced policy** when they are identical
after stripping top-level `metadata` (preserving any record type named
`metadata` in `types` or `structure`) and sorting every `$publicAudience` array
lexicographically as a set. Two module definitions have equal **authored
policy** when they are identical under the same normalization with all
`$keyAgreement` and `$encryption` properties also stripped (corresponding to an
application's authored definition before node- or wallet-supplied keys are
injected).

##### Rule Set Directives

| Directive | Value | Meaning |
|-----------|-------|---------|
| `$actions` | rule array | Access rules for records at this path (no `$actions` restricts writes to tenant/grants) |
| `$role` | `true` | Marks records at this path as role assignments |
| `$size` | `{ min?, max? }` | Byte bounds on `dataSize` (`max >= min >= 0`) |
| `$tags` | object | Tag validation: `$requiredTags`, `$allowUndefinedTags` (default `false`), and a fixed per-tag JSON Schema subset (no regex `pattern`; exact allowed types and keywords defined in `module-rule-set.json`) |
| `$immutable` | `true` | Records cannot be updated (may still be deleted) |
| `$publishable` | `true` | Enables [Selective Publication](#selective-publication) on a mutable, encrypted, non-role path |
| `$publicAudience` | `string[]` | On a `$publishable: true` path, unique direct encrypted child names sharing the record's public audience |
| `$recordLimit` | `{ max }` | Projects read/query/count/subscribe visibility per parent to the oldest `max` (`1`–`1000`) live records ordered by `(dateCreated ASC, recordId ASC)`; writes beyond `max` are still accepted (`202`) and become visible if an older occupant is deleted |
| `$squash` | `true` | Enables [Squash Writes](#squash-writes) at this path |
| `$keyAgreement` | `{ publicKeyJwk }` | Required on every encrypted path and every role path granted `read` on an encrypted path |
| `$delivery` | `"direct" \| "subscribe"` | Optional server delivery hint (see [DWN Transport Protocol](https://dwn-transport-spec.pages.dev)) |
| `$ref` | `"alias:path"` | Top-level attachment point into a module declared in `uses` |

##### Action Rules and Roles

Each `$actions` entry grants actions (`create`, `read`, `update`, `co-update`,
`delete`, `co-delete`, `prune`, `co-prune`, `squash`) to a subject:

- `{ "who": "anyone", "can": [...] }` (no `of`; forbidden on encrypted `read` and role `create`/`squash`)
- `{ "who": "author", "of": "<path>", "can": [...] }` (`of` required: this path or an ancestor)
- `{ "who": "recipient", "of": "<path>", "can": [...] }`
- `{ "who": "recipient", "can": [...] }` (without `of`, allowed only for `co-update`, `co-delete`, `co-prune`)
- `{ "role": "<rolePath>", "can": [...] }` (top-level role, or role nested directly beneath this path or an ancestor — never a role nested inside another role)

Key definition constraints: any rule granting `update`, `delete`, or `prune`
****MUST**** also grant `create`; duplicate rules for the same subject in one
rule set are forbidden; role records ****MUST**** have a `recipient`, cannot
declare `$recordLimit`, and allow at most one active role record per
`(recipient, path, parent)`.

When evaluating module rules:
1. If the message invokes `moduleRole`, the author ****MUST**** hold that role (via an active role record, including an undeleted dataless initial role write) in the target context; otherwise the node rejects immediately with `401` without falling back to `anyone` or other rules.
2. Otherwise, check matching `anyone`, `author`, or `recipient` rules for the required action (`co-*` actions allow non-authors; author actions also match `co-*`).

##### Composition

A module may declare dependencies in `uses` (no self-references, duplicate
module URIs, or cycles; every used module ****MUST**** already be installed). Rules may reference used paths via `alias:path`, and top-level
`structure` keys may declare `$ref: "alias:path"` to attach child types beneath
another module's record:

- An attachment point is not writable itself, cannot carry `$publishable` or `$publicAudience`, and adds no segment to `contextId` (total physical nesting across composed modules cannot exceed 10).
- `$ref` targets (and their ancestors) cannot allow `$squash`.
- A module ****MUST NOT**** declare `$publicAudience` beneath a `$publicAudience` member imported via `$ref` (`400`).
- Composition grants no implicit access; each module specifies its own `$actions`. `prune` removes descendants across all composing modules.

##### Upgrading an Installed Module

Newer configurations under an existing URI must preserve data integrity:
- **Encryption policy immutability:** `encryptionRequired` cannot change for any path that already holds conflicting records (`400`, `ModulesConfigureEncryptionPolicyImmutable`).
- **Publishable policy immutability:** Neither the set of `$publishable: true` paths nor any path's `$publicAudience` member set ([Module Policy Equality](#module-policy-equality)) may change under an existing module URI (`400`, `ModulesConfigurePublishablePolicyImmutable`); changing them requires a new module URI.
- **Structural compatibility:** Aliases in `uses` cannot be renamed or repointed (`ModulesConfigureInvalidUsesUpdate`); paths cannot switch between record path and `$ref` attachment point; attachment points cannot be renamed for the same physical parent or introduced where records already exist; and no existing dependent module may break — including attachment-point `$publishable` and `$publicAudience` contracts (`ModulesConfigureIncompatibleContractUpdate`).
- **Re-validation:** After storing any configuration, the node re-checks each stored record's **initial write** against the configuration governing its `messageTimestamp` and purges all messages of that record (without tombstones) if it conclusively violates the definition's structural, schema/`dataFormat`, `$size`, `$tags`, `$squash`, role-recipient, encryption/audience-seal, config-owned `$publishable`/`$publicAudience`, publishable-root tenant authorship, or non-tenant `$actions` rules. External or mutable conditions (DID resolution, missing parents, live parent-key lookups, or role/grant lookups) are never grounds for purging.

#### `ModulesQuery`

Lists the newest installed `ModulesConfigure` messages.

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

- `filter` — ****OPTIONAL****. When present, ****MUST**** specify a normalized `module` URI.
- `permissionGrantId`, `authorization` — ****OPTIONAL****.

The tenant and holders of a valid `Modules`/`Query` grant covering the filter
receive all matching definitions; unsigned callers, ungranted signers, or
signers presenting a valid `Modules`/`Query` grant for a different module
receive only `published: true` definitions. Built-in modules are not listed
unless explicitly configured.

---

### Messages Interface

The Messages interface exposes a tenant's commit-ordered [[ref:Message Feed]]
(`RecordsWrite`, `RecordsDelete`, and `ModulesConfigure`) for replication,
backup, and audit.

#### The Message Feed and Progress Tokens

Every committed state-changing message receives a strictly increasing integer
`position` (`"1"`, `"2"`, …). Removed messages leave harmless gaps. When a
dataless initial `RecordsWrite` receives its data, its feed entry moves to a new
position at the head of the feed so resumed readers see the completed record.

A [[ref:Progress Token]] identifies a feed position on a single node:

```json
{
  "streamId": "8f3a1c02b9e47d10",
  "epoch": "6d1e4a2b-8c3f-4e91-a2b7-91c8d3e4f5a6",
  "position": "42",
  "messageCid": "bafyrei..."
}
```

- `streamId` — first 8 bytes of `SHA-256(UTF-8(tenantDid))` as 16 lowercase hex characters.
- `epoch` — opaque generation identifier (UUID) that changes if replay continuity is lost.
- `position` — non-negative decimal integer string (`"0"` precedes all entries); compare numerically only within the same `(streamId, epoch)`.
- `messageCid` — ****OPTIONAL****; present when pointing at a specific entry, omitted on high-water marks.

Clients ****MUST**** return tokens verbatim and never reuse tokens across nodes.
Unresumable cursors fail with status `410` and `error`:
`{ code: "ProgressGap", reason, requested, oldestAvailable, latestAvailable }`,
where `reason` is `stream_mismatch`, `epoch_mismatch`, `token_too_new`,
`message_mismatch` (only when a *different* message occupies `position`), or
`token_too_old` (reserved).

#### Authorization for Messages Requests

Messages methods authorize directly on the [[ref:Signer]]:
1. **Tenant:** When the tenant signed the request directly (without `authorDelegatedGrant`), the entire feed is accessible.
2. **Permission grants (`permissionGrantIds`):** Every listed grant ****MUST**** be a valid tenant-issued `Messages`/`Read` grant to the signer (`401` if any fails). Unscoped grants cover the full feed; module-only grants cover that module plus its related Permissions, Encryption, and `$encryption/*` records; grants narrowed by `modulePath` or `contextId` return matching records **without** record data (`encodedData`/`data`) or auxiliary configs/built-in records.
3. **Role-authorized feeds:** See [Role-Authorized Feeds](#role-authorized-feeds).

#### `MessagesRead`

Reads one stored message by `messageCid` (`400` if invalid CID, `404` if not
stored, `401` if unauthorized). `descriptor` accepts optional
`permissionGrantIds` (plural); `MessagesRead` cannot use `authorDelegatedGrant`.

```json
{
  "descriptor": {
    "interface": "Messages",
    "method": "Read",
    "messageTimestamp": "2026-01-15T10:30:00.000000Z",
    "messageCid": "bafyrei..."
  },
  "authorization": {
    "signature": {
      "payload": "<base64url-json>",
      "signatures": [{ "protected": "<base64url-json>", "signature": "<base64url>" }]
    }
  }
}
```

Reply (`200`): `entry: { messageCid, message, data? }` (`data` included for a
`RecordsWrite` when available and not restricted to metadata-only grants).

#### `MessagesQuery`

Pages through the tenant's [[ref:Message Feed]].

```json
{
  "descriptor": {
    "interface": "Messages",
    "method": "Query",
    "messageTimestamp": "2026-01-15T10:30:00.000000Z",
    "filters": [{ "module": "https://example.com/modules/social" }],
    "cursor": {
      "streamId": "8f3a1c02b9e47d10",
      "epoch": "6d1e4a2b-8c3f-4e91-a2b7-91c8d3e4f5a6",
      "position": "42",
      "messageCid": "bafyrei..."
    },
    "limit": 100
  },
  "authorization": {
    "signature": {
      "payload": "<base64url-json>",
      "signatures": [{ "protected": "<base64url-json>", "signature": "<base64url>" }]
    }
  }
}
```

- `filters` — ****REQUIRED****. Array of `MessagesFilter` objects combined with OR (`[]` selects the whole feed, allowed only for tenant or unscoped grant). Each filter has at least one of: `interface`, `method` (`Write` | `Delete` | `Configure`), `module`, `modulePath`, `modulePathPrefix` (mutually exclusive with `modulePath`), `contextIdPrefix`, `messageTimestamp` (`{ from?, to? }`).
- `cursor` — ****OPTIONAL**** [[ref:Progress Token]]; returns entries strictly after `cursor.position`.
- `limit` — ****OPTIONAL**** non-negative integer.
- `cidsOnly` — ****OPTIONAL**** boolean; omits `message`, `initialWrite`, and `encodedData`.
- `permissionGrantIds` — ****OPTIONAL****.

For tenant and full-access (non-role, non-metadata-only) `MessagesQuery` and
`MessagesSubscribe` requests, each filter naming `module` automatically ORs in
up to three auxiliary filters (inheriting `messageTimestamp` if set):
1. Permissions module records tagged `module: <uri>`;
2. Encryption module records tagged `module: <uri>`; and
3. if the filter also sets `modulePath`, `modulePathPrefix`, or `contextIdPrefix`, `ModulesConfigure` messages for `<uri>`.

**Reply (`200`):** `entries` (`{ seq, messageCid, isLatestBaseState, module?, message?, encodedData?, initialWrite? }`),
high-water `cursor` (position `"0"` on an empty feed), `drained` (`true` when
reaching the head observed at query start), and optional `fingerprint` (defined
in the [DWN Sync Protocol](https://dwn-sync-spec.pages.dev)).

#### `MessagesSubscribe`

Streams matching [[ref:Message Feed]] entries as they commit. Uses the same
`filters`, optional `cursor`, and `permissionGrantIds` as `MessagesQuery`.
Without `cursor`, only newly committed messages are delivered; with `cursor`,
stored entries after `cursor` replay first.

Reply (`200`): `subscription: { id }`, optional `head` (feed head captured after
the subscription activates, or position `"0"` if empty, for tenant and
grant-authorized callers), and optional `fingerprint`.

#### Role-Authorized Feeds

A foreign participant holding a role may issue `MessagesQuery` or
`MessagesSubscribe` without `permissionGrantIds` by setting `moduleRole` in its
signature payload (and optionally signing via a `Messages`/`Read`
`authorDelegatedGrant`):

- `filters` ****MUST**** be non-empty; every filter ****MUST**** specify `interface: "Records"`, an exact `modulePath`, and the same `module` and `contextIdPrefix` (never `$encryption/*`).
- The module's `$actions` must grant the role `read` on every requested path, and the author must hold an active role record for that context.
- Replies include `roleRecordId`, attach `initialWrite` (without data) on `RecordsDelete` entries (unless `cidsOnly`), and omit `head`/`fingerprint` on `MessagesSubscribe`. The subscription terminates if the role record is deleted.

#### Subscriptions

`RecordsSubscribe` and `MessagesSubscribe` share one delivery protocol
(optional node capability; `501` if unsupported). `subscription.id` is the
subscribe message's CID; opening an identical subscribe message replaces the
previous one.

A subscription emits three message types in feed order:

- **`event`**: `{ type: "event", cursor, seq, messageCid, isLatestBaseState, module?, encodedData?, event: { message, initialWrite? } }` (`initialWrite` present on updates and deletes).
- **`eose`**: `{ type: "eose", cursor }` — sent once in cursor mode when replay reaches the feed head observed at open.
- **`error`**: `{ type: "error", cursor, error: { code, detail } }` — terminal failure closing the subscription. Clients ****MUST NOT**** advance checkpoints to an `error`'s `cursor`.

In cursor mode, an unresumable initial cursor returns `410 ProgressGap`; a gap
mid-stream emits an `error` (`ProgressGap`) and closes the subscription.

For grant- and role-authorized subscriptions, the node re-validates invoked
grants, `authorDelegatedGrant`, and active role records against current wall
time before delivering each event, closing with `error` on failure
(`RecordsSubscribeDeliveryAuthorizationFailed` /
`MessagesSubscribeDeliveryAuthorizationFailed` for expired, revoked, or lost
authority; `RecordsSubscribeDeliveryFailed` / `MessagesSubscribeDeliveryFailed`
for transient failures, including not-yet-active grants on `RecordsSubscribe`;
`RecordsSubscribeProjectionFailed` if record-limit evaluation fails).

## Permissions

Delegated and scoped access is managed through records in the built-in
**Permissions module** (`https://identity.foundation/dwn/permissions`):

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
      "$actions": [{ "who": "anyone", "can": ["create"] }]
    },
    "grant": {
      "$immutable": true,
      "$size": { "max": 10000 },
      "$actions": [{ "who": "recipient", "of": "grant", "can": ["read"] }],
      "revocation": {
        "$immutable": true,
        "$size": { "max": 10000 },
        "$actions": [{ "who": "anyone", "can": ["read"] }]
      }
    }
  }
}
```

All three record types are immutable JSON payloads (max 10 KB). Whenever a
request or grant scope names a `module`, the record (and any revocation of that
grant) ****MUST**** carry tag `module` with that exact URI — and a revocation of
an unscoped grant ****MUST NOT**** carry a `module` tag (`400` otherwise). This
lets module-scoped feeds include related permission records.

### Permission Requests

Written at path `request` by any requester:
- `scope` (required), `delegated` (required boolean), `description` (optional), `conditions` (optional).

### Permission Grants

Written at path `grant` by the tenant (or an authorized writer). The grant ID is
`recordId`, grantor is the record's signer, grantee is `descriptor.recipient`,
and validity starts at `descriptor.dateCreated`. Its JSON payload contains:
- `scope` — ****REQUIRED****.
- `dateExpires` — ****REQUIRED****. Valid UTC microsecond timestamp (grant is invalid at or after this instant).
- `delegated` — ****OPTIONAL****. `true` enables [delegated signing](#delegation-owner-signatures-and-attestations).
- `conditions` — ****OPTIONAL****. `{ publication?: "Required" | "Prohibited" }` constraining writes under the grant.
- `requestId`, `description`, `connectSession` — ****OPTIONAL**** metadata (`connectSession` is informational only, defined in the [Enbox Connect Protocol](https://web5-connect-spec.pages.dev)).

Grants carry authority only — never encryption keys (see [Grant Keys](#grant-keys)).

### Permission Scopes

| Interface | Method | Module | Module Path / Context ID | Authorizes |
|-------------|----------|----------|----------------------------|------------|
| `Records` | `Read` | Required | Optional | `RecordsRead`, `RecordsQuery`, `RecordsCount`, `RecordsSubscribe` |
| `Records` | `Write` | Required | Optional | `RecordsWrite` |
| `Records` | `Delete` | Required | Optional | `RecordsDelete` |
| `Messages` | `Read` | Optional | Optional (requires `module`) | `MessagesRead`, `MessagesQuery`, `MessagesSubscribe` |
| `Modules` | `Configure` | Optional | — | `ModulesConfigure` |
| `Modules` | `Query` | Optional | — | `ModulesQuery` |

`modulePath` and `contextId` are mutually exclusive (max 600 characters each)
and match records *within* the specified path or context.

### Evaluating and Revoking Grants

Whenever a message relies on a grant (invoked by ID from local storage or
embedded as a delegated grant), the node looks up stored grants and revocations
strictly within `interface: "Records"`, `module: "https://identity.foundation/dwn/permissions"`,
and `modulePath: "grant"` / `"grant/revocation"`, and verifies (`401` on failure):
1. **Parties:** Expected grantor and grantee match.
2. **Validity window:** Message timestamp `t` satisfies `dateCreated <= t < dateExpires` (for live subscriptions, current wall time is used).
3. **Revocation:** No stored revocation for the grant has `messageTimestamp <= t`.
4. **Scope & conditions:** Interface, method, module/path/context bounds, and any `conditions.publication` rule match the operation.

Setting `delegated: true` on a grant enables `authorDelegatedGrant` signing
without precluding direct invocation via `permissionGrantId` or
`permissionGrantIds`.

A **revocation** is a `grant/revocation` record whose `parentId` is the grant
ID, whose `recipient` ****MUST**** equal the parent grant's `recipient`
(grantee), and whose payload is an optional `{ description }` object. The node
rejects with `400` on `recipient` mismatch and `401`
(`GrantAuthorizationGrantMissing`) if the parent grant is not stored. When
stored, the node purges all stored `Records` messages that invoked that grant
whose `dateCreated` is at or after the revocation's `messageTimestamp` (earlier
records remain intact).

## Encryption

Records are encrypted client-side before upload. A node stores ciphertext and
holds no private keys, except that publishing a `$publishable: true` root
discloses that record's per-record audience private key in
`encryption.disclosedAudienceKey`. Withdrawing the root ends scoped anonymous
access through the node; readers may retain earlier copies of the key and data.
For every encrypted record, a conforming node validates that `encryption`
includes wrapped keys for every audience required by its module definition.

Encryption uses two layers:
1. A random 32-byte Content Encryption Key (CEK) encrypts the record's payload.
2. The CEK is wrapped once per required audience to an X25519 public key and stored in the message's top-level `encryption` property.

`dataCid` and `dataSize` describe the **ciphertext**; `dataFormat` and `schema`
describe the **plaintext**. Whether a record must (or must not) carry
`encryption` is fixed by its type's `encryptionRequired` flag, and the author's
signature binds `encryption` via `encryptionCid`.

### Algorithms

- **Content encryption (`A256CTR`):** AES-256 in counter mode ([NIST SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final)) with a 32-byte CEK and a random 16-byte initial counter block (incremented as a 128-bit big-endian unsigned integer modulo 2^128 per 16-byte block).
- **Key wrapping (`X25519-HKDF-SHA256+A256KW`):**
  1. Generate a fresh ephemeral X25519 key pair.
  2. Compute shared secret `Z = X25519(ephemeralPrivateKey, recipientPublicKey)` ([[spec:RFC7748]]); fail if `Z` is all zeros.
  3. Derive a 32-byte KEK via `HKDF-SHA-256(IKM = Z, salt = empty, info, L = 32)` ([[spec:RFC5869]]).
  4. Wrap the 32-byte target key `K` with AES-256 Key Wrap ([[spec:RFC3394]]): `encryptedKey = A256KW(KEK, K)`.

The HKDF `info` parameter is the UTF-8 encoding of a compact JSON array (with
`<alg> = "X25519-HKDF-SHA256+A256KW"`):

| Wrap Purpose | HKDF Info |
|--------------|--------|
| `modulePath` entry / `wrappedGrantKey` | `["<alg>","modulePath","<keyId>"]` |
| `roleAudience` entry | `["<alg>","roleAudience","<module>","<rolePath>","<keyId>"]` |
| Audience `sealedPrivateKey` | `["<alg>","seal","<module>","<rolePath>","<contextId>","<audienceKeyId>"]` |
| `publicAudience` entry | `["<alg>","publicAudience","<module>","<rootPath>","<rootContextId>","<keyId>"]` |
| `publicAudience.sealedPrivateKey` | `["<alg>","publicAudienceSeal","<module>","<rootPath>","<rootContextId>","<audienceKeyId>"]` |

In both seal schemes, `audienceKeyId` is the sealed audience key's thumbprint
(the audience record's `keyId` for `seal`, or `encryption.publicAudience.keyId`
for `publicAudienceSeal`), whereas `sealedPrivateKey.keyId` identifies the
wrapping path's `$keyAgreement` public key.

A **key ID** (`keyId`) is the base64url-encoded [[spec:RFC7638]] JWK thumbprint
of an X25519 public key (43 characters). Wherever X25519 public key validation
is required — including `publicAudience.publicKeyJwk`,
`publicAudience.sealedPrivateKey.ephemeralPublicKey`, and `publicAudience`
`keyEncryption` `ephemeralPublicKey` — the key ****MUST**** be a canonical
32-byte unpadded base64url OKP X25519 public JWK and ****MUST NOT**** be a
low-order Curve25519 point. A point `u` is low-order if and only if
`X25519(clamp(probe), u)` yields all zeros for a fixed non-zero scalar such as
all `0x01` bytes.

### The `encryption` Property

`encryption` carries `algorithm`, `initializationVector`, `keyEncryption`, and
(on `$publishable: true` records) `publicAudience` and optional
`disclosedAudienceKey` (see [Selective Publication](#selective-publication)).

```json
{
  "algorithm": "A256CTR",
  "initializationVector": "<base64url, 16 bytes>",
  "keyEncryption": [
    {
      "algorithm": "X25519-HKDF-SHA256+A256KW",
      "derivationScheme": "modulePath",
      "keyId": "<43-char key ID>",
      "ephemeralPublicKey": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
      "encryptedKey": "<base64url>"
    },
    {
      "algorithm": "X25519-HKDF-SHA256+A256KW",
      "derivationScheme": "roleAudience",
      "module": "https://example.com/modules/chat",
      "rolePath": "chat/member",
      "keyId": "<43-char key ID>",
      "ephemeralPublicKey": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
      "encryptedKey": "<base64url>"
    }
  ]
}
```

### Module Keys

An identity's root X25519 key comes from the first `keyAgreement` verification
method in its DID document (if it is an Ed25519 key, convert the public key via
the standard RFC 7748 Edwards-to-Montgomery birational map and the private seed
via RFC 8032 SHA-512 clamping).

From this 32-byte root private key, module and path keys are derived
hierarchically by applying `HKDF-SHA-256` (empty salt, UTF-8 segment as `info`,
32-byte output) once per path segment:

- **Module key:** `["modulePath", "<module URI>"]`
- **Path key:** `["modulePath", "<module URI>", "<segment1>", "<segment2>", ...]`

Intermediate 32-byte HKDF outputs are kept unclamped when chained into child
derivations (X25519 scalar clamping occurs only inside X25519 public-key and
ECDH operations). Whoever holds a key at one level can derive keys for all
descendant paths, but never for ancestors or siblings.

The tenant publishes the corresponding public keys in `$keyAgreement` on the
module root and each encrypted or role path. Rotating `$keyAgreement` affects
future writes only; readers locate keys by `keyId`.

### Required Key Entries

A node rejects (`400`) an encrypted record unless `encryption.keyEncryption`
includes at least:

1. **The path key:** a `modulePath` entry matching the `keyId` of the record path's `$keyAgreement`.
2. **One role audience per reading role:** for each role granted `read` at the record's path, a `roleAudience` entry naming the role's owning `module` and local `rolePath` whose `keyId` matches a stored audience record on the tenant's node for that role and **role context**.
3. **One public audience entry (when applicable):** for `$publishable: true` roots and listed `$publicAudience` direct children, exactly one `publicAudience` entry as specified in [Selective Publication](#selective-publication).

The **role context** for a record and role is the leading prefix of the record's
`contextId` identifying the role's parent (the empty string `""` for a top-level
role; for example, `A` for a `chat/message` at context `A/M` read by role
`chat/member`).

Clients verify ciphertext against `dataCid`/`dataSize` and confirm derived or
delivered keys match the expected `keyId` before decrypting.

### Encryption Control

Shared role audiences are managed via two reserved paths stored under the
**role-defining module's** URI. Despite their two-segment `modulePath`, both are
written as **root-level** `RecordsWrite` messages (`parentId` and `squash`
****MUST**** be omitted, top-level `contextId` equal to `recordId`), while
storing the target role context in `tags.contextId`. Both are immutable,
non-deletable, never published, require a data payload to accompany the write
(no dataless writes, max `30,000` bytes), and ****MUST**** carry string tags
`module` (matching `descriptor.module`), `rolePath` (a local `$role: true` path
with `$keyAgreement`), `contextId` (the [role context](#required-key-entries)
matching the role's parent depth), and `keyId`.

#### Audience Records (`$encryption/audience`)

An unencrypted (`encryption` ****MUST**** be absent) JSON record (`audience.json`)
publishing an audience's X25519 `publicKeyJwk` and `sealedPrivateKey` (the
32-byte audience private key wrapped to the role path's `$keyAgreement` using
the `seal` HKDF `info`). Its payload `{ module, rolePath, contextId, keyId }`
****MUST**** match the record's tags, `keyId` ****MUST**** equal the RFC 7638
thumbprint of `publicKeyJwk`, and `sealedPrivateKey.keyId` ****MUST**** equal
the thumbprint of the role path's `$keyAgreement`. This lets the tenant (or a
delegate holding the role path key) recover the audience key to onboard new role
members:

```json
{
  "module": "https://example.com/modules/chat",
  "rolePath": "chat/member",
  "contextId": "<role context>",
  "keyId": "<43-char audience key ID>",
  "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
  "sealedPrivateKey": {
    "algorithm": "X25519-HKDF-SHA256+A256KW",
    "derivationScheme": "seal",
    "keyId": "<43-char role path $keyAgreement key ID>",
    "ephemeralPublicKey": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
    "encryptedKey": "<base64url>"
  }
}
```

#### Delivery Records (`$encryption/delivery`)

An encrypted (`encryption` ****MUST**** be present) `RecordsWrite` delivering an
audience key pair to one active role holder (`recipient` required, plus tag
`recipientAuthority: "roleHolder"`). Use the recipient's public key for the role
path: for `chat/member`, find `$keyAgreement.publicKeyJwk` under
`structure.chat.member` in the recipient's module definition. Wrap the content
encryption key in a `modulePath` `keyEncryption` entry and set its `keyId` to
the thumbprint of that public key. Both the matching audience record and the
recipient's active role record ****MUST**** already exist on the node. The
decrypted JSON payload is:

```json
{
  "module": "https://example.com/modules/chat",
  "rolePath": "chat/member",
  "contextId": "<role context>",
  "keyId": "<43-char audience key ID>",
  "keyMaterial": {
    "algorithm": "X25519-HKDF-SHA256+A256KW",
    "derivationScheme": "roleAudience",
    "keyId": "<43-char audience key ID>",
    "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
    "privateKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>", "d": "<base64url>" }
  }
}
```

Recipients ****MUST**** verify the decrypted payload matches the record's tags,
`keyId`, and the stored audience record's `publicKeyJwk`.

#### Control Record Access and Current Audience Selection

- **Writing:** Control records may be written only by an actor authorized to assign the referenced role (`401` otherwise):
  1. If `authorDelegatedGrant` or `ownerDelegatedGrant` is present, it ****MUST**** pass grant validation, satisfy its conditions, and be a non-context-scoped `Records`/`Write` grant covering the role path. Delegation proves only who signed for the grantor and never authorizes the write on its own.
  2. Evaluate authority for the effective actor (`owner` when `ownerSignature` is present, otherwise `author`): accept if the actor is the tenant, invokes a valid tenant-issued non-context-scoped `Records`/`Write` grant covering the role path, or is permitted `create` on the role path by `$actions` (applying the nested-role `$actions` check below when `tags.contextId` is non-empty).
- **Reading:** Control records are never published and reject unsigned requests. After request-level grant validation, a direct tenant signer may read all control records. Otherwise:
  - **Delivery records:** Readable if:
    1. the signer is the delivery's `recipient` or `author`; or
    2. the request carries a valid delegated or invoked grant (using the delegated grant when both are present) whose `grantor` or `grantee` is the delivery's `recipient`, and every applicable grant is a non-context-scoped `Records`/`Read` grant covering the role path per [Grant Key Coverage](#grant-key-coverage).
  - **Audience exact lookup:** Any signed caller may read an audience record by exact lookup (`recordId`, or `module`, `modulePath: "$encryption/audience"`, and exact string tags `module`, `rolePath`, `contextId`, and optional `keyId`).
  - **Audience listing:** For any other read, query, count, or subscription, validate any `authorDelegatedGrant` (non-context-scoped `Records`/`Read` grant covering the role path) and permit `author` only if it is the tenant, invokes a valid tenant-issued non-context-scoped `Records`/`Read` grant covering the role path, or is permitted `create` on the role path by `$actions` (applying the nested-role `$actions` check below when `tags.contextId` is non-empty).
- **Nested-role `$actions` check:** When `$actions` evaluates a nested role (`tags.contextId` non-empty), the full physical ancestor chain ending at `tags.contextId` ****MUST**** exist with matching owning modules and owning module paths — and, for writes, with no pruned ancestors.
- **Current audience selection:** On `RecordsQuery`, `RecordsCount`, and `RecordsSubscribe`, unless the filter specifies `recordId` or all four tags **including `keyId`**, multiple audiences for the same `(role, roleContext)` are projected to a single **current** audience: tenant-signed records first, then earliest `dateCreated`, then lowest `recordId`.

### Selective Publication

A tenant may keep encrypted records private by default and later publish a
specific record — along with selected direct encrypted children — without
re-encrypting payloads by declaring `$publishable: true` (and optionally
`$publicAudience`) in the module definition. Each publishable root record gets
its own per-record X25519 public-audience key pair: the private key is escrowed
in `encryption.publicAudience.sealedPrivateKey` and disclosed in
`encryption.disclosedAudienceKey` only while the record has `published: true`.

::: example Publishable Root With Direct Child Audience

```json
{
  "structure": {
    "page": {
      "$publishable": true,
      "$publicAudience": ["block"],
      "$keyAgreement": { "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<page-path-x>" } },
      "block": {
        "$keyAgreement": { "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<block-path-x>" } }
      }
    }
  }
}
```
:::

#### Module Definition Rules

A node ****MUST**** reject (`400`) a `ModulesConfigure` violating any of the
following:

1. `$publishable: true` is allowed only on a record path (never `$ref`) whose type sets `encryptionRequired: true`, where `$role` is not `true` and `$immutable` is not `true`, and whose `$actions` do not grant collaborator write actions (`create`, `update`, `co-update`, or `squash`).
2. `$publicAudience` requires `$publishable: true` on the same rule set and ****MUST**** be a non-empty array of unique direct child names (matching `^[^$/][^/]*$`) present in the same module's `structure`.
3. Every listed `$publicAudience` child ****MUST**** be a record type with `encryptionRequired: true`, and ****MUST NOT**** be a `$ref`, `$role: true`, or `$publishable: true`.
4. `$publicAudience` ****MUST NOT**** appear at any descendant beneath another `$publicAudience` member (within the same module or across composed `$ref` modules).
5. If a listed `$publicAudience` child grants any write action (`create`, `update`, `co-update`, or `squash`) to a `role`, that same `role` ****MUST**** also be granted `read` on the parent `$publishable` root path.

#### Write Admission and Key Binding

A node validates `encryption` and publication rules on every `RecordsWrite`
(`400` on failure unless noted):

1. **Encrypted publication invariant:** An encrypted record (`encryptionRequired: true`) ****MUST NOT**** set `published: true` unless its path declares `$publishable: true`. Every published encrypted `RecordsWrite` ****MUST**** include `encryption.disclosedAudienceKey` (which requires `encryption.publicAudience`), and every unpublished encrypted `RecordsWrite` ****MUST**** omit `encryption.disclosedAudienceKey`.
2. **`disclosedAudienceKey` validation:** When present, `disclosedAudienceKey` ****MUST**** be a canonical 43-character unpadded base64url encoding of a 32-byte X25519 private key whose derived X25519 public key equals `encryption.publicAudience.publicKeyJwk`.
3. **Publishable root records (`$publishable: true`):**
   - Only the tenant may author the write (`401` otherwise, even when `ownerSignature` is present).
   - `encryption.publicAudience` ****MUST**** be present (and is immutable across updates):
     - `publicKeyJwk` and `sealedPrivateKey.ephemeralPublicKey` ****MUST**** pass X25519 public key validation.
     - `keyId` ****MUST**** equal the RFC 7638 thumbprint of `publicKeyJwk`.
     - `sealedPrivateKey.derivationScheme` ****MUST**** be `"publicAudienceSeal"`.
     - `sealedPrivateKey.keyId` ****MUST**** equal the thumbprint of the root path's `$keyAgreement`.
   - `encryption.keyEncryption` ****MUST**** include exactly one `publicAudience` entry matching `{ keyId: publicAudience.keyId, module, rootPath: modulePath, rootContextId: contextId }`.
4. **`$publicAudience` direct-child records:**
   - `encryption.publicAudience` and `published: true` ****MUST**** be absent.
   - `encryption.keyEncryption` ****MUST**** include exactly one `publicAudience` entry matching `{ module, rootPath: <parent path>, rootContextId: <parent contextId> }`. During live admission, its `keyId` ****MUST**** equal the retained parent record's `encryption.publicAudience.keyId`.
5. **Non-audience paths and uniqueness:** `encryption.publicAudience` is forbidden on paths without `$publishable: true`. `publicAudience` `keyEncryption` entries are forbidden on paths that are neither `$publishable: true` nor listed `$publicAudience` direct children, and no record may contain duplicate `publicAudience` entries for the same `(module, rootPath, rootContextId)`.

#### Scoped Public Audience Serving

Nodes serve three distinct kinds of anonymous `Records` replies:

| Anonymous Access Mode | Applies To | Authorization Basis |
|-----------------------|------------|---------------------|
| Published records | `Read`, `Query`, `Count`, `Subscribe` | `descriptor.published: true` (including published `$publishable: true` roots) |
| Public-read actions | `RecordsRead` only | Module `$actions` granting `{ "who": "anyone", "can": ["read"] }` (such as permission revocations), even when unpublished |
| Scoped public audience (`descriptor.publicAudience: true`) | `Read`, `Query`, `Count`, `Subscribe` | Unpublished direct children listed in `$publicAudience` under a live, published, tenant-authored `$publishable: true` root |

To access a published root's listed `$publicAudience` children anonymously, a
caller sets `descriptor.publicAudience: true`:

::: example Scoped Anonymous Query for Public Audience Children

```json
{
  "descriptor": {
    "interface": "Records",
    "method": "Query",
    "messageTimestamp": "2026-06-01T00:05:00.000000Z",
    "publicAudience": true,
    "filter": {
      "module": "https://example.com/modules/pages",
      "modulePath": "page/block",
      "parentId": "<published-page-record-id>"
    }
  }
}
```
:::

When `descriptor.publicAudience` is `true`, the node dispatches to this
procedure before ordinary `Records` authorization or visibility rules:

1. **Static request validation (`400` on failure):**
   - `authorization`, `permissionGrantId`, and `includeReplicationSupport` ****MUST**** be absent.
   - `filter` ****MUST**** specify a normalized `module`, a non-empty `modulePath`, a single string `parentId` (not an array), and (on `RecordsRead`) a non-empty `recordId`.
   - `filter.published`, `filter.datePublished`, and `dateSort` values `publishedAscending` / `publishedDescending` ****MUST**** be absent.
   - If `filter.contextId` is present, it ****MUST**** contain at most 10 non-empty segments ending with either `parentId` or, when `recordId` is set, `<parentId>/<recordId>`.
2. **Root eligibility (`404` on any failure, never disclosing unpublished roots):**
   - `module` is installed and `modulePath` is a direct child listed in `$publicAudience` on a `$publishable: true` parent rule set.
   - The root record identified by `parentId` has a live latest `RecordsWrite` (not missing, deleted, or dataless), authored by the tenant, at `(module, rootPath)`, with `published: true`, `encryption.publicAudience`, and a canonical 32-byte `encryption.disclosedAudienceKey`.
3. **Context match (`400` on mismatch):**
   - If `filter.contextId` was supplied, it ****MUST**** equal either the resolved root's `contextId` or, when `recordId` is set, `<rootContextId>/<recordId>`.
4. **Scoped member serving:**
   - The node serves only live direct children matching `(module, modulePath, parentId, contextId = <rootContextId>/<recordId>)`, carrying the single matching `publicAudience` wrap for the root's `publicAudience.keyId`, and passing `$recordLimit` occupancy.
   - `RecordsRead` returns `404` without `entry` for missing, deleted, or ineligible children (tombstones are never disclosed).
   - For `RecordsRead`, `RecordsQuery`, and `RecordsCount`, the node re-verifies step 2 before returning the reply, replying `404` if the root was unpublished or deleted concurrently.
   - For `RecordsSubscribe`, the node monitors the root record alongside the child filter:
     - Root record events are never emitted to the subscriber.
     - Child `RecordsDelete` events are delivered (with `initialWrite` attached) only when the child's initial write matched the scope.
     - If the root ceases to satisfy step 2, fail setup with `404` or close an active stream with terminal `error` `RecordsSubscribeDeliveryAuthorizationFailed`.

##### Reader Verification and Decryption

Because anonymous replies can be tampered with in transit or returned by an
untrusted mirror, a reader consuming a published root and its scoped
`$publicAudience` children ****MUST**** verify the returned records before
acting on or decrypting them:

1. **Authenticate the root:** Verify the root `RecordsWrite`'s signature, confirm its author is the tenant, and check expected `module`, `rootPath`, `recordId`, `contextId`, `published: true`, and valid `encryption.disclosedAudienceKey`. If the root has been updated, require and authenticate its `initialWrite` and confirm `recordId`, `contextId`, and immutable properties (including `encryption.publicAudience`) match.
2. **Authenticate each scoped child or delete:** Children may have an author other than the tenant. A child belongs to the requested audience when it targets the same `module`, an allowed `$publicAudience` path, `parentId` equal to the root's `recordId`, `contextId` equal to `<rootContextId>/<recordId>`, and carries the single `publicAudience` wrap matching `encryption.publicAudience.keyId`:
   - **Initial write:** Authenticate the `RecordsWrite` and confirm it matches the request filter and belongs to the requested audience.
   - **Update:** Authenticate both the update and its attached `initialWrite`, verify `recordId`, `contextId`, and immutable properties match, and confirm the update matches the request filter and belongs to the requested audience.
   - **Delete event:** Authenticate both the `RecordsDelete` and its attached `initialWrite`, verify both identify the same record and that the `initialWrite` belongs to the requested audience, and check filter conditions determinable from the delete and immutable record properties (the `initialWrite` does not establish final values of mutable tags).
3. **Verify ciphertext (when payload bytes are present):** Confirm received payload bytes (excluding counts, delete events, and metadata-only entries) match `descriptor.dataCid` and `descriptor.dataSize`.
4. **Decrypt (when payload bytes are present):** Derive the X25519 key pair from `disclosedAudienceKey` and unwrap the matching `publicAudience` entry on the root and each verified child.

### Grant Keys

To let a permission grantee decrypt records, the grantor writes a key-delivery
record in the built-in **Encryption module**
(`https://identity.foundation/dwn/modules/encryption`):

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
        "keyId": { "type": "string", "minLength": 43, "maxLength": 43 }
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
        "keyId": { "type": "string", "minLength": 43, "maxLength": 43 }
      }
    }
  }
}
```

*(As a built-in module, the Encryption module omits `$keyAgreement`.)*

The two types carry the same JSON plaintext in two packagings (with
`descriptor.tags.keyId` set to the **delivered** key's thumbprint and
`descriptor.tags.modulePath` omitted for a module-level key):
- **`grantKey`** — encrypted to the grantee's derived key at `["modulePath", "https://identity.foundation/dwn/modules/encryption", "grantKey"]`.
- **`wrappedGrantKey`** — plaintext record (`<= 30,000` bytes) holding an `enbox/wrapped-grant-key@1` JSON envelope (`wrapped-grant-key-envelope.json`) wrapped directly to the grantee's root X25519 key (for grantees whose derived keys the grantor cannot know). Its `keyEncryption` omits `derivationScheme`, sets `keyId` to the grantee's 43-character root X25519 JWK thumbprint, and still derives the KEK using `modulePath` HKDF `info`:

```json
{
  "format": "enbox/wrapped-grant-key@1",
  "keyEncryption": {
    "algorithm": "X25519-HKDF-SHA256+A256KW",
    "keyId": "<43-char grantee root X25519 key ID>",
    "ephemeralPublicKey": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
    "encryptedKey": "<base64url>"
  },
  "contentEncryption": { "algorithm": "A256CTR", "initializationVector": "<base64url, 16 bytes>" },
  "ciphertext": "<base64url>"
}
```

In both packagings, the decrypted JSON payload is (omitting `scope.modulePath`
for a module-level key, and keeping `privateKeyJwk.d` unclamped for child
derivation):

```json
{
  "grantId": "<grant ID>",
  "scope": { "scheme": "modulePath", "module": "https://example.com/modules/chat", "modulePath": "chat/message" },
  "keyMaterial": {
    "algorithm": "X25519-HKDF-SHA256+A256KW",
    "derivationScheme": "modulePath",
    "derivationPath": ["modulePath", "https://example.com/modules/chat", "chat", "message"],
    "keyId": "<43-char key ID>",
    "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
    "privateKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>", "d": "<base64url>" }
  }
}
```

A node admits a grant key record only if:
1. `grantId` exists and is valid at `messageTimestamp` (`401` with the corresponding `GrantAuthorizationGrant*` error code if missing, not yet active, expired, or revoked);
2. the target module is installed whenever module-definition lookup is needed (`400`, `ModuleAuthorizationModuleNotFound`);
3. the record's author is the grant's grantor and `recipient` is the grant's grantee; and
4. the grant covers the delivered key:

#### Grant Key Coverage

Only `Records`/`Read` and `Records`/`Write` grants with a `module` and without
a `contextId` can receive grant keys (and only for their own `module`):

| Grant | Covered Keys |
|-------|--------------|
| `Records`/`Read` (whole module) | The module key and every path key of the module |
| `Records`/`Read` (with `modulePath`) | Path keys within `modulePath`, plus any same-module role path with `$keyAgreement` granted `read` within `modulePath` |
| `Records`/`Write` | Only same-module role paths with `$keyAgreement` (within `modulePath` if specified) |

## Appendix

### Content Identifier Encoding

All CIDs use CIDv1 encoded as lowercase unpadded base32 ([[spec:RFC4648]]):

- **Object & Message CIDs:** Canonical [DAG-CBOR](https://ipld.io/specs/codecs/dag-cbor/spec/) ([RFC 8949](https://www.rfc-editor.org/rfc/rfc8949) deterministic map ordering: keys sorted by UTF-8 byte length then bytewise UTF-8; safe integers encoded as CBOR integers; absent optional fields omitted rather than `null`) hashed with SHA-256 (`dag-cbor` codec `0x71`). For a **Message CID**, remove only top-level `encodedData` (leaving any embedded delegated grant's `encodedData` intact; when computing `delegatedGrantId` of that grant on its own, its `encodedData` is top-level and removed).
- **Data CIDs:**
  - For `0 <= dataSize <= 262,144` bytes: CIDv1 with codec `raw` (`0x55`) over `SHA-256(bytes)` (empty payload: `bafkreihdwdcefgh4dqkjv67uzcmw7ojee6xedzdetojuzjevtenxquvyku`).
  - For `dataSize > 262,144` bytes (see `test-vectors/cids.json`):
    1. Split the file into consecutive `262,144`-byte chunks. The last chunk may be shorter. Encode each chunk as a CIDv1 `raw` (`0x55`) leaf over `SHA-256`.
    2. Starting at the first leaf, group consecutive nodes in sets of `174`. Only the last group may be smaller. Create one parent per group, even for a final group of one. Repeat until one root remains.
    3. Encode each parent as a [UnixFS](https://github.com/ipfs/specs/blob/main/UNIXFS.md) v1 File in [DAG-PB](https://ipld.io/specs/codecs/dag-pb/spec/) (`0x70`) over `SHA-256`. Write the links in file order before the `Data` field. Encode each link's name as the empty string (`12 00` in hexadecimal).
    4. The UnixFS block size is the number of file bytes represented by the child. The link's `Tsize` includes the serialized child block and all its descendants.

### JSON Schemas

Normative JSON Schemas (Draft 2020-12) live in
[`schemas/json-schemas/`](https://github.com/enboxorg/dwn-spec/tree/main/schemas/json-schemas)
and define the wire formats for DWN messages and payloads. Schemas use standard
JSON Schema Draft 2020-12 keywords exclusively and are referenced by their `$id`
URI rather than file path.

| Area | Schema Files |
|------|----------------------------------------------|
| Shared | `definitions.json`, `general-jws.json`, `jwk-verification-method.json`, `jwk/general-jwk.json`, `jwk/public-jwk.json` |
| Authorization | `authorization.json`, `authorization-delegated-grant.json`, `authorization-owner.json`, `signature-payloads/generic-signature-payload.json`, `signature-payloads/records-write-signature-payload.json` |
| Records | `interface-methods/records-write.json`, `interface-methods/records-write-unidentified.json`, `interface-methods/records-write-data-encoded.json`, `interface-methods/records-delete.json`, `interface-methods/records-read.json`, `interface-methods/records-query.json`, `interface-methods/records-count.json`, `interface-methods/records-subscribe.json`, `interface-methods/records-filter.json`, `interface-methods/number-range-filter.json`, `interface-methods/string-range-filter.json`, `interface-methods/pagination-cursor.json` |
| Modules | `interface-methods/modules-configure.json`, `interface-methods/modules-query.json`, `interface-methods/module-definition.json`, `interface-methods/module-rule-set.json` |
| Messages | `interface-methods/messages-read.json`, `interface-methods/messages-query.json`, `interface-methods/messages-subscribe.json`, `interface-methods/messages-filter.json`, `interface-methods/progress-token.json` |
| Permissions | `permissions/permission-request-data.json`, `permissions/permission-grant-data.json`, `permissions/permission-revocation-data.json`, `permissions/permission-scope.json`, `permissions/permissions-definitions.json`, `permissions/scopes.json` |
| Encryption | `encryption/audience.json`, `encryption/wrapped-grant-key-envelope.json` |

### Conformance Test Vectors

Language-agnostic, deterministic JSON test vectors live in
[`test-vectors/`](https://github.com/enboxorg/dwn-spec/tree/main/test-vectors)
(using offline `did:jwk` keys from `identities.json`), covering DAG-CBOR &
UnixFS CIDs, timestamps & URI normalization, JWS signatures (`EdDSA`, `ES256K`,
`ES256`), `A256CTR` & `X25519-HKDF-SHA256+A256KW` encryption, hierarchical HKDF
key derivation, `$publishable` / `$publicAudience` selective publication, and
end-to-end stateful scenarios for `Records`, `Modules`, `Permissions`, and
`Messages`.

### Error Codes

Clients and replication rely on the following `status.errorCode` values (and
matching `"<errorCode>: "` prefix in `status.detail`):

| Error Code | Status | Condition |
|-------------|--------|-----------|
| `GeneralJwsVerifierGetPublicKeyNotFound` | `401` | DID resolution failed or no matching key (`status.info.publicKeyFailure`) |
| `GrantAuthorizationGrantMissing` | `401` | Invoked grant not stored on node |
| `GrantAuthorizationGrantNotYetActive` | `401` | Grant used before `dateCreated` |
| `GrantAuthorizationGrantExpired` | `401` | Grant used at or after `dateExpires` |
| `GrantAuthorizationGrantRevoked` | `401` | Grant used at or after revocation |
| `ModuleAuthorizationMatchingRoleRecordNotFound` | `401` | Author does not hold invoked role |
| `ModuleAuthorizationParentNotFoundConstructingRecordChain` | `401` | Missing ancestor while constructing record chain |
| `ModuleAuthorizationModuleNotFound` | `400` / `401` | Module not installed (`400` on write; `401` on delete/read/role-query) |
| `ModulesConfigureComposedModuleNotInstalled` | `400` | Module named in `uses` is not installed |
| `ModulesConfigureInvalidMetadata` | `400` | Top-level `metadata` field is whitespace-only or contains disallowed control characters |
| `ModulesConfigurePublishablePolicyImmutable` | `400` | Upgrade alters `$publishable` paths or `$publicAudience` member sets under an existing URI |
| `ModuleAuthorizationParentRecordNotFound` | `400` | Direct parent record is missing or pruned |
| `RecordsWriteGetInitialWriteNotFound` | `400` | Update arrived without stored initial write |
| `RecordsWriteEncryptionMetadataMutationNotAllowed` | `400` | Same-ciphertext encrypted update modifies `encryption` fields other than toggling `disclosedAudienceKey` |
| `RecordsWriteMissingDataInPrevious`, `RecordsWriteMissingEncodedDataInPrevious` | `400` | Dataless update references data not held locally |
| `RecordsWriteDataCidMismatch`, `RecordsWriteDataSizeMismatch` | `400` | Payload bytes do not match `dataCid` or `dataSize` |
| `RecordsWriteNotAllowedAfterDelete` | `400` | Write newer than a stored `RecordsDelete` arrived for a deleted record |
| `RecordsReadReplicationSupportUnsupported` | `400` | `includeReplicationSupport` invalid or exceeds bundle bounds |
| `ModuleAuthorizationEncryptionRoleAudienceMissing` | `400` | `roleAudience` entry names an audience not stored locally |
| `EncryptionControlValidateDeliveryAudienceMissing` | `400` | Delivery record names an audience not stored locally |
| `EncryptionControlValidateDeliveryRecipientRoleRecordMissing` | `400` | Delivery recipient does not hold the referenced role |
| `ModuleAuthorizationSquashBackstop` | `409` | Write timestamp `<=` squash floor (`status.info.squashFloorTimestamp`) |

Ordinary conflict losses reply `409` (`Conflict`) with no `errorCode`.

## References

### Normative References

[[spec]]

[RFC 7517 — JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517)
~ M. Jones. May 2015.

[RFC 8037 — CFRG Elliptic Curve Diffie-Hellman (ECDH) and Signatures in JOSE](https://www.rfc-editor.org/rfc/rfc8037)
~ I. Liusvaara. January 2017.

[RFC 8949 — Concise Binary Object Representation (CBOR)](https://www.rfc-editor.org/rfc/rfc8949)
~ C. Bormann, P. Hoffman. December 2020.

[NIST SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final)
~ Recommendation for Block Cipher Modes of Operation: Methods and Techniques.

[CID Specification](https://github.com/multiformats/cid)
~ Self-describing content identifiers.

[DAG-CBOR](https://ipld.io/specs/codecs/dag-cbor/spec/)
~ Canonical CBOR codec for IPLD object CIDs.

[DAG-PB](https://ipld.io/specs/codecs/dag-pb/spec/)
~ Protobuf codec for IPLD UnixFS file trees.

[UnixFS](https://github.com/ipfs/specs/blob/main/UNIXFS.md)
~ File chunking format for multi-chunk Data CIDs.

[WHATWG URL](https://url.spec.whatwg.org/)
~ URL parsing and canonical serialization for module and schema URIs.

[JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12/json-schema-core)
~ Schema language for `schemas/json-schemas/`.

### Companion Specifications

[DWN Transport Protocol](https://dwn-transport-spec.pages.dev)
~ Service endpoint discovery, JSON-RPC over HTTP/WebSocket, tenant registration, and local node profile.

[DWN Sync Protocol](https://dwn-sync-spec.pages.dev)
~ Replication fingerprints, replicated message admission, context bootstrap, and reconciliation.

[Enbox Connect Protocol](https://web5-connect-spec.pages.dev)
~ Wallet-to-application delegation handshake and grant provisioning.

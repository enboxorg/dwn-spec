
Decentralized Web Node
==================

**Specification Status:** Draft

**Latest Draft:**
  TBD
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

A Decentralized Web Node (DWN) is a personal data storage and message relay node
that entities can use to store, discover, and exchange data related to a given
Decentralized Identifier (DID). DWNs provide module-based access control and
composition, granular permissions, record-level encryption with sealed role
audiences, and real-time event subscriptions.

An entity may operate multiple DWN instances that synchronize to the same state
through durable message-feed replication, enabling the owning entity to secure,
manage, and transact their data with others without reliance on location or
provider-specific infrastructure.

## Status of This Document

Decentralized Web Node is a _DRAFT_ specification under development by
[Enbox](https://enbox.org). This specification is derived from the original
[DIF Decentralized Web Node specification](https://identity.foundation/decentralized-web-node/spec/)
and has been substantially revised to reflect the current implementation in
[enboxorg/enbox](https://github.com/enboxorg/enbox).

The specification will be updated to incorporate feedback. We encourage reviewers 
to submit [GitHub Issues](https://github.com/enboxorg/dwn-spec/issues) 
as the means by which to communicate feedback and contributions.

## Terminology

[[def:Decentralized Web Node, Decentralized Web Nodes, DWN, Node, Nodes]]
~ A decentralized personal and application data storage and message relay node.
Users may have multiple Nodes that replicate their data between them via
durable message-feed synchronization.

[[def:Decentralized Identifiers, Decentralized Identifier, DID]]
~ Unique ID URI string and PKI metadata document format for describing the
cryptographic keys and other fundamental PKI values linked to a unique,
user-controlled, self-sovereign identifier in a target system (e.g., blockchain,
distributed ledger).

[[def:Tenant]]
~ The DID that owns a [[ref:Decentralized Web Node]] instance. All messages
stored in a DWN are scoped to a tenant. The tenant has full authority over the
data in their node.

[[def:Author]]
~ The logical DID on whose behalf a message is authored. The author is extracted
from the `kid` header of the message's authorization JWS signature, or from the
grantor of `authorDelegatedGrant` when delegation is used.

[[def:Requester]]
~ The effective identity submitting a message: when a message is signed by an
author delegate (`authorDelegatedGrant` is present), the requester is the
delegate signer; otherwise the requester is the [[ref:Author]].

[[def:Recipient]]
~ The target DID of a record, specified in the `recipient` field of a
`RecordsWrite` descriptor. Used for authorization (recipients can read records
addressed to them), role assignment, and module-based access control.

[[def:Record]]
~ A data object stored in a [[ref:Decentralized Web Node]]. A record has a
lifecycle of initial write, zero or more updates, and optional deletion.
All records belong to a [[ref:Module]] and may be organized hierarchically via
parent-child relationships.

[[def:Record ID]]
~ A deterministic identifier for a logical record, computed as the
[Version 1 CID](https://docs.ipfs.io/concepts/content-addressing/#identifier-formats)
of the DAG-CBOR encoded object `{ ...descriptor, author }` from the record's
initial write. The Record ID remains stable across all updates and deletes of
the same logical record.

[[def:Entry ID]]
~ The CID of the DAG-CBOR encoded object `{ ...descriptor, author }` for a
specific `RecordsWrite` message. Used to identify individual message versions
within a record's lifecycle. When the Entry ID equals the Record ID, the message
is the initial write.

[[def:Context ID]]
~ A hierarchical path that links records in a parent-child chain within a module
or across composed modules. Computed as
`rootRecordId/childRecordId/grandchildRecordId/...`, up to a maximum depth of 10
segments and 600 characters. Present on all records. Root records have a Context
ID equal to their Record ID.

[[def:Module, Modules]]
~ A declarative rule set that defines data types, hierarchical structure,
composition dependencies, access control rules, size constraints, visibility
limits, encryption policy, and tag schemas for records within a
[[ref:Decentralized Web Node]]. Modules enable interoperability between
applications that share the same module URI. (Previously referred to as
"Protocols" in earlier drafts.)

[[def:Module Path]]
~ A type path within a module's structure hierarchy (e.g., `thread/reply`), or a
reserved encryption control path (`$encryption/audience`,
`$encryption/delivery`). For application paths, computed by joining the type
names from root to the current level with `/` separators. Used for authorization
scoping, encryption key derivation, and permission grant targeting.

[[def:Role]]
~ A module-defined capability assigned to a DID via a role record (a record
at a module path with `$role: true`). Roles grant the assigned DID specific
actions (create, read, update, delete, squash, etc.) within the role's context.

[[def:Encryption Control]]
~ Reserved source-module-native record paths (`$encryption/audience` and
`$encryption/delivery`) stored under an application module's own URI to publish
sealed role-audience public keys and deliver role-audience private keys to
active role holders.

[[def:Audience Key]]
~ A shared encryption capability for a role audience, published via an
`$encryption/audience` record (which includes a `sealedPrivateKey` wrapped to
the role path's `$keyAgreement` key) and distributed to active role holders via
`$encryption/delivery` records.

[[def:Grant Key]]
~ An encrypted delivery of a module or module-path private key to the recipient
of a [[ref:Permission Grant]], stored under the built-in Encryption Module at
`https://identity.foundation/dwn/modules/encryption` as either a DWN-encrypted
`grantKey` record or a plaintext `wrappedGrantKey` envelope record. A grant key
enables decryption (and, for write grants on role paths, audience sealing);
authorization comes from the referenced permission grant.

[[def:Permission Grant]]
~ An immutable authorization record that allows a grantee DID to perform
specific operations on a DWN. Grants have a scope (interface, method, and
optional module, `modulePath`, or `contextId` bounds), an expiration date,
optional conditions, and optional connect session metadata. Managed via the
built-in Permissions Module at `https://identity.foundation/dwn/permissions`.

[[def:Permission Scope]]
~ The interface, method, and module/subtree bounds of a [[ref:Permission Grant]].
Six scope variants exist across three interfaces: `Modules` (`Configure` or
`Query`), `Messages` (`Read`), and `Records` (`Read`, `Write`, or `Delete`,
requiring a `module`).

[[def:Delegated Grant]]
~ A [[ref:Permission Grant]] with `delegated: true` that allows the grantee to
act on behalf of the grantor. When used, the message includes an
`authorDelegatedGrant` (or `ownerDelegatedGrant` on `RecordsWrite`) property
carrying the full data-encoded grant message, the signature payload binds its
message CID via `delegatedGrantId`, and the logical [[ref:Author]] (or owner) is
extracted from the grantor of the delegated grant rather than the direct signer.

[[def:Attestation]]
~ An optional third-party JWS signature on a `RecordsWrite` message, separate
from the authorization signature. Allows an external party to cryptographically
attest to the content of a record without being the author.

[[def:CID, Content Identifier]]
~ A self-describing content-addressed identifier as defined by the IPLD
specification. DWN uses Version 1 CIDs with DAG-CBOR codec and SHA-256
multihash for message descriptors, messages, and encryption envelopes, and
DAG-PB (UnixFS) for data CIDs.

[[def:Initial Write]]
~ The first `RecordsWrite` message for a record, identified by its Entry ID
equaling the Record ID. The initial write is retained across updates and
deletes (unless purged by a squash write or cascading prune) to preserve
immutable properties and ancestry verification.

[[def:EventLog]]
~ A persistent, ordered event log backed by the durable replication feed that
powers real-time subscriptions in a [[ref:Decentralized Web Node]]. When
configured, it enables `RecordsSubscribe` and `MessagesSubscribe` operations.
Events are persisted in the Message Store before delivery. For replay/resume,
each event is assigned a [[ref:Progress Token]]. When a subscription includes a
progress token, stored events are replayed first, followed by an
End-of-Stored-Events (EOSE) marker, then live events. Implementations that do
not configure an EventLog return status `501` for subscribe requests.

For scalability, implementations ****SHOULD**** persist EventLog data in durable
storage and keep only connection-local flow-control state in process memory.
Durable replay progress checkpoints are client/agent state, not server EventLog
memory.

[[def:Stream ID]]
~ A stable identifier for the logical event stream domain used to issue
[[ref:Progress Token]] values. A Stream ID identifies the stream continuity
domain (for example, a tenant-partition stream), is not tied to a single
process instance, and ****MUST**** remain stable across restarts, horizontal
scaling, and failover. It ****MUST NOT**** include process-specific identifiers.
It ****SHOULD**** identify a stable tenant-partitioned logical stream domain.

[[def:Stream Epoch]]
~ A generation identifier for a [[ref:Stream ID]]. Epoch changes when replay
continuity cannot be guaranteed (for example, destructive reset or
non-compatible backend migration). Progress tokens from older epochs are
invalid. Epoch values are compared by equality only and ****SHOULD**** be
generated as UUID v4 values.

[[def:Progress Token]]
~ A replay position object with the shape:
`{ streamId, epoch, position, messageCid? }`.
`position` is a monotonic decimal string within the `(streamId, epoch)` domain.
`messageCid` is present when the token identifies a specific delivered feed row,
and is omitted for high-water cursors that did not produce an in-scope entry and
for position-zero empty-log anchor tokens (`position: "0"`). Clients
****MUST**** persist and replay progress tokens exactly as provided, and
****MUST NOT**** synthesize or transform them. Position ordering comparisons
****MUST**** be numeric (BigInt-safe), not lexicographic. Progress tokens are
source-local resume artifacts and ****MUST NOT**** be reused across different
remote providers or different logical streams.

[[def:Service Endpoint, Service Endpoints]]
~ A network URL advertised in a DID Document's `DecentralizedWebNode` service
entry identifying a [[ref:Decentralized Web Node]] that serves messages for that
DID.

## Topology

<img src="images/topology.svg" style="display: block; margin: 0 auto; padding: 1em 0; width: 100%; max-width: 1000px;" />

## Technical Stack

Decentralized Web Nodes are comprised of the following architectural layers:

| Layer | Description |
|-------|-------------|
| **Transport** | HTTP (`application/vnd.enbox.dwn-rpc` binary framing) and WebSocket JSON-RPC endpoints (defined in the companion DWN Transport Protocol specification) |
| **Identity** | DID resolution (`did:dht`, `did:jwk`, `did:key`, `did:web`) |
| **Signing** | JOSE (General JWS with `Ed25519` / `EdDSA`, `secp256k1` / `ES256K`, `P-256` / `ES256`) |
| **Encryption** | DWN encryption envelope (`A256CTR`, `X25519-HKDF-SHA256+A256KW`), HKDF-SHA-256 `modulePath` key derivation, sealed source-module role audiences, and wrapped grant keys |
| **Interfaces** | `Records` (`Write`/`Read`/`Query`/`Subscribe`/`Delete`/`Count`), `Modules` (`Configure`/`Query`), `Messages` (`Read`/`Query`/`Subscribe`) |
| **Authorization** | Owner, delegate, permission grant, module rules, and encryption control rules |
| **Message Processing** | JSON Schema (Draft 2020-12) validation, parse, referential integrity, authenticate, authorize, handle |
| **Storage** | `MessageStore` with durable replication feed and XOR fingerprints, `DataStore`, `EventLog`, `ResumableTaskStore` |


## Modules

[[ref:Modules]] are declarative rule sets that describe how DWNs handle specific types and structures of data. Through [Module Definitions](#module-definitions), a DWN owner defines data types, hierarchy, cross-module composition dependencies, access control, size constraints, read-time visibility limits, encryption policy, and tag schemas.

This promotes interoperability between users and apps, avoiding bespoke implementation details often needed within traditional application development.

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

In this example, a DWN owner can write images and metadata to their own DWN:
1. Images can be `image/png`, `image/jpeg` or `image/gif`, max `500MB`.
2. Image Metadata must be a child of an Image, max `100KB`.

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

Extends the Image Storage module with roles for collaborative access:
1. Viewers can `read` images and metadata (covering read, query, subscribe, and count).
2. Writers can `create` images and `update`/`delete` their own images (note that `update`/`delete` rules must also grant `create`).
3. The author of an image can manage its metadata.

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

Demonstrates `$tags` for enforcing structured metadata on records:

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

Demonstrates `encryptionRequired` on a module type to enforce record-level encryption with `$keyAgreement` on the module root, encrypted paths, and roles granted `read`:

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

Demonstrates `$squash`, `$immutable`, and `$recordLimit` for a collaborative document editing module. Multiple collaborators write immutable patch records. A designated editor role explicitly holds `squash` authority to compact older patches into a consolidated snapshot.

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

In this module:
1. Anyone can create a document and update or delete their own document. The document author manages collaborator and editor roles.
2. Collaborators write immutable patch records.
3. Editors explicitly hold the `squash` action and can create a snapshot record that atomically purges all older patches.
4. `$recordLimit: { "max": 1000 }` caps the read-time visible window at 1000 patches per document, ordered deterministically by `(dateCreated ASC, recordId ASC)`.
5. After a squash, queries return the snapshot plus any post-snapshot patches — everything needed to reconstruct current state.
6. The DWN never interprets patch or snapshot content — merge logic is entirely application-level.

</section>

<section>

Demonstrates module composition using `uses` and root-level `$ref` attachment to extend an existing notes module with encrypted discussion comments:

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


## Service Endpoints

A [[ref:Decentralized Web Node]] is located via a DID Document service entry. Not all DIDs require service endpoints — see [Identities Without Service Endpoints](#identities-without-service-endpoints).

### DID Document Service Entry

The following DID Document Service Endpoint entry ****MUST**** be present in the DID Document of a target DID for clients to discover and address the DID owner's [[ref:Decentralized Web Nodes]]:

```json
{
  "id": "did:example:alice#dwn",
  "type": "DecentralizedWebNode",
  "serviceEndpoint": [
    "https://dwn.example.com",
    "https://dwn-backup.example.com"
  ]
}
```

- The service entry ****MUST**** have a `type` property set to `DecentralizedWebNode`.
- When publishing a service entry, implementations ****SHOULD**** set `id` to `<did>#dwn`. When resolving, implementations ****MUST**** accept `id` values of `<did>#dwn`, `#dwn`, or `dwn`.
- The service entry ****MUST**** have a `serviceEndpoint` property set to a single URL `string` or a non-empty array of URL `string` values. Multiple endpoints indicate nodes that synchronize to the same state.
- Each endpoint URL ****MUST**** use the `http:` or `https:` scheme and ****MUST NOT**** contain query parameters (`?`) or a fragment (`#`). Trailing `/` characters are stripped during normalization, and duplicate normalized URLs are deduplicated.
- Encryption and signing keys are resolved from the DID document's verification methods and installed `ModulesConfigure` `$keyAgreement` declarations, not from the service endpoint entry.

::: note
Some server-side forwarding components (`DeliveryService`) also tolerate endpoint map entries of the form `{ "url": "<endpoint-url>", "dataRetention"?: "full" | "cache" }` in `serviceEndpoint` arrays to prioritize non-cache endpoints during forwarding. However, canonical client DID endpoint resolution (`@enbox/dids`) requires string URLs and rejects non-string endpoint entries as `service-malformed`. Recursive DID-as-service-endpoint resolution is not implemented in this version.
:::

::: note
This specification does not prescribe a transport protocol. The `serviceEndpoint` URLs identify the network location of a DWN; the transport layer (HTTP, WebSocket, or local loopback) is defined by the companion DWN Transport Protocol specification. Production deployments ****SHOULD**** use encrypted transport (`https:` / `wss:`).
:::

### Multiple Endpoints

When a DID document contains multiple [[ref:Service Endpoint]] URLs, clients ****SHOULD**** implement failover by attempting alternative endpoints when a request fails. Sync agents maintain independent replication links per `(tenant DID, remote endpoint, projection ID, authorization epoch)`.

#### Forwarding to Peer Endpoints {#forwarding-to-peer-endpoints}

When a DWN server successfully processes (`202 Accepted`) a `RecordsWrite` or `RecordsDelete` message for a [[ref:Tenant]], it ****MAY**** (when forwarding is enabled) forward that message to the tenant's other DWN service endpoints discovered from the tenant's DID document. This enables provider-level replication without requiring the tenant's agent to mediate synchronization between endpoints.

When forwarding:
- The server ****MUST**** send the original signed message (including the author's signature) unmodified via `dwn.processMessage`. For data-bearing `RecordsWrite` messages (`dataSize > 0`), the server reads and attaches the stored record data stream. The receiving endpoint validates the message using the original author's authorization — the forwarding server does not re-sign the message.
- The server ****SHOULD**** resolve the tenant's DWN service endpoints via DID resolution and cache the result with a configurable TTL (default 300 seconds), excluding its own base URL.
- The server ****SHOULD**** treat a `409` (conflict) response from a peer endpoint as success (the peer already has the message).
- The server ****SHOULD**** implement bounded retry with backoff for transient failures.
- Implementations ****SHOULD**** track recently forwarded messages (e.g., via a short-lived deduplication cache) to avoid unnecessary outbound requests, but ****MUST NOT**** rely on this as a correctness mechanism.

::: note
Forwarding is a provider-level optimization. It complements but does not replace durable feed synchronization — `MessagesQuery`, `MessagesRead`, `MessagesSubscribe`, and replicated message application remain the authoritative mechanism for achieving convergence between a tenant's DWN endpoints. Transparent server-side read proxying to peer endpoints is not implemented in this version; when local data for a stored `RecordsWrite` is unavailable, `RecordsRead` returns status `410` with the `recordsWrite` envelope so the client can retry another endpoint.
:::

### Identities Without Service Endpoints {#identities-without-service-endpoints}

Not all DIDs require a DWN service endpoint. DID methods that produce self-contained DID documents without service entries (such as `did:jwk` and `did:key`) are valid for use as:

- **Delegate identities**: A DID used solely as a delegate (via [[ref:Delegated Grant]]) does not need its own DWN. The delegate signs messages on behalf of a grantor, and those messages are processed by the grantor's DWN.
- **Local-only identities**: A DID used only with a local DWN instance (not replicated to any remote node) does not require a publicly discoverable service endpoint. The application provides the DWN connection directly rather than resolving it from the DID document.
- **Signing-only identities**: A DID used only for attestation or signature verification does not interact with a DWN at all.

When canonical endpoint resolution inspects a DID document that has no `DecentralizedWebNode` service entry, it reports a structured `service-missing` status rather than treating the DID itself as invalid, allowing the caller to decide whether the absence is expected (e.g., delegate identity) or an error (e.g., attempting to send a message to a remote DWN).


## Messages

All [[ref:Decentralized Web Node]] operations are performed by processing individual messages. Each message is a JSON object containing a descriptor, optional authorization, and optional data. Messages are processed one at a time via `processMessage(tenant, message, options?)`, or admitted via `applyReplicatedMessage(tenant, message, options?)` during sync.

All CIDs referenced in this specification are [Version 1 CIDs](https://docs.ipfs.io/concepts/content-addressing/#identifier-formats) using the [DAG-CBOR](https://github.com/ipld/specs/blob/master/block-layer/codecs/dag-cbor.md) codec and SHA-256 multihash, unless otherwise specified.

### Generic Message Structure

```json
{
  "descriptor": {
    "interface": "Records",
    "method": "Write",
    "messageTimestamp": "2024-01-15T10:30:00.000000Z",
    ...
  },
  "authorization": { ... }
}
```

- Message objects ****MUST**** contain a `descriptor` property, and its value ****MUST**** be a JSON object composed as follows:
  - The object ****MUST**** contain an `interface` property, and its value ****MUST**** be one of: `Records`, `Modules`, or `Messages`.
  - The object ****MUST**** contain a `method` property, and its value ****MUST**** be one of: `Configure`, `Count`, `Delete`, `Query`, `Read`, `Subscribe`, or `Write`.
  - The object ****MUST**** contain a `messageTimestamp` property, and its value ****MUST**** be a UTC ISO 8601 timestamp with exact 6-digit microsecond precision (`YYYY-MM-DDTHH:MM:SS.ffffffZ`, conformant to [[spec:RFC3339]] in UTC `Z` form; leap second `23:59:60` is permitted). Timestamps with non-UTC offsets or other fractional-second lengths ****MUST**** be rejected.
  - Module URIs (`module`) and schema URIs (`schema`) ****MUST**** be normalized URLs (query strings, fragments, and all trailing `/` characters stripped; scheme `http://` prepended if omitted during construction). Unnormalized `module` or `schema` URIs in incoming messages ****MUST**** be rejected with status `400`.
  - Individual interface methods define additional properties in the [Interfaces](#interfaces) section.

- Message objects ****MAY**** contain an `authorization` property. If present, its value ****MUST**** be an [Authorization Model](#message-authorization) object. Messages that require authorization (writes, deletes, configures, etc.) ****MUST**** include this property. Some read, query, count, and subscribe operations on published records or published modules may omit it.

- Message objects ****MAY**** contain an `encodedData` property in **responses** (e.g., `RecordsQuery`, `RecordsSubscribe`, `MessagesQuery`, `MessagesSubscribe`, or embedded `authorDelegatedGrant`/`ownerDelegatedGrant` messages). If present, its value ****MUST**** be a `base64url` encoded string of the record's data. This property is a read-side and embedded-grant optimization: when the data payload is **30,000 bytes or fewer** (`maxDataSizeAllowedToBeEncoded = 30_000`), the DWN ****MAY**** store and return the data inline via `encodedData` rather than requiring a separate `RecordsRead`. The `encodedData` property is ****NOT**** a valid field in wire `RecordsWrite` requests (`records-write.json` enforces `unevaluatedProperties: false`) — when writing records, data ****MUST**** be provided via the data stream (or `params.encodedData` on replicated apply over WebSocket).

- **Message CID computation**: The `messageCid` of any DWN message is the DAG-CBOR SHA-256 Version 1 CID of a shallow copy of the message with the `encodedData` property unconditionally deleted (including when `encodedData` is the empty string `""` for a 0-byte payload).

- **Implementation Constants**:
  - `maxRecordNestingDepth = 10` — maximum physical record nesting depth and `contextId` segment count.
  - `maxDataSizeAllowedToBeEncoded = 30_000` — maximum record byte size eligible for inline `encodedData` and encryption-control payloads.
  - `maxRecordLimit = 1000` — maximum allowed value of `$recordLimit.max`.

::: note
The data CID (`dataCid`) in the descriptor is computed using DAG-PB (UnixFS) Version 1 encoding.
:::

::: note
Since record data is content-addressed using IPFS-compatible CIDs (DAG-PB/UnixFS), nodes ****MAY**** resolve record data from any source that can provide content matching the `dataCid`. The authenticity of the data is verified by recomputing the CID from the received content and comparing it to the `dataCid` in the signed message descriptor.
:::

### Record ID Generation {#recordid-generation}

The [[ref:Record ID]] for a logical record is deterministically generated from the initial `RecordsWrite` message as follows:

1. Construct a JSON object containing all properties of the initial write's `descriptor` plus an `author` property set to the logical DID of the message [[ref:Author]].
2. [DAG-CBOR](https://github.com/ipld/specs/blob/master/block-layer/codecs/dag-cbor.md) encode the composed object.
3. Generate a [Version 1 CID](https://docs.ipfs.io/concepts/content-addressing/#identifier-formats) from the DAG-CBOR encoded object using SHA-256.
4. The stringified CID is the Record ID.

A message is the [[ref:Initial Write]] for a record when its [[ref:Entry ID]] equals its [[ref:Record ID]]. Both are computed using the same formula: `CID({ ...descriptor, author })`.

### Interfaces and Methods

The following table lists all supported interface-method combinations:

| Interface  | Method      | Description |
|------------|-------------|-------------|
| `Records`  | `Write`     | Create or update a record |
| `Records`  | `Read`      | Read a single record by filter (or top-1 by `dateSort`) |
| `Records`  | `Query`     | Query for records matching filters |
| `Records`  | `Subscribe` | Subscribe to real-time record events |
| `Records`  | `Delete`    | Delete a record (tombstone, with optional cascading prune) |
| `Records`  | `Count`     | Count records matching filters |
| `Modules`  | `Configure` | Install or update a module definition |
| `Modules`  | `Query`     | Query installed modules |
| `Messages` | `Read`      | Read any message by its CID |
| `Messages` | `Query`     | Page through the durable message feed |
| `Messages` | `Subscribe` | Subscribe to message-feed events |

### Message Authorization

Messages that require authorization ****MUST**** include an `authorization` property. The authorization model supports multiple layers of signing to handle author signatures, owner retention signatures, and delegated grants.

#### Authorization Model

The `authorization` property, when present, ****MUST**** conform to the interface method's authorization schema (`authorization.json`, `authorization-delegated-grant.json`, or `authorization-owner.json` for `RecordsWrite`):

```json
{
  "authorization": {
    "signature": {
      "payload": "<base64url>",
      "signatures": [{
        "protected": "<base64url>",
        "signature": "<base64url>"
      }]
    },
    "ownerSignature": { ... },
    "authorDelegatedGrant": { ... },
    "ownerDelegatedGrant": { ... }
  }
}
```

- `signature` — A [[spec:RFC7515]] General JSON Web Signature (JWS). This is the direct signer's signature.
- `authorDelegatedGrant` — ****MAY**** be present on `Records*`, `ModulesConfigure`, `MessagesQuery`, and `MessagesSubscribe` messages (`authorization-delegated-grant.json` / `authorization-owner.json`). If present, its value ****MUST**** be a complete data-encoded `RecordsWrite` message (`records-write-data-encoded.json`) representing the [[ref:Delegated Grant]] (`delegated: true`) whose `recipient` equals the direct signer. When present, the logical [[ref:Author]] is extracted from the grantor (`signer`) of `authorDelegatedGrant`, while the [[ref:Requester]] is the direct signer (delegate).
- `ownerSignature` — ****MAY**** be present on `RecordsWrite` messages only (`authorization-owner.json`; requires `signature` to also be present). If present, its value ****MUST**** be a General JWS signed by the DWN [[ref:Tenant]] (or an owner delegate) proving owner retention/consent for a record authored by another DID.
- `ownerDelegatedGrant` — ****MAY**** be present on `RecordsWrite` messages only (`authorization-owner.json`). If present, its value ****MUST**** be a complete data-encoded `RecordsWrite` message representing a [[ref:Delegated Grant]] whose `recipient` equals the signer of `ownerSignature`; the logical owner is extracted from the grantor of `ownerDelegatedGrant`.

#### JWS Signature Structure

Each JWS (General JSON Web Signature) in the authorization model ****MUST**** conform to [[spec:RFC7515]] and be composed as follows:

- The JWS `signatures` array ****MUST**** contain **exactly one** signature entry (`signatures.length === 1`). Multiple signatures in a single authorization JWS are rejected.
- The entry's `protected` header ****MUST**** be a base64url-encoded JSON object containing:
  - `alg` — the signing algorithm (`EdDSA` for `Ed25519`, `ES256K` for `secp256k1`, or `ES256` for `P-256`).
  - `kid` — a [DID URL](https://w3c.github.io/did-core/#example-a-unique-verification-method-in-a-did-document) identifying a verification method in the signer's DID document whose `type` is `"JsonWebKey"` or `"JsonWebKey2020"` (`jwk-verification-method.json`).
- The JWS `payload` ****MUST**** be a base64url-encoded plain JSON object (the Signature Payload).

#### Signature Payload

The signature payload binds the authorization signature to the message descriptor and optionally references grants, delegation, and roles. Two schemas are defined: `generic-signature-payload.json` (used for all non-`RecordsWrite` signatures and for `RecordsWrite.authorization.ownerSignature`) and `records-write-signature-payload.json` (used for `RecordsWrite.authorization.signature`).

**Generic Signature Payload properties:**

- `descriptorCid` — ****MUST**** be present. The stringified CID of the DAG-CBOR encoded `descriptor` object.
- `permissionGrantId` — ****MAY**** be present. The [[ref:Permission Grant]] `recordId` being invoked by a direct `Records` or `Modules` operation.
- `permissionGrantIds` — ****MAY**** be present (on `generic-signature-payload.json` for `Messages` operations). A non-empty array of unique [[ref:Permission Grant]] `recordId` values sorted in ascending lexicographic order.
- `delegatedGrantId` — ****MAY**** be present. The **message CID** (`Message.getCid(delegatedGrant)`) of the embedded `authorDelegatedGrant` or `ownerDelegatedGrant`. `delegatedGrantId` and the corresponding embedded delegated grant ****MUST**** be mutually present or mutually absent. (Implementation note: `ModulesConfigure.create` populates `delegatedGrantId`, whereas `ModulesConfigure.parse` does not currently invoke `validateDelegatedGrantReferentialIntegrity`, unlike `Records*`, `MessagesQuery`, and `MessagesSubscribe`.)
- `moduleRole` — ****MAY**** be present. The [[ref:Module Path]] (or `alias:path` for a composed module role) of the [[ref:Role]] being invoked for module-based authorization.

The author signature payload ****MUST NOT**** contain both `permissionGrantId` and `permissionGrantIds`. `Records` and `Modules` operations that invoke a direct grant ****MUST**** use `permissionGrantId`. `Messages` operations that invoke permission grants ****MUST**** use `permissionGrantIds`, including the single-grant case. `permissionGrantIds` values ****MUST**** be unique and sorted in ascending lexicographic order.

The descriptor and author signature payload grant invocation fields ****MUST**** match identically.

**`RecordsWrite` Author Signature Payload (`records-write-signature-payload.json`):**

In addition to `descriptorCid`, `permissionGrantId`, `delegatedGrantId`, and `moduleRole`, the author signature payload on a `RecordsWrite` ****MUST**** contain:
- `recordId` — the [[ref:Record ID]] of the record.
- `contextId` — the [[ref:Context ID]] of the record (maximum 600 characters).
- `attestationCid` — ****MAY**** be present; when present, ****MUST**** equal the DAG-CBOR CID of the message's `attestation` property.
- `encryptionCid` — ****MUST**** be present if and only if the message includes a top-level `encryption` property, and ****MUST**** equal the DAG-CBOR CID of `message.encryption`.

By contrast, `ownerSignature` on a `RecordsWrite` uses `generic-signature-payload.json`: it carries `descriptorCid` and optional `delegatedGrantId` only (it does not repeat `recordId`, `contextId`, `attestationCid`, `encryptionCid`, `permissionGrantId`, or `moduleRole`).

#### Authorization Evaluation

Message authorization follows a layered model rather than a single flat bypass:

1. **Authentication**: Verify all present JWS signatures (`authorization.signature`, `ownerSignature`, embedded `authorDelegatedGrant` and `ownerDelegatedGrant` signatures, and `attestation`).
2. **Delegation verification (when present)**: Embedded `authorDelegatedGrant` and `ownerDelegatedGrant` messages do **not** bypass target authorization by themselves. Instead, the DWN validates each embedded grant (signature, `delegated: true`, grantor/grantee binding, active window, revocation status, scope, and conditions) to establish that the direct signer is authorized to act as the logical [[ref:Author]] or owner.
3. **Encryption Control gate (when applicable)**: Writes and reads targeting reserved encryption control paths (`$encryption/audience`, `$encryption/delivery`) are evaluated by the [Encryption Control](#encryption-control) authorization rules rather than ordinary module `$actions`.
4. **Target authorization**: Evaluated on the authenticated logical identity:
   - **Owner retention (`RecordsWrite` only)**: If `ownerSignature` is present, its logical owner ****MUST**** match the [[ref:Tenant]]; if so, the write is authorized (after any `authorDelegatedGrant` / `ownerDelegatedGrant` checks pass).
   - **Author is Tenant**: If the logical [[ref:Author]] matches the [[ref:Tenant]] DID, the operation is authorized (except when `RecordsRead` sets `includeReplicationSupport: true`, which still requires role resolution).
   - **Permission Grant**: If `permissionGrantId` or `permissionGrantIds` is present, validate every referenced [[ref:Permission Grant]] against the tenant (grantor), author (grantee), message timestamp, revocation status, scope, and conditions. Plural `permissionGrantIds` sets are all-or-nothing.
   - **Module / Role Authorization**: Evaluate the governing module definition's `$actions` rules for matching `who`/`role` authorization (and, for `RecordsRead` / `RecordsQuery` / `RecordsCount` / `RecordsSubscribe`, published/author/recipient visibility rules as defined in each interface method).
   - **Deny**: If no condition grants authorization, reject with status `401`.

::: note
Anonymous access without `authorization` is permitted for `RecordsRead`, `RecordsQuery`, `RecordsCount`, and `RecordsSubscribe` targeting published records, and for `ModulesQuery` targeting published modules (`published: true`).
:::

#### Attestation

Attestation is an optional feature available only on `RecordsWrite` messages that provides a third-party signature endorsing the record descriptor, separate from the author's authorization signature.

- If present, the `attestation` property ****MUST**** be a [[spec:RFC7515]] General JWS containing **exactly one** signature entry (`signatures.length === 1`).
- The attestation payload ****MUST**** be a JSON object containing strictly `{ "descriptorCid": "<cid>" }` matching the message's `descriptorCid` (no additional properties are permitted).
- Attestation does not grant authorization — it is a content endorsement. The signer DID is indexed as `attester` for `RecordsFilter.attester` queries.

### Response Objects

Each message processed by a [[ref:Decentralized Web Node]] produces a single response object. Messages are processed individually, not batched.

Every response object ****MUST**** contain a `status` property composed as follows:

```json
{
  "status": {
    "code": 409,
    "detail": "ModuleAuthorizationSquashBackstop: ...",
    "errorCode": "ModuleAuthorizationSquashBackstop",
    "info": {
      "squashFloorTimestamp": "2026-06-01T00:00:00.000000Z"
    }
  }
}
```

- `code` — ****MUST**** be an integer HTTP Status Code.
- `detail` — ****MUST**** be a human-readable summary string.
- `errorCode` — ****MAY**** be present on error responses. A machine-readable `DwnErrorCode` string identifying the exact failure condition (populated whenever an error originates from a `DwnError`; omitted on synthesized status replies).
- `info` — ****MAY**** be present alongside `errorCode`. A flat key-value map (`Record<string, string | number | boolean>`) carrying structured machine-readable error metadata — for example:
  - On `GeneralJwsVerifierGetPublicKeyNotFound`: `publicKeyFailure` (`"didResolution"` or `"verificationMethodNotFound"`), plus optional `didResolutionError` and `errorCause`.
  - On `ModuleAuthorizationSquashBackstop`: `squashFloorTimestamp` (the `messageTimestamp` of the governing squash record).

#### Reply Types

Different interface methods return different response shapes. All share the `status` property.

**Generic Reply** — Used for `RecordsWrite`, `RecordsDelete`, and `ModulesConfigure`:
```json
{
  "status": { "code": 202, "detail": "Accepted" },
  "position": {
    "streamId": "<stream-id>",
    "epoch": "<stream-epoch>",
    "position": "42",
    "messageCid": "bafy..."
  }
}
```
- `position` — ****MAY**** be present on successful mutating replies (`202`, `204`). The [[ref:Progress Token]] assigned by the durable replication feed to the committed message.

**Query Reply** — Used for `RecordsQuery` and `ModulesQuery`:
```json
{
  "status": { "code": 200, "detail": "OK" },
  "entries": [ ... ],
  "cursor": { "messageCid": "bafy...", "value": "..." }
}
```
- `entries` — matching message entries. Empty array when no results match.
- `cursor` — optional `PaginationCursor` (`{ messageCid, value }`) on `RecordsQuery` for fetching the next page.

**Read Reply** — Used for `RecordsRead`:

For a live record (`200`):
```json
{
  "status": { "code": 200, "detail": "OK" },
  "entry": {
    "recordsWrite": { ... },
    "initialWrite": { ... },
    "data": "<ReadableStream>"
  },
  "roleRecordId": "bafy...",
  "support": [ ... ]
}
```
- `entry.initialWrite` is included whenever `recordsWrite` is an update (not the initial write), with `encodedData` omitted.
- `entry.data` is omitted when `includeReplicationSupport: true` is requested.
- `roleRecordId` is included when a `moduleRole` resolved to an active role record.
- `support` is included when `includeReplicationSupport: true` is requested (see [RecordsRead Replication Support](#recordsread-replication-support)).

For a deleted record (`404`):
```json
{
  "status": { "code": 404, "detail": "Not Found" },
  "entry": {
    "recordsDelete": { ... },
    "initialWrite": { ... }
  },
  "roleRecordId": "bafy...",
  "support": [ ... ]
}
```

For unavailable local data (`410`):
```json
{
  "status": { "code": 410, "detail": "Record data not available" },
  "entry": {
    "recordsWrite": { ... }
  }
}
```

**Messages Read Reply** — Used for `MessagesRead`:
```json
{
  "status": { "code": 200, "detail": "OK" },
  "entry": {
    "messageCid": "bafy...",
    "message": { ... },
    "data": "<ReadableStream>"
  }
}
```
- `data` is present only when the message is a `RecordsWrite` with available data and the request is not restricted to `metadataOnly` (subtree `Messages/Read` grants omit `data`).

**Messages Query Reply** — Used for `MessagesQuery`:
```json
{
  "status": { "code": 200, "detail": "OK" },
  "entries": [{
    "seq": "42",
    "messageCid": "bafy...",
    "isLatestBaseState": true,
    "module": "https://example.com/modules/chat",
    "message": { ... },
    "initialWrite": { ... },
    "encodedData": "<base64url>"
  }],
  "cursor": {
    "streamId": "<stream-id>",
    "epoch": "<stream-epoch>",
    "position": "42",
    "messageCid": "bafy..."
  },
  "drained": true,
  "fingerprint": "<64-char hex>",
  "roleRecordId": "bafy..."
}
```
- `message`, `initialWrite`, and `encodedData` are omitted when `cidsOnly` is `true`.
- `initialWrite` is populated on `RecordsDelete` entries for role-authorized `MessagesQuery` feeds (with `encodedData` detached).
- `encodedData` is omitted for `metadataOnly` subtree grants.
- `fingerprint` is present only for canonical replication-feed scopes (the full tenant feed or a non-core module-root feed).
- `roleRecordId` is present when authorized via `moduleRole`.
- On a progress-token gap (`410`), the reply includes `error: { code: "ProgressGap", requested, oldestAvailable, latestAvailable, reason }`.

**Subscribe Reply** — Used for `RecordsSubscribe` and `MessagesSubscribe`:
```json
{
  "status": { "code": 200, "detail": "OK" },
  "subscription": {
    "id": "<subscription-id>",
    "close": "<function>"
  },
  "head": {
    "streamId": "<stream-id>",
    "epoch": "<stream-epoch>",
    "position": "42",
    "messageCid": "bafy..."
  },
  "fingerprint": "<64-char hex>"
}
```
- For `RecordsSubscribe` in snapshot mode (no cursor), the reply includes `entries` and an optional pagination `cursor` (`head`, `fingerprint`, and `roleRecordId` are not returned on `RecordsSubscribe`).
- For `MessagesSubscribe`, owner and delegate subscriptions attach `head` (the replication log head captured after subscription activation, or empty-log anchor `{ streamId, epoch, position: "0" }`) and optional `fingerprint` when the filters form a canonical fingerprint scope; role-authorized `MessagesSubscribe` replies omit `head`/`fingerprint` and include `roleRecordId`.
- On a progress-token gap (`410`), the reply includes `error: { code: "ProgressGap", requested, oldestAvailable, latestAvailable, reason }`.
- Events delivered through the subscription callback use a 3-way discriminated union with `type` (`"event"`, `"eose"`, or terminal `"error"`).

**Count Reply** — Used for `RecordsCount`:
```json
{
  "status": { "code": 200, "detail": "OK" },
  "count": 42
}
```

**Replicated Apply Result** — Returned by `Dwn.applyReplicatedMessage` and the `dwn.applyReplicatedMessage` JSON-RPC endpoint:
```json
{
  "result": {
    "kind": "Applied",
    "position": {
      "streamId": "<stream-id>",
      "epoch": "<stream-epoch>",
      "position": "43",
      "messageCid": "bafy..."
    }
  }
}
```
- `kind` is one of `Applied` (with optional `ancestryOnly: true` and `position`), `Duplicate` (with optional `materialized: true`), `Superseded` (with optional `currentWriteMaterialized: true`), `Incomplete` (with `missing: DependencyRef[]`), `Invalid` (with `reason`), or `Deferred` (with `reason`: `"record-data-unavailable" | "resolver-unavailable" | "storage" | "tenant-inactive"`).

#### Status Codes

| Code | Meaning | Used By |
|------|---------|---------|
| **200** | OK — successful read, query, subscribe, or count | Read, Query, Subscribe, Count |
| **202** | Accepted — message stored (or ancestry-only initial write data completed) | Write, Delete, Configure |
| **204** | No Content — initial write accepted without data stream (ancestry-only) | Write (initial write without data) |
| **400** | Bad Request — malformed, schema-invalid, or referentially invalid message | All |
| **401** | Unauthorized — failed authentication, authorization, or inactive tenant | All |
| **404** | Not Found — record, occupant, or message not found (or deleted record on `RecordsRead`) | Read, Delete |
| **409** | Conflict — duplicate CID, older/losing write or delete, or squash backstop | Write, Delete, Configure |
| **410** | Gone — record data unavailable locally (`RecordsRead`) or provided progress token no longer replayable (`ProgressGap`) | RecordsRead, MessagesQuery, MessagesSubscribe, RecordsSubscribe |
| **500** | Internal Server Error — unexpected storage or state consistency failure (e.g., missing initial write for stored update) | All |
| **501** | Not Implemented — EventLog not configured for subscriptions | RecordsSubscribe, MessagesSubscribe |

## Interfaces

### Records

To maximize decentralized app and service interoperability, the Records interface of Decentralized Web Nodes provides a mechanism to store data governed by shared [[ref:Modules]]. By storing data in accordance with a module definition — which specifies schemas, access control rules, encryption policy, visibility limits, and hierarchical structure — apps and services can leverage the same datasets across one another, enabling a cohesive, cross-platform, cross-device, cross-app experience for users. All records ****MUST**** belong to a module.

#### `RecordsRead`

`RecordsRead` messages read a single record from a [[ref:Decentralized Web Node]] using a filter object (the same `RecordsFilter` format as `RecordsQuery`).

##### Descriptor

- The message object ****MUST**** contain a `descriptor` property composed as follows:
  - `interface` — ****MUST**** be `"Records"`.
  - `method` — ****MUST**** be `"Read"`.
  - `messageTimestamp` — ****MUST**** be an ISO 8601 microsecond UTC timestamp.
  - `filter` — ****MUST**** be a `RecordsFilter` object (see [RecordsFilter](#recordsfilter)). Point reads filter by `recordId`; broad reads omit `recordId`.
  - `dateSort` — ****MAY**** be present. Controls the ordering when selecting the single top-1 matching record. Valid camelCase values are the same as [RecordsQuery Date Sort](#date-sort): `createdAscending`, `createdDescending`, `publishedAscending`, `publishedDescending`, `updatedAscending`, `updatedDescending`. When omitted on `RecordsRead`, results default to **`updatedDescending`** (`messageTimestamp` descending — most recently updated first). Combining `filter.published: false` with `publishedAscending` or `publishedDescending` is rejected with status `400`.
  - `permissionGrantId` — ****MAY**** be present.
  - `includeReplicationSupport` — ****MAY**** be present (`boolean`). When `true`, returns a bounded dependency-closure support bundle for role-authorized foreign-context replication instead of the record's payload data stream (see [RecordsRead Replication Support](#recordsread-replication-support)).
- The message ****MAY**** contain an `authorization` property (`authorization-delegated-grant.json`). Published records can be read anonymously without authorization.

::: example RecordsRead - Read by Record ID
```json
{
  "descriptor": {
    "interface": "Records",
    "method": "Read",
    "messageTimestamp": "2024-01-15T10:30:00.000000Z",
    "filter": {
      "recordId": "bafy..."
    }
  }
}
```
:::

##### Point Reads vs. Broad Reads

`RecordsRead` distinguishes **point reads** (`filter.recordId` is present) from **broad reads** (`filter.recordId` is omitted):

- **Point read**: Evaluates the single latest base-state message for `recordId`. If the record is excluded by `$recordLimit` occupancy, returns `404`. If authorization fails, returns `401`.
- **Broad read**: Pages through latest base-state candidates in `dateSort` order (25 candidates per page) and selects the **first** candidate that is both a visible `$recordLimit` occupant and authorized for the requester:
  - Candidates failing `$recordLimit` occupancy are skipped.
  - Candidates failing with an explicit authorization-denial `DwnErrorCode` (encryption-control denial, grant denial, or module-authorization denial) are skipped so the search continues to the next readable candidate across pages.
  - Non-denial errors (e.g., corrupted message, missing module definition, or storage failure) fail closed and are returned immediately rather than skipped.
  - If no readable candidate matches, returns `404 Not Found` (never `401`).

##### Response

**Live record** (status `200`):
```json
{
  "status": { "code": 200, "detail": "OK" },
  "entry": {
    "recordsWrite": { ... },
    "initialWrite": { ... },
    "data": "<ReadableStream>"
  },
  "roleRecordId": "bafy..."
}
```
- `entry.initialWrite` is included whenever `recordsWrite` is an update (not the initial write), with `encodedData` removed. If a live update's initial write is unexpectedly missing from storage, returns status `500` (`RecordsWriteGetInitialWriteNotFound`).
- `entry.data` is decoded from inline `encodedData` (removing `encodedData` from `entry.recordsWrite`) or streamed from the `DataStore`. It is omitted when `includeReplicationSupport: true`.
- `roleRecordId` is included when a `moduleRole` resolved to an active role record.

**Deleted record** (status `404`):
```json
{
  "status": { "code": 404, "detail": "Not Found" },
  "entry": {
    "recordsDelete": { ... },
    "initialWrite": { ... }
  },
  "roleRecordId": "bafy..."
}
```
Authorization for a deleted record evaluates the record's mutable visibility state (`published`) from the newest retained pre-delete write (falling back to `initialWrite`). If a deleted record's `initialWrite` is missing from storage, returns status `400` (`RecordsReadInitialWriteNotFound`). When `includeReplicationSupport !== true`, any stored inline `encodedData` on `entry.initialWrite` is left as stored; when `includeReplicationSupport === true`, `encodedData` is detached from `entry.initialWrite`.

**Record not found** (status `404`):
```json
{
  "status": { "code": 404, "detail": "Not Found" }
}
```

**Data unavailable** (status `410`):
```json
{
  "status": { "code": 410, "detail": "Record data not available" },
  "entry": {
    "recordsWrite": { ... }
  }
}
```
Returned when the `RecordsWrite` message exists in the `MessageStore` without inline `encodedData` and the corresponding bytes are not present in the `DataStore`. The response includes `recordsWrite` so the requester knows the record exists and can attempt retrieval from an alternative endpoint.

##### RecordsRead Replication Support {#recordsread-replication-support}

When `descriptor.includeReplicationSupport` is `true`, `RecordsRead` returns a bounded dependency-closure bundle alongside the matched record (live or deleted) so a foreign participant syncing a shared context can admit the record locally:

- Requires an authenticated context-scoped `moduleRole` invocation resolving to a concrete active role assignment (`roleRecordId` and non-empty `contextIdPrefix`), even if the requester is the tenant or the record is published. Otherwise the DWN ****MUST**** reject the request with status `400` (`RecordsReadReplicationSupportUnsupported`).
- On live records, `entry.data` is omitted and `encodedData` is detached from `entry.recordsWrite`; on deleted records, `encodedData` is detached from `entry.initialWrite`.
- Returns `roleRecordId` and `support: RecordsReadReplicationSupportEntry[]`, where each entry is `{ isLatestBaseState: boolean, message: GenericMessage, encodedData?: string }`:
  1. Governing and active `ModulesConfigure` closure (up to 64 configs, including transitive `uses` dependencies, excluding built-in core modules).
  2. Physical ancestor chain initial writes (excluding the target record itself, `isLatestBaseState: false`, dataless).
  3. The active role assignment record (`isLatestBaseState: true`, with inline `encodedData`) plus its initial write if updated (`isLatestBaseState: false`, dataless).
  4. Author-role initial writes required to replay any role-authored messages in `[target, ...ancestors, delete?]` (`isLatestBaseState: false`, dataless).
  5. Current and envelope-referenced `$encryption/audience` records (up to 16 per kind, with inline `encodedData`) and the requester's matching `$encryption/delivery` record for live reads.

##### Authorization

Authorization is evaluated in the following order:
1. **Encryption Control**: If the matched record is at `$encryption/audience` or `$encryption/delivery`, evaluate [Encryption Control Read Visibility](#encryption-control-read-visibility).
2. **Author Delegate**: If `authorDelegatedGrant` is present, validate the delegated `Records.Read` grant against the concrete matched target record (grantor = logical author, grantee = direct signer, active window, unrevoked, scope covers target's `module`/`modulePath`/`contextId`).
3. **Short-circuit (when `includeReplicationSupport !== true`)**: If `author === tenant` or `descriptor.published === true` — allowed.
4. **Invoked `moduleRole`**: If `signaturePayload.moduleRole` is present, evaluate module role authorization (returning `roleRecordId`).
5. **Tenant / Published**: If `author === tenant` or `descriptor.published === true` — allowed.
6. **Recipient or Author**: If `author === descriptor.recipient` or `author === matchedRecordsWrite.author` — allowed.
7. **Direct Permission Grant**: If `permissionGrantId` is present, validate the `Records.Read` grant against the tenant, author, and target record.
8. **Module Authorization**: Check the governing module's `$actions` rules for `read`.
9. **Deny** with status `401` (or skip candidate on broad reads).

#### `RecordsQuery`

`RecordsQuery` messages query for live records matching specified filters, with support for sorting, pagination, `$recordLimit` occupancy projection, and `$encryption/audience` current-audience projection.

##### Descriptor

- The message object ****MUST**** contain a `descriptor` property composed as follows:
  - `interface` — ****MUST**** be `"Records"`.
  - `method` — ****MUST**** be `"Query"`.
  - `messageTimestamp` — ****MUST**** be an ISO 8601 microsecond UTC timestamp.
  - `filter` — ****MUST**** be a `RecordsFilter` object (see below).
  - `dateSort` — ****MAY**** be present (see [Date Sort](#date-sort)).
  - `pagination` — ****MAY**** be present (see [Pagination](#pagination)).
  - `permissionGrantId` — ****MAY**** be present.
- The message ****MAY**** contain an `authorization` property (`authorization-delegated-grant.json`). Anonymous queries for published records are permitted.

##### RecordsFilter {#recordsfilter}

The `filter` object (`records-filter.json`) ****MUST**** contain at least one property (`minProperties: 1`, `additionalProperties: false`). It ****MAY**** contain any combination of the following:

| Property | Type | Description |
|----------|------|-------------|
| `recordId` | `string` | Exact match on Record ID |
| `author` | `string` or `string[]` | Filter by author DID(s). An array matches any of the listed DIDs. |
| `attester` | `string` | Exact match on attester DID |
| `recipient` | `string` or `string[]` | Filter by recipient DID(s). An array matches any of the listed DIDs. |
| `module` | `string` | Exact match on module URI (normalized) |
| `modulePath` | `string` | Exact match on module path |
| `contextId` | `string` | **Segment-safe subtree match** on context ID (`maxLength: 600`, `^[a-zA-Z0-9]+(\/[a-zA-Z0-9]+)*$`, max 10 segments). Matches `candidate === contextId` or `candidate.startsWith(contextId + "/")`. |
| `schema` | `string` | Exact match on schema URI (normalized) |
| `parentId` | `string` or `string[]` | Exact match on parent record ID, or array of unique non-empty parent record IDs (`minItems: 1`). |
| `dataFormat` | `string` | Exact match on IANA media type |
| `dataCid` | `string` | Exact match on data CID |
| `published` | `boolean` | Filter by publication state |
| `tags` | `object` | Filter by tag values (`minProperties: 1`, see below) |
| `dataSize` | `NumberRangeFilter` | Filter by data size in bytes (`gt`, `gte`, `lt`, `lte`; `gt`↔`gte` and `lt`↔`lte` mutually exclusive) |
| `dateCreated` | `RangeCriterion` | Filter by record creation date range (`{ from?, to? }`) |
| `datePublished` | `RangeCriterion` | Filter by publication date range (`{ from?, to? }`; forbids `published: false`) |
| `dateUpdated` | `RangeCriterion` | Filter by last update date range (`{ from?, to? }`; maps to `messageTimestamp`) |

**Date Range Criteria (`RangeCriterion`)** use `{ from?: date-time, to?: date-time }` (`minProperties: 1`, `additionalProperties: false`), where `from` is **inclusive** (`>=`) and `to` is **exclusive** (`<`).

**Numeric and String Range Filters** (`number-range-filter.json` / `string-range-filter.json`) use `{ gt?, gte?, lt?, lte? }` (`minProperties: 1`, `additionalProperties: false`, `gt` and `gte` mutually exclusive, `lt` and `lte` mutually exclusive).

**Tag Filters** (`tags` property) support:
- Exact match: `{ "tags": { "category": "news" } }` (string, number, or boolean)
- Prefix match: `{ "tags": { "category": { "startsWith": "ne" } } }`
- Range match: `{ "tags": { "priority": { "gte": 1, "lte": 5 } } }` (`NumberRangeFilter` or `StringRangeFilter`)

###### Filter Semantics and Validation

- **`datePublished` implies `published: true`**: Specifying `datePublished` forces `published: true`; combining `datePublished` with `published: false` is rejected by JSON Schema (`400`).
- **`contextId` is segment-safe**: `"abc"` matches `"abc"` and `"abc/def"` but does **not** match `"abcdef"`. Context IDs with more than 10 segments are rejected (`400`).
- **Nested `modulePath` scope requirement**: For `RecordsQuery`, `RecordsCount`, and `RecordsSubscribe`, whenever `filter.modulePath` contains `"/"` (and is not an `$encryption/*` path), the filter ****MUST**** include either `parentId` (with `contextId` omitted) or a valid `contextId` (`<= 10` segments), or the message is rejected with status `400`. (`RecordsSubscribe` permits omitting `contextId`/`parentId` for a bounded snapshot subscription with `cursor === undefined`, `pagination.limit !== undefined`, and no nested `moduleRole`.)
- **Role-authorized collection queries require `filter.modulePath`**: Invoking `moduleRole` on `RecordsQuery`, `RecordsCount`, or `RecordsSubscribe` without `filter.modulePath` is rejected with status `400`.
- **`published: false` + published sort rejected**: On `RecordsRead` and `RecordsQuery`, combining `filter.published: false` with `publishedAscending` or `publishedDescending` is rejected with status `400`.
- **Empty arrays**: If `author` or `recipient` is `[]`, the filter field is ignored as a no-op. (`parentId: []` is schema-rejected by `minItems: 1`.)

##### Date Sort {#date-sort}

The `dateSort` field controls result ordering using camelCase enum values:
- `createdAscending` / `createdDescending` — sort by `dateCreated`
- `publishedAscending` / `publishedDescending` — sort by `datePublished` (implicitly restricts results to `published: true`)
- `updatedAscending` / `updatedDescending` — sort by `messageTimestamp`

If `dateSort` is omitted on `RecordsQuery` or `RecordsSubscribe` (snapshot mode), results ****MUST**** be sorted by `createdAscending`. (On `RecordsRead`, omitting `dateSort` defaults to `updatedDescending`.)

##### Pagination {#pagination}

The `pagination` object supports cursor-based pagination:
- `cursor` — ****MAY**** be present. A `PaginationCursor` (`{ "messageCid": "<cid>", "value": "<string-or-number>" }`, `pagination-cursor.json`) from a previous query response to fetch the next page.
- `limit` — ****MAY**** be present. A number `>= 1` limiting the number of results returned. When omitted, all matching results are returned (no implicit default cap in `dwn-sdk-js`).

##### Response

```json
{
  "status": { "code": 200, "detail": "OK" },
  "entries": [ ... ],
  "cursor": {
    "messageCid": "bafy...",
    "value": "2024-01-15T10:30:00.000000Z"
  }
}
```

- `entries` — an array of matching visible `RecordsWrite` messages after `$recordLimit` occupancy projection, `$encryption/audience` current-audience projection, and encryption-control visibility filtering. Deleted records are excluded. If no results match, `entries` ****MUST**** be an empty array.
- `cursor` — if more matching entries exist beyond `pagination.limit`, contains the `PaginationCursor` for the next page.
- For records that have been updated (the returned `RecordsWrite` is not the [[ref:Initial Write]]), the entry ****MUST**** include an `initialWrite` property containing the record's initial `RecordsWrite` message (with `encodedData` omitted).

##### Authorization

- **Anonymous queries** (no `authorization`): allowed only when the filter permits published records (`filter.published !== false`); ****MUST**** return only published records (and never `$encryption/*` control records).
- **Author Delegate**: If `authorDelegatedGrant` is present, validates the `Records.Read` delegated grant against the filter scope (or via `EncryptionControl.authorizeControlReadRequest` when targeting only `$encryption/*`).
- **Owner queries** (author is [[ref:Tenant]]): returns all matching visible records (subject to `$recordLimit` occupancy and `$encryption/audience` projection).
- **Non-owner queries**: results ****MUST**** be dynamically restricted to the union of visibility categories authorized for the requester:
  1. **Published records** — included unless `filter.published === false`.
  2. **Exact `$encryption/audience` lookup** — when the filter targets the exact audience tuple `(module, modulePath: "$encryption/audience", tags: { module, rolePath, contextId, [keyId] })` (`EncryptionControl.isExactAudienceFilter`, authenticated callers only; `filter.recordId` alone does not unlock unpublished records on `RecordsQuery`/`RecordsCount`/`RecordsSubscribe` and applies only to `RecordsRead`).
  3. **Authored by requester** — unpublished records authored by the requester.
  4. **Addressed to requester** — unpublished records where `recipient` matches the requester.
  5. **Module-role or direct-grant authorized** — unpublished records matching the validated `moduleRole` (`read` action) or `permissionGrantId` (`Records.Read` scope).

::: example RecordsQuery - Query by module and path with pagination
```json
{
  "descriptor": {
    "interface": "Records",
    "method": "Query",
    "messageTimestamp": "2024-01-15T10:30:00.000000Z",
    "filter": {
      "module": "https://example.com/modules/social",
      "modulePath": "thread"
    },
    "dateSort": "createdDescending",
    "pagination": { "limit": 25 }
  },
  "authorization": { ... }
}
```
:::

#### `RecordsWrite`

`RecordsWrite` messages create or update records in a [[ref:Decentralized Web Node]]. A `RecordsWrite` is either an [[ref:Initial Write]] (creating a new record) or an update to an existing record.

##### Message Structure

```json
{
  "recordId": "bafy...",
  "contextId": "bafy.../bafy...",
  "descriptor": {
    "interface": "Records",
    "method": "Write",
    "module": "https://example.com/modules/social",
    "modulePath": "thread/reply",
    "recipient": "did:example:bob",
    "schema": "https://example.com/schemas/reply",
    "tags": { "category": "general", "priority": 1 },
    "parentId": "bafy...",
    "dataCid": "bafy...",
    "dataSize": 1024,
    "dateCreated": "2024-01-15T10:30:00.000000Z",
    "messageTimestamp": "2024-01-15T10:30:00.000000Z",
    "published": false,
    "dataFormat": "application/json",
    "permissionGrantId": "bafy..."
  },
  "authorization": { ... },
  "attestation": { ... },
  "encryption": { ... }
}
```

##### Top-Level Properties

- `recordId` — ****MUST**** be present. The [[ref:Record ID]] of the logical record. For initial writes, generated via [Record ID Generation](#recordid-generation). For updates, ****MUST**** match the initial write's `recordId`.
- `contextId` — ****MUST**** be present. Conforms to `defs.json#/$defs/contextId` (`maxLength: 600`, `^[a-zA-Z0-9]+(\/[a-zA-Z0-9]+)*$`). See [Computed Context IDs](#computed-context-ids).
- `descriptor` — ****MUST**** be present (see below).
- `authorization` — ****MUST**** be present on wire `RecordsWrite` messages (`records-write.json`, `authorization-owner.json`).
- `attestation` — ****MAY**** be present (`general-jws.json`, single signature). See [Attestation](#attestation).
- `encryption` — ****MAY**** be present. Required iff the governing module type declares `encryptionRequired: true` (or for `$encryption/delivery` / `grantKey`), and ****FORBIDDEN**** when `encryptionRequired !== true`. See [Encryption](#encryption).

::: note
`records-write-unidentified.json` defines the shared base schema (`descriptor` and `contextId` required; `recordId` and `authorization` optional). `records-write.json` composes it with `required: ["recordId", "authorization"]` and `unevaluatedProperties: false`. `records-write-data-encoded.json` adds required `encodedData: string` strictly for embedded delegated grants (`authorDelegatedGrant` / `ownerDelegatedGrant`) and response/storage representations. Wire `RecordsWrite` requests ****MUST NOT**** include `encodedData`.
:::

##### Descriptor Properties

- `interface` — ****MUST**** be `"Records"`.
- `method` — ****MUST**** be `"Write"`.
- `messageTimestamp` — ****MUST**** be an ISO 8601 microsecond UTC timestamp. Used for conflict resolution and temporal module lookup. On an [[ref:Initial Write]], ****MUST**** equal `dateCreated` (`400` `RecordsWriteValidateIntegrityDateCreatedMismatch` otherwise). **Mutable**.
- `dateCreated` — ****MUST**** be an ISO 8601 microsecond UTC timestamp set on the initial write (equal to its `messageTimestamp`). **Immutable**.
- `dataFormat` — ****MUST**** be a string (typically an [IANA Media Type](https://www.iana.org/assignments/media-types/media-types.xhtml)). **Mutable**.
- `dataCid` — ****MUST**** be the stringified Version 1 DAG-PB (UnixFS) CID of the stored payload (ciphertext for encrypted records). **Mutable**.
- `dataSize` — ****MUST**** be a non-negative number representing the byte size of the stored payload. **Mutable**.
- `module` — ****MUST**** be present. Normalized module URI. **Immutable**.
- `modulePath` — ****MUST**** be present. Matches `^(?:[a-zA-Z]+(\/[a-zA-Z]+)*|\$encryption\/(?:audience|delivery))$`. **Immutable**.
- `schema` — ****MAY**** be present. Normalized schema URI. **Immutable**.
- `recipient` — ****MAY**** be present. DID string. **Immutable**.
- `parentId` — ****MAY**** be present. Record ID of the physical parent record. **Immutable**.
- `tags` — ****MAY**** be present. Object with `1..10` properties (`minProperties: 1`, `maxProperties: 10`); each value ****MUST**** be a `string`, `number`, `boolean`, array of `1..10` strings, or array of `1..10` numbers. **Mutable**.
- `published` — ****MAY**** be present (`boolean`). **Mutable** — can be toggled between `true` and `false` across updates.
- `datePublished` — ****MUST**** be present when `published` is `true`, and ****MUST NOT**** be present when `published` is `false` or omitted. **Mutable**.
- `permissionGrantId` — ****MAY**** be present. The `recordId` of the [[ref:Permission Grant]] authorizing this write. **Immutable** across updates.
- `squash` — ****MAY**** be present; if present, ****MUST**** be `true`. Marks a squash (snapshot) write. Requires `$squash: true` at the path and ****MUST**** be an [[ref:Initial Write]]. **Immutable**. See [Squash Writes](#squash-writes).

##### Immutable vs. Mutable Properties

The **mutable** descriptor properties are strictly: `dataCid`, `dataSize`, `dataFormat`, `datePublished`, `published`, `messageTimestamp`, and `tags`.

Every other descriptor property — including `module`, `modulePath`, `schema`, `recipient`, `parentId`, `dateCreated`, `squash`, and `permissionGrantId` — is **immutable** and ****MUST NOT**** change between the [[ref:Initial Write]] and subsequent updates (violations are rejected with status `400`).

##### Record Lifecycle and Data Completion

1. **Initial Write (with data)**: First `RecordsWrite` (`entryId === recordId`, `messageTimestamp === dateCreated`) with `dataStream` provided. Stored with `isLatestBaseState: true` (inline `encodedData` if `dataSize <= 30,000`, otherwise in `DataStore`); returns `202 Accepted` with `position`.
2. **Dataless Initial Write (ancestry-only)**: First `RecordsWrite` without `dataStream` (permitted for non-control records). Stored with `isLatestBaseState: false`; returns `204 No Content` with `position`.
3. **Exact-CID Data Completion (`completeData`)**: Re-submitting the exact same initial-write CID with `dataStream` when it is still the sole stored message for `recordId` and has no data validates the data against `dataCid`/`dataSize`, stores the data, promotes `isLatestBaseState: true`, moves its replication feed row to a new `seq` position, and returns `202 Accepted` with the new `position`.
4. **Updates**: Subsequent `RecordsWrite` messages with the same `recordId`. Updates without `dataStream` are allowed when `dataCid`/`dataSize` match the newest existing write and prior data is present. Immutable properties ****MUST**** remain unchanged. Newest `messageTimestamp` wins; equal timestamps break ties by lexicographically greater **message CID** (`Message.compareCid`, computed with `encodedData` stripped — so a distinct re-signed initial write, such as one adding `ownerSignature`, can replace a prior initial write if its `messageCid` is lexicographically greater and no newer update exists). Older/losing writes return `409 Conflict`.
5. **Delete**: A `RecordsDelete` tombstones the record, retaining both `initialWrite` and the newest pre-delete write (stripped of `encodedData`, `isLatestBaseState: false`).
6. **Write after Delete**: On `processMessage`, an incoming `RecordsWrite` is first compared against the newest existing message (including any `RecordsDelete`) by `(messageTimestamp, messageCid)`: an older or equal write returns **`409 Conflict`**, whereas a strictly newer `RecordsWrite` against a tombstoned record is rejected with status **`400`** (`RecordsWriteNotAllowedAfterDelete`). During `applyReplicatedMessage`, a valid write beaten by an existing delete is stored non-latest to preserve tombstone visibility metadata and returns `{ kind: "Superseded" }`.

#### `RecordsSubscribe`

`RecordsSubscribe` creates a real-time subscription to record events (writes and deletes) matching specified filters. It operates in two modes:

- **Snapshot mode** (no `cursor`): Atomically registers the live event listener, queries the current visible state (applying `$recordLimit` occupancy, `$encryption/audience` projection, and encryption-control visibility), and returns both the subscription and initial `entries` (plus optional pagination `cursor`). No EOSE marker is emitted.
- **Cursor mode** (with `cursor` [[ref:Progress Token]]): Delegates to the [[ref:EventLog]] to replay stored matching events after the cursor, emit an EOSE marker, and transition seamlessly to live delivery. `dateSort` and `pagination` are ignored; no `entries` or pagination `cursor` are returned on the reply.

Requires an [[ref:EventLog]] to be configured; otherwise returns status `501` (`RecordsSubscribeEventLogUnimplemented`).

##### Descriptor

- `interface` — ****MUST**** be `"Records"`.
- `method` — ****MUST**** be `"Subscribe"`.
- `messageTimestamp` — ****MUST**** be an ISO 8601 microsecond UTC timestamp.
- `filter` — ****MUST**** be a `RecordsFilter` object. Subject to nested `modulePath` scope validation (with an exception allowing omitted `contextId`/`parentId` when `cursor === undefined`, `pagination.limit !== undefined`, and no nested `moduleRole` is invoked).
- `dateSort` — ****MAY**** be present (snapshot mode only; defaults to `createdAscending`).
- `pagination` — ****MAY**** be present (snapshot mode only).
- `cursor` — ****MAY**** be present. A [[ref:Progress Token]] selecting cursor mode.
- `permissionGrantId` — ****MAY**** be present.
- `authorization` — ****MAY**** be present (`authorization-delegated-grant.json`). Anonymous subscriptions for published records are permitted.

##### Processing and `ProgressGap`

In cursor mode, if the provided `cursor` token is no longer replayable (for example, `stream_mismatch`, `epoch_mismatch`, `token_too_new`, `message_mismatch`, or `token_too_old`), the DWN ****MUST**** return status `410` with:

```json
{
  "status": { "code": 410, "detail": "Progress token gap" },
  "error": {
    "code": "ProgressGap",
    "requested": { ... },
    "oldestAvailable": { ... },
    "latestAvailable": { ... },
    "reason": "epoch_mismatch"
  }
}
```

##### Response

**Snapshot mode** (no `cursor`):
```json
{
  "status": { "code": 200, "detail": "OK" },
  "subscription": {
    "id": "<subscription-id>",
    "close": "<function>"
  },
  "entries": [ ... ],
  "cursor": { "messageCid": "bafy...", "value": "..." }
}
```

**Cursor mode** (with `cursor`):
```json
{
  "status": { "code": 200, "detail": "OK" },
  "subscription": {
    "id": "<subscription-id>",
    "close": "<function>"
  }
}
```

##### Subscription Events

Subscription callbacks receive a 3-way discriminated union (`SubscriptionMessage`) serialized sequentially per subscription:

**Event** (`type: "event"`):
```json
{
  "type": "event",
  "cursor": {
    "streamId": "<stream-id>",
    "epoch": "<stream-epoch>",
    "position": "<monotonic-position>",
    "messageCid": "<message-cid>"
  },
  "seq": "<monotonic-position>",
  "messageCid": "<message-cid>",
  "isLatestBaseState": true,
  "module": "https://example.com/modules/social",
  "encodedData": "<optional-base64url>",
  "event": {
    "message": { ... },
    "initialWrite": { ... }
  }
}
```
- `cursor` — [[ref:Progress Token]] to persist for reconnection.
- `seq`, `messageCid`, `isLatestBaseState`, `module`, `encodedData` — optional top-level feed metadata attached by the durable event log. Inline `encodedData` is carried at the top level and detached from `event.message` and `event.initialWrite`.
- `event.message` — the `RecordsWrite` or `RecordsDelete` message.
- `event.initialWrite` — the [[ref:Initial Write]] for updates and deletes.

**EOSE** (`type: "eose"`): Delivered only in cursor mode after replay completes.
```json
{
  "type": "eose",
  "cursor": {
    "streamId": "<stream-id>",
    "epoch": "<stream-epoch>",
    "position": "<monotonic-position>",
    "messageCid": "<optional-message-cid>"
  }
}
```
- `cursor` — the frozen high-water progress token captured at catch-up start (`bounds.latest`, or the input `cursor` if the tenant log is empty).

**Error** (`type: "error"`): Terminal subscription error; the DWN closes the subscription immediately after emitting it. Clients ****MUST NOT**** treat `cursor` on an error message as an applied checkpoint.
```json
{
  "type": "error",
  "cursor": {
    "streamId": "<stream-id>",
    "epoch": "<stream-epoch>",
    "position": "<monotonic-position>",
    "messageCid": "<optional-message-cid>"
  },
  "error": {
    "code": "RecordsSubscribeDeliveryAuthorizationFailed",
    "detail": "subscription authorization failed during delivery"
  }
}
```
Defined error codes on `RecordsSubscribe`:
- `RecordsSubscribeDeliveryAuthorizationFailed` — terminal grant/role authority loss during delivery revalidation.
- `RecordsSubscribeDeliveryFailed` — transient/retryable delivery revalidation failure (including `GrantAuthorizationGrantNotYetActive` or unexpected store errors).
- `RecordsSubscribeProjectionFailed` — failure while evaluating `$recordLimit` occupancy during event delivery.
- `ProgressGap` — progress gap encountered mid-drain after subscription open.

##### Delivery-Time Authority Revalidation and Projection

Open-time authorization validates grants and module rules against the signed `messageTimestamp`. Before delivering **each** `event` message, the DWN ****MUST**** run a delivery guard:

1. Revalidate dynamic authority against the **current wall time**: any embedded `authorDelegatedGrant`, any invoked direct `permissionGrantId` (re-fetched from storage), and any resolved `moduleRole` (verifying the role record is still active).
2. If authority has been revoked or expired (`DwnError` other than `GrantAuthorizationGrantNotYetActive`), emit terminal `RecordsSubscribeDeliveryAuthorizationFailed` and close the subscription. If `GrantAuthorizationGrantNotYetActive` or a non-`DwnError` occurs, emit `RecordsSubscribeDeliveryFailed` and close.
3. For `RecordsWrite` events, apply encryption-control visibility filtering, current `$encryption/audience` projection, and `$recordLimit` occupancy filtering (silently dropping non-occupant or invisible events; emitting `RecordsSubscribeProjectionFailed` on projection errors).

#### `RecordsDelete`

`RecordsDelete` messages tombstone a record in a [[ref:Decentralized Web Node]]. Encryption control records (`$encryption/audience`, `$encryption/delivery`) cannot be deleted and ****MUST**** be rejected with status `400`.

##### Descriptor

- `interface` — ****MUST**** be `"Records"`.
- `method` — ****MUST**** be `"Delete"`.
- `recordId` — ****MUST**** be the [[ref:Record ID]] of the record to delete.
- `prune` — ****MUST**** be a boolean. When `true`, recursively hard-purges all descendant records across modules via a resumable task and breaks parent ancestry. When `false` (soft delete), tombstones only the specified record while preserving its initial write as parent ancestry for existing or replicated children.
- `messageTimestamp` — ****MUST**** be an ISO 8601 microsecond UTC timestamp.
- `permissionGrantId` — ****MAY**** be present.
- `authorization` — ****MUST**** be present (`authorization-delegated-grant.json`).

##### Delete-Wins Tombstone Lattice and Retained State

1. **Delete wins over writes**: An incoming `RecordsDelete` supersedes any existing `RecordsWrite` regardless of `messageTimestamp`.
2. **Prune wins over soft delete**: Among competing `RecordsDelete` messages for the same `recordId`, `prune: true` ALWAYS beats `prune: false` regardless of `messageTimestamp`. Within the same class (`prune: true` vs. `prune: true`, or `prune: false` vs. `prune: false`), the newer message by `(messageTimestamp, messageCid)` wins; losing deletes receive `409 Conflict`.
3. **Retained pre-delete writes**: When storing a `RecordsDelete` as `isLatestBaseState: true`, the DWN retains **both** the `initialWrite` and the newest pre-delete `RecordsWrite` (stripped of `encodedData`, `isLatestBaseState: false`) so mutable tombstone visibility indexes (`published`, `datePublished`, `tags`) remain consistent across replays.
4. **Soft delete vs. prune ancestry**: A soft delete (`prune: false`) leaves the parent's `initialWrite` usable for parent-chain resolution (`fetchParentRecord`), whereas a `prune: true` tombstone blocks child writes (`ModuleAuthorizationParentRecordNotFound`, classified as `Superseded` during replicated apply). Role lookups treat **any** tombstone (`prune: false` or `prune: true`) as revoking the role.

##### Cascading Prune

When `prune` is `true`, the DWN enqueues a crash-safe resumable task (`ResumableTaskName.RecordsDelete`) that recursively walks all records matching `{ interface: "Records", parentId: recordId }` **without filtering by `module`** (spanning `$ref` cross-module boundaries), deleting grandchildren before children and permanently hard-purging all descendant messages (including their `initialWrite`s) and external data.

::: example RecordsDelete
```json
{
  "descriptor": {
    "interface": "Records",
    "method": "Delete",
    "recordId": "bafy...",
    "prune": false,
    "messageTimestamp": "2024-01-15T12:00:00.000000Z"
  },
  "authorization": { ... }
}
```
:::

#### `RecordsCount`

`RecordsCount` messages return the count of live visible records matching specified filters without returning message payloads. It uses the same `RecordsFilter`, nested-path scope validation, `$recordLimit` occupancy projection, `$encryption/audience` current-audience projection, and authorization rules as `RecordsQuery`.

##### Descriptor

- `interface` — ****MUST**** be `"Records"`.
- `method` — ****MUST**** be `"Count"`.
- `messageTimestamp` — ****MUST**** be an ISO 8601 microsecond UTC timestamp.
- `filter` — ****MUST**** be a `RecordsFilter` object.
- `permissionGrantId` — ****MAY**** be present.
- `authorization` — ****MAY**** be present (`authorization-delegated-grant.json`).

##### Response

```json
{
  "status": { "code": 200, "detail": "OK" },
  "count": 42
}
```

#### Computed Context IDs {#computed-context-ids}

The [[ref:Context ID]] provides a slash-separated chain of physical [[ref:Record ID]]s from the root record to the current record across both single-module and composed (`$ref`) hierarchies:

```
contextId = rootRecordId/childRecordId/grandchildRecordId/...
```

- **Root records** (no physical parent) have `contextId === recordId`.
- **Child records** have `contextId === parentContextId + "/" + recordId`.
- **Bounds**: `contextId` ****MUST**** match `^[a-zA-Z0-9]+(\/[a-zA-Z0-9]+)*$`, ****MUST NOT**** exceed 600 characters, and ****MUST NOT**** exceed **10 physical record levels** (`maxRecordNestingDepth = 10`).
- **Composed `$ref` attachments**: A `$ref` attachment node is virtual and adds **no** segment to `contextId`. A child attached under a `$ref` node appends its `recordId` directly to the referenced physical parent's `contextId`.

##### Example

Given a module with structure `thread > reply > reaction`:

| Record | Record ID | Context ID |
|--------|-----------|------------|
| Thread | `abc123` | `abc123` |
| Reply to thread | `def456` | `abc123/def456` |
| Reaction to reply | `ghi789` | `abc123/def456/ghi789` |

#### Retained Record Processing

Retained messages in the Records interface are `RecordsWrite` and `RecordsDelete` messages that determine the history and current data state of a record.

##### Processing a `RecordsWrite`:

1. Parse and validate JSON Schema, `encryption` / `encryptionCid`, `attestation`, initial-write `messageTimestamp === dateCreated`, and delegated grant referential integrity.
2. Check for an existing message with the exact same `messageCid`:
   - If it exists and is the sole stored message for `recordId`, has no data, and `dataStream` is provided: validate the data against `dataCid`/`dataSize`, store it, and call `completeData()` to promote `isLatestBaseState: true` at a new feed sequence position → return `202 Accepted` + `position`.
   - Otherwise return `409 Conflict`.
3. Compute the message's [[ref:Entry ID]] (`CID({ ...descriptor, author })`).
   - If `entryId === recordId`, this is an [[ref:Initial Write]].
   - Otherwise, fetch the existing initial write (`400` if absent).
4. Validate module referential integrity (reject `$ref` writes even by tenant, verify type/schema/dataFormat/binary encryption policy, verify `modulePath` & `roleAudience` encryption entries, verify physical parent & `contextId`, verify role recipient uniqueness, `$size`, `$tags`, `$immutable`, `$squash` eligibility).
5. Authenticate and authorize the write.
6. For updates, verify all immutable descriptor properties match the initial write (`400` on change).
7. Enforce the squash backstop when `$squash: true` (`409` with `errorCode: "ModuleAuthorizationSquashBackstop"` and `info.squashFloorTimestamp` if `messageTimestamp <= newestSquash.messageTimestamp`).
8. Compare against the newest existing message for `recordId` (whether `RecordsWrite` or `RecordsDelete`) by `(messageTimestamp, messageCid)` (`Message.isNewer`): if the incoming write is not strictly newer, return `409 Conflict`. (A distinct re-signed initial write, e.g. adding `ownerSignature`, may win by lexicographically greater `messageCid` when no newer message exists.)
9. If the newest existing message is a `RecordsDelete`, reject with `400` (`RecordsWriteNotAllowedAfterDelete`).
10. Atomically commit the latest-state transition (`commitLatestState`), demoting retained writes and purging superseded intermediate rows and unreferenced blobs. Return `204 No Content` (dataless initial write) or `202 Accepted` (normal write), with `position`.
11. If `squash: true`, enqueue `ResumableTaskName.RecordsSquash`. Run any core-module `postProcessWrite` hook (e.g., permission revocation cleanup).

##### Processing a `RecordsDelete`:

1. Parse and validate the `RecordsDelete` message (`400` on schema, signature-structure, timestamp, or delegated-grant referential integrity failure).
2. Authenticate the message (`401` if unauthenticated or invalid signature — evaluated before checking whether `recordId` exists).
3. Ensure the record specified by `recordId` exists (`404` if not found).
4. Evaluate the delete-wins tombstone lattice (`Records.isDeleteBeatenByExistingTombstone`): a `RecordsDelete` beats any `RecordsWrite`; `prune: true` beats `prune: false`; within the same class, the newer message by `(messageTimestamp, messageCid)` wins (`409 Conflict` if beaten — evaluated before `$encryption/*` rejection and authorization).
5. Reject deletes targeting `$encryption/*` control records with `400` (`EncryptionControlValidateUnexpectedRecord`), then run `authorizeRecordsDelete` (`401` if unauthorized).
6. Execute `ResumableTaskName.RecordsDelete` (for **both** `prune: false` and `prune: true`) to atomically commit the `RecordsDelete` as `isLatestBaseState: true` — retaining both `initialWrite` and the newest pre-delete `RecordsWrite` (stripped of `encodedData`, `isLatestBaseState: false`), discarding any other intermediate writes and external data, and when `prune: true` recursively hard-purging all descendants across modules.

#### Squash Writes {#squash-writes}

A squash write is a `RecordsWrite` with `squash: true` in its descriptor. Squash writes provide an atomic "snapshot and purge" primitive for module paths that accumulate many records over time — replacing all older sibling records at the same module path and parent context with a single consolidated record.

##### Requirements

1. The module rule set at the record's `modulePath` ****MUST**** declare `$squash: true`. Otherwise reject with status `400` (`ModuleAuthorizationSquashNotEnabled`).
2. A squash write ****MUST**** be an [[ref:Initial Write]] (`entryId === recordId`). Updates with `squash: true` ****MUST**** be rejected with status `400` (`ModuleAuthorizationSquashNotInitialWrite`).
3. **Explicit `squash` authorization**: Non-owner squash writes ****MUST**** be authorized by an explicit `squash` action in `$actions` (or a valid `Records.Write` permission grant). There is **no** fallback to the `create` action — a rule granting only `create` does not authorize a squash write.

##### Processing

When a `RecordsWrite` with `squash: true` is committed, the DWN enqueues a crash-safe resumable task (`ResumableTaskName.RecordsSquash`) that:

1. Queries all sibling records (both `RecordsWrite` and `RecordsDelete`, grouped by `recordId`, excluding the squash record itself) at the same `module`, `modulePath`, and parent context.
2. Permanently hard-purges all messages (including `initialWrite`s) and external data for every sibling whose newest message has `messageTimestamp < squash.descriptor.messageTimestamp`.

No individual delete events are emitted for purged siblings; subscribers and sync peers observe the squash `RecordsWrite` and re-execute the squash purge locally.

##### Squash Backstop — Rejecting Stale Writes

When processing any `RecordsWrite` (squash or non-squash) at a path with `$squash: true`:

1. Find the latest live squash record (`squash: true`, `isLatestBaseState: true`) at the same `module`, `modulePath`, and parent context.
2. If one exists and `incoming.messageTimestamp <= newestSquash.messageTimestamp`, reject with status `409`, `errorCode: "ModuleAuthorizationSquashBackstop"`, and `status.info: { squashFloorTimestamp: newestSquash.descriptor.messageTimestamp }`.

##### Recursive Squash and Interaction with Other Directives

- A subsequent squash write with a newer `messageTimestamp` purges the earlier squash record plus any records written between them, enabling recursive compaction.
- **`$immutable`**: Pairs with `$squash: true` for append-only logs with periodic compaction.
- **`$recordLimit`**: Caps the read-time visible window per direct parent context; squashing reduces the live record count so new records remain inside the visible window.
- **`$ref` composition**: Paths with `$squash: true` (or any path with a `$squash: true` physical ancestor) cannot be targeted by `$ref` attachments in composed modules (`ModulesConfigureInvalidRefTargetSquash`).

### Modules

[[ref:Decentralized Web Nodes]] act as a general substrate for decentralized applications and services. The Modules interface provides a mechanism for declaratively encoding an application's data rules — including record types, hierarchical relationships, cross-module composition, access control, read-time visibility limits, encryption policy, and tag validation. All records in a DWN ****MUST**** belong to a module.

Two built-in **Core Modules** are always present in every DWN instance without requiring tenant installation:
1. **Permissions Module** (`https://identity.foundation/dwn/permissions`) — manages `request`, `grant`, and `grant/revocation` records.
2. **Encryption Module** (`https://identity.foundation/dwn/modules/encryption`) — manages `grantKey` and `wrappedGrantKey` records.

Module definition lookups resolve built-in core modules before consulting tenant-installed `ModulesConfigure` records in the `MessageStore`.

#### `ModulesConfigure`

`ModulesConfigure` messages install or update a module definition in a [[ref:Decentralized Web Node]].

##### Descriptor

- `interface` — ****MUST**** be `"Modules"`.
- `method` — ****MUST**** be `"Configure"`.
- `messageTimestamp` — ****MUST**** be an ISO 8601 microsecond UTC timestamp.
- `definition` — ****MUST**** be a [Module Definition](#module-definitions) object.
- `permissionGrantId` — ****MAY**** be present.
- `authorization` — ****MUST**** be present (`authorization-delegated-grant.json`).

##### Processing Instructions

When processing a `ModulesConfigure` message, a conforming implementation ****MUST**** perform the following steps:

1. **Parse, reserved namespace check, and static validation**: Reject any definition declaring `$encryption` in `types` or anywhere in `structure` with status `400` (`ModulesConfigureReservedEncryptionControlPath`), enforce maximum local nesting depth of `10` (`ModulesConfigureRecordNestingDepthExceeded`), and validate against `modules-configure.json`, `module-definition.json`, and `module-rule-set.json` (Draft 2020-12), plus code-level checks on URL normalization, `uses` (alias regex, unique URIs, no self-reference), `$ref` constraints (root-level only, local children required, no type collision, forbidden directives), `$actions` rules, `$role` rules, `$size` (`max >= min`), `$recordLimit` (`1 <= max <= 1000`, forbidden on `$role`), and `$keyAgreement` requirements.
2. **Authenticate and authorize**: Verify message signatures and authorize via `authorizeModulesConfigure` (tenant, `authorDelegatedGrant`, or `permissionGrantId` with `Modules`/`Configure` scope; `401` on failure).
3. **Composition dependency validation**: Resolve the module dependency graph at `message.descriptor.messageTimestamp` (executed before duplicate-CID and encryption-immutability checks): all referenced `uses` modules ****MUST**** be installed (`ModulesConfigureComposedModuleNotInstalled`), the dependency graph ****MUST NOT**** contain cycles (`ModulesConfigureInvalidUsesCycle`), every `$ref` target ****MUST**** resolve to a valid concrete non-squashable target with distinct canonical `[owningModuleUri, owningModulePath]` and resolved physical depth `<= 10`, and all cross-module `role` and `of` references ****MUST**** resolve cleanly (including `$keyAgreement` on roles referenced by encrypted read rules).
4. **Duplicate check**: If an identical `messageCid` is already stored for the tenant, reject with status `409`.
5. **Encryption policy immutability**: If `encryptionRequired` changes for any surviving path compared to the current newest configuration and any non-control `RecordsWrite` exists at that path whose encryption presence disagrees with the incoming policy, reject with status `400` (`ModulesConfigureEncryptionPolicyImmutable`). Changing encryption policy requires a new versioned module URI.
6. **Same-URI upgrade and reverse-dependent contract checks**:
   - If the incoming configuration becomes the newest active head (`incomingMessageIsNewest`):
     - Also validate its dependency graph against the current active module snapshot.
     - If a previous active configuration exists, enforce [Same-URI Upgrade Compatibility](#module-upgrades) on both the module itself and the transitive closure of all currently installed reverse-dependent modules that reference it via `uses`. Reject breaking updates with status `400` (`ModulesConfigureInvalidUsesUpdate` or `ModulesConfigureIncompatibleContractUpdate`).
   - If the incoming configuration is historical (`incomingMessageIsNewest === false`, i.e., older than an already-stored newer configuration): validate only against its own governing-time dependencies and store it with `isLatestBaseState: false` (`202 Accepted`), without substituting it into current dependents.
7. **Version tracking and conflict resolution**: All `ModulesConfigure` messages for the same `module` URI ****MUST**** be retained so historical temporal governance remains reproducible. The newest configuration by `(messageTimestamp, messageCid)` is marked `isLatestBaseState: true` (demoting any prior head to `false`).
8. **Config-validity reconciliation**: After storing any `ModulesConfigure` (whether active head or historical), re-evaluate stored initial `RecordsWrite` messages for that `module` against the governing module graph for each record's initial `messageTimestamp`:
   - Revalidate only config-owned checks: `$encryption/*` stored-control validity, concrete non-`$ref` path existence, type/schema/dataFormat/binary encryption policy, `$keyAgreement` `modulePath` entry presence, role recipient presence, `$size`, `$tags`, `$squash` eligibility, and static create/squash action allowance (without checking live grants, role records, parent records, or delegates).
   - Classify each record as `valid`, `invalid` (strictly for the explicit set of config-validity `DwnErrorCode`s), or `unknown` (missing dependencies or non-config errors).
   - Preserve `valid` and `unknown` records; purge `invalid` records from local storage without synthesizing a `RecordsDelete` tombstone and without cascading to descendants (each descendant is evaluated independently).

##### Authorization

The author of a `ModulesConfigure` message ****MUST**** be the [[ref:Tenant]], an author delegate holding a valid `Modules.Configure` delegated grant, or hold a direct [[ref:Permission Grant]] with `Modules`/`Configure` scope covering the target module URI.

#### Module Definitions {#module-definitions}

Module Definition objects are declarative rule sets specifying types, hierarchical structure, composition dependencies, access control, size constraints, visibility limits, encryption requirements, and tag schemas.

```json
{
  "module": "https://example.com/modules/social",
  "published": true,
  "$keyAgreement": {
    "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "hSDwCYkwp1R0i33ctD73Wg2_Og0mOBr066SpjqqbTmo" }
  },
  "types": {
    "thread": {
      "schema": "https://example.com/schemas/thread",
      "dataFormats": ["application/json"]
    },
    "reply": {
      "schema": "https://example.com/schemas/reply",
      "dataFormats": ["application/json"],
      "encryptionRequired": true
    },
    "image": {
      "dataFormats": ["image/jpeg", "image/png", "image/gif"]
    },
    "participant": {
      "schema": "https://example.com/schemas/participant",
      "dataFormats": ["application/json"]
    }
  },
  "structure": {
    "thread": {
      "$size": { "max": 10000 },
      "$tags": {
        "$requiredTags": ["category"],
        "$allowUndefinedTags": false,
        "category": { "type": "string" },
        "priority": { "type": "number", "minimum": 1, "maximum": 5 }
      },
      "$actions": [
        { "who": "anyone", "can": ["create", "update", "delete"] },
        { "role": "thread/participant", "can": ["read"] }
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
      "reply": {
        "$size": { "max": 5000 },
        "$keyAgreement": {
          "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "m3HsJL1iLplza9_c3fM4c3B8Q4u8m1p4yQ6wR9vL2nM" }
        },
        "$actions": [
          { "role": "thread/participant", "can": ["create", "read", "update", "delete"] }
        ],
        "image": {
          "$size": { "max": 5000000 },
          "$actions": [
            { "who": "author", "of": "thread/reply", "can": ["create"] },
            { "role": "thread/participant", "can": ["read"] }
          ]
        }
      }
    }
  }
}
```

##### Module Definition Properties

- `module` — ****MUST**** be a normalized URI uniquely identifying the module.
- `published` — ****MUST**** be a boolean. When `true`, the configuration is discoverable via unauthenticated `ModulesQuery`.
- `uses` — ****MAY**** be present. Maps short alias strings (`^[a-zA-Z][a-zA-Z0-9_-]*$`) to normalized external module URIs (`minProperties: 1`, `additionalProperties: false`). A module ****MUST NOT**** reference itself, ****MUST NOT**** map two aliases to the same module URI (`ModulesConfigureDuplicateUsesModule`), and ****MUST NOT**** introduce a transitive dependency cycle (`ModulesConfigureInvalidUsesCycle`).
- `types` — ****MUST**** be an object defining record types (`^[^$].*$` keys only; `$`-prefixed names forbidden). Each value is a [Module Type](#module-types) object.
- `structure` — ****MUST**** be an object defining the hierarchical structure (`^[^$].*$` keys only). Each key ****MUST**** match a type name in `types` unless the node declares `$ref`. Each value is a [Module Rule Set](#module-rule-sets).
- `$keyAgreement` — ****MAY**** be present, and is ****REQUIRED**** when any type sets `encryptionRequired: true`. Publishes the module-scoped X25519 public key for derivation path `["modulePath", "<module-uri>"]`. Modules that declare `$role: true` nodes (even without encrypted application types) also populate `$keyAgreement` so encrypted consumer modules can seal role audiences under the provider's role paths.

##### Module Types {#module-types}

Each type object ****MAY**** contain (`additionalProperties: false`):
- `schema` — Optional normalized schema URI.
- `dataFormats` — Optional non-empty array of media type strings.
- `encryptionRequired` — Optional boolean. Enforces a **strict binary encryption policy**:
  - When `true`, all `RecordsWrite` messages of this type ****MUST**** include top-level `encryption`, the module ****MUST**** declare top-level `$keyAgreement`, and every concrete path for this type ****MUST**** declare `$keyAgreement`.
  - When `false` or omitted, `RecordsWrite` messages of this type ****MUST NOT**** include `encryption` (`ModuleAuthorizationEncryptionNotAllowed`).

##### Module Actions {#module-actions}

The `$actions` array (`minItems: 1`) defines access control rules. Each rule takes one of two forms (`additionalProperties: false`):

**Actor-based rules** (`who`):
```ts
{ "who": "anyone" | "author" | "recipient", "of"?: "<path-or-alias:path>", "can": ModuleAction[] }
```

**Role-based rules** (`role`):
```ts
{ "role": "<path-or-alias:path>", "can": ModuleAction[] }
```

Defined `ModuleAction` values:

| Action | Description |
|--------|-------------|
| `create` | Create a new record (initial write without `squash: true`) |
| `read` | Unified read action covering `RecordsRead` (all actor/role rules), and `RecordsQuery`/`RecordsSubscribe`/`RecordsCount` plus role-authorized `MessagesQuery`/`MessagesSubscribe` (when invoked via `moduleRole`; non-role `read` rules unlock unpublished records on `RecordsRead` only) |
| `update` | Update a record authored by the same DID |
| `co-update` | Update a record authored by any DID (different or same author) |
| `delete` | Delete (`prune: false`) a record authored by the same DID |
| `co-delete` | Delete (`prune: false`) a record authored by any DID |
| `prune` | Cascading delete (`prune: true`) of a record and descendants authored by the same DID |
| `co-prune` | Cascading delete (`prune: true`) of a record and descendants authored by any DID |
| `squash` | Create an initial `RecordsWrite` with `squash: true` at a `$squash: true` path. Requires an explicit `squash` rule — **no fallback to `create`**. |

**Mandatory `$actions` Validation Rules (rejected with `400` on violation):**
1. **`of` rules**:
   - `who: "anyone"` ****MUST NOT**** specify `of` (`ModulesConfigureInvalidActionOfNotAllowed`).
   - `who: "author"` ****MUST**** specify `of` (`ModulesConfigureInvalidActionMissingOf`).
   - `who: "recipient"` with `of` omitted ****MAY**** only grant actions from `["co-update", "co-delete", "co-prune"]` (`ModulesConfigureInvalidRecipientOfAction`).
   - When `of` is present, its target ****MUST**** resolve to the current node or one of its physical ancestors (`ModulesConfigureInvalidActionOfNotAnAncestor`).
2. **Self-mutation requires `create`**: Any action rule granting `update`, `delete`, or `prune` in `can` ****MUST**** also include `create` in the same rule's `can` array (`ModulesConfigureInvalidActionUpdateWithoutCreate`, `ModulesConfigureInvalidActionDeleteWithoutCreate`, `ModulesConfigureInvalidActionPruneWithoutCreate`).
3. **No duplicate rules**: Within a single rule set's `$actions`, no two rules may reference the same canonical role `[owningModuleUri, owningModulePath]` (`ModulesConfigureDuplicateRoleInRuleSet`), and no two actor rules may share the same `(who, canonical of)` (`ModulesConfigureDuplicateActorInRuleSet`).
4. **Encrypted paths forbid `anyone` read**: A path whose type has `encryptionRequired: true` ****MUST NOT**** grant `read` to `who: "anyone"` (`ModulesConfigureInvalidEncryptedAnyoneRead`).
5. **Role issuance guard**: A rule set with `$role: true` ****MUST NOT**** grant `create` or `squash` to `who: "anyone"` (`ModulesConfigureInvalidRoleIssuance`).
6. **Context role preference order**: For a context root path, direct-child `$role: true` rules granting `read` on that path define context-following role preference in `$actions` array order.

##### Module Rule Sets {#module-rule-sets}

Each rule set object in `structure` (`module-rule-set.json`, `additionalProperties: false`) ****MAY**** contain:

- `$actions` — Access control rules (see [Module Actions](#module-actions)).
- `$role` — Boolean. When `true`, records at this path assign [[ref:Role]]s to `descriptor.recipient`:
  - Role records ****MUST**** specify `recipient` (`ModuleAuthorizationRoleMissingRecipient`) and cannot duplicate an existing active role assignment for the same `(module, modulePath, recipient, parentContextId)` (`ModuleAuthorizationDuplicateRoleRecipient`).
  - Role paths ****MUST NOT**** declare `$recordLimit` (`ModulesConfigureInvalidRoleRecordLimit`) and ****MUST NOT**** grant `create` or `squash` to `who: "anyone"` (`ModulesConfigureInvalidRoleIssuance`). Because `collectRolePaths` stops recursing at `$role: true` nodes, nested `$role: true` descendants cannot be referenced by local `$actions` rules (`ModulesConfigureRoleDoesNotExistAtGivenPath`).
  - Any role path referenced with `can: ["read"]` by an encrypted path (locally or across composed modules) ****MUST**** declare `$keyAgreement` (`ModulesConfigureInvalidEncryptedRoleMissingKeyAgreement`).
- `$ref` — Root-level cross-module attachment reference (`^[a-zA-Z][a-zA-Z0-9_-]*:.+$`). See [Module Inheritance and Composition](#module-composition).
- `$size` — `{ min?: number (>= 0), max?: number (>= 0) }` in bytes (`max < min` rejected with `ModulesConfigureInvalidSize`).
- `$tags` — Tag schema enforcement (`minProperties: 1`):
  - `$requiredTags` — array of required tag names.
  - `$allowUndefinedTags` — boolean (defaults to `false` when omitted); undeclared tags are rejected unless `$allowUndefinedTags` is explicitly set to `true`.
  - Per-tag schemas support `type` (`"string" | "number" | "integer" | "boolean" | "array"`), `enum`, `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum`, `minLength`, `maxLength`, `minItems`, `maxItems`, `uniqueItems`, `items`, `contains`, `minContains`, and `maxContains`. Regex `pattern` is intentionally omitted from the tag schema subset for ReDoS and CSP safety.
- `$keyAgreement` — `{ publicKeyJwk }` (OKP/X25519 public JWK) derived for that exact `modulePath`. Required on concrete encrypted paths and on roles referenced by encrypted read rules.
- `$immutable` — Boolean. When `true`, updates (non-initial writes) are rejected with status `400` (`ModuleAuthorizationImmutableRecord`); deletes remain governed by `$actions`.
- `$recordLimit` — Read-time deterministic occupancy limit (`{ "max": <integer> }`, `additionalProperties: false` — no `strategy` property):
  - `max` ****MUST**** be an integer in `[1, 1000]` (`maxRecordLimit = 1000`, else `ModulesConfigureInvalidRecordLimit`).
  - Forbidden on `$role: true` paths (`ModulesConfigureInvalidRoleRecordLimit`) and `$ref` nodes.
  - **Deterministic read-time occupancy semantics**: `$recordLimit` does **not** reject or purge records at write time — all valid writes are stored. At read, query, count, and subscribe time (`RecordsRead`, `RecordsQuery`, `RecordsCount`, `RecordsSubscribe`), live (`isLatestBaseState: true`) `RecordsWrite` candidates at the limited path are partitioned by direct `parentId` (with root records in a single group) and ranked deterministically by **`(dateCreated ASC, recordId ASC)`** (message CID excluded so updates do not shift rank). Only the first `max` records per direct parent group are exposed as visible occupants, evaluated *before* caller filters, sort, and pagination. Deleting a visible occupant automatically promotes the next stored candidate in rank order.
- `$squash` — Boolean (`enum: [true]`). Enables squash writes at this path. See [Squash Writes](#squash-writes).
- `$delivery` — Optional delivery strategy hint (`"direct"` or `"subscribe"`). See [Record Delivery](#record-delivery).
- Nested child keys (`^[^$].*$`) — Non-directive child keys referencing types in `types`, forming nested rule sets up to a maximum resolved physical depth of **10**.

##### Module Inheritance and Composition {#module-composition}

Modules compose across boundaries through explicit `uses` dependencies and root-level `$ref` attachments. Each record keeps one owning module URI, one declared `modulePath`, and one tenant. A dependency never grants implicit access to its records or copies its `$actions` into the composing module.

###### `$ref` Attachment Constraints

1. **Root level only**: `$ref` ****MUST**** appear only at the root level of `structure` (`!modulePath.includes("/")`, else `ModulesConfigureInvalidRefNotAtRoot`). The target path after `:` may be deep (e.g., `"core:notebook/note"`) and may chain through another module's `$ref` to the ultimate concrete record node.
2. **Must have local children**: A `$ref` node ****MUST**** declare at least one non-`$` local child key (`ModulesConfigureInvalidRefWithoutChildren`).
3. **No type collision**: The `$ref` key name ****MUST NOT**** appear in the composing module's local `types` map unless another non-`$ref` record node in `structure` uses that type (`ModulesConfigureInvalidRefTypeCollision`).
4. **Forbidden directives**: A `$ref` node ****MUST NOT**** declare `$role`, `$size`, `$tags`, `$keyAgreement`, `$recordLimit`, `$immutable`, `$delivery`, or `$squash` (`ModulesConfigureInvalidRefNodeHasDirectives`). `$actions` is syntactically permitted on a `$ref` node for validation purposes, but is **inert**: it neither authorizes writes at the `$ref` position nor grants authority over the provider record.
5. **Not writable (even by the tenant)**: A `$ref` node is a virtual attachment point, not a writable record position. Any `RecordsWrite` targeting a `$ref` path in the composing module ****MUST**** be rejected with status `400` (`ModuleAuthorizationRefNodeWriteNotAllowed`) before authentication/authorization — even when authored by the tenant. Records at the referenced parent type are written to the provider module; children attached under the `$ref` node are written to the composing module.
6. **Distinct physical targets**: Two `$ref` nodes in the same module ****MUST NOT**** resolve to the same canonical `[owningModuleUri, owningModulePath]` (`ModulesConfigureDuplicateRefTarget`).
7. **No squashable target or ancestry**: Neither the resolved `$ref` target nor any step in its physical ancestor chain may declare `$squash: true` (`ModulesConfigureInvalidRefTargetSquash`).
8. **10-level physical depth limit**: The resolved physical depth of every node (including all imported physical ancestors across `$ref` hops) ****MUST NOT**** exceed `10` (`ModulesConfigureMaxDepthExceeded`).

###### Physical Ancestry, Cross-Module `of`, and Cross-Module `role`

- A `$ref` node adds **no** segment to `contextId`. For a child `comment` attached under `note: { "$ref": "core:notebook/note" }`, the child's declared `modulePath` is `note/comment`, its `expectedParent` is `[coreUri, "notebook/note"]`, and its physical `contextId` is `<notebookId>/<noteId>/<commentId>`.
- `of` references (`alias:path` or local) resolve to a canonical `[owningModuleUri, owningModulePath]` that ****MUST**** be self or a physical ancestor; runtime actor checks match by **both** `descriptor.module` and `descriptor.modulePath`.
- `role` references (`alias:path` or local) resolve to a canonical `$role: true` node whose physical parent ancestor (if nested) ****MUST**** be self or a physical ancestor of the governed node. Role context prefixes are computed from `role.parentPhysicalDepth`, NOT from declared path segment counts.
- To invoke a cross-module role, clients set `moduleRole` in the signature payload using the composing module's lexical `alias:path` (e.g., `"core:notebook/editor"`).
- `RecordsDelete` with `prune: true` walks `parentId` across module boundaries, cascading into composed children.

##### Same-URI Upgrade Compatibility {#module-upgrades}

When a newer `ModulesConfigure` is installed for an already-configured `module` URI (becoming the active head), the DWN enforces forward-compatible contract preservation:

1. **Self checks (`validateModuleUpgrade`)**:
   - Unused `uses` aliases may be removed, but surviving aliases ****MUST NOT**** be renamed or retargeted to a different URI (`ModulesConfigureInvalidUsesUpdate`).
   - Surviving declared paths ****MUST NOT**** change between concrete record node and `$ref` attachment (`ModulesConfigureIncompatibleContractUpdate`).
   - An existing `$ref` attachment cannot be renamed to another key targeting the same physical parent; retained `$ref` attachments (or any `$ref` path that still has stored records in its subtree) cannot be removed or change their raw `$ref` string, resolved target address, or `physicalAncestors`.
   - A path that was not previously a `$ref` cannot become a `$ref` while stored records exist in its subtree.
2. **Transitive reverse-dependent checks (`validateImportedModuleContracts`)**:
   - Every currently installed module (latest base state) that directly or transitively depends on the upgraded module via `uses` is re-resolved dependencies-first.
   - Every path in each dependent must continue to exist; every `$ref` attachment's contract (`owner`, `ancestors`, `role`, `squash`, `schema`, `formats`, `encrypted`) and every action's resolved role/actor contract must remain identical. Breaking any dependent rejects the upgrade with status `400` (`ModulesConfigureIncompatibleContractUpdate`), even before child records exist.
   - Unrelated policy changes (such as `$size`, `$tags`, `$recordLimit`, `$actions` changes that preserve referenced contracts, or `$keyAgreement` rotation) remain permitted.

##### Module Authorization Evaluation {#module-authorization-evaluation}

When evaluating module rules for an incoming message, the implementation ****MUST**** follow this algorithm:

1. **Temporal governance lookup**: Look up the `ModulesConfigure` for the message's `module` with the greatest `messageTimestamp <= incomingMessage.descriptor.messageTimestamp`. If no configuration has a timestamp less than or equal to the target timestamp, fall back to the **earliest** retained configuration for that module. Resolve the module dependency graph at that timestamp.
2. **Resolve the concrete rule set**: Look up the target `modulePath` in the resolved graph (rejecting `$ref` nodes).
3. **Require `$actions`**: If the rule set has no `$actions`, reject with `401` (`ModuleAuthorizationActionRulesNotFound`).
4. **Map method to required actions**:
   - `RecordsWrite` (initial, `squash !== true`) → `["create"]`
   - `RecordsWrite` (initial, `squash === true`) → `["squash"]` (no fallback to `"create"`)
   - `RecordsWrite` (update, same author as initialWrite) → `["co-update", "update"]`
   - `RecordsWrite` (update, different author) → `["co-update"]`
   - `RecordsRead` (all actor/role rules), and `RecordsQuery`/`RecordsSubscribe`/`RecordsCount` plus role-authorized `MessagesQuery`/`MessagesSubscribe` (role rules only; non-role `$actions` `read` rules do not unlock unpublished records on collection queries/counts/subscribes) → `["read"]`
   - `RecordsDelete` (`prune: false`, same author) → `["co-delete", "delete"]`
   - `RecordsDelete` (`prune: false`, different author) → `["co-delete"]`
   - `RecordsDelete` (`prune: true`, same author) → `["co-prune", "prune"]`
   - `RecordsDelete` (`prune: true`, different author) → `["co-prune"]`
5. **Evaluate `$actions` in order**:
   - Skip any rule whose `can` array does not intersect the required actions.
   - `who: "anyone"` → authorize immediately.
   - Otherwise require an authenticated `author`.
   - If the message invoked `moduleRole`: match **only** a role rule whose resolved canonical role equals the invoked role, and verify an active (non-tombstoned) role record exists for `(owningModuleUri, owningModulePath, recipient: author, contextIdPrefix)`. If no `isLatestBaseState: true` role record matches, `verifyModuleRoleRecord` falls back to any stored non-tombstoned ancestry-only (dataless initial) role write matching the selector so replication-support role closures satisfy replay validation.
   - If `who: "recipient"` with `of` omitted: match when `author === record.descriptor.recipient`.
   - If `who: "author"` or `who: "recipient"` with `of`: walk the physical record chain (across `$ref` boundaries) to find the record matching both `owningModuleUri` and `owningModulePath`, and compare `author` against its author or recipient.
6. If no rule matches, reject with `401` (`ModuleAuthorizationActionNotAllowed`).

#### Record Delivery {#record-delivery}

The `$delivery` directive on a [Module Rule Set](#module-rule-sets) (`"direct"` or `"subscribe"`) is an optional provider-level delivery hint:

- **`"direct"`**: When server-side delivery is enabled (`DeliveryService`, opt-in in `dwn-server`), after processing (`202`) a `RecordsWrite` at a path declaring `$delivery: "direct"`, the server resolves participant DIDs (explicit `recipient`, role holders, and ancestor actors), resolves their DWN endpoints, and forwards the original signed message (and record data when `dataSize > 0`) via `dwn.processMessage` with bounded retries and `409`-as-success idempotency.
- **`"subscribe"`**: Accepted in `module-rule-set.json` as a hint that participant providers should subscribe to the origin DWN for fan-out patterns; server-side subscribe delivery is not yet implemented in `dwn-server`.

Delivery is an optimization for latency only and never replaces durable feed synchronization or followed-context replication.

#### `ModulesQuery`

`ModulesQuery` messages query for installed module configurations (`isLatestBaseState: true`).

##### Descriptor

- `interface` — ****MUST**** be `"Modules"`.
- `method` — ****MUST**** be `"Query"`.
- `messageTimestamp` — ****MUST**** be an ISO 8601 microsecond UTC timestamp.
- `filter` — ****MAY**** be present (`{ "module": "<normalized-uri>" }`).
- `permissionGrantId` — ****MAY**** be present.
- `authorization` — ****MAY**** be present (`authorization.json`).

##### Response

```json
{
  "status": { "code": 200, "detail": "OK" },
  "entries": [ ... ]
}
```
- `entries` — array of latest `ModulesConfigure` messages matching the filter.

##### Authorization

- **Unauthenticated queries**: return only modules with `published: true`.
- **Authenticated queries**: if the author is the [[ref:Tenant]] or holds a valid `Modules.Query` [[ref:Permission Grant]] covering the filter, return all matching modules (published and unpublished). Only three specific authorization errors fall back to returning `published: true` modules: `AuthenticateJwsMissing`, `ModulesQueryUnauthorized` (authenticated non-owner without a grant), and `ModulesGrantAuthorizationQueryModuleScopeMismatch` (valid grant whose `scope.module` does not match the query filter). All other authentication or grant failures (invalid JWS, missing/expired/revoked/mismatched grant) return status `401 Unauthorized`.

::: example ModulesQuery
```json
{
  "descriptor": {
    "interface": "Modules",
    "method": "Query",
    "messageTimestamp": "2024-01-15T10:30:00.000000Z",
    "filter": {
      "module": "https://example.com/modules/social"
    }
  }
}
```
:::

#### DWN Module Language

The following Draft 2020-12 JSON Schemas define the DWN Module Language (`schemas/json-schemas/interface-methods/module-definition.json` and `module-rule-set.json`). All DWN JSON schemas in this specification use JSON Schema Draft 2020-12.

<tab-panels selected-index="0">
<nav>
  <button type="button">Module Definition</button>
  <button type="button">Module Rule Set</button>
</nav>

<section>

::: example Module Definition -- JSON Schema

```json
{
  "$id": "https://identity.foundation/dwn/json-schemas/module-definition.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "module",
    "published",
    "types",
    "structure"
  ],
  "properties": {
    "module": {
      "type": "string"
    },
    "published": {
      "type": "boolean"
    },
    "uses": {
      "$comment": "Maps alias names to external module URIs for composition. Each alias can be used in $ref values and cross-module role/of references using 'alias:path' syntax.",
      "type": "object",
      "minProperties": 1,
      "patternProperties": {
        "^[a-zA-Z][a-zA-Z0-9_-]*$": {
          "type": "string"
        }
      },
      "additionalProperties": false
    },
    "$keyAgreement": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "publicKeyJwk"
      ],
      "properties": {
        "publicKeyJwk": {
          "allOf": [
            {
              "$ref": "https://identity.foundation/dwn/json-schemas/public-jwk.json"
            }
          ],
          "type": "object",
          "required": [
            "kty",
            "crv",
            "x"
          ],
          "properties": {
            "kty": {
              "const": "OKP"
            },
            "crv": {
              "const": "X25519"
            },
            "x": {
              "$ref": "https://identity.foundation/dwn/json-schemas/defs.json#/$defs/base64url"
            }
          }
        }
      }
    },
    "types": {
      "type": "object",
      "additionalProperties": false,
      "patternProperties": {
        "^[^$].*$": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "schema": {
              "type": "string"
            },
            "dataFormats": {
              "type": "array",
              "minItems": 1,
              "items": {
                "type": "string"
              }
            },
            "encryptionRequired": {
              "type": "boolean"
            }
          }
        }
      }
    },
    "structure": {
      "type": "object",
      "additionalProperties": false,
      "patternProperties": {
        "^[^$].*$": {
          "$ref": "https://identity.foundation/dwn/json-schemas/module-rule-set.json"
        }
      }
    }
  }
}
```
:::
</section>

<section>

::: example Module Rule Set -- JSON Schema

```json
{
  "$id": "https://identity.foundation/dwn/json-schemas/module-rule-set.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": false,
  "properties": {
    "$keyAgreement": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "publicKeyJwk"
      ],
      "properties": {
        "publicKeyJwk": {
          "allOf": [
            {
              "$ref": "https://identity.foundation/dwn/json-schemas/public-jwk.json"
            }
          ],
          "type": "object",
          "required": [
            "kty",
            "crv",
            "x"
          ],
          "properties": {
            "kty": {
              "const": "OKP"
            },
            "crv": {
              "const": "X25519"
            },
            "x": {
              "$ref": "https://identity.foundation/dwn/json-schemas/defs.json#/$defs/base64url"
            }
          }
        }
      }
    },
    "$actions": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "oneOf": [
          {
            "required": [
              "who",
              "can"
            ],
            "additionalProperties": false,
            "properties": {
              "who": {
                "type": "string",
                "enum": [
                  "anyone",
                  "author",
                  "recipient"
                ]
              },
              "of": {
                "type": "string"
              },
              "can": {
                "type": "array",
                "minItems": 1,
                "items": {
                  "type": "string",
                  "enum": [
                    "co-delete",
                    "co-prune",
                    "co-update",
                    "create",
                    "delete",
                    "prune",
                    "read",
                    "squash",
                    "update"
                  ]
                }
              }
            }
          },
          {
            "required": [
              "role",
              "can"
            ],
            "additionalProperties": false,
            "properties": {
              "role": {
                "$comment": "Must be the module path of a role record type",
                "type": "string"
              },
              "can": {
                "type": "array",
                "minItems": 1,
                "items": {
                  "type": "string",
                  "enum": [
                    "co-delete",
                    "co-prune",
                    "co-update",
                    "create",
                    "delete",
                    "prune",
                    "read",
                    "squash",
                    "update"
                  ]
                }
              }
            }
          }
        ]
      }
    },
    "$role": {
      "$comment": "When `true`, this turns a record into a role that may be used within a context/sub-context. Role action rules cannot allow `anyone` to create or squash an initial role record, and role paths cannot use `$recordLimit`.",
      "type": "boolean"
    },
    "$ref": {
      "$comment": "Attaches local children to an external record path declared in `uses`. Format: 'alias:typePath'. Explicit $actions are inert at this virtual node; record-policy overrides such as $role, $size, $tags, and $keyAgreement are forbidden.",
      "type": "string",
      "pattern": "^[a-zA-Z][a-zA-Z0-9_-]*:.+$"
    },
    "$size": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "min": {
          "type": "number",
          "minimum": 0
        },
        "max": {
          "type": "number",
          "minimum": 0
        }
      }
    },
    "$recordLimit": {
      "$comment": "Limits visible records within each direct parent context. This directive cannot be combined with `$role`.",
      "type": "object",
      "additionalProperties": false,
      "required": ["max"],
      "properties": {
        "max": {
          "type": "integer",
          "minimum": 1
        }
      }
    },
    "$immutable": {
      "$comment": "When true, records at this module path cannot be updated after initial write",
      "type": "boolean"
    },
    "$delivery": {
      "$comment": "Delivery strategy hint for records at this module path. 'direct' = origin pushes to all participant DWN endpoints; 'subscribe' = participant providers subscribe to the origin DWN.",
      "type": "string",
      "enum": ["direct", "subscribe"]
    },
    "$squash": {
      "$comment": "When true, enables squash writes at this module path — a RecordsWrite with squash: true atomically creates a snapshot and deletes all older sibling records",
      "type": "boolean",
      "enum": [true]
    },
    "$tags": {
      "type": "object",
      "minProperties": 1,
      "properties": {
        "$requiredTags": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "$allowUndefinedTags": {
          "type": "boolean"
        }
      },
      "patternProperties": {
        "^(?!\\$requiredTags$|\\$allowUndefinedTags$).*$": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "type": {
              "enum": ["string", "number", "integer", "boolean", "array"]
            },
            "items": {
              "type": "object",
              "properties": {
                "type": {
                  "enum": ["string", "number", "integer"]
                }
              },
              "patternProperties": {
                "^(enum|minimum|maximum|exclusiveMinimum|exclusiveMaximum|minLength|maxLength)$": {}
              }
            },
            "contains": {
              "type": "object",
              "properties": {
                "type": {
                  "enum": ["string", "number", "integer"]
                }
              },
              "patternProperties": {
                "^(enum|minimum|maximum|exclusiveMinimum|exclusiveMaximum|minLength|maxLength)$": {}
              }
            }
          },
          "patternProperties": {
            "^(enum|minimum|maximum|exclusiveMinimum|exclusiveMaximum|minLength|maxLength|minItems|maxItems|uniqueItems|minContains|maxContains)$": {}
          }
        }
      }
    }
  },
  "patternProperties": {
    "^[^$].*$": {
      "$ref": "https://identity.foundation/dwn/json-schemas/module-rule-set.json"
    }
  }
}
```
:::
</section>
</tab-panels>

### Messages

The Messages interface provides cross-interface operations over the durable replication feed (`RecordsWrite`, `RecordsDelete`, and `ModulesConfigure`). These power durable feed sync, role-authorized foreign-context feeds, individual message fetches, and real-time event subscriptions.

#### Messages Permission Grants

`MessagesRead`, `MessagesQuery`, and `MessagesSubscribe` use `permissionGrantIds` to invoke direct permission grants. The field is a non-empty array of unique grant `recordId` values sorted in ascending lexicographic order (including the single-grant case). `MessagesQuery` and `MessagesSubscribe` also accept `authorDelegatedGrant` (`authorization-delegated-grant.json`).

The same `permissionGrantIds` array ****MUST**** appear in both `descriptor` and the author signature payload. Grant IDs authorize a request; they do not define what data is requested.

When a Messages request invokes `permissionGrantIds`, every referenced grant ****MUST**** pass base validation (grantor = tenant, grantee = author, active window at message timestamp, not revoked, `Messages`/`Read` scope). If any grant in the set is invalid, the entire request ****MUST**** be rejected.

**Grant Granularity and `metadataOnly` Mode:**

- **Unscoped `Messages`/`Read` grant** (no `module`, `modulePath`, or `contextId`): covers all messages and data across the tenant.
- **Module-wide `Messages`/`Read` grant** (`module` present; `modulePath` and `contextId` absent): covers full messages and data for `Records` messages in that module, `ModulesConfigure` messages for that module, `Permissions` module records whose scope/tag targets that module, and `Encryption` module records (`grantKey`, `wrappedGrantKey`) tagged for that module. Enables core-module shadow filter injection on `MessagesQuery` and `MessagesSubscribe`.
- **Subtree `Messages`/`Read` grant** (`module` plus either `modulePath` or `contextId`): covers matching `Records` messages in the boundary-aware subtree across `MessagesRead`, `MessagesQuery`, and `MessagesSubscribe`, **strictly in `metadataOnly` mode**:
  - `MessagesRead` omits `entry.data` and detaches inline `encodedData`.
  - `MessagesQuery` and `MessagesSubscribe` strip `encodedData` and disable core-module shadow filter injection.
  - Subtree grants do ****NOT**** cover `ModulesConfigure` messages and do ****NOT**** cover core module records (`PermissionsModule` or `EncryptionModule`).
  - If a plural `permissionGrantIds` set includes both a non-subtree grant and a subtree grant covering a given filter/target, full access applies for that filter; if only subtree grants cover it, `metadataOnly` applies. On multi-filter `MessagesQuery` and `MessagesSubscribe` requests, `metadataOnly` is OR-aggregated across all filters — if any filter is authorized only by a subtree grant, the entire request executes in `metadataOnly` mode.

#### Role-Authorized Scoped Metadata Feeds {#messages-role-authorization}

`MessagesQuery` and `MessagesSubscribe` also support module-role authorization for foreign-context replication when `permissionGrantIds` is absent and `signaturePayload.moduleRole` is present:

- **Exact filter invariant**: `filters` ****MUST**** be non-empty; every filter ****MUST**** specify `interface: "Records"`, a non-empty `module`, a non-empty exact `modulePath` (never `modulePathPrefix`), and a non-empty `contextIdPrefix`; and all filters ****MUST**** share the exact same `module` and `contextIdPrefix`.
- **Concrete role requirement**: Each filter is evaluated against the governing module's `read` action rules for `moduleRole` and ****MUST**** resolve to a concrete active role assignment (`roleRecordId`). Virtual `$encryption/*` paths are not concrete module nodes and cannot be queried via role-authorized `MessagesQuery`/`MessagesSubscribe` (role holders obtain encryption control records via `RecordsRead` with `includeReplicationSupport: true`).
- **Optional author delegate**: If `authorDelegatedGrant` is present, it is validated via `Messages`/`Read` grant authorization (entering `metadataOnly` mode if the author-to-delegate grant is subtree-scoped).
- **Feed behavior**: Role-authorized `MessagesQuery` and `MessagesSubscribe` disable core-module shadow filter injection and return `roleRecordId` on the reply. `MessagesQuery` attaches `initialWrite` (dataless) to `RecordsDelete` entries. `MessagesSubscribe` omits `head`/`fingerprint`, appends an internal role-wake filter on the role assignment record so role revocation immediately triggers delivery re-authorization, and revalidates both the active role record and any `authorDelegatedGrant` before every delivered event.

#### `MessagesRead`

`MessagesRead` reads any single message by its `messageCid`, regardless of interface.

##### Descriptor

- `interface` — ****MUST**** be `"Messages"`.
- `method` — ****MUST**** be `"Read"`.
- `messageTimestamp` — ****MUST**** be an ISO 8601 microsecond UTC timestamp.
- `messageCid` — ****MUST**** be the CID of the message to read.
- `permissionGrantIds` — ****MAY**** be present.
- `authorization` — ****MUST**** be present (`authorization.json`).

##### Response

```json
{
  "status": { "code": 200, "detail": "OK" },
  "entry": {
    "messageCid": "bafy...",
    "message": { ... },
    "data": "<ReadableStream>"
  }
}
```

- `data` is present only if the message is a `RecordsWrite` with available data and the request is not restricted to `metadataOnly`.
- If the message is not found, returns status `404`.

##### Authorization

Authorized when `author === tenant` or when at least one grant in `permissionGrantIds` covers the requested message:
- `RecordsWrite` and `RecordsDelete` (classified by the record's newest retained `RecordsWrite`) are matched against grant scope (`module`, optional subtree `modulePath`/`contextId`).
- `ModulesConfigure` requires an unscoped or matching module-wide grant (never subtree grants).
- `Permissions` module records are matched by their embedded permission scope (unscoped or matching module-wide grant).
- `Encryption` module records (`grantKey`, `wrappedGrantKey`) are matched by their `tags.{module, modulePath, contextId}` (unscoped or matching module-wide grant).
- Source-module `$encryption/audience` and `$encryption/delivery` records share their owning application module's URI and are covered by unscoped or matching module-wide grants.

#### `MessagesQuery`

`MessagesQuery` pages through the DWN's durable message feed in commit order, supporting progress-token resumption, CID-only inventory pages, canonical-scope replication fingerprints, and role-authorized context feeds.

##### Descriptor

- `interface` — ****MUST**** be `"Messages"`.
- `method` — ****MUST**** be `"Query"`.
- `messageTimestamp` — ****MUST**** be an ISO 8601 microsecond UTC timestamp.
- `filters` — ****MUST**** be an array of `MessagesFilter` objects. An empty array requests the full tenant feed (authorized only for the tenant or an unscoped `Messages`/`Read` grant).
- `cursor` — ****MAY**** be present. A [[ref:Progress Token]] from a prior feed response; returns entries strictly after `cursor.position`.
- `limit` — ****MAY**** be present. An integer `>= 0`.
- `cidsOnly` — ****MAY**** be present. When `true`, omits `message`, `initialWrite`, and `encodedData`.
- `permissionGrantIds` — ****MAY**** be present.
- `authorization` — ****MUST**** be present (`authorization-delegated-grant.json`).

##### MessagesFilter {#messagesfilter}

Used by both `MessagesQuery` and `MessagesSubscribe` (`messages-filter.json`, `minProperties: 1`, `additionalProperties: false`, `modulePath` and `modulePathPrefix` mutually exclusive):

| Property | Type | Description |
|----------|------|-------------|
| `interface` | `string` | Filter by interface name: `Messages`, `Modules`, or `Records`. |
| `method` | `string` | Filter by state-mutating method: `Configure`, `Delete`, or `Write`. |
| `module` | `string` | Exact match on normalized module URI. |
| `modulePath` | `string` | Exact match on module path (mutually exclusive with `modulePathPrefix`). |
| `modulePathPrefix` | `string` | Boundary-aware module path prefix (`candidate === prefix` or `candidate.startsWith(prefix + "/")`). |
| `contextIdPrefix` | `string` | Boundary-aware context ID prefix (`candidate === prefix` or `candidate.startsWith(prefix + "/")`). |
| `messageTimestamp` | `RangeCriterion` | Filter by message timestamp range (`{ from?, to? }`). |

Multiple filters use OR semantics. When `includeShadowFilters` is active (owner or non-subtree delegate), each filter naming `module` automatically expands with shadow filters for:
1. `PermissionsModule` records with `tag.module === filter.module`;
2. `EncryptionModule` records with `tag.module === filter.module`;
3. `ModulesConfigure` for `filter.module` whenever the filter also narrows by `modulePath`, `modulePathPrefix`, or `contextIdPrefix`.

##### Response

```json
{
  "status": { "code": 200, "detail": "OK" },
  "entries": [{
    "seq": "42",
    "messageCid": "bafy...",
    "isLatestBaseState": true,
    "module": "https://example.com/modules/chat",
    "message": { ... },
    "initialWrite": { ... },
    "encodedData": "<base64url>"
  }],
  "cursor": {
    "streamId": "<stream-id>",
    "epoch": "<stream-epoch>",
    "position": "42",
    "messageCid": "bafy..."
  },
  "drained": true,
  "fingerprint": "<64-char hex>",
  "roleRecordId": "bafy..."
}
```

- `initialWrite` is populated only on `RecordsDelete` entries for role-authorized `MessagesQuery` feeds (with `encodedData` detached).
- On an empty tenant log (`head === 0`) when `cursor` is omitted, returns `entries: []`, `cursor: { streamId, epoch, position: "0" }` (omitting `messageCid`), and `drained: true`.
- If the provided `cursor` is no longer replayable, returns status `410` with `error: { code: "ProgressGap", requested, oldestAvailable, latestAvailable, reason }`.

#### `MessagesSubscribe`

`MessagesSubscribe` creates a real-time subscription to message-feed events (`RecordsWrite`, `RecordsDelete`, `ModulesConfigure`) matching specified `MessagesFilter`s. Requires an [[ref:EventLog]] (`501` if unconfigured).

##### Descriptor

- `interface` — ****MUST**** be `"Messages"`.
- `method` — ****MUST**** be `"Subscribe"`.
- `messageTimestamp` — ****MUST**** be an ISO 8601 microsecond UTC timestamp.
- `filters` — ****MUST**** be an array of `MessagesFilter` objects.
- `cursor` — ****MAY**** be present. A [[ref:Progress Token]] for replay + EOSE + live delivery; when absent, delivers live events only.
- `permissionGrantIds` — ****MAY**** be present.
- `authorization` — ****MUST**** be present (`authorization-delegated-grant.json`).

##### Response

```json
{
  "status": { "code": 200, "detail": "OK" },
  "subscription": {
    "id": "<subscription-id>",
    "close": "<function>"
  },
  "head": {
    "streamId": "<stream-id>",
    "epoch": "<stream-epoch>",
    "position": "42",
    "messageCid": "bafy..."
  },
  "fingerprint": "<64-char hex>"
}
```

- **Subscribe-reply feed snapshot (owner & delegate subscriptions)**: After registering the live listener, the DWN captures the replication log `head` (using `{ streamId, epoch, position: "0" }` when the tenant log is empty) and then computes the canonical-scope `fingerprint` (if applicable). Both are attached atomically to the reply (best-effort; omitted on role-authorized subscriptions). Capturing `head` before `fingerprint` guarantees any concurrent write surfaces as a fingerprint mismatch rather than a silent skip.
- **Role-authorized subscriptions**: Omit `head`/`fingerprint` and include `roleRecordId`.
- **`ProgressGap` (`410`)**: Returns `{ status: { code: 410, detail: "Progress token gap" }, error: { code: "ProgressGap", requested, oldestAvailable, latestAvailable, reason } }`.

##### Subscription Events

Uses the same 3-way `SubscriptionMessage` union (`event`, `eose`, `error`) as `RecordsSubscribe`:
- **`event`**: Carries `cursor`, optional top-level feed metadata (`seq`, `messageCid`, `isLatestBaseState`, `module`, `encodedData`), and `event: { message, initialWrite? }`. For `metadataOnly` subscriptions, `encodedData` is stripped from `event.message`, `event.initialWrite`, and top-level `encodedData`.
- **`eose`**: Emitted in cursor mode once replay reaches `frozenCursor` (`bounds.latest`, or input `cursor` if the log is empty).
- **`error`**: Terminal error closing the subscription (`MessagesSubscribeDeliveryAuthorizationFailed`, `MessagesSubscribeDeliveryFailed`, or `ProgressGap` mid-drain).

Before delivering each event, delegated and role-authorized subscriptions revalidate their invoked grant set, `authorDelegatedGrant`, and/or active role record against current wall time. Unlike `RecordsSubscribe` (which classifies `GrantAuthorizationGrantNotYetActive` as retryable `RecordsSubscribeDeliveryFailed`), `MessagesSubscribe` treats any `DwnError` during delivery re-authorization (including `GrantAuthorizationGrantNotYetActive`) as terminal `MessagesSubscribeDeliveryAuthorizationFailed`.

### Sync

Sync between DWN instances is implemented as durable message-feed replication using `MessagesQuery`, `MessagesSubscribe`, `MessagesRead`, `RecordsRead` (with `includeReplicationSupport`), and `Dwn.applyReplicatedMessage` (exposed over transport as `dwn.applyReplicatedMessage`). This implementation does not expose `MessagesSync` or maintain a Sparse Merkle Tree.

#### Replication Feed

The replication feed is integrated directly into `MessageStore` (`MessageStore extends ReplicationFeedReader`):

- Each newly stored unique `messageCid` for a tenant receives a monotonic decimal `seq` position (`1`, `2`, ...).
- Duplicate inserts of an already-stored `messageCid` return `{ status: "duplicate" }` without allocating a new `seq`.
- `commitLatestState` atomically inserts a new message, demotes retained writes in place (keeping their original `seq`), deletes displaced rows, and folds all fingerprint deltas in a single batch/transaction.
- **`completeData(tenant, messageCid, indexes, encodedData?)`**: When a sole ancestry-only (dataless initial) `RecordsWrite` receives its data, `completeData` atomically **moves its live feed row to a new sequence position** (`head + 1`) and publishes a wake event so resumed feed readers observe the completed data while fresh replays see the completed record once.
- Removed rows leave sparse gaps; consumers ****MUST**** treat progress tokens as high-water cursors, never contiguous counts.
- Required store operations: `logRead(tenant, { cursor, filters, limit })`, `logBounds(tenant)` (returns `{ oldest: position "0", latest: head }` or `undefined` when `head === 0`), `fingerprint(tenant, scopes)`, and `epoch()`.
- `streamId` is the first 8 bytes of `SHA-256(UTF-8(tenantDid))` encoded as 16-char lowercase hex. `epoch` is a persisted UUID generation value.
- `DurableEventLog` pairs the durable feed with wake publishers (`EventEmitterWakePublisher` and `BroadcastChannelWakePublisher` for sibling browser contexts) plus periodic idle redrains (default `30_000` ms).
- Feed readers reject unreplayable cursors with `410 ProgressGap` and `reason` in: `stream_mismatch`, `epoch_mismatch`, `token_too_new`, `message_mismatch`, or `token_too_old`.

#### Replication Fingerprints {#replication-fingerprints}

A replication fingerprint is a 32-byte XOR fold over `SHA-256(UTF-8(messageCid))` contributions, encoded as a 64-character lowercase hexadecimal string. Fingerprint scopes are immutable across index/data updates (`MessageStoreFingerprintScopeMutation`).

Maintained fingerprint domains:
- Global domain `""` — every retained feed message for the tenant.
- Module domain `"module:<moduleUri>"` — messages indexed with that module URI.
- Permission domain `"perm:<moduleUri>"` — `PermissionsModule` records tagged with `tag.module = <moduleUri>`.
- Encryption domain `"enc:<moduleUri>"` — `EncryptionModule` records tagged with `tag.module = <moduleUri>`.

`Messages.computeFingerprintScopes(filters)` returns fingerprint scopes ONLY for canonical sync scopes:
- Empty `filters: []` → `[""]`.
- Every filter is strictly `{ "module": "<uri>" }` and **none** of the URIs is a built-in core module (`PermissionsModule` or `EncryptionModule`) → returns `["module:<uri>", "perm:<uri>", "enc:<uri>"]` for each unique module. If any filter names a core module, `computeFingerprintScopes` fails closed and returns `undefined` (no fingerprint).
- Any narrower filter (`interface`, `method`, `modulePath`, `modulePathPrefix`, `contextIdPrefix`, `messageTimestamp`) returns `undefined`.

#### Sync Scopes and Link Identity

The sync engine supports three canonical `SyncScope` variants:
1. **`full`** (`{ kind: "full" }`) — full tenant feed (`filters: []`).
2. **`moduleSet`** (`{ kind: "moduleSet", modules: NonEmptyStringArray }`) — canonical sorted union of module-root feeds (`{ module: uri }`).
3. **`context`** (`{ kind: "context", module: string, contextId: string, modulePaths: NonEmptyStringArray }`) — role-authorized pull-only foreign context feed (`{ interface: "Records", module, modulePath, contextIdPrefix: contextId }` per path).

Deterministic identities (unpadded base64url SHA-256 of canonical sorted-key JSON):
- **`projectionId`** (`version: "replication-log-feed-v1"`): hashes `{ scope: canonicalScope, tenantDid, version }`. Excludes endpoint URL and grant IDs.
- **`authorizationEpoch`** (`version: "messages-read-grants-v1"`):
  - `owner`: `{ kind: "owner", version }`
  - `delegate`: `{ delegateDid, grants: [{ dateExpires, dateGranted, id }, ...], kind: "delegate", version }`
  - `role`: `{ actorDid, kind: "role", moduleRole, roleRecordId, version }` (role links additionally bind the exact `remoteEndpoint` into current link identity).

#### Followed Contexts and Composed Extensions

Foreign participants follow shared contexts via `followSource` using pull-only role authorization (`SyncAuthorization.kind === "role"`):
1. Issues `RecordsRead` with `includeReplicationSupport: true` (and parallel data read when needed) to fetch and verify the context root, module graph, ancestor chain, active role assignment (`roleRecordId`), author role proofs, and `$encryption/audience` + `$encryption/delivery` records.
2. Persists a `FollowedSyncSource` row keyed by `roleRecordId` with a local `acceptanceId`, pinned `remoteEndpoint`, and a `modules` map covering the root module and any explicitly selected composed consumer modules (`$ref` extensions).
3. Each verified composed consumer module gets its own `context` replication link at the root's accepted `remoteEndpoint` after verifying its published `ModulesConfigure` graph, exact attachment, readable paths (`resolveModuleRoleScope`), delegated grants (when delegated), and role feed probe (`MessagesQuery` with `moduleRole`, verifying `reply.roleRecordId`). Missing optional extensions remain `null` without blocking the root.

#### Replicated Apply {#replicated-apply}

`Dwn.applyReplicatedMessage(tenant, message, options?)` (where `options` carries optional `dataStream` and `includeMaterializationConfirmation?: boolean`) is the DWN admission surface for sync. It maps processing outcomes to a structured `ReplicationApplyResult`:

| `kind` | Additional Fields | Meaning |
|---|---|---|
| `Applied` | `ancestryOnly?: true`, `position?: ProgressToken` | Message was accepted (`202`, or `204` sets `ancestryOnly: true`). Completing an ancestry-only write returns `Applied` without `ancestryOnly` and with the new `position`. |
| `Duplicate` | `materialized?: true` | Exact `messageCid` is already stored (idempotent success). `materialized: true` is set when `includeMaterializationConfirmation: true` (or a data-bearing replay) confirms the exact record's data is stored locally. |
| `Superseded` | `currentWriteMaterialized?: true` | Valid message beaten by newer state, a delete (for which the beaten write is still stored non-latest to refresh tombstone visibility indexes), or a locally pruned ancestor (`isRecordPruned`). `currentWriteMaterialized: true` is set when `includeMaterializationConfirmation: true` confirms a newer current write has data. |
| `Incomplete` | `missing: DependencyRef[]` | Destination lacks prerequisite dependencies to validate or admit the message. |
| `Invalid` | `reason: string` | Terminally invalid for the destination. |
| `Deferred` | `reason`: `"record-data-unavailable" \| "resolver-unavailable" \| "storage" \| "tenant-inactive"` | Temporary failure; retryable without terminal dead-lettering. |

Structured `DependencyRef` types (each carrying optional `messageCid` and `terminal?: boolean`):
- `Module` (`{ type: "Module", module }`) — missing governing or composed `ModulesConfigure`.
- `InitialWrite` (`{ type: "InitialWrite", recordId, module? }`) — missing initial write for an update or delete.
- `Parent` (`{ type: "Parent", recordId, module }`) — missing direct parent record.
- `Ancestor` (`{ type: "Ancestor", recordId, module? }`) — missing ancestor record (all missing segments of `contextId` are layer-batched root-first into a single `Incomplete` reply; `module` is omitted if the ancestor cannot be mapped in the resolved module graph).
- `Role` (`{ type: "Role", module, modulePath, recipient, contextPrefix? }`) — missing active module role record.
- `Grant` (`{ type: "Grant", permissionGrantId }`) — missing invoked permission grant (including a missing grant referenced by `grantKey`/`wrappedGrantKey`).
- `EncryptionControl` (`{ type: "EncryptionControl", module, modulePath: "$encryption/audience" | "$encryption/delivery", tags?, recipient? }`) — missing source-module encryption control record.
- `RecordData` (`{ type: "RecordData", recordId, dataCid, module? }`) — missing prior record data required for an update.

#### Reconciliation Flow and Live Sync

Sync agents perform bidirectional reconciliation (pull and push, each with independent checkpoints) for owner/delegate links and pull-only reconciliation for role links:

1. **Startup paired subscription snapshot**: For owner/delegate links, live sync opens cursorless `MessagesSubscribe` subscriptions on both remote and local DWNs and compares their reply `{ head, fingerprint }` snapshots. Equal fingerprints with valid heads establish both checkpoints immediately without paging `MessagesQuery`; otherwise durable feed reconciliation runs from persisted checkpoints.
2. **Cursorless live subscriptions**: Live remote pull and local push subscriptions subscribe at the live head (no `cursor` on open or reconnect). On transport reconnection, the agent schedules durable `pull` and `push` reconciliation passes from persisted checkpoints to close any gap.
3. **Live pull & local push wakes**: Complete remote socket events (`isLatestBaseState !== undefined`) are admitted directly in order through the per-link `SyncLinkExecutor`, advancing the pull checkpoint per event and gating WebSocket `rpc.ack` on handler completion. Local live push events set a coalesced `'push'` work mark triggering a durable local-feed push pass from the push checkpoint.
4. **Durable feed reconciliation**: Pages `MessagesQuery` (default `limit: 100`, dynamically switching between `cidsOnly: true` and `cidsOnly: false` based on missing CIDs), fetches missing large payloads/dependencies via `MessagesRead` (or `RecordsRead` with `includeReplicationSupport`), orders closures topologically (`MAX_ADMISSION_PASSES = 128`), and pushes/admits via `dwn.applyReplicatedMessage` (over HTTP or eligible WebSocket frames).
5. **Probe-first settle checks & echo suppression**: Periodic settle checks default to **5 minutes** (`"5m"`), probing remote and local fingerprints (`cidsOnly: true, limit: 1`) before reconciling. Bidirectional echo suppression tracks recently pulled and pushed CIDs per `(tenantDid, messageCid, remoteEndpoint)` (60s TTL, 10,000-entry cap per direction). `drainTo(endpoint)` verifies two consecutive stable convergence snapshots before completing.

#### Health, Quota Blocks, Deferred Pulls, Dead Letters, and Repair

- **Quota blocks**: Remote quota rejections (`TenantMessageQuotaExceeded`, `TenantStorageQuotaExceeded`) are persisted as durable quota blocks with exponential probe backoff (`30s`, `1m`, `5m`, `15m`, `30m`), allowing the push checkpoint to advance past blocked roots while explaining known omissions during fingerprint comparison (`RemoteSyncStatus.state = "quota-blocked"`).
- **Deferred pulls**: Temporarily unadmittable remote roots hold the pull checkpoint until they succeed, disappear, or exceed `24 hours` (at which point ordinary links dead-letter them with `errorCode: "Deferred"` and advance; **role links never dead-letter deferred pulls**).
- **Dead letters**: Terminal admission failures keyed by `(tenantDid, messageCid, remoteEndpoint)`, automatically cleared when the CID later succeeds.
- **Repair & pause policy**: Transient failures trigger bounded repair (`DEFAULT_MAX_REPAIR_ATTEMPTS = 3`, backoff `1s / 3s / 10s`) closing subscriptions, reconciling from current checkpoints (resetting only on `410 ProgressGap`), and reopening subscriptions. Exhausting transient repair keeps the link in `repairing` (retried on settle checks or `retryRemoteNow`). A link transitions to **`paused`** only on terminal authorization/role loss or **3 consecutive identical unexplained verified fingerprint mismatches** (which reset both checkpoints on mismatch).

::: note
The agent codebase also implements a request-bounded next-generation sync engine (`sync-next`) that advances pull and push checkpoints per bounded page (up to 100 entries) while atomically retaining unresolved remote roots in an inbound quarantine store (`10,000` entries / `64 MiB` per tenant) and failed outbound entries as endpoint-specific delivery obligations (`10,000` per link), retrying pending rows explicitly using `applyReplicatedMessage(..., { includeMaterializationConfirmation: true })` under a shared remote-request budget.
:::

## Permissions

Permissions are managed via a built-in Core Module at **`https://identity.foundation/dwn/permissions`**. This module defines three immutable record types — `request`, `grant`, and `grant/revocation` (nested) — that together form a complete authorization and delegation system. Because it is a built-in core module, every DWN enforces it automatically without requiring tenant `ModulesConfigure` installation.

### Permissions Module Definition

```json
{
  "published": true,
  "module": "https://identity.foundation/dwn/permissions",
  "types": {
    "request": {
      "dataFormats": ["application/json"]
    },
    "grant": {
      "dataFormats": ["application/json"]
    },
    "revocation": {
      "dataFormats": ["application/json"]
    }
  },
  "structure": {
    "request": {
      "$immutable": true,
      "$size": { "max": 10000 },
      "$actions": [
        { "who": "anyone", "can": ["create"] }
      ]
    },
    "grant": {
      "$immutable": true,
      "$size": { "max": 10000 },
      "$actions": [
        { "who": "recipient", "of": "grant", "can": ["read"] }
      ],
      "revocation": {
        "$immutable": true,
        "$size": { "max": 10000 },
        "$actions": [
          { "who": "anyone", "can": ["read"] }
        ]
      }
    }
  }
}
```

All three paths declare `$immutable: true` so grant scopes, session metadata, and `tags.module` (which determine replication fingerprint domains) cannot mutate after initial creation.

### PermissionRequest

A `PermissionRequest` is a `RecordsWrite` to `https://identity.foundation/dwn/permissions` at `modulePath: "request"`. Any DID can submit a permission request to another DID's DWN.

The data payload ****MUST**** validate against `https://identity.foundation/dwn/json-schemas/permission-request-data.json` (`PermissionRequestData`):

- `delegated` — ****MUST**** be a boolean. When `true`, requests a [[ref:Delegated Grant]].
- `scope` — ****MUST**** be a [Permission Scope](#permission-scopes) object.
- `description` — ****MAY**** be present (`string`).
- `conditions` — ****MAY**** be present ([Permission Conditions](#permission-conditions)).

### PermissionGrant

A `PermissionGrant` is a `RecordsWrite` to `https://identity.foundation/dwn/permissions` at `modulePath: "grant"`. Only the [[ref:Tenant]] (or an authorized delegate) can create grants. `descriptor.recipient` is the grantee DID, the message signer is the grantor DID, `recordId` is the grant ID, and `descriptor.dateCreated` is `dateGranted`.

The data payload ****MUST**** validate against `https://identity.foundation/dwn/json-schemas/permission-grant-data.json` (`PermissionGrantData`):

- `dateExpires` — ****MUST**** be an ISO 8601 microsecond UTC timestamp. The grant is invalid at or after this time (`timestamp >= dateExpires`).
- `scope` — ****MUST**** be a [Permission Scope](#permission-scopes) object.
- `description` — ****MAY**** be present (`string`).
- `requestId` — ****MAY**** be present (`string`, the `recordId` of the corresponding `PermissionRequest`).
- `delegated` — ****MAY**** be present (`boolean`). When `true`, allows the grantee to act on behalf of the grantor via `authorDelegatedGrant` or `ownerDelegatedGrant`.
- `conditions` — ****MAY**** be present ([Permission Conditions](#permission-conditions)).
- `connectSession` — ****MAY**** be present. Bounded metadata identifying the Enbox Connect session that created the grant (`required: ["id", "createdAt", "expiresAt"]`, optional `applicationId` [max 512], `appName` [max 128], `appIcon` [max 2048], `origin` [max 512], `userAgent` [max 512], `platform` [max 128], `language` [max 64], `languages` [max 16 strings, each max 64], `timezone` [max 128], `transport`: `"relay" | "postMessage"`). Display-only; authoritative expiration always uses `dateExpires`.

Permission grants authorize operations only and ****MUST NOT**** contain private encryption keys. Decryption and sealing keys are delivered separately via `grantKey` or `wrappedGrantKey` records in the [Core Encryption Module](#encryption-module).

#### Grant Authorization Flow

When a message invokes one or more permission grants, the implementation ****MUST**** validate each invoked grant:

1. **Grantor / grantee match**: `grant.grantor === expectedGrantor` (`GrantAuthorizationNotGrantedForTenant`) and `grant.grantee === expectedGrantee` (`GrantAuthorizationNotGrantedToAuthor`).
2. **Active period and revocation check**: Evaluated against an `authorizationTimestamp` — equal to `incomingMessage.descriptor.messageTimestamp` at message admission time, and equal to current wall time (`Time.getCurrentTimestamp()`) during live `RecordsSubscribe`/`MessagesSubscribe` event delivery:
   - `authorizationTimestamp < grant.dateGranted` → reject (`GrantAuthorizationGrantNotYetActive`).
   - `authorizationTimestamp >= grant.dateExpires` → reject (`GrantAuthorizationGrantExpired`).
   - If a live `grant/revocation` record exists for `parentId: grant.id` with `revocation.messageTimestamp <= authorizationTimestamp` → reject (`GrantAuthorizationGrantRevoked`).
3. **Interface and method match**: Interface must match exactly; `Records.Read` unifies `RecordsRead`, `RecordsQuery`, `RecordsSubscribe`, and `RecordsCount`; `Messages.Read` unifies `MessagesRead`, `MessagesQuery`, and `MessagesSubscribe`; `Modules.{Configure,Query}` and `Records.{Write,Delete}` match exactly.
4. **Scope and conditions match**: Verify module, optional `modulePath` / `contextId` subtree matching, and (on `RecordsWrite`) `conditions.publication`.

`Records` and `Modules` operations use singular `permissionGrantId`; `Messages` operations use plural `permissionGrantIds` (all-or-nothing across the set).

### PermissionRevocation

A `PermissionRevocation` is a `RecordsWrite` to `https://identity.foundation/dwn/permissions` at `modulePath: "grant/revocation"` with `parentId` set to the target grant's `recordId`.

- The data payload ****MUST**** validate against `https://identity.foundation/dwn/json-schemas/permission-revoke-data.json` (`PermissionRevocationData`: optional `description?: string`).
- **`preProcessWrite`**: Verifies that `revocation.descriptor.tags?.module` matches the parent grant's `scope.module` — required when the grant is module-scoped, and ****MUST**** be omitted when the target grant is unscoped (`scope.module === undefined`) (`400` `PermissionsModuleValidateRevocationModuleTagMismatch` on mismatch).
- **`postProcessWrite`**: Deletes all stored messages authored with `permissionGrantId === grant.id` whose `dateCreated >= revocation.descriptor.messageTimestamp` (removing data blobs and message store entries).

### Delegation

Grants with `delegated: true` allow the grantee to act on behalf of the grantor:

- The message includes `authorDelegatedGrant` (on `Records*`, `ModulesConfigure`, `MessagesQuery`, `MessagesSubscribe`) or `ownerDelegatedGrant` (on `RecordsWrite`), carrying the complete data-encoded `RecordsWrite` message of the grant (`records-write-data-encoded.json`).
- The signature payload ****MUST**** bind `delegatedGrantId` equal to the **message CID** (`Message.getCid(delegatedGrant)`) of the embedded grant message, and `delegatedGrant.descriptor.recipient` ****MUST**** equal the direct signer DID. (Note: `ModulesConfigure.create` binds `delegatedGrantId`, though `ModulesConfigure.parse` does not currently invoke `validateDelegatedGrantReferentialIntegrity`.)
- The logical [[ref:Author]] (or logical owner) is extracted from the grantor of the delegated grant; the [[ref:Requester]] is the direct signer.

### Permission Scopes {#permission-scopes}

`permissions/scopes.json` defines exactly **6** permission scope variants across three interfaces. Both `modulePath` and `contextId` subtree bounds use segment-safe subtree matching (`candidate === scopeValue || candidate.startsWith(scopeValue + "/")`) and have a maximum length of 600 characters.

**Modules Scopes (`Modules`/`Configure` and `Modules`/`Query`):**
```ts
{
  "interface": "Modules",
  "method": "Configure" | "Query",
  "module"?: "https://example.com/modules/..."
}
```
- `module` is optional — when omitted, covers all modules.

**Messages Scope (`Messages`/`Read`):**
```json
{
  "interface": "Messages",
  "method": "Read",
  "module": "https://example.com/modules/...",
  "modulePath": "thread/reply"
}
```
or with `contextId`:
```json
{
  "interface": "Messages",
  "method": "Read",
  "module": "https://example.com/modules/...",
  "contextId": "<context-id>"
}
```
- `Messages`/`Read` is the unified scope authorizing `MessagesRead`, `MessagesQuery`, and `MessagesSubscribe`.
- `module` is optional. `modulePath` and `contextId` are mutually exclusive, each require `module`, and each have `maxLength: 600`.
- Subtree grants (`modulePath` or `contextId`) authorize `MessagesRead`, `MessagesQuery`, and `MessagesSubscribe` strictly in **`metadataOnly`** mode (omitting record data / `encodedData`, disabling shadow filters, and excluding `ModulesConfigure` and core modules; on multi-filter requests, any subtree-covered filter downgrades the entire request to `metadataOnly`).

**Records Scopes (`Records`/`Read`, `Records`/`Write`, `Records`/`Delete`):**
```ts
{
  "interface": "Records",
  "method": "Read" | "Write" | "Delete",
  "module": "https://example.com/modules/...",
  "modulePath"?: "thread/reply"
}
```
or with `contextId`:
```ts
{
  "interface": "Records",
  "method": "Read" | "Write" | "Delete",
  "module": "https://example.com/modules/...",
  "contextId": "<context-id>"
}
```
- **`Records`/`Read` is the unified read scope** covering `RecordsRead`, `RecordsQuery`, `RecordsSubscribe`, and `RecordsCount`. Separate `Query`, `Subscribe`, and `Count` permission grant methods do not exist and are rejected.
- `module` is **required** (normalized URL).
- `modulePath` and `contextId` are optional, mutually exclusive (`PermissionsModuleValidateScopeContextIdProhibitedProperties`), and each have `maxLength: 600`. Note that `contextId`-scoped grants are not eligible for `grantKey` / `wrappedGrantKey` encryption key delivery.

### Permission Conditions {#permission-conditions}

```ts
{
  "publication": "Required" | "Prohibited"
}
```

- Evaluated on `RecordsWrite`: `"Required"` mandates `descriptor.published === true`; `"Prohibited"` forbids `descriptor.published === true`.

### Module Tagging

Every permission `request`, `grant`, or `revocation` whose scope includes `module` ****MUST**** set `descriptor.tags.module` equal to `scope.module` (otherwise rejected with `400`). Conversely, a `revocation` targeting an unscoped grant (`scope.module === undefined`) ****MUST**** omit `descriptor.tags.module`. This powers efficient filtered grant queries, replication fingerprint domain `perm:<module>`, and module-scoped `MessagesQuery`/`MessagesSubscribe` shadow filter injection.


## Encryption

Each [[ref:Decentralized Web Node]] supports encryption at the individual `RecordsWrite` level using a DWN-native encryption envelope. Encryption uses a two-layer construction:

1. **Content encryption**: Record data is encrypted with a randomly generated 256-bit Content Encryption Key (CEK) using AES-256 in Counter mode (`A256CTR`) ([NIST SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final)).
2. **Key encryption**: The CEK is wrapped to one or more selected target public keys using X25519 key agreement ([[spec:RFC7748]]), HKDF-SHA-256 ([[spec:RFC5869]]), and AES-256 Key Wrap ([[spec:RFC3394]]).

Encrypted messages ****MUST**** include a top-level `encryption` property on the `RecordsWrite` message. The envelope does not contain record ciphertext; encrypted record bytes are stored in the DWN data layer and referenced by `descriptor.dataCid` and `descriptor.dataSize`.

Because `encryption` sits outside the descriptor, every `RecordsWrite` ****MUST**** bind `encryption` bidirectionally via `encryptionCid` in the author signature payload: `encryption` is present if and only if `signaturePayload.encryptionCid` is present, and `encryptionCid` ****MUST**** equal the DAG-CBOR CID of `message.encryption`.

**Strict Binary Module Encryption Policy:**
- When a module type sets `encryptionRequired: true`, every `RecordsWrite` at a concrete path for that type ****MUST**** include `encryption` (`ModuleAuthorizationEncryptionRequired`).
- When a module type omits `encryptionRequired` or sets it to `false`, every `RecordsWrite` at that path ****MUST NOT**** include `encryption` (`ModuleAuthorizationEncryptionNotAllowed`).
- Once any non-control `RecordsWrite` exists at a path, a later `ModulesConfigure` for the same module URI ****MUST NOT**** change `encryptionRequired` for that path (`ModulesConfigureEncryptionPolicyImmutable`).

For encrypted records, `descriptor.schema` and `descriptor.dataFormat` identify the plaintext payload. A DWN that cannot decrypt the record validates the encryption envelope, descriptor metadata, tags, and authorization it can observe; the decrypting recipient ****MUST**** verify the ciphertext against `dataCid` and `dataSize` before decrypting and validate the plaintext before use.

### Required v1 Algorithms

A conforming implementation ****MUST**** support the following v1 algorithms:

| Purpose | Identifier | Requirements |
|---------|------------|--------------|
| Content encryption | `A256CTR` | AES-256-CTR with a 256-bit (32-byte) CEK, a 16-byte `initializationVector` used as the initial counter block, and a 128-bit counter field |
| Key encryption / sealing | `X25519-HKDF-SHA256+A256KW` | X25519 shared secret (rejecting the all-zero output), HKDF-SHA-256 KEK derivation (`salt = empty`, `L = 32`), and AES-256 Key Wrap ([[spec:RFC3394]]) |

#### Domain-Separated HKDF `info` Encoding

To avoid delimiter ambiguity, HKDF-SHA-256 `info` inputs are encoded as the UTF-8 bytes of a compact JSON array (`JSON.stringify([...])`) prefixed with `"X25519-HKDF-SHA256+A256KW"` (three variants):

1. **`modulePath`** (also used by `wrappedGrantKey` envelopes):
   ```
   JSON.stringify(["X25519-HKDF-SHA256+A256KW", "modulePath", keyId])
   ```
2. **`roleAudience`**:
   ```
   JSON.stringify(["X25519-HKDF-SHA256+A256KW", "roleAudience", module, rolePath, keyId])
   ```
3. **`seal`** (used for `sealedPrivateKey` inside `$encryption/audience` records):
   ```
   JSON.stringify(["X25519-HKDF-SHA256+A256KW", "seal", module, rolePath, contextId, audienceKeyId])
   ```
   where `audienceKeyId` is the JWK Thumbprint of the audience key pair's `publicKeyJwk` being sealed (not the sealing key's `keyId`).

### Encryption Property {#encryption-property}

The top-level `encryption` property on `RecordsWrite` (`records-write-unidentified.json`) ****MUST**** be structured as follows:

```json
{
  "algorithm": "A256CTR",
  "initializationVector": "<base64url>",
  "keyEncryption": [
    {
      "algorithm": "X25519-HKDF-SHA256+A256KW",
      "keyId": "<43-char-base64url-jwk-thumbprint>",
      "derivationScheme": "modulePath",
      "ephemeralPublicKey": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
      "encryptedKey": "<base64url>"
    },
    {
      "algorithm": "X25519-HKDF-SHA256+A256KW",
      "keyId": "<43-char-base64url-jwk-thumbprint>",
      "derivationScheme": "roleAudience",
      "module": "https://example.com/modules/chat",
      "rolePath": "chat/member",
      "ephemeralPublicKey": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
      "encryptedKey": "<base64url>"
    }
  ]
}
```

#### Encryption Properties

- `algorithm` — ****MUST**** be `"A256CTR"`.
- `initializationVector` — ****MUST**** be a `base64url` string decoding to exactly **16 bytes**.
- `keyEncryption` — ****MUST**** be a non-empty array of key-encryption entries (`oneOf` the `modulePath` and `roleAudience` variants; `"seal"` is not permitted in `RecordsWrite.encryption`).

#### Key Encryption Entries

Each entry in `keyEncryption` (`additionalProperties: false`) has:
- `algorithm` — ****MUST**** be `"X25519-HKDF-SHA256+A256KW"`.
- `keyId` — ****MUST**** be the 43-character `base64url` SHA-256 JWK Thumbprint ([[spec:RFC7638]], pattern `^[A-Za-z0-9_-]{43}$`) of the target OKP/X25519 public key (using [[spec:RFC8037]] OKP thumbprint members `crv`, `kty`, `x`).
- `derivationScheme` — ****MUST**** be `"modulePath"` or `"roleAudience"`.
- `module` — ****MUST**** be present on `"roleAudience"` entries (and absent on `"modulePath"` entries): the owning module URI of the referenced role path.
- `rolePath` — ****MUST**** be present on `"roleAudience"` entries (and absent on `"modulePath"` entries): the concrete role path within `module`. (Role audiences do **not** use integer epochs.)
- `ephemeralPublicKey` — OKP/X25519 public JWK (`kty: "OKP"`, `crv: "X25519"`, `x: base64url`).
- `encryptedKey` — `base64url` string of the AES-256 Key Wrapped CEK.

### Encryption Audience Selection

Before encrypting an application `RecordsWrite` (where `encryptionRequired === true`), the writer computes the required audiences from the governing module graph (at `messageTimestamp`), and the accepting DWN validates every required entry during write admission:

1. **Target Tenant `modulePath` Audience (REQUIRED)**:
   - Uses `ruleSet.$keyAgreement.publicKeyJwk` from the target tenant's governing `ModulesConfigure` for the record's exact `modulePath`. (Exception: `EncryptionModule` `grantKey` records wrap dynamically to the grantee's derived key instead of a tenant rule-set `$keyAgreement`.)
   - For children under a composed `$ref` attachment, the key belongs to the **composing module's** URI and full declared `modulePath` (e.g., `["modulePath", "<composing-module-uri>", "<ref-key>", "<child-type>"]`).
   - DWN admission verifies that `keyEncryption` contains a `modulePath` entry whose `keyId` matches the thumbprint of `ruleSet.$keyAgreement.publicKeyJwk` (`ModuleAuthorizationEncryptionModulePathEntryMissing`).
2. **Role Audiences (REQUIRED for every role read rule)**:
   - For every `$actions` rule on the record's node granting `read` via a `role` (local or cross-module via `uses`), resolves the canonical role `[role.owningModuleUri, role.owningModulePath]` and computes its [Role Audience Context](#role-audience-context).
   - Selects an accepted `$encryption/audience` record on the target tenant for `(module, rolePath, contextId)` (typically the current projected audience, or minting a fresh seal-covered audience when absent) and adds a `roleAudience` entry with `module`, `rolePath`, and `keyId`.
   - DWN admission verifies that for every required role audience, `keyEncryption` includes a matching `roleAudience` entry whose `keyId` corresponds to an accepted `$encryption/audience` record stored on `tenant` (`ModuleAuthorizationEncryptionRoleAudienceEntryMissing`, `ModuleAuthorizationEncryptionRoleAudienceMissing`).

Actor-chain audiences (`who: "author"` / `who: "recipient"` multi-party key wrapping to external actors' installed `$keyAgreement` keys) are **not** used in this implementation.

#### Role Audience Context {#role-audience-context}

For role-audience encryption, `contextId` identifies the physical parent context that scopes records at the referenced role path, computed from `role.parentPhysicalDepth` (resolved across any `$ref` attachments):

- For a root-level role (`parentPhysicalDepth === 0`), `contextId` is the empty string `""`.
- For a nested role (`parentPhysicalDepth > 0`), `contextId` is the first `parentPhysicalDepth` `/`-delimited segments of the governed record's `contextId`.

Example: a record at `chat/message` with `contextId = "chatA/message1"` readable by `chat/member` (`parentPhysicalDepth = 1`) uses role audience `contextId = "chatA"`. For a composed extension `note/comment` attached under `$ref: "core:notebook/note"` with `contextId = "nb1/note1/c1"` readable by `core:notebook/editor` (`parentPhysicalDepth = 1`), the role audience `contextId` is `"nb1"`.

### Encryption Process

To encrypt an application record:

1. Generate a random 32-byte CEK and a random 16-byte `initializationVector`.
2. Encrypt the plaintext data with AES-256-CTR (`A256CTR`, 128-bit counter) to obtain ciphertext bytes; compute `descriptor.dataCid` and `descriptor.dataSize` over the ciphertext.
3. Determine the required `modulePath` and `roleAudience` target public keys via [Encryption Audience Selection](#encryption-audience-selection).
4. For each target public key:
   - Generate a fresh ephemeral X25519 key pair.
   - Compute `Z = X25519(ephemeral_private, target_public)`. If `Z` is all-zero, fail encryption.
   - Derive a 32-byte KEK via `HKDF-SHA-256(IKM = Z, salt = empty, info = UTF8(JSON.stringify(...)), L = 32)` using the `modulePath` or `roleAudience` JSON-array `info` encoding.
   - Wrap the 32-byte CEK with `A256KW(KEK, CEK)`.
   - Append the entry to `encryption.keyEncryption`.
5. Compute `encryptionCid = CID(encryption)` and bind it in the `RecordsWrite` author signature payload.

### Key Derivation Scheme (`modulePath`) {#key-derivation-schemes}

Private key derivation uses iterative HKDF-SHA-256 ([[spec:RFC5869]]) over X25519 keys (`KeyDerivationScheme.ModulePath = "modulePath"`). Every segment ****MUST**** be non-empty:

```
current_key = starting_private_key   // 32-byte root X25519 key or delivered intermediate key
for each segment in remaining_derivation_path:
    current_key = HKDF-SHA-256(
        IKM  = current_key,
        salt = empty,
        info = UTF-8(segment),
        L    = 32
    )
```

Standard derivation paths:
- **Module-scoped**: `["modulePath", "<module-uri>"]` (used for top-level `$keyAgreement` and module-scoped `grantKey` delivery).
- **Path-scoped**: `["modulePath", "<module-uri>", "<seg1>", "<seg2>", ...]` (used for concrete record paths, role paths, and path-scoped `grantKey` delivery; children of a `$ref` node include the `$ref` segment name under the composing module URI).
- **Encrypted `grantKey` delivery key**: `["modulePath", "https://identity.foundation/dwn/modules/encryption", "grantKey"]`.
- **Wrapped `grantKey` (`wrappedGrantKey`)**: `[]` (wrapped directly to the grantee's root X25519 public key).

For DIDs whose verification method is Ed25519-only (e.g., `did:jwk`), agents derive the root X25519 key via standard RFC 8032 / birational Ed25519→X25519 conversion.

**Continuation derivation**: A holder of an intermediate derived key for path `D` may derive a descendant key for target path `T` if and only if `D` is equal to or a segment-aligned prefix of `T`, continuing HKDF over `T.slice(D.length)` and verifying that the resulting public key's JWK Thumbprint matches `keyEncryption.keyId`.

**Key rotation**: Installing a later `ModulesConfigure` with new `$keyAgreement` keys rotates encryption keys forward without modifying historical records. Decryptors match private keys by `keyEncryption.keyId`.

### Encryption Control (`$encryption/audience` and `$encryption/delivery`) {#encryption-control}

Role-audience keys are managed directly inside each owning application module through two reserved virtual paths:
- **`$encryption/audience`** — publishes an audience X25519 public key together with its `sealedPrivateKey` (the 32-byte audience private key wrapped to the role path's `$keyAgreement` public key).
- **`$encryption/delivery`** — delivers the unwrapped role-audience private key (encrypted via `modulePath` to the recipient's role-path `$keyAgreement`) to an active role holder.

#### Common Encryption Control Invariants

Both `$encryption/audience` and `$encryption/delivery` records live under `descriptor.module === <owning-application-module-uri>` and ****MUST**** satisfy:
1. **Immutable** (initial writes only; updates rejected with `400`).
2. **Non-deletable** (`RecordsDelete` rejected with `400` `EncryptionControlValidateUnexpectedRecord`).
3. **Unpublished** (`descriptor.published: true` rejected with `400`).
4. **Inline-sized with data**: `dataStream` is required and `descriptor.dataSize <= 30,000`.
5. **Write authorization (`EncryptionControl.authorizeWrite`)**: The effective control actor (resolving delegates, owner, direct grant, or author) ****MUST**** be authorized to create role records at `tags.rolePath` under `tags.contextId` (either `actor === tenant`, a covering `Records.Write` grant for `(module, rolePath)`, or a matching `create` rule in the role node's `$actions`). Otherwise rejected with `401` (`EncryptionControlValidateAudienceWriterUnauthorized`).

#### `$encryption/audience` Records

- **Plaintext JSON** (`message.encryption` ****MUST**** be absent), conventional `descriptor.schema = "https://identity.foundation/dwn/json-schemas/encryption/audience.json"` (set by agents; `EncryptionControl` write admission validates payload, tags, and encryption presence rather than enforcing `descriptor.schema`), required string tags `module`, `rolePath`, `contextId`, and `keyId`.
- **Schema (`schemas/json-schemas/encryption/audience.json`)**:

```json
{
  "$id": "https://identity.foundation/dwn/json-schemas/encryption/audience.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "module",
    "rolePath",
    "contextId",
    "keyId",
    "publicKeyJwk",
    "sealedPrivateKey"
  ],
  "properties": {
    "module": { "type": "string" },
    "rolePath": { "type": "string", "minLength": 1 },
    "contextId": { "type": "string" },
    "keyId": { "type": "string", "pattern": "^[A-Za-z0-9_-]{43}$" },
    "publicKeyJwk": { "$ref": "#/$defs/x25519PublicKey" },
    "sealedPrivateKey": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "algorithm",
        "derivationScheme",
        "keyId",
        "ephemeralPublicKey",
        "encryptedKey"
      ],
      "properties": {
        "algorithm": { "const": "X25519-HKDF-SHA256+A256KW" },
        "derivationScheme": { "const": "seal" },
        "keyId": { "type": "string", "pattern": "^[A-Za-z0-9_-]{43}$" },
        "ephemeralPublicKey": { "$ref": "#/$defs/x25519PublicKey" },
        "encryptedKey": { "$ref": "https://identity.foundation/dwn/json-schemas/defs.json#/$defs/base64url" }
      }
    }
  },
  "$defs": {
    "x25519PublicKey": {
      "allOf": [{ "$ref": "https://identity.foundation/dwn/json-schemas/public-jwk.json" }],
      "type": "object",
      "required": ["kty", "crv", "x"],
      "properties": {
        "kty": { "const": "OKP" },
        "crv": { "const": "X25519" },
        "x": { "$ref": "https://identity.foundation/dwn/json-schemas/defs.json#/$defs/base64url" }
      }
    }
  }
}
```

- **Admission checks**:
  1. `tags.module === descriptor.module`, `tags.rolePath` resolves to a concrete local `$role: true` node with `$keyAgreement` in the governing module graph, and `tags.contextId` matches `getRoleAudienceContextId(roleNode, tags.contextId)`.
  2. Payload validates against `audience.json` and its `module`, `rolePath`, `contextId`, and `keyId` match the tags.
  3. `keyId === thumbprint(payload.publicKeyJwk)`.
  4. **Owner seal verification**: `payload.sealedPrivateKey.keyId === thumbprint(roleNode.ruleSet.$keyAgreement.publicKeyJwk)`. The `sealedPrivateKey.encryptedKey` wraps the 32-byte raw audience private key using `X25519-HKDF-SHA256+A256KW` with the `seal` HKDF `info` array.
  5. **Seal-covered minting**: Before minting a new `$encryption/audience` record, agents verify the local actor holds seal coverage (is the tenant or holds a `grantKey` covering `(module, rolePath)`) so the sealed private key remains recoverable for future deliveries.
- **Current-audience deterministic projection**: Multiple `$encryption/audience` records may coexist for the same `(module, rolePath, contextId)`. On `RecordsQuery`, `RecordsCount`, and `RecordsSubscribe`, the DWN projects a single **current** audience record per `(module, rolePath, contextId)` using the deterministic total order:
  1. Tenant-signed records (`Message.getSigner(record) === tenant`) before non-tenant-signed records;
  2. `descriptor.dateCreated` ascending (oldest wins);
  3. `recordId` ascending.
  Queries filtering by `recordId` or by exact `(module, modulePath: "$encryption/audience", tags: { module, rolePath, contextId, keyId })` bypass projection and return the exact referenced historical audience record.

#### `$encryption/delivery` Records

- **Encrypted JSON** (`message.encryption` ****MUST**** be present), conventional `descriptor.schema = "https://identity.foundation/dwn/json-schemas/encryption/delivery.json"` (set by agents; not enforced by `EncryptionControl` write admission), `descriptor.recipient` ****MUST**** be set to the active role holder DID.
- Encrypted using `derivationScheme: "modulePath"` to the recipient's X25519 `$keyAgreement.publicKeyJwk` for `(module, rolePath)`.
- Required string tags: `module`, `rolePath`, `contextId`, `keyId`, and `recipientAuthority` (****MUST**** be `"roleHolder"`).
- **Plaintext payload (`EncryptionControlDeliveryPayload`)**:

```json
{
  "module": "https://example.com/modules/chat",
  "rolePath": "chat/member",
  "contextId": "<context-id>",
  "keyId": "<43-char-base64url-thumbprint>",
  "keyMaterial": {
    "algorithm": "X25519-HKDF-SHA256+A256KW",
    "derivationScheme": "roleAudience",
    "keyId": "<43-char-base64url-thumbprint>",
    "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
    "privateKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>", "d": "<base64url>" }
  }
}
```

- **Admission checks**: Encrypted, inline-sized, unpublished, initial write with data; `recipient` present; `tags.module === descriptor.module`, role definition & `contextId` valid; matching accepted `$encryption/audience` record exists on `tenant` for `(module, rolePath, contextId, keyId)`; `tags.recipientAuthority === "roleHolder"` and `tenant` stores an active role record at `(module, rolePath)` assigning `recipient` under `contextId`; writer passes `EncryptionControl.authorizeWrite`.
- **Recipient verification**: After decrypting, recipients verify payload shape, tag/recipient/tuple equality, `keyMaterial` algorithm and `derivationScheme === "roleAudience"`, `keyId === thumbprint(publicKeyJwk) === thumbprint(derivePublic(privateKeyJwk))`, match against the accepted `$encryption/audience` `publicKeyJwk`, and active role membership.

#### Encryption Control Read Visibility {#encryption-control-read-visibility}

On `RecordsRead`, `RecordsQuery`, `RecordsCount`, and `RecordsSubscribe`:
- **Anonymous callers**: Never gain access to `$encryption/*` records (which are always unpublished):
  - Point `RecordsRead` targeting an `$encryption/*` record returns `401` (`EncryptionControlReadUnauthorized`); broad anonymous `RecordsRead` skips it and returns `404 Not Found`.
  - Anonymous `RecordsQuery`, `RecordsCount`, and `RecordsSubscribe` return `200 OK` with empty results when `filter.published !== false`, or `401` (`AuthenticateJwsMissing`) when `filter.published === false`.
- **Tenant**: Always allowed.
- **`$encryption/audience`**:
  - **Exact lookup**: Allowed for any authenticated requester. On `RecordsRead`, exact lookup matches either `filter.recordId` or the exact tuple `(module, modulePath: "$encryption/audience", tags: { module, rolePath, contextId, [keyId] })`. On `RecordsQuery`, `RecordsCount`, and `RecordsSubscribe`, `EncryptionControl.isExactAudienceFilter` matches **only** the exact tuple `(module, modulePath: "$encryption/audience", tags: { module, rolePath, contextId, [keyId] })` (not `filter.recordId` alone).
  - **Broad enumeration**: Allowed only if the requester holds an invoked `Records.Read` grant covering `(module, rolePath)` or is authorized to create role records at `(module, rolePath, contextId)`.
- **`$encryption/delivery`**:
  - Allowed if `requester === descriptor.recipient` or `requester === Message.getAuthor(record)`.
  - **Delegated read grant (`canReadDeliveryByDelegatedGrant`)**: Allowed if the requester invokes a non-context-scoped `Records.Read` grant where `descriptor.recipient` is `grant.grantor` or `grant.grantee` AND [Grant Key Coverage](#grant-key-coverage) covers `(tags.module, tags.rolePath)`.

### Core Encryption Module (`https://identity.foundation/dwn/modules/encryption`) {#encryption-module}

Persisted grant-key deliveries live in a built-in Core Module at **`https://identity.foundation/dwn/modules/encryption`** (always active without tenant installation). It defines two immutable record types:
- **`grantKey`** — DWN-encrypted record (for delegates whose derived encryption-module key is addressable, e.g., wallet-minted delegates), encrypted to `["modulePath", "https://identity.foundation/dwn/modules/encryption", "grantKey"]`.
- **`wrappedGrantKey`** — Plaintext DWN record (`<= 30,000` bytes, no top-level `encryption`) carrying a self-contained `enbox/wrapped-grant-key@1` JSON envelope wrapped directly to a pre-supplied delegate's root X25519 keyAgreement public key.

#### Core Encryption Module Definition

```json
{
  "published": true,
  "module": "https://identity.foundation/dwn/modules/encryption",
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
        "$allowUndefinedTags": false,
        "$requiredTags": ["grantId", "module", "keyId"],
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
        "$allowUndefinedTags": false,
        "$requiredTags": ["grantId", "module", "keyId"],
        "grantId": { "type": "string" },
        "module": { "type": "string" },
        "modulePath": { "type": "string" },
        "keyId": { "type": "string", "minLength": 43, "maxLength": 43, "pattern": "^[A-Za-z0-9_-]{43}$" }
      }
    }
  }
}
```

::: note
Because `EncryptionModule` is a built-in core module resolved directly in code rather than installed via `ModulesConfigure`, its static definition carries no tenant `$keyAgreement` and includes `"pattern": "^[A-Za-z0-9_-]{43}$"` on `keyId` for documentation (runtime tag validation in `utils/module-tags.ts` intentionally omits regex `pattern` execution and enforces `minLength`/`maxLength`).
:::

#### Shared Plaintext `GrantKeyPayload`

Both `grantKey` (decrypted via `Records.decrypt`) and `wrappedGrantKey` (decrypted from the inline envelope's `ciphertext`) carry the same JSON plaintext:

```json
{
  "grantId": "<permission-grant-record-id>",
  "scope": {
    "scheme": "modulePath",
    "module": "https://example.com/modules/chat",
    "modulePath": "chat/message"
  },
  "keyMaterial": {
    "algorithm": "X25519-HKDF-SHA256+A256KW",
    "derivationScheme": "modulePath",
    "derivationPath": ["modulePath", "https://example.com/modules/chat", "chat", "message"],
    "keyId": "<43-char-base64url-thumbprint>",
    "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
    "privateKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>", "d": "<base64url>" }
  }
}
```

For a module-scoped key, `scope.modulePath` is omitted and `keyMaterial.derivationPath` is `["modulePath", "<module-uri>"]`.

#### `WrappedGrantKeyEnvelope` Schema (`wrapped-grant-key-envelope.json`)

```json
{
  "$id": "https://identity.foundation/dwn/json-schemas/encryption/wrapped-grant-key-envelope.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "additionalProperties": false,
  "required": ["format", "keyEncryption", "contentEncryption", "ciphertext"],
  "properties": {
    "format": { "const": "enbox/wrapped-grant-key@1" },
    "keyEncryption": {
      "type": "object",
      "additionalProperties": false,
      "required": ["algorithm", "keyId", "ephemeralPublicKey", "encryptedKey"],
      "properties": {
        "algorithm": { "const": "X25519-HKDF-SHA256+A256KW" },
        "keyId": { "type": "string", "pattern": "^[A-Za-z0-9_-]{43}$" },
        "ephemeralPublicKey": { "$ref": "#/$defs/x25519PublicKey" },
        "encryptedKey": { "$ref": "https://identity.foundation/dwn/json-schemas/defs.json#/$defs/base64url" }
      }
    },
    "contentEncryption": {
      "type": "object",
      "additionalProperties": false,
      "required": ["algorithm", "initializationVector"],
      "properties": {
        "algorithm": { "const": "A256CTR" },
        "initializationVector": { "$ref": "https://identity.foundation/dwn/json-schemas/defs.json#/$defs/base64url" }
      }
    },
    "ciphertext": { "$ref": "https://identity.foundation/dwn/json-schemas/defs.json#/$defs/base64url" }
  },
  "$defs": {
    "x25519PublicKey": {
      "allOf": [{ "$ref": "https://identity.foundation/dwn/json-schemas/public-jwk.json" }],
      "type": "object",
      "required": ["kty", "crv", "x"],
      "properties": {
        "kty": { "const": "OKP" },
        "crv": { "const": "X25519" },
        "x": { "$ref": "https://identity.foundation/dwn/json-schemas/defs.json#/$defs/base64url" }
      }
    }
  }
}
```

The `wrappedGrantKey` CEK is wrapped to the grantee's root X25519 keyAgreement public key using the `modulePath` HKDF `info` (`JSON.stringify(["X25519-HKDF-SHA256+A256KW","modulePath",granteeRootKeyId])`), and `ciphertext` is the `base64url`-encoded `A256CTR` encryption of UTF-8 `GrantKeyPayload`.

#### `EncryptionModule` Admission Checks and Grant Key Coverage {#grant-key-coverage}

When accepting a `grantKey` or `wrappedGrantKey` write on `tenant`, the DWN verifies:
1. Representation matches path (`grantKey` carries top-level `encryption`; `wrappedGrantKey` omits top-level `encryption`, has `dataSize <= 30,000`, and validates against `wrapped-grant-key-envelope.json`).
2. Required string tags `grantId`, `module`, `keyId` (and optional `modulePath`) are present.
3. The referenced grant (`tags.grantId`) exists on `tenant` and is active (neither not-yet-active `timestamp < grant.dateGranted` [`GrantAuthorizationGrantNotYetActive`], expired `timestamp >= grant.dateExpires`, nor revoked) at `message.descriptor.messageTimestamp`.
4. `Message.getAuthor(message) === grant.grantor` and `descriptor.recipient === grant.grantee`.
5. **Grant key coverage**:
   - The grant's scope ****MUST**** be `interface: "Records"`, `method: "Read"` or `"Write"`, with `scope.module` present and **`scope.contextId` absent** (context-scoped grants are rejected).
   - `grant.scope.module` ****MUST**** equal `tags.module`.
   - For **`Records.Read`**:
     - A module-wide grant (`scope.modulePath` omitted) covers the module root key and every `modulePath` in `module`.
     - A path-scoped grant (`scope.modulePath` set) does NOT cover the module root key, covers every `deliveredModulePath` in its boundary-aware subtree, AND also covers any **local** `$role: true` path with `$keyAgreement` referenced in a `read` action rule anywhere inside `scope.modulePath`'s subtree (enabling delegates to decrypt `$encryption/delivery` records or unseal `$encryption/audience` keys for those roles).
   - For **`Records.Write`**:
     - Does NOT cover the module root key or non-role application paths; covers **only** local `$role: true` paths with `$keyAgreement` falling within `scope` (giving write delegates seal coverage to mint and deliver role audiences).

`EncryptionModule` injects `{ module: "https://identity.foundation/dwn/modules/encryption", "tag.module": filter.module }` shadow filters into module-scoped `MessagesQuery`/`MessagesSubscribe` (when not `metadataOnly` or role-authorized) and contributes to the `enc:<module>` replication fingerprint domain.

### Decryption Process

To decrypt an encrypted `RecordsWrite`:

1. Verify the message signature and `encryptionCid` binding, verify `encryption.algorithm === "A256CTR"`, and verify the ciphertext bytes against `descriptor.dataCid` and `descriptor.dataSize`.
2. Match a `keyEncryption` entry against available private key material:
   - **`modulePath`**: Derive candidate private keys from the decryptor's root X25519 key or continue `modulePath` derivation from a verified delivered `grantKey`/`wrappedGrantKey` whose `scope` is equal to or an ancestor of the target path; select the key whose JWK Thumbprint matches `entry.keyId`.
   - **`roleAudience`**: Obtain the audience private key matching `(entry.module, entry.rolePath, contextId, entry.keyId)` either by decrypting an `$encryption/delivery` record addressed to the role holder (using the role holder's or delegated `grantKey` for `(module, rolePath)`) OR by unsealing `$encryption/audience.sealedPrivateKey` (when holding the tenant's or delegated sealing key for `(module, rolePath)` using the `seal` HKDF `info`).
3. Compute `Z = X25519(selected_private, entry.ephemeralPublicKey)`. Reject if `Z` is all-zero.
4. Derive the 32-byte KEK with the matching JSON-array HKDF-SHA-256 `info` and unwrap the CEK with `A256KW`.
5. Decrypt the ciphertext using `A256CTR` with the CEK and `encryption.initializationVector`.

### Role Audience Lifecycle

1. **Audience creation (minting)**: When an encrypted record readable by a role audience is written and no `$encryption/audience` exists for `(module, rolePath, contextId)`, an authorized actor with seal coverage generates a fresh X25519 audience key pair, seals its 32-byte private key to the role path's `$keyAgreement.publicKeyJwk` using the `seal` HKDF `info`, and writes the `$encryption/audience` record before submitting the encrypted application write. (For self-parented context roots, the writer computes the deterministic `recordId` first to determine `contextId`.)
2. **Delivery to role holders**: For each active role holder, an actor holding the audience private key (either directly or by unsealing `sealedPrivateKey`) resolves the recipient's `(module, rolePath)` `$keyAgreement.publicKeyJwk` and writes an immutable encrypted `$encryption/delivery` record with `recipient` set to the role holder and `recipientAuthority: "roleHolder"`.
3. **Delegate decryption of role-audience records**: A delegate of a role holder holding a covering `Records.Read` grant and `grantKey` for `(module, rolePath)` can read the role holder's `$encryption/delivery` record via `canReadDeliveryByDelegatedGrant` and decrypt it; a delegate of the source tenant holding a covering `grantKey` for `(module, rolePath)` can unseal `$encryption/audience.sealedPrivateKey` directly.
4. **Immutability and deterministic current-audience stability**: Because current-audience projection ranks candidates tenant-signed first, then `dateCreated ASC` (oldest wins), then `recordId ASC`, once a tenant-signed `$encryption/audience` exists for a given `(module, rolePath, contextId)`, writing a newer `$encryption/audience` record for that same tuple does **not** displace the projected current audience for subsequent writes (nor does rotating `$keyAgreement`). All `$encryption/audience` records remain immutable and retrievable by exact `(module, rolePath, contextId, keyId)` lookup so historical records stay decryptable; separating future access after member removal requires a fresh context (or new context root) with a newly minted audience key pair.

## Normative References

[[spec:RFC3394]]
~ [Advanced Encryption Standard (AES) Key Wrap Algorithm](https://www.rfc-editor.org/rfc/rfc3394) — Used for wrapping the Content Encryption Key (CEK) and sealed audience private keys in `X25519-HKDF-SHA256+A256KW`.

[[spec:RFC5869]]
~ [HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — Used for hierarchical `modulePath` key derivation and KEK derivation.

[[spec:RFC7515]]
~ [JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515) — Used for message authorization and attestation signatures.

[[spec:RFC7517]]
~ [JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517) — Used for representing cryptographic keys in encryption and signing.

[[spec:RFC7638]]
~ [JSON Web Key (JWK) Thumbprint](https://www.rfc-editor.org/rfc/rfc7638) — Used for 43-character `base64url` `keyId` values in `keyEncryption` and encryption control records.

[[spec:RFC7518]]
~ [JSON Web Algorithms (JWA)](https://www.rfc-editor.org/rfc/rfc7518) — Defines algorithm identifiers used for signing (`EdDSA`, `ES256K`, `ES256`) and AES Key Wrap.

[[spec:RFC7748]]
~ [Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — Defines the X25519 Diffie-Hellman function used for key agreement in DWN encryption.

[[spec:RFC8037]]
~ [CFRG Elliptic Curve Diffie-Hellman and Signatures in JSON Object Signing and Encryption](https://www.rfc-editor.org/rfc/rfc8037) — Defines OKP JWK members used for X25519 JWK thumbprints.

[NIST SP 800-38A](https://csrc.nist.gov/pubs/sp/800/38/a/final)
~ Recommendation for Block Cipher Modes of Operation — Defines Counter mode used by `A256CTR`.

[[spec:RFC3339]]
~ [Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339) — Base timestamp standard for DWN microsecond UTC timestamps.

[IPLD CID Specification](https://github.com/multiformats/cid)
~ Content Identifiers used for message CIDs, Record IDs, Entry IDs, encryption CIDs, and data CIDs.

[DAG-CBOR Codec](https://github.com/ipld/specs/blob/master/block-layer/codecs/dag-cbor.md)
~ CBOR-based codec used for encoding message descriptors, messages, and encryption envelopes for CID computation.

[DAG-PB Codec](https://github.com/ipld/specs/blob/master/block-layer/codecs/dag-pb.md)
~ Protocol Buffers-based codec (UnixFS) used for computing data CIDs.

[DID Core (W3C)](https://www.w3.org/TR/did-core/)
~ Decentralized Identifiers specification. DWN uses DIDs for identity, authentication, authorization, and service endpoint discovery.

[IANA Media Types](https://www.iana.org/assignments/media-types/media-types.xhtml)
~ Used for the `dataFormat` property in record descriptors.

[JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12/json-schema-core)
~ Used for all DWN message, module definition, permission, and encryption control schemas.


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
Decentralized Identifier (DID). DWNs provide protocol-based access control,
granular permissions, record-level encryption, and real-time event subscriptions.

An entity may operate multiple DWN instances that synchronize to the same state
through durable message-feed replication, enabling the owning entity to secure,
manage, and transact their data with others without reliance on location or
provider-specific infrastructure.

## Status of This Document

Decentralized Web Node is a _DRAFT_ specification under development by
[Enbox](https://enbox.org). This specification is derived from the original
[DIF Decentralized Web Node specification](https://identity.foundation/decentralized-web-node/spec/)
and has been substantially revised to reflect the current implementation.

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
~ The DID that signed a message. The author is extracted from the `kid` header
of the message's authorization JWS signature, or from the grantor of a delegated
grant when delegation is used.

[[def:Recipient]]
~ The target DID of a record, specified in the `recipient` field of a
`RecordsWrite` descriptor. Used for authorization (recipients can read records
addressed to them) and protocol-based access control.

[[def:Record]]
~ A data object stored in a [[ref:Decentralized Web Node]]. A record has a
lifecycle of initial write, zero or more updates, and optional deletion.
Records may be associated with a protocol and organized hierarchically via
parent-child relationships.

[[def:Record ID]]
~ A deterministic identifier for a logical record, computed as the
[Version 1 CID](https://docs.ipfs.io/concepts/content-addressing/#identifier-formats)
of the DAG-CBOR encoded object `{ ...descriptor, author }` from the record's
initial write. The Record ID remains stable across all updates and deletes of
the same logical record.

[[def:Entry ID]]
~ The CID of the DAG-CBOR encoded object `{ ...descriptor, author }` for a
specific message. Used to identify individual message versions within a
record's lifecycle. When the Entry ID equals the Record ID, the message is
the initial write.

[[def:Context ID]]
~ A hierarchical path that links records in a parent-child chain within a protocol.
Computed as `rootRecordId/childRecordId/grandchildRecordId/...`. Present on
all records. Root records have a Context ID equal to their Record ID.

[[def:Protocol]]
~ A declarative rule set that defines data types, hierarchical structure,
access control rules, size constraints, encryption requirements, and tag
schemas for records within a [[ref:Decentralized Web Node]]. Protocols enable
interoperability between applications that share the same protocol URI.

[[def:Protocol Path]]
~ A type path within a protocol's structure hierarchy (e.g., `thread/reply`).
Computed by joining the type names from root to the current level with `/`
separators. Used for authorization scoping, encryption key derivation, and
permission grant targeting.

[[def:Role]]
~ A protocol-defined capability assigned to a DID via a role record (a record
at a protocol path with `$role: true`). Roles grant the assigned DID specific
actions (read, create, update, delete, etc.) within the protocol context.

[[def:Audience Key]]
~ A shared encryption capability for a role audience. Writers encrypt record
Content Encryption Keys to a selected audience epoch public key; role holders
receive the corresponding private key through the encryption protocol.

[[def:Grant Key]]
~ An encrypted delivery of a protocol/path private key to the recipient of a
[[ref:Permission Grant]]. A grant key enables decryption only; authorization
comes from the referenced permission grant.

[[def:Permission Grant]]
~ An authorization record that allows a grantee DID to perform specific
operations on a DWN. Grants have a scope (interface, method, and optionally
protocol/protocolPath), an expiration date, and optional conditions.
Managed via the permissions protocol at `https://tbd.website/dwn/permissions`.

[[def:Permission Scope]]
~ The interface, method, and protocol bounds of a [[ref:Permission Grant]].
Three variants exist: `ProtocolPermissionScope` (for Protocols interface),
`MessagesPermissionScope` (for Messages interface), and
`RecordsPermissionScope` (for Records interface, requires a protocol).

[[def:Delegated Grant]]
~ A [[ref:Permission Grant]] with `delegated: true` that allows the grantee to
act on behalf of the grantor. When used, the message includes an
`authorDelegatedGrant` property, and the author is extracted from the grantor
of the delegated grant rather than the direct signer.

[[def:Attestation]]
~ An optional third-party JWS signature on a `RecordsWrite` message, separate
from the authorization signature. Allows external parties to cryptographically
attest to the content of a record without being the author.

[[def:CID, Content Identifier]]
~ A self-describing content-addressed identifier as defined by the IPLD
specification. DWN uses Version 1 CIDs with DAG-CBOR codec and SHA-256
multihash for message descriptors, and DAG-PB (UnixFS) for data CIDs.

[[def:Initial Write]]
~ The first `RecordsWrite` message for a record, identified by its Entry ID
equaling the Record ID. The initial write is always retained even after
updates or deletion, as it contains the immutable properties and encryption
context needed for verification.

[[def:EventLog]]
~ A persistent, ordered event log that powers real-time subscriptions in a
[[ref:Decentralized Web Node]]. When configured, it enables `RecordsSubscribe`
and `MessagesSubscribe` operations. Events are persisted before delivery.
For replay/resume, each event is assigned a [[ref:Progress Token]].
When a subscription includes a progress token, stored events are replayed first,
followed by an End-of-Stored-Events (EOSE) marker, then live events.
Implementations that do not configure an EventLog return status `501` for
subscribe requests.

For scalability, implementations SHOULD persist EventLog data in durable storage
and keep only connection-local flow-control state in process memory. Durable
replay progress checkpoints are client/agent state, not server EventLog memory.

[[def:Stream ID]]
~ A stable identifier for the logical event stream domain used to issue
[[ref:Progress Token]] values. A Stream ID identifies the stream continuity
domain (for example, tenant-partition stream), is not tied to a single
process instance, and MUST remain stable across restarts, horizontal scaling,
and failover. It MUST NOT include process-specific identifiers. It SHOULD
identify a stable tenant-partitioned logical stream domain.

[[def:Stream Epoch]]
~ A generation identifier for a [[ref:Stream ID]]. Epoch changes when replay
continuity cannot be guaranteed (for example, destructive reset or non-compatible
backend migration). Progress tokens from older epochs are invalid. Epoch values
are compared by equality only and SHOULD be generated as UUID v4 values.

[[def:Progress Token]]
~ An opaque replay position object with the shape:
`{ streamId, epoch, position, messageCid }`.
`position` is monotonic within the `(streamId, epoch)` domain. Clients MUST
persist and replay progress tokens exactly as provided, and MUST NOT synthesize
or transform them. Position ordering comparisons MUST be numeric (BigInt-safe),
not lexicographic. Progress tokens are source-local resume artifacts and MUST
NOT be reused across different remote providers or different logical streams.

## Topology

<img src="images/topology.svg" style="display: block; margin: 0 auto; padding: 1em 0; width: 100%; max-width: 1000px;" />

## Technical Stack

Decentralized Web Nodes are comprised of the following architectural layers:

| Layer | Description |
|-------|-------------|
| **Transport** | HTTP and WebSocket endpoints for message delivery |
| **Identity** | DID resolution (`did:dht`, `did:jwk`, `did:key`, `did:web`) |
| **Signing** | JOSE (JWS with Ed25519, secp256k1, secp256r1) |
| **Encryption** | DWN encryption envelope (`A256CTR`, `X25519-HKDF-SHA256+A256KW`), HKDF key derivation |
| **Interfaces** | Records (Write/Read/Query/Subscribe/Delete/Count), Protocols (Configure/Query), Messages (Read/Query/Subscribe) |
| **Authorization** | Owner, delegate, permission grant, protocol rules (priority cascade) |
| **Message Processing** | JSON Schema validation, parse, authenticate, authorize, handle |
| **Storage** | MessageStore with durable replication feed, DataStore, EventLog, ResumableTaskStore |


## Protocols

[[ref:Protocols]] are declarative rule sets that describe how DWNs handle specific types and structures of data. Through [Protocol Definitions](#protocol-definitions) a DWN Owner defines the types, hierarchy, access control, size constraints, encryption requirements, and tag schemas.

This promotes interoperability between users and apps, avoiding bespoke implementation details often needed within traditional application development.

<tab-panels selected-index="0">
<nav>
  <button type="button">Simple Protocol</button>
  <button type="button">Protocol With Roles</button>
  <button type="button">Protocol With Tags</button>
  <button type="button">Encryption-Required Protocol</button>
  <button type="button">Collaborative Document (Squash)</button>
</nav>

<section>

In this example, a DWN owner can write images and metadata to their own DWN:
1. Images can be `image/png`, `image/jpeg` or `image/gif`, max `500MB`.
2. Image Metadata must be a child of an Image, max `100KB`.

::: example Simple Protocol - Image Storage

```json
{
  "protocol": "https://example.com/protocol/image-storage",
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
</section>

<section>

Extends the Image Storage protocol with roles for collaborative access:
1. Viewers can `read` and `query` images and metadata.
2. Writers can `create` images and `update`/`delete` their own.
3. The author of an image can manage its metadata.

::: example Protocol With Roles - Image Sharing

```json
{
  "protocol": "https://example.com/protocol/image-sharing",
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
        { "role": "writer", "can": ["create"] },
        { "who": "author", "of": "image", "can": ["update", "delete"] }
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
</section>

<section>

Demonstrates `$tags` for enforcing structured metadata on records:

::: example Protocol With Tags - Task Management

```json
{
  "protocol": "https://example.com/protocol/tasks",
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
        { "who": "anyone", "can": ["create"] },
        { "who": "author", "of": "task", "can": ["update", "delete"] }
      ]
    }
  }
}
```
</section>

<section>

Demonstrates `encryptionRequired` on a protocol type to enforce record-level encryption:

::: example Encryption-Required Protocol - Secure Messaging

```json
{
  "protocol": "https://example.com/protocol/secure-chat",
  "published": true,
  "$keyAgreement": {
    "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<derived-protocol-public-key>" }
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
          "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<derived-role-path-public-key>" }
        },
        "$actions": [
          { "who": "author", "of": "thread", "can": ["create", "delete"] }
        ]
      },
      "message": {
        "$keyAgreement": {
          "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<derived-message-path-public-key>" }
        },
        "$actions": [
          { "role": "thread/participant", "can": ["create", "read"] }
        ]
      }
    }
  }
}
```
</section>

<section>

Demonstrates `$squash` and `$immutable` for a collaborative document editing protocol. Multiple collaborators write immutable patch records (using JSON Merge Patch or CRDT binary updates). A designated editor role can periodically squash all patches into a consolidated snapshot, reclaiming storage and providing a clean base state.

::: example Collaborative Document (Squash) - Multi-Party Editing

```json
{
  "protocol": "https://example.com/protocol/collab-doc",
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
        { "who": "anyone", "can": ["create"] },
        { "who": "author", "of": "document", "can": ["update", "delete"] }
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
        "$recordLimit": { "max": 1000, "strategy": "reject" },
        "$actions": [
          { "role": "document/collaborator", "can": ["create", "read"] },
          { "role": "document/editor", "can": ["create", "read", "squash"] }
        ]
      }
    }
  }
}
```

In this protocol:
1. Anyone can create a document. The document author manages collaborator and editor roles.
2. Collaborators write immutable patch records (JSON Merge Patch, Automerge, Loro, or plain JSON).
3. Editors can squash — creating a snapshot record that atomically deletes all older patches.
4. A `$recordLimit` of 1000 with `"reject"` strategy forces a squash before the patch count grows unbounded.
5. After a squash, queries return the snapshot plus any post-snapshot patches — everything needed to reconstruct current state.
6. The DWN never interprets patch or snapshot content — merge logic is entirely application-level.

</section>
</tab-panels>


## Service Endpoints

A [[ref:Decentralized Web Node]] is located via a DID Document service entry. Not all DIDs require service endpoints — see [Identities Without Service Endpoints](#identities-without-service-endpoints).

### DID Document Service Entry

The following DID Document Service Endpoint entry ****MUST**** be present in the DID Document of a target DID for clients to discover and address the DID owner's [[ref:Decentralized Web Nodes]]:

```json
{
  "id": "did:example:alice",
  "service": [{
    "id": "#dwn",
    "type": "DecentralizedWebNode",
    "serviceEndpoint": [
      "https://dwn.example.com",
      { "url": "https://relay.example.com", "dataRetention": "cache" }
    ]
  }]
}
```

- The service entry ****MUST**** have an `id` property with a fragment value of `#dwn`.
- The service entry ****MUST**** have a `type` property set to `DecentralizedWebNode`.
- The service entry ****MUST**** have a `serviceEndpoint` property set to one of the following:
  - A `string` value — either a URL for the DWN, or a DID URI that resolves to a DID Document containing its own DWN service entry (see [DID-as-Service-Endpoint](#did-as-service-endpoint)).
  - A map (JSON object) with a `url` property containing a URL, and an optional `dataRetention` property. See [Endpoint Entry Properties](#endpoint-entry-properties).
  - An array of `string` values and/or maps as described above. Multiple endpoints indicate nodes that sync to the same state.
- Encryption and signing keys are resolved from the DID document's verification methods, not from the service endpoint entry.



#### Endpoint Entry Properties {#endpoint-entry-properties}

When a `serviceEndpoint` entry is a map, the following properties are defined:

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `url` | `string` | Yes | The network URL (or DID URI) of the DWN endpoint. |
| `dataRetention` | `string` | No | `"cache"` when the node operates as a best-effort relay/cache. |

When `dataRetention` is absent, or when the entry is a bare `string`, the endpoint is implicitly a full node — it retains all messages and their associated record data indefinitely (subject to normal protocol-level constraints such as `$recordLimit`).

A `"cache"` endpoint is a best-effort relay. It ****SHOULD**** accept incoming messages, ****SHOULD**** attempt to forward them to the tenant's full endpoints, and ****MAY**** manage its record data retention at its own discretion. A `"cache"` endpoint makes no guarantee of data durability.

A bare string `"https://dwn.example.com"` is equivalent to `{ "url": "https://dwn.example.com" }` — existing DID documents with string-only endpoints remain valid with unchanged semantics.

::: note
This specification does not prescribe a transport protocol. The `serviceEndpoint` URLs identify the network location of a DWN; the transport layer (HTTP, WebSocket, or other) is defined by a separate transport specification. Production deployments ****SHOULD**** use encrypted transport (e.g., HTTPS, WSS).
:::

### DID-as-Service-Endpoint {#did-as-service-endpoint}

A `serviceEndpoint` value ****MAY**** be a DID URI instead of a URL. This enables scenarios where multiple DIDs share a common DWN infrastructure without duplicating endpoint configuration — for example, an organization DID whose members' DID documents each point to the organization's DID for DWN resolution.

When a client encounters a DID URI as a `serviceEndpoint` value, it ****MUST**** resolve that DID, locate its `#dwn` service entry, and use the resolved endpoint URLs. This process ****MAY**** recurse if the resolved DID's service endpoint is itself a DID URI.

To prevent infinite loops or excessive resolution chains, implementations ****MUST**** enforce a maximum resolution depth of **3**. If the depth limit is exceeded without finding a concrete URL, the endpoint ****MUST**** be treated as unresolvable and skipped.

```
DID A  →  serviceEndpoint: "did:dht:orgB"    (depth 1)
DID B  →  serviceEndpoint: "https://dwn.org"  (depth 2, resolved)
```

### Multiple Endpoints

When a DID document contains multiple [[ref:Service Endpoint]] URLs (after resolving any DID URIs), a client ****SHOULD**** implement failover by attempting alternative endpoints when a request fails.

Endpoints with no `dataRetention` property (including bare string entries) are full nodes and ****SHOULD**** be treated as equivalent replicas. The client ****MAY**** select any full endpoint for a given request.

Endpoints with `"dataRetention": "cache"` are best-effort relays. A client ****MAY**** send write operations to any endpoint (including cache endpoints). For read operations, clients ****SHOULD**** prefer full endpoints when available, as cache endpoints may not retain all record data.

#### Forwarding to Peer Endpoints {#forwarding-to-peer-endpoints}

When a DWN server successfully processes a `RecordsWrite` or `RecordsDelete` message for a [[ref:Tenant]], it ****MAY**** forward that message to the tenant's other DWN service endpoints as discovered from the tenant's DID document. This enables provider-level replication without requiring the tenant's agent to mediate synchronization between endpoints.

When forwarding:
- The server ****MUST**** send the original signed message (including the author's signature) unmodified. The receiving endpoint validates the message using the original author's authorization — the forwarding server does not re-sign the message.
- The server ****SHOULD**** resolve the tenant's DWN service endpoints by performing DID resolution and cache the result with an appropriate TTL.
- The server ****SHOULD**** treat a `409` (conflict) response from a peer endpoint as success (the peer already has the message).
- The server ****SHOULD**** implement retry with exponential backoff for transient failures.
- Because the forwarded message is indistinguishable from a direct client submission (it carries the original author's signature with no transport-level provenance), a receiving endpoint that also supports forwarding may attempt to forward the same message back to the original sender. This is harmless — the `409` (conflict) response terminates the cycle in a single round trip. Implementations ****SHOULD**** track recently forwarded `messageCid` values (e.g., via a short-lived cache) to avoid unnecessary outbound requests, but ****MUST NOT**** rely on this as a correctness mechanism.

::: note
Forwarding is a provider-level optimization. It complements but does not replace durable feed synchronization — `MessagesQuery`, `MessagesRead`, `MessagesSubscribe`, and replicated message application remain the authoritative mechanism for achieving convergence between a tenant's DWN endpoints.
:::

#### Read Proxying {#read-proxying}

A DWN that holds a message envelope but does not have the corresponding record data locally available ****MAY**** transparently proxy the read request to a peer endpoint.

When a DWN receives a `RecordsRead` for a record whose message exists locally but whose data is not available:

1. The node ****SHOULD**** identify at least one peer endpoint for the tenant from the DID document's `#dwn` service entry, preferring full endpoints (those without `"dataRetention": "cache"`).
2. The node ****SHOULD**** issue a `RecordsRead` to the peer endpoint, forwarding the original authorization or using its own delegated authorization.
3. If the peer returns the data, the node ****SHOULD**** return it to the original requester as if it were a local read.
4. The node ****MAY**** cache the returned data locally for future requests.
5. If no peer endpoint is reachable or no peer holds the data, the node ****SHOULD**** return a `410` status with the `recordsWrite` message in the response entry, as defined in the `RecordsRead` response section.

::: note
Read proxying is transparent to the requesting party. The requester sees a normal `RecordsRead` response regardless of whether the data was served from local storage, fetched from IPFS, or proxied from a peer DWN endpoint. The proxying behavior is an implementation detail of the responding node.
:::

### Identities Without Service Endpoints {#identities-without-service-endpoints}

Not all DIDs require a DWN service endpoint. DID methods that produce self-contained DID documents without service entries (such as `did:jwk` and `did:key`) are valid for use as:

- **Delegate identities**: A DID used solely as a delegate (via [[ref:Delegated Grant]]) does not need its own DWN. The delegate signs messages on behalf of a grantor, and those messages are processed by the grantor's DWN.
- **Local-only identities**: A DID used only with a local DWN instance (not replicated to any remote node) does not require a publicly discoverable service endpoint. The application provides the DWN connection directly rather than resolving it from the DID document.
- **Signing-only identities**: A DID used only for attestation or signature verification does not interact with a DWN at all.

When a client attempts to resolve DWN endpoints for a DID that has no `#dwn` service entry, it ****MUST NOT**** treat this as an error. The client ****SHOULD**** return an empty set of endpoints, allowing the caller to decide whether the absence is expected (e.g., delegate identity) or an error (e.g., attempting to send a message to a remote DWN).


## Messages

All [[ref:Decentralized Web Node]] operations are performed by processing individual messages. Each message is a JSON object containing a descriptor, optional authorization, and optional data. Messages are processed one at a time via `processMessage(tenant, message, options?)`.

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
  - The object ****MUST**** contain an `interface` property, and its value ****MUST**** be one of: `Records`, `Protocols`, or `Messages`.
  - The object ****MUST**** contain a `method` property, and its value ****MUST**** be one of: `Configure`, `Count`, `Delete`, `Query`, `Read`, `Subscribe`, or `Write`.
  - The object ****MUST**** contain a `messageTimestamp` property, and its value ****MUST**** be an [[spec:rfc3339]] ISO 8601 timestamp representing when the message was created.
  - Individual interface methods define additional properties in the [Interfaces](#interfaces) section.

- Message objects ****MAY**** contain an `authorization` property. If present, its value ****MUST**** be an [Authorization Model](#message-authorization) object. Messages that require authorization (writes, deletes, configures, etc.) ****MUST**** include this property. Some read and query operations on published records may omit it.

- Message objects ****MAY**** contain an `encodedData` property in **responses** (e.g., `RecordsQuery`, `RecordsSubscribe`). If present, its value ****MUST**** be a `base64url` encoded string of the record's data. This property is a read-side optimization: when the data payload is **30,000 bytes or fewer**, the server ****MAY**** include the data inline via `encodedData` in query and subscribe results rather than requiring a separate `RecordsRead`. The `encodedData` property is ****NOT**** a valid field in write requests — when writing records, data ****MUST**** always be provided via the data stream (HTTP body) regardless of size.

::: note
The data CID (`dataCid`) in the descriptor is computed using DAG-PB (UnixFS) encoding.
:::

::: note
Since record data is content-addressed using IPFS-compatible CIDs (DAG-PB/UnixFS), nodes ****MAY**** resolve record data from any source that can provide content matching the `dataCid`, including IPFS, BitTorrent, or other content-addressed networks. The authenticity of the data is verified by recomputing the CID from the received content and comparing it to the `dataCid` in the signed message descriptor.
:::

### Record ID Generation {#recordid-generation}

The [[ref:Record ID]] for a logical record is deterministically generated from the initial `RecordsWrite` message as follows:

1. Construct a JSON object containing all properties of the initial write's `descriptor` plus an `author` property set to the DID of the message author.
2. [DAG-CBOR](https://github.com/ipld/specs/blob/master/block-layer/codecs/dag-cbor.md) encode the composed object.
3. Generate a [Version 1 CID](https://docs.ipfs.io/concepts/content-addressing/#identifier-formats) from the DAG-CBOR encoded object using SHA-256.
4. The stringified CID is the Record ID.

A message is the [[ref:Initial Write]] for a record when its [[ref:Entry ID]] equals its [[ref:Record ID]]. Both are computed using the same formula: `CID({ ...descriptor, author })`.

### Interfaces and Methods

The following table lists all supported interface-method combinations:

| Interface   | Method      | Description |
|-------------|-------------|-------------|
| `Records`   | `Write`     | Create or update a record |
| `Records`   | `Read`      | Read a single record by filter |
| `Records`   | `Query`     | Query for records matching filters |
| `Records`   | `Subscribe` | Subscribe to real-time record events |
| `Records`   | `Delete`    | Delete a record (tombstone) |
| `Records`   | `Count`     | Count records matching filters |
| `Protocols` | `Configure` | Install or update a protocol definition |
| `Protocols` | `Query`     | Query installed protocols |
| `Messages`  | `Read`      | Read any message by its CID |
| `Messages`  | `Query`     | Page through the durable message feed |
| `Messages`  | `Subscribe` | Subscribe to all message events |

### Message Authorization

Messages that require authorization ****MUST**** include an `authorization` property. The authorization model supports multiple layers of signing to handle owner signatures, delegated grants, and standard author signatures.

#### Authorization Model

The `authorization` property, when present, ****MUST**** be an object composed as follows:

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

- The object ****MUST**** contain a `signature` property, and its value ****MUST**** be a [[spec:rfc7515]] General JSON Web Signature (JWS). This is the [[ref:Author]]'s signature.
- The object ****MAY**** contain an `ownerSignature` property. If present, its value ****MUST**** be a General JWS signed by the DWN [[ref:Tenant]]. This is used when the owner co-signs a record for retention in their DWN (e.g., storing a record authored by another DID).
- The object ****MAY**** contain an `authorDelegatedGrant` property. If present, its value ****MUST**** be a complete `RecordsWrite` message representing the [[ref:Delegated Grant]] being invoked. When present, the [[ref:Author]] is extracted from the grantor of the delegated grant, not from the direct signer.
- The object ****MAY**** contain an `ownerDelegatedGrant` property. If present, its value ****MUST**** be a complete `RecordsWrite` message representing a delegated grant for owner-level operations.

#### JWS Signature Structure

Each JWS (General JSON Web Signature) in the authorization model ****MUST**** conform to [[spec:rfc7515]] and be composed as follows:

- The JWS ****MUST**** include a `protected` header containing:
  - An `alg` property with the signing algorithm (e.g., `EdDSA`, `ES256K`, `ES256`).
  - A `kid` property with a [DID URL](https://w3c.github.io/did-core/#example-a-unique-verification-method-in-a-did-document) identifying the verification key.
- The JWS ****MUST**** include a `payload` property with a base64url-encoded JSON object (the Signature Payload).

#### Signature Payload

The signature payload is a JSON object that binds the authorization to the message descriptor and optionally references grants, delegation, and roles:

- The object ****MUST**** contain a `descriptorCid` property — the stringified CID of the DAG-CBOR encoded `descriptor` object.
- The object ****MAY**** contain a `permissionGrantId` property — the [[ref:Permission Grant]] `recordId` being invoked by a direct Records or Protocols operation.
- The object ****MAY**** contain a `permissionGrantIds` property — a non-empty array of [[ref:Permission Grant]] `recordId` values being invoked by a Messages operation.
- The object ****MAY**** contain a `delegatedGrantId` property — the `recordId` of the [[ref:Delegated Grant]] being used.
- The object ****MAY**** contain a `protocolRole` property — the [[ref:Protocol Path]] of the [[ref:Role]] being invoked for protocol-based authorization.

The author signature payload ****MUST NOT**** contain both `permissionGrantId` and `permissionGrantIds`. Records and Protocols operations that invoke a direct grant ****MUST**** use `permissionGrantId`. Messages operations that invoke permission grants ****MUST**** use `permissionGrantIds`, including the single-grant case. `permissionGrantIds` values ****MUST**** be unique and sorted in ascending lexicographic order.

The descriptor and author signature payload grant invocation fields ****MUST**** match exactly. An owner signature on a `RecordsWrite` only proves owner retention/consent and does not repeat the author's grant invocation fields.

For `RecordsWrite` messages, the signature payload ****MUST**** additionally contain:
- A `recordId` property — the [[ref:Record ID]] of the record.
- A `contextId` property — the [[ref:Context ID]] of the record.
- An `attestationCid` property (if the message includes an attestation).
- An `encryptionCid` property (if the message includes encryption).

For encrypted `RecordsWrite` messages, the `encryptionCid` ****MUST**** be the stringified CID of the DAG-CBOR encoded top-level `encryption` property. The author signature and, if present, the `ownerSignature` ****MUST**** carry the matching `encryptionCid`. Implementations ****MUST**** reject an encrypted `RecordsWrite` if a required `encryptionCid` is absent or does not match the message's `encryption` property.

#### Authorization Priority Cascade

When processing a message, the implementation ****MUST**** evaluate authorization in the following priority order. The first matching condition grants authorization:

1. **Owner Signature** — If the message includes an `ownerSignature` and the signer matches the [[ref:Tenant]], the message is authorized.
2. **Owner Delegate** — If the message includes an `ownerDelegatedGrant`, validate the delegated grant and authorize if valid.
3. **Author is Tenant** — If the [[ref:Author]] of the message matches the [[ref:Tenant]] DID, the message is authorized.
4. **Permission Grant** — If the message invokes one or more permission grants, validate the referenced [[ref:Permission Grant]] records (check grantor/grantee, active date range, revocation status, scope match). A plural grant invocation is all-or-nothing: every referenced grant must be valid.
5. **Protocol Authorization** — Check the record's protocol `$actions` rules for matching `who`/`role` authorization.
6. **Deny** — If none of the above conditions are met, the message ****MUST**** be rejected with status `401`.

::: note
Some operations allow anonymous access without authorization. `RecordsRead` and `RecordsQuery` for published records, and `ProtocolsQuery` for published protocols, do not require an `authorization` property.
:::

#### Attestation

Attestation is an optional feature available only on `RecordsWrite` messages that provides third-party signatures on the content, separate from the author's authorization signature.

- If present, the `attestation` property ****MUST**** be a [[spec:rfc7515]] General JWS.
- The attestation payload is the `descriptorCid` of the message.
- Attestation does not grant authorization — it is a content endorsement.
- Multiple attestation signatures are supported via the JWS `signatures` array.

### Response Objects

Each message processed by a [[ref:Decentralized Web Node]] produces a single response object. Messages are processed individually, not batched.

Every response object ****MUST**** contain a `status` property composed as follows:

- The `status` object ****MUST**** have a `code` property — an integer set to the appropriate [HTTP Status Code](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status).
- The `status` object ****MUST**** have a `detail` property — a string describing a terse summary of the status.

#### Reply Types

Different interface methods return different response shapes. All share the `status` property.

**Generic Reply** — Used for writes, deletes, and configures:
```json
{
  "status": { "code": 202, "detail": "Accepted" }
}
```

**Query Reply** — Used for `RecordsQuery` and `ProtocolsQuery`:
```json
{
  "status": { "code": 200, "detail": "OK" },
  "entries": [ ... ],
  "cursor": { ... }
}
```
- The `entries` property contains the matching message entries. If no results are found, `entries` ****MUST**** be an empty array.
- The `cursor` property, if present, provides a pagination cursor for fetching the next page.

**Read Reply** — Used for `RecordsRead`:

For a live record:
```json
{
  "status": { "code": 200, "detail": "OK" },
  "entry": {
    "recordsWrite": { ... },
    "data": "<ReadableStream>"
  }
}
```

For a deleted record:
```json
{
  "status": { "code": 404, "detail": "Not Found" },
  "entry": {
    "recordsDelete": { ... },
    "initialWrite": { ... }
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
- The `data` property is only present if the message is a `RecordsWrite`.

**Messages Query Reply** — Used for `MessagesQuery`:
```json
{
  "status": { "code": 200, "detail": "OK" },
  "entries": [{
    "seq": "42",
    "messageCid": "bafy...",
    "isLatestBaseState": true,
    "protocol": "https://example.com/protocol",
    "message": { ... },
    "encodedData": "<base64url>"
  }],
  "cursor": {
    "streamId": "<stream-id>",
    "epoch": "<stream-epoch>",
    "position": "42",
    "messageCid": "bafy..."
  },
  "drained": true,
  "fingerprint": "<64-char hex>"
}
```
- `message` and `encodedData` are omitted when `cidsOnly` is `true`.
- `fingerprint` is present only for canonical replication-feed scopes (the full tenant feed or a protocol-root feed).

**Subscribe Reply** — Used for `RecordsSubscribe` and `MessagesSubscribe`:
```json
{
  "status": { "code": 200, "detail": "OK" },
  "subscription": {
    "id": "<subscription-id>",
    "close": "<function>"
  }
}
```
For `RecordsSubscribe` in snapshot mode (no cursor), the reply also includes `entries` and an optional pagination `cursor`. Events delivered through the subscription callback use a discriminated union format with `type` (`"event"`, `"eose"`, or a terminal `"error"` where specified) — see the individual interface sections for details.

**Count Reply** — Used for `RecordsCount`:
```json
{
  "status": { "code": 200, "detail": "OK" },
  "count": 42
}
```

**Replicated Apply Result** — Returned by the server-side replication apply endpoint used by sync agents:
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
- `kind` is one of `Applied`, `Duplicate`, `Superseded`, `Incomplete`, `Invalid`, or `Deferred`.
- `Incomplete` results include structured dependency references that a sync agent can fetch and retry.

#### Status Codes

| Code | Meaning | Used By |
|------|---------|---------|
| **200** | OK — successful read, query, subscribe, or count | Read, Query, Subscribe, Count |
| **202** | Accepted — message stored successfully | Write, Delete, Configure |
| **204** | No Content — initial write accepted without data stream | Write (initial write with no data) |
| **400** | Bad Request — malformed or invalid message | All |
| **401** | Unauthorized — failed authorization | All |
| **404** | Not Found — record or message not found | Read, Delete |
| **409** | Conflict — incoming message is not the newest | Write, Delete |
| **410** | Gone — provided progress token is no longer replayable (e.g., retention gap, stream epoch mismatch) | MessagesQuery, Subscribe |
| **501** | Not Implemented — interface method or required feature (e.g., replication feed or EventLog) not available | MessagesQuery, Subscribe |

## Interfaces

### Records

To maximize decentralized app and service interoperability, the Records interface of Decentralized Web Nodes 
provides a mechanism to store data governed by shared protocols. By storing data in accordance with a 
protocol definition — which specifies schemas, access control rules, encryption requirements, and 
hierarchical structure — apps and services can leverage the same datasets across one another, enabling 
a cohesive, cross-platform, cross-device, cross-app experience for users. All records ****MUST**** belong 
to a protocol.

#### `RecordsRead`

`RecordsRead` messages read a single record from a [[ref:Decentralized Web Node]] using a filter object (the same filter format as `RecordsQuery`).

##### Descriptor

- The message object ****MUST**** contain a `descriptor` property composed as follows:
  - `interface` — ****MUST**** be `"Records"`.
  - `method` — ****MUST**** be `"Read"`.
  - `messageTimestamp` — ****MUST**** be an [[spec:rfc3339]] timestamp.
  - `filter` — ****MUST**** be a `RecordsFilter` object (see [RecordsQuery Filters](#recordsquery)). Typically filtered by `recordId`.
  - `dateSort` — ****MAY**** be present. When specified, `RecordsRead` behaves as a "top-1 query" — the implementation returns the single record that would appear first given the sort order. Valid values are the same as [RecordsQuery Date Sort](#date-sort): `CreatedAscending`, `CreatedDescending`, `PublishedAscending`, `PublishedDescending`, `UpdatedAscending`, `UpdatedDescending`.
  - `permissionGrantId` — ****MAY**** be present.
- The message ****MAY**** contain an `authorization` property. Published records can be read anonymously without authorization.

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

##### Response

**Live record** (status `200`):
```json
{
  "status": { "code": 200, "detail": "OK" },
  "entry": {
    "recordsWrite": { ... },
    "data": "<ReadableStream>"
  }
}
```

**Deleted record** (status `404`):
```json
{
  "status": { "code": 404, "detail": "Not Found" },
  "entry": {
    "recordsDelete": { ... },
    "initialWrite": { ... }
  }
}
```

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

Returned when the message envelope exists in the [[ref:Message Store]] but the associated record data is not available locally and could not be retrieved from a peer endpoint. This can occur when a storage-constrained node has evicted the record data or when read proxying to peer endpoints fails. The response includes the `recordsWrite` message so the requester knows the record exists and can attempt to retrieve the data from an alternative endpoint.

##### Authorization

Authorization is evaluated in the following cascade:
1. Author is [[ref:Tenant]] — allowed.
2. Record is published — allowed without authorization.
3. Author is the `recipient` of the record — allowed.
4. Author is the original author of the record — allowed.
5. [[ref:Permission Grant]] — validate grant scope.
6. Protocol authorization — check protocol `$actions` rules.
7. Deny with status `401`.

#### `RecordsQuery`

`RecordsQuery` messages query for records matching specified filters, with support for sorting and pagination.

##### Descriptor

- The message object ****MUST**** contain a `descriptor` property composed as follows:
  - `interface` — ****MUST**** be `"Records"`.
  - `method` — ****MUST**** be `"Query"`.
  - `messageTimestamp` — ****MUST**** be an [[spec:rfc3339]] timestamp.
  - `filter` — ****MUST**** be a `RecordsFilter` object (see below).
  - `dateSort` — ****MAY**** be present (see below).
  - `pagination` — ****MAY**** be present (see below).
  - `permissionGrantId` — ****MAY**** be present.
- The message ****MAY**** contain an `authorization` property. Anonymous queries for published records are permitted.

##### RecordsFilter

The `filter` object ****MUST**** contain at least one property. It ****MAY**** contain any combination of the following:

| Property | Type | Description |
|----------|------|-------------|
| `recordId` | `string` | Exact match on Record ID |
| `author` | `string` or `string[]` | Filter by author DID(s). An array matches any of the listed DIDs. |
| `attester` | `string` | Exact match on attester DID |
| `recipient` | `string` or `string[]` | Filter by recipient DID(s). An array matches any of the listed DIDs. |
| `protocol` | `string` | Exact match on protocol URI (normalized) |
| `protocolPath` | `string` | Exact match on protocol path |
| `contextId` | `string` | **Prefix match** on context ID — returns all records whose context ID starts with this value, enabling queries across an entire context hierarchy |
| `schema` | `string` | Exact match on schema URI (normalized) |
| `parentId` | `string` | Exact match on parent record ID |
| `dataFormat` | `string` | Exact match on IANA media type |
| `dataCid` | `string` | Exact match on data CID |
| `published` | `boolean` | Filter by publication state |
| `tags` | `object` | Filter by tag values (see below) |
| `dataSize` | `RangeFilter` | Filter by data size in bytes |
| `dateCreated` | `RangeFilter` | Filter by record creation date range |
| `datePublished` | `RangeFilter` | Filter by publication date range |
| `dateUpdated` | `RangeFilter` | Filter by last update date range (maps to `messageTimestamp` internally) |

**Range Filters** use an object with `gt`, `gte`, `lt`, `lte` properties (greater-than, greater-than-or-equal, less-than, less-than-or-equal).

**Tag Filters** support:
- Exact match: `{ "tags": { "category": "news" } }` (string, number, or boolean values)
- Prefix match: `{ "tags": { "category": { "startsWith": "ne" } } }`
- Range: `{ "tags": { "priority": { "gte": 1, "lte": 5 } } }`

###### Filter Semantics

The following implicit behaviors apply when evaluating filters:

- **`datePublished` implies `published: true`**: If a `datePublished` range is specified, only published records are considered, regardless of the `published` field's value.
- **`contextId` is a prefix match**: A `contextId` filter value of `"abc"` matches records with context IDs `"abc"`, `"abc/def"`, `"abc/def/ghi"`, etc. This enables querying all records in a context hierarchy.
- **`dateUpdated` maps to `messageTimestamp`**: The `dateUpdated` filter corresponds to the record's `messageTimestamp`, which is updated on each write.
- **Empty arrays are no-ops**: If `author` or `recipient` is set to an empty array `[]`, the filter field is ignored (treated as if it were not present).

##### Date Sort

The `dateSort` field controls result ordering. Valid values:
- `CreatedAscending` / `CreatedDescending` — sort by `dateCreated`
- `PublishedAscending` / `PublishedDescending` — sort by `datePublished` (implicitly restricts results to published records)
- `UpdatedAscending` / `UpdatedDescending` — sort by `messageTimestamp`

If `dateSort` is omitted, results ****MUST**** be sorted by `dateCreated` in ascending order.

##### Pagination

The `pagination` object supports cursor-based pagination:
- `cursor` — ****MAY**** be present. A `PaginationCursor` from a previous query response to fetch the next page.
- `limit` — ****MAY**** be present. An integer limiting the number of results returned.

##### Response

```json
{
  "status": { "code": 200, "detail": "OK" },
  "entries": [ ... ],
  "cursor": { ... }
}
```

- `entries` — an array of matching `RecordsWrite` messages. Only `RecordsWrite` messages are returned; deleted records are excluded (their latest base state is a `RecordsDelete`, which does not match). If no results are found, `entries` ****MUST**** be an empty array.
- `cursor` — if present, can be passed in a subsequent query's `pagination.cursor` to fetch the next page.

For records that have been updated (i.e., the returned `RecordsWrite` is not the [[ref:Initial Write]]), the response entry ****MUST**** include an `initialWrite` property containing the record's initial `RecordsWrite` message. This provides consumers with access to the record's immutable properties regardless of which write is current.

##### Authorization

- **Anonymous queries** (no `authorization`): ****MUST**** return only published records.
- **Owner queries** (author is [[ref:Tenant]]): ****MUST**** return all matching records with no visibility restrictions.
- **Non-owner queries**: results ****MUST**** be dynamically filtered to include only records the requester is authorized to see. The DWN constructs a union of the following visibility categories:
  1. **Published records** — always included (unless the filter explicitly sets `published: false`).
  2. **Authored by requester** — unpublished records where the record's `author` matches the requester's DID.
  3. **Addressed to requester** — unpublished records where the record's `recipient` matches the requester's DID.
  4. **Protocol-authorized** — if the requester invokes a `protocolRole`, unpublished records at the authorized protocol path.
- **Protocol role-based queries**: the `protocolRole` in the authorization payload triggers protocol authorization, which validates the role before granting visibility to the protocol path's records. Queries that do not invoke a `protocolRole` do not trigger protocol authorization — visibility is limited to the three categories above (published, authored, addressed).

::: example RecordsQuery - Query by protocol and path with pagination
```json
{
  "descriptor": {
    "interface": "Records",
    "method": "Query",
    "messageTimestamp": "2024-01-15T10:30:00.000000Z",
    "filter": {
      "protocol": "https://example.com/protocol/social",
      "protocolPath": "thread"
    },
    "dateSort": "CreatedDescending",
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
    "protocol": "https://example.com/protocol/social",
    "protocolPath": "thread/reply",
    "recipient": "did:example:bob",
    "schema": "https://example.com/schemas/reply",
    "tags": { "category": "general", "priority": 1 },
    "parentId": "bafy...",
    "dataCid": "bafy...",
    "dataSize": 1024,
    "dateCreated": "2024-01-15T10:30:00.000000Z",
    "messageTimestamp": "2024-01-15T10:30:00.000000Z",
    "published": false,
    "datePublished": "2024-01-15T10:30:00.000000Z",
    "dataFormat": "application/json",
    "permissionGrantId": "bafy...",
    "squash": true
  },
  "authorization": { ... },
  "attestation": { ... },
  "encryption": { ... }
}
```

##### Top-Level Properties

- The message ****MUST**** contain a `recordId` property — the [[ref:Record ID]] of the logical record. For initial writes, this is generated via the [Record ID Generation Process](#recordid-generation). For updates, this ****MUST**** match the initial write's Record ID.
- The message ****MUST**** contain a `contextId` property. See [Computed Context IDs](#computed-context-ids).
- The message ****MUST**** contain a `descriptor` property (see below).
- The message ****MAY**** contain an `authorization` property (see [Message Authorization](#message-authorization)).
- The message ****MAY**** contain an `attestation` property — a General JWS for third-party attestation (see [Attestation](#attestation)).
- The message ****MAY**** contain an `encryption` property (see [Encryption](#encryption)).

::: note
When a `RecordsWrite` message is returned in query or subscribe results, the server ****MAY**** include an `encodedData` property containing the `base64url`-encoded record data for payloads of 30,000 bytes or fewer. This is a read-side convenience — it is not part of the write message schema.
:::

##### Descriptor Properties

- `interface` — ****MUST**** be `"Records"`.
- `method` — ****MUST**** be `"Write"`.
- `messageTimestamp` — ****MUST**** be an [[spec:rfc3339]] timestamp. Used for conflict resolution between writes.
- `dateCreated` — ****MUST**** be an [[spec:rfc3339]] timestamp set when the record is first created. This is an **immutable** property.
- `dataFormat` — ****MUST**** be a string corresponding to a registered [IANA Media Type](https://www.iana.org/assignments/media-types/media-types.xhtml) (e.g., `application/json`, `image/png`). This is a **mutable** property.
- `dataCid` — ****MUST**** be the stringified CID of the DAG-PB (UnixFS) encoded data. This is a **mutable** property.
- `dataSize` — ****MUST**** be an integer representing the byte size of the data. This is a **mutable** property.
- `protocol` — ****MUST**** be present. Its value ****MUST**** be a URI denoting the protocol the record belongs to. This is an **immutable** property.
- `protocolPath` — ****MUST**** be present. Its value is the [[ref:Protocol Path]] (e.g., `"thread/reply"`). This is an **immutable** property.
- `schema` — ****MAY**** be present. If present, its value ****MUST**** be a URI indicating the schema of the data. This is an **immutable** property.
- `recipient` — ****MAY**** be present. If present, its value ****MUST**** be a DID string. This is an **immutable** property.
- `parentId` — ****MAY**** be present. Represents the [[ref:Record ID]] of the parent record when creating a child record within a protocol hierarchy. This is derived from the parent's [[ref:Context ID]]. This is an **immutable** property.
- `tags` — ****MAY**** be present. If present, its value ****MUST**** be an object of key-value pairs where values are strings, numbers, booleans, or arrays of strings/numbers. Tags are **mutable** and can be updated.
- `published` — ****MAY**** be present. If `true`, the record is publicly accessible without authorization. This is a **mutable** property that can be toggled between `true` and `false` on subsequent updates, allowing records to be published and unpublished.
- `datePublished` — ****MAY**** be present. ****MUST**** be present if `published` is `true`. An [[spec:rfc3339]] timestamp of when the record was published. This is a **mutable** property.
- `permissionGrantId` — ****MAY**** be present. The `recordId` of the [[ref:Permission Grant]] authorizing this write.
- `squash` — ****MAY**** be present. If present, ****MUST**** be `true`. When `true`, this record is a squash (snapshot) write. The protocol rule set at this record's `protocolPath` ****MUST**** have `$squash: true`; otherwise the message is rejected with status `400`. A squash write ****MUST**** be an [[ref:Initial Write]] (a new record, not an update). See [Squash Writes](#squash-writes) for processing semantics. This is an **immutable** property.

##### Immutable vs Mutable Properties

The following properties are **immutable** — they are set on the [[ref:Initial Write]] and ****MUST NOT**** change across updates: `protocol`, `protocolPath`, `schema`, `recipient`, `parentId`, `dateCreated`, `squash`.

The following properties are **mutable** — they may change on subsequent writes: `dataCid`, `dataSize`, `dataFormat`, `datePublished`, `published`, `messageTimestamp`, `tags`.

##### Record Lifecycle

1. **Initial Write**: The first `RecordsWrite` for a record. The [[ref:Entry ID]] equals the [[ref:Record ID]].
2. **Updates**: Subsequent `RecordsWrite` messages with the same `recordId`. Immutable properties ****MUST**** remain unchanged. The newest `messageTimestamp` wins; if timestamps are equal, the lexicographically greater CID wins.
3. **Delete**: A `RecordsDelete` message tombstones the record. The [[ref:Initial Write]] is always retained.
4. **Write after Delete**: A `RecordsWrite` message for a record that has been deleted ****MUST**** be rejected with status `400`. Once a record is deleted, it cannot be re-opened via a new write. A new record with a new Record ID must be created instead.

#### `RecordsSubscribe`

`RecordsSubscribe` creates a real-time subscription to record events (writes and deletes) matching specified filters. It supports two modes:

- **Snapshot mode** (default, no cursor): Atomically returns the current matching records as an initial snapshot alongside the subscription. This eliminates the race condition that would exist if clients had to query and subscribe separately — no events are missed between establishing the subscription and receiving the current state.
- **Cursor mode** (with cursor): Replays missed events from the [[ref:EventLog]] starting after a previously persisted [[ref:Progress Token]], sends an EOSE (End-of-Stored-Events) marker, then continues with live events. This enables clients to reconnect after a disconnect without missing or re-fetching data.

This requires an [[ref:EventLog]] to be configured on the DWN.

##### Descriptor

- The message object ****MUST**** contain a `descriptor` property composed as follows:
  - `interface` — ****MUST**** be `"Records"`.
  - `method` — ****MUST**** be `"Subscribe"`.
  - `messageTimestamp` — ****MUST**** be an [[spec:rfc3339]] timestamp.
  - `filter` — ****MUST**** be present. Uses the same filter format as [RecordsQuery](#recordsquery).
  - `dateSort` — ****MAY**** be present. Controls ordering of the initial `entries`. Same values as [RecordsQuery Date Sort](#date-sort).
  - `pagination` — ****MAY**** be present. Controls pagination of the initial `entries`. Same format as [RecordsQuery Pagination](#pagination). Only applicable in no-cursor mode.
  - `cursor` — ****MAY**** be present. A [[ref:Progress Token]] obtained from a prior subscription event or EventLog interaction. When present, the subscription operates in **cursor mode** (see [Processing](#processing)). When absent, the subscription operates in **snapshot mode**.
  - `permissionGrantId` — ****MAY**** be present.
- The message ****MAY**** contain an `authorization` property. Anonymous subscriptions for published records are permitted.

##### Processing

`RecordsSubscribe` operates in one of two modes depending on whether `cursor` is present in the descriptor:

**Snapshot mode** (no `cursor`): For clients subscribing for the first time. The DWN ****MUST**** perform the following steps atomically:

1. **Register the event listener** for the subscription filter. From this point, any matching events are captured.
2. **Query the current state** using the same filter, authorization, and pagination parameters. This produces the initial snapshot.
3. **Return both** the subscription and the initial entries in a single response.

This ordering ensures that any write occurring between steps 1 and 2 is delivered via the event listener. The client may receive duplicate events for records that appear in both the initial entries and the event stream; clients ****SHOULD**** deduplicate by `messageCid`.

**Cursor mode** (with `cursor`): For clients reconnecting after a disconnect. The DWN ****MUST**** delegate to the [[ref:EventLog]]:

1. **Subscribe to the EventLog** with the provided cursor token and filters. The EventLog replays stored events after that position, delivers an EOSE (End-of-Stored-Events) marker, then continues with live events.
2. **Return** the subscription. No `entries` array is included in the response — all events (catch-up and live) are delivered through the subscription callback.

If the provided cursor token is no longer replayable (for example, retention truncation or stream epoch mismatch), the DWN MUST return status `410` with error code `ProgressGap` and include `requested`, `oldestAvailable`, and `latestAvailable` progress tokens.

The catch-up → live transition (including buffering and deduplication of events that arrive during replay) is owned by the [[ref:EventLog]] implementation. The `dateSort` and `pagination` descriptor fields are ignored in cursor mode.

##### Response

**Snapshot mode** response (no `cursor` in descriptor):

```json
{
  "status": { "code": 200, "detail": "OK" },
  "subscription": {
    "id": "<subscription-id>",
    "close": "<function>"
  },
  "entries": [ ... ],
  "cursor": { ... }
}
```

- `subscription.id` — a unique identifier for the subscription.
- `subscription.close()` — terminates the subscription.
- `entries` — an array of matching `RecordsWrite` messages representing the current state at subscription time. Same format as [RecordsQuery Response](#response-1). Entries for non-initial writes include an `initialWrite` property. If no records match, `entries` ****MUST**** be an empty array.
- `cursor` — a **pagination cursor** for fetching additional pages of historical records via `RecordsQuery` with the same filter. This is distinct from the EventLog cursor on subscription events.

**Cursor mode** response (with `cursor` in descriptor):

```json
{
  "status": { "code": 200, "detail": "OK" },
  "subscription": {
    "id": "<subscription-id>",
    "close": "<function>"
  }
}
```

No `entries` or pagination `cursor` are returned. All events — both catch-up replays and live — are delivered through the subscription callback (see [Subscription Events](#subscription-events)).

If the DWN does not have an [[ref:EventLog]] configured, it ****MUST**** return status `501`.

##### Subscription Events

The subscription delivers messages as a discriminated union. Each message has a `type` field:

**Event** (`type: "event"`): A record write or delete event.

```json
{
  "type": "event",
  "cursor": {
    "streamId": "<stream-id>",
    "epoch": "<stream-epoch>",
    "position": "<monotonic-position>",
    "messageCid": "<message-cid>"
  },
  "event": {
    "message": { ... },
    "initialWrite": { ... }
  }
}
```

- `cursor` — a [[ref:Progress Token]]. Clients ****SHOULD**** persist this value so they can resume the subscription from this point after a disconnect by passing it as the `cursor` descriptor field in a new `RecordsSubscribe`.
- `event.message` — the `RecordsWrite` or `RecordsDelete` message that triggered the event.
- `event.initialWrite` — the [[ref:Initial Write]] of the record (present for updates and deletes to provide the record's immutable properties).

**EOSE** (`type: "eose"`): End-of-Stored-Events marker. Only delivered when the subscription was created with a `cursor` (cursor mode). Signals that all stored events after the provided cursor have been replayed. All subsequent messages are live events.

```json
{
  "type": "eose",
  "cursor": {
    "streamId": "<stream-id>",
    "epoch": "<stream-epoch>",
    "position": "<monotonic-position>",
    "messageCid": "<message-cid>"
  }
}
```

- `cursor` — the progress token of the last replayed stored event. If no stored events matched, this echoes the input cursor token (meaning the client was already caught up).

::: note
Unlike `RecordsQuery` which returns only `RecordsWrite` messages, the subscription event stream delivers both `RecordsWrite` and `RecordsDelete` events. This enables subscribers to maintain an accurate local view of the record state — including detecting when records are deleted.
:::

::: note
Subscriptions created without a `cursor` (snapshot mode) never receive an EOSE marker — all messages delivered through the callback are live events.
:::

##### Authorization

Authorization follows the same pattern as `RecordsQuery`: the [[ref:Tenant]], permission grants, and protocol role-based access are all supported. Anonymous subscriptions are permitted for published records. The same visibility rules apply to both the initial entries and ongoing events.

#### `RecordsDelete`

`RecordsDelete` messages tombstone a record in a [[ref:Decentralized Web Node]]. A delete is a tombstone — the [[ref:Initial Write]] is always retained with `isLatestBaseState=false` to preserve immutable property verification and encryption context.

##### Descriptor

- The message object ****MUST**** contain a `descriptor` property composed as follows:
  - `interface` — ****MUST**** be `"Records"`.
  - `method` — ****MUST**** be `"Delete"`.
  - `recordId` — ****MUST**** be the [[ref:Record ID]] of the record to delete.
  - `prune` — ****MUST**** be a boolean. When `true`, all descendant records (children, grandchildren, etc.) are also deleted via a cascading prune operation. When `false`, only the specified record is tombstoned.
  - `messageTimestamp` — ****MUST**** be an [[spec:rfc3339]] timestamp.
- The message ****MUST**** contain an `authorization` property.

##### Cascading Prune

When `prune` is `true`, the implementation ****MUST**** recursively walk all records with a `parentId` matching the deleted record's `recordId` and delete them. This operation is crash-safe — it uses a resumable task system (`ResumableTaskManager`) to ensure completion even if the process is interrupted.

##### Write After Delete

A `RecordsWrite` message for a deleted record ****MUST**** be rejected with status `400`. Once a record is tombstoned via `RecordsDelete`, it cannot be re-opened. A new record with a new Record ID must be created instead.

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

`RecordsCount` messages return the count of records matching specified filters without returning the actual record data. This uses the same filter and authorization model as `RecordsQuery`.

##### Descriptor

- The message object ****MUST**** contain a `descriptor` property composed as follows:
  - `interface` — ****MUST**** be `"Records"`.
  - `method` — ****MUST**** be `"Count"`.
  - `messageTimestamp` — ****MUST**** be an [[spec:rfc3339]] timestamp.
  - `filter` — ****MUST**** be a `RecordsFilter` object (same as [RecordsQuery](#recordsquery)).
  - `permissionGrantId` — ****MAY**** be present.
- The message ****MAY**** contain an `authorization` property.

##### Response

```json
{
  "status": { "code": 200, "detail": "OK" },
  "count": 42
}
```

The implementation is optimized to count without loading full message data. This is useful for UI pagination indicators, quota checks, and other scenarios where only the count is needed.

##### Authorization

Authorization follows the same rules as `RecordsQuery`.

#### Computed Context IDs {#computed-context-ids}

The [[ref:Context ID]] provides a hierarchical path that links records in a parent-child chain within a protocol. Since all records belong to a protocol, every record has a Context ID.

##### Computation

The Context ID is a slash-separated chain of [[ref:Record ID]]s from the root of the protocol hierarchy to the current record:

```
contextId = rootRecordId/childRecordId/grandchildRecordId/...
```

- **Root records** (records at the top level of a protocol's structure) have a Context ID equal to their Record ID: `contextId === recordId`.
- **Child records** append their own Record ID to the parent's Context ID: `contextId = parentContextId + "/" + recordId`.

##### Example

Given a protocol with structure `thread > reply > reaction`:

| Record | Record ID | Context ID |
|--------|-----------|------------|
| Thread | `abc123` | `abc123` |
| Reply to thread | `def456` | `abc123/def456` |
| Reaction to reply | `ghi789` | `abc123/def456/ghi789` |

##### Usage

Context IDs enable hierarchical queries: records within a protocol context can be queried by their `contextId`.

#### Retained Record Processing

Retained messages in the Records interface are `RecordsWrite` and `RecordsDelete` messages that determine the history and current data state of a record. A conforming implementation ****MUST**** perform the following steps to process retained messages:

##### If the message is a `RecordsWrite`:

1. Generate the message's [[ref:Entry ID]] (CID of the descriptor).
    - ****IF**** the Entry ID matches the `recordId` value of the message, this is an [[ref:Initial Write]]:
      - ****IF**** an Initial Write already exists for this record, respond with status `409` (conflict) and cease processing.
      - ****IF**** no Initial Write exists, store the message as the Initial Write and cease processing.
    - ****ELSE**** the message is an update; continue processing.
2. Ensure all immutable properties from the Initial Write remain unchanged in the inbound message (`protocol`, `protocolPath`, `schema`, `recipient`, `parentId`, `dateCreated`). If any have been mutated, reject the message with status `400` and cease processing.
3. Compare the inbound message against the current latest message for the record:
    - If the inbound message's `messageTimestamp` is **newer** than the existing latest message, store the inbound message as the new latest entry and discard the previous latest (but always retain the Initial Write).
    - If the `messageTimestamp` values are **equal**, the message with the lexicographically **greater** Entry ID (CID) wins.
    - If the inbound message is **older** or loses the tiebreaker, respond with status `409` (conflict) and cease processing.

::: note
The [[ref:Initial Write]] is **always retained** — it is never deleted, even when the record is updated or deleted. It is needed for immutable property verification and encryption context.
:::

##### If the message is a `RecordsDelete`:

1. Ensure the record specified by the inbound message's `recordId` exists. If it does not, respond with status `404` and cease processing.
2. Compare the inbound message against the current latest message for the record using the same timestamp/CID conflict resolution as `RecordsWrite`. If the inbound message loses, respond with status `409` and cease processing.
3. Store the `RecordsDelete` as the latest message. Retain the Initial Write with `isLatestBaseState=false`. Discard all intermediate `RecordsWrite` entries and their associated data.
4. If the `prune` property is `true`, enqueue a resumable task to recursively delete all descendant records (records whose `parentId` matches the deleted record's `recordId`).

#### Squash Writes {#squash-writes}

A squash write is a `RecordsWrite` with `squash: true` in its descriptor. Squash writes provide an atomic "snapshot and purge" primitive for protocol paths that accumulate many immutable records over time — such as collaborative document patches, telemetry streams, or multi-party form contributions. The squash record replaces all older sibling records at the same protocol path and parent context with a single consolidated record, reclaiming storage while preserving a clean base state for future writes.

Squash writes are the `RecordsWrite` analog of `prune` on `RecordsDelete` — a write that causes deletions as a side effect.

##### Requirements

1. The protocol rule set at the record's `protocolPath` ****MUST**** have `$squash: true`. If not, reject with status `400`.
2. A squash write ****MUST**** be an [[ref:Initial Write]] (a new record). Squash writes that are updates to an existing record ****MUST**** be rejected with status `400`.
3. Authorization ****MUST**** be evaluated using the `squash` action. If no `$actions` rule explicitly grants the `squash` action, the implementation ****MUST**** fall back to checking the `create` action — any DID authorized to `create` at this path is also authorized to `squash` when no explicit `squash` rule exists. This fallback enables simple protocols to work without additional boilerplate while allowing complex protocols to restrict squash authority to specific roles.

##### Processing

When a `RecordsWrite` with `squash: true` is successfully stored, the implementation ****MUST**** perform the following additional steps:

1. **Identify squash targets**: Query all records at the same `protocolPath` within the same parent context whose `messageTimestamp` is strictly less than the squash record's `messageTimestamp`.
2. **Delete squash targets**: Delete all matching records and their associated data. Each deleted record's [[ref:Initial Write]] is also removed (unlike normal `RecordsDelete` tombstones, squash targets are fully purged — there is no need to retain initial writes for records that have been superseded by a snapshot). This operation is crash-safe — it ****SHOULD**** use a resumable task system to ensure completion even if the process is interrupted.

Subscribers are notified of the squash via the `RecordsWrite` event for the squash record itself. No individual delete events are emitted for purged records — this matches the `prune` precedent, where the `RecordsDelete` message with `prune: true` serves as the deletion signal for all descendants. Receiving nodes re-execute the squash processing locally (see [Sync](#sync)).

##### Squash Backstop — Rejecting Stale Writes

When processing any `RecordsWrite` (squash or non-squash) at a protocol path with `$squash: true`, the implementation ****MUST**** enforce the squash backstop:

1. Find the most recent squash record (a record with `squash: true`) at the same `protocolPath` within the same parent context.
2. If one exists and the inbound message's `messageTimestamp` is less than or equal to the squash record's `messageTimestamp`, reject the inbound message with status `409` (conflict) and cease processing.

This prevents late-arriving records that predate a squash from being accepted. The squash record acts as a temporal floor — no record older than the most recent squash can exist at that path and context.

##### Recursive Squash

A squash record is itself a normal record at its protocol path. A subsequent squash write with a newer `messageTimestamp` will delete the earlier squash record along with any records written after it. This enables recursive compaction for long-lived documents — each squash consolidates the previous snapshot plus all subsequent patches into a new snapshot.

##### Query Behavior After Squash

After a squash, a `RecordsQuery` at the squashed protocol path and parent context returns:

1. The squash record (the snapshot)
2. Any records with `messageTimestamp` newer than the squash record

This gives clients everything they need to reconstruct the current state — the base snapshot plus any patches applied on top of it — without stale or redundant data.

##### Interaction with Other Directives

- **`$immutable`**: Squash writes pair naturally with `$immutable`. An `$immutable` path with `$squash: true` creates an append-only log with periodic compaction — records cannot be updated, but a squash can consolidate them.
- **`$recordLimit`**: When a `$recordLimit` is set with `strategy: "reject"`, the record limit can serve as a natural pressure valve that forces periodic squashing. Once the limit is reached, no new records can be created until a squash reduces the count.
- **`$role`**: Squash authority can be scoped to a specific role via `$actions`, enabling patterns like leader election where only a designated editor role can compact the document history.

### Protocols

[[ref:Decentralized Web Nodes]] are designed to act as the substrate upon which a wide variety of decentralized applications and services can be written. Protocols introduces a mechanism for declaratively encoding an app or service's underlying protocol rules, including segmentation of records, relationships between records, data-level requirements, and constraints on how participants interact with a protocol. All records in a DWN ****MUST**** belong to a protocol, ensuring that access control, encryption, and structural rules are always governed by a protocol definition. With the DWN Protocols mechanism, one can model the underpinning protocols for a vast array of use cases in a way that enables interop-by-default between app implementations that ride on top of them.

#### `ProtocolsConfigure`

`ProtocolsConfigure` messages install or update a protocol definition in a [[ref:Decentralized Web Node]].

##### Descriptor

- The message object ****MUST**** contain a `descriptor` property composed as follows:
  - `interface` — ****MUST**** be `"Protocols"`.
  - `method` — ****MUST**** be `"Configure"`.
  - `messageTimestamp` — ****MUST**** be an [[spec:rfc3339]] timestamp.
  - `definition` — ****MUST**** be a [Protocol Definition](#protocol-definitions) object.
  - `permissionGrantId` — ****MAY**** be present.
- The message ****MUST**** contain an `authorization` property.

##### Processing Instructions

When processing a `ProtocolsConfigure` message, a conforming implementation ****MUST**** perform the following steps:

1. Validate the `definition` against the Protocol Definition schema, including code-level validation of `uses` (alias patterns, URL normalization, no self-references), `$ref` constraints (root-level only, pure attachment point), and cross-protocol `role`/`of` alias validity.
2. If the definition contains a `uses` property (cross-protocol references), verify that: all referenced protocols are already installed in the DWN; all `$ref` type paths exist in the referenced protocol's structure; all cross-protocol `role` paths point to `$role: true` nodes; and all cross-protocol `of` paths exist in the referenced protocol's structure.
3. **Version tracking**: All `ProtocolsConfigure` messages for the same `protocol` URI ****MUST**** be stored, not just the newest. The implementation ****MUST**** track which version is the latest via an `isLatestBaseState` flag (or equivalent). This is required for **temporal protocol governance**: records created under an older protocol version continue to be governed by that version's rules. When evaluating protocol authorization, the implementation ****MUST**** use the protocol definition that was active at the time the governed record was created (`messageTimestamp` of the governing `ProtocolsConfigure` ****MUST**** be less than or equal to the `messageTimestamp` of the record being authorized).
4. **Conflict resolution**: If a configuration already exists for the same `protocol` URI with the same `messageTimestamp`, the message with the lexicographically greater CID wins.
5. Perform any indexing, setup, or optimization processes required to enforce the protocol rules.
6. Validate key-agreement and encryption configuration: a protocol definition with any type whose `encryptionRequired` is `true` ****MUST**** declare top-level `$keyAgreement`, and each path whose type has `encryptionRequired: true` ****MUST**** resolve a `$keyAgreement` directive from the protocol definition that owns the encrypted path. A path with `$role: true` ****MUST NOT**** resolve to a type with `encryptionRequired: true`; role records remain visible authorization state. Each read rule on an encrypted path ****MUST**** resolve through actor-chain or role-audience selection; a `who: "anyone"` read rule is invalid on an encrypted path. If that path grants encrypted read access through a `role`, the referenced role path ****MUST**** have `$role: true` and `$keyAgreement` in its owning protocol definition.
7. Store the configuration.
8. **Config-validity reconciliation**: After storing a `ProtocolsConfigure`, the implementation ****MUST**** re-evaluate stored initial `RecordsWrite` messages for that protocol against the governing protocol definition now known for each record's initial `messageTimestamp`. A record whose initial write remains valid under an older governing protocol definition ****MUST NOT**** be removed merely because a later protocol definition is stricter. A record whose now-known governing definition clearly does not permit its initial write ****MUST**** be removed from the local active record set. This reconciliation is limited to config-owned checks such as type/schema/dataFormat/encryption, size, tags, squash eligibility, role-recipient shape, and static create-action allowance. It ****MUST NOT**** re-run live grant, role, delegate, parent, or record-limit authorization; if validity depends on a missing dependency record, the stored record ****MUST**** be preserved. Descendant records ****MUST**** be evaluated independently rather than cascade-purged. The implementation ****MUST NOT**** synthesize a `RecordsDelete` tombstone unless it can produce a valid authorization for that delete; local purge/repair is acceptable. Stateful admission constraints such as `$recordLimit` are enforced when processing inbound `RecordsWrite` messages and need not be replayed during config-validity reconciliation.

##### Authorization

The author of a `ProtocolsConfigure` message ****MUST**** be the [[ref:Tenant]], a delegate of the tenant, or hold a valid [[ref:Permission Grant]] with `Protocols`/`Configure` scope.

#### Protocol Definitions

Protocol Definition objects are declarative rule sets that specify the types, hierarchical relationships, access control, size constraints, encryption requirements, and tag schemas for records within a protocol.

```json
{
  "protocol": "https://example.com/protocol/social",
  "published": true,
  "uses": {
    "identity": "https://example.com/protocol/identity"
  },
  "$keyAgreement": {
    "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<derived-protocol-public-key>" }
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
        { "who": "anyone", "can": ["create"] },
        { "who": "author", "of": "thread", "can": ["update", "delete"] },
        { "role": "thread/participant", "can": ["read"] }
      ],
      "participant": {
        "$role": true,
        "$keyAgreement": {
          "publicKeyJwk": { ... }
        },
        "$actions": [
          { "who": "author", "of": "thread", "can": ["create", "delete"] }
        ]
      },
      "reply": {
        "$size": { "max": 5000 },
        "$keyAgreement": {
          "publicKeyJwk": { ... }
        },
        "$actions": [
          { "role": "thread/participant", "can": ["create", "read"] },
          { "who": "author", "of": "reply", "can": ["update", "delete"] }
        ],
        "image": {
          "$size": { "max": 5000000 },
          "$actions": [
            { "who": "author", "of": "reply", "can": ["create"] },
            { "role": "thread/participant", "can": ["read"] }
          ]
        }
      }
    }
  }
}
```

##### Protocol Definition Properties

- `protocol` — ****MUST**** be a URI that uniquely identifies the protocol.
- `published` — ****MUST**** be a boolean. When `true`, the protocol configuration is discoverable via unauthenticated `ProtocolsQuery`.
- `uses` — ****MAY**** be present. An object mapping alias strings to protocol URIs for [cross-protocol composition](#cross-protocol-composition). If present, it ****MUST**** have at least one entry. Alias keys ****MUST**** match the pattern `^[a-zA-Z][a-zA-Z0-9_-]*$`. Values ****MUST**** be valid, normalized protocol URIs. A protocol ****MUST NOT**** reference itself via `uses`.
- `types` — ****MUST**** be an object defining the record types in the protocol. Each key is a type name, and each value is a [Protocol Type](#protocol-types) object.
- `structure` — ****MUST**** be an object defining the hierarchical structure and rules. Each key ****MUST**** match a type name from `types` (unless it has a `$ref` directive — see [Cross-Protocol Composition](#cross-protocol-composition)), and each value is a [Protocol Rule Set](#protocol-rule-sets).
- `$keyAgreement` — ****MAY**** be present, and is required when the protocol contains any type with `encryptionRequired: true`. It is the protocol-scoped key-agreement public key for the derivation path `["protocolPath", "<protocol-uri>"]`. The configuring DID derives and retains the corresponding private key locally. This declaration is not a fallback record-encryption key for encrypted application paths and does not by itself require records to be encrypted.

##### Protocol Types

Each type object ****MAY**** contain:
- `schema` — A URI identifying the JSON schema for records of this type. **Optional**.
- `dataFormats` — An array of [IANA Media Type](https://www.iana.org/assignments/media-types/media-types.xhtml) strings. **Optional**.
- `encryptionRequired` — A boolean. When `true`, all records of this type ****MUST**** include encryption, the protocol definition ****MUST**** declare top-level `$keyAgreement`, and each structure path for this type ****MUST**** declare `$keyAgreement` on the corresponding rule set. Types used at `$role: true` paths ****MUST NOT**** set `encryptionRequired: true`. **Optional**.

##### Protocol Actions

The `$actions` array defines access control rules. Each action rule takes one of two forms:

**Actor-based rules** (using `who`):
```json
{ "who": "anyone" | "author" | "recipient", "of": "<type-name>", "can": [...] }
```
- `who` — ****MUST**** be `"anyone"`, `"author"`, or `"recipient"`.
- `of` — ****MAY**** be present. When `who` is `"author"` or `"recipient"`, `of` scopes the check to the record at the referenced type path. For local references, `of` ****MUST**** reference the current type or an ancestor in the protocol hierarchy. For cross-protocol references (see [Cross-Protocol Composition](#cross-protocol-composition)), `of` uses the `alias:path` format (e.g., `"threads:thread"`) and is matched by both `protocol` URI and `protocolPath`. When `who` is `"anyone"`, `of` ****MUST**** be omitted.
- `can` — ****MUST**** be an array of action strings.

**Role-based rules** (using `role`):
```json
{ "role": "<protocol-path>", "can": [...] }
```
- `role` — ****MUST**** be the [[ref:Protocol Path]] of a type with `$role: true`. For local roles, this is a path within the same protocol (e.g., `"thread/participant"`). For cross-protocol roles, this uses the `alias:path` format (e.g., `"threads:thread/participant"`) where the alias maps to an external protocol's URI via the `uses` map and the path points to a `$role: true` node in that protocol.
- `can` — ****MUST**** be an array of action strings.

The following action values are defined:

| Action | Description |
|--------|-------------|
| `create` | Create a new record (initial write) |
| `read` | Read, query, subscribe, and count records. This single action authorizes all read-oriented operations: `RecordsRead`, `RecordsQuery`, `RecordsSubscribe`, and `RecordsCount`. |
| `update` | Update a record authored by the same DID |
| `co-update` | Update a record authored by a different DID |
| `delete` | Delete a record authored by the same DID |
| `co-delete` | Delete a record authored by a different DID |
| `prune` | Cascading delete of a record and descendants authored by the same DID |
| `co-prune` | Cascading delete of a record and descendants authored by a different DID |
| `squash` | Create a squash (snapshot) record that atomically deletes all older sibling records at the same protocol path within the same parent context. Only valid at protocol paths with `$squash: true`. If no `$actions` rule explicitly grants `squash`, authorization falls back to the `create` action — any DID with `create` permission can squash. |

::: note
There are no separate `query`, `subscribe`, or `count` action values. The `read` action serves as the unified access control for all read-oriented operations. This simplifies protocol definitions while ensuring consistent authorization semantics.
:::

##### Protocol Rule Sets

Each rule set object in the `structure` ****MAY**** contain the following directives:

- `$actions` — Access control rules (see [Protocol Actions](#protocol-actions)).
- `$role` — When `true`, records at this path serve as [[ref:Role]] assignments. The `recipient` of the role record is the DID granted the role. Role records ****MUST**** have a `recipient`, and role records ****MUST NOT**** be encrypted. A given DID ****MUST NOT**** be assigned the same role more than once within the same parent context (duplicate recipients are rejected). Roles are scoped to their context — a role record under `thread/participant` grants the recipient access only within that thread's context. Deleting a role record revokes the role (the `isLatestBaseState` filter ensures deleted records are invisible during role lookups). A role path referenced by a `read` rule on an encrypted path ****MUST**** also declare `$keyAgreement` so `audienceKey` deliveries can be encrypted to role holders' derived role-path public keys.
- `$size` — Size constraints: `{ min?: number, max?: number }` in bytes.
- `$tags` — Tag schema enforcement:
  - `$requiredTags` — Array of tag property names that ****MUST**** be present.
  - `$allowUndefinedTags` — Boolean. When `false`, only tags defined in the schema are permitted.
  - Additional properties define JSON Schema validation for individual tag values.
- `$keyAgreement` — Key-agreement public key material for the [Protocol Path derivation scheme](#protocol-path-scheme):
  - `publicKeyJwk` — The derived X25519 public key as per [[spec:RFC7517]]. ****MUST**** have `crv` set to `X25519`.
  - The configuring DID derives and retains the corresponding private key locally. Root-key identifiers and derivation bookkeeping are local key-management metadata and are not part of the public protocol definition.
  - For a rule set, the public key ****MUST**** correspond to that exact protocol path.
  - This directive publishes key-agreement material only. Records at the path are encrypted only when the corresponding type declares `encryptionRequired: true`.
- `$immutable` — When `true`, records at this protocol path cannot be updated after the [[ref:Initial Write]]. A `RecordsWrite` that is an update (Entry ID ≠ Record ID) to a record at an `$immutable` path ****MUST**** be rejected with status `400`. Deletion is still permitted (records can be tombstoned via `RecordsDelete`). This directive is useful for append-only log patterns where each record is a distinct, unmodifiable contribution.
- `$recordLimit` — Constrains the number of records that may exist at this protocol path within a given parent context. The value ****MUST**** be an object with the following properties:
  - `max` — ****MUST**** be a positive integer. The maximum number of live (non-deleted) records permitted at this path within the same parent context.
  - `strategy` — ****MUST**** be one of `"reject"` or `"purgeOldest"`:
    - `"reject"` — When the limit is reached, new `RecordsWrite` (initial write) messages at this path are rejected with status `400` until existing records are deleted or squashed.
    - `"purgeOldest"` — When the limit is reached, the DWN ****MUST**** automatically delete the record with the oldest `messageTimestamp` at this path within the same parent context to make room for the new record. The deletion is performed as an implicit operation (no `RecordsDelete` message is created).
- `$squash` — When `true`, enables squash writes at this protocol path. A squash write is a `RecordsWrite` with `squash: true` in the descriptor that atomically creates a new record (the snapshot) and deletes all sibling records at the same protocol path within the same parent context that have a `messageTimestamp` strictly older than the squash record's `messageTimestamp`. See [Squash Writes](#squash-writes) for full processing semantics.
- `$delivery` — Specifies a delivery strategy hint for records at this protocol path. See [Record Delivery](#record-delivery). The value ****MUST**** be one of:
  - `"direct"` — The DWN hosting the record ****SHOULD**** proactively deliver new records to all participants' DWN endpoints. Suitable for small participant sets (2–50).
  - `"subscribe"` — Participant DWN providers ****SHOULD**** establish `RecordsSubscribe` connections to the origin DWN for real-time event delivery. Suitable for asymmetric fan-out or unbounded audiences.
- `$ref` — A cross-protocol reference in `alias:path` format (see [Cross-Protocol Composition](#cross-protocol-composition)). The value ****MUST**** match the pattern `^[a-zA-Z][a-zA-Z0-9_-]*:.+$` where the portion before `:` is an alias from the `uses` map and the portion after `:` is a protocol path in the referenced protocol's structure.
- Nested type names — Each non-directive key ****MUST**** reference a type from `types` (unless the node has a `$ref` directive) and contains a nested Protocol Rule Set, defining the parent-child hierarchy.

##### Cross-Protocol Composition {#cross-protocol-composition}

Protocols can reference record types defined in other protocols, enabling composition of independent protocols into larger systems. This is achieved through the `uses` map and `$ref` nodes.

###### The `uses` Map

The `uses` property on a Protocol Definition maps short alias strings to the URIs of external protocols:

```json
{
  "uses": {
    "threads": "https://example.com/protocol/threads",
    "identity": "https://example.com/protocol/identity"
  }
}
```

Alias keys ****MUST**** match the pattern `^[a-zA-Z][a-zA-Z0-9_-]*$`. Values ****MUST**** be valid, normalized protocol URIs. A protocol ****MUST NOT**** reference itself via `uses`. The map ****MUST**** contain at least one entry if present.

###### The `$ref` Directive

Within `structure`, a `$ref` directive creates an **attachment point** that links to a type in an external protocol:

```json
{
  "structure": {
    "thread": {
      "$ref": "threads:thread"
    },
    "thread": {
      "comment": {
        "$actions": [
          { "who": "anyone", "can": ["create"] },
          { "role": "threads:thread/participant", "can": ["read", "co-delete"] }
        ]
      }
    }
  }
}
```

A `$ref` node is subject to the following constraints:

1. **Root level only**: `$ref` ****MUST**** only appear at the root level of the `structure` hierarchy (i.e., the protocol path of the `$ref` node ****MUST NOT**** contain a `/`). The referenced path itself may be multi-segment (e.g., `"threads:thread/participant"` is valid as long as the node is at root level).

2. **Pure attachment point**: A `$ref` node ****MUST NOT**** have any of the following directives: `$actions`, `$role`, `$size`, `$tags`, or `$keyAgreement`. Authorization for the referenced type is governed by its own protocol's rules. Children defined under the `$ref` node belong to the composing protocol and may have their own directives.

3. **Types exemption**: A structure key with a `$ref` directive is exempt from the requirement that it appear in the local `types` map. Type definitions (schema, dataFormats, encryptionRequired) for the `$ref` position are resolved from the **referenced** protocol's `types` map.

4. **Alias validity**: The alias portion of the `$ref` value ****MUST**** exist as a key in the `uses` map.

###### Encryption and `$ref`

Composition does not merge encryption key namespaces. A record at a `$ref` position uses the referenced protocol's type definition, `encryptionRequired` value, and `$keyAgreement` declarations. Children defined under the `$ref` node belong to the composing protocol and use the composing protocol's type definitions and `$keyAgreement` declarations.

When an encrypted record's read rule references a cross-protocol actor or role using `alias:path`, the selected encryption audience uses the referenced protocol URI and referenced protocol path. Local actor and role references use the composing protocol and local path.

###### Validation Pipeline

Cross-protocol composition is validated in three phases:

**Phase 1 — Parse-time validation** (when the `ProtocolsConfigure` message is parsed):
- `uses` aliases match the required pattern; values are valid, normalized URIs; no self-references.
- `$ref` values match the pattern `^[a-zA-Z][a-zA-Z0-9_-]*:.+$` and the alias portion exists in `uses`.
- `$ref` nodes appear only at the root level and have no forbidden directives.
- Cross-protocol `role` and `of` references in `$actions` have valid aliases in `uses`.

**Phase 2 — Install-time validation** (when the handler processes the message):
- All protocols referenced via `uses` ****MUST**** already be installed for the tenant. If any referenced protocol is not found, the installation ****MUST**** fail with status `400`.
- All `$ref` type paths ****MUST**** exist in the referenced protocol's structure.
- All cross-protocol `role` paths ****MUST**** point to a `$role: true` node in the referenced protocol's structure.
- All cross-protocol `of` paths ****MUST**** exist in the referenced protocol's structure.

**Phase 3 — Runtime validation** (when records are written, read, or queried):
- Type verification resolves types from the referenced protocol for records at `$ref` positions.
- Protocol path and context ID verification resolves the parent protocol URI for cross-protocol children.
- Cross-protocol parent records ****MUST**** exist (queried by `recordId` without filtering by protocol, since the parent lives in a different protocol).
- Cross-protocol roles are verified by querying for role records in the referenced protocol with matching `protocolPath`, `recipient`, and context prefix.
- Temporal governance applies: all cross-protocol lookups use the governing timestamp, so records remain governed by the protocol versions active at creation time.

###### Context ID Across Protocols

When a record in a composing protocol has a `$ref` parent, the `contextId` chain spans protocol boundaries:

```
Thread (threads protocol):     contextId = "<threadRecordId>"
Comment (comments protocol):   contextId = "<threadRecordId>/<commentRecordId>"
Reaction (comments protocol):  contextId = "<threadRecordId>/<commentRecordId>/<reactionRecordId>"
```

The `parentId` is extracted from the parent's `contextId`. When constructing the record chain for authorization, the system queries for parent records by `recordId` without filtering by protocol URI, allowing the chain to naturally span protocol boundaries.

###### Cross-Protocol Role Invocation

To invoke a cross-protocol role, a client sets `protocolRole` in the message signature payload using the `alias:path` format (e.g., `"threads:thread/participant"`). The implementation resolves the alias to a protocol URI via the composing protocol's `uses` map, then queries for a matching role record in the referenced protocol.

For nested roles (where the role path has multiple segments), the role record is further filtered by a `contextId` prefix derived from the current record's context, ensuring roles are scoped to their parent context.

###### Cross-Protocol `of` Actor Matching

When an `$actions` rule uses the `of` property with a cross-protocol reference (e.g., `"who": "author", "of": "threads:thread"`), the actor check must match on **both** the resolved protocol URI and the protocol path — not just the protocol path alone (which is sufficient for local `of` references).

###### Example: Comments Protocol Composing with Threads

```json
{
  "protocol": "https://example.com/protocol/comments",
  "published": true,
  "uses": {
    "threads": "https://example.com/protocol/threads"
  },
  "types": {
    "comment": {
      "schema": "https://example.com/schemas/comment",
      "dataFormats": ["application/json"]
    },
    "reaction": {
      "dataFormats": ["application/json"]
    }
  },
  "structure": {
    "thread": {
      "$ref": "threads:thread",
      "comment": {
        "$actions": [
          { "who": "anyone", "can": ["create"] },
          { "who": "author", "of": "comment", "can": ["update", "delete"] },
          { "role": "threads:thread/participant", "can": ["read", "co-delete"] }
        ],
        "reaction": {
          "$actions": [
            { "who": "anyone", "can": ["create"] },
            { "role": "threads:thread/participant", "can": ["read"] }
          ]
        }
      }
    }
  }
}
```

In this example:
- The `thread` key at root level has `$ref: "threads:thread"`, creating an attachment point to the threads protocol's `thread` type. Children of the `thread` node belong to the composing (comments) protocol.
- The `comment` type is a child of `thread`, so comments are nested under thread records from the external protocol.
- The `threads:thread/participant` role allows participants in the threads protocol to read and co-delete comments, and read reactions.
- The `who: "author", of: "comment"` rule allows comment authors to update/delete their own comments (local `of` reference).

###### Protocol Authorization Evaluation {#protocol-authorization-evaluation}

When evaluating whether an incoming message is authorized by protocol rules, the implementation ****MUST**** follow this algorithm:

1. **Determine the governing timestamp**: For updates to existing records, use the initial write's `messageTimestamp`. For new records, use the latest protocol definition.
2. **Fetch the protocol definition**: Look up the `ProtocolsConfigure` message with the greatest `messageTimestamp` ≤ the governing timestamp.
3. **Resolve the rule set**: Navigate the protocol's `structure` hierarchy to find the rule set at the record's protocol path.
4. **Check `$actions`**: If the rule set has no `$actions`, reject the message (no rules = no access).
5. **Map the DWN method to required actions**: `RecordsWrite` (initial) → `create`; `RecordsWrite` (initial with `squash: true`) → `squash` (with fallback to `create` if no rule grants `squash` — see [Squash Writes](#squash-writes)); `RecordsWrite` (update by same author) → `update`; `RecordsWrite` (update by different author) → `co-update`; `RecordsRead`/`RecordsQuery`/`RecordsSubscribe`/`RecordsCount` → `read`; `RecordsDelete` (by same author) → `delete`; `RecordsDelete` (by different author) → `co-delete`; `RecordsDelete` with `prune` (by same author) → `prune`; `RecordsDelete` with `prune` (by different author) → `co-prune`.
6. **Iterate action rules**: For each action rule in `$actions`:
   - If the rule's `can` array does not include the required action, skip this rule.
   - **Role-based rule**: If the message invokes a `protocolRole`, check if the rule's `role` matches. If it matches, verify that the invoker holds the role (has an active, non-deleted role record as `recipient` in the role's protocol with matching context prefix). If verified, authorize. If the role does not match this rule, skip.
   - **Actor-based rule (`who: "anyone"`)**: Authorize immediately.
   - **Actor-based rule (`who: "author"` or `"recipient"`)**: Construct the record chain by starting with the current record and walking `parentId` pointers upward. Find the current or ancestor record at the `of` path. Check whether the message author matches the `author` or `recipient` of that record. For cross-protocol `of`, match by both protocol URI and protocol path.
7. If no rule authorizes the message, reject with `401`.

#### Record Delivery {#record-delivery}

Record delivery is a mechanism by which a DWN server proactively delivers records to the DWN endpoints of participants in a multi-party protocol context. Without delivery, each participant's agent must independently poll or subscribe to the origin DWN to discover new records — a model that scales poorly as participant count grows.

Delivery is a **provider-level optimization**: it reduces latency and agent burden but is not required for correctness. Protocols function identically without delivery — participants can always fall back to agent-initiated sync or direct subscription. Implementations that do not support delivery ****MUST**** still accept and correctly process records that arrive via delivery (they are standard signed messages processed through `processMessage`).

##### The `$delivery` Directive

Protocol authors declare a delivery strategy per protocol path using the `$delivery` directive on a [Protocol Rule Set](#protocol-rule-sets). The directive is a hint to DWN server implementations about how records at this path should be delivered to participants.

Different paths in the same protocol ****MAY**** use different delivery strategies:

::: example Mixed Delivery Strategies
```json
{
  "protocol": "https://example.com/protocol/community",
  "published": true,
  "types": {
    "member": {},
    "announcement": { "dataFormats": ["application/json"] },
    "channel": {},
    "participant": {},
    "message": { "dataFormats": ["application/json"] },
    "dm": { "dataFormats": ["application/json"] }
  },
  "structure": {
    "member": { "$role": true },
    "announcement": {
      "$delivery": "subscribe",
      "$actions": [
        { "role": "member", "can": ["create"] },
        { "who": "anyone", "can": ["read"] }
      ]
    },
    "channel": {
      "participant": { "$role": true },
      "message": {
        "$delivery": "direct",
        "$actions": [
          { "role": "channel/participant", "can": ["create", "read"] }
        ]
      }
    },
    "dm": {
      "$delivery": "direct",
      "$actions": [
        { "who": "author", "of": "dm", "can": ["read"] },
        { "who": "recipient", "of": "dm", "can": ["read", "create"] }
      ]
    }
  }
}
```
:::

In this example, announcements use `subscribe` (one admin writes, many members read), channel messages use `direct` (bounded participant set), and DMs use `direct` (two participants).

##### Context Establishment

Before a participant's DWN can accept delivered records for a protocol context, it ****MUST**** have the prerequisite records that establish the participant's authorization within that context. At minimum, context establishment requires:

1. The **root record** of the protocol context (the record whose `contextId` equals its `recordId`).
2. The participant's **role record** (a record at a `$role: true` path with the participant as `recipient`).
3. Any `audienceEpoch` and delivered `audienceKey` records required for encrypted records (see [Encryption Protocol](#encryption-protocol)).

When a new role record is written (a participant is added to a context), the DWN server ****SHOULD**** deliver the context establishment records to the new participant's DWN endpoints, regardless of the `$delivery` strategy declared on other paths. This bootstraps the context so that subsequent record delivery can be authorized by the receiving DWN.

##### Determining Delivery Targets {#determining-delivery-targets}

A DWN server determines the set of DIDs that should receive a delivered record by inspecting the protocol definition's `$actions` rules at the record's `protocolPath`:

1. **Explicit recipient**: If the record has a `recipient` field, that DID is a delivery target.
2. **Role-based discovery**: For each `$actions` rule that grants `read` via a `role`, query for all active (non-deleted) role records at that role's protocol path within the record's context. Each role record's `recipient` is a delivery target.
3. **Actor-based discovery**: For each `$actions` rule with `who: "author"` or `"recipient"` and an `of` path, walk the record chain to find the ancestor at the `of` path and extract its `author` or `recipient`.
4. **`who: "anyone"` rules**: Targets cannot be enumerated. Records at paths with only `who: "anyone"` read rules are not suitable for push-based delivery. The `subscribe` strategy is recommended for such paths.

The DWN server ****SHOULD**** resolve each target DID's DWN service endpoints via DID resolution and cache the results.

##### Direct Delivery (`$delivery: "direct"`) {#direct-delivery}

When `$delivery` is set to `"direct"`, the DWN server hosting the record ****SHOULD**** deliver new records to all participants' DWN endpoints upon receipt.

Processing:

1. When a `RecordsWrite` or `RecordsDelete` is successfully processed at a protocol path with `$delivery: "direct"`, the server ****SHOULD**** [determine the delivery targets](#determining-delivery-targets).
2. The server ****SHOULD**** group targets by provider and send the original signed message to each provider endpoint.
3. The receiving server ****MUST**** process the delivered message via `processMessage` for each target tenant. Standard authorization (the [Authorization Priority Cascade](#authorization-priority-cascade)) applies — the message is authorized based on the original author's signature and the protocol's `$actions` rules, not based on the delivering server's identity.
4. A `409` response (conflict / duplicate) from a target endpoint ****SHOULD**** be treated as success.
5. The server ****SHOULD**** implement retry with exponential backoff for transient delivery failures.

::: note
Direct delivery is best suited for protocols with small, enumerable participant sets — such as direct messages, small group chats, and request/response workflows. For large participant sets or unbounded audiences, the `subscribe` strategy is more appropriate.
:::

##### Subscribe Delivery (`$delivery: "subscribe"`) {#subscribe-delivery}

When `$delivery` is set to `"subscribe"`, participant DWN providers ****SHOULD**** establish `RecordsSubscribe` connections to the origin DWN to receive records in real time. This inverts the delivery model: instead of the origin pushing to all participants, participants' providers pull from the origin.

Processing:

1. A participant's DWN provider ****SHOULD**** open a `RecordsSubscribe` connection to the origin DWN (the DWN where the protocol context's root record resides) filtered by `protocol`, `contextId`, and optionally `protocolPath`.
2. The subscription ****MUST**** be authorized using the participant's protocol role (via `protocolRole` in the subscribe message) or other applicable authorization.
3. Provider-grouped subscriptions: If a provider hosts multiple participants in the same context, it ****SHOULD**** open a **single** subscription and distribute events locally, rather than one subscription per participant.
4. The provider ****SHOULD**** use cursor-based subscriptions for gapless catch-up after disconnection — persisting the last received cursor and passing it on reconnection.
5. When the provider receives a subscription event, it ****SHOULD**** call `processMessage` for each local tenant that is a participant in the context.

::: note
Subscribe delivery is best suited for asymmetric fan-out patterns — such as social feeds, announcements, and public bulletin boards — where there are few writers and many readers, or where the reader set cannot be enumerated (e.g., `who: "anyone"` read rules).
:::

##### Interaction with Forwarding

Record delivery and [endpoint forwarding](#forwarding-to-peer-endpoints) serve complementary purposes:

- **Forwarding** replicates a record to the **same tenant's** other DWN endpoints (same DID, different providers).
- **Delivery** distributes a record to **different tenants'** DWN endpoints (different DIDs who are participants in the same protocol context).

A DWN server that supports both features ****SHOULD**** perform forwarding and delivery independently. A record delivered to a tenant ****MAY**** be forwarded to that tenant's other DWN endpoints (since it is a new record from that tenant's perspective). To avoid redundant delivery fan-out, implementations ****SHOULD**** only trigger outbound delivery for records where the `$delivery`-relevant context (the root record and role records) is hosted locally — i.e., the server is the **origin** for that protocol context. A server that merely hosts a participant's replica of the context ****SHOULD NOT**** independently initiate delivery, as the origin server is responsible for that. As with forwarding, `processMessage` idempotency (`409` responses) ensures that duplicate delivery attempts are harmless.

##### Durable Feed Sync as Consistency Backstop

Regardless of the `$delivery` strategy, durable feed sync remains the authoritative mechanism for convergence between any two DWN instances. Delivery is an optimization for latency — it reduces the time between a record being written and other participants having access to it. The replication feed, `MessagesQuery`, `MessagesRead`, `MessagesSubscribe`, and replicated message application provide the eventual-consistency path when delivery fails, is delayed, or is not supported by a provider.

Implementations ****SHOULD**** continue to perform periodic durable feed reconciliation between DWN instances that participate in shared protocol contexts, independent of whether delivery is active.

##### Future Work

Additional delivery strategies are under consideration for a future revision of this specification:

- **`"relay"`** — A distributed fan-out strategy where delivery responsibility is shared across participating providers using deterministic assignment (e.g., rendezvous hashing). This reduces the origin provider's fan-out burden from O(P) to O(k) where k << P, making it suitable for very large participant sets (thousands of participants across hundreds of providers). Each assigned relay provider forwards to a deterministic subset of peer providers.

#### `ProtocolsQuery`

`ProtocolsQuery` messages query for installed protocol configurations.

##### Descriptor

- The message object ****MUST**** contain a `descriptor` property composed as follows:
  - `interface` — ****MUST**** be `"Protocols"`.
  - `method` — ****MUST**** be `"Query"`.
  - `messageTimestamp` — ****MUST**** be an [[spec:rfc3339]] timestamp.
  - `filter` — ****MAY**** be present. If present, its value ****MUST**** be an object with a `protocol` property (string URI) to filter by a specific protocol.
  - `permissionGrantId` — ****MAY**** be present.
- The message ****MAY**** contain an `authorization` property.

##### Response

```json
{
  "status": { "code": 200, "detail": "OK" },
  "entries": [ ... ]
}
```

- `entries` contains an array of `ProtocolsConfigure` messages matching the filter.

##### Authorization

- **Unauthenticated queries** (no `authorization`): only protocols with `published: true` are returned.
- **Authenticated queries**: the authorization cascade is: [[ref:Tenant]] → [[ref:Permission Grant]] → fall back to published-only.

::: example ProtocolsQuery
```json
{
  "descriptor": {
    "interface": "Protocols",
    "method": "Query",
    "messageTimestamp": "2024-01-15T10:30:00.000000Z",
    "filter": {
      "protocol": "https://example.com/protocol/social"
    }
  }
}
```
:::

#### DWN Protocol Language

The following JSON Schemas define the DWN Protocol Language. These schemas are the source of truth for protocol definition validation.

Schema documents are validated according to the `$schema` URI declared by each document. This specification includes both draft-07 schemas and draft 2020-12 schemas; implementations ****MUST**** select the JSON Schema validator mode per schema document rather than assuming one draft version for the entire schema set.

<tab-panels selected-index="0">
<nav>
  <button type="button">Protocol Definition</button>
  <button type="button">Protocol Rule Set</button>
</nav>

<section>

::: Protocol Definition -- JSON Schema

```json
{
  "$id": "https://identity.foundation/dwn/json-schemas/protocol-definition.json",
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "additionalProperties": false,
  "required": ["protocol", "published", "types", "structure"],
  "properties": {
    "protocol": {
      "type": "string"
    },
    "published": {
      "type": "boolean"
    },
    "uses": {
      "type": "object",
      "minProperties": 1,
      "patternProperties": {
        "^[a-zA-Z][a-zA-Z0-9_-]*$": { "type": "string" }
      },
      "additionalProperties": false
    },
    "$keyAgreement": {
      "type": "object",
      "additionalProperties": false,
      "required": ["publicKeyJwk"],
      "properties": {
        "publicKeyJwk": {
          "allOf": [
            { "$ref": "https://identity.foundation/dwn/json-schemas/public-jwk.json" }
          ],
          "type": "object",
          "required": ["kty", "crv", "x"],
          "properties": {
            "kty": { "const": "OKP" },
            "crv": { "const": "X25519" },
            "x": { "$ref": "https://identity.foundation/dwn/json-schemas/defs.json#/definitions/base64url" }
          }
        }
      }
    },
    "types": {
      "type": "object",
      "patternProperties": {
        ".*": {
          "type": "object",
          "additionalProperties": false,
          "properties": {
            "schema": { "type": "string" },
            "dataFormats": {
              "type": "array",
              "minItems": 1,
              "items": { "type": "string" }
            },
            "encryptionRequired": { "type": "boolean" }
          }
        }
      }
    },
    "structure": {
      "type": "object",
      "patternProperties": {
        ".*": {
          "$ref": "https://identity.foundation/dwn/json-schemas/protocol-rule-set.json"
        }
      }
    }
  }
}
```
</section>

<section>

::: Protocol Rule Set -- JSON Schema

```json
{
  "$id": "https://identity.foundation/dwn/json-schemas/protocol-rule-set.json",
  "$schema": "http://json-schema.org/draft-07/schema#",
  "type": "object",
  "properties": {
    "$keyAgreement": {
      "type": "object",
      "additionalProperties": false,
      "required": ["publicKeyJwk"],
      "properties": {
        "publicKeyJwk": {
          "allOf": [
            { "$ref": "https://identity.foundation/dwn/json-schemas/public-jwk.json" }
          ],
          "type": "object",
          "required": ["kty", "crv", "x"],
          "properties": {
            "kty": { "const": "OKP" },
            "crv": { "const": "X25519" },
            "x": { "$ref": "https://identity.foundation/dwn/json-schemas/defs.json#/definitions/base64url" }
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
            "required": ["who", "can"],
            "additionalProperties": false,
            "properties": {
              "who": {
                "type": "string",
                "enum": ["anyone", "author", "recipient"]
              },
              "of": { "type": "string" },
              "can": {
                "type": "array",
                "minItems": 1,
                "items": {
                  "type": "string",
                  "enum": [
                    "co-delete", "co-prune", "co-update",
                    "create", "delete", "prune", "read", "squash", "update"
                  ]
                }
              }
            }
          },
          {
            "required": ["role", "can"],
            "properties": {
              "role": { "type": "string" },
              "can": {
                "type": "array",
                "minItems": 1,
                "items": {
                  "type": "string",
                  "enum": [
                    "co-delete", "co-prune", "co-update",
                    "create", "delete", "prune", "read", "squash", "update"
                  ]
                }
              }
            }
          }
        ]
      }
    },
    "$role": {
      "type": "boolean"
    },
    "$ref": {
      "type": "string",
      "pattern": "^[a-zA-Z][a-zA-Z0-9_-]*:.+$"
    },
    "$size": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "min": { "type": "number", "minimum": 0 },
        "max": { "type": "number", "minimum": 0 }
      }
    },
    "$immutable": {
      "type": "boolean"
    },
    "$recordLimit": {
      "type": "object",
      "additionalProperties": false,
      "required": ["max", "strategy"],
      "properties": {
        "max": { "type": "integer", "minimum": 1 },
        "strategy": {
          "type": "string",
          "enum": ["reject", "purgeOldest"]
        }
      }
    },
    "$squash": {
      "type": "boolean",
      "enum": [true]
    },
    "$delivery": {
      "type": "string",
      "enum": ["direct", "subscribe"]
    },
    "$tags": {
      "type": "object",
      "properties": {
        "$requiredTags": {
          "type": "array",
          "items": { "type": "string" }
        },
        "$allowUndefinedTags": {
          "type": "boolean"
        }
      },
      "additionalProperties": true
    }
  },
  "patternProperties": {
    "^[^$].*": {
      "$ref": "https://identity.foundation/dwn/json-schemas/protocol-rule-set.json"
    }
  }
}
```
</section>
</tab-panels>

### Messages

The Messages interface provides operations that work across all message types (not just Records). These are used for durable feed sync, cross-interface reads, and broad event subscriptions.

#### Messages Permission Grants

`MessagesRead`, `MessagesQuery`, and `MessagesSubscribe` use `permissionGrantIds` to invoke permission grants. The field is a non-empty array. A request that uses one grant still uses an array with one item.

The same `permissionGrantIds` array ****MUST**** appear in the descriptor and in the signature payload. The array ****MUST**** be sorted in ascending lexicographic order and ****MUST NOT**** contain duplicates.

Grant IDs authorize a request; they do not define what data is requested. The requested data still comes from the `messageCid` or message-feed `filters` in the descriptor.

When a Messages request invokes `permissionGrantIds`, every referenced grant ****MUST**** be valid for the request author and tenant. If any grant is missing, expired, revoked, addressed to a different grantee, issued by a different grantor, or scoped to a different interface or method, the request ****MUST**** be rejected. After those checks pass, the request is authorized only if the union of the invoked grant scopes covers the requested operation according to that operation's authorization rules.

#### `MessagesRead`

`MessagesRead` reads any message by its `messageCid`, regardless of interface. It is used by sync agents to fetch a message and, when applicable, its record data after a durable feed comparison identifies a missing CID.

##### Descriptor

- `interface` — ****MUST**** be `"Messages"`.
- `method` — ****MUST**** be `"Read"`.
- `messageTimestamp` — ****MUST**** be an [[spec:rfc3339]] timestamp.
- `messageCid` — ****MUST**** be the CID of the message to read.
- `permissionGrantIds` — ****MAY**** be present. Required when permission-grant authorization is used.

The message ****MUST**** contain an `authorization` property.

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

- `messageCid` — the CID of the message.
- `message` — the full message object.
- `data` — only present if the message is a `RecordsWrite` that has associated data.

If the message is not found, the response ****MUST**** have status `404`.

##### Authorization

A non-tenant author using permission-grant authorization ****MUST**** include `permissionGrantIds`. The read is authorized when at least one invoked grant covers the requested message.

An unscoped `Messages`/`Read` grant covers any requested message.

A protocol-scoped `Messages`/`Read` grant covers:

- Records messages whose associated immutable Records metadata matches the grant protocol. `RecordsDelete` messages are classified by the deleted record's associated `RecordsWrite` metadata.
- The `ProtocolsConfigure` message for the grant protocol.
- Permission protocol records whose embedded permission scope is for the grant protocol.

A `Messages`/`Read` grant with `protocolPath` covers Records messages whose associated Records metadata matches the grant protocol and whose `protocolPath` is in the grant path subtree. A candidate protocol path is in scope when it equals the grant `protocolPath` or starts with the grant `protocolPath` followed by `/`.

Protocol-path Messages grants also cover the `ProtocolsConfigure` message for the same `protocol`, because protocol configuration metadata is required to interpret and validate authorized records. They do not cover `ProtocolsConfigure` messages for other protocols, including protocols referenced through a composed protocol's `uses` map unless those protocols are independently authorized by another grant or operation-specific dependency rule.

A `Messages`/`Read` grant scoped directly to the Permissions protocol does not grant blanket access to permission protocol records by their outer record protocol; permission protocol records are authorized through their embedded permission scope. Permission records, encryption protocol records, and other dependency messages require explicit dependency authorization rules when they are not independently covered as primary messages.

For encryption dependency repair, authorization is record-specific: a requester authorized to read an encrypted application record is authorized to fetch the `audienceEpoch` named by a required `roleAudience` entry, any `audienceKey` for that tuple whose `recipient` is the requester, and any `grantKey` whose `recipient` is the requester and whose referenced grant covers the application record. This does not authorize the Encryption Protocol feed as a primary sync root.

#### `MessagesQuery`

`MessagesQuery` pages through the DWN's durable message feed. Sync agents use it to enumerate messages in commit order, resume from source-local progress tokens, request CID-only inventory pages, and compare replication fingerprints for full-tenant or protocol-root scopes.

##### Descriptor

- `interface` — ****MUST**** be `"Messages"`.
- `method` — ****MUST**** be `"Query"`.
- `messageTimestamp` — ****MUST**** be an [[spec:rfc3339]] timestamp.
- `filters` — ****MUST**** be an array of `MessagesFilter` objects. An empty array requests the full tenant feed.
- `cursor` — ****MAY**** be present. A [[ref:Progress Token]] obtained from a prior `MessagesQuery` response, `MessagesSubscribe` event, or EventLog interaction for the same source stream. When present, the query returns feed entries after the cursor position.
- `limit` — ****MAY**** be present. When present, it ****MUST**** be an integer greater than or equal to `0`.
- `cidsOnly` — ****MAY**** be present. When `true`, entries omit full messages and inline data.
- `permissionGrantIds` — ****MAY**** be present. Required when permission-grant authorization is used.

The message ****MUST**** contain an `authorization` property.

##### MessagesFilter

`MessagesQuery` uses the same `MessagesFilter` shape as `MessagesSubscribe`:

| Property | Type | Description |
|----------|------|-------------|
| `interface` | `string` | Filter by interface name. Valid values: `Records`, `Protocols`, `Messages`. |
| `method` | `string` | Filter by method name. Valid values: `Configure`, `Delete`, `Write`. Only state-mutating methods produce feed entries. |
| `protocol` | `string` | Filter by protocol URI. |
| `protocolPathPrefix` | `string` | Boundary-aware protocol path prefix. Matches records whose protocol path equals this value or starts with this value followed by `/`. |
| `contextIdPrefix` | `string` | Boundary-aware context ID prefix. Matches records whose context ID equals this value or starts with this value followed by `/`. |
| `messageTimestamp` | `RangeFilter` | Filter by message timestamp range. |

Multiple filters use OR semantics. A feed entry is returned when it matches at least one filter.

##### Response

```json
{
  "status": { "code": 200, "detail": "OK" },
  "entries": [{
    "seq": "42",
    "messageCid": "bafy...",
    "isLatestBaseState": true,
    "protocol": "https://example.com/protocol",
    "message": { ... },
    "encodedData": "<base64url>"
  }],
  "cursor": {
    "streamId": "<stream-id>",
    "epoch": "<stream-epoch>",
    "position": "42",
    "messageCid": "bafy..."
  },
  "drained": true,
  "fingerprint": "<64-char hex>"
}
```

- `entries` — feed entries in ascending source position order.
- `seq` — the source feed row sequence as a decimal string.
- `messageCid` — the CID of the stored message.
- `isLatestBaseState` — whether the source row was indexed as latest base state when read.
- `protocol` — present when the stored message indexes include a protocol URI.
- `message` — the full message object, omitted when `cidsOnly` is `true`.
- `encodedData` — base64url-encoded inline record data when present in the stored message, omitted when `cidsOnly` is `true`.
- `cursor` — the high-water progress token for a subsequent query. The cursor can identify a scanned position that did not produce an in-scope entry; in that case `messageCid` is omitted.
- `drained` — `true` when the query reached the captured feed head for the tenant.
- `fingerprint` — a 64-character lowercase hexadecimal replication fingerprint, present only for canonical sync scopes as defined in [Replication Fingerprints](#replication-fingerprints).

If the provided cursor token is no longer replayable, the DWN ****MUST**** return status `410` with error code `ProgressGap` and include `requested`, `oldestAvailable`, `latestAvailable`, and `reason`.

If the DWN's message store does not provide the durable replication feed reader required by `MessagesQuery`, the DWN ****MUST**** return status `501`.

##### Authorization

A non-tenant author using permission-grant authorization ****MUST**** include `permissionGrantIds`. `Messages`/`Read` is the unified permission scope for `MessagesRead`, `MessagesQuery`, and `MessagesSubscribe`.

Every query filter ****MUST**** be covered by at least one invoked grant. An empty `filters` array requests the full tenant feed and is only authorized for the [[ref:Tenant]] or at least one unscoped `Messages`/`Read` grant.

The `MessagesQuery` descriptor defined here is authorized at unscoped or protocol granularity. A protocol-scoped `Messages`/`Read` grant can authorize filters for that protocol, including filters that further narrow by `protocolPathPrefix` or `contextIdPrefix`. A `protocolPath`-scoped `Messages`/`Read` grant does not authorize `MessagesQuery` feed filters in this implementation.

#### `MessagesSubscribe`

`MessagesSubscribe` creates a real-time subscription to message-feed events matching specified filters. Unlike `RecordsSubscribe`, which only covers Records events, `MessagesSubscribe` is backed by the same cross-interface feed used for durable sync. The current feed emits `RecordsWrite`, `RecordsDelete`, and `ProtocolsConfigure` events; no `Messages` interface method currently creates a feed event. When a `cursor` token is provided, the [[ref:EventLog]] replays missed events before transitioning to live delivery (see [RecordsSubscribe](#recordssubscribe) for the full cursor/EOSE semantics).

##### Descriptor

- `interface` — ****MUST**** be `"Messages"`.
- `method` — ****MUST**** be `"Subscribe"`.
- `messageTimestamp` — ****MUST**** be an [[spec:rfc3339]] timestamp.
- `filters` — ****MUST**** be an array of `MessagesFilter` objects. An empty array requests all message events and is only authorized for the [[ref:Tenant]] or an unscoped `Messages`/`Read` grant.
- `cursor` — ****MAY**** be present. A [[ref:Progress Token]] obtained from a prior subscription event or EventLog interaction. When present, stored events after the cursor are replayed through the subscription, followed by an EOSE marker, then live events. When absent, only live events are delivered.
- `permissionGrantIds` — ****MAY**** be present. Required when permission-grant authorization is used.

The message ****MUST**** contain an `authorization` property.

##### MessagesFilter

Each filter object ****MAY**** contain:

| Property | Type | Description |
|----------|------|-------------|
| `interface` | `string` | Filter by interface name. Valid values: `Records`, `Protocols`, `Messages`. |
| `method` | `string` | Filter by method name. Valid values: `Configure`, `Delete`, `Write`. Only state-mutating methods produce events. |
| `protocol` | `string` | Filter by protocol URI |
| `protocolPathPrefix` | `string` | Boundary-aware protocol path prefix. Matches records whose protocol path equals this value or starts with this value followed by `/`. |
| `contextIdPrefix` | `string` | Boundary-aware context ID prefix. Matches records whose context ID equals this value or starts with this value followed by `/`. |
| `messageTimestamp` | `RangeFilter` | Filter by message timestamp range |

::: note
Only state-mutating operations emit events to the [[ref:EventLog]]: `RecordsWrite`, `RecordsDelete`, and `ProtocolsConfigure`. Read, query, subscribe, and count operations do not produce events.
:::

##### Response

```json
{
  "status": { "code": 200, "detail": "OK" },
  "subscription": {
    "id": "<subscription-id>",
    "close": "<function>"
  }
}
```

The subscription delivers messages as a discriminated union with the same structure as [RecordsSubscribe Subscription Events](#subscription-events):

**Event** (`type: "event"`): Carries the event payload and a progress token.

```json
{
  "type": "event",
  "cursor": {
    "streamId": "<stream-id>",
    "epoch": "<stream-epoch>",
    "position": "<monotonic-position>",
    "messageCid": "<message-cid>"
  },
  "event": {
    "message": { ... },
    "initialWrite": { ... }
  }
}
```

- `cursor` — a [[ref:Progress Token]]. Clients ****SHOULD**** persist this value to resume from this point on reconnection.
- `event.message` — the message that triggered the event (any state-mutating message type).
- `event.initialWrite` — the [[ref:Initial Write]], present when the event is a `RecordsWrite` update or `RecordsDelete`.

**EOSE** (`type: "eose"`): End-of-Stored-Events marker. Only delivered when `cursor` was provided in the descriptor. Signals that catch-up replay is complete; all subsequent messages are live.

```json
{
  "type": "eose",
  "cursor": {
    "streamId": "<stream-id>",
    "epoch": "<stream-epoch>",
    "position": "<monotonic-position>",
    "messageCid": "<message-cid>"
  }
}
```

**Error** (`type: "error"`): Terminal subscription error. The `cursor` identifies the event that caused delivery to stop, but clients ****MUST NOT**** treat that cursor as an applied-event checkpoint.

```json
{
  "type": "error",
  "cursor": {
    "streamId": "<stream-id>",
    "epoch": "<stream-epoch>",
    "position": "<monotonic-position>",
    "messageCid": "<message-cid>"
  },
  "error": {
    "code": "MessagesSubscribeDeliveryAuthorizationFailed",
    "detail": "subscription authorization failed during delivery"
  }
}
```

If the provided cursor token is no longer replayable (for example, retention truncation or stream epoch mismatch), the DWN MUST return status `410` with error code `ProgressGap` and include `requested`, `oldestAvailable`, and `latestAvailable` progress tokens.

If the DWN does not have an [[ref:EventLog]] configured, it ****MUST**** return status `501`.

##### Authorization

A non-tenant author using permission-grant authorization ****MUST**** include `permissionGrantIds`. `Messages`/`Read` is the unified permission scope for `MessagesRead`, `MessagesQuery`, and `MessagesSubscribe`.

Every subscription filter ****MUST**** be covered by at least one invoked grant. An empty `filters` array requests all message events and is only authorized for the [[ref:Tenant]] or at least one unscoped `Messages`/`Read` grant.

The `MessagesSubscribe` descriptor defined here is authorized at unscoped or protocol granularity. A protocol-scoped `Messages`/`Read` grant can authorize filters for that protocol, including filters that further narrow by `protocolPathPrefix` or `contextIdPrefix`. A `protocolPath`-scoped `Messages`/`Read` grant does not authorize `MessagesSubscribe` feed filters in this implementation.

For delegated subscriptions, the DWN ****MUST**** validate every invoked grant when the subscription is opened. Before delivering each event, the DWN ****MUST**** revalidate the invoked grant set against the delivery time. If any invoked grant is expired, revoked, unresolved, or otherwise invalid at delivery time, the DWN ****MUST NOT**** deliver the event. Instead, it ****MUST**** send a terminal subscription error and close the subscription.

### Sync

Sync between DWN instances is implemented as durable message-feed replication. A node exposes its retained message set through `MessagesQuery`, supports real-time catch-up through `MessagesSubscribe`, allows individual message and record-data fetches through `MessagesRead`, and admits inbound replicated messages through a structured replicated-apply path.

This version of the implementation does not expose a `MessagesSync` interface and does not maintain a State Index or Sparse Merkle Tree for synchronization. Convergence is established by replaying feed entries, applying missing messages idempotently, and comparing replication fingerprints for the active sync scope.

#### Replication Feed

The replication feed is part of the `MessageStore`. For each tenant, a newly stored, unique message CID is assigned a monotonic decimal sequence number and becomes a feed entry. Duplicate writes of an already-stored message CID do not create a new feed entry. Same-CID index or payload replacement operations keep the same feed position. When a retained message row is removed, its feed row and fingerprint contribution are removed; therefore, positions can become sparse and consumers ****MUST**** treat progress tokens as high-water cursors, not as contiguous event counts.

Only state-mutating messages enter the feed: `RecordsWrite`, `RecordsDelete`, and `ProtocolsConfigure`. Read, query, subscribe, count, and sync-agent operations do not create feed entries.

Each feed reader ****MUST**** support:

- `logRead(tenant, { cursor, filters, limit })` — returns matching feed entries after `cursor`;
- `logBounds(tenant)` — returns oldest and latest available progress tokens, or `undefined` when the tenant has no feed entries;
- `fingerprint(tenant, scopes)` — returns a replication fingerprint for one or more fingerprint domains;
- `epoch()` — returns the store's current stream epoch.

For this implementation, the `streamId` in a [[ref:Progress Token]] is the first eight bytes of `SHA-256(UTF-8(tenant DID))`, encoded as lowercase hexadecimal. The `epoch` is a persisted UUID-like generation value and changes after destructive reset. The `position` is a monotonic decimal string compared numerically. `messageCid` is included when the cursor points at a delivered feed row and omitted for high-water positions that did not produce an in-scope entry.

A feed reader ****MUST**** reject a cursor with status `410` / `ProgressGap` when:

- `streamId` does not match the tenant feed (`stream_mismatch`);
- `epoch` does not match the current store epoch (`epoch_mismatch`);
- `position` is greater than the current head (`token_too_new`);
- `messageCid` is present and no longer matches the message at that position (`message_mismatch`);
- a retention policy makes the requested position older than the oldest replayable position (`token_too_old`).

#### Replication Fingerprints

A replication fingerprint is a 32-byte XOR fold over `SHA-256(UTF-8(messageCid))` contributions, encoded as a 64-character lowercase hexadecimal string. XOR is order-independent and self-inverse, so the same fold operation adds a message contribution on insert and removes it on deletion.

The implementation maintains these fingerprint domains:

- global domain `""` — every retained feed message for the tenant;
- protocol domain `"protocol:<protocolUri>"` — messages indexed with that protocol URI;
- permission domain `"perm:<protocolUri>"` — permission protocol grant records tagged for that protocol URI.

`MessagesQuery` includes a `fingerprint` only for canonical sync scopes:

- an empty `filters` array returns the global-domain fingerprint;
- a filters array where every filter is exactly `{ "protocol": "<uri>" }` returns the XOR of the requested protocol domains plus their permission domains, unless the requested protocol set includes the permissions protocol itself.

No fingerprint is returned for narrower filters such as `method`, `protocolPathPrefix`, `contextIdPrefix`, or `messageTimestamp`. Agents that need those narrower views use event filtering for delivery, but the implemented durable convergence scopes are full tenant and protocol roots.

#### Sync Scopes

The agent sync engine supports two feed scopes:

- **Full tenant** — all retained feed messages for a tenant. This is used for owner full-replica sync or delegated sync with an unscoped `Messages`/`Read` grant.
- **Protocol set** — one or more protocol-root feeds. Protocol URIs are sorted and deduplicated to form a canonical scope union.

The projection ID for a link is a stable hash of `{ tenantDid, normalized scope, version: "replication-log-feed-v1" }`. It intentionally excludes endpoint URL and grant IDs. The authorization epoch is a separate stable hash: owner links use `{ kind: "owner", version: "messages-read-grants-v1" }`; delegate links hash the delegate DID plus active grant IDs and grant timing metadata. Grant churn therefore creates a new link epoch without changing the primary CID set being compared.

Narrow `protocolPath` roots are not durable sync scopes in this implementation. A delegate with only a protocol-path Messages grant can use `MessagesRead` for authorized direct reads, but cannot run durable feed sync for that narrow scope.

#### Authorization

A tenant author can query, subscribe to, read from, and replicate its own feed. A non-tenant author ****MUST**** invoke `permissionGrantIds`; `Messages`/`Read` is the unified permission scope for `MessagesRead`, `MessagesQuery`, and `MessagesSubscribe`.

For `MessagesQuery` and `MessagesSubscribe`, every filter ****MUST**** be covered by at least one invoked grant. An empty `filters` array requires an unscoped `Messages`/`Read` grant. A protocol filter is authorized by an unscoped grant or by a protocol-root grant for the same protocol. Protocol-scoped grants can authorize filters that further narrow by `protocolPathPrefix` or `contextIdPrefix`, but grants scoped directly to `protocolPath` do not authorize message-feed query or subscription filters.

For delegated protocol-set sync, the agent resolves active `Messages`/`Read` grants and requires every requested protocol root to be covered. The agent invokes the active grants that participate in the requested root set, sorted by grant ID. Invalid, expired, revoked, unresolved, wrong-grantor, wrong-grantee, or wrong-interface grants fail the whole Messages request.

Before registering a protocol-set sync scope, the agent validates local protocol closure. If retained protocol definitions use other protocols or contain cross-protocol role/reference dependencies, the closure protocols must be included in the sync scope or independently covered by active delegate grants. A scope that splits required cross-protocol dependencies is rejected rather than widened implicitly.

#### Reconciliation Flow

Sync is bidirectional. A full sync run performs pull (remote to local), push (local to remote), or both:

1. Resolve the tenant's DWN service endpoints and create one replication link per `(tenant DID, remote endpoint, projection ID, authorization epoch)`.
2. Query the source feed with `MessagesQuery`, using the link's durable checkpoint cursor when available.
3. If no checkpoint exists, collect the peer's CID inventory with `cidsOnly: true` and transfer only CIDs missing from the destination.
4. Fetch or use full feed entries for missing CIDs. `MessagesQuery` can carry inline `encodedData`; otherwise a sync agent uses `MessagesRead` to fetch the full message and, for `RecordsWrite`, its data stream when available.
5. Apply messages through replicated apply on the destination DWN.
6. Advance the directional checkpoint only after all delivered entries up to that cursor have been durably applied or classified as idempotent success.
7. When requested, query both sides' canonical-scope fingerprints. Equal fingerprints plus no active terminal failures means the link is converged for that scope.

Encrypted `RecordsWrite` entries use the decryption-closure rules defined in [Grant Decryption Keys](#grant-decryption-keys) and [Encryption Protocol](#encryption-protocol). Required `audienceEpoch`, `audienceKey`, and `grantKey` records are ordinary Records messages in the Encryption Protocol; sync agents obtain them through normal feed delivery, independently authorized Encryption Protocol sync scopes, or record-specific dependency-closure repair.

Pull and push maintain independent checkpoints. A progress-token gap resets or repairs only the affected direction and link. Checkpoints are source-local; a token from one provider or logical stream ****MUST NOT**** be reused against another provider or stream.

#### Replicated Apply

Replicated apply is the DWN admission surface used by sync. It runs normal message integrity validation and normal handler processing, then maps the result to a structured outcome:

| Result | Meaning |
|---|---|
| `Applied` | The message was accepted. When the destination store has a durable feed, the result can include the local admission `position`. |
| `Duplicate` | The exact message CID is already stored; this is an idempotent success. |
| `Superseded` | The message is valid but no longer changes latest visible state, such as an older write beaten by a delete; this is an idempotent success for sync. |
| `Incomplete` | The destination lacks dependencies required to validate or apply the message. |
| `Invalid` | The message is terminally invalid for the destination. |
| `Deferred` | The destination could not make a final decision because the tenant is inactive, DID resolution is unavailable, or storage failed. |

`Incomplete` results carry structured dependency references. The implemented dependency types are:

- `Protocol` — missing governing or composed protocol configuration;
- `InitialWrite` — missing initial write for an update or delete;
- `Parent` / `Ancestor` — missing parent-chain records;
- `Role` — missing protocol role record;
- `Grant` — missing invoked permission grant;
- `EncryptionProtocol` — missing `audienceEpoch`, `audienceKey`, or `grantKey` record;
- `CrossProtocolRef` — missing record referenced through protocol composition;
- `RecordData` — missing prior record data required for update validation.

The receiver remains the dependency authority. A sync agent fetches the referenced dependencies, orders them for admission, and retries the root. `Applied`, `Duplicate`, and `Superseded` are successful outcomes. `Deferred` is retryable. `Invalid` and terminal dependencies are recorded as terminal failures and ****MUST NOT**** cause the agent to widen the active sync scope.

Records with payload data require the data stream before apply when the feed entry represents latest base state and the descriptor requires data. Data bytes are not part of replication fingerprints; fingerprints compare message CIDs only. Record data correctness is verified by normal DWN data CID validation during apply.

Normal DWN semantics remain in force during sync. Protocol configs must be available before records that use them, initial writes before updates and deletes, parent/ancestor records before children, and grants/roles before messages that invoke them. Squash writes, prune deletes, record-limit occupancy, and protocol-config validity are re-executed by the receiver using the same processing rules as local writes.

#### Live Sync

The agent supports two sync modes:

- **Poll** — periodically runs durable feed reconciliation.
- **Live** — opens `MessagesSubscribe` subscriptions for real-time pull from each remote endpoint and a local `MessagesSubscribe` subscription for push-on-write, while still running periodic durable feed settle checks.

Live pull subscriptions resume from the link's pull `contiguousAppliedToken` when one exists. On reconnect with a cursor, the EventLog replays stored events, emits EOSE, then continues live. Subscription events are applied asynchronously, but the agent tracks delivery ordinals and advances the durable checkpoint only when all earlier delivered events for that link have committed. On process restart, replay begins from the last durable contiguous token; duplicate apply makes redelivery safe.

Local live push subscriptions are opportunistic. They subscribe from "now" and enqueue local CIDs for debounced push to each remote endpoint. A CID recently pulled from a given remote is temporarily suppressed only for push back to that same remote, preventing echo loops while still allowing fan-out to other endpoints.

Live mode falls back to durable feed reconciliation after cold start, reconnect, progress gap, suspected out-of-scope classification, push retry exhaustion, or periodic settle checks. A link that cannot open live subscriptions can remain in polling mode for its durable scope.

#### Health and Repair

A sync link is healthy when:

- the active feed scope's fingerprints converge;
- there are no retryable push failures pending for that link;
- all accepted roots are closure-complete for the active scope;
- no current terminal admission failures are recorded for that tenant/scope;
- the link is not paused or repairing.

The agent records terminal admission failures as dead letters keyed by tenant, message CID, and optionally remote endpoint. Dead letters are current health state, not permanent history: they are cleared automatically when the same CID later succeeds. Repeated deferred pull entries can be dead-lettered after the implementation's retry window so one permanently unavailable root does not block checkpoint progress forever.

Repair resets affected checkpoints to a valid boundary, re-runs durable feed reconciliation, and reopens live subscriptions when possible. Repeated repair failures or repeated verified fingerprint mismatches pause the link, making degraded state visible through sync health instead of silently reporting success.

## Permissions

Permissions are managed via a first-class DWN protocol at `https://tbd.website/dwn/permissions`. This protocol defines three record types — `request`, `grant`, and `grant/revocation` (nested) — that together form a complete authorization delegation system.

### Permissions Protocol Definition

```json
{
  "published": true,
  "protocol": "https://tbd.website/dwn/permissions",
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
      "$size": { "max": 10000 },
      "$actions": [
        { "who": "anyone", "can": ["create"] }
      ]
    },
    "grant": {
      "$size": { "max": 10000 },
      "$actions": [
        { "who": "recipient", "of": "grant", "can": ["read"] }
      ],
      "revocation": {
        "$size": { "max": 10000 },
        "$actions": [
          { "who": "anyone", "can": ["read"] }
        ]
      }
    }
  }
}
```

### PermissionRequest

A `PermissionRequest` is a `RecordsWrite` to the permissions protocol at the `request` path. Any DID can create a permission request to another DID's DWN.

The data payload of a permission request ****MUST**** be a JSON object (`PermissionRequestData`) with the following properties:

- `delegated` — ****MUST**** be a boolean. When `true`, the request is for a [[ref:Delegated Grant]] that allows acting on behalf of the grantor.
- `description` — ****MAY**** be present. A human-readable description of the requested permission.
- `scope` — ****MUST**** be a [Permission Scope](#permission-scopes) object defining the interface, method, and optional protocol bounds.
- `conditions` — ****MAY**** be present. A [Permission Conditions](#permission-conditions) object.

### PermissionGrant

A `PermissionGrant` is a `RecordsWrite` to the permissions protocol at the `grant` path. Only the [[ref:Tenant]] (or a delegate) can create grants.

The data payload of a permission grant ****MUST**** be a JSON object (`PermissionGrantData`) with the following properties:

- `description` — ****MAY**** be present. A human-readable description.
- `requestId` — ****MAY**** be present. The `recordId` of the `PermissionRequest` this grant is responding to.
- `dateExpires` — ****MUST**** be an [[spec:rfc3339]] timestamp. The grant is invalid after this time.
- `delegated` — ****MAY**** be present. When `true`, the grantee can act on behalf of the grantor via `authorDelegatedGrant`.
- `scope` — ****MUST**** be a [Permission Scope](#permission-scopes) object.
- `conditions` — ****MAY**** be present. A [Permission Conditions](#permission-conditions) object.

The `recipient` field of the grant record is the grantee DID.

Permission grants authorize operations only. A permission grant record ****MUST NOT**** contain delivered private key material for encrypted records. For encrypted read access, decryption material is delivered separately through an encrypted connection response or a `grantKey` record in the [Encryption Protocol](#encryption-protocol).

#### Grant Authorization Flow

When a message invokes one or more permission grants, the implementation ****MUST**** validate each invoked grant:

1. **Grantor/grantee match**: The grantor of the grant ****MUST**** be the [[ref:Tenant]] (or the tenant must be acting through delegation). The grantee ****MUST**** match the message author.
2. **Active period**: The current time ****MUST**** be between the grant's `dateCreated` (from the `RecordsWrite` message) and `dateExpires`.
3. **Revocation check**: There ****MUST NOT**** be an active `PermissionRevocation` record nested under the grant.
4. **Scope match**: The message's interface and method ****MUST**** match the grant's scope. For Records scopes, the protocol and optional `protocolPath` ****MUST**** match. For Messages scopes, apply the operation-specific coverage rules for `MessagesRead`, `MessagesQuery`, or `MessagesSubscribe`.
5. **Conditions check**: If the grant has conditions (e.g., `publication: "Required"`), the message ****MUST**** satisfy them.

Messages `permissionGrantIds` is always an array, including the single-grant case. Grant sets are all-or-nothing: invalid, expired, revoked, unresolved, or wrong-interface grants in the set ****MUST**** fail the whole request. Direct Records and Protocols operations use the singular `permissionGrantId` field.

### PermissionRevocation

A `PermissionRevocation` is a `RecordsWrite` to the permissions protocol at the `grant/revocation` path (nested under a specific grant). This revokes the parent grant.

The data payload of a permission revocation ****MUST**** be a JSON object (`PermissionRevocationData`) with the following properties:

- `description` — ****MAY**** be present. A human-readable reason for revocation.

### Delegation

Grants with `delegated: true` allow the grantee to act on behalf of the grantor:

- The message includes an `authorDelegatedGrant` property in the authorization model, containing the full delegated grant message.
- The [[ref:Author]] is extracted from the **grantor** of the delegated grant, not from the direct signer.
- This enables scenarios like an app acting on behalf of a user.

A delegated grant authorizes operations only. When the authorized records are encrypted, the grantee receives any required [[ref:Grant Key]] material separately.

### Permission Scopes {#permission-scopes}

Permission scopes define the bounds of what a grant authorizes. There are three variants:

Context-scoped permission grants are deferred. Permission scopes do not use `contextId`; context-scoped encrypted access will be specified separately.

**Protocols Scope:**
```json
{
  "interface": "Protocols",
  "method": "Configure" | "Query",
  "protocol": "https://example.com/protocol/..." 
}
```
- `protocol` is optional — when present, restricts to a specific protocol.

**Messages Scope:**
```json
{
  "interface": "Messages",
  "method": "Read",
  "protocol": "https://example.com/protocol/...",
  "protocolPath": "thread/reply"
}
```
- `Messages`/`Read` is the unified scope that authorizes `MessagesRead`, `MessagesQuery`, and `MessagesSubscribe`.
- `protocol` is optional. When present, it restricts the grant to messages for that specific protocol.
- `protocolPath` requires `protocol`.
- `protocolPath` scopes the grant to a protocol path subtree. Permission grant matching treats a candidate protocol path as in scope when it equals the scoped protocol path or starts with the scoped protocol path followed by `/`.
- `protocolPath` values ****MUST NOT**** exceed 600 characters.
- `MessagesRead` supports unscoped, protocol, and `protocolPath` grants. Protocol and `protocolPath` grants also permit the same-protocol `ProtocolsConfigure` message.
- `MessagesQuery` and `MessagesSubscribe` support unscoped and protocol grants. Protocol grants can authorize filters that further narrow by `protocolPathPrefix`; grants scoped directly to `protocolPath` do not authorize durable feed sync.

**Records Scope:**
```json
{
  "interface": "Records",
  "method": "Read" | "Write" | "Query" | "Subscribe" | "Delete" | "Count",
  "protocol": "https://example.com/protocol/...",
  "protocolPath": "thread/reply"
}
```
- `protocol` is **required** for Records scopes.
- `protocolPath` scopes the grant to a protocol path subtree. Permission grant matching treats a candidate protocol path as in scope when it equals the scoped protocol path or starts with the scoped protocol path followed by `/`.
- `protocolPath` values ****MUST NOT**** exceed 600 characters.

### Permission Conditions {#permission-conditions}

```json
{
  "publication": "Required" | "Prohibited"
}
```

- `publication` — When `"Required"`, the granted operation ****MUST**** produce a published record. When `"Prohibited"`, the granted operation ****MUST NOT**** produce a published record.

### Protocol Tagging

Permission records scoped to a protocol include a `tags.protocol` property on the underlying `RecordsWrite`. This enables efficient filtered queries for grants and requests by protocol.


## Encryption

Each [[ref:Decentralized Web Node]] supports encryption at the individual `RecordsWrite` level using a DWN-native encryption envelope. Encryption uses a two-layer approach:

1. **Content encryption**: Record data is encrypted with a randomly generated Content Encryption Key (CEK) using AES-256 in Counter mode (`A256CTR`) ([[spec:NIST-SP-800-38A]]).
2. **Key encryption**: The CEK is encrypted to one or more selected encryption keys using X25519 key agreement ([[spec:RFC7748]]), HKDF-SHA-256 ([[spec:RFC5869]]), and AES-256 Key Wrap ([[spec:RFC3394]]).

Encrypted messages ****MUST**** include a top-level `encryption` property on the `RecordsWrite` message. The envelope does not contain record ciphertext; encrypted record data is stored in the DWN data layer and referenced by `descriptor.dataCid`.

Because `encryption` is outside the descriptor, every accepted encrypted `RecordsWrite` ****MUST**** bind the final `encryption` property through the `encryptionCid` in its authorization signature payload. Implementations ****MUST**** reject encrypted `RecordsWrite` messages that carry encryption metadata in the descriptor or that omit the required `encryptionCid` binding.

For encrypted records, `descriptor.schema` and `descriptor.dataFormat` identify the plaintext payload. A DWN that cannot decrypt the record validates the encrypted envelope, descriptor metadata, tags, and authorization it can observe. The decrypting recipient ****MUST**** validate the plaintext against the declared schema before using the plaintext.

An encrypted application protocol path is declared by setting `encryptionRequired: true` on the type and providing `$keyAgreement` on each corresponding rule set. Top-level protocol `$keyAgreement` identifies the protocol-scoped key; it is not a fallback key for encrypted records at application protocol paths. `$keyAgreement` publishes derived public key material for key agreement only; it does not by itself require records at that path to be encrypted.

### Required v1 Algorithms

A conforming implementation ****MUST**** support the following v1 algorithms:

| Purpose | Identifier | Requirements |
|---------|------------|--------------|
| Content encryption | `A256CTR` | AES-256-CTR with a 256-bit CEK, a 128-bit initialization vector used as the initial counter block, and a 128-bit counter field |
| Key encryption | `X25519-HKDF-SHA256+A256KW` | X25519 shared secret, HKDF-SHA-256 KEK derivation, and AES-256 Key Wrap for the CEK |

`A256CTR` is selected for DWN record data because encrypted bytes can be streamed, stored, synced, and content-addressed using the same data layer as unencrypted records. Implementations ****MUST**** generate a fresh random CEK for each encrypted record. The `initializationVector` ****MUST**** be 16 bytes and ****MUST**** be unique for the same CEK; because the CEK is random per record, implementations ****SHOULD**** generate the `initializationVector` randomly.

Before exposing decrypted plaintext from an encrypted record, implementations ****MUST**** verify that the ciphertext bytes match the signed `dataCid` and `dataSize`.

### Encryption Property {#encryption-property}

The encryption property ****MUST**** be structured as follows:

```json
{
  "algorithm": "A256CTR",
  "initializationVector": "<base64url>",
  "keyEncryption": [
    {
      "algorithm": "X25519-HKDF-SHA256+A256KW",
      "keyId": "<base64url-jwk-thumbprint>",
      "derivationScheme": "protocolPath",
      "ephemeralPublicKey": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
      "encryptedKey": "<base64url>"
    },
    {
      "algorithm": "X25519-HKDF-SHA256+A256KW",
      "keyId": "<base64url-jwk-thumbprint>",
      "derivationScheme": "roleAudience",
      "protocol": "https://example.com/protocol/chat",
      "role": "chat/member",
      "epoch": 7,
      "ephemeralPublicKey": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
      "encryptedKey": "<base64url>"
    }
  ]
}
```

#### Encryption Properties

- `algorithm` — ****MUST**** be `"A256CTR"`.
- `initializationVector` — ****MUST**** be a `base64url` encoded 16-byte value used as the AES-CTR initial counter block.
- `keyEncryption` — ****MUST**** be a non-empty array of key-encryption entries. Each entry describes how to unwrap the record's CEK using a selected encryption key.

After JSON Schema validation, implementations ****MUST**** validate encryption-specific constraints that depend on decoded values or cryptographic key type: `initializationVector` ****MUST**** decode to exactly 16 bytes, and every `ephemeralPublicKey` ****MUST**** be an OKP/X25519 public key.

#### Key Encryption Entries

Each entry in the `keyEncryption` array has the following properties:

- `algorithm` — ****MUST**** be `"X25519-HKDF-SHA256+A256KW"`.
- `keyId` — ****MUST**** be the `base64url` encoded SHA-256 JWK Thumbprint ([[spec:RFC7638]]) of the public key used to wrap the CEK.
- `derivationScheme` — ****MUST**** be `"protocolPath"` or `"roleAudience"`.
- `protocol` — ****MUST**** be present for `"roleAudience"` entries and is absent for `"protocolPath"` entries. Its value is the protocol URI containing the referenced role path.
- `role` — ****MUST**** be present for `"roleAudience"` entries and is absent for `"protocolPath"` entries. Its value is the referenced role path within `protocol`.
- `epoch` — ****MUST**** be present for `"roleAudience"` entries and is absent for `"protocolPath"` entries. Its value is the audience epoch used to select the role audience public key.
- `ephemeralPublicKey` — The ephemeral public key in JWK format ([[spec:RFC7517]]) used for X25519 key agreement. ****MUST**** use curve `X25519`.
- `encryptedKey` — ****MUST**** be a `base64url` encoded string of the wrapped CEK.

For OKP/X25519 keys, the JWK Thumbprint input members are those defined for OKP keys by [[spec:RFC8037]].

### Encryption Audience Selection

Before encrypting an application protocol record, the writer determines the record's decrypt audiences from the record's protocol path and read rules. Audience selection starts from the protocol configuration that governs the encrypted record. Cross-protocol references are resolved through the governing protocol's `uses` map.

1. **Tenant protocol/path audience**: select the `$keyAgreement` declaration from the target tenant's governing `ProtocolsConfigure` for the encrypted record's exact protocol path. For a record at a `$ref` position, the record's own protocol path is the referenced protocol path. Children under a `$ref` node use the composing protocol path. The exact path declaration ****MUST**** exist, and this audience is required for every encrypted application record.
2. **Actor-chain audiences**: include the encrypted record's author and `recipient` if present, using the encrypted record's own protocol path. For read rules using `who: "author"` or `who: "recipient"`, use the encrypted record when `of` is omitted; otherwise resolve the referenced record from the current record or its ancestor chain and identify that record's author or recipient. For each actor DID, resolve the actor's installed `ProtocolsConfigure` for the referenced record's protocol, then select the referenced record's exact path `$keyAgreement.publicKeyJwk`. The exact path declaration ****MUST**** exist.
3. **Role audiences**: for read rules using `role`, resolve the role's protocol URI, protocol path, and [role audience context](#role-audience-context). For cross-protocol roles, resolve the alias through `uses`. The referenced role path ****MUST**** have `$role: true` and `$keyAgreement` in its owning protocol definition. Select an accepted [Audience Epoch](#audience-epoch) for the `(protocol, contextId, role)` tuple of the referenced role audience.

Cross-DWN encrypted writes require these public key declarations before encryption can complete. A writer encrypting to another tenant's DWN ****MUST**** resolve the target tenant's governing `ProtocolsConfigure` for the encrypted record path. Actor-chain audience selection also requires each actor DID that is included as an encryption audience to have the referenced protocol installed with `$keyAgreement` at the referenced path. If any required protocol configuration or `$keyAgreement` declaration cannot be resolved, audience selection fails and the encrypted record cannot be written.

The record envelope ****MUST**** include one key-encryption entry for each selected target public key. Entries using protocol/path keys use `derivationScheme: "protocolPath"`. Entries using role audience keys use `derivationScheme: "roleAudience"`.

A DWN accepting an encrypted application `RecordsWrite` ****MUST**** verify that the record envelope includes a `protocolPath` key-encryption entry whose `keyId` matches the target tenant's exact protocol path public key.

A DWN accepting an encrypted application `RecordsWrite` ****MUST**** compute the required actor-chain audiences using [Encryption Audience Selection](#encryption-audience-selection). For each required actor-chain audience, the envelope ****MUST**** contain a `protocolPath` key-encryption entry whose `keyId` matches the actor's resolved exact-path public key. If any required actor-chain public key cannot be resolved, or any required actor-chain entry is missing or mismatched, the DWN ****MUST**** reject the write.

If the encrypted record's read rules require role-audience access, the DWN ****MUST**** compute the required role audiences using [Encryption Audience Selection](#encryption-audience-selection). For each required role audience, the envelope ****MUST**** contain a `roleAudience` key-encryption entry whose `protocol`, `role`, `epoch`, and `keyId` match an accepted `audienceEpoch` for the computed `(protocol, contextId, role)`. If any required role-audience entry is missing or mismatched, the DWN ****MUST**** reject the write.

#### Role Audience Context {#role-audience-context}

For role-audience encryption, `contextId` identifies the parent context that scopes records at the referenced role path. It is public audience-addressing metadata used to find `audienceEpoch` and `audienceKey` records.

The role audience context is computed from the resolved role protocol and role path using the same record chain and context-prefix rules used for role authorization:

- For a root-level role path, `contextId` is the empty string.
- For a nested role path, `contextId` is the context ID of the ancestor record at the role path's parent path. If the parent context cannot be resolved, audience selection fails.

Role audience context matching is exact. The empty string identifies only a root-level role audience and is not a context-prefix filter.

Example: a record at `chat/message` with context ID `chatA/message1` that is readable by `chat/member` uses role audience context ID `chatA`. A record at `chat/channel/message` with context ID `chatA/channelB/message1` that is readable by `chat/channel/member` uses role audience context ID `chatA/channelB`.

### Encryption Process

To encrypt an application protocol record, an implementation ****MUST**** proceed as follows.

1. Generate a random 256-bit CEK.
2. Generate a random 16-byte `initializationVector`.
3. Encrypt the record data with AES-256-CTR using the CEK, the `initializationVector` as the initial counter block, and a 128-bit counter field. The resulting ciphertext is the record data stored in the DWN data layer. The `descriptor.dataCid` and `descriptor.dataSize` are computed over the ciphertext.
4. Determine the record's encryption audiences using [Encryption Audience Selection](#encryption-audience-selection).
5. For each selected target public key, set the key-encryption entry's `keyId` to that public key's JWK Thumbprint. For `roleAudience` entries, also set `protocol`, `role`, and `epoch` from the selected audience epoch.
6. Generate an ephemeral X25519 key pair for each key-encryption entry.
7. Compute the shared secret: `Z = X25519(ephemeral_private, target_public)`.
8. If `Z` is the all-zero shared secret, fail encryption. Otherwise, derive a Key Encryption Key (KEK) from `Z` using HKDF-SHA-256 with `salt` set to the empty byte string and `L = 32`. For `protocolPath`, `info` is the UTF-8 bytes of `DWN-X25519-HKDF-SHA256+A256KW|protocolPath|<keyId>`. For `roleAudience`, `info` is the UTF-8 bytes of `DWN-X25519-HKDF-SHA256+A256KW|roleAudience|<protocol>|<role>|<epoch>|<keyId>`.
9. Wrap the CEK with the KEK using AES-256 Key Wrap ([[spec:RFC3394]]).
10. Store the entry's derivation scheme, ephemeral public key, and wrapped CEK in the key-encryption entry.

### Key Derivation Schemes {#key-derivation-schemes}

Key derivation is performed by the holder of the relevant private key. For `protocolPath` entries, writers ****MUST**** use public keys declared in `ProtocolsConfigure` messages. For `roleAudience` entries, writers ****MUST**** use public keys published in `audienceEpoch` records.

Protocol path private key derivation uses HKDF ([[spec:RFC5869]]) with SHA-256 on X25519 keys. The root key ****MUST**** be an X25519 key identified in the DID document. The v1 derivation scheme is `protocolPath`.

HKDF is applied iteratively for each segment in the derivation path:

```
current_key = root_private_key
for each segment in derivation_path:
    current_key = HKDF-SHA-256(
        IKM  = current_key,
        salt = empty,
        info = UTF-8(segment),
        L    = 32
    )
```

The resulting 32-byte value is the derived X25519 private key material. JWK `d` encodes this 32-byte value using `base64url`. X25519 operations ****MUST**** apply [[spec:RFC7748]] scalar decoding and clamping to that material when computing shared secrets or public keys. The corresponding public key is computed as `X25519_public(derived_private_key)` and is the value published in `$keyAgreement.publicKeyJwk`.

#### Protocol Path Scheme (`protocolPath`)

Derives keys based on the protocol URI and type hierarchy path. During protocol configuration, the configuring DID privately derives the key for each encrypted protocol path and injects the corresponding public key into that path's `$keyAgreement` directive.

A protocol-scoped private key can derive every encrypted path key in that protocol. A path-scoped private key can derive descendant path keys, making it a subtree decryption capability. A writer encrypting an application record to a protocol path uses that path's `$keyAgreement` declaration.

Derivation path:
```json
["protocolPath", "<protocol-uri>", "<root-type>", "<child-type>", ...]
```

Example: `["protocolPath", "https://example.com/protocol/social", "thread", "reply"]`

The protocol-scoped derivation path omits type hierarchy segments:

```json
["protocolPath", "<protocol-uri>"]
```

Derivation can start from a root private key or from a previously delivered protocol-scoped or path-scoped private key. If a decryptor holds an intermediate private key for derivation path `D` and needs the key for target derivation path `T`, `D` ****MUST**** be equal to `T` or be a proper prefix of `T` on derivation-path segment boundaries. The decryptor initializes `current_key` to the delivered intermediate private key material and continues the HKDF iteration over the remaining segments in `T` after `D`. The decryptor ****MUST NOT**** derive upward to an ancestor path or sideways to a sibling path. After continuing derivation, the decryptor ****MUST**** compute the derived public key and use the result only if its JWK Thumbprint matches the `keyEncryption.keyId` being decrypted.

#### Protocol Path Key Rotation

A later `ProtocolsConfigure` can publish different `$keyAgreement` declarations for the same protocol or protocol path. This rotates the protocol/path encryption key for records governed by the later protocol configuration. Rotation does not modify existing encrypted records, existing `keyEncryption` entries, or previously delivered `grantKey` records.

Decryptors ****MUST**** select protocol/path private keys by the `keyEncryption.keyId` in the record envelope, not by the current protocol configuration alone. A tenant, grantor, or grantee that needs to decrypt historical records ****MUST**** retain the historical root, protocol-scoped, or path-scoped private keys needed for those records for as long as historical decryption is required. When a permission grant covers encrypted records from multiple protocol key generations, the grantor ****MUST**** deliver grant keys for each key generation the grantee is intended to decrypt. If historical private keys are discarded, records encrypted to those keys can become unrecoverable unless they are explicitly re-encrypted or rewrapped through a future write or extension.

Role-audience epoch rotation is separate from protocol/path key rotation and is governed by [Role Audience Lifecycle](#role-audience-lifecycle).

### Decryption Process

To decrypt a record using a `keyEncryption` entry, an implementation ****MUST****:

1. Verify the message authorization signature and the signed `encryptionCid` binding for the encryption property.
2. Verify that `encryption.algorithm` is `"A256CTR"`.
3. Find a `keyEncryption` entry whose `keyId` matches the JWK Thumbprint of a public key corresponding to a private key available to the decryptor.
4. Select the matching private key:
   - For `protocolPath` on an application protocol record, derive or select candidate private keys for the target tenant's exact protocol path and any protocol paths selected by actor-chain audience resolution. If the decryptor holds a delivered protocol-scoped or ancestor path-scoped `grantKey`, continue `protocolPath` derivation from that delivered key to the record's exact protocol path before comparing thumbprints. Choose the key whose public key thumbprint matches the key-encryption entry's `keyId`.
   - For `protocolPath` on an `audienceKey` record, derive or select candidate private keys for the protocol and role path identified by the record tags, and choose the key whose public key thumbprint matches the key-encryption entry's `keyId`.
   - For `protocolPath` on a `grantKey` record, derive or select the grantee's application protocol private key for the protocol and optional protocol path identified by the record tags, and choose the key whose public key thumbprint matches the key-encryption entry's `keyId`.
   - For `roleAudience`, select the delivered audience private key whose public key thumbprint matches the key-encryption entry's `keyId` and whose delivered protocol, role, and epoch match `protocol`, `role`, and `epoch`.
5. Compute the X25519 shared secret using the selected private key and the `ephemeralPublicKey` from the key-encryption entry.
6. If the X25519 shared secret is all-zero, fail decryption. Otherwise, derive the KEK with the same HKDF-SHA-256 parameters used during encryption and unwrap the CEK from `encryptedKey` using AES-256 Key Unwrap.
7. Retrieve the ciphertext from the DWN data layer and verify it against `descriptor.dataCid` and `descriptor.dataSize`.
8. Decrypt the ciphertext using AES-256-CTR with the unwrapped CEK and `initializationVector`.

### Multi-Party Encryption

A multi-party encrypted record is encrypted once with a record CEK. Access to that CEK is provided according to the read audience:

1. **Tenant protocol/path access**: every encrypted application record includes a `protocolPath` key-encryption entry for the target tenant's exact protocol path key. This entry enables decryption through grant keys issued by the tenant.
2. **Actor-chain access**: the source record author, source record recipient, and readers identified by `who: "author"` or `who: "recipient"` rules use `protocolPath` key-encryption entries encrypted to their installed source-protocol path public keys.
3. **Role-audience access**: readers identified by `role` rules use the role's delivered [[ref:Audience Key]]. The record envelope wraps the CEK to a selected role audience epoch public key using a `roleAudience` key-encryption entry.

If an encrypted record's read rules include both actor-chain and role-audience access, the record uses both mechanisms. A writer ****MUST**** be able to resolve each required actor-chain key declaration and role audience epoch before creating the encrypted record.

Protocol authorization is evaluated through the record's protocol rules and any invoked permission grants. Permission grants and delivered keys are separate: a grant authorizes operations, and delivered keys enable decryption.

### Grant Decryption Keys {#grant-decryption-keys}

A permission grantee decrypts encrypted records using key material delivered by the grantor. Delivery can occur in the encrypted connection response that creates a delegated grant, or through a `grantKey` record in the encryption protocol. The permission grant record itself does not carry delivered private key material.

A protocol/path grant key is a derived private key using the `protocolPath` derivation scheme. A protocol-scoped key uses the path `["protocolPath", "<protocol-uri>"]` and can derive encrypted path keys for the protocol. A path-scoped key uses the path `["protocolPath", "<protocol-uri>", "<root-type>", ...]` and can derive encrypted descendant path keys.

The grantor ****MUST**** deliver grant keys whose decryption scope is covered by the grantee's active read grants. Grant-key scope coverage is defined in [Grant Key](#grant-key). For cross-protocol actor-chain audiences, grant keys use the referenced actor protocol/path key namespace. Write-only grants do not require grant keys.

Delegated grantees receive decryption material from the effective DID. Writers target the effective actor DID or role audience during encryption audience selection; they do not target delegate DIDs merely because a delegate may later read the record. A delegate decrypts using grant keys or role-audience private keys provisioned by the effective DID.

Role audience private keys are issued through `audienceKey` records to active role holders. This version does not define an interoperable transport or record format for a role holder to provision its delegates with role-audience private keys it has received. Implementations ****MAY**** support delegate provisioning through private mechanisms, but interoperable role-audience decryption closure is defined only for direct `audienceKey` delivery to the active role holder.

A receiver has decryption closure only after it has the authorized `grantKey`, `audienceEpoch`, or `audienceKey` records required by the encrypted records it receives. Replication and sync mechanisms ****MUST**** make those Encryption Protocol records available through their normal message delivery or dependency-closure repair mechanism.

### Encryption Protocol {#encryption-protocol}

The encryption protocol publishes role audience public keys and distributes encrypted decryption keys:

- `audienceEpoch` publishes the public key for one role audience epoch.
- `audienceKey` delivers the matching private key for one role audience epoch to one active role holder.
- `grantKey` delivers a protocol/path private key to one permission grantee DID.

A role audience is identified by `(protocol, contextId, role)`, where `contextId` is the [role audience context](#role-audience-context). An audience epoch is identified by `(protocol, contextId, role, epoch, keyId)`.

#### Storage and Availability

Encryption protocol records for a role audience are stored on the DWN that stores the corresponding application role records. `grantKey` records are stored on the grantor's DWN.

This storage model creates availability dependencies across DWNs. A reader may need Encryption Protocol records from the role-record DWN for role-audience access and from the grantor's DWN for grant-based access. Sync and repair implementations need to fetch dependency records from the DWN that stores each dependency; decryption closure is not guaranteed by reaching only the application-record DWN.

#### Published Metadata

The Encryption Protocol is published so audience public keys and dependency records can be discovered. `audienceEpoch` records and Encryption Protocol tags expose public metadata such as protocol URI, role path, context ID, epoch, recipient, and grant ID. This metadata mirrors information needed for role and grant authorization. Private key material is carried only in encrypted `audienceKey` and `grantKey` payloads.

#### Installation Requirement

Any DWN that stores or accepts Encryption Protocol records ****MUST**** have the Encryption Protocol installed for the tenant before accepting those records. An implementation that treats the Encryption Protocol as built-in rather than tenant-installed ****MUST**** expose equivalent protocol-processing behavior, including type, tag, `$immutable`, `$actions`, and record-specific admission checks.

#### Protocol Definition

The encryption protocol is a standard DWN protocol with the following definition:

```json
{
  "protocol": "https://identity.foundation/dwn/protocols/encryption",
  "published": true,
  "types": {
    "audienceEpoch": {
      "schema": "https://identity.foundation/dwn/json-schemas/encryption/audience-epoch.json",
      "dataFormats": ["application/json"]
    },
    "audienceKey": {
      "schema": "https://identity.foundation/dwn/json-schemas/encryption/audience-key.json",
      "dataFormats": ["application/json"]
    },
    "grantKey": {
      "schema": "https://identity.foundation/dwn/json-schemas/encryption/grant-key.json",
      "dataFormats": ["application/json"]
    }
  },
  "structure": {
    "audienceEpoch": {
      "$immutable": true,
      "$actions": [
        { "who": "anyone", "can": ["create", "read"] }
      ],
      "$tags": {
        "$requiredTags": ["protocol", "contextId", "role", "epoch", "keyId"],
        "$allowUndefinedTags": false,
        "protocol": { "type": "string" },
        "contextId": { "type": "string" },
        "role": { "type": "string" },
        "epoch": { "type": "integer", "minimum": 1 },
        "keyId": { "type": "string", "pattern": "^[A-Za-z0-9_-]{43}$" }
      }
    },
    "audienceKey": {
      "$immutable": true,
      "$actions": [
        { "who": "anyone", "can": ["create"] },
        { "who": "recipient", "of": "audienceKey", "can": ["read"] }
      ],
      "$tags": {
        "$requiredTags": ["protocol", "contextId", "role", "epoch", "keyId"],
        "$allowUndefinedTags": false,
        "protocol": { "type": "string" },
        "contextId": { "type": "string" },
        "role": { "type": "string" },
        "epoch": { "type": "integer", "minimum": 1 },
        "keyId": { "type": "string", "pattern": "^[A-Za-z0-9_-]{43}$" }
      }
    },
    "grantKey": {
      "$immutable": true,
      "$actions": [
        { "who": "anyone", "can": ["create"] },
        { "who": "recipient", "of": "grantKey", "can": ["read"] }
      ],
      "$tags": {
        "$requiredTags": ["grantId", "protocol", "keyId"],
        "$allowUndefinedTags": false,
        "grantId": { "type": "string" },
        "protocol": { "type": "string" },
        "protocolPath": { "type": "string" },
        "keyId": { "type": "string", "pattern": "^[A-Za-z0-9_-]{43}$" }
      }
    }
  }
}
```

#### Admission Checks

The Encryption Protocol's `$actions` allow broad submission of key-distribution records, but successful admission requires the additional checks in this section and in the record-specific sections below. These checks are part of the protocol's processing requirements and are evaluated in addition to ordinary protocol authorization, tag validation, `$immutable` handling, and record processing.

Encryption Protocol admission checks intentionally cross protocol boundaries:

- An `audienceEpoch` write depends on the referenced application protocol definition and role path.
- An `audienceKey` write depends on the matching `audienceEpoch` record and an active role record in the referenced application protocol.
- A `grantKey` write depends on an active permission grant in the Permissions Protocol.

A DWN ****MUST**** reject an Encryption Protocol write when any required referenced protocol, role record, audience epoch, or permission grant is missing, inactive, or inconsistent with the write.

#### Audience Epoch {#audience-epoch}

An `audienceEpoch` record's data ****MUST**** be JSON with the following properties:

```json
{
  "protocol": "https://example.com/protocol/chat",
  "contextId": "<chat-context-id>",
  "role": "chat/member",
  "epoch": 7,
  "keyId": "<base64url-jwk-thumbprint>",
  "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" }
}
```

- `protocol` — ****MUST**** identify the application protocol containing the role.
- `contextId` — ****MUST**** identify the [role audience context](#role-audience-context).
- `role` — ****MUST**** identify the role path for the audience.
- `epoch` — ****MUST**** be a positive integer.
- `keyId` — ****MUST**** be the `base64url` encoded SHA-256 JWK Thumbprint ([[spec:RFC7638]]) of `publicKeyJwk`.
- `publicKeyJwk` — ****MUST**** be the role audience X25519 public key for this epoch.

The `audienceEpoch` record's data ****MUST**** validate against `https://identity.foundation/dwn/json-schemas/encryption/audience-epoch.json`. The record's tags ****MUST**** match the corresponding payload fields.

A role audience key pair for a new epoch ****MUST**** be a fresh X25519 key pair.

A DWN accepting an `audienceEpoch` write ****MUST**** verify that the referenced role path has `$role: true` and `$keyAgreement` in its owning protocol definition, that the writer is authorized to create role records at the referenced role path under the role audience context, and that `keyId` is the `base64url` encoded SHA-256 JWK Thumbprint ([[spec:RFC7638]]) of `publicKeyJwk`. The DWN ****MUST**** reject an `audienceEpoch` write if it stores an accepted `audienceEpoch` for the same `(protocol, contextId, role, epoch)` with a different `keyId` or `publicKeyJwk`.

For `audienceEpoch`, `(protocol, contextId, role, epoch)` is a uniqueness key. If a DWN already stores an accepted `audienceEpoch` for that tuple with the same `keyId` and `publicKeyJwk`, another write for the same tuple is a semantic duplicate. The DWN ****MUST NOT**** store a second accepted epoch for the tuple. Replicated apply ****MAY**** classify the duplicate as `Duplicate`; direct processing ****MAY**** return a duplicate/conflict status consistent with ordinary duplicate `RecordsWrite` handling.

The current audience epoch is the accepted `audienceEpoch` record with the greatest `epoch` value for the same `(protocol, contextId, role)`.

If more than one DID is authorized to create role records for a role audience, those DIDs are also capable of creating `audienceEpoch` records for that audience. Implementations and governance processes should coordinate epoch creation among authorized DIDs because conflicting epochs for the same `(protocol, contextId, role, epoch)` are rejected and can block use of that epoch number. This is a known governance limitation; this version does not define leader election, epoch reservation, or conflict-recovery semantics beyond rejecting conflicting epoch records.

#### Audience Key

An `audienceKey` record's data ****MUST**** be encrypted JSON with the following properties:

```json
{
  "protocol": "https://example.com/protocol/chat",
  "contextId": "<chat-context-id>",
  "role": "chat/member",
  "epoch": 7,
  "keyId": "<base64url-jwk-thumbprint>",
  "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
  "privateKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>", "d": "<base64url>" }
}
```

- `protocol` — ****MUST**** identify the protocol containing the delivered role audience key.
- `contextId` — ****MUST**** identify the [role audience context](#role-audience-context).
- `role` — ****MUST**** identify the role path whose audience key is delivered.
- `epoch` — ****MUST**** identify the audience epoch being delivered.
- `keyId` — ****MUST**** match the `keyId` used in `roleAudience` key-encryption entries for this audience epoch.
- `publicKeyJwk` — ****MUST**** match the audience epoch public key.
- `privateKeyJwk` — ****MUST**** be the audience epoch private key.

After decryption, the `audienceKey` record's plaintext ****MUST**** validate against `https://identity.foundation/dwn/json-schemas/encryption/audience-key.json`. The record's tags ****MUST**** match the corresponding payload fields.

Multiple `audienceKey` records ****MAY**** exist for the same `(protocol, contextId, role, epoch, keyId, recipient)` tuple. These records are immutable encrypted deliveries and can be retried or repaired; randomized encryption can make equivalent deliveries have different CIDs. A recipient ****MUST**** treat any decryptable `audienceKey` that passes the verification checks below as satisfying delivery for that tuple and ****SHOULD**** ignore redundant or invalid candidates after recording the verification failure as implementation policy requires.

#### Grant Key

A `grantKey` record's data ****MUST**** be encrypted JSON with the following properties:

```json
{
  "grantId": "<permission-grant-record-id>",
  "scope": {
    "scheme": "protocolPath",
    "protocol": "https://example.com/protocol/chat",
    "protocolPath": "chat/message"
  },
  "derivationPath": ["protocolPath", "https://example.com/protocol/chat", "chat", "message"],
  "keyId": "<base64url-jwk-thumbprint>",
  "publicKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>" },
  "privateKeyJwk": { "kty": "OKP", "crv": "X25519", "x": "<base64url>", "d": "<base64url>" }
}
```

For a protocol-scoped key, `scope.protocolPath` is absent and `derivationPath` is `["protocolPath", "<protocol-uri>"]`.

- `grantId` — ****MUST**** identify the permission grant whose recipient is the grantee DID.
- `scope` — ****MUST**** identify the decryption scope of the delivered key. `scope.scheme` ****MUST**** be `"protocolPath"`.
- `derivationPath` — ****MUST**** identify the derived private key path claimed by the grantor. It is a derivation hint and consistency check; the grantee verifies usable key material by checking `keyId` and `publicKeyJwk` against `privateKeyJwk`.
- `keyId` — ****MUST**** be the `base64url` encoded SHA-256 JWK Thumbprint ([[spec:RFC7638]]) of `publicKeyJwk`.
- `publicKeyJwk` — ****MUST**** correspond to `privateKeyJwk`.
- `privateKeyJwk` — ****MUST**** be the delivered X25519 private key.

A permission grant covers a delivered `grantKey` when it authorizes read access, its `protocol` is absent or equals `scope.protocol`, and either the grant has no `protocolPath` or `scope.protocolPath` is present and the grant `protocolPath` is equal to or an ancestor of `scope.protocolPath` using boundary-aware subtree matching. A grant with `protocolPath` does not cover a protocol-scoped `grantKey`.

The `grantKey` record's `recipient` is the permission grantee DID. The `grantKey` record's tags ****MUST**** match the payload's `grantId`, `scope.protocol`, optional `scope.protocolPath`, and `keyId`. The `derivationPath` ****MUST**** be consistent with `scope`: for protocol-scoped keys it is exactly `["protocolPath", scope.protocol]`; for path-scoped keys it is exactly `["protocolPath", scope.protocol, ...segments]`, where `...segments` are the slash-delimited segments of `scope.protocolPath`. `scope` is authoritative for permission-grant coverage. If `scope` and `derivationPath` disagree, the `grantKey` ****MUST**** be rejected before use.

Before using a `grantKey`, the grantee ****MUST**** verify that the decrypted plaintext validates against `https://identity.foundation/dwn/json-schemas/encryption/grant-key.json`, that the tags match the decrypted payload, that `derivationPath` is consistent with `scope`, that `keyId` is the `base64url` encoded SHA-256 JWK Thumbprint ([[spec:RFC7638]]) of `publicKeyJwk`, that `publicKeyJwk` corresponds to `privateKeyJwk`, and that the referenced permission grant is active, names the grantee as recipient, and covers the delivered key scope.

Multiple `grantKey` records ****MAY**** exist for the same `(grantId, scope, keyId, recipient)` tuple. These records are immutable encrypted deliveries and can be retried, repaired, or redelivered across sync. A grantee ****MUST**** treat any decryptable `grantKey` that passes the verification checks above as satisfying delivery for that tuple and ****SHOULD**** ignore redundant or invalid candidates after recording the verification failure as implementation policy requires.

#### Audience Key Distribution

When a role record becomes active for a role used as an encrypted read audience, an implementation that controls an audience epoch private key the holder is intended to use ****MUST**** deliver it to the role holder:

1. Verify that the role record assigns the role to the target DID.
2. Resolve, from the recipient's DWN endpoints, the recipient's installed `ProtocolsConfigure` for the protocol containing the role.
3. Select the recipient's `$keyAgreement.publicKeyJwk` for the exact role path. The selected declaration ****MUST**** exist.
4. Write an `audienceKey` record to the DWN that stores the role record, with `recipient` set to the role holder DID and tags identifying the role audience epoch.
5. Encrypt the `audienceKey` data to the recipient's selected application-protocol public key using a `protocolPath` key-encryption entry.

`audienceKey` write authorization and key possession are separate checks: the DWN verifies authorization to create role records at the referenced role path, and the recipient verifies that the decrypted private key matches the accepted `audienceEpoch`.

Before using an `audienceKey`, the recipient ****MUST**** verify that the decrypted plaintext validates against `https://identity.foundation/dwn/json-schemas/encryption/audience-key.json`, that the payload and tags match, that the role record assigns the role to the recipient, that the matching `audienceEpoch` has the same `keyId` and `publicKeyJwk`, that `keyId` is the `base64url` encoded SHA-256 JWK Thumbprint ([[spec:RFC7638]]) of `publicKeyJwk`, and that `privateKeyJwk` corresponds to `publicKeyJwk`.

A DWN accepting an `audienceKey` write ****MUST**** verify that the write is encrypted, that it stores the matching `audienceEpoch` record, that it stores an active role record at the referenced protocol and role path whose parent context and recipient match the `audienceKey` record's `contextId` tag and `recipient`, and that the writer is authorized to create role records at the referenced role path under the role audience context. If any verification fails, the DWN ****MUST**** reject the write.

#### Grant Key Distribution

When a grantor creates a read grant for encrypted records, the grantor delivers the required grant keys to the grantee. Initial delivery for connection-based grants can be included in the encrypted connection response. Persisted deliveries are written as `grantKey` records to the grantor's DWN, with `recipient` set to the grantee DID.

A grantor ****MUST NOT**** issue a permission grant for encrypted read access until it can deliver the corresponding grant key. For persisted `grantKey` delivery, the grantor ****MUST**** first resolve the grantee's installed `ProtocolsConfigure` for the granted application protocol and select the grantee's public key for the grant scope. A protocol-scoped grant uses the grantee's top-level protocol `$keyAgreement.publicKeyJwk`. A path-scoped grant uses the grantee's exact protocol path `$keyAgreement.publicKeyJwk`. The selected declaration ****MUST**** exist.

The `grantKey` data ****MUST**** be encrypted using a `protocolPath` key-encryption entry for the grantee's selected application protocol or protocol path public key. A DWN accepting a `grantKey` write ****MUST**** verify that the write is encrypted, that it stores the referenced active permission grant, that the `grantKey` recipient is the grant recipient, that the `grantKey` tags identify a scope covered by the grant, and that the record author is the grantor or is acting on behalf of the grantor through a delegated grant.

Grant revocation is forward-only for delivered key material. A revoked grant no longer authorizes reads, sync, or new `grantKey` delivery; it does not erase private key material already delivered to the grantee.

#### Grant Key Retrieval

A grantee retrieves persisted `grantKey` records from the grantor's DWN. If the grantee learned the grant through a connection response or permission-grant discovery flow, it ****SHOULD**** query the grantor's DWN for Encryption Protocol records at protocol path `grantKey` with `recipient` equal to the grantee DID and tags for the known `grantId` and `protocol`. If the grantee is searching under a path-scoped grant for a key usable for a target protocol path, candidate `protocolPath` tag values include the grant's protocol path, each ancestor of the target path that is equal to or a descendant of the grant's protocol path, and the target path itself. For protocol-scoped grants, candidates also include `grantKey` records with no `protocolPath` tag.

A grantee ****MUST NOT**** rely only on the encrypted application record's `keyEncryption.keyId` when discovering `grantKey` records. A protocol-scoped or ancestor path-scoped `grantKey` can derive the descendant private key used by the encrypted record, so its own `keyId` can differ from the encrypted record's `keyEncryption.keyId`.

For each candidate `grantKey`, the grantee decrypts the record using the grantee's corresponding application protocol/path private key, verifies the plaintext according to [Grant Key](#grant-key), and indexes valid delivered keys by `(grantId, scope, keyId)`. To decrypt a target application record, the grantee selects a valid delivered key whose `scope` is equal to or an ancestor of the target protocol path, continues `protocolPath` derivation to the target path when needed, and uses the derived key only if its public key thumbprint matches the target `keyEncryption.keyId`.

#### Role Audience Lifecycle

For each role path used as an encrypted read audience, a DID authorized to create role records at that path creates an initial `audienceEpoch` record for the role audience before encrypted records are written to that audience. The DID retains the epoch private key and writes an `audienceKey` record for each active role holder.

When a record is readable by a role audience, the writer ****MUST**** select an accepted `audienceEpoch` for the computed `(protocol, contextId, role)` and wrap the record CEK to that epoch's `publicKeyJwk`. Writers ****SHOULD**** select the current audience epoch unless they are intentionally writing backfill or recovery records that target an earlier accepted epoch. Selecting the current epoch applies the latest audience membership boundary. Selecting an earlier epoch can preserve decryptability for holders that have not received a later epoch, but it can also make the record decryptable by holders of that earlier epoch and requires those older private keys to remain available.

A DWN accepting the encrypted write ****MUST**** verify that each `roleAudience` key-encryption entry's `protocol`, `role`, `epoch`, and `keyId` match an accepted `audienceEpoch` for the computed role audience. The selected epoch is part of the encryption binding; later accepted epochs do not invalidate records encrypted to earlier epochs.

To read a role-audience encrypted record, a role holder reads its `audienceKey` record, decrypts it with the role holder's application-protocol private key, verifies it against the matching `audienceEpoch`, and uses the delivered audience private key to unwrap record CEKs for that `(protocol, contextId, role, epoch, keyId)`.

Adding a role holder requires an `audienceKey` delivery for each epoch whose records the holder is intended to decrypt. If the recipient has not installed the application protocol or has no usable `$keyAgreement` declaration, delivery cannot complete and can be retried after the recipient becomes addressable.

An `audienceKey` delivery is missing when an active role holder is intended to decrypt records for an accepted audience epoch and no decryptable, valid `audienceKey` for `(protocol, contextId, role, epoch, keyId, recipient)` is available to that holder. Missing delivery can be detected during role assignment, epoch fan-out, recipient read/decryption failure, sync dependency-closure repair, or periodic audit. A retry writes a new immutable `audienceKey` delivery for the same tuple, encrypted to the recipient's currently resolvable application protocol/path public key. The retry ****MUST**** pass the same admission checks as any other `audienceKey` write. A successful retry is satisfied by any valid delivery for the tuple; older invalid or unreadable delivery attempts do not make the tuple satisfied.

Adding a role holder to an existing epoch gives that holder access to records encrypted to that epoch. To admit a role holder without granting access to records already encrypted to an existing epoch, an authorized DID creates a later audience epoch and delivers that epoch to the active role holders.

Removing a role holder requires a later audience epoch to exclude that holder from records encrypted to the later epoch. Records encrypted to older epochs remain decryptable by holders of the older audience private keys.

`audienceEpoch` records are append-only and can accumulate over the lifetime of a role audience. A DWN or sync implementation ****MUST**** retain accepted `audienceEpoch` records for as long as it retains encrypted records or `audienceKey` records that depend on those epochs. It ****MUST NOT**** archive, compact, or garbage-collect an accepted epoch in a way that makes retained records undecryptable or prevents verification of retained `audienceKey` deliveries. Local archival ****MAY**** move accepted epochs to colder storage only if normal dependency resolution can still retrieve them when needed for decryption, verification, sync repair, or audit.

Permission grantees decrypt records through protocol/path `grantKey` records. Role audience private keys remain tied to role membership and are delivered through `audienceKey` records.

Operationally, implementations that support multiple authorized DIDs for a role audience should keep those DIDs provisioned with the private keys needed to repair missing `audienceKey` deliveries for active role holders.

A proxy re-encryption delivery mode can be added as an extension that lets a DWN perform audience-key fan-out without learning the delivered key material; direct `audienceKey` delivery is the required mechanism in this version.

## Normative References

[[spec:RFC3394]]
~ [Advanced Encryption Standard (AES) Key Wrap Algorithm](https://www.rfc-editor.org/rfc/rfc3394) — Used for wrapping the Content Encryption Key (CEK) in the `X25519-HKDF-SHA256+A256KW` key-encryption algorithm.

[[spec:RFC5869]]
~ [HMAC-based Extract-and-Expand Key Derivation Function (HKDF)](https://www.rfc-editor.org/rfc/rfc5869) — Used for hierarchical encryption key derivation and KEK derivation.

[[spec:RFC7515]]
~ [JSON Web Signature (JWS)](https://www.rfc-editor.org/rfc/rfc7515) — Used for message authorization and attestation signatures.

[[spec:RFC7517]]
~ [JSON Web Key (JWK)](https://www.rfc-editor.org/rfc/rfc7517) — Used for representing cryptographic keys in encryption and signing.

[[spec:RFC7638]]
~ [JSON Web Key (JWK) Thumbprint](https://www.rfc-editor.org/rfc/rfc7638) — Used for stable key identifiers in `keyEncryption` entries.

[[spec:RFC7518]]
~ [JSON Web Algorithms (JWA)](https://www.rfc-editor.org/rfc/rfc7518) — Defines algorithm identifiers used for signing (EdDSA, ES256K, ES256) and AES Key Wrap.

[[spec:RFC7748]]
~ [Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748) — Defines the X25519 Diffie-Hellman function used for key agreement in DWN encryption.

[[spec:RFC8037]]
~ [CFRG Elliptic Curve Diffie-Hellman and Signatures in JSON Object Signing and Encryption](https://www.rfc-editor.org/rfc/rfc8037) — Defines OKP JWK members used for X25519 JWK thumbprints.

[[spec:NIST-SP-800-38A]]
~ [Recommendation for Block Cipher Modes of Operation](https://csrc.nist.gov/pubs/sp/800/38/a/final) — Defines Counter mode used by `A256CTR`.

[[spec:RFC3339]]
~ [Date and Time on the Internet: Timestamps](https://www.rfc-editor.org/rfc/rfc3339) — All timestamps in DWN messages use this format.

[IPLD CID Specification](https://github.com/multiformats/cid)
~ Content Identifiers used for message CIDs, Record IDs, Entry IDs, and data CIDs.

[DAG-CBOR Codec](https://github.com/ipld/specs/blob/master/block-layer/codecs/dag-cbor.md)
~ CBOR-based codec used for encoding message descriptors for CID computation.

[DAG-PB Codec](https://github.com/ipld/specs/blob/master/block-layer/codecs/dag-pb.md)
~ Protocol Buffers-based codec (UnixFS) used for computing data CIDs.

[DID Core (W3C)](https://www.w3.org/TR/did-core/)
~ Decentralized Identifiers specification. DWN uses DIDs for identity, authentication, and authorization.

[IANA Media Types](https://www.iana.org/assignments/media-types/media-types.xhtml)
~ Used for the `dataFormat` property in record descriptors.

[JSON Schema](https://json-schema.org/specification)
~ Used for message validation and protocol type/tag schema enforcement.

# dDNS Protocol Specification

> Version: 0.1.0-draft — Last updated: 2026-03-08

---

## 1. Overview

Every node is simultaneously a client (it resolves names), a registrar (it owns records), and a peer 
(it helps others resolve and register).

### 1.1 Goals

- **No single point of failure** — the network continues to operate as long as at least one node is reachable.
- **Conflict-free ownership** — quorum-based commits prevent two nodes from owning the same name+type record.
- **Eventual consistency** — all nodes converge to the same view of the record store.
- **Zero-config discovery** — nodes find each other via mDNS with no pre-configuration required.
- **Single transport** — all communication runs exclusively over QUIC.
- **Standard compatibility** — exposes a standard DNS wire format interface for drop-in resolver use.

### 1.2 Non-Goals

- Full DNSSEC support — cryptographic record signing is out of scope for v0.1.
- WAN or internet-scale operation — dDNS is designed for local subnets and private networks.
- Dynamic record types beyond A, AAAA, CNAME, TXT, SRV — extended types are planned for future versions.
- Recursive resolution of external names (e.g. google.com) — dDNS is authoritative only for its own zones.

---

## 2. Terminology

| Term             | Definition                                                                         |
|------------------|------------------------------------------------------------------------------------|
| **Node**         | Any host running the dDNS daemon                                                   |
| **Peer**         | A node known to the local node via discovery or PEER_LIST                          |
| **Peer Table**   | In-memory table of known peers and their last-seen timestamps                      |
| **Record**       | A DNS resource record: name, type, value, TTL, owner NodeID, vector clock          |
| **Record Store** | The distributed registry of all active records, replicated via gossip              |
| **Zone**         | A logical namespace scoping a set of records (e.g. `local.`, `prod.local.`)        |
| **Quorum**       | `⌊N/2⌋ + 1` peers, where N is the number of known peers                            |
| **Fan-out**      | Sending the same message to all known peers over individual QUIC streams           |
| **NodeID**       | A globally unique identifier for a node (UUID v4, generated on first start)        |
| **Owner**        | The NodeID that registered a record — the only node allowed to UPDATE or REVOKE it |
| **Vector Clock** | A logical clock used to establish causal ordering of record events                 |
| **TTL**          | Time-To-Live — how long a record is valid before it must be refreshed              |

---

## 3. Transport

### 3.1 QUIC

All dDNS messages are transmitted over **QUIC** (RFC 9000). QUIC provides:

- Reliable, ordered delivery per stream
- Stream multiplexing over a single UDP connection
- Built-in TLS 1.3 encryption
- Low-latency connection establishment (0-RTT on reconnect)

Each node listens on a configurable QUIC port (default: `6768`).

### 3.2 Streams

Each message exchange uses a dedicated QUIC stream:

| Stream type                | Used for                                          |
|----------------------------|---------------------------------------------------|
| Short-lived unidirectional | HEARTBEAT, COMMIT, REVOKE                         |
| Short-lived bidirectional  | HELLO, REGISTER, UPDATE, ACK/NACK, QUERY/RESPONSE |
| Long-lived bidirectional   | GOSSIP (persistent per peer pair)                 |

### 3.3 Fan-out

There is no broadcast or multicast in dDNS. When a node needs to notify all peers (e.g. REGISTER, COMMIT, REVOKE), it opens individual QUIC streams to each peer in its peer table and sends the message concurrently. This is referred to as **fan-out**.

### 3.4 Peer Discovery

Before any QUIC connection can be established, a node must learn the address of at least one peer. dDNS supports two discovery mechanisms:

#### mDNS (default)
- Nodes advertise themselves as `_ddns._udp.local` on startup.
- Nodes query `_ddns._udp.local` to find peers on the local subnet.
- mDNS is used exclusively as a **lookup mechanism** — no protocol messages are sent over mDNS.

#### Static Seeds (fallback)
- A list of known peer addresses can be provided via config or CLI flags.
- Used in environments where mDNS is unavailable (e.g. across VLANs).
- Seeds and mDNS-discovered peers are treated identically once connected.

### 3.5 Standard DNS Interface

In addition to the QUIC peer protocol, each node optionally exposes a **standard DNS interface** on port `5353` (configurable) using the DNS wire format (RFC 1035). This interface:

- Accepts standard DNS queries over UDP and TCP.
- Resolves names by querying the local record store and cache first, then fanning out to peers.
- Makes dDNS a drop-in resolver for any system via `/etc/resolv.conf`.

---

## 4. Message Format

### 4.1 Wire Encoding

All messages are encoded using **Protocol Buffers (proto3)**. Each QUIC stream carries exactly one message, prefixed with a 4-byte big-endian length header.

```
┌─────────────────────┬──────────────────────────────┐
│   Length (4 bytes)  │  Protobuf payload (N bytes)  │
└─────────────────────┴──────────────────────────────┘
```

### 4.2 Common Header

Every message includes a common header embedded in the protobuf payload:

```protobuf
message Header {
  string message_id = 1;  // UUID v4 — used for deduplication
  string node_id    = 2;  // sender's NodeID
  string msg_type   = 3;  // message type string (see §5)
  int64  timestamp  = 4;  // Lamport timestamp
  int64  sent_at    = 5;  // Unix nanoseconds (wall clock)
}
```

### 4.3 Deduplication

Each node maintains a short-lived cache of recently seen `message_id` values (TTL: 30s). Duplicate messages are silently dropped.

---

## 5. Message Types

### 5.1 HELLO

Sent when a node first connects to a peer. Initiates the peering relationship.

```protobuf
message Hello {
  Header          header    = 1;
  string          quic_addr = 2;  // sender's reachable QUIC address (host:port)
  repeated string zones     = 3;  // zones the sender participates in
  string          version   = 4;  // protocol version string
}
```

**Response:** `PEER_LIST`

---

### 5.2 PEER_LIST

Sent in response to `HELLO`. Contains the sender's known peer list.

```protobuf
message PeerList {
  Header          header = 1;
  repeated string peers  = 2;  // list of known peer addresses (host:port)
}
```

The receiver adds unknown peers to its peer table and initiates `HELLO` connections to them.

---

### 5.3 HEARTBEAT

Sent periodically (default: every 10s) to all peers to signal liveness.

```protobuf
message Heartbeat {
  Header header = 1;
}
```

A peer that has not sent a `HEARTBEAT` within `peer_eviction_ttl` (default: 30s) is removed from the peer table.

---

### 5.4 REGISTER

Sent via fan-out when a node wants to register a new DNS record. Peers have `register_wait` (default: 200ms) to respond with ACK or NACK.

```protobuf
message Register {
  Header header = 1;
  Record record = 2;  // the record to register (see §6)
}
```

**Response:** `ACK` or `NACK` from each peer.

A conflict occurs if a peer's record store already contains an active record with the same `name` + `type` owned by a different NodeID.

---

### 5.5 ACK

Sent by a peer to approve a `REGISTER` or `RENEW`. No conflict was detected.

```protobuf
message Ack {
  Header header     = 1;
  string message_id = 2;  // message_id of the REGISTER being approved
}
```

---

### 5.6 NACK

Sent by a peer to reject a `REGISTER` or `UPDATE`. A conflict was detected.

```protobuf
message Nack {
  Header header          = 1;
  string message_id      = 2;  // message_id of the REGISTER being rejected
  string reason          = 3;  // human-readable conflict description
  string conflict_node_id = 4; // NodeID of the conflicting record owner
}
```

Upon receiving a `NACK`, the requesting node must abandon the registration and either choose a different name or wait for the conflicting record to be revoked.

---

### 5.7 COMMIT

Sent via fan-out once a quorum of ACKs has been received. Finalizes the record in all peers' record stores.

```protobuf
message Commit {
  Header header = 1;
  Record record = 2;  // the finalized record (see §6)
}
```

---

### 5.8 UPDATE

Sent via fan-out by the **owner node** to modify an existing record's value or TTL. Only the NodeID that originally registered the record may send an UPDATE.

```protobuf
message Update {
  Header header = 1;
  Record record = 2;  // updated record — must have same name+type, same owner NodeID
}
```

Peers receiving an UPDATE from a non-owner NodeID MUST reject it with a `NACK`.
UPDATE also requires quorum ACKs before being committed.

---

### 5.9 REVOKE

Sent via fan-out by the **owner node** to delete a record. Only the NodeID that originally registered the record may send a REVOKE.

```protobuf
message Revoke {
  Header header    = 1;
  string name      = 2;  // record name
  string type      = 3;  // record type
  string node_id   = 4;  // must match record owner
  VectorClock clock = 5;
}
```

Peers receiving a REVOKE from a non-owner NodeID MUST ignore it.

---

### 5.10 QUERY

Sent via fan-out to resolve a name. Resolution is **eventually consistent** — no quorum required.

```protobuf
message Query {
  Header header = 1;
  string name   = 2;  // FQDN to resolve
  string type   = 3;  // record type to resolve (A, AAAA, CNAME, TXT, SRV)
}
```

**Response:** `RESPONSE` from the first peer that has a matching record.

---

### 5.11 RESPONSE

Sent by a peer in response to a `QUERY`.

```protobuf
message Response {
  Header          header  = 1;
  string          query_id = 2;  // message_id of the QUERY
  repeated Record records = 3;   // matching records (empty if not found)
}
```

The querying node caches received records locally using their TTL.

---

### 5.12 GOSSIP

Exchanged over a persistent bidirectional QUIC stream between peer pairs. Used to synchronize record stores incrementally.

```protobuf
message GossipDelta {
  Header          header  = 1;
  repeated Record updated = 2;  // new or updated records since last sync
  repeated string removed = 3;  // name+type keys of revoked/expired records
  VectorClock     clock   = 4;
}
```

Each node pushes its delta and pulls the peer's delta on every gossip cycle (default: every 5s).

---

## 6. Supporting Structures

```protobuf
message Record {
  string      name       = 1;  // FQDN (e.g. "api.local.")
  string      type       = 2;  // A | AAAA | CNAME | TXT | SRV
  string      value      = 3;  // record value (IP, hostname, text, etc.)
  int64       ttl        = 4;  // TTL in seconds
  string      node_id    = 5;  // owner NodeID
  int64       created_at = 6;  // Unix nanoseconds
  int64       expires_at = 7;  // Unix nanoseconds (created_at + ttl)
  VectorClock clock      = 8;
}

message VectorClock {
  map<string, int64> entries = 1;  // NodeID → logical time
}
```

### 6.1 SRV Record Value Format

SRV record values follow the format: `priority weight host:port`

```
10 20 api.local.:8080
```

---

## 7. Node State Machine

```
          ┌─────────────┐
  start   │             │
─────────►│Bootstrapping│
          │             │
          └──────┬──────┘
                 │ peer(s) found + HELLO exchanged
                 ▼
          ┌─────────────┐
          │             │◄─────────────────────────┐
          │   Active    │                          │
          │             │  quorum restored         │
          └──────┬──────┘                          │
                 │ quorum lost                     │
                 ▼                                 │
          ┌─────────────┐                          │
          │             │                          │
          │  Degraded   │──────────────────────────┘
          │             │
          └──────┬──────┘
                 │ all peers lost
                 ▼
          ┌─────────────┐
          │             │
          │  Isolated   │  (local resolution only, no new registrations)
          │             │
          └─────────────┘
```

| State             | Description                                                               |
|-------------------|---------------------------------------------------------------------------|
| **Bootstrapping** | Node has started, attempting peer discovery via mDNS or seeds             |
| **Active**        | Quorum is available, full protocol operation                              |
| **Degraded**      | Some peers lost, below quorum — reads allowed, writes stalled             |
| **Isolated**      | No peers reachable — resolves from local cache only, no new registrations |

---

## 8. Conflict Resolution

When two nodes attempt to register the same `name` + `type`, conflicts are resolved deterministically:

1. **Vector clocks** are compared — the causally older registration wins.
2. If vector clocks are concurrent (neither dominates), **Lamport timestamp** is used — lower timestamp wins.
3. If timestamps are equal, **NodeID lexicographic order** is the final tiebreaker — lower NodeID wins.

During gossip reconciliation after a partition heals, the losing node's record is evicted from all stores. The losing node receives a synthetic `NACK` and may attempt re-registration under a different name.

### 8.1 Ownership Enforcement

- Only the **owner NodeID** of a record may send `UPDATE` or `REVOKE` for that record.
- Peers receiving an `UPDATE` or `REVOKE` from a non-owner NodeID MUST reject it silently.
- Ownership is transferred only via explicit `REVOKE` followed by a new `REGISTER` from the new owner.

---

## 9. Zones

Records are scoped into **zones** — logical namespaces that nodes opt into via configuration.

### 9.1 Zone Rules

- A node only stores, gossips, and resolves records for zones it is configured to participate in.
- Zone membership is advertised in `HELLO` messages.
- Peers only send `GOSSIP` deltas containing records from mutually shared zones.

### 9.2 Default Zone

The `local.` zone is the default zone. All nodes participate in it unless explicitly excluded.

### 9.3 Zone Naming

Zones must be valid DNS labels ending with a dot:
```
local.
prod.local.
dev.local.
corp.internal.
```

---

## 10. Resolution Cache

Each node maintains a local **resolution cache** to avoid redundant network queries:

- Cache entries are keyed by `name` + `type`.
- Each entry expires after its record's TTL.
- The cache is checked before fanning out a `QUERY` to peers.
- Cache is pre-warmed during gossip sync — records received via `GOSSIP` are also cached.
- Maximum cache size is configurable (default: 10,000 entries, LRU eviction).

---

## 11. Security

### 11.1 Encryption
All traffic is encrypted via **TLS 1.3**, provided natively by QUIC.

### 11.2 Authentication
Nodes authenticate each other using **mutual TLS (mTLS)**:
- Each node generates a self-signed certificate on first start.
- A shared CA certificate (distributed out-of-band) is used to validate peers.
- Nodes with untrusted certificates are rejected at the QUIC handshake level.

### 11.3 Record Integrity
- Record ownership is enforced at the protocol level via NodeID matching (§8.1).
- Future versions will add cryptographic record signing (DNSSEC-style).

### 11.4 Threat Model (v0.1 scope)
| Threat                               | Status                               |
|--------------------------------------|--------------------------------------|
| Eavesdropping                        | ✅ Prevented by TLS 1.3               |
| Unauthorized peers                   | ✅ Prevented by mTLS                  |
| Record hijacking by unknown nodes    | ✅ Prevented by ownership enforcement |
| Compromised peer lying about records | ⚠️ Not in scope for v0.1             |
| Denial of service                    | ⚠️ Not in scope for v0.1             |
| Record spoofing (cryptographic)      | ⚠️ Planned for v0.2 (record signing) |

---

## 12. Configuration Reference

| Parameter            | Default      | Description                                 |
|----------------------|--------------|---------------------------------------------|
| `node_id`            | auto         | UUID v4, auto-generated on first start      |
| `quic_port`          | `6768`       | QUIC listening port                         |
| `dns_port`           | `5353`       | Standard DNS interface port                 |
| `mdns_enabled`       | `true`       | Enable mDNS peer discovery                  |
| `mdns_service`       | `_ddns._udp` | mDNS service name                           |
| `seeds`              | `[]`         | Static seed peer addresses (host:port)      |
| `zones`              | `["local."]` | Zones this node participates in             |
| `default_ttl`        | `300s`       | Default record TTL                          |
| `heartbeat_interval` | `10s`        | How often to send HEARTBEAT                 |
| `peer_eviction_ttl`  | `30s`        | Time before an unresponsive peer is evicted |
| `quorum_timeout`     | `500ms`      | Max time to wait for quorum ACKs            |
| `register_wait`      | `200ms`      | Window for peers to object to a REGISTER    |
| `gossip_interval`    | `5s`         | How often to run a gossip sync cycle        |
| `cache_size`         | `10000`      | Max resolution cache entries (LRU)          |

---

## 13. Versioning & Compatibility

- The protocol version is included in every `HELLO` message.
- Nodes running incompatible versions log a warning and refuse to peer.
- Minor version bumps (0.x → 0.y) may introduce new optional fields — older nodes ignore unknown fields (protobuf forward compatibility).
- Major version bumps require explicit operator intervention.

---

## 14. Differences from Standard DNS

| Feature                 | Standard DNS                              | dDNS                                  |
|-------------------------|-------------------------------------------|---------------------------------------|
| Authority               | Hierarchical (root → TLD → authoritative) | Flat, peer-to-peer                    |
| Registration            | Via registrar + zone file                 | Via REGISTER message + quorum         |
| Consistency             | Eventual (TTL + cache)                    | Eventual for reads, strong for writes |
| Transport               | UDP/TCP port 53                           | QUIC port 6768 (+ DNS wire on 5353)   |
| Security                | DNSSEC (optional, complex)                | mTLS + ownership enforcement          |
| Scope                   | Global                                    | Local subnet / private network        |
| Single point of failure | Yes (resolver)                            | No                                    |
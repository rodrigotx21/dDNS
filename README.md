# dDNS — Decentralized DNS

> Distributed name resolution using QUIC, gossip propagation, and quorum-based conflict resolution.

[![Go Version](https://img.shields.io/badge/go-1.22+-blue.svg)](https://golang.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)
[![Status](https://img.shields.io/badge/status-experimental-orange.svg)]()

---

## What is dDNS?

Traditional DNS relies on a hierarchy of centralized resolvers — a system vulnerable to censorship, outages, and single points of failure. **dDNS** removes that dependency entirely.

Every node running the dDNS daemon is simultaneously a client (it resolves names), a registrar (it owns records), and a peer (it helps others resolve and register). Nodes discover each other via **mDNS** (with static seed peers as fallback), coordinate exclusively over **QUIC streams**, and reach consensus on record ownership through a lightweight quorum protocol.

There is no root server. There is no central resolver. There is no single point of failure.

```
  [Node A] ←──gossip──→ [Node B]
     ↑                      ↑
   gossip                 gossip
     ↓                      ↓
  [Node C] ←──gossip──→ [Node D]
```

---

## How It Works

### Record Registration Flow

```
Client                    Peers (quorum)
  |                             |
  |--- REGISTER (fan-out) ----->|  "I want to own api.local A 192.168.1.10"
  |    [wait T=200ms]           |  peers check for conflicts
  |<-- ACK / NACK --------------|  quorum needed to proceed
  |                             |
  |--- COMMIT (fan-out) ------->|  record is finalized
  |<-- CONFIRM -----------------|
```

### Name Resolution Flow

```
Client                    Peers
  |                             |
  |--- QUERY (fan-out) -------->|  "What is api.local?"
  |<-- RESPONSE (first/best) --|  first valid response wins
```

Resolution is **read-only and eventually consistent** — no quorum needed, just ask any peer. Results are cached locally with per-record TTLs.

### Consistency Model

- **Gossip protocol** keeps record stores eventually consistent across all nodes.
- **Quorum writes** (`⌊N/2⌋ + 1` peers) ensure strong consistency on record registration and updates.
- **Lamport timestamps + NodeID** are used as deterministic tiebreakers for conflict resolution.
- **Record ownership** — only the node that registered a record can update or revoke it.
- **Graceful degradation** — a lone node can still register and resolve records locally.

### Transport

Everything runs over **QUIC** — a single, unified transport layer providing reliable streams, multiplexing, and TLS 1.3 out of the box.

Peer discovery uses **mDNS** as a lookup mechanism to find peers on the local subnet without any pre-configuration. Static seed peers can be configured as a fallback for non-multicast environments.

> **There is no broadcast.** Messages that need to reach all peers are sent as individual QUIC unicast streams in a fan-out pattern.

---

## Supported Record Types

| Type    | Description                    |
|---------|--------------------------------|
| `A`     | IPv4 address                   |
| `AAAA`  | IPv6 address                   |
| `CNAME` | Canonical name alias           |
| `TXT`   | Arbitrary text metadata        |
| `SRV`   | Service location (host + port) |

---

## Protocol Messages

| Message     | Direction           | Purpose                          |
|-------------|---------------------|----------------------------------|
| `HELLO`     | Unicast             | Peer handshake on connection     |
| `PEER_LIST` | Unicast             | Share known peers                |
| `HEARTBEAT` | Unicast (all peers) | Keep peer table alive            |
| `REGISTER`  | Fan-out             | Claim ownership of a name + type |
| `ACK`       | Unicast             | Approve a registration           |
| `NACK`      | Unicast             | Reject a registration (conflict) |
| `COMMIT`    | Fan-out             | Finalize a record                |
| `UPDATE`    | Fan-out             | Modify an owned record           |
| `REVOKE`    | Fan-out             | Delete an owned record           |
| `QUERY`     | Fan-out             | Resolve a name                   |
| `RESPONSE`  | Unicast             | Answer to a QUERY                |
| `GOSSIP`    | Unicast             | Incremental record store sync    |

---

## Zones

Records are scoped into **zones** — logical namespaces that nodes opt into:

| Zone          | Description                             |
|---------------|-----------------------------------------|
| `local.`      | Default zone, all nodes participate     |
| `prod.local.` | Scoped zone, configured subset of nodes |
| `dev.local.`  | Scoped zone, configured subset of nodes |

Nodes only gossip and resolve records for zones they are configured to participate in.

---

## Standard DNS Compatibility

dDNS exposes a **standard DNS interface** on port `5353`, speaking the standard DNS wire format (RFC 1035). This makes dDNS a drop-in resolver for any system:

```bash
# /etc/resolv.conf
nameserver 127.0.0.1
```

Any application that performs normal DNS lookups will transparently use the dDNS network — no changes required.

---

## Project Structure

```
dDNS/
├── cmd/ddns/             # CLI entrypoint (Cobra)
├── internal/
│   ├── node/             # Node lifecycle and state machine
│   ├── discovery/        # mDNS + seed peer discovery, peer table
│   ├── transport/        # QUIC listener/dialer (sole transport)
│   ├── protocol/         # Message types, encoding, dispatch
│   ├── records/          # Record store and zone manager
│   ├── registration/     # REGISTER → COMMIT flow and quorum
│   ├── resolver/         # QUERY → RESPONSE handler and cache
│   ├── gossip/           # Epidemic broadcast and record store sync
│   └── clock/            # Lamport timestamps
├── pkg/dnsutil/          # DNS name validation and FQDN helpers
├── proto/                # Protobuf message definitions
├── config/               # Default configuration
└── docs/                 # Protocol specification
```

---

## Getting Started

### Prerequisites

- Go 1.22+
- A subnet with mDNS support (or at least one known seed peer)

### Build

```bash
git clone https://github.com/rodrigotx21/dDNS.git
cd dDNS
make build
```

### Run

Start a node:

```bash
./ddns start --zone local. --config ./config/default.yaml
```

Start a node with explicit seed peers (no mDNS):

```bash
./ddns start --zone local. --seeds 10.0.0.1:6768,10.0.0.2:6768
```

Register a record:

```bash
./ddns register api.local A 192.168.1.10 --ttl 300
```

Resolve a name:

```bash
./ddns resolve api.local
```

List all records in the local zone:

```bash
./ddns records
```

List connected peers:

```bash
./ddns peers
```

### Configuration

```yaml
# config/default.yaml
node_id: ""                  # auto-generated if empty
quic_port: 6768
dns_port: 5353               # standard DNS interface
mdns_enabled: true
mdns_service: "_ddns._udp"
seeds: []                    # e.g. ["10.0.0.1:6768", "10.0.0.2:6768"]
zones:
  - "local."
default_ttl: "300s"
heartbeat_interval: "10s"
peer_eviction_ttl: "30s"
quorum_timeout: "500ms"
register_wait: "200ms"
gossip_interval: "5s"
cache_size: 10000
```

---

## Roadmap

- [x] Protocol design
- [x] Project structure
- [ ] mDNS peer discovery
- [ ] Static seed peer connector
- [ ] QUIC transport layer
- [ ] Record store and zone manager
- [ ] REGISTER → COMMIT flow and quorum
- [ ] QUERY → RESPONSE resolver
- [ ] Local resolution cache (TTL-based)
- [ ] Gossip-based record store sync
- [ ] Standard DNS wire format interface (port 5353)
- [ ] CLI (`start`, `register`, `resolve`, `records`, `peers`)
- [ ] Metrics endpoint (Prometheus)
- [ ] Mutual TLS between peers

---

## Design Decisions

**Why not a blockchain?** Blockchains solve decentralized ownership but at the cost of massive overhead, latency, and complexity. dDNS uses quorum-based consensus and gossip — orders of magnitude simpler and faster for a local network use case.

**Why QUIC only?** QUIC provides reliable streams, multiplexing, and TLS 1.3 natively over UDP. A hybrid UDP+QUIC approach would mean two transport stacks for no additional benefit. Fan-out over QUIC replaces broadcast cleanly.

**Why mDNS for peer discovery?** mDNS is the industry-standard zero-config discovery mechanism for local networks. It acts purely as a lookup layer — all protocol messages flow over QUIC.

**Why eventual consistency for reads?** DNS has always been eventually consistent by design (TTLs, caching). Quorum is only required for writes (REGISTER, UPDATE, REVOKE) — the strong-consistency gate that prevents conflicting ownership.

**Why record ownership?** Allowing any node to update any record leads to a coordination nightmare. Tying updates and revocations to the registering NodeID gives a clear, conflict-free ownership model without a central authority.

---

## Contributing

This project is in early design/implementation phase. Contributions, feedback, and protocol critiques are very welcome — open an issue to start the conversation.

---

## License

[MIT](./LICENSE)
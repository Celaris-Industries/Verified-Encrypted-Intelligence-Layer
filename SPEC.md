# VEIL Protocol Technical Specification
 
**Version**: 0.1.0-draft
**Date**: December 2026
**Author**: Cullen Kuester, Kuester-Kamara Investment LLC
**Status**: Initial specification
 
---
 
## 1. Introduction
 
### 1.1 Purpose
 
VEIL (Verified Encrypted Intelligence Layer) is a protocol for sovereign data federation across independent nodes operating in low-trust, low-bandwidth, and intermittently connected environments. It enables coordinated intelligence and operations without centralized data aggregation.
 
### 1.2 Scope
 
This specification defines:
 
- The Sovereign Ontology Engine (SOE) data model and schema graph format
- The Federation Membrane policy language and projection mechanics
- The Zero-Knowledge Proof (ZKP) layer, including proof circuit definitions and verification procedures
- The Mesh Sync Protocol, including CRDT type specifications, delta encoding, and the sync handshake
- The VEIL Manifest format and node identity model
- Transport layer requirements and adapter interfaces
 
### 1.3 Terminology
 
| Term | Definition |
|---|---|
| **Node** | An independent VEIL participant: a family, organization, unit, or autonomous system. Each node runs its own SOE and maintains full data sovereignty. |
| **Ontology** | A node's self-defined schema graph of entity classes, properties, and typed relationships. |
| **Entity Class** | A named, namespaced type definition within a node's ontology (e.g., `node-alpha:Vehicle`). |
| **Projection** | A transformed, reduced view of a node's ontology published outward through the Federation Membrane. Projections are derived through one-way functions and cannot be reversed to recover source data. |
| **VEIL Manifest** | A signed document published by a node declaring its projections, supported query types, and public verification key. |
| **Membrane** | The policy engine controlling what ontology information crosses a node's boundary and with whom. |
| **Proof Circuit** | A mathematical definition of a statement type that can be proven in zero knowledge (e.g., proximity check, capability match). |
| **Sync Vector** | A per-node logical clock tracking the last known state exchanged with each peer. |
| **Alliance** | A named group of nodes that have agreed to federate under a shared set of membrane policies. |
 
### 1.4 Design Principles
 
1. **Sovereignty by default.** No data leaves a node unless the node's owner has configured an explicit policy permitting it. The absence of a policy is a deny.
2. **Prove, don't reveal.** Where coordination requires knowledge of another node's state, zero-knowledge proofs provide verified answers without exposing underlying data.
3. **Mesh-native.** The protocol assumes intermittent, low-bandwidth links as the baseline, not an exception. Full functionality is maintained on a single LoRa channel.
4. **No central authority.** No node, server, or coordinator has a privileged role. Conflict resolution is deterministic and mathematical (CRDTs), not hierarchical.
5. **Schema independence.** Nodes define their own entity classes. Federation happens at the ontology level through explicit mappings, not through imposed standardization.
 
---
 
## 2. Node Identity and Trust
 
### 2.1 Node Identity
 
Each VEIL node is identified by a **Node ID**, a 256-bit identifier derived from the node's public key:
 
```
NodeID = SHA-256(Ed25519_PublicKey)
```
 
The Node ID is permanent for the lifetime of the key pair. Key rotation generates a new Node ID, with the old key signing a rotation certificate pointing to the new one.
 
### 2.2 Key Hierarchy
 
Each node maintains:
 
- **Identity Key** (Ed25519): Long-lived key pair for node identification and manifest signing.
- **Federation Key** (X25519): Key pair for establishing encrypted channels with peer nodes.
- **Proof Key** (BLS12-381 or Ristretto): Key pair used in ZKP generation and verification. The key type depends on the proof system in use (BLS12-381 for zk-SNARKs, Ristretto for Bulletproofs).
 
### 2.3 Trust Establishment
 
Trust between nodes is established through **Alliance Enrollment**:
 
1. An alliance defines a genesis manifest signed by its founding nodes.
2. New nodes are admitted by a threshold signature from existing members (configurable: majority, supermajority, or unanimous).
3. Each admitted node receives the alliance's shared parameters (proof system configuration, default federation policy template, CRDT schema for alliance-wide state).
4. Nodes may belong to multiple alliances simultaneously, with separate membrane policies per alliance.
 
Trust is not transitive by default. Node A trusting Node B, and Node B trusting Node C, does not mean Node A trusts Node C unless A's membrane policy explicitly includes C or C's alliance.
 
### 2.4 Node Revocation
 
A node is revoked from an alliance by threshold signature of remaining members. Revocation is propagated as a signed revocation certificate distributed through the mesh sync protocol. Revoked nodes are excluded from future sync handshakes, and their contributions to shared CRDT state are frozen at their last-known values.
 
---
 
## 3. Sovereign Ontology Engine (SOE)
 
### 3.1 Schema Graph
 
The SOE stores a node's ontology as a directed labeled graph where:
 
- **Vertices** are Entity Classes
- **Edges** are typed relationships between Entity Classes
- **Properties** are key-value definitions attached to vertices
 
The graph is serialized as a JSON-LD document conforming to the VEIL ontology vocabulary (`https://veil-protocol.org/v1`).
 
### 3.2 Entity Class Definition
 
```jsonld
{
  "@context": "https://veil-protocol.org/v1",
  "@type": "veil:EntityClass",
  "@id": "<namespace>:<ClassName>",
  "veil:namespace": "<namespace>",
  "veil:version": "<semver>",
  "veil:properties": [
    {
      "veil:name": "<property_name>",
      "veil:type": "<type>",
      "veil:required": true|false,
      "veil:indexed": true|false,
      "veil:crdt_type": "<crdt_type>"
    }
  ],
  "veil:relationships": [
    {
      "veil:name": "<relationship_name>",
      "veil:target": "<namespace>:<TargetClass>",
      "veil:cardinality": "one|many",
      "veil:direction": "outbound|inbound|bidirectional"
    }
  ]
}
```
 
### 3.3 Supported Property Types
 
| Type | Description | CRDT Default |
|---|---|---|
| `string` | UTF-8 text | LWW-Register |
| `integer` | 64-bit signed integer | LWW-Register |
| `float` | 64-bit IEEE 754 | LWW-Register |
| `boolean` | True/false | LWW-Register |
| `enum` | Constrained string from defined values | LWW-Register |
| `coordinates` | WGS84 lat/lon with optional altitude | LWW-Register |
| `timestamp` | ISO 8601 with timezone | LWW-Register |
| `percentage` | Float constrained to 0.0-1.0 | LWW-Register |
| `counter` | Monotonically increasing integer | G-Counter |
| `set` | Unordered collection of values | OR-Set |
| `link` | Reference to another entity instance | LWW-Register |
| `blob` | Arbitrary binary data (hash-referenced) | LWW-Register |
 
### 3.4 Entity Instances
 
Entity instances conform to their class definition and are stored locally. Each instance has:
 
- **Instance ID**: UUID v7 (time-ordered) scoped to the creating node
- **Class reference**: The Entity Class it instantiates
- **Property values**: Typed values conforming to the class definition
- **Created timestamp**: Node-local UTC timestamp
- **Modified timestamp**: Node-local UTC timestamp (updated on any property change)
- **CRDT metadata**: Per-property vector clocks and merge state
 
### 3.5 Ontology Versioning
 
Entity Class definitions are versioned using semantic versioning. Changes follow these rules:
 
- **Patch** (0.0.x): Documentation or metadata changes only. No data impact.
- **Minor** (0.x.0): Additive changes (new optional properties, new relationships). Backward compatible. Existing instances remain valid.
- **Major** (x.0.0): Breaking changes (removed properties, type changes, new required properties). Requires migration of existing instances.
 
Nodes are not required to update their ontology when a peer updates theirs. Ontology mappings (Section 4.3) handle cross-version and cross-node differences.
 
---
 
## 4. Federation Membrane
 
### 4.1 Policy Structure
 
A Federation Policy defines what a node shares with a specific audience (an alliance, a named set of nodes, or a single peer). Policies are evaluated in order; the first matching rule applies.
 
```yaml
federation_policy:
  id: "<uuid>"
  name: "<human_readable_name>"
  version: "<semver>"
  audience:
    type: "alliance|group|node"
    id: "<audience_id>"
 
  default_action: "block"  # block | expose
 
  rules:
    - entity_class: "<namespace>:<ClassName>"
      action: "expose|block|aggregate"
      properties:
        - name: "<property_name>"
          action: "expose|withhold|transform|aggregate"
          transform: "<transform_function>"  # Required if action is "transform"
          aggregate: "<aggregate_function>"   # Required if action is "aggregate"
 
  zkp_queries:
    - circuit: "<circuit_id>"
      enabled: true|false
      parameters:
        # Circuit-specific parameter constraints
```
 
### 4.2 Transform Functions
 
Transform functions are one-way operations applied to property values before they leave the node. They reduce precision or generalize data such that the original value cannot be recovered.
 
| Function | Input | Output | Description |
|---|---|---|---|
| `zone_quantize` | Coordinates | Quadrant string (NW/NE/SW/SE) relative to a defined center point | Reduces GPS precision to quadrant |
| `grid_snap` | Coordinates | Coordinates snapped to nearest grid intersection | Reduces to configurable grid (1km, 5km, 10km) |
| `time_bucket` | Timestamp | Timestamp rounded to nearest bucket (hour, 4-hour, day) | Reduces temporal precision |
| `range_bucket` | Number | Named range ("low", "medium", "high") | Maps numeric values to categorical ranges |
| `hash_pseudonym` | String | Deterministic pseudonym | Replaces identifiers with consistent but irreversible aliases |
| `callsign_alias` | String | Mapped callsign | Maps real names to operational callsigns |
| `boolean_reduce` | Any | Boolean | Converts any value to exists/not-exists |
| `noise_add` | Number | Number with calibrated noise | Adds differential privacy noise (Laplace mechanism) |
 
Custom transform functions may be defined by nodes, provided they satisfy the **irreversibility requirement**: given the output and the transform function definition, the input cannot be recovered with probability greater than random chance for the input domain.
 
### 4.3 Ontology Mappings
 
When nodes use different ontology definitions for conceptually similar entities, explicit mappings allow federated queries to work across schemas.
 
```yaml
ontology_mapping:
  source: "node-alpha:Vehicle"
  target: "node-bravo:Transport"
  property_mappings:
    - source: "callsign"
      target: "designator"
      transform: null  # Direct mapping
    - source: "fuel_status"
      target: "fuel_pct"
      transform: "scale_100"  # node-alpha uses 0-1, node-bravo uses 0-100
    - source: "type"
      target: "category"
      value_mappings:
        "truck": "heavy"
        "sedan": "light"
        "SUV": "medium"
        "trailer": "cargo"
```
 
Mappings are bidirectional by default but can be declared as one-way. A node publishes its mappings in its VEIL Manifest so peers know how to translate queries.
 
### 4.4 VEIL Manifest
 
The manifest is the public interface of a VEIL node. It is signed by the node's Identity Key and distributed through the mesh sync protocol.
 
```jsonld
{
  "@context": "https://veil-protocol.org/v1",
  "@type": "veil:Manifest",
  "veil:node_id": "<node_id>",
  "veil:version": "<manifest_version>",
  "veil:timestamp": "<iso8601>",
  "veil:identity_key": "<ed25519_public_key>",
  "veil:federation_key": "<x25519_public_key>",
  "veil:proof_key": "<proof_public_key>",
  "veil:proof_system": "bulletproofs|groth16",
  "veil:alliances": ["<alliance_id>"],
  "veil:projections": [
    {
      "veil:entity_class": "<projected_class_definition>",
      "veil:supported_queries": ["<circuit_id>"],
      "veil:ontology_mappings": ["<mapping_definitions>"]
    }
  ],
  "veil:sync": {
    "veil:crdt_schema_hash": "<hash>",
    "veil:supported_transports": ["lora", "manet", "starlink", "hf"],
    "veil:max_delta_size": 4096,
    "veil:compression": "zstd"
  },
  "veil:signature": "<ed25519_signature>"
}
```
 
---
 
## 5. Zero-Knowledge Proof Layer
 
### 5.1 Overview
 
The ZKP layer enables a node to prove statements about its sovereign data to a querying peer without revealing the data itself. All proofs are non-interactive (the prover generates the proof without back-and-forth communication with the verifier).
 
### 5.2 Proof Systems
 
VEIL supports two proof systems. Nodes declare their supported system in their VEIL Manifest. Cross-system queries require a relay node that supports both.
 
**Bulletproofs (default for field nodes)**
 
- No trusted setup ceremony required
- Proof size: ~1-2 KB
- Proving time: suitable for RPi 5 class hardware
- Verification time: moderate
- Library: `bulletproofs` (Rust/dalek-cryptography)
 
**Groth16 zk-SNARKs (optional for HQ nodes)**
 
- Requires one-time trusted setup per circuit (generated at alliance enrollment)
- Proof size: ~200 bytes (constant regardless of circuit complexity)
- Proving time: requires more compute (server-class hardware)
- Verification time: very fast (3 pairing checks)
- Library: `bellman` or `arkworks` (Rust)
 
### 5.3 Standard Proof Circuits
 
Each circuit defines a statement type that can be proven. Circuits are identified by a canonical ID and versioned independently.
 
#### 5.3.1 Proximity Circuit (`veil:circuit:proximity:v1`)
 
**Statement**: "This node has at least one entity of class C within distance D of coordinates P."
 
**Public inputs** (known to verifier):
- Entity class identifier (projected)
- Query coordinates (lat, lon)
- Maximum distance threshold (meters)
 
**Private inputs** (known only to prover):
- Actual entity coordinates
- Entity instance metadata sufficient to prove class membership
 
**Constraint system**:
1. Entity is a valid instance of the declared class (Merkle proof against local ontology root)
2. Haversine distance between actual coordinates and query coordinates is less than or equal to threshold
3. Entity satisfies any additional filter predicates specified in the query
 
#### 5.3.2 Capability Circuit (`veil:circuit:capability:v1`)
 
**Statement**: "This node has at least one entity matching capability predicate P."
 
**Public inputs**:
- Capability predicate (a boolean expression over projected properties)
 
**Private inputs**:
- Entity instance(s) satisfying the predicate
- Ontology membership proofs
 
**Constraint system**:
1. At least one entity exists satisfying all predicate clauses
2. Entity is valid (ontology membership proof)
3. Entity status indicates availability (not deployed, not offline, not maintenance)
 
#### 5.3.3 Quantity Circuit (`veil:circuit:quantity:v1`)
 
**Statement**: "This node has at least N entities of class C matching filter F."
 
**Public inputs**:
- Entity class identifier
- Minimum quantity N
- Filter predicate F
 
**Private inputs**:
- N or more entity instances
- Ontology membership proofs per instance
 
**Constraint system**:
1. Each provided entity is a valid, distinct instance (no double-counting)
2. Each entity satisfies filter F
3. Count of valid entities >= N
 
#### 5.3.4 Timeline Circuit (`veil:circuit:timeline:v1`)
 
**Statement**: "This node can have an entity of class C at coordinates P by time T."
 
**Public inputs**:
- Entity class identifier
- Target coordinates
- Target timestamp
 
**Private inputs**:
- Entity current coordinates
- Entity movement capability (speed profile)
- Current timestamp
 
**Constraint system**:
1. Entity exists and is available
2. Travel time from current coordinates to target coordinates, given movement capability, is less than or equal to (target timestamp - current timestamp)
3. Movement capability is consistent with entity class definition
 
#### 5.3.5 Status Circuit (`veil:circuit:status:v1`)
 
**Statement**: "A known shared entity E is currently in state S."
 
**Public inputs**:
- Shared entity identifier (from a projection)
- Queried state value
 
**Private inputs**:
- Current local state of entity
- State transition log (to prove recency)
 
**Constraint system**:
1. Entity exists locally and matches the shared identifier
2. Current state matches (or does not match) queried state
3. State timestamp is within acceptable recency window
 
### 5.4 Query Protocol
 
```
Verifier                                         Prover
   |                                                |
   |  QueryRequest                                  |
   |  { circuit_id, public_inputs, nonce }          |
   |----------------------------------------------->|
   |                                                |
   |                       [Prover evaluates locally]
   |                       [Generates proof]         |
   |                                                |
   |  QueryResponse                                 |
   |  { result: true|false, proof, timestamp }      |
   |<-----------------------------------------------|
   |                                                |
   |  [Verifier checks proof against public inputs] |
   |  [Verifier checks timestamp recency]           |
   |  [Verifier checks prover's proof key vs manifest]
```
 
The nonce prevents replay attacks: each query-response pair is unique.
 
### 5.5 Proof Caching and Expiration
 
Proofs have a **validity window** defined by the prover's membrane policy (default: 5 minutes). Within this window, the proof may be re-verified without a new query. After expiration, a new query is required. This prevents stale proofs from being used to infer data changes (e.g., "the proof expired and wasn't renewed, so the asset must have moved").
 
---
 
## 6. Mesh Sync Protocol
 
### 6.1 State Model
 
Each node maintains:
 
- **Local State**: The node's sovereign ontology, entity instances, and full-fidelity data. Never transmitted.
- **Projected State**: The derived state generated by the Federation Membrane. Transmitted to authorized peers.
- **Peer State**: The projected states received from peers, stored as CRDT replicas.
- **Sync Vector**: A vector clock with one entry per known peer, tracking the last sync point with each.
 
### 6.2 CRDT Specifications
 
#### 6.2.1 G-Counter (Grow-Only Counter)
 
```
State: Map<NodeID, Integer>
Increment(node): state[node] += 1
Query(): sum(state.values())
Merge(a, b): for each node: max(a[node], b[node])
```
 
Used for: supply counts, event counters, checkpoint completions.
 
#### 6.2.2 LWW-Register (Last-Writer-Wins Register)
 
```
State: { value: T, timestamp: HLC }
Update(value, timestamp): if timestamp > state.timestamp: state = { value, timestamp }
Query(): state.value
Merge(a, b): if a.timestamp > b.timestamp: a else b
```
 
Timestamps use Hybrid Logical Clocks (HLC) to maintain causal ordering even with clock skew between nodes.
 
Used for: status fields, locations, single-value properties.
 
#### 6.2.3 OR-Set (Observed-Remove Set)
 
```
State: Map<Element, Set<{tag: UUID, deleted: Boolean}>>
Add(element): state[element].add({tag: new_uuid(), deleted: false})
Remove(element): for each entry in state[element]: entry.deleted = true
Query(): { element for element in state if any(not entry.deleted for entry in state[element]) }
Merge(a, b): union of all entries, per-entry merge by tag (deleted=true wins for same tag)
```
 
Used for: team rosters, active asset lists, alert subscriptions.
 
#### 6.2.4 MV-Register (Multi-Value Register)
 
```
State: Set<{ value: T, vector_clock: VC }>
Update(value, vc): remove all entries dominated by vc; add { value, vc }
Query(): set of all current values (concurrent writes preserved)
Merge(a, b): keep entries from both that are not dominated by any entry in the other
```
 
Used for: mission orders, situational assessments, fields where conflicting updates must be surfaced to a human.
 
### 6.3 Delta Encoding
 
Full CRDT state is never transmitted after initial sync. Only **deltas** (changes since the last sync point) are exchanged.
 
Deltas are encoded as:
 
```
Delta {
  source_node: NodeID
  sequence: uint64          # Monotonic per-source sequence number
  operations: [
    {
      entity_class: string
      instance_id: UUID
      property: string
      crdt_op: <type-specific operation>
      hlc_timestamp: HLC
    }
  ]
  compressed_size: uint32
  compression: "zstd"
}
```
 
Deltas are compressed with Zstandard (zstd) using a pre-shared dictionary derived from the alliance's ontology schema. This achieves high compression ratios because the field names and enum values are known in advance.
 
### 6.4 Sync Handshake (Detailed)
 
```
Phase 1: Discovery
  Node A -> Node B: HELLO { node_id, manifest_hash, sync_vector_hash }
  Node B -> Node A: HELLO { node_id, manifest_hash, sync_vector_hash }
 
  If manifest_hash differs:
    Exchange full manifests (triggers projection recalculation)
  If sync_vector_hash matches:
    SKIP to Phase 4 (no changes to exchange)
 
Phase 2: Delta Exchange
  Node A -> Node B: DELTA_REQ { sync_vector_A }
  Node B -> Node A: DELTA_RESP { deltas_since(sync_vector_A), filtered_by(membrane_policy_for_A) }
  Node B -> Node A: DELTA_REQ { sync_vector_B }
  Node A -> Node B: DELTA_RESP { deltas_since(sync_vector_B), filtered_by(membrane_policy_for_B) }
 
Phase 3: Merge
  Both nodes independently:
    Apply received deltas to peer state using CRDT merge rules
    Update sync vector
 
Phase 4: Proof Queue
  Exchange any pending ZKP query/response pairs queued during disconnection
 
Phase 5: Acknowledgment
  Node A -> Node B: ACK { updated_sync_vector_A }
  Node B -> Node A: ACK { updated_sync_vector_B }
```
 
### 6.5 Bandwidth Budget
 
For LoRa transport (the most constrained):
 
- Maximum payload per transmission: 222 bytes (SF7, 125kHz, CR 4/5)
- Effective throughput: ~5 KB/s under ideal conditions
- Sync handshake overhead (HELLO + ACK): ~512 bytes
- Typical delta size (10 property updates): ~1-2 KB compressed
- Full sync with 100 pending changes: ~15-20 seconds
 
The protocol fragments deltas across multiple LoRa frames with sequence numbers and reassembly at the receiver. Lost frames trigger selective retransmission.
 
### 6.6 Consistency Guarantees
 
VEIL provides **strong eventual consistency**: any two nodes that have received the same set of updates will have identical projected state, regardless of the order in which updates were received or applied. This is guaranteed by the mathematical properties of the CRDT types used.
 
VEIL does **not** provide:
 
- Strong consistency (reading immediately after writing on another node)
- Linearizability (global ordering of all operations)
- Transactions (atomic multi-entity updates across nodes)
 
These are deliberate design decisions. Strong consistency and linearizability require coordination, which requires connectivity, which cannot be guaranteed in mesh/satellite environments.
 
---
 
## 7. Transport Layer
 
### 7.1 Transport Adapter Interface
 
VEIL is transport-agnostic. Each transport medium implements a standard adapter interface:
 
```
interface VeilTransport {
  // Discovery
  discover_peers(): NodeID[]
  
  // Connection
  connect(peer: NodeID): Channel
  disconnect(peer: NodeID): void
  
  // Data
  send(peer: NodeID, data: bytes): void
  receive(): (NodeID, bytes)
  
  // Properties
  max_payload_size(): uint32
  estimated_bandwidth(): uint32  // bytes per second
  is_connected(peer: NodeID): boolean
}
```
 
### 7.2 Supported Transports
 
| Transport | Max Payload | Bandwidth | Range | Adapter |
|---|---|---|---|---|
| LoRa (Meshtastic) | 222 bytes | ~5 KB/s | 1-15 km (line of sight) | `veil-transport-lora` |
| MANET (802.11s) | 1500 bytes | ~1-5 MB/s | 100-500m per hop | `veil-transport-manet` |
| Starlink | 65535 bytes | ~25-100 MB/s | Global (satellite) | `veil-transport-starlink` |
| HF Radio (ALE) | 128 bytes | ~300 bytes/s | 100+ km (skywave) | `veil-transport-hf` |
 
### 7.3 Transport Selection
 
When multiple transports are available, the sync protocol selects based on:
 
1. **Reliability**: Prefer transports with established connections
2. **Bandwidth**: Use higher-bandwidth transports for large deltas
3. **Latency**: Use lower-latency transports for ZKP queries
4. **Power**: Prefer lower-power transports when battery constrained
 
The selection is automatic. Nodes negotiate transport preference during the HELLO phase.
 
---
 
## 8. Security Considerations
 
### 8.1 Threat Model
 
VEIL assumes:
 
- **Network is hostile.** All traffic may be observed, delayed, replayed, or modified by an adversary. All inter-node communication is encrypted (NaCl secretbox over X25519 key agreement).
- **Nodes may be captured.** Physical compromise of a node should not compromise the alliance. Nodes use encrypted-at-rest storage with keys derived from hardware security modules (HSM) where available, or passphrase-based key derivation (Argon2id) on constrained devices.
- **Nodes may be malicious.** A compromised or rogue node may attempt to inject false data, generate invalid proofs, or extract information through carefully crafted queries. The ZKP layer ensures proofs are mathematically verifiable. Query rate limiting and anomaly detection protect against information extraction via repeated queries.
 
### 8.2 Cryptographic Primitives
 
| Function | Algorithm | Key Size |
|---|---|---|
| Node identity | Ed25519 | 256-bit |
| Key agreement | X25519 | 256-bit |
| Symmetric encryption | XChaCha20-Poly1305 | 256-bit |
| Hashing | BLAKE3 | 256-bit |
| Key derivation | Argon2id | configurable |
| Zero-knowledge (field) | Bulletproofs over Ristretto | 256-bit |
| Zero-knowledge (HQ) | Groth16 over BLS12-381 | 381-bit |
| Signatures (data) | Ed25519 | 256-bit |
 
### 8.3 Forward Secrecy
 
Federation Keys are rotated on a configurable schedule (default: every 24 hours or every 100 sync handshakes, whichever comes first). Old keys are securely deleted. This provides forward secrecy: compromise of a current Federation Key does not expose past communications.
 
### 8.4 Query Privacy
 
An adversary observing ZKP queries (even encrypted) may infer information from query patterns. VEIL mitigates this through:
 
- **Query batching**: Multiple queries are batched into a single encrypted message
- **Dummy queries**: Nodes periodically issue dummy queries to mask real query patterns
- **Rate limiting**: Nodes enforce maximum query rates per peer to prevent information extraction through exhaustive querying
 
### 8.5 Differential Privacy
 
For aggregate projections (e.g., "count of available vehicles"), the Federation Membrane applies calibrated Laplace noise before publishing. The privacy budget (epsilon) is configurable per-policy and tracked cumulatively to prevent information leakage through repeated queries.
 
---
 
## 9. Implementation Notes
 
### 9.1 Reference Implementation
 
The reference implementation targets the following environments:
 
| Environment | Hardware | Storage | Proof System |
|---|---|---|---|
| HQ Node | Server (x86_64) | MongoDB | Groth16 + Bulletproofs |
| Vehicle Node | Raspberry Pi 5 | SQLite | Bulletproofs |
| Field Node | Raspberry Pi Zero 2W / Pi 5 | LevelDB | Bulletproofs |
| Portable Node | Smartphone (Android) | SQLite | Bulletproofs (limited circuits) |
 
### 9.2 Language and Dependencies
 
Core protocol: Rust (for cryptographic safety and embedded compatibility)
 
Application layer (BLACKLINK OS integration): Node.js/TypeScript with Rust FFI bindings via `napi-rs`
 
Key dependencies:
- `dalek-cryptography` (Bulletproofs, Ed25519, X25519, Ristretto)
- `arkworks` or `bellman` (Groth16)
- `serde` + `serde_json` (serialization)
- `zstd` (compression)
- `rusqlite` (SQLite on constrained nodes)
- `crdts` or custom implementation (CRDT types)
- `blake3` (hashing)
- `chacha20poly1305` (symmetric encryption)
 
### 9.3 Wire Format
 
All inter-node messages use a compact binary format:
 
```
Message Header (16 bytes):
  [0:4]   Magic: 0x5645494C ("VEIL")
  [4:5]   Version: uint8
  [5:6]   Message Type: uint8
  [6:8]   Payload Length: uint16
  [8:16]  Nonce: 8 bytes (for replay protection)
 
Message Types:
  0x01  HELLO
  0x02  DELTA_REQ
  0x03  DELTA_RESP
  0x04  ZKP_QUERY
  0x05  ZKP_RESPONSE
  0x06  MANIFEST
  0x07  ACK
  0x08  REVOCATION
 
Payload: Encrypted with XChaCha20-Poly1305 (after HELLO establishes shared key)
```
 
---
 
## Appendix A: VEIL URI Scheme
 
VEIL resources are identified by URIs of the form:
 
```
veil://<node_id>/<entity_class>/<instance_id>
veil://<node_id>/<entity_class>/<instance_id>/<property>
veil://<alliance_id>/manifest
veil://<alliance_id>/circuit/<circuit_id>
```
 
## Appendix B: Glossary Cross-Reference
 
| VEIL Term | Palantir Equivalent | Military Equivalent |
|---|---|---|
| Sovereign Ontology | Ontology (centralized) | N/A (no equivalent) |
| Entity Class | Object Type | Data element (fixed) |
| Projection | N/A (all data visible) | OPLAT / data filter |
| Federation Membrane | ACL / RBAC | Need-to-know (manual) |
| VEIL Manifest | N/A | Link 16 PPLI (partial) |
| ZKP Query | Direct query (reveals data) | RFI (reveals question) |
| Mesh Sync | Cloud sync | TDMA slot exchange |
| Alliance | Deployment / Tenant | Coalition network |
 
---
 
**End of Specification**
 
Copyright (c) 2026 Kuester-Kamara Investment LLC. All rights reserved.
 

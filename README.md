# VEIL Protocol
 
**Verified Encrypted Intelligence Layer**
 
A sovereign data federation protocol for decentralized intelligence and operations platforms. VEIL enables independent nodes (families, organizations, units) to coordinate across trust boundaries without surrendering data sovereignty, using cryptographic proofs instead of centralized access.
 
VEIL is the core protocol layer of [BLACKLINK OS](https://github.com/Celaris-Industries/BLACKLINK-OS), developed by Kuester-Kamara Investment LLC.
 
---
 
## The Problem
 
Every operational intelligence platform on the market today (Palantir Gotham, Anduril Lattice, etc.) assumes **centralized trust**. All data flows to one platform, one operator, one analytics layer. This works for a single government agency or a single corporation.
 
It fails for **federated organizations**: alliances of independent groups that need to coordinate without any single member having full visibility into another's data. It also fails in **disconnected environments** where mesh networks and intermittent satellite links are the norm, not the exception.
 
Existing approaches force a choice:
 
- **Full centralization**: Everyone feeds data to one hub. Coordination is easy, but sovereignty is gone.
- **Full isolation**: Everyone keeps their own data. Sovereignty is preserved, but coordination is impossible.
- **Data-level replication**: Copies of raw data are synced between nodes with access controls. This leaks information by design and breaks down when nodes disagree on schema.
 
VEIL eliminates this tradeoff.
 
---
 
## Core Concepts
 
### 1. Sovereign Ontology Engine (SOE)
 
Each node maintains its own **ontology**: a self-defined schema graph of entity classes, properties, and relationships. There is no master schema. Node A's definition of "Vehicle" and Node B's definition of "Vehicle" are independent constructs in separate namespaces.
 
Entity classes are defined as JSON-LD documents with namespaced identifiers:
 
```jsonld
{
  "@context": "https://veil-protocol.org/v1",
  "@type": "veil:EntityClass",
  "@id": "node-alpha:Vehicle",
  "veil:namespace": "node-alpha",
  "veil:properties": [
    { "veil:name": "callsign", "veil:type": "string" },
    { "veil:name": "type", "veil:type": "enum", "veil:values": ["truck", "sedan", "SUV", "trailer"] },
    { "veil:name": "fuel_status", "veil:type": "percentage" },
    { "veil:name": "location", "veil:type": "coordinates" },
    { "veil:name": "assigned_to", "veil:type": "link", "veil:target": "node-alpha:Person" },
    { "veil:name": "maintenance_flag", "veil:type": "boolean" }
  ]
}
```
 
The SOE stores these as a directed graph. Relationships between entity classes ("Vehicle is assigned to Person," "Person belongs to Team," "Team executes Mission") form the edges. The shape of this graph IS the ontology, and each node's graph is sovereign.
 
### 2. Federation Membrane
 
The Federation Membrane is a policy engine that controls what ontology information crosses node boundaries. It operates through **Ontology Projections**: transformed, reduced views of a node's ontology that are published outward through one-way functions.
 
A projection is not a filtered copy of the source data. It is a **separate derived ontology** that maps to the source through irreversible transformations. Given the projection, the source data cannot be reconstructed.
 
Each node publishes its projection as a **VEIL Manifest**, a signed document declaring:
 
- Which entity classes are shared
- Which properties are exposed, withheld, or aggregated
- What query types are supported
- The node's public key for proof verification
 
Federation policies are defined per-relationship:
 
```yaml
federation_policy:
  name: "Alliance Standard"
  share_with:
    - alliance_id: "aura-alliance"
 
  projections:
    - entity_class: "Vehicle"
      expose:
        - property: "callsign"
        - property: "type"
        - property: "fuel_status"
      withhold:
        - property: "location"
          transform: "zone_quantize"  # Reduces GPS to quadrant (NW/NE/SW/SE of AO)
        - property: "assigned_to"
      aggregate:
        - function: "count"
          filter: "status = available"
 
    - entity_class: "Personnel"
      expose:
        - property: "role"
        - property: "status"
      withhold:
        - property: "real_name"
          transform: "callsign_alias"
        - property: "location"
 
    - entity_class: "Financial"
      block: true  # No projection published
```
 
### 3. Zero-Knowledge Proof Layer
 
The ZKP layer enables nodes to answer queries about their sovereign data without revealing the underlying information.
 
**Problem statement**: An alliance coordinator queries "Does any node have a medical team within 30 minutes of grid coordinate X?" A node has a match, but its federation policy withholds personnel locations.
 
**VEIL solution**: The node computes the answer locally, then generates a cryptographic proof that the answer is correct without revealing any input data. The coordinator receives a verified YES/NO with mathematical certainty that the answer was not fabricated.
 
VEIL supports two proof systems, selected based on the operating environment:
 
| Proof System | Proof Size | Generation Speed | Verification Speed | Trusted Setup | Best For |
|---|---|---|---|---|---|
| zk-SNARKs | ~200 bytes | Slower | Very fast | Required (one-time) | HQ nodes, Starlink links |
| Bulletproofs | ~1-2 KB | Moderate | Moderate | Not required | Field nodes, constrained hardware |
 
Proof circuits are pre-defined for common operational query types:
 
- **Proximity**: "Do you have [entity type] within [distance/time] of [coordinates]?"
- **Capability**: "Do you have [capability] available?"
- **Quantity**: "Do you have at least [N] of [entity type] matching [criteria]?"
- **Timeline**: "Can you have [entity type] at [location] by [time]?"
- **Status**: "Is [known entity] in state [X]?" (for shared entities with known IDs)
 
### 4. Mesh Sync Protocol
 
VEIL is designed for intermittent connectivity. Nodes operate on mesh networks (LoRa, MANET), satellite links (Starlink), and HF radio fallback. The sync protocol handles arbitrary connect/disconnect cycles without data loss or conflict.
 
#### CRDT-Based State Resolution
 
All shared state uses Conflict-free Replicated Data Types (CRDTs), data structures that can be independently modified on multiple nodes and always merge deterministically without a central authority.
 
| CRDT Type | Use Case | Merge Behavior |
|---|---|---|
| G-Counter | Supply counts, checkpoint completions | Take maximum per-node count |
| LWW-Register | Status fields, fuel levels | Most recent timestamp wins |
| OR-Set | Team rosters, active asset lists | Union of additions minus observed removals |
| MV-Register | Mission orders, situational assessments | Preserve all concurrent values for human review |
 
#### Sync Handshake
 
When two VEIL nodes establish a link (mesh detection, satellite reconnection, manual pairing):
 
```
1. HELLO        ->  Exchange node IDs and manifest version hashes
2. DELTA_REQ    ->  Request changes since last known sync vector
3. DELTA_RESP   <-  Return changes, filtered through Federation Membrane
4. CRDT_MERGE   ->  Apply conflict-free merge to shared state
5. PROOF_FLUSH  <-> Deliver queued ZKP query/response pairs
6. ACK          <-  Confirm sync vector update
```
 
The handshake is designed for LoRa bandwidth constraints (~few KB/s). Deltas are compressed and only contain changes since the last successful sync. Full state transfer is never required.
 
---
 
## Architecture
 
```
+------------------------------------------------------------------+
|                         VEIL NODE                                |
|                                                                  |
|  +------------------+    +-------------------+                   |
|  | Sovereign        |    | Federation        |                   |
|  | Ontology Engine  |--->| Membrane          |---> VEIL Manifest |
|  | (Local Schema    |    | (Policy Engine +  |     (Published)   |
|  |  Graph, JSON-LD) |    |  Projections)     |                   |
|  +------------------+    +-------------------+                   |
|          |                       |                               |
|          v                       v                               |
|  +------------------+    +-------------------+                   |
|  | Local Data       |    | ZKP Engine        |                   |
|  | Store            |    | (Proof Circuits + |                   |
|  | (SQLite/LevelDB  |    |  Verification)    |                   |
|  |  on field nodes, |    +-------------------+                   |
|  |  MongoDB at HQ)  |           |                               |
|  +------------------+           v                               |
|          |               +-------------------+                   |
|          +-------------->| Mesh Sync         |                   |
|                          | Protocol          |                   |
|                          | (CRDTs + Delta    |                   |
|                          |  Compression)     |                   |
|                          +-------------------+                   |
|                                  |                               |
+----------------------------------+-------------------------------+
                                   |
                          Transport Layer
                    (LoRa / MANET / Starlink / HF)
```
 
---
 
## Comparison to Existing Systems
 
| Feature | Palantir Gotham | Anduril Lattice | Link 16 / CoT | VEIL |
|---|---|---|---|---|
| Data model | Centralized ontology | Centralized mesh | Fixed message formats | Sovereign per-node ontology |
| Trust model | Single authority | Single authority | Shared key hierarchy | Zero-trust federation |
| Connectivity | Cloud-dependent | Cloud-dependent | Dedicated datalinks | Mesh-native (LoRa/MANET/HF/Starlink) |
| Schema flexibility | Admin-defined | Platform-defined | None (fixed formats) | Node-defined, dynamically federated |
| Privacy preservation | ACL-based | ACL-based | Encryption only | Zero-knowledge proofs |
| Conflict resolution | Server authority | Server authority | Message precedence | CRDTs (no authority needed) |
| Offline operation | Degraded | Degraded | Partial | Full sovereignty maintained |
 
---
 
## Implementation Status
 
VEIL is under active development as the protocol layer for BLACKLINK OS.
 
- [ ] Sovereign Ontology Engine (SOE) - schema graph, JSON-LD entity classes
- [ ] Federation Membrane - policy engine, projection generation, VEIL Manifests
- [ ] Mesh Sync Protocol - CRDT state types, delta sync, handshake protocol
- [ ] Zero-Knowledge Proof Layer - proof circuits for operational query types
- [ ] Transport adapters - LoRa, MANET, Starlink, HF
 
---
 
## Repository Structure
 
```
veil-protocol/
  README.md                 # This file
  SPEC.md                   # Full technical specification
  LICENSE                   # License
  docs/
    architecture.md         # Detailed architecture documentation
    federation-policies.md  # Federation membrane policy reference
    proof-circuits.md       # ZKP circuit specifications
    crdt-types.md           # CRDT type definitions and merge semantics
    sync-protocol.md        # Mesh sync protocol specification
    threat-model.md         # Security analysis and threat model
```
 
---
 
## License
 
Copyright (c) 2026 Kuester-Kamara Investment LLC. All rights reserved.
 
This specification is published for prior art documentation and public review. See [LICENSE](LICENSE) for terms.
 
---
 
## Author
 
**Cullen Kuester**
Founder & CEO, Kuester-Kamara Investment LLC
 
VEIL Protocol conceived and designed December 2026.
 

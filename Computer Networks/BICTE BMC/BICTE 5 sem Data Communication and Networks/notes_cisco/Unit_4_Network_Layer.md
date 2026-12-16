# UNIT 4: THE NETWORK LAYER (Quick Notes)

**Objectives:** (1) Data plane vs control plane (2) Routers and routing algorithms (3) IPv4 vs IPv6

---

## Big Picture: Two Planes

```
 CONTROL PLANE (slow, ms-secs)          DATA PLANE (fast, ns)
 "Where should packets go?"             "Move this packet NOW"
 Routing algorithms fill ──────────►    Forwarding table lookup
 the forwarding table                   per packet, in hardware
```

| | Data Plane | Control Plane |
|---|---|---|
| Job | **Forwarding** (move packet input→output) | **Routing** (compute end-to-end path) |
| Scope | Local, single router | Network-wide |
| Speed | Nanoseconds (hardware) | Milliseconds–seconds (software) |
| Examples | Switching fabric, queuing | OSPF, BGP, LS, DV |

**Analogy:** Forwarding = passing through an interchange; Routing = planning the trip.

---

# 4.1 DATA PLANE

## 4.1.1 Inside the Router

```
          ┌──────────────── ROUTER ────────────────┐
          │   ┌─────────────────────────────────┐  │
 in  ───► │   │ INPUT PORT                      │  │
 links    │   │ line term → link layer → lookup │──┼─┐
          │   └─────────────────────────────────┘  │ │
          │                                        ▼ │
          │            SWITCH FABRIC  ◄──┐  ┌────────┐
          │                              └──│ ROUTING│
          │                                 │PROCESSOR│ (control plane)
          │   ┌─────────────────────────────┴────────┘
          │   │ OUTPUT PORT: queue → scheduler → link │──► out links
          └───┴───────────────────────────────────────┘
```

### 4.1.1.1 Input Port Processing & Destination-Based Forwarding
- 3 steps: **physical** (bits) → **link layer** (frames) → **lookup + forward**
- Forwarding table maps **destination IP → output port**
- Uses **longest prefix matching** (most specific match wins)

```
Prefix                       Port
11001000 00010111 00010***    0
11001000 00010111 00011000*   1
11001000 00010111 00011***    2
otherwise                     3

Dest 11001000 00010111 00011000 10101010 → longest match → Port 1
```
- Done by **TCAM** (ternary content addressable memory), ~1 clock cycle
- Input port may queue if fabric is slower than arrival rate

### 4.1.1.2 Switching (3 types)

```
 1) MEMORY            2) BUS               3) CROSSBAR (interconnection)
 In → [CPU+RAM] → Out  In ═══╦═══ Out        In1 ─┼──┼──┼─ 
 (slowest; 1st-gen)    shared bus            In2 ─┼──┼──┼─   Out1 Out2 Out3
 1 pkt at a time       1 pkt at a time       In3 ─┼──┼──┼─   parallel (non-blocking)
```

| Type | Speed limited by | Parallel? |
|---|---|---|
| Memory | Memory bandwidth (2 bus crossings) | No |
| Bus | Bus bandwidth | No |
| Crossbar | Fabric design | **Yes** (different outputs) |

- **HOL (Head-of-Line) blocking:** a packet at queue front waiting for a busy output blocks packets behind it.

### 4.1.1.3 Output Port Processing
```
 From fabric → [Queue/Buffer] → [Link layer] → [Line termination] → Link
```
- Takes packets from output queue and transmits them.

### 4.1.1.4 Queuing
- Occurs at **input** (fabric slower than input line) and **output** (arrivals > link rate).
- Queue grows → **delay**; buffer full → **packet loss**.
- **Buffer sizing:** RFC 3439 rule = RTT × C ; newer: RTT × C / √N
- **Drop policy:** Tail drop (drop arriving) | Active Queue Mgmt, e.g. **RED** (drop early, randomly)

```
 Output queue (FIFO):   →[p5][p4][p3][p2][p1]→ link
                          ▲ arriving         ▲ transmitted
```

### 4.1.1.5 Packet Scheduling
| Scheduler | Idea |
|---|---|
| **FIFO/FCFS** | First come, first served |
| **Priority** | High-priority class always first (can starve low) |
| **Round Robin (RR)** | Cycle through classes, one pkt each |
| **WFQ** (Weighted Fair Queuing) | RR with weights → guaranteed share per class |

```
 Priority:   [High] [High] [Low] [Low]   → high always sent first
 WFQ:        class1(w=2) class2(w=1)     → 2:1 bandwidth split
```
**Net neutrality:** treat all packets equally (no discrimination).

---

## 4.1.2 The Internet Protocol (IP)

### 4.1.2.1 IPv4 Datagram Format (20-byte min header)

```
 0        4        8              16     19                  31
 ┌────────┬────────┬───────────────┬──────────────────────────┐
 │Version │ IHL    │ Type of Svc   │      Total Length        │
 ├────────┴────────┴───────────────┼───┬──────────────────────┤
 │      Identification             │Flg│   Fragment Offset    │
 ├─────────────────┬───────────────┼───┴──────────────────────┤
 │ Time To Live    │   Protocol    │    Header Checksum       │
 ├─────────────────┴───────────────┴──────────────────────────┤
 │                  Source IP Address (32 bit)                │
 ├────────────────────────────────────────────────────────────┤
 │               Destination IP Address (32 bit)              │
 ├────────────────────────────────────────────────────────────┤
 │                Options (if any)                            │
 ├────────────────────────────────────────────────────────────┤
 │                Data (TCP/UDP segment...)                   │
 └────────────────────────────────────────────────────────────┘
```
| Field | Purpose |
|---|---|
| Version | 4 |
| IHL | Header length (×4 bytes) |
| ToS | QoS / priority |
| Total length | Header + data (max 65,535 B) |
| ID, Flags, Offset | **Fragmentation/reassembly** |
| TTL | Hop limit; −1 per router; 0 → discard (stops loops) |
| Protocol | 6 = TCP, 17 = UDP, 1 = ICMP |
| Checksum | Header error check (recomputed each hop) |

**Fragmentation:** if datagram > link **MTU** (Ethernet = 1500 B), split into fragments; reassembled **only at destination**.
Example: 4000 B datagram, MTU 1500 → data 3980 B → fragments of 1480, 1480, 1020 B data (offsets 0, 185, 370).

### 4.1.2.2 IPv4 Addressing
- **32 bits**, dotted decimal (e.g. `192.168.1.10`), ~4.3 billion addresses
- An **interface** (not a host) has the IP address
- Format: `Network part | Host part`

**Classful (old):**
| Class | First bits | Range | Default mask | Use |
|---|---|---|---|---|
| A | 0 | 1–126 | /8 | Huge nets |
| B | 10 | 128–191 | /16 | Medium |
| C | 110 | 192–223 | /24 | Small |
| D | 1110 | 224–239 | – | Multicast |
| E | 1111 | 240–255 | – | Reserved |

**CIDR (modern):** `a.b.c.d/x` → x = prefix length. Example `200.23.16.0/23`.

**Special addresses**
- `127.0.0.1` loopback | `0.0.0.0` this host | `255.255.255.255` broadcast
- **Private:** `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`

**Getting an address**
- Host: **DHCP** (Discover → Offer → Request → Ack, "DORA")
- Network: from ISP block (ISP from ICANN / RIRs)

```
 DHCP:  Client ──Discover──► (broadcast)
        Client ◄──Offer────  Server
        Client ──Request───► Server
        Client ◄──ACK──────  Server  (IP, mask, gateway, DNS, lease)
```

### 4.1.2.3 Subnetting
- Split one network into smaller subnets using a **subnet mask**.
- Borrow host bits → network bits.

```
 192.168.1.0/24  → borrow 2 bits → /26  → 4 subnets, 62 hosts each

 Subnet  Network        Range                   Broadcast
 1       192.168.1.0    .1   – .62              .63
 2       192.168.1.64   .65  – .126             .127
 3       192.168.1.128  .129 – .190             .191
 4       192.168.1.192  .193 – .254             .255
```
**Formulas**
- Subnets = 2ⁿ (n = borrowed bits)
- Hosts/subnet = 2ʰ − 2 (h = host bits)
- Block size = 256 − mask octet (/26 = 255.255.255.192 → 64)

**VLSM:** different mask per subnet to save addresses.

### 4.1.2.4 NAT (Network Address Translation)
- Many private hosts share **one public IP** → saves IPv4 addresses.
- Router keeps a **NAT translation table** (IP:port mapping).

```
 Private LAN (10.0.0.0/24)      NAT Router        Internet
 10.0.0.1:3345 ──────────►  138.76.29.7:5001 ───────────► server
 10.0.0.2:3345 ──────────►  138.76.29.7:5002 ───────────► server
                 ◄── reverse lookup by port ◄──────────────

 NAT Table:  138.76.29.7:5001 ↔ 10.0.0.1:3345
             138.76.29.7:5002 ↔ 10.0.0.2:3345
```
| Pros | Cons |
|---|---|
| Saves IPs, hides internal hosts | Breaks end-to-end principle |
| Easy ISP change | Hard for P2P / servers behind NAT |
| | Port field misused for addressing |

### 4.1.2.5 IPv6

**Why:** IPv4 address exhaustion (32-bit) + need for faster processing, QoS.

```
 IPv6 Header (fixed 40 bytes)
 ┌─────────┬──────────────┬────────────────────────┐
 │Ver (6)  │Traffic Class │      Flow Label        │
 ├─────────┴──────────────┼───────────┬────────────┤
 │    Payload Length      │Next Header│ Hop Limit  │
 ├────────────────────────┴───────────┴────────────┤
 │          Source Address (128 bit)               │
 ├─────────────────────────────────────────────────┤
 │        Destination Address (128 bit)            │
 └─────────────────────────────────────────────────┘
```
- Address: **128 bits**, hex, 8 groups: `2001:0db8:0000:0000:0000:0000:0000:0001` → `2001:db8::1`
- Types: **Unicast, Multicast, Anycast** (no broadcast)

**IPv4 vs IPv6**
| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bit | 128 bit |
| Header | 20–60 B, variable | 40 B, fixed |
| Checksum | Yes | **Removed** |
| Fragmentation | Routers + source | **Source only** |
| Options | In header | Extension headers |
| Broadcast | Yes | No (multicast) |
| Config | Manual / DHCP | Auto (SLAAC) + DHCPv6 |
| Security | Optional IPsec | IPsec built-in |
| TTL / Hop | TTL | Hop Limit |
| QoS | ToS | Traffic Class + Flow Label |

**Transition IPv4 → IPv6**
- **Dual stack** (both run on a node)
- **Tunneling** (IPv6 packet inside IPv4 payload)
- (Translation, e.g. NAT64)

```
 Tunneling:  IPv6 host ─► [IPv6 pkt] ─► Router A ═[IPv4[IPv6 pkt]]═► Router B ─► IPv6 host
```

---

# 4.2 CONTROL PLANE

## 4.2.1 Routing Algorithms
- **Goal:** find least-cost path from source to destination.
- Network = **graph** (routers = nodes, links = edges with cost).

```
        2        5
    u ─────  v ─────  w
    │ \      │     / │
   1│   \ 2  │ 3  / 1 │ 3
    │     \  │  /     │
    x ───── y ───── z
       1       1  ...  (costs on edges)
```

**Classification**
| Basis | Types |
|---|---|
| Info | **Global (Link-State)** vs **Decentralized (Distance-Vector)** |
| Changes | Static vs Dynamic |
| Load | Load-sensitive vs insensitive |

### 4.2.1.1 Link-State (LS) Algorithm — **Dijkstra**
- Every router knows the **whole topology + all link costs** (via **link-state broadcast / flooding**).
- Each router runs **Dijkstra** locally.

**Dijkstra steps**
1. Set dist(source)=0, others = ∞
2. Pick unvisited node **w** with least D(w), add to set N'
3. For each neighbour v of w: `D(v) = min( D(v), D(w) + c(w,v) )`
4. Repeat until all nodes in N'

```
 Step  N'      D(v),p(v)  D(w),p(w)  D(x),p(x)  D(y),p(y)  D(z),p(z)
 0     u       2,u        5,u        1,u        ∞          ∞
 1     ux      2,u        4,x        -          2,x        ∞
 2     uxy     2,u        3,y        -          -          4,y
 3     uxyv    -          3,y        -          -          4,y
 ...   (continue until all nodes)
```
- Complexity: **O(n²)** (O(n log n) with heap)
- Problem: **oscillations** with load-sensitive costs.

### 4.2.1.2 Distance-Vector (DV) Algorithm — **Bellman-Ford**
- Each router knows only **neighbours** and link costs; exchanges its **distance vector** with neighbours.
- **Bellman-Ford equation:**

```
   dₓ(y) = min over v { c(x,v) + dᵥ(y) }
```
- **Iterative, asynchronous, distributed**; update when own cost changes or neighbour sends new vector.

```
 Router x:  [to y: 2 via y] [to z: 3 via y] ... → sends vector to neighbours
```
**Problems**
- **Good news travels fast** (cost decrease spreads quickly)
- **Bad news travels slow** → **count-to-infinity**
- Fix: **Poisoned reverse** (tell neighbour your cost is ∞ for routes through it), split horizon

**LS vs DV**
| | Link State | Distance Vector |
|---|---|---|
| Knowledge | Whole network | Neighbours only |
| Messages | O(nE) flooding | Only neighbours |
| Convergence | Fast | Slow, loops possible |
| Robustness | Better (node computes own table) | Errors propagate |
| Algorithm | Dijkstra | Bellman-Ford |
| Protocols | OSPF, IS-IS | RIP, (BGP path-vector) |

---

## Hierarchical Routing: Autonomous Systems (AS)
- Scale problem → group routers into **ASes** (admin domains).
- **Intra-AS** = within one AS (OSPF, RIP) | **Inter-AS** = between ASes (BGP)

```
      AS1                    AS2                   AS3
  ┌──────────┐          ┌──────────┐          ┌──────────┐
  │ R  R  R  │──gateway─│ R  R  R  │──gateway─│ R  R  R  │
  │ (OSPF)   │   BGP    │ (OSPF)   │   BGP    │ (OSPF)   │
  └──────────┘          └──────────┘          └──────────┘
```

## 4.2.2 Intra-AS Routing: OSPF (Open Shortest Path First)
- **Link-state**, uses **Dijkstra**; open standard.
- Floods LS advertisements to **all routers in the AS** (directly over **IP**, protocol 89).
- Link costs set by admin (e.g. bandwidth based).
- **Features:** authentication, multiple same-cost paths, per-ToS costs, multicast support (MOSPF), **hierarchical** (areas).

```
              ┌──── Backbone (Area 0) ────┐
              │   BR       BR             │
         Area 1 ─ABR      ABR─ Area 2
        (local routers)   (local routers)
```
- ABR = Area Border Router; BR = Backbone Router.
- Other intra-AS: **RIP** (distance vector, hop-count, max 15), **EIGRP** (Cisco).

## 4.2.3 Inter-AS Routing: BGP (Border Gateway Protocol)
- **The glue of the Internet**; **path-vector** protocol; **policy-based**.
- Runs over **TCP (port 179)** between peers.
- Gives each AS: (1) get prefix reachability from neighbours (2) determine "best" route to prefixes.

**Two types of sessions**
- **eBGP:** between different ASes
- **iBGP:** within the same AS (distributes external routes)

```
 AS1 ◄──eBGP──► AS2 ◄──eBGP──► AS3
  gateway router   │ iBGP among AS2's routers
```
**BGP advertisement** = **prefix + attributes**
- **AS-PATH:** list of ASes traversed (loop prevention)
- **NEXT-HOP:** router interface to next AS

**BGP messages:** OPEN, UPDATE, KEEPALIVE, NOTIFICATION

**Route selection order (when multiple routes):**
1. Local preference (policy) → 2. Shortest AS-PATH → 3. Closest NEXT-HOP (**hot-potato**) → 4. Extra criteria

**Policy:** AS may not carry transit traffic for others (e.g. stub/customer vs provider vs peer).

| | OSPF | BGP |
|---|---|---|
| Scope | Intra-AS | Inter-AS |
| Type | Link state | Path vector |
| Goal | Performance (shortest path) | **Policy** + scale |
| Transport | IP | TCP |

---

## 4.2.4 ICMP: Internet Control Message Protocol
- Used by hosts/routers to report **errors & info** (sits "above" IP; carried in IP datagram, protocol = 1).
- Message = **Type + Code + first 8 bytes of offending datagram**.

| Type | Code | Meaning |
|---|---|---|
| 0 | 0 | Echo reply (**ping**) |
| 8 | 0 | Echo request (ping) |
| 3 | 0 | Destination network unreachable |
| 3 | 1 | Destination host unreachable |
| 3 | 3 | Destination port unreachable |
| 11 | 0 | **TTL expired** |
| 12 | 0 | Bad IP header |

**Traceroute (uses ICMP + TTL)**
```
 Src sends TTL=1 ─► R1 drops, replies "TTL expired"  ─► Src records R1
 Src sends TTL=2 ─► R2 drops, replies "TTL expired"  ─► Src records R2
 ... until destination replies (port unreachable / echo reply) → path known
```

---

## Quick Revision Cheat-Sheet
- **Forwarding** = data plane (local) | **Routing** = control plane (global)
- Lookup = **longest prefix match**; HOL blocking at input queue
- Switching: memory < bus < **crossbar**
- Schedulers: FIFO, Priority, RR, **WFQ**
- IPv4 = 32 bit; IPv6 = 128 bit, 40 B header, no checksum/fragmentation in routers
- DHCP = **DORA**; NAT = private↔public via port table
- Subnet: hosts = 2ʰ − 2
- **LS = Dijkstra (global)**, **DV = Bellman-Ford (neighbours, count-to-infinity)**
- **OSPF** = intra-AS link state | **BGP** = inter-AS path vector over TCP 179
- **ICMP** = errors/ping/traceroute (type 11 = TTL expired)

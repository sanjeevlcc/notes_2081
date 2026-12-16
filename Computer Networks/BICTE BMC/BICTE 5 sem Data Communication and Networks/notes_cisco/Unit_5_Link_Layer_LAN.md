# 📘 UNIT 5: THE LINK LAYER AND LAN — Quick Notes
**Lecture hours:** 6 + 6

**Objectives:** ① Link-layer protocols & services ② Error detection/correction ③ DHCP, Ethernet, VLANs

---

## 5.1 Introduction to the Link Layer

**Link layer = moves a datagram over ONE link (hop-to-hop)** between adjacent nodes (host ↔ switch ↔ router).

- **Node** = host, router, switch, AP
- **Link** = communication channel between adjacent nodes (wired, wireless, LAN)
- **Frame** = link-layer packet (encapsulates the IP datagram)

```
 Laptop ──(Wi-Fi)── AP ──(Ethernet)── Switch ──(Ethernet)── Router ──(fiber)── ISP
        └ link 1 ┘      └── link 2 ──┘          └── link 3 ──┘      └ link 4 ┘
   Each link may use a DIFFERENT link-layer protocol (Wi-Fi, Ethernet, PPP…)
```

🚗 **Analogy:** Trip from Kathmandu → Butwal: bus (link 1), plane (link 2), taxi (link 3). Traveler = datagram, each transport segment = link, each transport mode = link protocol.

### 5.1.1 Services of the Link Layer

| Service | Meaning |
|---|---|
| **Framing** | Wrap datagram in a frame (header + trailer) |
| **Link access (MAC)** | Who may transmit on a shared medium |
| **Reliable delivery** | ACK/retransmit (mostly on wireless, rare on wired) |
| **Flow control** | Pace sender ↔ receiver |
| **Error detection** | Parity, checksum, CRC |
| **Error correction** | Fix bits without retransmission |
| **Half/full duplex** | One-way-at-a-time or both |

**Where it lives:** in the **NIC (network adapter)**, hardware + software + firmware.

```
 Sender NIC                            Receiver NIC
┌──────────────────┐                  ┌──────────────────┐
│ datagram         │                  │ datagram         │
│ + header + CRC   │ ═══ frame ═══►   │ check CRC, strip │
└──────────────────┘                  └──────────────────┘
```

---

## 5.2 Error Detection & Correction

Sender adds **EDC bits** (redundancy) to data **D**. Receiver checks → detects (not always 100%) errors.

```
 [ D: data bits ][ EDC bits ]  →  channel (may flip bits)  →  check
```
More redundancy = better detection, more overhead.

### 5.2.1 Parity Checks

**Single-bit even parity:** add 1 bit so total number of 1's is **even**.

| Data | #1's | Parity bit | Sent |
|---|---|---|---|
| 1011001 | 4 | 0 | 1011001**0** |
| 1110000 | 3 | 1 | 1110000**1** |

❌ Detects only an **odd** number of bit errors (2 flips cancel out!).

**2-D parity** → can **detect AND correct a single-bit error**:

```
         c1 c2 c3 c4 c5 | row parity
  r1      1  0  1  0  1 |   1
  r2      1  1  1  1  0 |   0
  r3      0  1 [0] 1  0 |   1  ← bit flipped (was 1)
  r4      0  0  1  0  1 |   0
 ─────────────────────────
 col par  0  0  0  0  0 |   0
              ↑                
     Row r3 parity wrong + column c3 parity wrong  →  error at (r3,c3) → flip it back ✅
```
**FEC (Forward Error Correction):** correct errors at receiver without resending (good for real-time audio/video).

### 5.2.2 Checksum Methods

Used mostly at **transport layer** (TCP/UDP/IP). Treat data as 16-bit words → add → 1's complement.

```
  0110011001100110
+ 0101010101010101
+ 0000111100001111
= 1100101011001010  (sum)
  0011010100110101  ← checksum (complement of sum)
Receiver: sum + checksum = 1111111111111111 ✅
```
Simple/fast (software) but weaker than CRC.

### 5.2.3 Cyclic Redundancy Check (CRC)

Very powerful, used in **Ethernet, Wi-Fi, PPP** (hardware).

- Choose generator **G** (r+1 bits). Compute **R** (r bits) such that **D·2ʳ XOR R** is divisible by G (modulo-2 arithmetic).
- **Detects** all burst errors ≤ r bits.

**Example:** D = `101110`, G = `1001` (r = 3)

```
D·2³ = 101110000

  1011 ⊕ 1001 = 0010   → bring down bits...
  ... (XOR division, no borrows) ...
  Remainder R = 011

Transmitted frame = D + R = 101110 011
```

Receiver divides received bits by G: **remainder 0 → OK**, otherwise → error.

```mermaid
flowchart LR
    D["Data D"] --> S["D × 2^r"] --> DIV["÷ G (mod-2)"] --> R["Remainder R"]
    R --> TX["Send D + R"] --> RX["Receiver ÷ G"] --> CHK{"Remainder 0?"}
    CHK -- Yes --> OK["Accept ✅"]
    CHK -- No --> BAD["Discard ❌"]
```

| Method | Strength | Overhead | Used in |
|---|---|---|---|
| Parity | Weak | 1 bit | Memory, serial |
| Checksum | Medium | 16 bits | TCP/UDP/IP |
| **CRC** | **Strong** | 16/32 bits | **Ethernet, Wi-Fi** |

---

## 5.3 Multiple Access Links & Protocols

Two link types: **point-to-point** (PPP, switched Ethernet) vs **broadcast / shared medium** (old Ethernet, Wi-Fi, cable).

**Problem:** 2+ nodes transmit at once → **collision**.
**MAC protocol** = rules for who sends when. Ideal for rate R: one node → R; M nodes → R/M each; decentralized; simple.

```mermaid
flowchart TD
    MAC[MAC Protocols] --> CP["Channel Partitioning<br/>TDMA, FDMA, CDMA"]
    MAC --> RA["Random Access<br/>ALOHA, CSMA, CSMA/CD"]
    MAC --> TT["Taking Turns<br/>Polling, Token passing"]
```

### 5.3.1 Channel Partitioning

```
TDMA (time slots)          FDMA (frequency bands)
 time →                     freq ↑
┌──┬──┬──┬──┬──┬──┐        ┌──────────┐ f3  User C
│A │B │C │A │B │C │        ├──────────┤ f2  User B
└──┴──┴──┴──┴──┴──┘        ├──────────┤ f1  User A
 each user: own slot        └──────────┘
```
- **TDMA:** each station gets fixed slot per round. ✅ No collision ❌ Idle slots wasted.
- **FDMA:** each station gets a frequency band (like FM radio). ❌ Unused band wasted.
- **CDMA:** each station uses a unique **code**; many transmit simultaneously (used in 3G).

### 5.3.2 Random Access Protocols

On collision → **wait random time → retry**.

| Protocol | Idea | Max efficiency |
|---|---|---|
| **Pure ALOHA** | Send any time | ≈ **18%** (1/2e) |
| **Slotted ALOHA** | Send only at slot start | ≈ **37%** (1/e) |
| **CSMA** | **Listen before talk** | Better |
| **CSMA/CD** | + **Collision Detection** (Ethernet) | High |
| **CSMA/CA** | + Collision **Avoidance** (Wi-Fi) | – |

**CSMA/CD algorithm (Ethernet):**
```mermaid
flowchart TD
    A["Frame ready"] --> B{"Channel idle?"}
    B -- No --> B
    B -- Yes --> C["Transmit & listen"]
    C --> D{"Collision detected?"}
    D -- No --> E["Done ✅"]
    D -- Yes --> F["Send jam signal"]
    F --> G["Binary exponential backoff"]
    G --> B
```
**Binary exponential backoff:** after the *m-th* collision, pick **K ∈ {0, 1, …, 2ᵐ−1}**, wait **K × 512 bit-times**.
*Example:* 3rd collision → K from {0…7}. More collisions → larger wait range.

### 5.3.3 Taking-Turns Protocols

```
Polling:                       Token passing:
      Master                        ┌─► A ─► B ─┐
     ╱  │  ╲   "may I send?"        │           ▼
    A   B   C                       └── D ◄── C ◄┘   (token circulates)
```
- **Polling:** master asks each node in turn. ❌ Polling delay, master = single point of failure (Bluetooth).
- **Token passing:** token frame rotates; only holder sends (FDDI, Token Ring). ❌ Token loss/failure.

### 5.3.4 DOCSIS — Cable Internet Access

**DOCSIS** = Data Over Cable Service Interface Specification.

```
 Home PC ─ Cable modem ═══ coax/fiber (HFC) ═══ CMTS ═══ ISP/Internet
                      ◄── downstream (broadcast, FDM channels)
                      ──► upstream  (TDMA slots + random access request)
```
- **CMTS** (Cable Modem Termination System) at the ISP headend.
- **Downstream:** many FDM channels, CMTS → modems (no collision, only CMTS sends).
- **Upstream:** FDM channels split into **TDMA mini-slots**. Modems send **request in random-access slots** (may collide, use backoff); CMTS replies with a **MAP** message granting slots.
- ➡ Combines **channel partitioning + random access**.

---

## 5.4 Switched Local Area Networks

### 5.4.1 Link-Layer Addressing & ARP

**MAC address:** 48 bits, burned in NIC, **flat** (not hierarchical), unique.
Format: `1A-2F-BB-76-09-AD` (hex). **Broadcast:** `FF-FF-FF-FF-FF-FF`.

| | **IP address** | **MAC address** |
|---|---|---|
| Layer | Network | Link |
| Size | 32 bit (IPv4) | 48 bit |
| Hierarchical? | Yes (like postal address) | No (like national ID) |
| Changes? | Yes, with network | No (fixed to NIC) |

**ARP (Address Resolution Protocol):** IP → MAC **within the same subnet**.

```mermaid
sequenceDiagram
    participant A as A (IP 111.1.1.1)
    participant LAN as LAN (broadcast)
    participant B as B (IP 111.1.1.2)
    A->>LAN: ARP Request: "Who has 111.1.1.2?" (dest FF-FF-FF-FF-FF-FF)
    LAN->>B: delivered to all
    B-->>A: ARP Reply: "I am 111.1.1.2, MAC 49-BD-D2-C7-56-2A" (unicast)
    Note over A: stores in ARP table (TTL ~20 min)
```

**Sending to another subnet:** A → **router's MAC** (IP dest stays final host; MAC dest = first-hop router). Router re-frames for next link.

```
 A ─────► R ─────► B       IP:  src=A  dst=B  (unchanged)
 MAC: A→R        MAC: R→B   (changes at every hop)
```

### 5.4.2 Ethernet

Dominant wired LAN. Simple, cheap, fast (10 Mbps → 100 Gbps+). Evolved: **bus (coax, hub)** → **star with switch** (today).

**Ethernet Frame:**
```
┌──────────┬──────┬──────┬──────┬────────────────┬─────┐
│ Preamble │ Dest │ Src  │ Type │     Data       │ CRC │
│  8 B     │ MAC  │ MAC  │ 2 B  │  46 – 1500 B   │ 4 B │
│          │ 6 B  │ 6 B  │      │ (payload / MTU)│     │
└──────────┴──────┴──────┴──────┴────────────────┴─────┘
```
- **Preamble:** 7 bytes `10101010` + 1 byte `10101011` → sync clocks.
- **Type:** upper-layer protocol (0x0800 = IPv4, 0x0806 = ARP).
- **CRC:** error detection → bad frame dropped.
- **Min frame = 64 B**, **max = 1518 B**.
- **Connectionless & unreliable:** no handshake, no ACK.

**Ethernet standards:** 10BASE-T (twisted pair, 10 Mbps), 100BASE-TX (Fast), 1000BASE-T (Gigabit), 10GBASE-… (fiber).

### 5.4.3 Link-Layer Switches

**Switch = smart device:** forwards frames based on **MAC addresses**, **transparent** (hosts unaware), **plug-and-play**, **self-learning**, **full duplex** → **no collisions**.

| Device | OSI Layer | Forwards using | Collisions |
|---|---|---|---|
| Hub | 1 | Nothing (repeats to all) | Shared domain ❌ |
| **Switch** | 2 | **MAC address** | Separate per port ✅ |
| Router | 3 | IP address | – |

**Switch table:** `(MAC address, Port, TTL)`

**Self-learning example:**
```
 Hosts: A─p1   B─p2   C─p3   D─p4        Table starts EMPTY

 1) A → D: switch learns "A is on p1". D unknown → FLOOD to p2,p3,p4
 2) D → A: switch learns "D is on p4". A known → forward only to p1
 3) A → D: now D known → forward only to p4  ✅
```

```mermaid
flowchart TD
    F["Frame arrives on port X"] --> L["Learn: src MAC → port X"]
    L --> Q{"Dest MAC in table?"}
    Q -- No --> FL["Flood to all ports except X"]
    Q -- "Yes, port = X" --> DR["Drop (same segment)"]
    Q -- "Yes, port = Y" --> FW["Forward to port Y"]
```

### 5.4.4 Virtual LANs (VLANs)

**Problem with a single LAN:** no traffic isolation (broadcast storms), inefficient switch use, users moving between departments.

**VLAN:** one physical switch behaves like **several logical switches**. Ports grouped by VLAN ID.

```
 ONE physical switch                    Result:
┌──────────────────────────┐        VLAN 10 (CS):    ports 1-4
│ 1  2  3  4 │ 5  6  7  8  │        VLAN 20 (EE):    ports 5-8
│  VLAN 10   │   VLAN 20   │        Broadcast stays INSIDE the VLAN
└──────────────────────────┘        Cross-VLAN traffic → needs a ROUTER
```

**Trunk port:** one link carries traffic of **many VLANs** between switches. Frames get an **802.1Q tag (4 bytes)** with VLAN ID.

```
 Switch 1 [VLAN10 VLAN20] ═══ TRUNK (tagged frames) ═══ [VLAN10 VLAN20] Switch 2
 Ethernet frame:  Dest | Src | [802.1Q TAG: VLAN ID] | Type | Data | CRC
```
✅ Security, traffic isolation, easy management, flexible grouping.

---

## 5.5 A Day in the Life of a Web Page Request

**Scenario:** Student plugs laptop into campus network and opens `www.google.com`.

```mermaid
sequenceDiagram
    participant L as Laptop
    participant R as Gateway Router
    participant D as DNS Server
    participant W as Web Server
    Note over L,R: 1. DHCP (get IP, gateway, DNS, mask)
    L->>R: DHCP Discover (broadcast, UDP 67)
    R-->>L: DHCP Offer → Request → ACK
    Note over L,R: 2. ARP (find router MAC)
    L->>R: ARP Request (who has gateway IP?)
    R-->>L: ARP Reply (MAC)
    Note over L,D: 3. DNS lookup
    L->>D: DNS Query www.google.com
    D-->>L: DNS Reply: IP address
    Note over L,W: 4. TCP + HTTP
    L->>W: SYN
    W-->>L: SYN-ACK
    L->>W: ACK
    L->>W: HTTP GET /
    W-->>L: HTTP 200 OK + page
```

### 5.5.1 DHCP, UDP, IP & Ethernet

**DHCP = Dynamic Host Configuration Protocol** → auto-assigns IP address, subnet mask, default gateway, DNS server. (**DORA** process)

| Step | Message | Details |
|---|---|---|
| **D** | Discover | Client broadcast: src `0.0.0.0:68` → dst `255.255.255.255:67` |
| **O** | Offer | Server proposes IP + lease time |
| **R** | Request | Client accepts one offer |
| **A** | ACK | Server confirms |

- Runs over **UDP** (server port **67**, client port **68**).
- DHCP message → UDP segment → IP datagram → Ethernet frame (dest MAC = `FF-FF-FF-FF-FF-FF`).
- Router (running DHCP server) replies; laptop now knows **IP, gateway, DNS, mask**.

### 5.5.2 DNS and ARP

- Browser needs IP of `www.google.com` → creates **DNS query** (UDP, port 53).
- To send outside subnet, frame goes to the **gateway router's MAC** → laptop runs **ARP** for gateway IP first.
- Gateway replies with its MAC → laptop sends the DNS query frame to the router.

### 5.5.3 Intra-Domain Routing to the DNS Server

- Router forwards the datagram using its **forwarding table**, built by intra-domain protocols (**RIP, OSPF**, and **BGP** between ISPs).
- Reaches the **DNS server** (could be in ISP). DNS server may query root → TLD → authoritative servers.
- DNS reply returns with the **IP of www.google.com**.

### 5.5.4 Web Client-Server Interaction: TCP and HTTP

1. Browser creates a **TCP socket** → **3-way handshake** (SYN, SYN-ACK, ACK) with web server (port 80/443).
2. Sends **HTTP GET** request.
3. Server returns **HTTP response** (web page) → browser renders it.

**Full protocol stack in the request (summary):**

```
 HTTP  → TCP → IP → Ethernet      (web request)
 DNS   → UDP → IP → Ethernet      (name lookup)
 DHCP  → UDP → IP → Ethernet      (configuration)
 ARP   →          → Ethernet      (MAC lookup, no IP)
```

---

## ⚡ One-Page Cheat Sheet

| Topic | Remember |
|---|---|
| Link layer | Hop-to-hop frame delivery; implemented in NIC |
| Services | Framing, MAC, reliability, flow control, error detect/correct |
| Parity | 1 bit; 2-D parity corrects single-bit error |
| Checksum | Sum 16-bit words → 1's complement |
| CRC | D·2ʳ ÷ G, remainder R appended; strongest; used in Ethernet |
| MAC classes | Partitioning · Random access · Taking turns |
| ALOHA | Pure ≈ 18%, Slotted ≈ 37% |
| CSMA/CD | Listen, detect collision, binary exponential backoff |
| DOCSIS | FDM downstream; TDMA + random access request upstream; CMTS |
| MAC address | 48-bit, flat, fixed; broadcast = FF-FF-FF-FF-FF-FF |
| ARP | IP → MAC in same subnet (broadcast request, unicast reply) |
| Ethernet frame | Preamble 8 · Dest 6 · Src 6 · Type 2 · Data 46-1500 · CRC 4 |
| Switch | Self-learning, forwards by MAC, no collisions |
| VLAN | Logical switches; trunk uses 802.1Q tag; inter-VLAN needs router |
| Web request | DHCP → ARP → DNS → TCP handshake → HTTP GET |

**Rule of thumb:** *IP changes network-to-network (end-to-end); MAC changes hop-to-hop.*

*— End of Unit 5 —*

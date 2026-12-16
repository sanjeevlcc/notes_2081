# 📘 UNIT 3: TRANSPORT LAYER — Quick Notes
**Lecture hours:** 6 + 6

**Objectives:** ① Basics of the transport layer ② Compare TCP vs UDP ③ Connectionless vs connection-oriented transport

---

## 3.1 Introduction & Transport-Layer Services

**Transport layer = process-to-process communication** (logical end-to-end link between *apps*).

```
 Host A                                         Host B
┌───────────────┐                          ┌───────────────┐
│ Application   │ <------ messages ------> │ Application   │
├───────────────┤                          ├───────────────┤
│ TRANSPORT     │ <------ segments ------> │ TRANSPORT     │  ← end systems only
├───────────────┤                          ├───────────────┤
│ Network       │ ---- datagrams ---- R ---│ Network       │
├───────────────┤                          ├───────────────┤
│ Link/Physical │                          │ Link/Physical │
└───────────────┘                          └───────────────┘
```

**Services:** multiplexing/demultiplexing, error detection, (TCP only) reliable delivery, flow control, congestion control.

### 3.1.1 Transport vs Network Layer

| Layer | Job | Communication between |
|---|---|---|
| Network (IP) | Host-to-host, best-effort | **Hosts** |
| Transport (TCP/UDP) | Process-to-process | **Processes (apps)** |

🏠 **Analogy:** Two houses, 12 kids each. Ann and Bill collect/distribute mail inside each house (= *transport layer*). The postal service moves mail between houses (= *network layer*). Kids = processes, letters = messages, houses = hosts.

### 3.1.2 Transport Layer in the Internet

```mermaid
flowchart LR
    APP[Application] --> TCP["TCP<br/>reliable, connection-oriented"]
    APP --> UDP["UDP<br/>unreliable, connectionless"]
    TCP --> IP[IP - best effort]
    UDP --> IP
```

| Feature | **TCP** | **UDP** |
|---|---|---|
| Connection | Yes (handshake) | No |
| Reliability | Yes (ACK, retransmit) | No |
| Ordering | Guaranteed | Not guaranteed |
| Flow/Congestion control | Yes | No |
| Header size | 20 bytes (min) | 8 bytes |
| Speed | Slower | Faster |
| Examples | HTTP(S), FTP, SMTP, SSH | DNS, VoIP, video streaming, gaming |

> IP gives **no guarantees** (may lose, duplicate, reorder). TCP builds reliability *on top* of it.

---

## 3.2 Multiplexing & Demultiplexing

- **Multiplexing (sender):** gather data from many sockets, add header (ports) → pass to network.
- **Demultiplexing (receiver):** use header info to deliver segment to the **correct socket**.

```
 App P1   App P2   App P3                 Segment header:
   │        │        │                    ┌──────────┬────────────┐
 [sock]   [sock]   [sock]                 │ Src port │  Dest port │ 16 bits each
   └────────┼────────┘  ← MUX             ├──────────┴────────────┤
        TRANSPORT                         │   application data    │
            │                             └───────────────────────┘
          to IP
```

| Type | Socket identified by | Example |
|---|---|---|
| **UDP** (connectionless demux) | **(Dest IP, Dest port)** | Two clients sending to port 53 land in the *same* DNS socket |
| **TCP** (connection-oriented demux) | **4-tuple** (Src IP, Src port, Dest IP, Dest port) | Two browser tabs to the same server → *different* sockets |

**Example:** Web server (port 80) gets requests from Host A (port 9157) and Host B (port 5775). Each has a different 4-tuple → separate sockets → separate processes/threads.

**Well-known ports:** 80 HTTP · 443 HTTPS · 53 DNS · 25 SMTP · 21 FTP · 22 SSH

---

## 3.3 Connectionless Transport: UDP

**"No frills" protocol:** no handshake, no state, no retransmission. Just add ports + checksum.

✅ Fast, low overhead, no connection delay, no congestion throttling
❌ Can lose or reorder packets

### 3.3.1 UDP Segment Structure (8-byte header)

```
 0                16               31
┌─────────────────┬─────────────────┐
│   Source Port   │    Dest Port    │
├─────────────────┼─────────────────┤
│     Length      │    Checksum     │
├─────────────────┴─────────────────┤
│        Application data           │
└───────────────────────────────────┘
```
Length = header + data (in bytes).

### 3.3.2 UDP Checksum (error detection)

**Steps:** split into 16-bit words → add them → wrap any overflow carry back in → take **1's complement** = checksum.
**Receiver:** add all words + checksum → result must be `1111111111111111`, else error.

**Example:**
```
  0110011001100110
+ 0101010101010101
= 1011101110111011
+ 0000111100001111
= 1100101011001010   ← sum
  0011010100110101   ← checksum (1's complement)
```

---

## 3.4 Principles of Reliable Data Transfer (RDT)

**Goal:** reliable service on top of an unreliable channel (bit errors, loss, reordering).

**Tools used:** checksum · ACK/NAK · sequence numbers · timer · retransmission · pipelining

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver
    S->>R: pkt0
    R-->>S: ACK0
    S-xR: pkt1 (lost)
    Note over S: timeout...
    S->>R: pkt1 (retransmit)
    R-->>S: ACK1
```

**Stop-and-wait:** send 1 packet, wait for ACK → *very low utilization*.
Utilization U = (L/R) / (RTT + L/R).
*Example:* L = 8000 bits, R = 1 Gbps, RTT = 30 ms → L/R = 8 µs → U ≈ 0.00027 (0.027%) ❌

**Fix = Pipelining:** send many packets without waiting → needs larger sequence numbers + buffering. Two approaches: **GBN** and **SR**.

### 3.4.1 Go-Back-N (GBN)

- **Sender window size N**; up to N unACKed packets in flight.
- **Cumulative ACK:** ACK(n) = all packets up to n received.
- **One timer** (oldest unACKed packet). On timeout → **resend ALL unACKed packets**.
- **Receiver:** accepts only in-order; discards out-of-order, re-ACKs last in-order packet. No receiver buffer needed.

```
Window N = 4
 sent&ACKed │ [ 4  5  6  7 ] │ not usable yet
            │  ← window →    │
         send_base      nextseqnum
```

**Example:** Sender sends pkt 0,1,2,3. Pkt 2 lost.
```
S: 0 1 2✗ 3   → R: ACK0, ACK1, (3 discarded) ACK1
Timeout → S resends 2, 3 (and any later unACKed)
```

### 3.4.2 Selective Repeat (SR)

- **Individual ACK** for each packet.
- **Receiver buffers** out-of-order packets, delivers in order later.
- Sender has **a timer per packet** → retransmits **only the lost one**.
- Receiver window also size N.

**Example:** same loss of pkt 2:
```
S: 0 1 2✗ 3   → R: ACK0, ACK1, ACK3 (buffers 3)
Timeout → S resends ONLY 2 → R delivers 2,3 to app
```

| | **GBN** | **SR** |
|---|---|---|
| ACK type | Cumulative | Individual |
| Receiver buffer | No | Yes |
| On loss | Resend all from lost pkt | Resend only lost pkt |
| Timers | 1 | 1 per packet |
| Complexity | Simple | Higher |

> ⚠️ SR rule: window size ≤ **½ of sequence number space** (avoids confusing old and new packets).

---

## 3.5 Connection-Oriented Transport: TCP

**Features:** point-to-point · reliable, in-order **byte stream** · full duplex · pipelined · connection-oriented · flow + congestion control.

### TCP Segment (20-byte min header)

```
 0                    16                   31
┌─────────────────────┬─────────────────────┐
│     Source Port     │      Dest Port      │
├─────────────────────┴─────────────────────┤
│           Sequence Number (32)            │
├───────────────────────────────────────────┤
│        Acknowledgment Number (32)         │
├──────┬────────┬─────────┬─────────────────┤
│ HLen │ Flags  │ (URG ACK PSH RST SYN FIN) │
│      │        │         │ Receive Window  │ ← flow control
├──────┴────────┴─────────┼─────────────────┤
│        Checksum         │  Urgent ptr     │
├─────────────────────────┴─────────────────┤
│           Options  /  Data                │
└───────────────────────────────────────────┘
```
- **Seq no.** = byte-stream number of first byte in segment.
- **ACK no.** = next byte expected (cumulative).

**Example:** Host A sends 500 bytes starting at seq=42 → B replies **ACK = 542**.

### Connection Management

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: 3-Way Handshake
    C->>S: SYN, seq=x
    S->>C: SYN+ACK, seq=y, ack=x+1
    C->>S: ACK, ack=y+1
    Note over C,S: Data transfer
    Note over C,S: Close (4-way)
    C->>S: FIN
    S->>C: ACK
    S->>C: FIN
    C->>S: ACK
```

### 3.5.1 Round-Trip Time (RTT) Estimation & Timeout

Timeout must be **> RTT** but not too long (slow recovery) or too short (premature retransmit).

```
EstimatedRTT = (1 − α)·EstimatedRTT + α·SampleRTT      α = 0.125
DevRTT       = (1 − β)·DevRTT + β·|SampleRTT − EstimatedRTT|   β = 0.25
TimeoutInterval = EstimatedRTT + 4·DevRTT
```
(SampleRTT is **not** measured for retransmitted segments — Karn's algorithm.)

**Example:** EstimatedRTT = 100 ms, DevRTT = 10 ms, SampleRTT = 120 ms
- DevRTT = 0.75×10 + 0.25×|120−100| = **12.5 ms**
- EstimatedRTT = 0.875×100 + 0.125×120 = **102.5 ms**
- Timeout = 102.5 + 4×12.5 = **152.5 ms**

### 3.5.2 TCP Reliable Data Transfer

Combines **GBN + SR ideas**: cumulative ACKs, single timer, but receivers usually buffer out-of-order segments.

| Event | TCP action |
|---|---|
| Data received in order, previous ACKed | Delayed ACK (wait ≤500 ms) |
| In-order data, one ACK pending | Send single cumulative ACK |
| Out-of-order (gap detected) | Send **duplicate ACK** immediately |
| Timeout | Retransmit **only the oldest** unACKed segment, restart timer |
| **3 duplicate ACKs** | **Fast retransmit** (don't wait for timeout) |

**Fast Retransmit example:**
```
Sender: seg1 seg2 seg3✗ seg4 seg5 seg6
Receiver: ACK3 (for 1-2) , ACK3 , ACK3 , ACK3   ← 3 dup ACKs
Sender immediately resends seg3
```

### 3.5.3 Flow Control

**Goal:** sender must not overflow **receiver's buffer** (matches speed of sender to receiver's reading speed).

```
Receiver buffer:
┌─────────────────────────────────────────┐
│ buffered data │      free space = rwnd  │  ← advertised in TCP header
└─────────────────────────────────────────┘
rwnd = RcvBuffer − (LastByteRcvd − LastByteRead)
Sender keeps:  LastByteSent − LastByteAcked ≤ rwnd
```

**Example:** RcvBuffer = 4096 B, 1000 B received but not yet read → **rwnd = 3096 B**. If rwnd = 0, sender sends 1-byte probes.

> **Flow control** = protects the *receiver*. **Congestion control** = protects the *network*.

---

## 3.6 TCP Congestion Control

**Congestion:** too many sources sending too fast → router queues overflow → loss & delay.

Sender limit: `LastByteSent − LastByteAcked ≤ min(cwnd, rwnd)`

**Approach:** end-to-end. Loss = congestion signal. **AIMD** = **A**dditive **I**ncrease, **M**ultiplicative **D**ecrease.

### Three Phases

| Phase | Behavior |
|---|---|
| **1. Slow Start** | cwnd = 1 MSS, **doubles every RTT** (exponential) until `ssthresh` |
| **2. Congestion Avoidance** | cwnd += 1 MSS per RTT (**linear**) |
| **3. Loss reaction** | see below |

**Loss reaction:**

| Loss event | **TCP Tahoe** | **TCP Reno** |
|---|---|---|
| **Timeout** | ssthresh = cwnd/2, cwnd = 1, slow start | same |
| **3 dup ACKs** | ssthresh = cwnd/2, cwnd = 1, slow start | ssthresh = cwnd/2, cwnd = ssthresh (+3), **Fast Recovery** → congestion avoidance |

### State Machine

```mermaid
stateDiagram-v2
    [*] --> SlowStart
    SlowStart --> SlowStart: new ACK, cwnd += MSS
    SlowStart --> CongAvoid: cwnd >= ssthresh
    CongAvoid --> CongAvoid: new ACK, cwnd += MSS²/cwnd
    SlowStart --> SlowStart: timeout (ssthresh=cwnd/2, cwnd=1)
    CongAvoid --> SlowStart: timeout (ssthresh=cwnd/2, cwnd=1)
    CongAvoid --> FastRecovery: 3 dup ACKs
    SlowStart --> FastRecovery: 3 dup ACKs
    FastRecovery --> CongAvoid: new ACK
    FastRecovery --> SlowStart: timeout
```

### cwnd Graph (Reno) — "Sawtooth"

```
cwnd
 16 |                         /\
 12 |                        /  \  3 dup ACKs
  8 |           ● ssthresh=8/    \→ ssthresh=8, cwnd=8
  6 |          /|                 \      /
  4 |        /  |                  \   /      (linear growth)
  2 |      /    |  Slow start       \/
  1 |____/______|_____________________________ time (RTT)
      exponential  |   linear (congestion avoidance)
```

**Numeric example (Tahoe, ssthresh = 8):**

| RTT | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|
| cwnd (MSS) | 1 | 2 | 4 | 8 | 9 | 10 | 11 | 12 |
| Phase | SS | SS | SS | SS→CA | CA | CA | CA | CA |

Timeout at cwnd = 12 → **ssthresh = 6, cwnd = 1** → slow start again.
3 dup ACKs at cwnd = 12 (Reno) → **ssthresh = 6, cwnd = 6 (+3 = 9)**, then linear growth.

> **Fairness:** with AIMD, N TCP connections sharing a bottleneck of rate R each get ≈ R/N.

---

## ⚡ One-Page Cheat Sheet

| Topic | Remember |
|---|---|
| Transport vs Network | Process-to-process vs host-to-host |
| Mux/Demux | UDP: (dest IP, port) · TCP: 4-tuple |
| UDP | 8-byte header, checksum, no reliability |
| Checksum | Sum 16-bit words → 1's complement |
| GBN | Window N, cumulative ACK, resend all from loss |
| SR | Individual ACK, buffer, resend only lost |
| TCP handshake | SYN → SYN-ACK → ACK |
| Timeout | EstRTT + 4·DevRTT |
| Fast retransmit | 3 duplicate ACKs |
| Flow control | rwnd (receiver's free buffer) |
| Congestion control | Slow start → CA (AIMD) → Tahoe/Reno recovery |

**Rule of thumb:** UDP = speed, TCP = reliability.

*— End of Unit 3 —*

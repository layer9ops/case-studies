# Case 01 — "Ping is green, throughput is dead"

**Finding and fixing intermittent throughput collapse between two hosting providers**

| | |
|---|---|
| **Problem** | Users reported random slowdowns, sometimes to near zero. Uptime checks and ping were green. |
| **Root cause** | A congested, oversold network at the backend hosting provider, plus per-flow stalls on the long-haul path to it. |
| **Fix** | Backend moved to a provider picked by measurement and placed behind a CDN, with the old path kept as a fallback. |
| **Result** | End-to-end throughput went from **20–80 Mbit/s** to **250–450 Mbit/s**; the new path holds a flat 33–50 ms RTT. |
| **Stack** | bash, systemd timers, curl, mtr, ss, Telegraf, InfluxDB 2, Grafana, Docker, BBR, ufw, CDN origin rules |

---

## 1. Context

A small service runs on two nodes. An **edge node** sits close to the users. A **backend node** sits in an EU data center, and the two are linked by an encrypted TCP tunnel. Both are budget VPS instances (about €7/month each). The service has no dedicated network engineer.

## 2. Symptom

- Users said that "sometimes nothing loads", then a few minutes later it was fine again.
- Uptime monitoring was green, and ping between the nodes looked normal.
- Every manual test run after a complaint came back fine, so the problem could not be reproduced.

A reachability check only answers *"is the server up?"*. Users needed a different answer: *"does a real transfer over the real path complete at a usable speed right now?"* Nothing was measuring that.

## 3. Approach: measure the path, capture the moment

Two things were added:

1. **Scheduled probes every 5 minutes.** Each probe is a real transfer over each segment of the path, written both to CSV and to InfluxDB.
2. **An automatic incident snapshot.** When a probe falls below a threshold, a diagnostic bundle is collected at that moment, while the problem is still happening.

```mermaid
flowchart LR
    T[systemd timer<br/>every 5 min] --> P[probe.sh]
    P --> A[local baseline<br/>download from nearby mirror]
    P --> B[TCP connect<br/>to backend]
    P --> C[download<br/>through tunnel]
    P --> D[backend → CDN<br/>direct speed test]
    A & B & C & D --> W[(InfluxDB + CSV)]
    W --> G[Grafana dashboard]
    C -->|below threshold| S[collect-incident.sh]
    S --> S1[mtr to backend]
    S --> S2[ss -ti: cwnd, rtt, retransmits]
    S --> S3[curl timing breakdown<br/>DNS · connect · TLS · TTFB]
    S --> S4[same transfer on<br/>alternative paths]
    S1 & S2 & S3 & S4 --> R[incident report]
```

Each probe isolates one segment. If the **local baseline** is slow, the problem is the edge node's own uplink. If **TCP connect** is slow, it is the path to the backend. If only the **tunnel transfer** is slow, it is the path or the backend under load. The **backend → CDN** probe shows the health of the backend provider's network independently of the rest.

## 4. Diagnosis: what was ruled out

The most useful part of the investigation was ruling out wrong answers early.

| Hypothesis | Evidence | Verdict |
|---|---|---|
| Edge node uplink is the bottleneck | Local baseline held at 400–965 Mbit/s, even while the tunnel was slow | ❌ ruled out |
| DNS or configuration error | Failures were intermittent, and configuration did not change between good and bad runs | ❌ ruled out |
| Probes under-report speed | **Partly true.** 2 MB probes never left TCP slow start and topped out around 16 Mbit/s. Probes were raised to 10 MB. | ⚠️ measurement fixed |
| iperf3 numbers are accurate | Short tests were capped by 1-second rounding of elapsed time | ⚠️ dropped as a metric |
| **Backend provider network** | Its own direct speed to a CDN: mean **160 Mbit/s**, min **6 Mbit/s**, ~5% of probes failed outright. Upload was 24–196 Mbit/s, with packet loss in the evenings. | ✅ **root cause** |
| **Long-haul path to the backend** | Incident snapshots showed individual flows stalling: cwnd collapsing, retransmits climbing, TTFB of 3–8 s, while new connections still opened | ✅ **contributing** |

The snapshots were the turning point. Each one showed the slow flow at the moment it happened, with `ss -ti` numbers and an `mtr` trace beside it. Without them, every complaint would have ended in "can't reproduce".

## 5. Solution

```mermaid
flowchart TB
    subgraph BEFORE["Before"]
        direction LR
        U1([Users]) --> E1[Edge node]
        E1 -- "long-haul path<br/>per-flow stalls" --> B1[Backend · provider A<br/>congested network]
        B1 --> I1((Internet))
    end
    subgraph AFTER["After"]
        direction LR
        U2([Users]) --> E2[Edge node]
        E2 -- "short hop" --> CDN[CDN edge PoP]
        CDN -- "CDN backbone" --> B2[Backend · provider B<br/>chosen by measurement]
        B2 --> I2((Internet))
        E2 -. "fallback path" .-> B1b[Old backend · provider A]
    end
    BEFORE ~~~ AFTER
    style B1 fill:#f9bebe,stroke:#c0392b,color:#1a1a1a
    style B2 fill:#caecc8,stroke:#27ae60,color:#1a1a1a
    style CDN fill:#cce3fd,stroke:#2e86de,color:#1a1a1a
```

1. **New backend provider chosen by measurement, not by price list.** Before migrating, the candidate was tested for 1 hour: upload, ping under load, and speed to a CDN at peak hours. Result: 1.4–1.5 Gbit/s down, 240–600 Mbit/s up, 4 ms to the CDN, 0% loss.
2. **Backend placed behind a CDN.** The edge node now makes a short hop to a nearby CDN point of presence. The long haul runs over the CDN backbone instead of the problematic public path.
3. **Origin locked down.** The backend firewall accepts the service port only from published CDN ranges. SSH accepts keys only. The backend IP is not exposed.
4. **Rollout with a canary.** Two users were moved first and their connections checked in the logs. Then everyone was switched in one configuration change. The old backend stayed configured as a fallback, so rollback is a single change.
5. **TCP tuning.** BBR congestion control was enabled on all nodes.

## 6. Result

| Metric | Before | After |
|---|---|---|
| End-to-end throughput (tunnel probe) | 20–80 Mbit/s, frequent drops | **250–450 Mbit/s**, peaks near 590 |
| Backend → CDN, mean | 160 Mbit/s | **673 Mbit/s** |
| Backend → CDN, minimum | 6 Mbit/s | **203 Mbit/s** |
| Failed backend probes | ~5% | **0%** |
| Path RTT between nodes | 46–127 ms, evening spikes | **33–50 ms, flat** |
| TTFB outliers (3–8 s) | several per day | **rare** |
| Monthly cost | ~€7 | **~€7** |

![Probe throughput before and after](images/speed-7d.png)
*Probe throughput. The end-to-end line (orange) steps up when the backend moves to provider B; provider B's own speed to the CDN (yellow) is about 4× provider A's (green).*

![Ping RTT between nodes](images/rtt-7d.png)
*RTT between nodes. The new path (edge → CDN, orange) runs a flat 33–50 ms. The old path to backend A ranged 46–127 ms over the same week, with evening spikes.*

Users who had been reporting slowdowns confirmed that calls and video were stable.

## 7. Takeaways

1. **Measure the path, not reachability.** Ping and uptime checks answered a question nobody was asking.
2. **Capture diagnostics automatically at the moment of failure.** For intermittent problems, the snapshot is the evidence.
3. **Check your measurements first.** A probe that is too small, or a tool that rounds badly, reports a problem that does not exist.
4. **Choose providers by measurement.** Two VPS plans with identical specs and prices delivered a 4× difference in real throughput.
5. **Always keep a rollback path.** The migration was boring precisely because the old route stayed configured.

---

*The monitoring toolkit used here is open source: [pathwatch](https://github.com/layer9ops/pathwatch).*
*The story behind this case, as an article: [Ping was green, throughput was dead](https://dev.to/layer9ops/ping-was-green-throughput-was-dead-catching-an-intermittent-network-problem-between-two-vps-c86) on dev.to.*
*Details are anonymized: addresses, provider names, and system names are omitted or changed.*

# Backend Engineering Behind a Mega Game Launch (GTA VI case study)

> Study notes for the YouTube video on the backend engineering of a GTA VI-scale launch (Chapters: https://www.youtube.com/watch?v=jew1k1PjTkY).
>
> **How these notes were made:** structured from the video's chapter list plus standard system-design knowledge for each topic. Numbers are illustrative worked examples, not Rockstar's real figures. Where you hear a specific number or claim in the video, add it in the `My notes from the video` blocks.

---

## Why I'm writing this

Came across a great video on how GTA 6 works under the hood. Much appreciated, work by **Caleb Curry**. 

Feeling excited for the first time to learn how one of the most anticipated games works, before even playing it.

---

## Table of contents

1. [The peak load problem](#1-the-peak-load-problem-0217)
2. [ISP edge caching](#2-isp-edge-caching-0854)
3. [Throttling](#3-throttling-1613)
4. [Load shifting](#4-load-shifting-1751)
5. [Gameplay with partial downloads](#5-gameplay-with-partial-downloads-2211)
6. [Patches](#6-patches-2333)
7. [Change delivery](#7-change-delivery-2431)
8. [Beyond download](#8-beyond-download-2918)
9. [Activation, sign-in, and DRM](#9-activation-sign-in-and-drm-3006)
10. [Checking game ownership](#10-checking-game-ownership-3224)
11. [TPS and Little's Law](#11-tps-and-littles-law-3635)
12. [Reducing failure](#12-reducing-failure-3954)
13. [Little's Law example](#13-littles-law-example-4304)
14. [Telemetry and other online capabilities](#14-telemetry-and-other-online-capabilities-4534)
15. [Cheat sheet and interview takeaways](#15-cheat-sheet-and-interview-takeaways)

---

## Big picture

A AAA launch is a **thundering herd** problem: millions of people want the same ~100+ GB of data and the same auth/ownership checks at the same minute. The engineering goal is to flatten and absorb that spike across three planes:

```
            LAUNCH DAY DEMAND
                  |
   +--------------+---------------+
   |              |               |
 DATA PLANE   CONTROL PLANE   OBSERVABILITY
 (downloads)  (login, DRM,    (telemetry,
              ownership)       metrics)
   |              |               |
 CDN + ISP     Capacity math   Sampling +
 edge caches   (Little's Law)  async pipelines
 + scheduling  + graceful
               degradation
```

Core principle: **move bytes close to users, spread demand over time, and keep the critical path (auth/ownership) tiny and resilient.**

---

## 1. The peak load problem (02:17)

**Problem:** Demand is not smooth. A launch creates a sharp spike at a known time (release moment, pre-load unlock).

- Average load is irrelevant; **peak load** sizes the system.
- Total data = users x game size. Example: 10M players x 150 GB = **1.5 EB** (exabytes) moved in days.
- Origin servers can never serve that directly. Bandwidth at the origin would need to be multiple Tbps.

**Why peaks are dangerous**
- Retry storms: failures cause clients to retry, which multiplies load.
- Shared bottlenecks: DNS, auth, license servers, payment/entitlement DBs.
- Cascading failure: one overloaded dependency drags down upstream services.

**Levers to tame the peak** (each is a following chapter)
| Lever | Idea |
|---|---|
| Edge caching | Serve bytes from near the user, not the origin |
| Throttling | Cap rate so the system stays inside capacity |
| Load shifting | Move demand to other times (pre-load) |
| Partial downloads | Start playing before the full download finishes |
| Delta patches | Send only what changed |

**My notes from the video:**
-

---

## 2. ISP edge caching (08:54)

**Idea:** Place cache servers **inside ISP networks** (or at peering points) so most game bytes never cross the wider internet.

```
Without edge cache:
 Player --> ISP --> Transit/Internet --> CDN --> Origin
                    (congested, costly)

With ISP edge cache:
 Player --> ISP [Edge cache box] ---(cache miss only)---> CDN --> Origin
            ^ hit ratio ~90%+ for popular content
```

**Why it works**
- Game files are **static, immutable, huge, and identical for everyone**, so they have a near-perfect cache hit ratio.
- Content is addressed by hash/version, so it can be cached "forever".
- ISPs benefit too: less transit traffic, lower cost, happier customers. Hence they host the boxes (Netflix Open Connect, Steam/Akamai-style models are the same pattern).

**Design details**
- **Cache fill:** edge boxes are pre-populated **off-peak** (before launch), so launch day is mostly hits.
- **Chunking:** game split into fixed-size chunks (e.g., 1-4 MB), each with a content hash. Enables resume, dedup, parallel fetch, and partial caching.
- **Hot/cold:** popular chunks (first level, launcher) pinned; rare chunks fetched on demand.
- **Steering:** DNS / manifest tells the client which edge to use; fall back to regional CDN, then origin.
- **Health checking:** client or steering layer drops unhealthy edges quickly.

**Key metric:** cache hit ratio. At 95% hit ratio, origin sees only 5% of the traffic, a 20x reduction.

**My notes from the video:**
-

---

## 3. Throttling (16:13)

**Idea:** Deliberately limit throughput so the system stays healthy instead of collapsing.

**Where throttling happens**
- **Client-side:** download client caps concurrent connections / bandwidth.
- **Server-side:** per-user, per-IP, per-region rate limits.
- **Global:** an overall budget (e.g., total Tbps from origin).

**Common algorithms**
- Token bucket (allows bursts up to bucket size, then steady rate)
- Leaky bucket (smooth constant output)
- Sliding window counters

**Why throttle when you "want" users to download fast?**
- A slow-but-steady download beats a failed one. Overload causes timeouts, which cause retries, which cause more overload (congestion collapse).
- Fairness: stops a few fast clients from starving the rest.
- Protects shared dependencies (auth, DB).

**Good practices**
- Return `429 Too Many Requests` with `Retry-After`.
- Clients use **exponential backoff + jitter** (jitter prevents synchronized retries).
- Dynamic throttling: tighten/loosen based on live health signals.

```
backoff = min(cap, base * 2^attempt)
sleep(random(0, backoff))        # "full jitter"
```

**My notes from the video:**
-

---

## 4. Load shifting (17:51)

**Idea:** Instead of handling the whole demand at T0, **move it earlier** or spread it over a window.

**Techniques**
- **Pre-load:** users download encrypted game files days before release. At launch, only a small **unlock key** is delivered.
- **Staggered unlock / regional rollout:** different regions unlock at different times (follows midnight local time), smoothing the spike.
- **Scheduled / off-peak downloads:** nudge users to download at night.
- **Queueing / waiting rooms:** admit users in controlled batches.

```
Demand without shifting:        With pre-load:
  |      /\                       |  ____________
  |     /  \                      | /            \___
  |____/    \____                 |/ (flat, spread out)
     launch                          pre-load window
```

**Key insight:** pre-load turns "150 GB x 10M at T0" into "a few KB key x 10M at T0". The hard problem moves from bandwidth to **key distribution + auth**, which is far smaller (see chapters 9-13).

**Trade-offs**
- Encrypted pre-load needs trustworthy key release and anti-leak measures.
- Some users still won't pre-load, so you must still capacity-plan for them.

**My notes from the video:**
-

---

## 5. Gameplay with partial downloads (22:11)

**Idea:** Let players start before 100% is downloaded (streaming installs).

**How**
- Order the game's data by **play-order priority**: launcher, first mission/area, core assets first; later areas and optional content after.
- Maintain a **dependency map**: what chunks does each level/area need?
- Game requests missing chunks **on demand** with highest priority (priority queue overrides background download).

**Benefits**
- Reduces "time to first play", the user-visible metric.
- Spreads bandwidth demand over a longer period (a form of load shifting).

**Challenges**
- Missing asset mid-play (stutter, pop-in). Need fallbacks / loading screens.
- Install layout must be repackaged to match play order.
- Disk I/O and decompression contention while downloading + playing.

**My notes from the video:**
-

---

## 6. Patches (23:33)

**Problem:** A day-one patch can be huge and everyone needs it at the same time, again a thundering herd.

**Why patches are tricky**
- Everyone is forced onto the new version before they can play (esp. online games).
- Naive approach: re-download changed **whole files**. Game archives are large packed files, so a tiny change might force re-downloading GBs.

**Mitigations**
- Ship the day-one patch **inside** the pre-load build when possible (bake it in before release).
- Use **delta / diff patching** (next chapter).
- Roll out patches progressively (canary %, then ramp) with a kill switch.

**My notes from the video:**
-

---

## 7. Change delivery (24:31)

How to deliver only **what changed**.

**Approaches**
| Approach | How | Pros | Cons |
|---|---|---|---|
| Whole-file replace | Replace changed files | Simple | Wasteful for big pack files |
| Binary delta (e.g., bsdiff/xdelta style) | Send diff between old and new bytes | Tiny patches | CPU-heavy to apply; needs exact old version |
| **Chunk-level content-addressed sync** | Split into chunks by hash; fetch only chunks whose hash changed | Works across any old version, dedupes, CDN-cacheable | Depends on chunk boundaries |
| Content-defined chunking (rolling hash) | Chunk boundaries follow content, not offsets | Insertions don't shift all chunks | More complex |

**Manifest-based flow**
```
Client: has manifest vN  (list of chunk hashes)
Server: publishes manifest vN+1
Client: diff manifests -> list of missing chunk hashes
Client: fetch only those chunks (from edge cache)
Client: verify hash of each chunk -> assemble files
```

**Why chunk-level wins at scale**
- Same chunk served to everyone -> **highly cacheable** (fits the edge-cache strategy).
- Resumable, parallel, verifiable (hash = integrity check, no need to trust the network).
- Works for users who skipped intermediate versions.

**Design tip:** pack files so that frequently changing data is separated from stable data; this makes deltas small.

**My notes from the video:**
-

---

## 8. Beyond download (29:18)

Downloading is only the first hurdle. The next bottlenecks are **online services**:

- Sign-in / account services
- Activation & DRM
- Ownership / entitlement checks
- Matchmaking, game servers (for online modes)
- Telemetry ingestion
- Store / payments

Key shift in thinking: the data plane is cacheable and scales with CDNs; the **control plane is stateful and per-user**, so it needs careful capacity math (chapters 11-13).

**My notes from the video:**
-

---

## 9. Activation, sign-in, and DRM (30:06)

**Flow at launch**
```
Launcher -> Sign in (identity) -> Check entitlement (do you own it?)
         -> Obtain license / decryption key -> Unlock & start game
```

**Components**
- **Authentication:** OAuth2/OIDC-style tokens; short-lived access + refresh tokens.
- **Entitlement service:** "does account X own product Y?"
- **DRM / licensing:** ties the game to an account/device; may require periodic online re-validation.
- **Key release:** decryption key for pre-loaded content is delivered at the unlock moment.

**Design tensions**
- Strong DRM vs. user experience (always-online checks hurt offline play and add failure points).
- Security vs. availability: if the license server is down, can people still play?

**Important idea:** make the check **cacheable and offline-tolerant** where possible, e.g., a signed license token valid for N days that the client verifies locally with a public key, so no server call is needed on every launch.

**My notes from the video:**
-

---

## 10. Checking game ownership (32:24)

**Naive design:** every launch -> call entitlement DB -> answer. At launch peak, that DB takes the hit.

**Better designs**
1. **Signed entitlement tokens (JWT-like):** server signs "user U owns product P until T". Clients and services verify the signature without calling the DB.
2. **Cache entitlements** (Redis/in-memory) keyed by user, with sensible TTL. Ownership rarely changes, so a high hit ratio.
3. **Read replicas / sharding** by user ID to spread load.
4. **Pre-compute / pre-warm:** for pre-orders, ownership is known ahead of time, so push entitlements to caches before launch.
5. **Fail-open vs fail-closed policy:** if the check fails, do you allow play? For a paid game with a recent valid token, failing open for a grace period avoids a mass outage.

```
Client --> Edge/API gateway --> Entitlement cache --(miss)--> Entitlement DB
                                  ^ 99% hits
```

**Pitfalls**
- Cache invalidation on refunds/chargebacks (use short TTL or revocation list).
- Hot keys (everyone checks the same product): the product-level data is tiny and can be cached at the edge.

**My notes from the video:**
-

---

## 11. TPS and Little's Law (36:35)

**TPS** = transactions per second the service must handle.

**Little's Law:**

```
L = lambda x W
```
- `L` = average number of requests **in the system** (concurrency)
- `lambda` = arrival rate (requests/sec = TPS)
- `W` = average time each request spends in the system (latency, seconds)

**Why it matters:** it links throughput, latency, and concurrency, with no assumptions about distributions (works for any stable system).

**Three ways to use it**
- Need `L` (how many concurrent connections/threads/DB connections)? `L = TPS x latency`.
- Know capacity `L` and latency `W`? Max TPS = `L / W`.
- Latency doubles -> concurrency needed doubles (same TPS). This is how slow dependencies cause **thread/connection pool exhaustion**.

**Important:** if `lambda x W` exceeds available `L` (pool size, threads, DB connections), the system saturates: queues grow, latency rises, which raises `L` further (a death spiral).

**My notes from the video:**
-

---

## 12. Reducing failure (39:54)

Techniques to keep the control plane up under extreme load:

| Technique | What it does |
|---|---|
| **Reduce latency (W)** | Lower `W` -> lower concurrency needed. Cache, co-locate, avoid chained calls |
| **Reduce calls (lambda)** | Signed tokens, client-side caching, batching |
| **Timeouts** | Never wait forever; bound `W` |
| **Retries w/ backoff + jitter** | Avoid retry storms |
| **Circuit breakers** | Stop calling a failing dependency; fail fast |
| **Bulkheads** | Isolate pools per dependency so one slow service can't eat all threads |
| **Load shedding** | Reject excess traffic early (cheaply) to protect the core |
| **Graceful degradation** | Disable non-essentials (e.g., skip telemetry, skip social features) to protect login/play |
| **Queues / waiting rooms** | Admit at a controlled rate |
| **Idempotency** | Safe to retry without double effects |
| **Capacity headroom + load tests** | Test at 2-3x expected peak before launch |
| **Feature flags / kill switches** | Turn off risky features instantly |

**Principle:** "Fail small, fail fast, fail independently." Prefer a degraded experience over a total outage.

**My notes from the video:**
-

---

## 13. Little's Law example (43:04)

Worked example (illustrative numbers, not from the video):

**Scenario:** 5 million players try to sign in during a 10-minute window, evenly spread.

```
lambda = 5,000,000 / 600 s ~= 8,333 requests/sec
```

If each auth+ownership request takes **W = 200 ms = 0.2 s**:

```
L = 8,333 x 0.2 ~= 1,667 concurrent in-flight requests
```

If each server instance handles 100 concurrent requests:
```
instances needed = 1,667 / 100 ~= 17  (+ headroom, say 2-3x -> ~35-50)
```

**Now see how latency affects it** (dependency slows to 2 s):
```
L = 8,333 x 2 = 16,667 concurrent  -> 10x more capacity needed
```
Same traffic, 10x the concurrency. That is why a slow DB causes pool exhaustion and outages.

**Improve with caching:** if 95% of checks hit a 5 ms cache and 5% go to the 200 ms DB:
```
W_avg = 0.95 x 0.005 + 0.05 x 0.2 = 0.01475 s
L = 8,333 x 0.01475 ~= 123 concurrent
```
~13x fewer concurrent requests than the uncached version, which shows why caching/tokens are the main reliability tools.

**Peak burst caveat:** real arrivals are bursty (not even). Size for the peak second (or p99 burst), not the average.

**My notes from the video:**
-

---

## 14. Telemetry and other online capabilities (45:34)

**Telemetry** = gameplay/performance/crash/analytics data sent from clients.

**Challenges**
- Millions of clients x events/sec = enormous write volume.
- Must **never** hurt gameplay or login.

**Design**
- **Client-side batching & sampling:** send events in batches, sample non-critical events (e.g., 1-10%).
- **Async, fire-and-forget:** use a message queue (Kafka-style) between ingestion and processing.
- **Priority tiers:** crashes/security events high priority; verbose analytics droppable.
- **Backpressure + load shedding:** telemetry is the first thing to degrade under stress.
- **Separate infrastructure** from auth/ownership so an analytics spike can't take down login (bulkhead).
- **Pipeline:** client -> edge ingest -> queue -> stream processing -> storage/warehouse -> dashboards/alerts.

**Other online capabilities** (cloud saves, matchmaking, store, social, live events) should each be:
- Independently scalable
- Behind feature flags
- Safe to disable without breaking core play

**Observability for launch day:** golden signals (latency, traffic, errors, saturation), SLOs, real-time dashboards, on-call runbooks, canary releases.

**My notes from the video:**
-

---

## 15. Cheat sheet and interview takeaways

### One-line summary per chapter
| Chapter | One-liner |
|---|---|
| Peak load | Size for the spike, not the average; retries amplify it |
| ISP edge caching | Put immutable chunks inside ISPs for ~90%+ hit ratio |
| Throttling | Controlled slowness beats uncontrolled failure; backoff + jitter |
| Load shifting | Pre-load encrypted files; release only a small key at launch |
| Partial downloads | Order data by play order, prioritize on-demand chunks |
| Patches | Bake day-one patch into pre-load; roll out progressively |
| Change delivery | Content-addressed chunks + manifests for tiny, cacheable deltas |
| Beyond download | Control plane (auth/DRM) becomes the new bottleneck |
| Activation/DRM | Signed offline-tolerant licenses reduce server calls |
| Ownership | Signed tokens + caches + pre-warm; decide fail-open policy |
| Little's Law | L = lambda x W; latency spikes explode concurrency |
| Reducing failure | Timeouts, breakers, bulkheads, shedding, degradation |
| Telemetry | Sample, batch, async, isolate; first to be shed |

### Reusable system-design patterns from this case study
1. **Move work off the critical path** (pre-load, pre-warm, async telemetry).
2. **Make heavy things cacheable** (immutable, content-addressed, versioned).
3. **Replace per-request server calls with signed, verifiable tokens.**
4. **Capacity-plan with Little's Law**, then add 2-3x headroom.
5. **Isolate failure domains** (bulkheads) and **degrade gracefully**.
6. **Protect yourself from your own clients** (backoff, jitter, throttling).

### Likely interview questions this prepares you for
- "Design a system to distribute a 150 GB game to 10M users on launch day."
- "How would you prevent a thundering herd on your auth service?"
- "Explain Little's Law and how you'd use it for capacity planning."
- "How do you design retries safely?"
- "How would you deliver a patch efficiently to millions of clients?"
- "Fail-open or fail-closed for an entitlement check, and why?"

### Link to your SRE/observability background
- Little's Law = the math behind connection-pool/thread-pool saturation you see in APM (Dynatrace response time vs. concurrency).
- Golden signals + SLOs + canary/kill-switch = standard SRE launch-readiness checklist.
- Kafka/MQ-style queues = natural decoupling for telemetry ingestion.

---

## Further reading / to explore
- Little's Law (Wikipedia) and the "Queueing theory for engineers" intro
- Google SRE Book: Handling Overload, Addressing Cascading Failures
- AWS Builders' Library: Timeouts, retries, and backoff with jitter
- Netflix Open Connect (ISP-embedded cache appliances) overview
- Content-defined chunking / rsync algorithm / casync

## Video reference
Source: https://www.youtube.com/watch?v=jew1k1PjTkY
Credit: Caleb Curry, thanks for the excellent breakdown.

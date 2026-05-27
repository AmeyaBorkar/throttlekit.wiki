# Overload, fairness, and DDoS

Admission-control primitives that sit *upstream* of the per-key limiters, plus the fixed-memory sketches for surviving a flood.

## Adaptive load-shedding

**`adaptiveThrottle`** — Google-SRE [client-side adaptive throttling](https://sre.google/sre-book/handling-overload/). A client that keeps hammering an overloaded backend only deepens the overload; this sheds a growing fraction *locally* based on the backend's recent accept rate:

```ts
import { adaptiveThrottle } from "throttlekit";

const throttle = adaptiveThrottle({ k: 2 }); // shed once sending > 2× what the backend accepts
if (!throttle.request()) return failFast();   // shed locally, don't even try
try { const res = await callBackend(); throttle.record(res.ok); }
catch { throttle.record(false); }            // feed outcomes back so it self-corrects
```

`p = max(0, (requests − K·accepts) / (requests + 1))` over a rolling window; `request(priority)` protects critical traffic.

## Fairness

**`fairShare`** — split one global per-window budget across tenants so a greedy tenant can't starve the others (each active tenant guaranteed ≥ `limit/N`, global total ≤ `limit`):

```ts
import { fairShare } from "throttlekit";
const fair = fairShare({ limit: 1000, windowMs: 60_000 });
const d = fair.checkSync(tenantId); // d.limit is this tenant's current fair cap
```

**`weightedFairShare` / `weightedMaxMin`** — weighted fairness (*Weighted Fair Escrow*). Give tenants priority weights and the budget splits in proportion; `weightedMaxMin` is the exact, **work-conserving** weighted max-min split (an idle tenant's share flows to the backlogged ones; every backlogged tenant gets at least its weighted floor):

```ts
import { weightedFairShare, weightedMaxMin } from "throttlekit";
const fair = weightedFairShare({ limit: 1000, windowMs: 60_000, weightOf: (t) => t === "pro" ? 4 : 1 });
weightedMaxMin([100, 100, 100, 100], [4, 1, 1, 1], 100); // → [57, 15, 14, 14]: weighted, sums to the budget
```

`weightedFairShare` is the online streaming limiter (weighted caps, honest online caveats); `weightedMaxMin` is the proven batch allocator (use it to divide, e.g., a `twoTier` node's leased batch among local tenants). Both are the shipped piece of *Weighted Fair Escrow*; its four fairness properties are machine-checked in the [research track](Research). Fully-distributed weighted *leasing* (weighted L2 grants across nodes) remains research.

## Token budgets under post-hoc cost (`tokenBudget`)

When a request's cost is revealed only *as it runs* — the LLM-gateway problem, where you don't know a completion's output-token count until it has streamed — you can't price it at admission. **`tokenBudget`** is a streaming meter for exactly that: debit the actual tokens as they're produced, and worst-case overshoot is bounded by the debit granularity — **exactly 0 per token** — *independent of the per-request cap (`max_tokens`) and of how many streams meter concurrently*.

```ts
import { tokenBudget } from "throttlekit";

const meter = tokenBudget({ budget: 100_000, windowMs: 60_000 }); // 100k tokens/min
for await (const tok of completion) {
  if (!meter.debitSync(1).allowed) break; // budget spent this window — stop generating
  emit(tok);
}
```

It dominates the two production corners at once: reserving `max_tokens` up front never overshoots but sterilizes most of every reservation on a heavy-tailed length distribution, while charging the real cost only at completion is efficient but overshoots by up to `C · max_tokens`. `tokenBudget` gets reserve-max's safety at admit-then-count's utilization, with no dependence on the cap. It is the shipped Layer 1 of **TALE** (see the [research track](Research)); back it with a shared atomic counter — GALE leasing with the token as the unit — for a fleet-wide budget.

## Surviving a flood

Per-key stores keep one record per active key — which, under a flood of *millions of distinct* keys (every source IP in a volumetric attack), makes that state itself the memory-exhaustion vector. `sketchRateLimit` limits an **unbounded key universe in fixed memory** with a Count-Min Sketch: ~**7.4 KB total**, regardless of how many keys it sees.

```ts
import { sketchRateLimit } from "throttlekit";

const shield = sketchRateLimit({ limit: 100, windowMs: 60_000 }); // ε=0.01, δ=0.001 by default
if (!shield.checkSync(clientIp).allowed) return reject(429);       // sync or async (check)
```

Because the sketch never *under*counts, `allowed` implies the true admitted count is ≤ `limit` — it never over-admits (a hard, non-probabilistic property). Its only error is the safe direction: it may deny a key slightly early once collisions inflate its estimate, bounded by `ε·N` w.p. `≥ 1−δ` ([Cormode & Muthukrishnan 2005](http://dimacs.rutgers.edu/~graham/pubs/papers/cmencyc.pdf); conservative-update from Estan & Varghese).

### Cluster-wide detection (`mergeableSketch`)

A low-and-slow distributed attacker can stay under every node's threshold while flooding the fleet. Because CMS counters are linear, each node keeps its own fixed-memory sketch, ships it as compact bytes (`snapshot()` / `toBytes()`), and `merge()`s peers' — the sum is *exactly* the sketch of the whole cluster's traffic, so the global heavy hitter becomes visible everywhere. Honestly scoped as eventually-consistent **detection**, not a strongly-consistent global limit. See [`examples/distributed-sketch.ts`](https://github.com/AmeyaBorkar/throttlekit/blob/main/examples/distributed-sketch.ts).

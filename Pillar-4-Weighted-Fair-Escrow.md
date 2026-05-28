# Pillar 4 — Weighted Fair Escrow (WFE)

`weightedFairEscrow(...)` splits a shared per-window budget across
tenants in weighted-max-min fair proportion, with idle tenants' surplus
reclaimed by backlogged ones. It's the production graduation of GALE's
Pillar 4 (`research/gale/PILLAR4-fairness.md`) — work-conserving, weight-
honoring, with a hard `Δ = 0` per-window cap inherited from Pillar 1.

```ts
import { weightedFairEscrow } from "throttlekit";

const TIERS = { enterprise: 4, pro: 2, free: 1 };

const escrow = weightedFairEscrow({
  limit:    30_000,                                       // L tokens / window
  windowMs: 60_000,
  weightOf: (tenant) => TIERS[tenant.split(":")[0]] ?? 1,
  l1:       { maxKeys: 1024 },                            // cap tenant set
});

const d = await escrow.check("enterprise:alpha", 8000);
if (!d.allowed) return reject({ retryAfterMs: d.retryAfterMs });
// d.limit is THIS tenant's current ceiling; d.remaining the headroom.
```

## When to use WFE vs the other fairness primitives

ThrottleKit ships three fairness primitives that compose orthogonally:

| Primitive | Best for | Distributed? | Work-conserving? | Weight-honoring? |
|---|---|---|---|---|
| `fairShare` | Single-process equal-share | no | no (FCFS surplus) | no (equal weights) |
| `weightedFairShare` | Single-process weight-skewed | no | no (FCFS surplus) | yes (approximate) |
| **`weightedFairEscrow`** | **Multi-process, work-conserving, weight-honoring** | **yes** | **yes (water-filled)** | **yes (exact)** |

The difference matters under **multi-tenant overload**. With
`weightedFairShare`, a low-weight flood gets unused budget on a
first-come basis — the high-weight tenant's idle share is consumed by
whoever happens to ask first. WFE redistributes that surplus by weight:
under skew, an idle high-priority tenant's quota flows to backlogged
tenants in proportion to their weights, not to the loudest one.

## The algorithm (the streaming realisation)

Each tenant has a **dynamic guaranteed share** `gᵢ = ⌊wᵢ·L/W⌋`
(recomputed from the current active set on every check; `W` = total
weight of active tenants). Each `.check()` is hierarchical:

1. **Within guarantee** (`used + cost ≤ gᵢ`): always allowed, subject to
   the global cap `Σ used + cost ≤ L`. This is the **T2 sharing-incentive**
   promise — every backlogged tenant is admissible up to `gᵢ` before any
   other tenant can borrow beyond their `gⱼ`.
2. **Borrow phase** (`used + cost > gᵢ`): the asker tries to grow into
   surplus other tenants haven't claimed. The pessimistic surplus is

   ```text
   borrowAvailable = max(0, (L − Σ used) − Σⱼ≠ᵢ max(0, gⱼ − usedⱼ))
   ```

   — the unallocated budget minus what would still need to be served to
   *other* backlogged tenants' guarantees. The per-call borrow is capped
   at the call's own `cost`, matching Shreedhar-Varghese DRR semantics
   (`q = cost`). If `cost ≤ borrowAvailable`, the request is admitted;
   otherwise denied.

## What WFE guarantees

| Theorem | Statement |
|---|---|
| **T1 safety** | `Σ used ≤ L` always (global cap; never over-admits even under adversarial scheduling). |
| **T2 sharing-incentive** | Every active tenant is admissible up to `gᵢ` before any other tenant can borrow past `gⱼ`. |
| **T3 work-conservation** | At end-of-window with continuously-backlogged tenants, `Σ used = L` (full utilisation). |
| **T4 bounded unfairness** | For continuously-backlogged tenants, `|aᵢ/wᵢ − aⱼ/wⱼ| ≤ q·(1/wᵢ + 1/wⱼ)` with `q = cost`. |

All four hold under `fast-check` at `numRuns: 200` (`test/twotier/
weighted-fair-escrow-properties.test.ts`). The pure batch algebra
(`weightedMaxMin`) is independently machine-checked at 20 000 random
trials (`test/gale/fair-escrow.test.ts`).

## What WFE does NOT guarantee

- **Not strategy-proof.** Per [FairRide](https://www.usenix.org/system/files/conference/nsdi16/nsdi16-paper-pu.pdf) (Pu et al., NSDI'16): no shared-cache
  primitive can be simultaneously sharing-incentive, work-conserving,
  AND strategy-proof. WFE takes the first two and concedes the third.
  A tenant *can* over-declare demand to claim surplus; window-coupling
  bounds the gain to one window.
- **Not hierarchical** at 0.9.1. Flat tenant set, single weight per
  tenant. Nested weights (teams-within-orgs) are deliberately deferred —
  the recursive WFE composition needs its own fairness theorem.
- **Not federated** at 0.9.1. Cross-region pooling composes via
  `l2: federated` once a federation+WFE cross-fairness theorem is
  available; tracked as 0.10.x work.

## Multi-process backing (the L2 path)

When the budget needs to be shared across processes (a fleet of
gateways, a horizontally-scaled service), pass any distributed
`Store` and a per-process `quantum`:

```ts
import Redis from "ioredis";
import { fromIoredis } from "throttlekit/redis";

const escrow = weightedFairEscrow({
  limit:    200_000, windowMs: 60_000,
  weightOf: (t) => TIERS[t.split(":")[0]] ?? 1,
  l2:       fromIoredis(new Redis(process.env.REDIS_URL!)),
  quantum:  500,                       // per-process lease size
  l2Key:    "tk:wfe:gateway-prod",     // same key on every process
});

// Async-only when l2 is configured (the lease step is async):
const d = await escrow.check("enterprise:alpha", 1500);
```

Internally each process leases `quantum` credits at a time from a
shared `fixedWindow({ limit: L, windowMs })` counter in the store — the
same atomic Lua that ships with `distributedTokenBudget`, so the wire
surface adds zero new scripts (DR-P4-5). The per-tenant fairness
arithmetic stays in-process; the shared store's atomicity is what
bounds the global `Σ used ≤ L`.

**Tuning `quantum`.** Smaller quantum = tighter cross-process fairness,
more RTTs (`O(L/quantum)` Redis calls per window). Larger quantum =
fewer RTTs, looser bound (the cross-process T4 picks up a `quantum`-
scaled DRR slack: `Σₚ Q⁽ᵖ⁾ · (1/wᵢ + 1/wⱼ)`). For an LLM gateway with
`L = 200 000` TPM and 4 process replicas, `quantum = 500` gives ~400
RTTs per minute per process and a sub-millisecond cross-process T4 in
the common case.

## Failure modes

| Failure | Behavior |
|---|---|
| L2 `Store` unreachable (Redis down, etc.) | `check()` rejects with `StoreUnavailableError`. No silent fallback — the leased pool is the safety boundary. |
| Process restart mid-window | L1 state lost; tenants restart at `gᵢ`; pool re-leases from L2. `Δ ≤ quantum · N_tenants` in the cross-restart transition. |
| Untrusted tenant flood (key blowup) | L1 `tenants` map grows unbounded. Set `l1.maxKeys` to a value that comfortably exceeds the working set. |
| Tenant weight changes mid-window | New weight takes effect from the next check; the current window honors the weight at first check. |
| Tenant stops mid-window | Its guaranteed reserve stays pinned until the window rolls — pessimistic-correct (we cannot distinguish "stopped" from "about to ask again"). End-of-window T3 still holds. |
| Tenant over-declares demand (T5) | Window-coupling bounds the gain to one window; inflated credits expire at window roll. **Not** a bug — a stated impossibility (FairRide). |

See `docs/FAILURE-MODES.md` for the complete outage matrix.

## Composition

### With `combineDecisions` (manual axis composition)

WFE returns a `Decision` so it composes with any other axis via the
0.9.0 algebra:

```ts
import { combineDecisions, rateLimit, gcra } from "throttlekit";

const rate = rateLimit({ strategy: gcra({ limit: 500, periodMs: 60_000 }) });

async function check(tenant: string, key: string, tokens: number) {
  const [r, w] = await Promise.all([rate.check(key), escrow.check(tenant, tokens)]);
  return combineDecisions(r, w);
}
```

### With `unifiedAdmission`

At 0.9.1, `unifiedAdmission`'s admit options accept `{ cost?, tenant? }`
additively — pass through to a WFE-backed cost axis when present. The
existing rate / concurrency axes ignore `tenant`. See `docs/DESIGN-NOTES.md`
or `research/bigger-bets/pillar4-wfe/DESIGN.md` §7.1.

## Roadmap notes

- **0.9.1** ships single-pool WFE (this page).
- **0.10.x** — federated WFE: compose `federate(...)` with WFE via the
  `l2` slot. Requires a `(region, tenant)` cross-fairness theorem
  (DESIGN.md §12, DR-P4-7).
- **0.10.x+** — hierarchical weights (teams-within-orgs), conditional
  on demand (DR-P4-8).
- **0.10.x?** — hot-path-fused leased WFE inside `twoTier` (DR-P4-9),
  conditional on a benchmark demonstrating ≥ 2× speedup over the
  Option L2-B path. The current `l2: Store` shape is fast enough for
  the LLM-gateway target.

## Anchors

- Shreedhar & Varghese, **Efficient Fair Queuing using Deficit Round
  Robin**, *SIGCOMM '95* — the DRR quantum and its fairness bound (T4).
- Demers, Keshav & Shenker, **Analysis and Simulation of a Fair
  Queueing Algorithm** (WFQ), *SIGCOMM '89*; Parekh & Gallager (GPS),
  *IEEE/ACM ToN* 1993 — the weighted max-min ideal that WFE
  approximates.
- Stoica, Shenker & Zhang, **Core-Stateless Fair Queueing**,
  *SIGCOMM '98* — fairness with O(1) shared state. WFE is its
  escrow-leasing analog (one shared integer, no per-tenant queues).
- Pu et al., **FairRide**, *NSDI '16* — the SIP impossibility theorem
  (T5, conceded vertex).
- Bertsekas & Gallager, **Data Networks** §6.5.2 — canonical max-min
  fairness definition.

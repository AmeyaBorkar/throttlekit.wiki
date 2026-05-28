# Unified admission — one decision across rate, concurrency, cost

`unifiedAdmission(...)` composes the three orthogonal admission axes a
real API request must clear — **rate** (req/min), **concurrency**
(in-flight ceiling), and **cost** (tokens per window) — into a single
`Decision` via a pure, four-law algebra (`combineDecisions`). It's the
shape LLM gateways need: one decision, one observable binding axis,
one shared retry hint.

```ts
import {
  adaptiveConcurrency,
  gcra,
  rateLimit,
  tokenBucket,
  unifiedAdmission,
} from "throttlekit";

const admit = unifiedAdmission({
  rate:        rateLimit({ strategy: gcra({ limit: 60, periodMs: 60_000 }) }),
  concurrency: adaptiveConcurrency({ minLimit: 4, maxLimit: 32 }),
  cost:        rateLimit({ strategy: tokenBucket({ capacity: 100_000, refillPerSec: 1_667 }) }),
});

// In an express handler:
const { decision, release } = await admit.admit({
  key:  req.user.id,
  cost: req.body.maxTokens ?? 1000,
});

if (!decision.allowed) {
  res.setHeader("Retry-After", Math.ceil(decision.retryAfterMs / 1000));
  return res.status(429).json({ error: "rate_limited", retryAfterMs: decision.retryAfterMs });
}

res.on("finish", () => release({ dropped: false }));
res.on("close",  () => release({ dropped: true }));  // client hung up
await callLLM(req.body);
```

## The algebra (`combineDecisions`)

Aggregation across axes:

| Field | Rule | Why |
|---|---|---|
| `allowed` | `a.allowed && b.allowed` | AND — both must allow |
| `limit` | `min(a.limit, b.limit)` | binding ceiling — what the client should see |
| `remaining` | `min(a.remaining, b.remaining)` | binding remainder |
| `resetAt` | `max(a.resetAt, b.resetAt)` | latest-resolution wait |
| `retryAfterMs` | `max(a.retryAfterMs, b.retryAfterMs)` | dominant wait — never under-state |

Four algebraic laws hold (proven via `fast-check` at `numRuns ≥ 500`):
**identity**, **associativity**, **commutativity**, **idempotency**.
Together they mean axis evaluation order doesn't change the result,
N inputs reduce flat, retried sub-checks are safe, and unused axes
plug in cleanly via the `ALLOW_FULL` neutral element.

`combineDecisions` and `ALLOW_FULL` are publicly exported off the root
— useful for tests and N-ary composition.

## Two backend modes

| Mode | When to use | Wire cost |
|---|---|---|
| **Sequential** (default) | Any backend mix (in-process + Redis + Postgres) | rate-axis RTT + cost-axis RTT (often pipelined to ~1 RTT) |
| **Lua-fused** (opt-in) | All rate/cost on the same Redis client; you want atomic joint enforcement | 1 RTT regardless of axes |

The **lua-fused** path ships GCRA + tokenBucket fusion in 0.9.0 — the
LLM-gateway combo:

```ts
import Redis from "ioredis";
import { fromIoredis } from "throttlekit/redis";

const admit = unifiedAdmission({
  concurrency: adaptiveConcurrency({ minLimit: 4, maxLimit: 32 }),
  backend: "lua-fused",
  fused: {
    client: fromIoredis(new Redis(process.env.REDIS_URL!)),
    rate: { strategy: "gcra",        limit: 60,     periodMs: 60_000,    prefix: "rl:rate" },
    cost: { strategy: "tokenBucket", capacity: 100_000, refillPerSec: 1_667, prefix: "rl:cost" },
  },
});
```

Sequential ≡ Lua-fused: the byte-identical Decision-stream property is
proven across 100 fast-check timelines per (rate-binding,
cost-binding, both-binding) configuration in
`test/admission/fused-conformance.test.ts` (TK-1006).

## Observability — the binding axis

When an admission denies, **which axis was binding?** That's the #1
missing OTel signal for LLM gateways today. Two helpers from the
`throttlekit/observability` subpath:

```ts
import { trace } from "@opentelemetry/api";
import { bindingAxisOf, recordUnifiedAdmissionOnSpan } from "throttlekit/observability";

const { decision, release } = await admit.admit({ key, cost });
const span = trace.getActiveSpan();
if (span) recordUnifiedAdmissionOnSpan(span, decision, admit.lastDecisions());

// Or query directly:
if (!decision.allowed) {
  log.info({ axis: bindingAxisOf(admit.lastDecisions()), retryAfterMs: decision.retryAfterMs });
}
```

The attribute key is `throttlekit.binding_axis ∈ {"rate", "concurrency",
"cost"}`. It's set only on denied admissions (omitted when allowed).
When multiple axes deny (possible in lua-fused mode), the convention
is **concurrency → rate → cost** priority — matches sequential's
evaluation order so the value is deterministic regardless of backend.

`UnifiedAdmitter.lastDecisions()` returns a frozen per-axis snapshot
(`{ rate, concurrency, cost }`); unconfigured axes are `undefined`,
short-circuited axes also `undefined` (so you can identify the first
denying axis from absence alone).

## Lifecycle — `admit()` vs `admitSync()`

- `admit()` is **async** and returns `Promise<UnifiedAdmission>` —
  works for any backend mix (Redis, Postgres, in-process).
- `admitSync()` is the sync sibling — only valid when every configured
  axis has `checkSync` (in-process MemoryStore for rate/cost;
  concurrency is always sync). Throws otherwise (same convention as
  `Limiter.check` / `Limiter.checkSync`).

Both return `{ decision, release }` — the release is the lifecycle
hook for the concurrency slot, separate from the Decision because
concurrency has *lease semantics* (acquire-release) that don't fit
`Limiter`'s stateless `.check() → Decision` shape (the locked
decision is **D-U4** in `research/bigger-bets/unified/DESIGN.md` §14).

Idempotency: a second `release()` call is a no-op. A denied admit's
`release` is a no-op (no slot was held — any transient acquire upstream
of the binding axis was released as part of the short-circuit).

## Joint-LP — the research question (TK-1007)

Does a joint primal-dual policy with **bid prices** beat the AND of
marginal optima under correlated workloads? The literature
(Devanur-Hayes 2009 / Talluri-van Ryzin 1998 / Buchbinder-Jain-Naor
2007) gives a `1 − 1/e` competitive ratio for bid-price policies under
random-permutation arrivals. The empirical question for 0.9.0 was:
**how big is the gap?**

`research/bigger-bets/unified/THEORY.md` runs the toy simulation:

| ρ (autocorrelation) | regret(marginal-AND) | regret(joint-LP) | ε |
|---|---|---|---|
| −1.0 (alternation) | 40.00% | 0.00% | **+40.00%** |
| 0.0 (independent) | 40.50% | 1.01% | **+39.49%** |
| +1.0 (one type forever) | 32.50% | 65.00% | **−32.50%** |
| **mean** | 38.90% | 13.57% | **+25.33%** |

Mean ε = 25.33% across the ρ sweep — well above the 5% threshold
(DR-19). **Verdict: SHIP** the joint-LP runtime as an opt-in `policy:
"joint-lp"` flag in **0.10.1**. The ρ = +1 negative result (well-known
fluid-LP failure under non-stationarity) is documented in THEORY.md
§4; production workloads sit in moderate-ρ regimes where joint-LP
wins consistently.

## What's NOT in 0.9.0 (deferred work)

| Item | Where | Target |
|---|---|---|
| `policy: "joint-lp"` runtime | conditional on TK-1007 (resolved: SHIP per ε = 25.33%) | 0.10.1 |
| Distributed adaptive concurrency | federation + adaptive composition | 0.10.0 |
| Federated unified admission | composes for free with `federate(...)` — no new surface | as needed |
| Online primal-dual (Devanur-Hayes 2009 update rule) | for non-stationary workloads | 0.10.2 candidate |
| `Decision.bindingAxis` field | breaking change to Decision shape — use the OTel attr + `lastDecisions()` instead | 1.0 candidate |

See `research/bigger-bets/unified/DESIGN.md` for the full design lock
and `research/bigger-bets/PLAN.md` §4 for the roadmap.

## Recipes

### Fastest-fail order matters (when correlated with cost)

Sequential evaluates **concurrency → rate → cost** (in-process first,
fastest fail). Commutativity of `combineDecisions` (the proven law)
means the *result* doesn't depend on order — only the short-circuit
cost. For LLM gateways the concurrency axis usually binds first
under load, so this saves the Redis round-trip in the common deny path.

### Federated unified admission

Federation (`federate({ coordinator, ... })`) is shipped as of 0.8.3.
`unifiedAdmission` composes with it for free — pass a federated
`Limiter` as the rate or cost axis. No new surface is needed; the
unified layer doesn't know or care about the federation layer. Tested
in `test/admission/unified.test.ts`.

### Configuring multiple tenants

Concurrency is keyless (one global guard per process). Rate and cost
are per-key — `admit({ key: "tenant:abc", cost: 1500 })` keys the rate
and cost limits independently per tenant. For weighted fair sharing
across tenants, layer `weightedFairShare(...)` upstream of
`unifiedAdmission`.

### Error path on release

```ts
const { decision, release } = await admit.admit({ key, cost });
if (!decision.allowed) return reject(decision);
try {
  await doWork();
  release({ dropped: false });
} catch (err) {
  release({ dropped: true });  // signal overload → AIMD contracts the ceiling
  throw err;
}
```

The `dropped: true` flag propagates to the underlying gradient2 / AIMD
update — the limit contracts on overload signals.

## See also

- [Distributed & provable](Distributed-and-Provable) — `twoTier(leased)`,
  `windowCoupled`, the per-window overshoot bound.
- [Federation](Federation) — the cross-cluster federation primitive
  that composes with `unifiedAdmission`.
- [Operations](Operations) — Prometheus / Grafana / OTel guidance.
- [Research: GALE & TALE](Research) — the bounded-overshoot research
  program `unifiedAdmission` plugs into.
- `examples/unified.ts` in the repo — runnable LLM-gateway-style demo.
- `research/bigger-bets/unified/DESIGN.md` — the design lock + decision records.
- `research/bigger-bets/unified/THEORY.md` — joint-vs-marginal empirical
  regret analysis.

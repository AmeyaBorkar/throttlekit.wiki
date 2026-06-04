# Monitoring — the live terminal dashboard

`throttlekit-server --config x.yaml --tui` opens a built-in, **zero-dependency, read-only** monitoring dashboard **right in your terminal** — no browser, no metrics backend. It gives *every* policy the full operational board, and one view no other rate-limiter dashboard renders: **live binding-axis attribution**.

```bash
throttlekit-server --config .throttlekit.yaml --tui
#  → gRPC on :50051  +  a live dashboard in your terminal
```

```
ThrottleKit · memory · fail-open · 4 policies                 12:04:01 · 60s window
ALLOW 1.2k   DENY 84   7% deny   ▁▂▃▅▇▅▃▂

─ BINDING AXIS  /  TOP DENIED KEYS ──────────────────────────────────────────────
unified-api  10 denied            user-42     ███████ 312
 rate        ████████████ 61%     tenant-aci  ████ 180
 concurrency █████ 24%            ip-10.0.0.7 ██ 96
 cost        ██ 10%  policy █ 5%

─ CONCURRENCY ───────────────────────────────────────────────────────────────────
checkout    6/8     rtt 12ms      unified-api 4/4  FENCED

─ DENIALS (live) ─────────────────────────────────────────────────────────────────
12:04:01 unified-api   user-42   [concurrency]  rem 0  retry 240ms
12:04:00 api           ip-10.0.0.7 [rate]        rem 0  retry 1.2s

q quit · ↑↓ scroll · p pause                                       0.0.0.0:50051
```

> The dashboard builds on the core's `@experimental` `admissionTap` / `withAdmissionAnalytics` primitives (needs `throttlekit >= 1.1.0`) and is itself `@experimental` — it lives outside the 1.x SemVer freeze. (It replaces the former browser-based `throttlekit-lens` package, which is deprecated.)

Already emitting OpenTelemetry? Keep doing that — the dashboard doesn't replace your metrics backend (see [Operations](Operations) for the OTel layer). It is the **no-backend, see-it-now** view for an interactive terminal, and it carries a signal Prometheus/Grafana structurally can't: *which axis* bound each denial, per key, with exact numbers.

## The hero — which axis is throttling you, right now

Most rate-limit dashboards tell you *that* requests were denied. Because ThrottleKit composes **rate × concurrency × cost** in a single [`unifiedAdmission`](Unified-Admission) decision, this one tells you **which constraint actually bound each denial** — `rate`, `concurrency`, `cost`, or the joint-LP `policy` lane — as a live per-lane breakdown, beside the live denial feed where each row carries the lane tag and the **exact per-axis numbers** (`remaining` / `retryAfter`) that produced it: the literal "why was this throttled, with numbers."

This is structural, not a UI trick. `bindingAxis` is minted end-to-end inside unified admission. As of **1.2.0** you can also export it to Grafana as an aggregate counter — `throttlekit.denies_by_axis{lane}`, via `instrumentAdmitter` (the deliberate escape hatch for headless/production; see [Operations](Operations) and [docs/METRICS.md](https://github.com/AmeyaBorkar/throttlekit/blob/main/docs/METRICS.md)). The terminal dashboard goes further than a counter can: a **live, per-key** view with the exact per-axis `Decision` a metric can't carry (per-key axis numbers would be unbounded label cardinality).

## Universal — the full board for every policy

The axis lane is the *premium* layer for unified-admission users; the dashboard itself works for **everyone**. A plain `rateLimit()`, `quota`, `twoTier`, or concurrency policy gets the whole board plus "why throttled" attribution by **policy/limiter + hot key** — sourced from the same [`tapDecisions`](Operations#the-analytics-tap-raw-decision-stream) stream and `withAnalytics` top-K that already ship in the core. A single-axis limiter simply has one axis, so there is nothing to decompose; the dashboard says so rather than implying otherwise.

## Running it

```bash
throttlekit-server --config .throttlekit.yaml --tui
```

It watches the **server's** decisions, so it works for Python / Go / any-language clients too — whatever drives the server shows up. The taps are **synchronous, exception-swallowing, and O(1)**, so the dashboard can never perturb your control path or change a decision; the gRPC decisions are byte-for-byte unchanged.

**Keys:** `q` (or `Ctrl-C`) quit · `↑` / `↓` scroll the denial feed · `PgUp` / `PgDn` page · `g` / `G` oldest / newest · `p` pause (freeze the feed).

A TUI inherently owns the terminal, so — unlike a loopback web page — it can't be on-by-default: it is **opt-in** (`--tui`) and needs an **interactive TTY**. Run without a TTY (a pipe, a container with no console, `systemd`) and the server prints a warning and serves normally **without** the dashboard. For **headless / production** monitoring, use OpenTelemetry → Grafana (the reference [`grafana/throttlekit-dashboard.json`](https://github.com/AmeyaBorkar/throttlekit/blob/main/grafana/throttlekit-dashboard.json) + the `denies_by_axis` counter).

## What's on the board

- **Header** — store backend, fail-mode, policy count, the analytics window, and a clock.
- **Throughput** — window allow / deny totals, the deny rate, and a deny-activity sparkline.
- **Binding axis (hero)** — for the first unified admitter, denials broken down by lane (`rate` / `concurrency` / `cost` / `policy`) as live bars.
- **Top denied keys** — Space-Saving top-K heavy hitters merged across policies (an upper bound — never misses a true heavy hitter).
- **Concurrency health** — `inflight` vs `limit`, no-load RTT, and the distributed `share` / `lGlobal` / `nodes` + a `FENCED` marker when a node self-fences.
- **Denials (live)** — a scrollable feed of recent denials, each with its policy, key, binding lane, and the exact `remaining` / `retryAfter`.

## Honest scope (the non-claims)

- The **binding-axis lane** needs `unifiedAdmission`; a single-axis `rateLimit()` has nothing to decompose (the board still works — it just shows policy/key attribution).
- Numbers are **eventually-consistent and per-window**; top-K is Space-Saving (over-estimates, never misses a true heavy hitter).
- It is a **single-process** view of the server you point it at — there is no built-in fleet merge in the terminal (use OTel/Grafana, which aggregates across a fleet).
- It is **not** bit-exact replay; it streams *live* decisions. Reproducing a past incident exactly is a future direction.
- It is **read-only** and **opt-in** (interactive TTY); headless monitoring belongs on OTel.

## Built on

Two `@experimental` core primitives, both zero-dep and read-only:

- **`admissionTap(admitter, onAdmission)`** — the multi-axis sibling of `tapDecisions`; fires once per completed unified admission with the combined decision, the binding axis, and the per-axis snapshot.
- **`withAdmissionAnalytics(admitter, opts)`** — the lane-segmented fork of `withAnalytics`: allow/deny counters and Space-Saving top-K, partitioned by binding lane (with `Σ deniedByLane === denied`).

A plain `rateLimit()` feeds the universal board through the existing `tapDecisions` + `withAnalytics`; a `unifiedAdmission` additionally lights up the axis lane through these two.

---

**See also:** [Operations](Operations) (OTel, the analytics tap, headers, failure modes) · [Unified admission](Unified-Admission) (the rate × concurrency × cost decision the axis lane attributes) · [Distributed & provable](Distributed-and-Provable) (the overshoot bound the concurrency readout tracks).

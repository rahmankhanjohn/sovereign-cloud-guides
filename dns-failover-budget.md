# DNS Failover Budget: Measuring Real User-Visible Failover Recovery

**Companion to Article 41**
**Reference implementation**: [failover-budget-go](https://github.com/rahmankhanjohn/failover-budget-go) (Go, zero DNS dependencies)

---

## Executive Summary

When a service fails over, users do not experience the load balancer's decision time — they experience three terms added together:

```
visible_recovery = probe_detection + remaining_ttl + cache_propagation

  probe_detection    = probe_interval × fall_threshold   (when the LB notices)
  remaining_ttl      = worst case: failure right after a resolver cached the answer
  cache_propagation  = resolver and client caches beyond TTL expiry
```

Most teams measure only the first term. The second is knowable. The third — **the part nobody measures** — is the one that hides in the incident report.

The budget model is deliberately simple:

| Term | Plain words | Default |
|------|-------------|---------|
| Probe detection | how long until the load balancer notices | 5 s interval × 3 failures = 15 s |
| Remaining TTL | how long clients keep the old address | 300 s |
| Cache propagation | resolver and client caches beyond TTL | 60 s (a guess, unless you measure) |
| **Total** | what users experience | **375 s against a 60 s target** |

With the defaults above, your users see **6+ minutes** of stale traffic against a target you probably declared as 60 seconds. This guide shows you how to compute the number, measure the unmeasurable third term, and shrink the budget deliberately.

---

## Phase 1: Compute the Budget (Minutes)

The reference implementation is a single Go binary with no dependencies:

```bash
go install github.com/rahmankhanjohn/failover-budget-go/cmd/failover-budget@latest

# Defaults: probe 5s, fall 3, TTL 300s, cache 60s, target 60s
failover-budget

# Your real numbers
failover-budget --probe-interval 5 --fall-threshold 3 --ttl 300 --cache-propagation 60 --target 60
```

Output (exit code 0 = within target, 1 = over target — CI-friendly):

```
Failover budget
==================================================================
  Detection             15s   4.0%   how long until the load balancer notices
  Address memory       300s  80.0%   how long clients keep the old address
  Cache holdover        60s  16.0%   the part nobody measures
--------------------------------------------------------------
  User-visible recovery 375s   target 60s
  Result: OVER TARGET by 5m 15s
```

Three output modes cover every consumer:

| Flag | Use |
|------|-----|
| (default) | human console |
| `--json` | dashboards, scripts, regression checks |
| `--report` | one paste-ready line for a runbook or ticket |

The `--report` line is designed to drop straight into an incident template:

```
Failover budget: 6m 15s user-visible recovery against a 1m target (over target by 5m 15s). Breakdown: probe 15s, address memory 5m, cache holdover 1m. Top suggestion: Address memory is 80% of the budget. Cutting it from 300s to 60s drops recovery to 1m 35s. Trade-off: more DNS query load.
```

---

## Phase 2: Measure the Third Term (One Hour)

`cache-propagation` is a guess until you measure it. The tool includes a minimal DNS client (raw UDP packets, no libraries) that watches how long a resolver actually holds an answer:

```bash
# Measure the real cache hold of your resolver for your hostname
failover-budget --measure-cache yourapp.example.com --resolver 8.8.8.8

# JSON output for recording the number
failover-budget --measure-cache yourapp.example.com --resolver 8.8.8.8 --json
```

How the measurement works:

1. Query the resolver for `A`/`AAAA` records; note the lowest TTL returned (the "declared" TTL as seen through the cache).
2. Re-query every `--sample-interval` (default 3 s).
3. When the TTL jumps back to ~95–100% of the first answer, the cache entry expired and was re-fetched. The elapsed time is the **observed hold**.
4. The measurement is flagged **reliable** when the observed hold is ≥ 90% of the declared TTL. Anything shorter is annotated as a likely anycast artifact, not a real expiry.

Sample output:

```json
{
  "host": "yourapp.example.com",
  "resolver": "8.8.8.8",
  "authoritative_ttl": 300,
  "hold_seconds": 301.2,
  "samples": 101,
  "anycast": true,
  "reliable": true,
  "note": ""
}
```

**Anycast warning — this matters for sovereign deployments.** All public resolvers (8.8.8.8, 1.1.1.1, 9.9.9.9, OpenDNS) are anycast: edges hold answers independently, so one edge's hold time says nothing about the edge your users hit. The tool flags anycast resolvers explicitly and prints:

```
WARNING       8.8.8.8 is an anycast public resolver.
              Edges hold answers independently, so the observed
              hold can be short. Measure against the resolver
              your users really use.
```

Run the measurement **from the network whose users you care about**, against **their resolver** — usually your ISP's or enterprise resolvers, not the public fallbacks:

```bash
failover-budget --measure-cache yourapp.example.com --resolver 10.20.30.40
```

(On the wire: queries are standard UDP:53 with crypto-random transaction IDs, and responses are matched against the query's ID — stale or spoofed datagrams are rejected rather than folded into the measurement.)

---

## Phase 3: Shrink the Budget (Deliberately)

The tool ranks levers by share of the budget and states the trade-off for each:

| Trigger | Suggestion | Trade-off |
|---------|-----------|-----------|
| TTL > 50% of budget and > 30 s | Cut TTL 300 s → 60 s (drops recovery to probe + 60 s + cache) | More DNS query load on the authoritative servers |
| Detection > 15% and > 30 s | Double the probe interval, fall 2, rise 2 | Slower detection of real failures |
| Cache > 20% | Stop guessing — run `--measure-cache` | One hour of measurement work |
| Total > 5× target | TTL cuts buy time; if the target stays below the TTL term, you need **Anycast** for the TTL term | Architecture change |
| Within target | **Test it with a real drill before you trust it** | — |

The design rule: a number you have not drilled is a wish.

---

## Runbook and Checklist

**Quarterly drill checklist:**

- [ ] Recompute the budget with current probe/TTL settings (`failover-budget --report`)
- [ ] Re-measure cache hold from production user networks (`--measure-cache`, non-anycast resolver)
- [ ] Confirm `--report` line in the incident template matches current reality
- [ ] Wire the budget check into CI: exit code 1 fails the pipeline when the budget regresses over target
- [ ] Drill: demote the primary, measure user-visible recovery, compare against the computed budget

**Incident-template line** (from `--report`):

```
Failover budget: 1m 35s user-visible recovery against a 1m target (over target by 35s).
```

**CI gate example:**

```yaml
- name: Failover budget check
  run: |
    go install github.com/rahmankhanjohn/failover-budget-go/cmd/failover-budget@latest
    failover-budget --probe-interval 5 --fall-threshold 3 --ttl 60 \
      --cache-propagation 30 --target 60
    # exits 1 (failing the step) when over target
```

---

## Budget Estimates

| Item | Effort | Cost |
|------|--------|------|
| Compute baseline budget | 5 minutes | $0 (open-source tool) |
| Measure cache hold, 2–3 resolvers | ~1 hour wall-clock per resolver (bounded by `--max-seconds`, default 120 s) | $0 |
| Cut TTL 300 s → 60 s | 1 config change + 1 TTL-lowercation maintenance window | Authoritative DNS query volume ×5 |
| Anycast for the TTL term | Architecture project | Enterprise — only if the target must sit below the TTL term |

Rule of thumb from the model: **every 60 s of TTL costs 60 s of user-visible recovery, every single incident.** Price the DNS query load against that.

---

## References

- Reference implementation: [failover-budget-go](https://github.com/rahmankhanjohn/failover-budget-go) — includes the zero-dependency DNS client, cache-hold measurement, and CI exit codes
- Original Python tool: [failover-budget](https://github.com/rahmankhanjohn/failover-budget)
- Article 41 (this guide's companion piece)
- Related: [PQC Migration Guide](pqc-migration-guide.md) — DNSSEC is in the 2027 PQC scope

---

*Author: Rahman Khan | Pico Public Cloud — [LinkedIn](https://linkedin.com/in/rahmankhanjohn) | [GitHub](https://github.com/rahmankhanjohn)*

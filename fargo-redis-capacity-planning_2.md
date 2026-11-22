# Redis Capacity Planning for Fargo Agents

## Why we did this

Fargo keeps short-term conversation state in Redis: the Supervisor's session plus a session for each specialized agent. Today we run at about 40 TPS (turns per second). We wanted a clear answer to two questions:

1. How much Redis do we need right now?
2. How much do we need if traffic grows 3x?

We built a small spreadsheet model for this. Every number in it comes from a handful of inputs, so if an assumption changes, you update one cell and the rest recalculates.

## The agents we sized

- **Supervisor**: runs on every turn
- **Specialized agents**: Accounts, Cards, Money Movement, Transactions, Money Intelligence, Rates/Fees/Limits, Transfer to Human

For each agent we track three things:

| Input | What it means |
|---|---|
| KB written per call | How much the agent adds to its Redis session each time it runs |
| % of turns routed | How often the Supervisor sends a turn to this agent |
| Redis ops per call | GETs, appends, state updates, TTL refreshes per invocation |

The Supervisor number is measured: about **54 KB per session over 3–4 turns**, which works out to roughly 15.4 KB per turn. The specialized agent numbers are estimates for now and should be replaced with real values from traces.

## How the math works

The approach is simple once you see it.

**1. How many sessions are sitting in Redis at any time?**

```
new sessions per second = TPS ÷ average turns per session
live sessions           = new sessions per second × how long a session stays in Redis
```

A session stays until its TTL runs out after the last turn. We use a 30-minute TTL that's refreshed on every turn.

**2. How much memory does each agent use?**

```
agent memory = TPS × % of turns routed × KB per call × how long that data lives
```

Put simply: data comes in at a certain rate and stays for a certain time. Multiply the two and you get what's sitting in memory.

**3. Turning raw data into a Redis size**

```
with overhead   = raw data × 1.4        (keys, encoding, fragmentation)
provisioned     = with overhead ÷ 0.7   (keep 30% free for snapshots / AOF rewrite)
total footprint = provisioned × 2       (one replica per primary)
```

We cap each shard at 10 GB so failover and resync stay quick.

## What about short vs long conversations?

We looked at how many turns users take:

- 90% of sessions finish within 3 turns
- 99% finish within 9 turns
- The top 1% go longer (we assumed about 12)

This turned out to matter much less than we expected for total memory. Many short sessions and fewer long ones end up holding about the same amount of data. What really drives memory is **TPS × KB per turn × TTL**.

Where the turn count *does* matter:

- **Biggest key size**: a 9-turn Supervisor session is about 139 KB, and the top 1% reach about 185 KB. That's a good number for setting a compaction threshold or a turn cap.
- **Read bandwidth**: on average an agent reads about 2.4 turns of history per call, not the full session.

## Results

| | Today (avg) | Today (peak) | 3x (avg) | 3x (peak) |
|---|---|---|---|---|
| TPS | 40 | 80 | 120 | 240 |
| Raw session data | 1.7 GB | 3.5 GB | 5.2 GB | 10.3 GB |
| Provisioned per copy | 3.4 GB | 6.9 GB | 10.3 GB | **20.7 GB** |
| Total with replica | 6.9 GB | 13.8 GB | 20.7 GB | **41.4 GB** |
| Primary shards (10 GB) | 1 | 1 | 2 | **3** |
| Redis ops/sec | ~800 | ~1,600 | ~2,400 | ~4,900 |

**Recommendation:** plan for about **21 GB per copy (about 41 GB with replicas) across 3 primary shards**. That covers 3x growth at peak.

## Things worth knowing

- **The Supervisor is most of the memory** (about 60%), because it writes on every turn. Trimming its session through compaction, or keeping large tool payloads out of the event log, saves more than anything else.
- **Throughput isn't a concern.** About 5,000 ops/sec at 3x peak is a small fraction of what a single Redis shard can handle.
- **The peak numbers are conservative.** They assume peak traffic lasts a full 30-minute TTL window.
- **This only covers session state.** If caches, rate-limit keys or long-term memory share the same Redis, add them on top.

## Next steps

1. Replace the specialized-agent estimates with measured values (`MEMORY USAGE <key>` on real sessions, `INFO commandstats` for ops).
2. Confirm the routing split across agents from production traces.
3. Run a load test that replays real sessions and watch `used_memory_peak` and the fragmentation ratio in `INFO memory`.
4. Revisit the model whenever TPS, TTL or the Supervisor's session size changes.

The full model, with inputs, per-agent breakdown and notes on every formula, is in the capacity planning sheet.

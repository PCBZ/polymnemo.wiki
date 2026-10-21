# Performance

Measured findings that shaped the design. Each entry records what was measured,
when, and how to reproduce it — numbers go stale, so re-run rather than trust.

## Read payload — the embedding column

> **Issue** [#89](https://github.com/PCBZ/polymnemo/issues/89) ·
> **PR** [#103](https://github.com/PCBZ/polymnemo/pull/103)

Every memory carries a 384-dim `embedding`. It is needed to **write** a memory
and to **rank** a search, but never to render a result — so fetching it on read
paths is pure waste. [#89](https://github.com/PCBZ/polymnemo/issues/89) drops it
from `get` / `search` / `list_memories` / `get_session` with SQLAlchemy's
`defer()`.

![read payload before and after deferring](img/read-payload.png)

| op | rows | before | after | saved | cut |
|---|---|---|---|---|---|
| recall | 1 | 1,704 B | 152 B | 1,552 B | 91.1% |
| recall | 8 | 13,632 B | 1,216 B | 12,416 B | 91.1% |
| recall | 20 | 34,080 B | 3,120 B | 30,960 B | 90.8% |
| recall | 50 | 85,200 B | 7,920 B | 77,280 B | 90.7% |
| list | 1 | 1,696 B | 152 B | 1,544 B | 91.0% |
| list | 8 | 13,568 B | 1,216 B | 12,352 B | 91.0% |
| list | 20 | 33,920 B | 3,040 B | 30,880 B | 91.0% |
| list | 50 | 84,800 B | 7,520 B | 77,280 B | 91.1% |
| get | 1 | 1,696 B | 144 B | 1,552 B | 91.5% |
| session | 3 | 5,112 B | 480 B | 4,632 B | 90.6% |
| **total** | | **275,408 B** | **24,960 B** | **250,448 B** | **90.9%** |

*Measured 2026-09-13 · Postgres 17.11 + pgvector on a Neon branch · `embed_dim = 384`*

### What it means

**The embedding is ~91% of a read's payload, at every fan-out.** The ratio barely
moves between 1 row and 50, because the vector dominates a row regardless of how
many rows come back. That is why the chart uses a log axis — a constant ratio
shows up as a constant gap.

**It costs 1,546 B per row.** The 384 floats are 1,536 B; pgvector adds an 8-byte
header. `pg_column_size` on the column alone reports 1,544 B.

**The saving scales with fan-out, so it lands hardest where traffic is.** `recall`
defaults to `limit = 8` (13.6 kB → 1.2 kB), `list_memories` to 20 (33.9 kB → 3.0 kB).

**It is not a latency fix.** Per-call time barely moves; the win is transfer,
throughput and egress cost. Treat it as waste elimination, not a speedup.

**90.9%, not 100%.** A read still carries id, content, tags and the rest.

### Method

Both sides are measured, not computed. The harness drives the real
`PostgresStore` methods, captures the exact SQL each one issues via a SQLAlchemy
`before_cursor_execute` hook, then asks Postgres how large that result actually is:

```sql
SELECT count(*), sum(pg_column_size(x.*)) FROM ( <the store's own query> ) x
```

Two details that a first cut gets wrong:

- **Whether the embedding came back is read from the cursor description**, not by
  substring-matching the SQL. `search` names `memories.embedding` inside its
  cosine-distance expression even when the column is not selected, so matching the
  text reports a false positive there.
- **Vectors are synthetic** (a fixed 384-float array). Payload size depends on the
  column's width, not its values, so no embedding model is needed — a run takes
  seconds.

> The #96 observe log (`read <op>: N rows, embedding fetched|deferred`) is a
> **flag, not a measurement** — its byte figure is computed as
> `rows * embed_dim * 4` and is hard-zero once the column is deferred, which makes
> the "after" side of a comparison meaningless. Use it to confirm a deployment is
> deferring; use the harness for numbers. Tracked as
> [#116](https://github.com/PCBZ/polymnemo/issues/116).

### Redoing it

Measured ad hoc — there is no committed harness, deliberately. The technique is
the snippet below: point it at a pgvector Postgres with the schema applied, run
it once per branch, and diff the totals.

```python
from sqlalchemy import event
from polymnemo.store.postgres import PostgresStore
import psycopg

store = PostgresStore(DSN, shared_namespaces=[])
seen = []
event.listen(
    store._engine, "before_cursor_execute",
    lambda conn, cur, stmt, params, ctx, many:
        seen.append((stmt, params)) if stmt.lstrip().upper().startswith("SELECT") else None,
)

store.list_memories("someone", "some-namespace", limit=20)   # or search / get / get_session
stmt, params = seen[-1]

with psycopg.connect(DSN) as c, c.cursor() as cur:
    cur.execute(f"SELECT x.* FROM ({stmt}) x LIMIT 0", params)
    returned = [d.name for d in cur.description]
    cur.execute(
        f"SELECT count(*), sum(pg_column_size(x.*)) FROM ({stmt}) x", params
    )
    print(cur.fetchone(), "embedding returned:" , "embedding" in returned)
```

Seed a namespace first — payload size depends on a column's width, not its
values, so a fixed dummy vector is fine and no embedding model is needed.
`deploy/terraform/test` provisions a suitable database as a copy-on-write branch
of prod (see that root's README).

## Container cost — idle time, not compute

> **PR** [#146](https://github.com/PCBZ/polymnemo/pull/146)

The Azure bill was flat at ~$4.5/day while the service had no users. Container
Apps Consumption bills the time a replica is *alive*, and `cooldownPeriod`
keeps it alive after the last request — so the bill tracks the arrival pattern
of traffic, not the work done.

### What the traffic actually is

24h of production, 807 requests:

| status | count | what it is |
|---|---|---|
| 401 | 505 | unauthenticated `/mcp` — MCP directory crawlers and OAuth discovery |
| 200 | 155 | |
| 404 | 117 | `robots.txt`, `.well-known/glama.json`, `agent-card.json` probes |
| 405 | 28 | |
| 202 | 1 | |

**Attributed tool calls: 0.** `warm_up()` is not called at startup and the model
loads lazily in `embed_query` / `embed_documents`, so the embedding model was
never loaded during this window. Nothing in the 24h touched the expensive path.

### The cooldown is the cost

Gaps between consecutive requests:

| | |
|---|---|
| gaps | 806 |
| median | 38s |
| p90 | 337s |
| max | 642s |

| gap band | count | total |
|---|---|---|
| ≤60s | 446 | |
| 60–120s | 104 | |
| **120–300s** | **159** | **8.5 h** |
| >300s | 97 | |

Active time simulated as `Σ min(gap, cooldown) + cooldown`:

| cooldown | active/day | cold starts/day |
|---|---|---|
| **300s** (was) | 20.4 h | 97 |
| 120s | 12.3 h | — |
| **60s** (now) | 7.1 h | 360 |
| 30s | 3.8 h | 420 |

Two independent checks on that simulation:

- **Azure's own `Replicas` metric**: ≥1 replica in 1325 of 1440 one-minute
  buckets — **22.1 h/day**. The simulation predicts 20.4 h, so it is
  conservative by 8%.
- **Distinct one-minute bins containing a request**: 417 = **7.0 h**, against
  7.1 h from the simulation at `cooldown = 60`. Two unrelated computations,
  1.4% apart.

The number that frames the problem:

```
container alive           22.1 h
minutes with any request   7.0 h
──────────────────────────────────
alive with zero requests  15.1 h   (68% of billed time)
```

807 requests at ~0.17s warm is roughly **2.3 minutes** of actual compute inside
22.1 billed hours.

### Sizing: CPU is the constraint, memory is not

| | |
|---|---|
| memory | peak 135 MB, avg 130 MB (of 2Gi) |
| cpu | p50 0.002 · p90 0.185 · p95 0.218 · p99 0.995 · max 0.999 · avg 0.0067 |

| threshold | 5-min buckets over it |
|---|---|
| >0.5 vCPU | 7 / 288 (2.4%) |
| >0.8 vCPU | 5 / 288 (1.7%) |
| >0.9 vCPU | 5 / 288 (1.7%) |

**It saturates the full vCPU**, so true demand is ≥1.0 and not measurable from
inside the cap — but only in 1.7% of buckets, and since no tool call ran in this
window those spikes are container/import startup, not model initialisation.
p95 at 0.218 is what the steady state looks like, comfortably under 0.5.

> An earlier revision of this analysis recorded `peak 0.402 of 1 vCPU (40%)` and
> argued 0.5 vCPU would sit at ~80%. **That does not reproduce** — it saturates.
> The conclusion (0.5 vCPU is safe) survives, but on different grounds: the p95,
> and the fact that saturation happens at startup rather than while serving.

### Scaling out does not apply

`max_replicas` is 3. Observed replica count over 24h: **1, in 288 of 288 five-minute
buckets** — it has never scaled to 2. Average CPU is 0.0067 vCPU and requests
arrive a median 38s apart, so there is no concurrency to spread.

Horizontal scale would not help the one slow path either: model initialisation is
single-threaded inside one process serving one request, so a request's latency is
bounded by the vCPU of the replica handling it. Replicas buy throughput, not
latency — and three 0.5 vCPU replicas alive at once bill 50% more than one at 1.0.

*Measured 2026-09-18 · `polymnemo` on Azure Container Apps Consumption, westus2 · 24h window*

### Redoing it

Request arrivals and the gap simulation, against the Log Analytics workspace
(`customerId` from `az monitor log-analytics workspace list`):

```kusto
ContainerAppConsoleLogs_CL
| where TimeGenerated > ago(24h) and ContainerAppName_s == 'polymnemo'
| where Log_s has 'HTTP/1.1'
| order by TimeGenerated asc
| extend gap = datetime_diff('second', TimeGenerated, prev(TimeGenerated))
| where isnotnull(gap) and gap >= 0
| summarize
    active_300h = round((sum(min_of(gap,300))+300)/3600.0, 1),
    active_60h  = round((sum(min_of(gap,60))+60)/3600.0, 1),
    coldstarts_300 = countif(gap>300),
    coldstarts_60  = countif(gap>60)
```

Busy minutes, the cross-check on the simulation:

```kusto
ContainerAppConsoleLogs_CL
| where TimeGenerated > ago(24h) and ContainerAppName_s == 'polymnemo'
| where Log_s has 'HTTP/1.1'
| summarize reqs=count() by bin(TimeGenerated, 1m)
| summarize busy_minutes = count(), total_requests = sum(reqs)
```

Replica uptime and resource use come from Azure Monitor, not the logs — this is
the independent half, so do not skip it:

```bash
RID=$(az containerapp show -n polymnemo -g polymnemo-rg --query id -o tsv)
az monitor metrics list --resource "$RID" --metric Replicas --interval PT1M \
  --start-time "$(date -u -v-24H '+%Y-%m-%dT%H:%M:%SZ')" \
  --end-time "$(date -u '+%Y-%m-%dT%H:%M:%SZ')" --aggregation Maximum
```

Swap `Replicas` for `UsageNanoCores` (÷1e9 for vCPU) or `WorkingSetBytes`.

**The cost side is the gap.** This subscription returns null costs from
`az consumption usage list`, and the `costmanagement` CLI extension is not
installed — so the hours above are measured, but their conversion to dollars is
not. Install that extension before quoting a figure.

**60s is fitted to crawler traffic, not users.** There were no real sessions in
this window, so there is no session-gap distribution to fit. Re-run the gap query
once there are, and re-tune.

## Content scanning — what the RSP seam costs

> **Issue** [#158](https://github.com/PCBZ/polymnemo/issues/158) ·
> **PR** [#162](https://github.com/PCBZ/polymnemo/pull/162)

One plugin invocation is one subprocess (RSP Q6: one call is one process), and
a plugin that wraps a detector spawns that too — so a real scanner costs **two
process spawns per chunk**. These figures isolate the protocol's own floor by
running a plugin that parses the request and answers `ALLOW` without looking at
anything.

| | |
|---|---|
| startup handshake, 1 plugin | **40.0 ms** (p50 of 5; 37.8–40.7) |
| per chunk, p50 | **41.6 ms** (40.9–41.8) |
| 2-chunk write | **123.1 ms** |
| `build_context()`, guard unset | 756 ms |
| `build_context()`, guard set | 777 ms |

*Measured 2026-10-19 · local, Apple Silicon · a do-nothing Python plugin · for
scale, `recall` warm is 168 ms and `remember` cold is 4166 ms*

### What it means

**An unconfigured deployment pays nothing, and that is verified rather than
assumed.** With `POLYMNEMO_RSP_CONFIG` unset, `rsp` is never imported —
`"rsp" in sys.modules` is `False` after `build_context()`. The package is an
opt-in extra, so it is not installed either.

**The cold-start cost is negligible in aggregate.** 40 ms per plugin against
~338 cold starts a day is about 13 seconds of added startup per day. Real, and
not worth optimising.

**The per-chunk cost is the one that matters, and it lands on writes.** 41.6 ms
is the floor on a fast laptop with a plugin that does no work. A real detector
adds its own spawn, and 0.5 vCPU adds more, so the deployed figure will be
several times this.

**That cost is more acceptable than it first looks, because of where it sits.**
The guard is on `remember` and `save_session`, not on `recall`. Writes are rare
here — a 24h window in September recorded 807 requests and **zero** attributed
tool calls — and a write is not latency-critical the way a read is. Comparing
41.6 ms against the 168 ms *read* baseline is the wrong comparison, and an
earlier draft of this analysis made it.

**The same arithmetic argues the opposite for `on_retrieve` (#159).** There the
cost multiplies by the result set — `recall` defaults to 8 and `list_memories`
to 20 — and lands on the hot path. Two spawns per returned row would dominate
the call.

### With the two shipped scanners

Measured once they existed (#163), 12 runs each, same machine:

| plugins | spawns per chunk | per chunk p50 |
|---|---|---|
| polymnemo-tokens | 1 | **40.8 ms** |
| gitleaks | 2 | **78.0 ms** |
| both | 3 | **118.4 ms** |

**Strictly additive, at about 40 ms a spawn — so plugins run sequentially, not
concurrently.** That answers the question the earlier floor left open, and it is
the number that decides how many scanners are worth running: a third plugin
costs as much as the first.

gitleaks is two spawns because the plugin wraps the binary. Its figure here is
pessimistic: the stub standing in for the binary is a Python process, and the
real gitleaks is Go, which starts faster.

### What is not scanned

The contents of uploaded files. Media goes to object storage under a presigned
URL, so the bytes never pass through the server and no hook can see them. The
description beside a file is scanned like any other text; the file is not.

Decided rather than overlooked ([#160](https://github.com/PCBZ/polymnemo/issues/160)):

- the bytes would have to be fetched back out of object storage to be read, so
  it could only ever be detect-and-delete, not prevention
- the realistic case is a screenshot of a terminal, which a text scanner cannot
  read at all — catching it would need OCR, not better rules
- media defaults to a private namespace, unlike text, which defaults to the
  world-readable `shared` — so the exposure is to the person who uploaded it

A filename check was considered and rejected: a name says nothing about its
contents, renaming defeats it, and it would refuse legitimate uploads such as
`.env.example` in exchange for a check anyone can step around.

### Still outstanding

These need a deployment and are not in the table above:

- image size with the gitleaks binary added
- cold start measured on Container Apps rather than a laptop
- peak memory against the 135 MB that made 1 GiB safe
- the real detector's own cost, on top of this floor

### Redoing it

Point `POLYMNEMO_RSP_CONFIG` at a config naming `tests/rsp_fake_plugin.py`, and
time `RSPGuard(...)` for the handshake and `guard.inspect([...])` per chunk. The
plugin answers `ALLOW` without inspecting content, so what is left is transport:
spawn, write one JSON object, read one back, reap.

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

# Reading a Postgres EXPLAIN plan

## Always use ANALYZE

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT ...
```

Without `ANALYZE` you get the planner's guess. With it you get actual row counts
and timing, and the guesses are usually wrong in the interesting cases.

## Read it inside out

The most indented node runs first. Work outwards. For each node check:

1. **rows estimate vs actual** — off by more than ~10x means stale statistics or
   a correlation the planner does not know about.
2. **loops** — a node with `loops=10000` and 1ms each is 10 seconds.
3. **buffers** — `read` counts pages from disk, `hit` from shared buffers.

```text
Nested Loop  (cost=0.85..1234.56 rows=100 width=64) (actual time=0.05..42.1 rows=87 loops=1)
  ->  Index Scan on orders  (cost=... rows=1) (actual time=0.02..0.03 rows=1 loops=1)
  ->  Seq Scan on items  (cost=... rows=10000) (actual time=0.01..20.0 rows=10000 loops=87)
        Filter: (order_id = orders.id)
        Rows Removed by Filter: 990000
```

That `Seq Scan` inside the loop is the problem: 87 loops x 1M rows scanned.

## Fixes in order of effort

1. `ANALYZE table;` — cheap, fixes stale stats.
2. Add the missing index on `items(order_id)`.
3. Rewrite the query (avoid `OR` across columns, avoid functions on indexed
   columns).
4. `SET enable_seqscan = off` only to prove a point, never in production.

## When the estimate is wrong because of correlation

```sql
CREATE STATISTICS items_order_city (dependencies)
ON order_id, city FROM items;
ANALYZE items;
```

Extended statistics help when two columns are correlated and the planner
multiplies independent selectivities.

# PostgreSQL Query Optimization Tutorial (Recent Commits)

This tutorial explains the PostgreSQL/query-performance improvements made across these commits:

- `29b036d` (2026-02-21) - Some performance improvements
- `e254c62` (2026-02-23) - db query performance improvements
- `8cf2e27` (2026-02-23) - Handle provider duplicates and polish add provider UI
- `75f5bdb` (2026-02-23) - More performance improvements

The goal is to show what changed, why it helps, and what PostgreSQL trick was used.

## Step 1: Replace broad `ILIKE` scans with PostgreSQL Full-Text Search

### What changed
- Added GIN functional indexes for doctors, hospitals, and diagnostic centers.
- Doctor search moved from multiple `ILIKE '%term%'` conditions to:
  - `to_tsvector(...) @@ websearch_to_tsquery(...)`
  - plus fallback `ILIKE` on department name.

### PostgreSQL trick
- `GIN` index on `to_tsvector(...)` makes text search index-driven.
- `websearch_to_tsquery('english', :search)` supports natural search input.

### Why it helps
- `ILIKE '%term%'` usually scans many rows.
- FTS + GIN turns it into dictionary-style lookup, which scales far better.

## Step 2: Batch many `COUNT(*)` queries into one DB round-trip

### What changed
- Admin and home stats endpoints replaced many separate `await db.execute(count_query)` calls with scalar subqueries inside one `SELECT`.

### PostgreSQL trick
- Use `scalar_subquery()` values as columns:

```sql
SELECT
  (SELECT count(*) FROM doctors WHERE ...) AS total_doctors,
  (SELECT count(*) FROM hospitals WHERE ...) AS total_hospitals,
  ...
```

### Why it helps
- Fewer network round-trips between app and PostgreSQL.
- Lower latency spikes for dashboard/home payloads.

## Step 3: Avoid unnecessary joins and relationship loading

### What changed
- Doctors endpoint only joins `departments` when `search` is present.
- Added `noload(...)` for heavy relationships not needed in list/detail payloads.
- Hero endpoint used `load_only(...)` to fetch only required columns.

### PostgreSQL trick
- Keep query shape minimal: fewer joins, fewer columns, less row width.

### Why it helps
- Less work for planner/executor.
- Less data transferred from PostgreSQL to application memory.

## Step 4: Use window functions to return rows and total count together

### What changed
- Doctors/hospitals list endpoints switched to:
  - one main query for paginated rows
  - `count(id) OVER()` as `total_count`
- Added `include_total=false` option to skip count for fast infinite-scroll style requests.

### PostgreSQL trick
- `COUNT(*) OVER()` computes total for filtered result set in same query.

```sql
SELECT d.*, COUNT(d.id) OVER() AS total_count
FROM doctors d
WHERE ...
ORDER BY ...
LIMIT :size OFFSET :offset;
```

### Why it helps
- Removes a second count query in common list requests.
- Gives explicit control to skip expensive totals when frontend does not need them.

## Step 5: Add partial + composite indexes that match real filters and sorting

### What changed
- Added indexes like:
  - `doctors (average_rating DESC, id DESC) WHERE deleted_at IS NULL AND status='approved'`
  - `doctors (created_at DESC, id DESC) ...`
  - `hospitals (...) ...`
  - city/country/department filter indexes
  - `cities (name ASC, id ASC) WHERE deleted_at IS NULL`

### PostgreSQL trick
- Partial index: only active/approved rows are indexed.
- Composite index: column order follows `WHERE` + `ORDER BY` patterns.

### Why it helps
- Smaller indexes, faster scans.
- Better support for top-rated/newest/feed query patterns.

## Step 6: Choose eager-loading strategy by result size (`selectinload` vs `joinedload`)

### What changed
- Hero endpoint moved from `selectinload` to `joinedload` for very small fixed-size result sets (top 2 doctors, top 1 hospital, etc.).

### PostgreSQL trick
- For tiny result sets, one joined query can be cheaper than multiple follow-up selects.

### Why it helps
- Fewer SQL statements on hot endpoint (`/home/hero`).

## Step 7: Improve connection/session behavior for PostgreSQL

### What changed
- Moved from `NullPool` to configured async connection pool.
- Added `pool_pre_ping`, pool sizing, timeout, recycle config.
- Kept statement cache configurable (default `0`) for PgBouncer compatibility.
- Session dependency now commits only when data changed; read-only requests avoid unnecessary commit.

### PostgreSQL trick
- Pooling reduces connection setup overhead.
- Avoiding unnecessary `COMMIT` saves a DB round-trip on read-only requests.

### Why it helps
- Better throughput under concurrent traffic.
- Lower p95/p99 latency on read-heavy APIs.

## Step 8: Add repeatable benchmark workflow

### What changed
- Added `backend/benchmark_api.py` to measure cold/warm/miss-style latency for hero/doctors/hospitals endpoints.

### Why it helps
- Makes optimization measurable.
- Helps compare query/index changes using p95/p99 instead of guesswork.

## Key Lessons for Junior Engineers

1. Start with query shape first: remove unnecessary joins/columns.
2. Cut DB round-trips: batch counts and combine list+total when possible.
3. Match indexes to real predicates and sort order, not generic assumptions.
4. Prefer partial indexes when most rows are not part of hot queries.
5. Use FTS + GIN for serious search; avoid relying only on `%ILIKE%`.
6. Measure every change with consistent benchmarks before and after.

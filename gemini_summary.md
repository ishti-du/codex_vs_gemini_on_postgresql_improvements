# PostgreSQL Query Optimization: A Step-by-Step Tutorial

Improving database performance is one of the most impactful skills a backend engineer can master. In the recent updates to **RateDoc**, we implemented several PostgreSQL and SQLAlchemy "tricks" that significantly reduced latency and improved scalability.

This tutorial breaks down these improvements into simple, actionable steps that any junior engineer can follow.

---

## 1. The "Single Round-Trip" Strategy (Batching Counts)

**Problem:** In the admin dashboard, we needed to show counts for doctors, hospitals, reviews, and users.
*   *Old Way:* 10 separate `SELECT COUNT(*)` queries. This meant 10 trips from the backend to the database. If each trip takes 20ms, that's 200ms of just "waiting."
*   *New Way:* Use **Scalar Subqueries** to fetch everything in one go.

### The PostgreSQL Trick
You can put subqueries in your `SELECT` statement to get multiple independent values at once.

```python
# Instead of 10 awaits, we do 1 await with subqueries
total_doctors = select(func.count(Doctor.id)).scalar_subquery()
total_reviews = select(func.count(Review.id)).scalar_subquery()

# Single execution!
result = await db.execute(
    select(
        total_doctors.label("doctors"),
        total_reviews.label("reviews")
    )
)
```

**Why it’s faster:** It reduces network latency overhead. One round-trip is almost always better than ten.

---

## 2. Surgical Eager Loading (`load_only` & `noload`)

**Problem:** When we fetched a "Doctor," SQLAlchemy would often fetch *every* column (including long "about me" texts) and *every* relationship (like all hospital associations), even if we only needed the name and rating.

### The PostgreSQL Trick
Use `load_only()` to specify exactly which columns you want, and `noload()` to explicitly block relationships you don't need.

```python
query = select(Doctor).options(
    load_only(Doctor.name, Doctor.average_rating), # Fetch only 2 columns
    noload(Doctor.hospital_associations)           # Don't even think about loading this
)
```

**Why it’s faster:**
1.  **Less Data:** The DB sends fewer bytes over the wire.
2.  **Less Memory:** Your Python app doesn't have to create massive objects with data you'll never use.

---

## 3. Partial & Composite Indexes (The Superpower)

**Problem:** The landing page shows "Top 2 Rated Doctors." Searching the entire `doctors` table for the highest rating is slow as the table grows.

### The PostgreSQL Trick: Partial Indexing
Why index the *whole* table when we only care about `approved` doctors?
```sql
CREATE INDEX idx_doctors_live_rating
ON doctors (average_rating DESC, id DESC)
WHERE status = 'approved' AND deleted_at IS NULL;
```

**What makes this "Advanced":**
*   **Partial Index (`WHERE`):** The index only tracks "approved" doctors. It’s tiny and fast to update.
*   **Composite Index (`rating, id`):** By including `id`, we help PostgreSQL with tie-breaking and sorting, avoiding a "filesort" operation in memory.

---

## 4. Full-Text Search (FTS) with Functional Indexes

**Problem:** We wanted to suggest departments (like "Cardiology") when a user types symptoms (like "chest pain"). A simple `LIKE '%chest%'` is very slow.

### The PostgreSQL Trick: GIN + to_tsvector
We created a **Functional Index** that pre-calculates a "searchable vector" of the description.

```sql
CREATE INDEX ix_departments_description_fts_gin
ON departments
USING gin (to_tsvector('english', coalesce(description, '')));
```

**Why it’s faster:** PostgreSQL uses a **GIN (Generalized Inverted Index)**. Instead of scanning every row, it looks up words in a dictionary-style index, returning results in milliseconds.

---

## 5. PgBouncer & Statement Caching

**Problem:** In production, we use **PgBouncer** to manage connections. PgBouncer (in "transaction mode") hates "Prepared Statements" because they are tied to a specific connection.

### The Configuration Trick
We set `statement_cache_size=0` in our database engine.

```python
connect_args={
    "prepared_statement_cache_size": 0,
    "statement_cache_size": 0,
}
```

**Why this matters:** Without this, your app might crash in production with errors like `prepared statement "S_1" already exists`. Setting this to `0` makes your app "Stateless" and ready for high-traffic scaling.

---

## 6. Smart Commit Logic (Saving the Last Trip)

**Problem:** Most API requests are `GET` requests. Even if we don't change anything, a standard middleware might still send a `COMMIT` command to the database.

### The Optimization
Check if the session is "dirty" (has changes) before committing.

```python
if session.new or session.dirty or session.deleted:
    await session.commit()
else:
    await session.rollback() # Faster for read-only!
```

**Why it’s faster:** A `COMMIT` requires the database to ensure data is written to disk (FSYNC). A `ROLLBACK` for a read-only session is much "cheaper" and faster.

---

## Summary for Junior Engineers

1.  **Stop N+1 Queries:** Use `joinedload` or subqueries to get everything in one trip.
2.  **Be Stingy with Columns:** Only fetch what you need with `load_only`.
3.  **Indexes are NOT "Set and Forget":** Use `WHERE` clauses in indexes (**Partial**) to keep them lean.
4.  **Order Matters:** In a Composite Index, the order of columns should match your `ORDER BY` clause.
5.  **Watch the Network:** Every trip to the DB is a latency penalty. Batch your work!

Happy Coding! 🚀

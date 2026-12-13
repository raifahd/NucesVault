# 10 — Partial Indexing (Filtered / Conditional Indexes)

**Primary Course Sources:**
- `8- Indexing Techniques II.ppt` — Slide 28 (+ Speaker Notes: *"Partial indexing is not yet a mainstream technique, but it will be introduced into commercial products within the next year or so."*)

---

## 1. Core Concept & Architectural Motivation

A traditional B-Tree index stores **1 index entry for every single row in the table ($r$ entries)** — even when **95%–99% of rows contain useless or unqueried values** such as:
- `NULL` values (e.g., `shipped_at IS NULL` in an orders table of 50M rows where only 10,000 orders are unshipped),
- Unselective majority values (Slide 28 example: indexing `education_cd` **only for `'G'` [Graduate]**, while omitting `'B'`, `'H'`, `'A'` because `'B'`/`'H'` are too common to ever benefit from an index lookup!),
- Historical/archived flags (`status = 'ARCHIVED'` vs `status = 'ACTIVE'`, `is_deleted = false`), or
- Outliers/anomalies (`error_flag = true`, `fraud_score > 0.9`).

A **Partial Index** (also called a **Filtered Index**) builds a B-Tree over **only the subset of rows satisfying a `WHERE` filter predicate $P_{\text{idx}}$**:
$$\text{Entries in Partial Index} = r_{\text{sub}} = \sigma_{P_{\text{idx}}}(\text{Table}) \ll r$$

### Three Simultaneous Wins
1. **Tiny Storage Footprint & Higher Cache Residency:** Shrinking an index from $20{,}000{,}000$ entries to $100{,}000$ entries cuts index disk size by **$200\times$**, often keeping the entire index pinned permanently in RAM buffer cache (often shrinking B-Tree height from 4 levels down to 2 levels!).
2. **Near-Zero DML Write Amplification:** If an `INSERT` or `UPDATE` touches a row that **does not satisfy $P_{\text{idx}}$** (and previously did not satisfy $P_{\text{idx}}$), **the database does zero I/O or locking on the partial index**!
3. **Partial Uniqueness Enforcement:** Enforces uniqueness *only* over active/non-deleted rows (`UNIQUE (email) WHERE deleted_at IS NULL`), impossible with standard full `UNIQUE` constraints without ugly trigger hacks.

---

## 2. Base Table vs. Full Index vs. Partial Index Structures

Consider a miniature **`ORDERS`** table of **$r = 12$ rows** across **$b = 4$ blocks** ($bfr = 3$ rows/block). Most orders are `'DELIVERED'` (`9/12 = 75%`); operational dashboards only query `'PENDING'` (`3/12 = 25%`) or `'CA'`+`'G'` subsets.

### Base Table (`ORDERS`)
| Block # | RID | `order_id` | `status` | `customer_id` | `shipped_at` |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | `(1,1)` | 5001 | `'DELIVERED'` | 101 | `2025-01-02` |
| **1** | `(1,2)` | 5002 | **`'PENDING'`** | 108 | `NULL` |
| **1** | `(1,3)` | 5003 | `'DELIVERED'` | 102 | `2025-01-03` |
| **2** | `(2,1)` | 5004 | `'DELIVERED'` | 105 | `2025-01-03` |
| **2** | `(2,2)` | 5005 | `'DELIVERED'` | 101 | `2025-01-04` |
| **2** | `(2,3)` | 5006 | **`'PENDING'`** | 104 | `NULL` |
| **3** | `(3,1)` | 5007 | `'DELIVERED'` | 109 | `2025-01-05` |
| **3** | `(3,2)` | 5008 | `'DELIVERED'` | 103 | `2025-01-05` |
| **3** | `(3,3)` | 5009 | `'DELIVERED'` | 107 | `2025-01-06` |
| **4** | `(4,1)` | 5010 | `'DELIVERED'` | 102 | `2025-01-07` |
| **4** | `(4,2)` | 5011 | **`'PENDING'`** | 108 | `NULL` |
| **4** | `(4,3)` | 5012 | `'DELIVERED'` | 106 | `2025-01-08` |

### Structure Comparison ($bfri = 4$ entries per leaf block)

#### Option A: Full B-Tree Index `idx_full_cust ON orders(status, customer_id)` — **12 entries = 3 Leaf Blocks**
| Leaf Block | Index Entries `(status, customer_id) -> RID` | Waste? |
| :---: | :--- | :--- |
| **Leaf 1** | `('DELIVERED',101)->(1,1)`, `('DELIVERED',101)->(2,2)`, `('DELIVERED',102)->(1,3)`, `('DELIVERED',102)->(4,1)` | Historical dead weight |
| **Leaf 2** | `('DELIVERED',103)->(3,2)`, `('DELIVERED',105)->(2,1)`, `('DELIVERED',106)->(4,3)`, `('DELIVERED',107)->(3,3)` | Historical dead weight |
| **Leaf 3** | `('DELIVERED',109)->(3,1)`, **`('PENDING',104)->(2,3)`**, **`('PENDING',108)->(1,2)`**, **`('PENDING',108)->(4,2)`** | Only 3 active entries! |

#### Option B: Partial B-Tree Index `idx_pending_cust ON orders(customer_id) WHERE status = 'PENDING'` — **3 entries = 1 Leaf Block**
| Leaf Block | Key (`customer_id`) | `RID` | Notes |
| :---: | :---: | :---: | :--- |
| **Leaf 1** | `104` | `(2,3)` | No need to even store `status` in the key — every entry is guaranteed `'PENDING'`! |
| **Leaf 1** | `108` | `(1,2)` | **3 entries total** instead of 12 (**75% smaller** in this tiny table, **99.9% smaller** in production!). |
| **Leaf 1** | `108` | `(4,2)` | New `'DELIVERED'` inserts **never touch this index**; updating `5002` to `'DELIVERED'` **removes 1 tiny entry** from Leaf 1! |

> **Observe a Subtle Key Compression Bonus:**
> In `idx_pending_cust`, because the index predicate guarantees `status = 'PENDING'`, you don't even have to store `status` inside the index tuple (narrower $R_i$, higher $bfri$)!

---

## 3. Exact Mathematical Formulas

Let:
- $r$ = total rows in base table
- $f_{\text{idx}} \in (0, 1]$ = fraction of rows matching the index predicate $P_{\text{idx}}$, so indexed rows $r_{\text{sub}} = f_{\text{idx}} \cdot r$
- $K_{\text{partial}} \le K_{\text{full}}$ = key bytes (often omitting the constant predicate column!)
- $bfri_{\text{partial}} = \lfloor B / (K_{\text{partial}} + \text{RID\_size}) \rfloor$

### 1. Storage Size Savings
$$b_{i,\text{full}} = \left\lceil \frac{r}{bfri_{\text{full}}} \right\rceil \qquad \text{vs.} \qquad b_{i,\text{partial}} = \left\lceil \frac{f_{\text{idx}} \cdot r}{bfri_{\text{partial}}} \right\rceil$$
- Storage Reduction Ratio: $\approx \mathbf{1 / f_{\text{idx}}}$ (e.g., if $f_{\text{idx}} = 1\%$, partial index uses **$\sim 100\times$ fewer blocks**!).

### 2. B-Tree Height & Point Lookup Cost
Let tree fanout be $F \approx bfri$:
$$h_{\text{full}} = \lceil \log_F(r) \rceil \qquad \text{vs.} \qquad h_{\text{partial}} = \lceil \log_F(f_{\text{idx}} \cdot r) \rceil$$
- **Index Scan Cost** (when query predicate $P_q \implies P_{\text{idx}}$):
  $$\text{Cost}_{\text{Index}} = h_{\text{partial}} + \left\lceil \frac{Q}{bfri_{\text{partial}}} \right\rceil \quad (\text{usually } \le 1\text{–}2\text{ buffer hits since } b_{i,\text{partial}}\text{ stays cached in RAM!})$$

### 3. DML Maintenance Write Cost (Amortized per Row Write)
Suppose fraction $p_{\text{match}}$ of `INSERT`s / `UPDATE`s affect rows satisfying $P_{\text{idx}}$:
$$\text{Expected Index Updates (Partial)} = p_{\text{match}} \times \text{WriteCost}_{\text{BTree}} \ll 1.0 \times \text{WriteCost}_{\text{BTree}}$$
*(Example: An order starts `'PENDING'` $\rightarrow$ enters partial index; shifts to `'SHIPPED'` $\rightarrow$ exits partial index; subsequent updates `'IN_TRANSIT'`, `'OUT_FOR_DELIVERY'`, `'DELIVERED'`, `'REVIEWED'` **never touch the partial index at all!**)*

---

## 4. Comprehensive Numerical Examples (Every Case Covered)

Use a Data Warehouse scale example modeled on **Slide 28** (`8- Indexing Techniques II.ppt`):
- Table: **`ORDERS`**, $r = 20{,}000{,}000$ rows, Base $bfr = 64 \implies b = 312{,}500$ blocks
- Block size: $B = 32{,}768\text{ B}$, `RID` = $8\text{ B}$
- Full Index on `shipped_at` ($4\text{ B} + 8\text{ B} = 12\text{ B}$, $bfri = 2{,}730$):
  $$b_{i,\text{full}} = \left\lceil \frac{20{,}000{,}000}{2{,}730} \right\rceil = \mathbf{7{,}327\text{ blocks}}\ (\approx 229\text{ MB})$$
- **Unshipped Queue:** Only **$r_{\text{sub}} = 20{,}000$ rows ($f_{\text{idx}} = 0.1\%$)** currently have `shipped_at IS NULL`!
- Partial Index `idx_unshipped_orders ON orders(order_id) WHERE shipped_at IS NULL` ($4\text{ B} + 8\text{ B} = 12\text{ B}$, $bfri = 2{,}730$):
  $$b_{i,\text{partial}} = \left\lceil \frac{20{,}000}{2{,}730} \right\rceil = \mathbf{8\text{ blocks}}\ (\approx 256\text{ KB — } \mathbf{916\times\text{ smaller!}})$$

### Case 1: Query Matches the Index Predicate Exactly
```sql
SELECT order_id, customer_id FROM orders
WHERE shipped_at IS NULL AND order_id > 19950000;
```
*(Matches $Q = 150$ rows.)*
- **Predicate Implication Check:** Does `(shipped_at IS NULL AND order_id > 19950000)` logically imply `shipped_at IS NULL`? **YES.**
- **Index Read:** Scans $\lceil 150 / 2{,}730 \rceil = \mathbf{1\text{ leaf block}}$ inside an 8-block index (entire index lives in L1/buffer RAM: **0 disk index I/Os**!).
- **Base Read:** $\min(150, 312{,}500) \approx 150$ base blocks (and if `order_id` is append-ordered, those 150 rows sit tightly near the end of the table $\implies \sim 3$–$10$ blocks!).

### Case 2: Query Predicate is STRICTER Than the Index Predicate (`P_q => P_idx`)
Consider Slide 28's `education_cd` example:
Suppose `'G'` is $1{,}333{,}333$ rows ($6.7\%$), while `'B'`, `'H'`, `'A'` make up $93.3\%$ of rows (`18.67M` rows).
Partial Index: `CREATE INDEX idx_cust_grad ON customer(state_cd, customer_id) WHERE education_cd = 'G';`
Query:
```sql
SELECT customer_id FROM customer
WHERE education_cd = 'G' AND state_cd = 'CA';
```
- Notice the partial index is keyed on `(state_cd, customer_id)` (not `education_cd`!), yet `P_q` (`education_cd = 'G' AND state_cd = 'CA'`) **implies** `education_cd = 'G'`!
- **Index Size:** Only covers $1.33\text{M}$ graduate rows instead of $20\text{M}$ (**$15\times$ smaller** than a full composite index on `(education_cd, state_cd, customer_id)`!).
- **Execution:** Optimizer proves `education_cd = 'G'` holds, uses `idx_cust_grad` to seek directly to `state_cd = 'CA'`, AND **executes an Index-Only Scan** (zero base reads!) because `customer_id` is in the index!

### Case 3: Failure Mode — Query Outside Partial Predicate (`P_q` Does NOT Imply `P_idx`)
```sql
SELECT * FROM orders
WHERE shipped_at >= DATE '2025-06-01';   -- Looking for ALREADY SHIPPED orders!
```
OR:
```sql
SELECT * FROM customer
WHERE education_cd = 'B' AND state_cd = 'CA';  -- Looking for Bachelors, not Graduates!
```
OR even subtle boolean trap:
```sql
SELECT * FROM customer
WHERE education_cd IN ('G', 'B') AND state_cd = 'CA';  -- INcludes 'B'!
```
- **Predicate Implication Check:**
  - Does `education_cd IN ('G', 'B')` imply `education_cd = 'G'`? **NO!** `'B'` rows are **missing** from `idx_cust_grad`!
  - If the optimizer used `idx_cust_grad`, it would silently **return wrong results (missing all `'B'` rows)**!
- **Result:** The optimizer **MUST reject `idx_cust_grad`** and fall back to **Full Table Scan (`312,500` blocks)** (or another full index).
- **Critical Design Rule:** Partial indexes must ONLY be relied upon when every critical query predicate **logically implies** the partial index's `WHERE` clause (or use parameterized constants carefully — **prepared statements with `$1` bind variables often CANNOT prove predicate implication at prepare time!**).

### Case 4: The Bind Parameter Trap (`WHERE status = $1` vs. Literal `'PENDING'`)
- Suppose your application executes `PREPARE q AS SELECT * FROM orders WHERE status = $1;`.
- When `$1 = 'PENDING'`, you *want* `idx_pending_orders (customer_id) WHERE status = 'PENDING'`.
- **TRAP:** At generic plan compile time, the planner does not know whether `$1` will be `'PENDING'` or `'DELIVERED'`, so a **generic plan CANNOT use a partial index** filtered on `'PENDING'`!
- **Fix:** Either also include the filter explicitly as a constant (`WHERE status = 'PENDING' AND status = $1` when appropriate), use PostgreSQL custom plans (`plan_cache_mode`), or pass literals for low-frequency status paths.

### Case 5: Partial Unique Index (Killer OLTP + DW Staging Feature)
Suppose `users` allows soft deletion (`deleted_at TIMESTAMPTZ`):
- **Broken Approach:** `UNIQUE (email)` $\rightarrow$ prevents a deleted user from ever re-registering with the same email!
- **Partial Unique Solution:**
  ```sql
  CREATE UNIQUE INDEX uq_active_user_email ON users (email) WHERE deleted_at IS NULL;
  ```
  - 5 deleted rows can share `'ali@example.com'`, while **at most 1 active row (`deleted_at IS NULL`)** can ever hold `'ali@example.com'`, enforced atomically by the database engine!

---

## 5. Real-World Engine Support & Runnable PostgreSQL Demo

| Engine | Support & Exact Terminology |
| :--- | :--- |
| **PostgreSQL** | **First-class native support since 7.2** (originated in UC Berkeley POSTGRES!). Syntax: `CREATE INDEX idx ON tbl(cols) WHERE predicate;`. Supports partial `UNIQUE` indexes, partial GIN/GiST/BRIN indexes, and `Index Only Scan` on partial indexes! |
| **SQL Server / Azure SQL** | Supported since SQL Server 2008 as **Filtered Indexes** (`CREATE NONCLUSTERED INDEX ... WHERE col IS NOT NULL`), with stricter rules (no `OR`, requires `SET QUOTED_IDENTIFIER ON`). |
| **SQLite** | Full support (`CREATE INDEX ... WHERE ...`) since 3.8.0. |
| **Oracle Database** | Wait — Oracle added **Indexing for Partitioned Tables (`INDEXING PARTIAL`)** in 12c (at partition level, not arbitrary row-level `WHERE`!). For arbitrary row-level filtering in Oracle, developers must use **Function-Based Indexes** returning `NULL` for excluded rows (`CASE WHEN status = 'PENDING' THEN customer_id ELSE NULL END`) because Oracle B-Trees omit all-`NULL` entries! |
| **MySQL / InnoDB** | **No native partial indexes (`WHERE` in `CREATE INDEX` is unsupported).** Workaround uses generated virtual columns yielding `NULL` for excluded rows (though MySQL *still* indexes `NULL`s, so it saves key width/sort overhead less cleanly than PostgreSQL). |

### Runnable PostgreSQL Experiment: Full vs. Partial Size, Implication Check, & DML Bypass
```sql
DROP TABLE IF EXISTS part_orders;
CREATE TABLE part_orders (
    order_id     INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id  INT NOT NULL,
    status       TEXT NOT NULL,
    amount       NUMERIC(10,2) NOT NULL,
    notes        TEXT DEFAULT repeat('N', 100)
);

-- Insert 500,000 rows: 99.5% 'DELIVERED', 0.5% (2,500 rows) 'PENDING'
INSERT INTO part_orders (customer_id, status, amount)
SELECT
    (g % 20000) + 1,
    CASE WHEN g % 200 = 0 THEN 'PENDING' ELSE 'DELIVERED' END,
    (g % 1000)::numeric
FROM generate_series(1, 500000) AS g;

-- Compare a FULL composite index vs a PARTIAL index!
CREATE INDEX idx_orders_full    ON part_orders (status, customer_id);
CREATE INDEX idx_orders_partial ON part_orders (customer_id) WHERE status = 'PENDING';
VACUUM ANALYZE part_orders;

-- 1. Dramatic Disk Size Comparison!
SELECT
    pg_size_pretty(pg_relation_size('part_orders'))        AS base_table_size,
    pg_size_pretty(pg_relation_size('idx_orders_full'))    AS full_index_size,
    pg_size_pretty(pg_relation_size('idx_orders_partial')) AS partial_index_size;

-- 2. Case 1 (Implication holds): Planner picks tiny idx_orders_partial (tiny Buffers!)
EXPLAIN (ANALYZE, BUFFERS)
SELECT customer_id, amount FROM part_orders
WHERE status = 'PENDING' AND customer_id = 100;

-- 3. Case 3 (Outside subset): 'DELIVERED' CANNOT use idx_orders_partial -> falls back!
EXPLAIN (ANALYZE, BUFFERS)
SELECT COUNT(*) FROM part_orders
WHERE status = 'DELIVERED' AND customer_id = 100;

-- 4. Partial Index-Only Scan! (status='PENDING' + customer_id covered with 0 Heap Fetches after VACUUM!)
EXPLAIN (ANALYZE, BUFFERS)
SELECT COUNT(*) FROM part_orders
WHERE status = 'PENDING' AND customer_id BETWEEN 100 AND 500;
```


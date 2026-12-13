# 08 — Covered Indexing (Covering Index & `INCLUDE` Payload)

**Primary Course Sources:**
- `8- Indexing Techniques II.ppt` — Slides 19–23 (+ Speaker Notes)
- **Paulraj Ponniah**, *Data Warehousing Fundamentals* — Ch. 18, p. 478 (*"Index-Only Reads"*)

---

## 1. Core Concept & Architectural Motivation

A normal **Composite Index** eliminates multi-index intersection (`AND`/`OR`), **but if your `SELECT`, `GROUP BY`, or `JOIN` clause requests any column not stored inside the index, the DBMS must still dereference every `RID` back to the Base Table!** That random base-table dereference (`min(Q, b)` I/Os) is frequently 90%+ of total query cost.

A **Covered Index** (also called a **Covering Index** or **Fat Index**) is a special case of a Composite Index that **contains ALL columns referenced anywhere in the query** (`WHERE`, `SELECT`, `JOIN`, `GROUP BY`, `ORDER BY`).

> **Result — Index-Only Execution (`Cost_Base = 0`):**
> The query engine answers the entire query **strictly from the index leaf blocks** and **never touches the Base Table**!
>
> *(Historical Context from Slide 19 Speaker Note: RDBMS vendors heavily adopted covered indexing optimizations specifically to accelerate **TPC-D** analytical benchmark queries.)*

### Standard vs. `INCLUDE` Covering Index (Slide 22 + DB2 UDB EEE Speaker Note)
- **Classic Composite Covered Index:** `CREATE INDEX idx_acct ON account(acct_id, cust_id, balance_amt);`
  - **Every** column is part of the sorted B-Tree search key (even `balance_amt`, which is sorted on every branch & leaf node even if never searched!).
- **Modern `INCLUDE` Covered Index (DB2 UDB EEE, PostgreSQL 11+, SQL Server):**
  `CREATE INDEX idx_acct_inc ON account(acct_id, cust_id) INCLUDE (balance_amt);`
  - Only `(acct_id, cust_id)` live in the **internal/branch B-Tree search structure** (keeping branch nodes tiny and shallow!).
  - `balance_amt` is stored strictly as an **unsorted payload in leaf blocks** — available for retrieval without paying search-key maintenance/sorting cost on `balance_amt` updates (unless a unique check changes) and allowing **unique constraints** on the key columns (`CREATE UNIQUE INDEX uq_acct ON account(acct_id) INCLUDE (balance_amt)`).

---

## 2. Base Table & Covered Index Table Structures

Consider a wide **`ACCOUNTS`** base table with **$r = 10$ rows** across **$b = 5$ disk blocks** ($bfr = 2$ rows/block, because each row is very wide: $500\text{ B}$ with address, notes, KYC blobs, timestamps).

### Base Table (`ACCOUNTS`) — Wide Rows ($R = 500\text{ B}, bfr = 2, b = 5$ blocks)

| Block # | RID | `acct_id` (8B) | `cust_id` (8B) | `acct_type` (2B) | `balance_amt` (8B) | `branch_notes_and_kyc` (474B) |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | `(1,1)` | 9001 | 105 | `'SA'` | $1,200 | `[474 bytes heavy payload...]` |
| **1** | `(1,2)` | 9002 | 101 | `'CH'` | $4,500 | `[474 bytes heavy payload...]` |
| **2** | `(2,1)` | 9003 | 103 | `'SA'` | $3,100 | `[474 bytes heavy payload...]` |
| **2** | `(2,2)` | 9004 | 101 | `'SA'` | $8,900 | `[474 bytes heavy payload...]` |
| **3** | `(3,1)` | 9005 | 104 | `'CH'` | $250 | `[474 bytes heavy payload...]` |
| **3** | `(3,2)` | 9006 | 102 | `'CH'` | $15,000 | `[474 bytes heavy payload...]` |
| **4** | `(4,1)` | 9007 | 101 | `'FD'` | $25,000 | `[474 bytes heavy payload...]` |
| **4** | `(4,2)` | 9008 | 102 | `'SA'` | $600 | `[474 bytes heavy payload...]` |
| **5** | `(5,1)` | 9009 | 103 | `'CH'` | $9,400 | `[474 bytes heavy payload...]` |
| **5** | `(5,2)` | 9010 | 105 | `'FD'` | $50,000 | `[474 bytes heavy payload...]` |

### Contrast Two Indexes for Query: `SELECT cust_id, SUM(balance_amt) FROM accounts WHERE acct_type = 'SA' GROUP BY cust_id;`

#### Structure A: Standard Non-Covered Index `idx_acct_type (acct_type)` ($R_i = 2 + 8 = 10\text{ B}$)
*Only stores `acct_type` + `RID` — does NOT contain `cust_id` or `balance_amt`!*

| Index Leaf | `acct_type` | `RID` | Can answer `SUM(balance_amt)` without Base Table? |
| :---: | :---: | :---: | :---: |
| **Leaf 1** | `'CH'` $\times 4$, `'FD'` $\times 2$, `'SA'` $\times 4$ | `(1,2)`, ..., **`(1,1),(2,1),(2,2),(4,2)`** | **NO!** Must read Base Blocks 1, 2, 4 (3 heavy base I/Os). |

#### Structure B: Covered Index with `INCLUDE`: `idx_cov_sa ON accounts(acct_type, cust_id) INCLUDE (balance_amt)`
*Key = `(acct_type, cust_id)` (10B), Payload = `balance_amt` (8B) + `RID` (8B) = **$R_{i,\text{cov}} = 26\text{ B}$** (vs $500\text{ B}$ base row — **$19\times$ skinnier**!). Suppose $bfri_{\text{cov}} = 5$ $\implies b_{i,\text{cov}} = 2$ leaf blocks.*

| Index Leaf | Key `(acct_type, cust_id)` *(Sorted)* | Payload `INCLUDE` *(Unsorted)* | `RID` | Notes |
| :---: | :---: | :---: | :---: | :--- |
| **Leaf 1** | `('CH', 101)` | `$4,500` | `(1,2)` | |
| **Leaf 1** | `('CH', 102)` | `$15,000` | `(3,2)` | |
| **Leaf 1** | `('CH', 103)` | `$9,400` | `(5,1)` | |
| **Leaf 1** | `('CH', 104)` | `$250` | `(3,1)` | |
| **Leaf 1** | `('FD', 101)` | `$25,000` | `(4,1)` | |
| **Leaf 2** | `('FD', 105)` | `$50,000` | `(5,2)` | |
| **Leaf 2** | **`('SA', 101)`** | **`$8,900`** | `(2,2)` | `'SA'` starts contiguously |
| **Leaf 2** | **`('SA', 102)`** | **`$600`** | `(4,2)` | Notice `cust_id` is **pre-sorted**! |
| **Leaf 2** | **`('SA', 103)`** | **`$3,100`** | `(2,1)` | **Zero** sort needed for `GROUP BY cust_id`! |
| **Leaf 2** | **`('SA', 105)`** | **`$1,200`** | `(1,1)` | **1 Leaf I/O + 0 Base I/Os!** |

---

## 3. Exact Mathematical Formulas

Let:
- $R$ = base table row width (bytes), $b = \lceil r / bfr \rceil$ = base table blocks
- $R_{i,\text{cov}} = \sum_{j \in \text{key}} K_j + \sum_{k \in \text{include}} K_k + \text{RID\_size}$
- $bfri_{\text{cov}} = \lfloor B / R_{i,\text{cov}} \rfloor$
- $b_{i,\text{cov}} = \lceil r / bfri_{\text{cov}} \rceil$

### Cost Formulas Across Modes

1. **Mode 1 — Covered Selective Seek (`WHERE` uses leading key):**
   $$\text{Cost}_{\text{Index}} = \left\lceil \frac{Q_c}{bfri_{\text{cov}}} \right\rceil \quad (+ \text{tree depth } \approx 2), \qquad \mathbf{\text{Cost}_{\text{Base}} = 0}$$
2. **Mode 2 — Covered "Thin Table" Full Index Scan (Slide 20):**
   *Query needs every row (no `WHERE`, or expression breaks seek), but only needs a few columns:*
   $$\text{Cost}_{\text{Index}} = b_{i,\text{cov}} = \left\lceil \frac{r}{bfri_{\text{cov}}} \right\rceil, \qquad \mathbf{\text{Cost}_{\text{Base}} = 0}$$
   *(Beats Base Full Table Scan whenever $R_{i,\text{cov}} \ll R$, i.e., $b_{i,\text{cov}} \ll b$!)*
3. **Mode 3 — Non-Covered Fallback (`SELECT` asks for 1 extra column not in index):**
   $$\text{Cost}_{\text{Total}} = \left\lceil \frac{Q_c}{bfri_{\text{cov}}} \right\rceil + \min(Q_c, b)$$
   *Index-only guarantee is **completely broken** by even 1 missing column!*

---

## 4. Comprehensive Numerical Examples (Every Case Covered)

Setup parameters modeled on `8- Indexing Techniques II.ppt` Slides 19–22:
- Rows: $r = 20{,}000{,}000$
- Block size: $B = 32{,}768\text{ B}$ ($32\text{ KB}$)
- **Wide Base Table (`CUSTOMER`):** $R = 512\text{ B} \implies bfr = \lfloor 32{,}768 / 512 \rfloor = 64 \implies b = \lceil 20{,}000{,}000 / 64 \rceil = \mathbf{312{,}500\text{ blocks}}$
- **Narrow Single Index** (`birth_dt` 4B + RID 8B = $12\text{ B}$): $bfri_{\text{narrow}} = \lfloor 32{,}768 / 12 \rfloor = 2{,}730 \implies b_i = 7{,}327$ blocks
- **Covered Index** `cust_cover_idx (customer_id, birth_dt, gender_cd)` (`8B + 4B + 1B + 8B RID = 21 B` $\approx 20\text{ B}$):
  $$bfri_{\text{cov}} = \left\lfloor \frac{32{,}768}{21} \right\rfloor = 1{,}560\text{ entries/block} \implies b_{i,\text{cov}} = \left\lceil \frac{20{,}000{,}000}{1{,}560} \right\rceil = \mathbf{12{,}821\text{ blocks}}$$
  *(Notice: Covered index occupies only **4.1%** of the base table's blocks — **$24.4\times$ smaller** than scanning the base table!)*

### Case 1: Thin Full Index Scan Replaces Full Table Scan (Slide 20)
```sql
SELECT gender_cd, COUNT(*)
FROM customer
WHERE birth_dt BETWEEN '1980-01-01' AND '1989-12-31'
GROUP BY gender_cd;
```
*(Suppose `birth_dt` is NOT the leading column — `customer_id` is!)*
- **Full Base Table Scan:** Reads all $b = \mathbf{312{,}500\text{ blocks}}$.
- **Covered Full Index Scan (`cust_cover_idx`):** Even though `customer_id` is skipped (preventing a tree seek), every column (`birth_dt`, `gender_cd`) lives inside `cust_cover_idx`! The engine scans **only the leaf pages of `cust_cover_idx`**:
  $$\text{Cost}_{\text{Total}} = 12{,}821 + 0 = \mathbf{12{,}821\text{ blocks}}$$
  **$24.4\times$ faster than Full Table Scan** without touching a single base block!

### Case 2: Selective Seek + Zero Base Table Dereferences (`cust_comp_idx` vs Covered Index)
```sql
SELECT customer_id, birth_dt, gender_cd
FROM customer
WHERE state_cd = 'CA' AND education_cd = 'G'
  AND occupation_cd = 'CONSULTANT' AND hobby_cd = 'CHESS';
```
*(Assume `state_cd, education_cd, occupation_cd, hobby_cd` matches $Q_c = 72$ rows; `R_i` with `INCLUDE(customer_id, birth_dt, gender_cd)` adds 13B $\implies R_{i,\text{cov}} \approx 49\text{ B}$, $bfri_{\text{cov}} = 668$.)*
- **Non-Covered Composite Index:** $\lceil 72 / 1{,}000 \rceil = 1$ index block + $72$ base blocks = **$73$ I/Os**.
- **Covered Composite Index (`INCLUDE (customer_id, birth_dt, gender_cd)`):** $\lceil 72 / 668 \rceil = 1$ index block + **$0$ base blocks** = **$1$ I/O**!

### Case 3: Index-Only Join Across Two Covered Indexes (Slide 21)
```sql
SELECT c.gender_cd, SUM(a.balance_amt)
FROM customer c
JOIN account a ON c.customer_id = a.customer_id
GROUP BY c.gender_cd;
```
- `cust_cover_idx (customer_id, birth_dt, gender_cd)` is already **sorted by `customer_id`**!
- `acct_cover_idx (customer_id) INCLUDE (balance_amt)` is already **sorted by `customer_id`**!
- **Execution Plan:** The database performs a **Merge Join directly on the leaf streams of the two covered indexes** (zero hash table spill, zero sorting, **0 base table I/Os on `customer` AND 0 base table I/Os on `account`**!).

### Case 4: The Width-Bloat & "Copy of Table" Failure Mode (Slide 23 + Speaker Note)
Suppose a developer gets greedy and puts **15 large `VARCHAR` columns** (`total key+include = 400 B`) into an `INCLUDE` covered index on our `512 B` base table:
- $R_{i,\text{cov}} = 400 + 8 = 408\text{ B} \implies bfri_{\text{cov}} = \lfloor 32{,}768 / 408 \rfloor = 80 \implies b_{i,\text{cov}} = \mathbf{250{,}000\text{ blocks}}$!
- **Look what breaks:**
  1. **Index size (250k blocks) $\approx$ Base table size (312.5k blocks)**! You nearly **doubled** database storage to cache a second near-copy of the table.
  2. **Queries scanning the whole index** save almost nothing ($250\text{k}$ vs $312.5\text{k}$).
  3. **Selective non-covered queries using this index suffer:** $bfri$ collapsed from $2{,}730 \rightarrow 80$, multiplying leaf I/Os by **$34\times$**!
  4. **HOT Updates Broken (PostgreSQL-specific disaster!):** In PostgreSQL, if you update a non-indexed column (`balance_amt`), PG uses **Heap-Only Tuples (HOT)** skipping *all* index writes. The moment you put `balance_amt` into an index (`INCLUDE (balance_amt)`), **every single `balance_amt` update is forbidden from being a HOT update**, triggering heavy index write amplification across *every* index on the table!

### Case 5: The Complex Expression Trap (Slide 20 Speaker Note)
Look carefully at this slight rewrite of Case 1:
```sql
SELECT gender_cd, COUNT(*)
FROM customer
WHERE EXTRACT(YEAR FROM AGE(CURRENT_DATE, birth_dt)) BETWEEN 35 AND 45
GROUP BY gender_cd;
```
- Notice the predicate wraps `birth_dt` inside `year(date - birth_dt)` (**Slide 20 Note**: *"Complex predicates like `year(date - birth_dt)` can sometimes not be evaluated by the optimizer using the index"*).
- Even if `birth_dt` IS the leading column of an index, **wrapping an indexed column in a non-SARGable function (`YEAR(...)`, `UPPER(...)`, `col + 1`) destroys B-Tree seek capability** (forces a Full Index Scan, or worse, a Full Table Scan if the optimizer rejects index pushdown!).
- **Fix:** Always rewrite predicates into **SARGable** range bounds (`birth_dt BETWEEN '1981-01-01' AND '1991-12-31'`), or build a functional/expression index.

---

## 5. Real-World Engine Internals: PostgreSQL's Visibility Map & `Heap Fetches`

**CRITICAL POSTGRESQL REALITY CHECK:**
Unlike Oracle or SQL Server, **PostgreSQL does NOT store transaction visibility (`xmin` / `xmax`) inside B-Tree index entries!**
- That means when PostgreSQL runs an **`Index Only Scan`** on a covered index, how does it know whether an entry in the leaf page wasn't inserted by an uncommitted/aborted transaction or deleted 2 seconds ago?
- **Answer — The Visibility Map (VM):** PostgreSQL maintains a tiny 2-bit-per-heap-page **Visibility Map (`_vm` fork)**.
  - If the target heap page is marked **`all-visible`** in the VM (`VACUUM` sets this bit after old snapshots pass), PostgreSQL skips the heap fetch completely (**`Heap Fetches: 0`**)!
  - **TRAP:** If a table receives heavy `INSERT`/`UPDATE`/`DELETE` traffic and `VACUUM` hasn't run recently, the VM bit is `0`. PostgreSQL will report `Index Only Scan`, **yet STILL perform random Heap Fetches** for those rows — silently degrading `Cost_Base` from `0` back toward $\min(Q_c, b)$!

### Runnable PostgreSQL Experiment: `INCLUDE`, `Index Only Scan`, & Watching `Heap Fetches`
```sql
DROP TABLE IF EXISTS cov_accounts;
CREATE TABLE cov_accounts (
    acct_id      INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cust_id      INT NOT NULL,
    acct_type    CHAR(2) NOT NULL,
    balance_amt  NUMERIC(12,2) NOT NULL,
    kyc_blob     TEXT DEFAULT repeat('KYC_DATA_', 50) -- ~450 bytes wide payload!
);

INSERT INTO cov_accounts (cust_id, acct_type, balance_amt)
SELECT (g % 50000) + 1, (ARRAY['SA','CH','FD'])[1 + (g % 3)], (g % 10000)::numeric
FROM generate_series(1, 200000) AS g;

-- Standard covered index WITH INCLUDE (balance_amt stays out of internal search keys)
CREATE INDEX idx_cov_type_cust ON cov_accounts (acct_type, cust_id) INCLUDE (balance_amt);

-- BEFORE VACUUM: Look at "Heap Fetches" -> probably > 0 (VM bits not yet all-visible)!
EXPLAIN (ANALYZE, BUFFERS)
SELECT cust_id, SUM(balance_amt)
FROM cov_accounts
WHERE acct_type = 'SA' AND cust_id BETWEEN 100 AND 200
GROUP BY cust_id;

-- Populate Visibility Map!
VACUUM ANALYZE cov_accounts;

-- AFTER VACUUM: Look for "Index Only Scan" and "Heap Fetches: 0" (Cost_Base = 0!)
EXPLAIN (ANALYZE, BUFFERS)
SELECT cust_id, SUM(balance_amt)
FROM cov_accounts
WHERE acct_type = 'SA' AND cust_id BETWEEN 100 AND 200
GROUP BY cust_id;

-- Contrast: Ask for 1 uncovered column (kyc_blob) -> drops down to "Index Scan" + Heap I/O!
EXPLAIN (ANALYZE, BUFFERS)
SELECT cust_id, balance_amt, LEFT(kyc_blob, 10)
FROM cov_accounts
WHERE acct_type = 'SA' AND cust_id BETWEEN 100 AND 200;
```


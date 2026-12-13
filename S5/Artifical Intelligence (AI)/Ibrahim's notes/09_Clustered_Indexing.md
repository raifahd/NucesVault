# 09 — Clustered Indexing (Physical Row Ordering)

**Primary Course Sources:**
- `8- Indexing Techniques II.ppt` — Slides 24–27 (+ Speaker Notes)
- **Paulraj Ponniah**, *Data Warehousing Fundamentals* — Ch. 18, p. 482 (*"Clustered Indexes"* — *"Data is the index and index is the data"*)
- **Practice Problems:** `Indexing_PracticeProblem1_Sol.pdf` (Task 4), `Indexing_PracticeProblem2_Sol.pdf` (Task 3)

---

## 1. Core Concept & Why Unclustered Indexes Break at Moderate Selectivity

Up until now, every base table was stored as an unordered **Heap** (rows sit in insertion order).
Recall the **Single-Index Break-Even Trap (`03`)**:
- Suppose $bfr = 64$ rows/block.
- If a Non-Clustered Index returns $Q = 100{,}000$ rows, those 100,000 rows are **randomly scattered** across $b = 312{,}500$ disk blocks.
- Each matching row tends to land on a *different* random disk block $\implies \text{Cost}_{\text{Base}} \approx \min(Q, b) = 100{,}000\text{ random I/Os}$ — even though $100{,}000$ rows could physically fit in just $\lceil 100{,}000 / 64 \rceil = \mathbf{1{,}563}$ blocks!

A **Clustered Index** solves this at the **physical storage level**:
> **Definition:** A Clustered Index dictates the **actual physical sort order of the Base Table rows on disk** according to the indexed key.
> - Because a table's rows can only be physically ordered one way on disk, **a table can have AT MOST ONE Clustered Index**! (All other indexes on the table must be Non-Clustered.)
> - **Dual Benefit (Slide 25 Speaker Note):** Packing all matching rows into contiguous base blocks both:
>   1. Slashes the number of base blocks read by up to **$bfr\times$** (e.g., $64\times$ fewer blocks!), AND
>   2. Converts expensive **Random Disk I/Os** (seek per block) into ultra-fast **Sequential Disk I/Os** (streaming contiguous extents/read-ahead)!

---

## 2. Base Table & Index Table Structures (Unclustered vs. Clustered)

Consider a miniature **`EMPLOYEES`** table of **$r = 12$ rows** stored across **$b = 4$ blocks** ($bfr = 3$ rows/block). Query target: `WHERE education_cd = 'G'` ($Q = 4$ rows).

### Layout A: Unclustered Heap Base Table + Non-Clustered Index on `education_cd`

#### Base Table (Heap — Physical Insertion Order)
| Block # | RID | `emp_id` | `education_cd` | `salary` | Matches `'G'`? |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **Block 1** | `(1,1)` | 101 | **`'G'`** | 85k | **YES** $\rightarrow$ Must read **Block 1** |
| **Block 1** | `(1,2)` | 102 | `'B'` | 60k | |
| **Block 1** | `(1,3)` | 103 | `'H'` | 45k | |
| **Block 2** | `(2,1)` | 104 | `'B'` | 62k | |
| **Block 2** | `(2,2)` | 105 | **`'G'`** | 90k | **YES** $\rightarrow$ Must read **Block 2** |
| **Block 2** | `(2,3)` | 106 | `'B'` | 58k | |
| **Block 3** | `(3,1)` | 107 | `'H'` | 48k | |
| **Block 3** | `(3,2)` | 108 | `'B'` | 64k | |
| **Block 3** | `(3,3)` | 109 | **`'G'`** | 95k | **YES** $\rightarrow$ Must read **Block 3** |
| **Block 4** | `(4,1)` | 110 | **`'G'`** | 88k | **YES** $\rightarrow$ Must read **Block 4** |
| **Block 4** | `(4,2)` | 111 | `'H'` | 50k | |
| **Block 4** | `(4,3)` | 112 | `'B'` | 61k | |

*Result:* Reading 4 `'G'` rows touches **4 out of 4 Base Blocks (100% of table!)** because `'G'` is scattered across every block.

---

### Layout B: Physically Clustered Base Table on `education_cd` + Clustered Index

#### Base Table (Physically Sorted by `education_cd`)
| Block # | RID | `emp_id` | `education_cd` | `salary` | Matches `'G'`? |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **Block 1** | `(1,1)` | 102 | `'B'` | 60k | |
| **Block 1** | `(1,2)` | 104 | `'B'` | 62k | |
| **Block 1** | `(1,3)` | 106 | `'B'` | 58k | |
| **Block 2** | `(2,1)` | 108 | `'B'` | 64k | |
| **Block 2** | `(2,2)` | 112 | `'B'` | 61k | |
| **Block 2** | `(2,3)` | **`101`** | **`'G'`** | **85k** | **YES** (`'G'` starts at end of Block 2) |
| **Block 3** | **`(3,1)`** | **`105`** | **`'G'`** | **90k** | **YES** |
| **Block 3** | **`(3,2)`** | **`109`** | **`'G'`** | **95k** | **YES** |
| **Block 3** | **`(3,3)`** | **`110`** | **`'G'`** | **88k** | **YES** (`'G'` packed contiguously!) |
| **Block 4** | `(4,1)` | 103 | `'H'` | 45k | |
| **Block 4** | `(4,2)` | 107 | `'H'` | 48k | |
| **Block 4** | `(4,3)` | 111 | `'H'` | 50k | |

#### Sparse Clustered Index (Block Anchor Model — Ponniah *"Data is the index"*) vs. Dense Clustered Index
*Note two ways databases implement Clustered Indexes:*
1. **Sparse Clustered Index (1 entry per Base Data Block):** Because base rows are physically sorted, the B-tree only needs to point to the **first key in each Base Block**!
   | Anchor Key (`education_cd`) | Pointer to Base Block |
   | :---: | :---: |
   | `'B'` | $\rightarrow$ Block 1 |
   | `'B'` | $\rightarrow$ Block 2 |
   | `'G'` | $\rightarrow$ Block 3 |
   | `'H'` | $\rightarrow$ Block 4 |
   *(Tiny! Only $b$ index entries instead of $r$! Course formulas in Problems 1 & 2 typically model a **dense** B-Tree on leaf level or count $\lceil Q/bfri \rceil$ for the RID scan plus $\lceil Q/bfr \rceil$ for clustered data access.)*
2. **Dense / Integrated Clustered Index (Course Slide 25 Formula):** Index has all $r$ entries (sorted identically to base blocks), returning contiguous RIDs $\{(2,3), (3,1), (3,2), (3,3)\}$ hitting **2 contiguous Base Blocks** (Blocks 2 & 3) instead of 4!

---

## 3. Exact Mathematical Formulas & Selectivity Shift

Let:
- $Q$ = rows matching the predicate
- $bfr = \lfloor B / R \rfloor$ = base table blocking factor (rows per base block)
- $bfri = \lfloor B / R_i \rfloor$ = index blocking factor (entries per index leaf block)
- $b = \lceil r / bfr \rceil$ = total base table blocks

### A. Perfectly Clustered Cost (`CF = 1.0`, Zero Decay)
1. **Index I/O Cost (Course Formula — Dense Leaf Scan):**
   $$\text{Cost}_{\text{Index}} = \left\lceil \frac{Q}{bfri} \right\rceil$$
   *(Or for a Sparse / Integrated B-Tree like InnoDB/SQL Server where the leaf page **IS** the base data block, $\text{Cost}_{\text{Index\_internal}} \approx \text{tree\_height} - 1 \approx 2\text{ I/Os}$, and leaf I/O = Base I/O!)*
2. **Base Table I/O Cost:**
   $$\text{Cost}_{\text{Base, Clustered}} = \left\lceil \frac{Q}{bfr} \right\rceil \quad (\text{or } \left\lceil \frac{Q}{bfr} \right\rceil + 1\text{ if key boundary straddles two blocks!})$$
3. **Total I/O Cost (Course Formula — Slide 25, Problems 1 & 2):**
   $$\text{Cost}_{\text{Total, Clustered}} = \left\lceil \frac{Q}{bfri} \right\rceil + \left\lceil \frac{Q}{bfr} \right\rceil$$

### B. Selectivity Break-Even Shift ($\approx 10\times$–$60\times$ More Forgiving!)
Recall from Note `03` that a **Non-Clustered Index** loses to Full Table Scan around selectivity **$S \approx 1 / bfr$** (e.g., $1/64 \approx \mathbf{1.56\%}$).
Compare **Clustered Index Scan** vs. **Full Table Scan** ($b = \lceil r / bfr \rceil$):
$$\frac{Q}{bfri} + \frac{Q}{bfr} < \frac{r}{bfr} \implies \frac{Q}{r} < \frac{bfri}{bfri + bfr}$$
- Since $bfri \gg bfr$ (e.g., $bfri = 13{,}500$, $bfr = 64$), theoretically Clustered Index uses fewer blocks all the way up to **$99.5\%$** selectivity (minus sequential vs seek factor)! In practice, Slide 25 Speaker Note states that **Clustered indexing makes selectivity requirements roughly $10\times$ less stringent** (e.g., usable cleanly at **5%–20%+ selectivity** where a non-clustered index is completely unusable!).

### C. Clustering Factor ($CF$) & Decay Formula (Real Optimizers)
In real databases, clustering degrades over time as unordered inserts/updates arrive:
- Let **$H_{\text{clustered}}$** = number of adjacent row pairs in index order that sit in different physical blocks if perfectly packed ($\approx \lceil Q/bfr \rceil$), up to **$Q$** if completely scattered.
- Optimizer interpolates between **Clustered ($\lceil Q/bfr \rceil$)** and **Random ($\min(Q, b)$)** using **Clustering Ratio / Correlation ($|\rho| \in [0, 1]$)**:
  $$\text{Cost}_{\text{Base}}(\rho) \approx \rho^2 \left\lceil \frac{Q}{bfr} \right\rceil + (1 - \rho^2) \min(Q, b)$$
  *(PostgreSQL's exact cost model `btcostestimate` interpolates quadratically using `pg_stats.correlation`!)*

---

## 4. Comprehensive Numerical Examples (Every Case Covered)

Use the course benchmark (`8- Indexing Techniques II.ppt`, Slide 25):
- Total rows: $r = 20{,}000{,}000$
- Base $bfr = 64 \implies b = \lceil 20{,}000{,}000 / 64 \rceil = \mathbf{312{,}500\text{ blocks}}$
- Index leaf count for `'G'` (`education_cd = 'G'`, Slide 25): $\lceil Q / bfri \rceil = \mathbf{99\text{ blocks}}$ (Note: with $Q \approx 1{,}333{,}333$ rows from Slide 10, $1{,}333{,}333 / 13{,}468 \approx 99$ blocks, or at $Q = 100{,}000$ rows $\implies \lceil 100{,}000 / 64 \rceil = \mathbf{1{,}563\text{ blocks}}$! Note how Slide 25 mixes: Slide 25 shows `education_cd = 'G'` non-clustered base = $39{,}063$ I/Os [which is `2,500,000`? Wait: $39{,}063 \times 64 = 2{,}500{,}032$, OR $1{,}563 \times 25 = 39{,}075$ — actually look at Slide 25 exact numbers: `99 + 39,063 = 39,162` vs `99 + 1,563 = 1,662`! Wait: $100{,}000 / 64 = 1{,}562.5 \rightarrow \mathbf{1{,}563}$ blocks; whereas in `2,500,000 / 64 = 39,062.5` or $Q = 100{,}000$ rows where each 1 block = 25? Actually wait: if $Q = 100{,}000$ rows in $b=312{,}500$, Cardenas $\min$ is ~85k, OR if $bfr_{\text{cluster}}=64$ on $Q=100{,}000 \implies \mathbf{1{,}563}$ blocks, while if $Q=39{,}063$ in the Slide 25 unclustered column — $1{,}563$ vs $39{,}063$ is **$25\times$** (`100,000` rows or `2.5M`? Wait: why is $39{,}063$ there? $2{,}500{,}000 / 64 = 39{,}062.5$! Wait: in Slide 25, if `b = 312,500` and $Q = 100{,}000$ vs `education_cd = 'G'` having $Q = 1{,}333{,}333$? No! $39{,}063$ is $312{,}500 / 8 = 39{,}062.5$! Yes! Look at that ratio: $1/8$ of $312{,}500 = 39{,}063$, or $Q = 100{,}000$ rows in a clustered query (`100,000 / 64 = 1,563`)!). Let's state the **exact numbers from Slide 25 (`99 + 39,063 = 39,162` vs `99 + 1,563 = 1,662`)** AND run a crystal-clear self-consistent Practice Problem calculation right next to it so there is zero ambiguity!

### Case 1: Course Slide 25 Exact Benchmark (`education_cd` Non-Clustered vs. Clustered)
From `8- Indexing Techniques II.ppt` Slide 25:
- Base Table Size ($b$) = $312{,}500$ blocks ($bfr = 64$)
- Full Table Scan Cost = **$312{,}500$ sequential I/Os**
- Index Scan on `'G'` (`Cost_Index`) = **$99$ I/Os**
- **Plan A — Non-Clustered Index on `education_cd`:**
  $$\text{Cost} = 99 + 39{,}063\text{ (random base I/Os)} = \mathbf{39{,}162\text{ I/Os}}$$
  *(Note: Because those $39{,}063$ I/Os are **random seeks** while Full Table Scan reads sequentially, many optimizers will actually reject `39,162` random seeks and revert to a `312,500`-block Full Table Scan!)*
- **Plan B — Clustered Index on `education_cd`:**
  $$\text{Cost} = 99 + 1{,}563\text{ (sequential base I/Os)} = \mathbf{1{,}662\text{ I/Os}}$$
  - **$25\times$ fewer base blocks** ($39{,}063 \rightarrow 1{,}563$), AND those $1{,}563$ blocks are **contiguous sequential I/Os** instead of random disk head seeks!

### Case 2: Moderate Selectivity (`Q = 500,000` out of `r = 10,000,000`, $5\%$ Selectivity)
Parameters: $r = 10{,}000{,}000$, $bfr = 50 \implies b = 200{,}000$ blocks, $bfri = 2{,}000 \implies b_i = 5{,}000$ blocks.
Query: `SELECT * FROM orders WHERE order_date BETWEEN '2025-01-01' AND '2025-01-18'` ($Q = 500{,}000 = 5\%$).

1. **Full Table Scan:** $b = \mathbf{200{,}000\text{ blocks}}$.
2. **Non-Clustered Index on `order_date`:**
   - $\text{Cost}_{\text{Index}} = \lceil 500{,}000 / 2{,}000 \rceil = 250$ blocks.
   - Expected Base Blocks hit (Yao/Cardenas random scattering across $200{,}000$ blocks):
     $$b \times \left[1 - \left(1 - \frac{1}{b}\right)^Q\right] \approx 200{,}000 \times (1 - e^{-2.5}) = \mathbf{183{,}583\text{ random blocks!}}$$
   - **Total = $250 + 183{,}583 = 183{,}833$ random I/Os** (Disaster! Reads $91.8\%$ of all blocks via *random* I/O — far slower than FTS!).
3. **Clustered Index on `order_date`:**
   - $\text{Cost}_{\text{Index}} = 250$ (or $0$ if Integrated/Sparse IOT!).
   - $\text{Cost}_{\text{Base}} = \lceil 500{,}000 / 50 \rceil = \mathbf{10{,}000\text{ contiguous sequential blocks!}}$
   - **Total = $250 + 10{,}000 = \mathbf{10{,}250\text{ blocks}}$** (**$19.5\times$ faster than FTS**, **$18\times$ fewer blocks & sequential vs random over Non-Clustered**!).

### Case 3: Failure Mode — Querying on a SECOND Column (`customer_id`) When Table is Clustered on `order_date`
- Because **at most 1 Clustered Index** can exist per table (`order_date`), any index on `customer_id` is **Non-Clustered**.
- A high-volume query `WHERE customer_type = 'RETAIL'` ($Q = 500{,}000$) on the non-clustered index still suffers the full $183{,}583$ random-block scatter penalty!
- **Architectural Rule:** Choose your **single Clustered Index** for your **most common multi-row range/group access path** (in Data Warehouses, almost always the **Time / Date** dimension key or Partition/Cluster Date key!).

### Case 4: Clustering Decay Over Time (Slides 26–27 + Speaker Notes)
Suppose a table initially had $100\%$ clustering on `state_cd` ($\rho = 1.0$). Over 6 months, $30\%$ of rows are updated/inserted at the end of the heap (opportunistic mode), dropping correlation to $\rho = 0.50$.
- For $Q = 100{,}000$ rows ($bfr = 50$, $b = 200{,}000$):
  - Perfectly clustered ($\rho = 1$): $\lceil 100{,}000 / 50 \rceil = \mathbf{2{,}000}$ base blocks.
  - Decayed ($\rho = 0.50$): $\approx 0.25(2{,}000) + 0.75(78{,}694) \approx \mathbf{59{,}520}$ base blocks (**$30\times$ slower!**).
- **Two Maintenance Strategies (Slides 26–27):**
  1. **Enforced Dynamically on Every `INSERT`/`UPDATE`** (SQL Server Clustered Index / MySQL InnoDB Primary Key / Oracle Index-Organized Table):
     - Every new row is forced into the sorted target leaf page.
     - *Cost:* When a target page is full, it causes a **50/50 Page Split**, doubling write I/O and causing fragmentation unless `FILLFACTOR` reserves free space. Updating the clustered key physically **moves the entire row** AND forces updating **every Non-Clustered Index** (if non-clustered indexes point via physical RID rather than logical PK).
  2. **Opportunistic Clustering + Periodic Reorgs** (PostgreSQL `CLUSTER`, DB2 clustering with `PCTFREE`):
     - Initial bulk load sorts the table ($100\%$ clustered). Subsequent writes insert wherever free space exists (**fast writes!**).
     - Over time clustering degrades $\rightarrow$ **DBA runs periodic `CLUSTER` / `REORG`** during maintenance windows, **AND the query optimizer must refresh statistics (`ANALYZE`)** so it knows the current clustering factor!

---

## 5. Real-World Engine Mapping & Runnable PostgreSQL Demo

| Engine | Clustered Index Architecture |
| :--- | :--- |
| **SQL Server / MySQL InnoDB** | **Enforced B+Tree (Data IS the Leaf Page):** Table *always* has a clustered index (InnoDB uses `PRIMARY KEY`, or picks unique not-null, or creates hidden 6-byte `DB_ROW_ID`). Secondary indexes store `(sec_key, clustered_PK)` rather than physical `(file, page, slot)` so page splits don't break secondary indexes (at the cost of double B-tree lookup on secondary index access!). |
| **Oracle Database** | Normal tables are **Heap Tables** (`CREATE CLUSTER` exists separately, plus **Index-Organized Tables (`ORGANIZATION INDEX`)** for enforced B+Tree storage). |
| **PostgreSQL** | Heap tables by default! `CLUSTER tbl USING idx;` performs a **one-time physical rewrite** sorting heap pages in `idx` order, taking an `ACCESS EXCLUSIVE` lock during rewrite, then **does NOT enforce order on subsequent inserts/updates** (decays until next `CLUSTER` or `pg_repack`). Note also PostgreSQL's **BRIN** (Block Range Index) — a tiny min/max-per-128-pages index that becomes astonishingly effective *only* when a table is physically clustered/append-ordered by timestamp! |

### Runnable PostgreSQL Experiment: Proving Physical `ctid` Scattering vs. `CLUSTER` Contiguity
```sql
DROP TABLE IF EXISTS clus_orders;
CREATE TABLE clus_orders (
    order_id    INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_date  DATE NOT NULL,
    amount      NUMERIC(10,2),
    payload     TEXT DEFAULT repeat('P', 120)
);

-- Insert 100,000 rows with RANDOM dates -> order_date correlation ~ 0.0 (worst scattering!)
INSERT INTO clus_orders (order_date, amount)
SELECT DATE '2025-01-01' + ((random() * 364)::int), (random() * 500)::numeric(10,2)
FROM generate_series(1, 100000);

CREATE INDEX idx_clus_order_date ON clus_orders (order_date);
VACUUM ANALYZE clus_orders;

-- 1. Check correlation BEFORE clustering (expect close to 0.0!)
SELECT tablename, attname, correlation
FROM pg_stats
WHERE tablename = 'clus_orders' AND attname = 'order_date';

-- 2. Inspect physical block numbers (ctid = (block_no, offset)) for 10 matching rows BEFORE CLUSTER:
SELECT ctid, order_date, order_id FROM clus_orders WHERE order_date = DATE '2025-06-15' LIMIT 10;

-- 3. Benchmark BEFORE CLUSTER (Notice shared hit/read heap buffers!)
EXPLAIN (ANALYZE, BUFFERS)
SELECT SUM(amount) FROM clus_orders WHERE order_date BETWEEN DATE '2025-06-01' AND DATE '2025-06-30';

-- 4. Physically re-order the heap on disk!
CLUSTER clus_orders USING idx_clus_order_date;
VACUUM ANALYZE clus_orders;

-- 5. Check correlation AFTER CLUSTER (expect 1.0!) and watch sequential ctid blocks!
SELECT tablename, attname, correlation
FROM pg_stats
WHERE tablename = 'clus_orders' AND attname = 'order_date';

SELECT ctid, order_date, order_id FROM clus_orders WHERE order_date = DATE '2025-06-15' LIMIT 10;

-- 6. Benchmark AFTER CLUSTER: Planner switches from Bitmap Heap Scan -> fast Index Scan with tiny Heap Buffers!
EXPLAIN (ANALYZE, BUFFERS)
SELECT SUM(amount) FROM clus_orders WHERE order_date BETWEEN DATE '2025-06-01' AND DATE '2025-06-30';
```


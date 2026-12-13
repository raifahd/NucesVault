# 05. Dynamic Bitmap Indexing (Runtime Hashed Bitmaps)

> **Sources:**  
> - `8- Indexing Techniques II.ppt` — Slides 4–6 + Speaker Notes  
> - `Indexing_PracticeProblem1_Sol.pdf` and `2`  
> - Real-World Internals: PostgreSQL `TIDBitmap` (`Exact` vs. `Lossy`), Oracle `BITMAP CONVERSION`, DB2 UDB EEE & Teradata

---

## 1. Core Concept: Solving the RID-List RAM Bottleneck

Traditional **Combining Multiple Indexes** requires copying and sorting huge lists of 8-byte `RID`s in memory. **Dynamic Bitmap Indexing** eliminates that CPU and memory overhead:
* **On Disk:** Only standard single-column B-Tree (or Hash) indexes exist—**no permanent bitmaps are stored on disk**.
* **At Runtime (In RAM):** The database allocates compact bit arrays in memory, hashes matching `RID`s into bit positions, executes fast hardware bitwise **`AND` / `OR`** operations, and discards the bitmaps once the query finishes.
* **Memory Savings (Slide 4 Speaker Note):** Storing hashed bitmaps saves RAM by a **factor of 20× or more** compared to holding raw RID lists in memory—vital for concurrent multi-user DW workloads! (Supported by **DB2 UDB EEE, Oracle, Teradata, and PostgreSQL**.)

---

## 2. The $(n-1)$ Algorithm & Why False Positives Occur

### The Algorithm (Slides 5–6 + Speaker Notes)
Suppose a query filters on **$n$** indexed columns:
1. Allocate **$n - 1$ bitmaps** of size $M$ bits in RAM, initialized to `0`.
2. Scan the **$n - 1$ indexes with the worst (lowest) selectivity** (can be done in parallel!). For each matching `RID`, compute $\text{pos} = \text{Hash}(\text{RID}) \pmod M$ and flip that bit to `1`.
3. Perform a bitwise **`AND`** across those $n - 1$ bitmaps to produce a single combined bitmap.
4. Scan the **$n$-th index (with the best/highest selectivity)** last, hash each of its `RID`s, and probe the combined bitmap. *(Doing the most selective index last eliminates the maximum number of false positives before touching disk!)*
5. If the bit is `1`, fetch the row from the base table.
6. **Re-validate all `WHERE` predicates** against the actual base row to eliminate **False Positives**.

---

## 3. Physical Disk & In-Memory Collision Trace (Visual Tables)

### A. Base Table & Separate B-Tree Indexes on Disk ($r = 6$ Rows)

| `RID` | `Gender` | `Batch` | `Dept` | $\text{Hash}(\text{RID}) = \text{RID} \pmod 3$ | True Match for `(M, 2021, CS)`? |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **`RID 1`** | **M** | **2021** | **CS** | **Bit 1** | **YES (True Match)** |
| `RID 2` | **M** | 2020 | EE | **Bit 2** | No |
| **`RID 3`** | **M** | 2020 | EE | **Bit 0** | No *(provides ONLY `Gender='M'`)* |
| `RID 4` | F | 2020 | EE | **Bit 1** | No |
| `RID 5` | F | **2021** | EE | **Bit 2** | No |
| **`RID 6`** | F | **2021** | **CS** | **Bit 0** | No *(provides `Batch='2021'` & `Dept='CS'`)* |

*(Disk stores 3 normal B-Tree indexes: `idx_gender`, `idx_batch`, `idx_dept`.)*

### B. Inside RAM ($n = 3 \implies$ Allocate $n - 1 = 2$ Bitmaps of $M = 3$ Bits)

Query: `SELECT * FROM Student WHERE Gender = 'M' AND Batch = '2021' AND Dept = 'CS';`

1. Scan worst two indexes (`Gender = 'M'` $\to$ `[1,2,3]`; `Batch = '2021'` $\to$ `[1,5,6]`):

| RAM Structure | `Bit 0` | `Bit 1` | `Bit 2` |
| :--- | :---: | :---: | :---: |
| **Bitmap 1 (`Gender = 'M'`)** | `1` *(from RID 3)* | `1` *(from RID 1)* | `1` *(from RID 2)* |
| **Bitmap 2 (`Batch = '2021'`)** | `1` *(from RID 6)* | `1` *(from RID 1)* | `1` *(from RID 5)* |
| **Combined `AND` (`BM1 & BM2`)** | **`1` *(FALSE SYNONYM!)*** | **`1`** *(True Match)* | **`1` *(FALSE SYNONYM!)*** |

2. Probe Combined Bitmap using Best Selectivity Index (`Dept = 'CS'` $\to$ `[RID 1, RID 6]`):
   * `RID 1`: $\text{Hash}(1) = \text{Bit } 1 == 1 \implies$ Fetch `RID 1` from Base Table $\to$ Re-validate `(M, 2021, CS)` $\to$ **KEEP!**
   * `RID 6`: $\text{Hash}(6) = \text{Bit } 0 == 1 \implies$ Fetch `RID 6` from Base Table $\to$ Re-validate sees `Gender = 'F'` $\to$ **DISCARD FALSE POSITIVE!**

> **Why Slide 4 Says "Always Forces Row Retrieval from the Base Table":**  
> Because hash synonyms (collisions) can light up a bit using parts of different rows, **you can NEVER trust the bitmap alone**—even for `SELECT COUNT(*)`!

---

## 4. Exact Mathematical Formulas

1. **Index Access Cost ($\text{Cost}_{\text{Index}}$):**
   Identical disk reads to Combining Multiple Indexes:
   $$\text{Cost}_{\text{Index}} = \sum_{j=1}^{n} \left\lceil \frac{S_j \times r}{bfri_j} \right\rceil$$

2. **Combined Qualifying Rows ($Q_c$):**
   $$Q_c = (S_1 \times S_2 \times \dots \times S_n) \times r$$

3. **Base Table Access Cost ($\text{Cost}_{\text{Base}}$):**
   $$\text{Cost}_{\text{Base}} = \begin{cases} b & \text{if } Q_c > b \\ Q_c & \text{if } Q_c \le b \end{cases}$$
   *(**Exam Trap:** Unlike Combining Multiple Indexes or Static Bitmaps, $\text{Cost}_{\text{Base}}$ is **NEVER 0** for `COUNT(*)`!)*

4. **Total I/O Cost:**
   $$\text{Total Cost}_{\text{Dynamic Bitmap}} = \text{Cost}_{\text{Index}} + \text{Cost}_{\text{Base}}$$

---

## 5. Tiny Complete Example Covering All Cases

### Setup
* $r = 2,000$ rows, $B = 128\text{ B}$, $R = 32\text{ B}$, $R_i = 16\text{ B}$, Memory $K = 20\text{ blocks}$
* $bfr = \lfloor 128 / 32 \rfloor = 4 \implies b = 500\text{ blocks}$
* $bfri = \lfloor 128 / 16 \rfloor = 8 \implies b_i = 250\text{ blocks}$
* Predicates: `Gender='F'` ($50\% = 1,000$), `Batch='2021'` ($40\% = 800$), `Dept='CS'` ($30\% = 600$)
* Combined Qualifying Rows: $Q_c = (0.50 \times 0.40 \times 0.30) \times 2,000 = \mathbf{120\text{ rows}}$

### Case 1: `SELECT *` (High Combined Selectivity $120 \le 500$)
* Index I/Os: $\lceil 1000/8 \rceil + \lceil 800/8 \rceil + \lceil 600/8 \rceil = 125 + 100 + 75 = \mathbf{300\text{ blocks}}$.
* Base I/Os: $120 \le 500 \implies \mathbf{120\text{ blocks}}$.
* **Total:** $300 + 120 = \mathbf{420\text{ I/Os}}$ (Beats FTS = $500$ and Single Index = $75 + 500 = 575$).
* **RAM Victory over RID ANDing:** RID ANDing needs $125 + 100 = 225$ blocks in RAM (overflows $K = 20$!). Dynamic Bitmap uses two 4-block bitmaps ($8$ blocks total $\le K = 20$)!

### Case 2: `SELECT COUNT(*)` (The Crucial Trap!)
* **Combining Multiple Indexes:** Skips base table $\implies 300 + 0 = \mathbf{300\text{ I/Os}}$.
* **Dynamic Bitmap:** **Must still fetch & recheck base rows** due to potential false positives $\implies 300 + 120 = \mathbf{420\text{ I/Os}}$!

### Case 3: Low Combined Selectivity Failure ($Q_c > b$)
If predicates instead had $60\% \times 60\% \times 80\% \times 2,000 = 576\text{ rows} > 500$:
* Base Cost caps at $b = 500$. Index Cost $= 150 + 150 + 200 = 500$.
* Total $= 500 + 500 = \mathbf{1,000\text{ I/Os}}$ vs. **FTS = $500$** $\implies$ Fails!

---

## 6. Real-World PostgreSQL Internals (`TIDBitmap` Exact vs. Lossy)

PostgreSQL **exclusively uses Dynamic Bitmap Indexing** whenever it combines indexes (`BitmapAnd` / `BitmapOr`):
1. **`Bitmap Index Scan`:** Scans each B-Tree and builds an in-memory **`TIDBitmap`** bounded by **`work_mem`**.
2. **Exact Mode:** Tracks exact `(Block, Slot)` pairs while under `work_mem`.
3. **Lossy Mode (Real False Positives!):** If the bitmap exceeds `work_mem`, PostgreSQL drops tuple slots for overflowing pages and marks entire **pages** (`lossy = M`).
4. **`Bitmap Heap Scan` & `Recheck Cond`:** Visits blocks in **sorted physical disk order** (avoiding random seeks), inspects every row on lossy pages, and discards non-matching rows (`Rows Removed by Index Recheck`).

```sql
DROP TABLE IF EXISTS dyn_bm_demo;
CREATE TABLE dyn_bm_demo (id INT, dept VARCHAR(10), role VARCHAR(10), pad CHAR(120) DEFAULT 'x');

INSERT INTO dyn_bm_demo (id, dept, role)
SELECT i, 'D' || (i % 15), 'R' || ((i / 7) % 15) FROM generate_series(1, 150000) AS i;

CREATE INDEX idx_db_dept ON dyn_bm_demo (dept);
CREATE INDEX idx_db_role ON dyn_bm_demo (role);
VACUUM ANALYZE dyn_bm_demo;

-- 1. Ample RAM -> Exact TIDBitmap (0 lossy pages, 0 false positive recheck removals)
SET work_mem = '16MB';
SET enable_seqscan = off;
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM dyn_bm_demo WHERE dept IN ('D1','D2','D3','D4') AND role IN ('R1','R2','R3','R4');

-- 2. Tiny RAM (64kB) -> Triggers Lossy Mode + Real False Positives ("Rows Removed by Index Recheck")!
SET work_mem = '64kB';
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM dyn_bm_demo WHERE dept IN ('D1','D2','D3','D4') AND role IN ('R1','R2','R3','R4');

RESET work_mem;
RESET enable_seqscan;
```


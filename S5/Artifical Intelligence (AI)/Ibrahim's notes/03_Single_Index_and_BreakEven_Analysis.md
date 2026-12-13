# 03. Single Index Access vs. Full Table Scan & Break-Even Analysis

> **Sources:**  
> - `7- Indexing Techniques I.ppt` — Slides 23–35 + Speaker Notes  
> - `Indexing_PracticeProblem1_Sol.pdf`, `2`, and `3`  
> - Real-World Internals: PostgreSQL Cost-Based Planner (`Seq Scan` vs. `Index Scan` Crossover)

---

## 1. Core Concept: Why OLTP Indexes Fail in Data Warehousing

In **OLTP**, queries are ultra-selective ($S \approx 0.000005\%$, e.g., looking up 1 customer out of 20 million). A single B-Tree index reads 2–4 blocks instead of 39,063 blocks.

In **Data Warehousing (DSS / OLAP)**, single-column predicates typically match **$1\%$ to $60\%$** of rows (e.g., `WHERE state = 'CA'` or `WHERE education = 'Graduate'`). Because rows in an unclustered table are **randomly scattered across physical blocks**, even a seemingly "good" $4\%$ selectivity means **almost every single disk block contains at least one matching row**.

> **Rule of Thumb (Slide 31 & Speaker Note):**  
> If the number of qualifying rows selected by an index **exceeds the number of blocks in the base table ($Q > b$)**, single-index access will read **all $b$ base blocks** *plus* the index blocks—making it **strictly slower than a Full Table Scan** (and random I/O is even slower than sequential FTS!).

---

## 2. Visual Disk & Index Tables (Why Scattered Rows Kill Single Indexing)

Suppose a `Student` table has $r = 20$ rows stored across $b = 5$ disk blocks ($bfr = 4$ rows/block), and we query `WHERE Dept = 'CS'` ($S = 30\% \implies Q = 6$ rows):

### A. Unclustered Base Table on Disk ($b = 5$ Blocks)

| Block | Slot 1 | Slot 2 | Slot 3 | Slot 4 | Contains `'CS'`? |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **Block 0** | **`RID 1 (CS)`** | `RID 2 (EE)` | `RID 3 (ME)` | `RID 4 (EE)` | **YES** *(must read Block 0)* |
| **Block 1** | **`RID 5 (CS)`** | `RID 6 (ME)` | **`RID 7 (CS)`** | `RID 8 (EE)` | **YES** *(must read Block 1)* |
| **Block 2** | `RID 9 (ME)` | **`RID 10 (CS)`** | `RID 11 (EE)` | `RID 12 (ME)` | **YES** *(must read Block 2)* |
| **Block 3** | `RID 13 (EE)` | `RID 14 (ME)` | **`RID 15 (CS)`** | `RID 16 (EE)` | **YES** *(must read Block 3)* |
| **Block 4** | `RID 17 (ME)` | **`RID 18 (CS)`** | `RID 19 (EE)` | `RID 20 (ME)` | **YES** *(must read Block 4)* |

### B. Single-Column Index on `Dept` ($bfri = 16$ entries/block)

| Index Entry Key | Stored `RID` List | Blocks Needed in Index |
| :--- | :--- | :---: |
| **`'CS'`** *(6 rows)* | `[RID 1, RID 5, RID 7, RID 10, RID 15, RID 18]` | $\lceil 6 / 16 \rceil = \mathbf{1\text{ block}}$ |
| `'EE'` *(7 rows)* | `[RID 2, RID 4, RID 8, RID 11, RID 13, RID 16, RID 19]` | — |
| `'ME'` *(7 rows)* | `[RID 3, RID 6, RID 9, RID 12, RID 14, RID 17, RID 20]` | — |

Even though `'CS'` only matched $30\%$ of rows, its $6$ RIDs touch **all 5 base blocks** (`0, 1, 2, 3, 4`), costing $1 + 5 = 6$ I/Os vs. $5$ I/Os for Full Table Scan!

---

## 3. Exact Mathematical Formulas

### A. Practice Problem Cost Model (Discrete Threshold Model)
When multiple single-column indexes exist on a table, a **Single Index** plan picks the **one column with the highest selectivity** (smallest $S_{\text{best}}$):

1. **Qualifying Rows ($Q$):**
   $$Q = S_{\text{best}} \times r$$
2. **Index Access Cost ($\text{Cost}_{\text{Index}}$):**
   $$\text{Cost}_{\text{Index}} = \left\lceil \frac{Q}{bfri} \right\rceil$$
3. **Base Table Access Cost ($\text{Cost}_{\text{Base}}$):**
   $$\text{Cost}_{\text{Base}} = \begin{cases} 0 & \text{if Index-Only (e.g., single-column } \texttt{COUNT(*)} \text{)} \\ b & \text{if } Q > b \quad (\text{hits every base block}) \\ Q & \text{if } Q \le b \quad (\text{worst-case 1 block per row}) \end{cases}$$
4. **Total Cost:**
   $$\text{Total Cost}_{\text{Single}} = \text{Cost}_{\text{Index}} + \text{Cost}_{\text{Base}}$$

---

### B. Exact Break-Even Selectivity Formula (Slides 32–34)
How low must $S$ be before a Single Index beats a Full Table Scan ($b$)?

Using the probabilistic block-hit formula (Cardenas / Yao approximation):
* Probability a single row does *not* match $= (1 - S)$.
* Probability *none* of the $bfr$ rows in a block match $= (1 - S)^{bfr}$.
* Probability a block contains **at least one** matching row $= 1 - (1 - S)^{bfr}$.

Therefore:
$$\text{RID I/Os} = \frac{S \times r}{bfri}$$
$$\text{Indexed Base Table I/Os} = b \times \left(1 - (1 - S)^{bfr}\right)$$

**Break-Even Equation (Single Index I/O = Full Table Scan I/O):**
$$\frac{S \times r}{bfri} + b \times \left(1 - (1 - S)^{bfr}\right) = b$$

**Row Width & Block Size Sensitivity (Slide 34):**
* With $B = 64\text{ KB}$, $R = 128\text{ B}$ ($bfr = 512$): Break-even $S < \mathbf{2\%}$ (actually $\sim 0.7\text{–}1.5\%$).
* With $B = 64\text{ KB}$, $R = 256\text{ B}$ ($bfr = 256$): Break-even $S \approx \mathbf{2.7\%}$ (fewer rows fit per block, so a block is slightly more likely to have 0 matches—though total I/Os $b$ is doubled!).

---

## 4. Complete Examples Covering All Cases

### Setup (Course-Style Tiny Table)
* $r = 1,000$ rows, $B = 256\text{ B}$, $R = 64\text{ B}$, $R_i = 16\text{ B}$
* $bfr = \lfloor 256 / 64 \rfloor = 4\text{ rows/block} \implies b = \lceil 1,000 / 4 \rceil = \mathbf{250\text{ base blocks}}$
* $bfri = \lfloor 256 / 16 \rfloor = 16\text{ entries/block} \implies b_i = \lceil 1,000 / 16 \rceil = \mathbf{63\text{ index blocks}}$

### Case 1: DW Failure Case ($Q > b$, e.g., `Dept = 'CS'`, $S = 30\%$)
* $Q = 0.30 \times 1,000 = \mathbf{300\text{ rows}}$
* Index Cost $= \lceil 300 / 16 \rceil = \lceil 18.75 \rceil = \mathbf{19\text{ blocks}}$
* Compare $Q$ vs $b$: $300 > 250 \implies \text{Base Cost} = b = \mathbf{250\text{ blocks}}$
* **Total Single Index Cost:** $19 + 250 = \mathbf{269\text{ I/Os}}$ vs. **FTS = $250$ I/Os** $\implies$ **Single Index LOSES!**

### Case 2: OLTP Success Case ($Q \ll b$, e.g., `StudentID = 412`, $S = 0.1\% \to Q = 1$)
* Index Cost $= \lceil 1 / 16 \rceil = \mathbf{1\text{ block}}$
* Compare $Q$ vs $b$: $1 \le 250 \implies \text{Base Cost} = \mathbf{1\text{ block}}$
* **Total Single Index Cost:** $1 + 1 = \mathbf{2\text{ I/Os}}$ vs. **FTS = $250$ I/Os** $\implies$ **Single Index WINS massively!**

### Case 3: Multi-Predicate Query Using Best Single Index Only (Slide 29–30)
Suppose a query has: `WHERE state IN ('CA','MA') [12%] AND education = 'G' [4%] AND occupation = 'CONSULTANT' [6%] AND hobby IN ('CHESS','VB') [5%]` on $r = 20,000,000$, $b = 39,063$, $bfri = 8,096$:
* **Choice:** Pick `education = 'G'` ($4\%$ is best single selectivity $\implies Q = 800,000$).
* **Index Cost:** $\lceil 800,000 / 8,096 \rceil = \mathbf{99\text{ blocks}}$.
* **Base Cost:** $800,000 > 39,063 \implies$ reads **all $39,063$ blocks** (to check remaining predicates!).
* **Total:** $99 + 39,063 = \mathbf{39,162\text{ I/Os}}$ vs. **FTS = $39,063$** $\implies$ **Worse than FTS!**

### Case 4: Single-Column Index-Only `COUNT(*)`
* Query: `SELECT COUNT(*) FROM Student WHERE Dept = 'CS';` ($S = 30\%, Q = 300$).
* If `Dept` is indexed, the engine counts $300$ entries inside the index blocks without touching the base table!
* **Total:** $19 + 0 = \mathbf{19\text{ I/Os}}$ (beats FTS $250$!).

---

## 5. Real-World PostgreSQL Verification (`Index Scan` vs. `Seq Scan` Crossover)

PostgreSQL's cost-based optimizer models random page reads (`random_page_cost = 4.0` default vs `seq_page_cost = 1.0`), so it switches from `Index Scan` $\to$ `Bitmap Heap Scan` $\to$ `Seq Scan` automatically right around the break-even threshold!

```sql
DROP TABLE IF EXISTS single_idx_demo;
CREATE TABLE single_idx_demo (id INT, bucket INT, padding CHAR(150) DEFAULT 'x');

INSERT INTO single_idx_demo (id, bucket)
SELECT i, (i % 1000) FROM generate_series(1, 100000) AS i;

CREATE INDEX idx_single_bucket ON single_idx_demo (bucket);
VACUUM ANALYZE single_idx_demo;

-- 1. High Selectivity (0.1% = 100 rows): Postgres picks Index/Bitmap Scan (Beats Seq Scan)
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM single_idx_demo WHERE bucket = 1;

-- 2. Low Selectivity (10% = 10,000 rows): Postgres ABANDONS the index and chooses Seq Scan!
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM single_idx_demo WHERE bucket < 100;
```


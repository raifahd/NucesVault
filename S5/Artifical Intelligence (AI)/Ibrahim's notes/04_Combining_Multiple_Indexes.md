# 04. Combining Multiple Indexes (RID List ANDing / ORing)

> **Sources:**  
> - `7- Indexing Techniques I.ppt` — Slides 36–41 + Speaker Notes  
> - `Indexing_PracticeProblem1_Sol.pdf`, `2` (Query 1 & Query 2), and `3`  
> - Real-World Internals: MySQL `index_merge`, Oracle `INDEX_MERGE`, PostgreSQL `BitmapAnd`

---

## 1. Core Concept: Driving Selectivity Below the Break-Even Threshold

Because a single unclustered index fails whenever $Q > b$ ($S > 2\%$), **Combining Multiple Indexes** solves the problem by scanning **several separate single-column indexes** in the `WHERE` clause and intersecting (`AND`) or unioning (`OR`) their matching **RID lists** in RAM.

* Even if every individual predicate is weak ($12\%, 4\%, 6\%, 5\%$), their intersection drives **combined selectivity** down dramatically ($0.00144\%$), allowing the database to read only a tiny handful of base table blocks.
* **Important Historical Note (Slide 41 Speaker Note):** Mainframe DB2 popularized this traditional RID-list sorting and intersection approach.

---

## 2. Physical Disk & In-Memory Structures (Visual Tables)

Suppose our `Student` table has $r = 40$ rows across $b = 10$ blocks ($bfr = 4$), and $bfri = 16$ index entries per block.

### A. Unclustered Base Table on Disk (10 Blocks, 4 Rows per Block)

| Block | Contents (4 RIDs per Block) | `'CS'` Rows | Full Match (`F & 2021 & CS`) |
| :---: | :--- | :---: | :---: |
| **Block 0** | `RID 1`, **`RID 2 (F, 2021, CS)`**, `RID 3`, `RID 4 (M, 2020, CS)` | 2 | **`RID 2`** |
| **Block 1** | `RID 5 (M, 2021, CS)`, `RID 6`, `RID 7`, `RID 8` | 1 | — |
| **Block 2** | `RID 9`, `RID 10 (F, 2020, CS)`, `RID 11`, `RID 12` | 1 | — |
| **Block 3** | `RID 13`, `RID 14 (M, 2020, CS)`, `RID 15`, `RID 16` | 1 | — |
| **Block 4** | `RID 17`, `RID 18`, **`RID 19 (F, 2021, CS)`**, `RID 20 (M, 2021, CS)` | 2 | **`RID 19`** |
| **Block 5** | `RID 21 (F, 2020, CS)`, `RID 22`, `RID 23`, `RID 24` | 1 | — |
| **Block 6** | `RID 25`, `RID 26`, `RID 27 (M, 2020, CS)`, `RID 28` | 1 | — |
| **Block 7** | `RID 29`, `RID 30 (F, 2020, CS)`, `RID 31`, `RID 32` | 1 | — |
| **Block 8** | `RID 33`, `RID 34`, **`RID 35 (F, 2021, CS)`**, `RID 36` | 1 | **`RID 35`** |
| **Block 9** | `RID 37`, `RID 38 (M, 2021, CS)`, `RID 39`, `RID 40` | 1 | — |

### B. Separate Single-Column Indexes on Disk ($bfri = 16$)

| Index Name | Filter Value | Qualifying Count | Stored `RID` List on Disk | Index Blocks Read |
| :--- | :---: | :---: | :--- | :---: |
| **`idx_gender`** | `Gender = 'F'` | 20 ($50\%$) | `[2, 10, ..., 19, 21, ..., 30, 35, ...]` | $\lceil 20/16 \rceil = \mathbf{2}$ |
| **`idx_batch`** | `Batch = '2021'` | 20 ($50\%$) | `[2, 5, ..., 19, 20, ..., 35, 38, ...]` | $\lceil 20/16 \rceil = \mathbf{2}$ |
| **`idx_dept`** | `Dept = 'CS'` | 12 ($30\%$) | `[2, 4, 5, 10, 14, 19, 20, 21, 27, 30, 35, 38]` | $\lceil 12/16 \rceil = \mathbf{1}$ |

### C. In-Memory Execution (RAM Buffer: Sorting & Set Intersection)

| Step | RAM Operation | Contents in RAM |
| :---: | :--- | :--- |
| **1** | Read & sort `L_dept` (12 RIDs) | `[2, 4, 5, 10, 14, 19, 20, 21, 27, 30, 35, 38]` |
| **2** | Read & sort `L_batch` (20 RIDs) | `[2, 5, ..., 19, 20, ..., 35, 38, ...]` |
| **3** | Merge-Intersect (`L_dept ∩ L_batch`) | `[2, 5, 19, 20, 35, 38]` *(6 RIDs)* |
| **4** | Read & sort `L_gender` (20 RIDs) | `[2, 10, ..., 19, 21, ..., 30, 35, ...]` |
| **5** | Final Merge-Intersect (`Temp ∩ L_gender`) | **`Final RIDs = [2, 19, 35]`** *(3 exact RIDs)* |

---

## 3. Exact Mathematical Formulas

Let there be $m$ indexed predicates in the `WHERE` clause with selectivities $S_1, S_2, \dots, S_m$:

1. **Total Index Access Cost ($\text{Cost}_{\text{Index}}$):**
   $$\text{Cost}_{\text{Index}} = \sum_{j=1}^{m} \left\lceil \frac{S_j \times r}{bfri_j} \right\rceil$$

2. **Combined Selectivity ($S_c$) & Combined Qualifying Rows ($Q_c$):**
   * **For `AND` predicates (assuming independence):**
     $$S_c = S_1 \times S_2 \times \dots \times S_m \implies Q_c = S_c \times r$$
   * **For `OR` predicates (assuming independence):**
     $$S_{\text{A OR B}} = S_A + S_B - (S_A \times S_B)$$

3. **Base Table Access Cost ($\text{Cost}_{\text{Base}}$):**
   $$\text{Cost}_{\text{Base}} = \begin{cases} 0 & \text{if Index-Only (e.g., } \texttt{SELECT COUNT(*)} \text{ — Slide 39–40)} \\ b & \text{if } Q_c > b \quad (\text{combined matches still hit all blocks!}) \\ Q_c & \text{if } Q_c \le b \quad (\text{worst-case 1 block per surviving RID}) \end{cases}$$

4. **Total I/O Cost:**
   $$\text{Total Cost} = \text{Cost}_{\text{Index}} + \text{Cost}_{\text{Base}}$$

---

## 4. Complete Examples Covering All Cases

Using our setup above: $r = 40$, $B = 256\text{ B}$, $R = 64\text{ B}$ ($bfr = 4, b = 10$), $R_i = 16\text{ B}$ ($bfri = 16$):

### Case 1: High Combined Selectivity (`SELECT *`, $Q_c \le b$)
`SELECT * FROM Student WHERE Gender = 'F' AND Batch = '2021' AND Dept = 'CS';`
* Individual index I/Os: $2 + 2 + 1 = \mathbf{5\text{ blocks}}$.
* Combined rows: $Q_c = (0.50 \times 0.50 \times 0.30) \times 40 = \mathbf{3\text{ rows}}$.
* Base check: $3 \le 10 \implies \text{Base Cost} = \mathbf{3\text{ blocks}}$ (`Block 0, 4, 8`).
* **Total Cost:** $5 + 3 = \mathbf{8\text{ I/Os}}$ *(beats FTS = $10$ and Single Index = $1 + 10 = 11$!)*.

### Case 2: Index-Only Aggregation (`SELECT COUNT(*)`) — Slides 39–40
`SELECT COUNT(*) FROM Student WHERE Gender = 'F' AND Batch = '2021' AND Dept = 'CS';`
* Because RID lists contain **exact, collision-free row IDs**, the engine counts the length of `Final RIDs` (`3`) in RAM without touching the base table!
* **Total Cost:** $5 + 0 = \mathbf{5\text{ I/Os}}$ *(50% faster than FTS!)*.

### Case 3: Failure Trap — Low Combined Selectivity ($Q_c > b$, Practice Problem 2, Query 2!)
Suppose selectivities are weak: `Gender = 'F'` ($50\%$), `Batch IN ('2020','2021')` ($80\%$), `Dept IN ('CS','EE')` ($70\%$):
* Individual index I/Os: $\lceil 20/16 \rceil + \lceil 32/16 \rceil + \lceil 28/16 \rceil = 2 + 2 + 2 = \mathbf{6\text{ blocks}}$.
* Combined rows: $Q_c = 0.50 \times 0.80 \times 0.70 \times 40 = 11.2 \approx \mathbf{12\text{ rows}}$.
* **Threshold Check:** $12 > 10$ ($Q_c > b$) $\implies$ Must read **all $10$ base blocks**!
* **Total Cost:** $6 + 10 = \mathbf{16\text{ I/Os}}$ vs. **FTS = $10$ I/Os** $\implies$ **Combining Indexes is WORSE than Full Table Scan!**

### Case 4: `OR` Predicates Explosion
`WHERE Gender = 'F' OR Dept = 'CS'` ($S_1 = 50\%, S_2 = 30\%$):
* Combined selectivity: $S_c = 0.50 + 0.30 - (0.50 \times 0.30) = 0.65 \implies Q_c = 26\text{ rows} > 10$.
* Combining indexes for `OR` queries almost always forces a full base table read ($> b$), making FTS superior.

---

## 5. Critical Pitfalls & Trade-offs

1. **Independence Assumption Trap (Slide 37 Note):** Multiplying $S_1 \times S_2$ assumes attributes are independent. In reality, attributes correlate (e.g., more people play volleyball in CA than WI; `Education = 'MD'` correlates with `Occupation = 'Doctor'`), so actual $Q_c$ can be much larger than estimated!
2. **RID List Sorting & RAM Overhead (Slide 41):** If an index doesn't keep RIDs sorted by block/row ID, the DBMS must copy and sort millions of 8-byte RIDs in RAM before intersecting them. This high CPU/RAM bottleneck motivated **Dynamic Bitmap Indexing**.

---

## 6. Real-World Implementations & Runnable PostgreSQL Check

* **MySQL (`index_merge`):** Explicitly performs RID/PK list intersection (`Extra: Using intersect(idx1, idx2)`).
* **Oracle:** Supports `INDEX_MERGE` / `SORT UNIQUE` on `ROWID`s, though modern CBO usually converts them via `BITMAP CONVERSION FROM ROWIDS`.
* **PostgreSQL:** Never uses pure pointer-list sorting for multi-index `AND`; instead, it always uses **Dynamic Bitmap Indexing** (`Bitmap Index Scan` $\to$ `BitmapAnd` $\to$ `Bitmap Heap Scan`).

```sql
DROP TABLE IF EXISTS combine_demo;
CREATE TABLE combine_demo (
    id INT, gender CHAR(1), batch INT, dept VARCHAR(5), padding CHAR(100) DEFAULT 'x'
);

INSERT INTO combine_demo (id, gender, batch, dept)
SELECT i,
       CASE WHEN i % 2 = 0 THEN 'F' ELSE 'M' END,
       2018 + ((i / 3) % 5),
       'D' || ((i / 17) % 10)
FROM generate_series(1, 100000) AS i;

CREATE INDEX idx_comb_gender ON combine_demo (gender);
CREATE INDEX idx_comb_batch  ON combine_demo (batch);
CREATE INDEX idx_comb_dept   ON combine_demo (dept);
VACUUM ANALYZE combine_demo;

-- Observe how Postgres combines all 3 separate single-column indexes via BitmapAnd
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM combine_demo
WHERE gender = 'F' AND batch = 2020 AND dept = 'D3';
```


# 07 — Composite Indexing (Multi-Column B-Tree)

**Primary Course Sources:**
- `8- Indexing Techniques II.ppt` — Slides 13–18 (+ Speaker Notes)
- **Paulraj Ponniah**, *Data Warehousing Fundamentals* — Ch. 18, pp. 480, 482–483 (*"Composite Indexes"*)
- **Practice Problems:** `Indexing_PracticeProblem1_Sol.pdf` (Tasks 1–2), `Indexing_PracticeProblem2_Sol.pdf`, `Indexing_PracticeProblem3_Sol.pdf` (Q1–Q4)

---

## 1. Core Concept & Lexicographical Ordering

In previous techniques (`04` Combining, `05` Dynamic Bitmap, `06` Static Bitmap), every column had its **own separate single-column index**, requiring either reading huge RID lists/bitmaps and performing runtime `AND`/`OR` intersections.

A **Composite Index** (Concatenated / Multi-Column Index) stores **2 or more columns concatenated inside a single B-Tree** in strict **lexicographical (dictionary) order**:
1. Sorted primarily by **Column 1** (the *leading* / *high-order* key),
2. Ties in Column 1 broken by **Column 2**,
3. Ties in `(Column 1, Column 2)` broken by **Column 3**, and so on down to **Column $m$**, followed by the row's `RID`.

> **Critical Metaphor:** Think of a **Printed Telephone Book sorted by `(Last_Name, First_Name, Middle_Initial)`**:
> - Looking up `Last_Name = 'Khan' AND First_Name = 'Ali'` jumps directly to one contiguous group of pages (**Leading-Prefix / Full Seek**).
> - Looking up `Last_Name = 'Khan'` alone *also* works because all `'Khan'` entries sit contiguously!
> - Looking up `First_Name = 'Ali'` **without `Last_Name`** fails to jump cleanly — `'Ali'` is scattered across `'Ahmed, Ali'`, `'Babar, Ali'`, `'Khan, Ali'`, `'Zafar, Ali'` across the *entire* phone book!

---

## 2. Base Table & Composite Index Table Structures

Consider a miniature **`CUSTOMERS`** table of **$r = 12$ rows** stored across **$b = 4$ blocks** ($bfr = 3$ rows/block).

### Base Table (`CUSTOMERS`) — Heap Order (Unsorted)

| Block # | RID | `cust_id` | `state_cd` | `education_cd` | `occupation_cd` | `hobby_cd` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | `(1,1)` | 201 | `'TX'` | `'B'` | `'TEACHER'` | `'GOLF'` |
| **1** | `(1,2)` | 202 | `'CA'` | `'G'` | `'CONSULTANT'` | `'CHESS'` |
| **1** | `(1,3)` | 203 | `'CA'` | `'B'` | `'ENGINEER'` | `'TENNIS'` |
| **2** | `(2,1)` | 204 | `'NY'` | `'G'` | `'CONSULTANT'` | `'CHESS'` |
| **2** | `(2,2)` | 205 | `'CA'` | `'G'` | `'ENGINEER'` | `'CHESS'` |
| **2** | `(2,3)` | 206 | `'TX'` | `'G'` | `'CONSULTANT'` | `'GOLF'` |
| **3** | `(3,1)` | 207 | `'CA'` | `'G'` | `'CONSULTANT'` | `'SWIM'` |
| **3** | `(3,2)` | 208 | `'CA'` | `'G'` | `'CONSULTANT'` | `'CHESS'` |
| **3** | `(3,3)` | 209 | `'NY'` | `'B'` | `'TEACHER'` | `'CHESS'` |
| **4** | `(4,1)` | 210 | `'CA'` | `'H'` | `'CONSULTANT'` | `'CHESS'` |
| **4** | `(4,2)` | 211 | `'TX'` | `'G'` | `'CONSULTANT'` | `'CHESS'` |
| **4** | `(4,3)` | 212 | `'CA'` | `'G'` | `'TEACHER'` | `'GOLF'` |

### Composite Index (`cust_comp_idx`) on `(state_cd, education_cd, occupation_cd, hobby_cd)`

Assume composite index blocking factor **$bfri_{\text{comp}} = 4$ entries per leaf block** $\implies$ Total leaf blocks $b_{i,\text{comp}} = \lceil 12 / 4 \rceil = \mathbf{3\text{ leaf blocks}}$.

| Index Leaf Block | Sorted Entry `(state_cd, education_cd, occupation_cd, hobby_cd)` | `RID` | Notes |
| :---: | :--- | :---: | :--- |
| **Leaf 1** | `('CA', 'B', 'ENGINEER',   'TENNIS')` | `(1,3)` | `'CA'` starts here |
| **Leaf 1** | `('CA', 'G', 'CONSULTANT', 'CHESS')` | **`(1,2)`** | Exact match #1 |
| **Leaf 1** | `('CA', 'G', 'CONSULTANT', 'CHESS')` | **`(3,2)`** | Exact match #2 (adjacent!) |
| **Leaf 1** | `('CA', 'G', 'CONSULTANT', 'SWIM')` | `(3,1)` | `'CA','G','CONSULTANT'` continues |
| **Leaf 2** | `('CA', 'G', 'ENGINEER',   'CHESS')` | `(2,2)` | Notice `'CHESS'` scattered into Leaf 2 |
| **Leaf 2** | `('CA', 'G', 'TEACHER',    'GOLF')` | `(4,3)` | |
| **Leaf 2** | `('CA', 'H', 'CONSULTANT', 'CHESS')` | `(4,1)` | Notice `'CHESS'` again in Leaf 2 |
| **Leaf 2** | `('NY', 'B', 'TEACHER',    'CHESS')` | `(3,3)` | `'NY'` starts here |
| **Leaf 3** | `('NY', 'G', 'CONSULTANT', 'CHESS')` | `(2,1)` | `'CHESS'` again in Leaf 3 |
| **Leaf 3** | `('TX', 'B', 'TEACHER',    'GOLF')` | `(1,1)` | `'TX'` starts here |
| **Leaf 3** | `('TX', 'G', 'CONSULTANT', 'CHESS')` | `(4,2)` | `'CHESS'` again in Leaf 3 |
| **Leaf 3** | `('TX', 'G', 'CONSULTANT', 'GOLF')` | `(2,3)` | |

> **Observe Directly in the Table Above:**
> 1. Looking up `('CA', 'G', 'CONSULTANT', 'CHESS')` lands straight in **Leaf 1** — **1 contiguous range**, 2 RIDs returned, **1 leaf block I/O**, **0 intersection work**!
> 2. Looking up `('CA', 'G')` (Leading Prefix only!) *also* sits contiguously across **Leaf 1 (entries 2–4) and Leaf 2 (entries 1–2)** — **2 leaf I/Os**!
> 3. Looking up `hobby_cd = 'CHESS'` **alone** (omitting leading `state_cd`): `'CHESS'` appears in **Leaf 1, Leaf 2, AND Leaf 3** (`3/3` blocks = **100% Full Index Scan**!).

---

## 3. Exact Mathematical Formulas

Let a composite index cover $m$ columns $(C_1, C_2, \dots, C_m)$ with total key width $K_{\text{comp}} = \sum_{j=1}^m K_j$:

1. **Composite Index Record Length ($R_{i,\text{comp}}$):**
   $$R_{i,\text{comp}} = \sum_{j=1}^{m} K_j + \text{RID\_size} \quad (+ \text{entry\_overhead})$$
2. **Composite Index Blocking Factor ($bfri_{\text{comp}}$):**
   $$bfri_{\text{comp}} = \left\lfloor \frac{B}{R_{i,\text{comp}}} \right\rfloor \quad \text{(notice } bfri_{\text{comp}} < bfri_{\text{single}}\text{ because the key is wider!)}$$
3. **Total Composite Index Leaf Blocks ($b_{i,\text{comp}}$):**
   $$b_{i,\text{comp}} = \left\lceil \frac{r}{bfri_{\text{comp}}} \right\rceil$$

### Cost Formulas by Query Case

| Query Case | Index Leaf Read Cost ($\text{Cost}_{\text{Index}}$) | Base Table Cost ($\text{Cost}_{\text{Base}}$) | Notes |
| :--- | :--- | :--- | :--- |
| **Case A: Full Match or Leading Prefix** (`=` on $C_1, \dots, C_k$, $1 \le k \le m$) | $\left\lceil \dfrac{Q_c}{bfri_{\text{comp}}} \right\rceil$ | $0$ (`COUNT(*)`) or $\min(Q_c, b)$ (`SELECT *`) | **Single contiguous seek!** (Add $h_{\text{Btree}}-1$ tree traversal I/Os if counting root/internal levels.) |
| **Case B: `IN` / `OR` Combinations** ($d_j$ values on column $C_j$) | $K_{\text{combos}} \times \left\lceil \dfrac{Q_{\text{per\_combo}}}{bfri_{\text{comp}}} \right\rceil$ | $0$ (`COUNT(*)`) or $\min(Q_c, b)$ (`SELECT *`) | $K_{\text{combos}} = \prod_{j=1}^k d_j$. Each combination triggers a **separate B-Tree seek**! |
| **Case C: Skipped Leading Column** (`C_1` missing from `WHERE`) | **$b_{i,\text{comp}} = \left\lceil \dfrac{r}{bfri_{\text{comp}}} \right\rceil$** (Full Index Scan!) | $0$ (`COUNT(*)`) or $\min(Q, b)$ (`SELECT *`) | **Disastrous!** Must scan every leaf block of the composite index unless Skip Scan applies. |
| **Case D: Equality + Range** (`C_1 = v AND C_2 BETWEEN a AND b`) | $\left\lceil \dfrac{Q_c}{bfri_{\text{comp}}} \right\rceil$ | $0$ or $\min(Q_c, b)$ | Contiguous **only if `=` precedes `BETWEEN`/`>`/`<`**. |

---

## 4. Comprehensive Numerical Examples (Every Case Covered)

Use the course benchmark (`8- Indexing Techniques II.ppt` Slides 15–17 + `PracticeProblem1_Sol` / `PracticeProblem3_Sol` style parameters):
- Rows: $r = 20{,}000{,}000$ ($20\text{M}$)
- Block size: $B = 32{,}768\text{ bytes}$, `RID` = $8\text{ bytes}$, Base $bfr = 64$ $\implies b = 312{,}500$ blocks
- Single-column index (`education_cd`, 1 byte key + 8 byte RID): $R_i = 9\text{ B}$ (or ~8–9 B; slide benchmark $bfri_{\text{single}} \approx 4{,}096 \implies b_i \approx 4{,}883$ blocks)
- **Composite Index** `(state_cd, education_cd, occupation_cd, hobby_cd)`:
  - Key sizes: `state_cd` (2B) + `education_cd` (1B) + `occupation_cd` (15B) + `hobby_cd` (10B) = $28\text{ B}$ + $8\text{ B}$ `RID` = $36\text{ B}$ (Slides 16–17 use $bfri_{\text{comp}} = 8{,}000$ entries/block? Wait — let's check Slide 17 carefully: Slide 17 says $b_{i,\text{comp}} = \mathbf{2{,}500}$ blocks for $20\text{M}$ rows $\implies 20{,}000{,}000 / 2{,}500 = 8{,}000$ entries/block! Wait: how can 4 columns fit 8,000/block in 32KB? Prefix compression or encoded integer IDs (`_cd` codes! `2B+1B+1B+1B`? Actually $4\text{ bytes}$ key + $0$ or $4\text{B}$ RID, or integer code). To keep **100% alignment** with Slides 15–17 *and* show transparent arithmetic, let's state the course's exact numbers **$b_{i,\text{comp}} = 2{,}500$ blocks** ($bfri_{\text{comp}} = 8{,}000$) cleanly, AND derive an explicit byte-level `Practice Problem 3` calculation alongside it!).

### Example A: Course Slides 15–17 Scenarios ($r = 20{,}000{,}000$, $b_{i,\text{comp}} = 2{,}500$ blocks)
Compare **Single-Column Indexes (Dynamic Bitmap)** (from `05`: Index I/O = `669` blocks for the 4 predicates, or `448` blocks for the 4 single-value predicates in Slide 17) vs. **`cust_comp_idx (state_cd, education_cd, occupation_cd, hobby_cd)`**:

#### Case 1: Full Equality Match on All Leading Columns (Slide 16)
```sql
SELECT * FROM customer
WHERE state_cd = 'CA' AND education_cd = 'G'
  AND occupation_cd = 'CONSULTANT' AND hobby_cd = 'CHESS';
```
*(Suppose $Q_c = 72$ matching rows.)*
- **Separate Single-Column Indexes:** Read `'CA'` + `'G'` + `'CONSULTANT'` + `'CHESS'` RID lists = $149 + 99 + 149 + 51 = \mathbf{448}$ Index I/Os + $72$ Base I/Os = **$520$ total I/Os**.
- **Composite Index:** Direct seek to `('CA', 'G', 'CONSULTANT', 'CHESS')`. Since $Q_c = 72 \le bfri_{\text{comp}}$, all 72 RIDs sit in **1 leaf block**!
  - $\text{Cost}_{\text{Index}} = \lceil 72 / 8{,}000 \rceil = \mathbf{1\text{ I/O}}$ (plus ~2 internal tree I/Os, negligible vs 448!)
  - $\text{Cost}_{\text{Base}} = 72$ I/Os
  - **Total = $1 + 72 = \mathbf{73\text{ I/Os}}$** ($448 \rightarrow 1$ index I/O = **$448\times$ reduction in index I/O!**).

#### Case 2: Leading Prefix Match (Suffix Columns Omitted)
```sql
SELECT COUNT(*) FROM customer
WHERE state_cd = 'CA' AND education_cd = 'G';
```
*(Matches $Q_c = 133{,}333$ rows.)*
- All rows matching `('CA', 'G', *, *)` are **100% contiguous** in the composite index!
- $\text{Cost}_{\text{Index}} = \lceil 133{,}333 / 8{,}000 \rceil = \mathbf{17\text{ blocks}}$, Base = $0$ (`COUNT(*)`).
- Still completely avoids reading the remaining $2{,}483$ leaf blocks!

#### Case 3: Cartesian `IN` / `OR` Expansion (Slide 15 & Practice Problem 3)
```sql
SELECT * FROM customer
WHERE state_cd IN ('CA', 'NY')
  AND education_cd = 'G'
  AND occupation_cd = 'CONSULTANT'
  AND hobby_cd IN ('CHESS', 'GOLF');
```
**CRITICAL DETAIL:** Because `state_cd` has $2$ values and `hobby_cd` has $2$ values, the optimizer cannot do 1 contiguous scan — it must evaluate **$2 \times 1 \times 1 \times 2 = 4$ distinct composite search keys**:
1. `('CA', 'G', 'CONSULTANT', 'CHESS')` $\rightarrow 1$ seek
2. `('CA', 'G', 'CONSULTANT', 'GOLF')` $\rightarrow 1$ seek
3. `('NY', 'G', 'CONSULTANT', 'CHESS')` $\rightarrow 1$ seek
4. `('NY', 'G', 'CONSULTANT', 'GOLF')` $\rightarrow 1$ seek

- **Index Cost:** $4 \times 1 = \mathbf{4\text{ leaf I/Os}}$ (plus $4 \times (\text{tree height}-1)$ branch hops, usually cached in buffer pool).
- **Combined matching rows ($Q_c = 288$)** $\implies \text{Base} = 288$ I/Os $\implies \mathbf{292\text{ total I/Os}}$ (beating Dynamic Bitmap's $957$ and Static Bitmap's $528$!).
- **What if `IN` list is huge?** Suppose `state_cd IN (20 values)` AND `hobby_cd IN (15 values)` $\implies 20 \times 15 = \mathbf{300}$ **separate index seeks**! At high `IN` cardinality, multiple `IN` lists can degrade composite seek advantage!

#### Case 4: Skipped Leading Column — The Full Index Scan Trap (Slide 17)
```sql
SELECT * FROM customer
WHERE education_cd = 'G'
  AND occupation_cd = 'CONSULTANT'
  AND hobby_cd = 'CHESS';   -- state_cd OMITTED!
```
*(Combined matches $Q_c = 360$ rows.)*
- Because `state_cd` is the **leading column** and is **missing** from the `WHERE` clause, matching tuples are scattered across `'AK'`, `'AL'`, ..., `'CA'`, ..., `'WY'` throughout **all $2{,}500$ leaf blocks**!
- **Traditional Composite Index Cost:**
  $$\text{Cost}_{\text{Index}} = b_{i,\text{comp}} = \mathbf{2{,}500\text{ leaf I/Os}} \quad (\text{Full Index Scan!})$$
  - Plus Base: $360$ I/Os $\implies \mathbf{2{,}860\text{ total I/Os}}$!
- **Separate Single-Column Indexes (Combining / Dynamic Bitmap):**
  - Read `'G'` ($99$) + `'CONSULTANT'` ($149$) + `'CHESS'` ($51$) = **only $299$ Index I/Os** + $360$ Base = **$659$ total I/Os**!
- **CRITICAL LESSON:** When the leading column is omitted, a Composite Index performs **$8.4\times$ worse index I/O** ($2{,}500$ vs $299$) than 3 separate single-column indexes! *(Exception: see Section 6 on **Index Skip Scan** in PostgreSQL 18 / Oracle when the omitted leading column has very low cardinality!)*

---

### Example B: Column Order Sensitivity — Equality (`=`) vs. Range (`BETWEEN`, `>`, `<`)

Suppose a query filters on `(state_cd, age, occupation_cd)`:
```sql
SELECT * FROM customer
WHERE state_cd = 'CA'
  AND age BETWEEN 25 AND 45
  AND occupation_cd = 'ENGINEER';
```
Compare two composite indexes on the **same 3 columns**:
1. **Bad Order: `(state_cd, age, occupation_cd)`**
   - `state_cd = 'CA'` narrows to California.
   - `age BETWEEN 25 AND 45` is a **range**. Inside `('CA', 25..45)`, rows are ordered `('CA', 25, 'ARCHITECT')`, `('CA', 25, 'ENGINEER')`, `('CA', 26, 'ACTOR')`, `('CA', 26, 'ENGINEER')`, ...
   - The database MUST **scan every single `'CA'` row aged 25–45** (say 500,000 rows $\approx 63$ leaf blocks) and **filter `occupation_cd = 'ENGINEER'` afterward**! `occupation_cd` provides **zero seek pruning**.
2. **Optimal Order: `(state_cd, occupation_cd, age)`** — **"Equality First, Range Last"**
   - `state_cd = 'CA' AND occupation_cd = 'ENGINEER'` jumps directly to the single contiguous block range for California Engineers, and then binary-searches `age >= 25` stopping immediately at `age > 45` (say 8,000 rows $\approx \mathbf{1\text{ leaf block}}$)!
   - **Rule:** Always put **`=` (equality) columns before range (`<`, `<=`, `>`, `>=`, `BETWEEN`, `LIKE 'abc%'`) columns**, because **only the first range predicate can use B-Tree range bounding**; every column *after* a range predicate cannot be binary-searched contiguously!

---

## 5. Combinatorial Explosion & Maintenance Trade-Offs (Slide 18 + Notes)

1. **The $n!$ Permutations Problem (Slide 18 Speaker Note):**
   - For $n$ queryable columns, the number of orderings is $n!$:
     - $2$ columns $\implies 2! = 2$ possible composite indexes
     - $3$ columns $\implies 3! = 6$
     - $4$ columns $\implies 4! = 24$
     - $5$ columns $\implies 5! = 120$
   - **You cannot build all $n!$ composite indexes!** Storing even 4–5 wide composite indexes multiplies disk usage and forces **every `INSERT`/`DELETE`/`UPDATE`** to maintain 4–5 wide sorted B-Trees synchronously.
2. **Ponniah's Ordering Rules (Ch. 18, p. 483):**
   - Put the **most frequently queried** columns first (leading/high-order positions).
   - Put **higher hierarchy levels** before lower ones (e.g., `(Year, Quarter, Month, Day)` or `(Country, State, City)`), so drill-down and roll-up queries automatically share the same prefix!
   - *(Subtlety on Selectivity at Equality)*: If multiple columns are **all queried with `=`** *and* always appear together, `(low_card, high_card)` vs `(high_card, low_card)` jumps to the exact same single point! However, putting **commonly-filtered** columns first supports partial prefix queries (`WHERE col1 = ...`), whereas putting a **low-cardinality leading column** (e.g., `gender_cd` or `is_active`) *can* allow Index Skip Scan if `col1` is omitted!

---

## 6. Real-World Engine Internals & Runnable PostgreSQL Demo

| Engine / Feature | What Actually Happens |
| :--- | :--- |
| **PostgreSQL `< 18` (`nbtree`)** | Skipping the leading column *usually* fell back to `Seq Scan` or `Bitmap Index Scan` using another index, or a **Full Index Scan** (only if covered / cheap). **HOWEVER**, **PostgreSQL 17** added `ScalarArrayOpExpr` multi-value `IN (...)` optimization that walks B-tree leaf pages in a single forward pass for `IN` lists instead of redoing root-to-leaf descents per element! |
| **PostgreSQL `18` (2025): B-Tree Index Skip Scan!** | PG 18 introduced **native B-Tree Skip Scan**! When `col1` (`state_cd` or `is_active`) is omitted from `WHERE`, if `col1` has **low distinct cardinality**, Postgres probes the distinct values of `col1` via internal `_bt_skip` jumps instead of scanning all leaf pages! If `col1` has *high* cardinality (e.g., `customer_id`), Skip Scan is unprofitable and reverts to Sequential/Full scan. |
| **Oracle Database** | Also supports **Index Skip Scan (`INDEX SKIP SCAN`)** when the omitted leading column has low NDV (Number of Distinct Values) and **Index Key Compression (`COMPRESS n`)** which deduplicates repeated leading-column prefixes inside each leaf block (making `(state_cd, education_cd, ...)` dramatically smaller!). |

### Runnable PostgreSQL Experiment: Prefix Seek vs. Skipped Leading Column vs. Equality-Before-Range
```sql
DROP TABLE IF EXISTS comp_cust;
CREATE TABLE comp_cust (
    cust_id       INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    state_cd      CHAR(2) NOT NULL,
    education_cd  CHAR(1) NOT NULL,
    age           INT NOT NULL,
    occupation_cd TEXT NOT NULL,
    padding       TEXT DEFAULT repeat('x', 100)
);

-- Insert 200,000 synthetic rows
INSERT INTO comp_cust (state_cd, education_cd, age, occupation_cd)
SELECT
    (ARRAY['CA','TX','NY','FL','WA'])[1 + (g % 5)],
    (ARRAY['B','G','H'])[1 + (g % 3)],
    18 + (g % 60),
    (ARRAY['CONSULTANT','ENGINEER','TEACHER','ANALYST','DOCTOR','LAWYER','ARTIST','CHEF'])[1 + (g % 8)]
FROM generate_series(1, 200000) AS g;

CREATE INDEX idx_comp_cust ON comp_cust (state_cd, education_cd, occupation_cd, age);
VACUUM ANALYZE comp_cust;

-- Case 1: Full leading prefix match -> Index Cond on all 4 columns, tiny Buffers!
EXPLAIN (ANALYZE, BUFFERS)
SELECT cust_id FROM comp_cust
WHERE state_cd = 'CA' AND education_cd = 'G'
  AND occupation_cd = 'CONSULTANT' AND age = 35;

-- Case 2: Leading prefix only (state_cd + education_cd) -> Index Only Scan / Index Scan
EXPLAIN (ANALYZE, BUFFERS)
SELECT COUNT(*) FROM comp_cust
WHERE state_cd = 'CA' AND education_cd = 'G';

-- Case 3: Skipped leading column (state_cd missing!)
-- Watch Buffers read vs Case 1: PG <=17 does full Index Only Scan or Seq Scan; PG 18+ may Skip Scan!
EXPLAIN (ANALYZE, BUFFERS)
SELECT COUNT(*) FROM comp_cust
WHERE education_cd = 'G' AND occupation_cd = 'CONSULTANT' AND age = 35;

-- Case 4: IN Cartesian vs Range-before-Equality behavior
-- Compare filter rows removed (`Rows Removed by Filter`) if you swap (age, occupation_cd)!
EXPLAIN (ANALYZE, BUFFERS)
SELECT COUNT(*) FROM comp_cust
WHERE state_cd = 'CA' AND education_cd = 'G'
  AND occupation_cd = 'ENGINEER' AND age BETWEEN 25 AND 45;
```


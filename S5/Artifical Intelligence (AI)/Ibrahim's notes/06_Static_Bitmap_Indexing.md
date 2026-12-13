# 06 — Static Bitmap Indexing (Pre-Computed Bit Vectors)

**Primary Course Sources:**
- `8- Indexing Techniques II.ppt` — Slides 7–12 (+ Speaker Notes)
- **Paulraj Ponniah**, *Data Warehousing Fundamentals* — Ch. 18, pp. 480–482 (*"Bitmapped Indexing"* & *"Advantages of Bitmapped Indexes"*)
- **Practice Problems:** `Indexing_PracticeProblem1_Sol.pdf` (Task 3 / Bitmap comparison), `Indexing_PracticeProblem2_Sol.pdf`

---

## 1. Core Concept & Architectural Motivation

With **Dynamic Bitmap Indexing**, the DBMS saves RAM and speeds up multi-column `AND`/`OR` intersections by converting Row-ID (RID) lists into bitmaps *at runtime*. However, it still pays a massive **disk I/O** penalty reading multi-byte RID lists from disk before converting them.

**Static Bitmap Indexing** shifts that representation onto disk: **each distinct column value gets its own pre-built bit vector stored permanently in the index**, where the $n$-th bit equals `1` if the $n$-th physical row in the table has that value, and `0` otherwise.

> **Critical Insight:** Because bit position $n$ implicitly identifies the $n$-th row, the index **does not store RIDs per row inside each bit vector**. Every row only occupies **1 bit** per distinct value instead of a 4-byte or 8-byte RID!

---

## 2. Base Table & Index Table Structures

Consider a miniature `CUSTOMERS` table of **$r = 16$ rows** stored across **$b = 4$ disk blocks** ($bfr = 4$ rows/block).

### Base Table (`CUSTOMERS`)

| Row # (Bit Pos) | Block # | RID | `cust_id` | `state_cd` | `education_cd` | `gender_cd` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | 1 | `(1,1)` | 101 | `'CA'` | `'G'` | `'F'` |
| **2** | 1 | `(1,2)` | 102 | `'TX'` | `'B'` | `'M'` |
| **3** | 1 | `(1,3)` | 103 | `'CA'` | `'G'` | `'M'` |
| **4** | 1 | `(1,4)` | 104 | `'NY'` | `'H'` | `'F'` |
| **5** | 2 | `(2,1)` | 105 | `'CA'` | `'B'` | `'F'` |
| **6** | 2 | `(2,2)` | 106 | `'FL'` | `'G'` | `'M'` |
| **7** | 2 | `(2,3)` | 107 | `'CA'` | `'H'` | `'M'` |
| **8** | 2 | `(2,4)` | 108 | `'TX'` | `'G'` | `'F'` |
| **9** | 3 | `(3,1)` | 109 | `'CA'` | `'B'` | `'M'` |
| **10** | 3 | `(3,2)` | 110 | `'NY'` | `'G'` | `'F'` |
| **11** | 3 | `(3,3)` | 111 | `'CA'` | `'G'` | `'M'` |
| **12** | 3 | `(3,4)` | 112 | `'FL'` | `'H'` | `'F'` |
| **13** | 4 | `(4,1)` | 113 | `'TX'` | `'G'` | `'M'` |
| **14** | 4 | `(4,2)` | 114 | `'CA'` | `'B'` | `'F'` |
| **15** | 4 | `(4,3)` | 115 | `'CA'` | `'G'` | `'M'` |
| **16** | 4 | `(4,4)` | 116 | `'NY'` | `'B'` | `'F'` |

### Static Bitmap Index on `state_cd` ($V = 4$ unique values)

Each bit vector has length $r = 16$ bits (= **2 bytes** uncompressed).

| Distinct Value | Bit Vector (Row 1 $\rightarrow$ Row 16) | Rows Matched (`1` bits) | Count (`SUM` of bits) |
| :--- | :--- | :--- | :---: |
| `'CA'` | `1 0 1 0  1 0 1 0  1 0 1 0  0 1 1 0` | 1, 3, 5, 7, 9, 11, 14, 15 | 8 |
| `'FL'` | `0 0 0 0  0 1 0 0  0 0 0 1  0 0 0 0` | 6, 12 | 2 |
| `'NY'` | `0 0 0 1  0 0 0 0  0 1 0 0  0 0 0 1` | 4, 10, 16 | 3 |
| `'TX'` | `0 1 0 0  0 0 0 1  0 0 0 0  1 0 0 0` | 2, 8, 13 | 3 |

### Static Bitmap Index on `education_cd` ($V = 3$ unique values)

| Distinct Value | Bit Vector (Row 1 $\rightarrow$ Row 16) | Rows Matched (`1` bits) | Count (`SUM` of bits) |
| :--- | :--- | :--- | :---: |
| `'B'` (Bachelor) | `0 1 0 0  1 0 0 0  1 0 0 0  0 1 0 1` | 2, 5, 9, 14, 16 | 5 |
| `'G'` (Graduate) | `1 0 1 0  0 1 0 1  0 1 1 0  1 0 1 0` | 1, 3, 6, 8, 10, 11, 13, 15 | 8 |
| `'H'` (High Sch) | `0 0 0 1  0 0 1 0  0 0 0 1  0 0 0 0` | 4, 7, 12 | 3 |

### How Query Execution Works (`WHERE state_cd = 'CA' AND education_cd = 'G'`)
Instead of reading RIDs and hashing/sorting them, the CPU performs a single hardware **bitwise AND** on the two disk-resident bit vectors:
- `state_cd = 'CA'`      : `1010 1010 1010 0110`
- `education_cd = 'G'`   : `1010 0101 0110 1010`
- **Bitwise `AND` Result**: `1010 0000 0010 0010` $\rightarrow$ Bits set at positions **1, 3, 11, 15** ($Q_c = 4$ rows).
- Notice **Block 2** (Rows 5–8) has all zeros (`0000`) in the combined result! Therefore, Block 2 is **never fetched from disk**, so only Blocks 1, 3, and 4 (3 block I/Os) are read if `SELECT *` is needed, or **0 base blocks** if `COUNT(*)` is needed!

> **Subtle Structural Detail:** How does bit position `k` map to a physical disk `(Block #, Slot #)`?
> - Either rows are **fixed-length** with fixed $bfr$ (so bit $k$ directly computes $\text{Block} = \lceil k / bfr \rceil$, $\text{Slot} = ((k-1) \bmod bfr) + 1$), **OR** the engine maintains a **Row-ID Directory / Mapping Vector** (`Row_Number -> RID`), **OR** (as in Oracle) stores bitmaps per `(Start_ROWID, End_ROWID)` range assuming a maximum number of slots per block.

---

## 3. Exact Mathematical Formulas & Break-Even Analysis

### A. Disk Size & I/O Cost Formulas (Uncompressed Static Bitmap)

Let:
- $r$ = total rows in base table
- $B$ = block size in bytes $\implies 8B$ bits per disk block
- $V_{\text{total}}$ = total distinct values (cardinality) of the indexed column
- $V_{\text{queried}}$ = number of distinct values specified in the `WHERE` predicate (e.g., `= 'CA'` $\implies 1$; `IN ('CA', 'NY')` $\implies 2$)
- $b = \lceil r / bfr \rceil$ = base table size in blocks

1. **Blocks per Single Value Bitmap:**
   $$\text{Blocks per Value} = \left\lceil \frac{r}{8B} \right\rceil$$

2. **Total Index Storage Size (All $V_{\text{total}}$ Bitmaps Uncompressed):**
   $$b_{\text{bitmap\_total}} = V_{\text{total}} \times \left\lceil \frac{r}{8B} \right\rceil$$

3. **Index Read I/O Cost for a Query:**
   $$\text{Cost}_{\text{Index}} = V_{\text{queried}} \times \left\lceil \frac{r}{8B} \right\rceil$$
   *(Plus tiny B-tree root/branch lookup I/O — usually 1–2 blocks if the distinct values are keyed in a B-tree header.)*

4. **Base Table I/O Cost:**
   - If the query is **`COUNT(*)`** (or aggregates `COUNT`/`EXISTS` solely on indexed columns):
     $$\text{Cost}_{\text{Base}} = 0 \quad (\text{answered purely by counting `1` bits in the combined bitmap!})$$
   - If the query requires **non-indexed columns (`SELECT *`)** for $Q_c$ combined matching rows:
     $$\text{Cost}_{\text{Base}} \approx \min(Q_c, b) \quad \text{(assuming random unclustered blocks, or Yao/Cardenas expected blocks)}$$

### B. Critical Break-Even Thresholds (Slide 9 Analysis)

When does **Static Bitmap** beat or lose to a **Standard B-Tree RID-list** index?

1. **Storage Break-Even ($V_{\text{total}}$ Limit):**
   Assume each B-Tree RID entry costs **8 bytes = 64 bits** (`RID` alone is 8 bytes in the Slide 9 calculation, ignoring key/overhead).
   - Total bits for all $V_{\text{total}}$ uncompressed bitmaps = $V_{\text{total}} \times r$ bits.
   - Total bits for B-Tree RIDs (each row appears once) = $64 \times r$ bits.
   - Setting equal:
     $$V_{\text{total}} \times r = 64 \times r \implies \mathbf{V_{\text{total}} = 64 \text{ unique values}}$$
   - **Interpretation:** Uncompressed, static bitmaps are smaller than a standard RID index if cardinality **$V_{\text{total}} < 64$**. Above 64 unique values, an *uncompressed* static bitmap takes **more disk space** than a B-Tree RID index!
   - With **bitmap compression** (Run-Length Encoding / Byte-aligned Bitmap Code / Roaring Bitmaps), sparse bitmaps shrink drastically, pushing the practical cardinality ceiling into the **thousands** — at the cost of **CPU decompression** time (Slide 10 Speaker Note).

2. **Query Scan Break-Even (Selectivity Threshold $\frac{1}{64} \approx 1.56\%$):**
   When reading a single value `'x'` matching $Q$ rows:
   - **Static Bitmap reads:** $\frac{r}{8B}$ blocks (always constant, regardless of selectivity $Q/r$!).
   - **Standard RID-List reads:** $\frac{8 \times Q}{B}$ blocks (for 8-byte RIDs).
   - Setting equal:
     $$\frac{r}{8B} = \frac{8Q}{B} \implies \frac{Q}{r} = \frac{1}{64} \approx \mathbf{1.56\%}$$
   - **Interpretation:** If a queried value selects **more than $\sim 1.6\%$ of rows** ($\frac{1}{64}$), reading its static bitmap uses **fewer disk I/Os** than scanning its B-Tree RID list. Conversely, for a **highly selective value** (e.g., `0.01%` of rows, say 100 rows out of 1,000,000), a B-Tree reads 1 leaf block (~1 I/O), whereas an *uncompressed* static bitmap must still scan the entire $r$-bit vector!

---

## 4. Comprehensive Numerical Examples (Every Case Covered)

Use the course's benchmark parameters (`8- Indexing Techniques II.ppt`, Slides 10–11):
- Total rows: $r = 20{,}000{,}000$ ($2 \times 10^7$)
- Block size: $B = 32{,}768\text{ bytes}$ ($32\text{ KB}$)
- Bits per block: $8B = 8 \times 32{,}768 = 262{,}144\text{ bits/block}$
- Blocks per single static bitmap value:
  $$\left\lceil \frac{20{,}000{,}000}{262{,}144} \right\rceil = \lceil 76.2939 \rceil \approx \mathbf{77\text{ blocks}}$$
  *(Note: Course slides round $20{,}000{,}000 / 500{,}000 = \mathbf{40}$ blocks/value assuming $B \approx 62{,}500$ bits/byte-aligned block or $62.5\text{ KB}$, or using Slide 10's exact benchmark table where `1 bitmap vector = 40 blocks`. Below we show **Course Slide 10 numbers** side-by-side with exact math so there is zero confusion!)*

Using Slide 10's block unit (`1 vector = 40 blocks`, standard RID = 8 bytes):

| Predicate Column | Distinct Value(s) | $Q_k$ (Rows) | Standard B-Tree RID I/Os | Static Bitmap Vector Count ($V_{\text{queried}}$) | Static Bitmap I/Os ($V_{\text{queried}} \times 40$) |
| :--- | :--- | ---: | ---: | :---: | ---: |
| `state_cd` | `IN ('CA', 'NY')` | $4{,}000{,}000$ | $297$ | $2$ | $2 \times 40 = \mathbf{80}$ |
| `education_cd` | `= 'G'` | $1{,}333{,}333$ | $99$ | $1$ | $1 \times 40 = \mathbf{40}$ |
| `occupation_cd` | `= 'CONSULTANT'` | $2{,}000{,}000$ | $149$ | $1$ | $1 \times 40 = \mathbf{40}$ |
| `hobby_cd` | `IN ('CHESS', 'GOLF')` | $1{,}666{,}667$ | $124$ | $2$ | $2 \times 40 = \mathbf{80}$ |
| **Index Total** | — | — | **$669$** | **$6$** | **$240$** |

*(In the slide benchmark: $bfr = 64$, so base table $b = \lceil 20{,}000{,}000 / 64 \rceil = 312{,}500$ blocks. Combined `AND` matches $Q_c = 288$ rows.)*

### Case 1: Multi-Attribute `SELECT *` Query (Course Slide 10–11)
```sql
SELECT * FROM customer
WHERE state_cd IN ('CA', 'NY')
  AND education_cd = 'G'
  AND occupation_cd = 'CONSULTANT'
  AND hobby_cd IN ('CHESS', 'GOLF');
```
1. **Dynamic Bitmap (from B-Tree RIDs):**
   $$\text{Cost} = \text{Index}(669) + \text{Base}(288) = \mathbf{957\text{ I/Os}}$$
2. **Static Bitmap:**
   - OR `'CA'` vector + `'NY'` vector $\rightarrow$ $2 \times 40 = 80$ I/Os
   - Read `'G'` vector $\rightarrow$ $40$ I/Os; bitwise AND in RAM
   - Read `'CONSULTANT'` vector $\rightarrow$ $40$ I/Os; bitwise AND in RAM
   - OR `'CHESS'` + `'GOLF'` $\rightarrow$ $2 \times 40 = 80$ I/Os; bitwise AND in RAM
   - Fetch $Q_c = 288$ base rows (worst-case 1 block/row) $\rightarrow$ $288$ I/Os
   $$\text{Cost} = 240 + 288 = \mathbf{528\text{ I/Os}}$$
   **Savings:** Index I/O dropped **$2.8\times$** ($669 \rightarrow 240$), and total query cost dropped by **$429$ I/Os**!

### Case 2: Aggregation Without Base Table (`COUNT(*)`)
```sql
SELECT COUNT(*) FROM customer
WHERE state_cd IN ('CA', 'NY')
  AND education_cd = 'G'
  AND occupation_cd = 'CONSULTANT'
  AND hobby_cd IN ('CHESS', 'GOLF');
```
- **Dynamic Bitmap Cost:** $669 + 0 = \mathbf{669\text{ I/Os}}$
- **Static Bitmap Cost:** $240 + 0 = \mathbf{240\text{ I/Os}}$ (**0 base-table I/Os!** The CPU simply executes `POPCNT` / population count on the final `AND`ed bit vector in RAM — **$1{,}302\times$ faster** than a Full Table Scan of $312{,}500$ blocks!).

### Case 3: `NOT` / Exclusion Predicate
```sql
SELECT COUNT(*) FROM customer WHERE state_cd <> 'CA';
```
- **Standard B-Tree:** Virtually unusable — `'CA'` excluded means scanning 85%+ of index entries or falling back to a Full Table Scan ($312{,}500$ blocks).
- **Static Bitmap:** Read only the `'CA'` bit vector (**40 blocks**) and execute a **bitwise `NOT` (`~`)** in RAM (masking trailing padding bits and optionally a `NULL` bitmap if `state_cd` is nullable!).
- **CRITICAL SQL `NULL` TRAP:** `state_cd <> 'CA'` in SQL does **NOT** match rows where `state_cd IS NULL`! Therefore, to answer `NOT` correctly via static bitmaps, a database must also maintain a **`NULL` bitmap** (or evaluate `(~CA_bitmap) AND (~NULL_bitmap)`).

### Case 4: Failure Mode — High-Cardinality `IN` or Range Query (`customer_id` / `zip_code`)
Suppose `zip_code` has $V_{\text{total}} = 40{,}000$ distinct values, and a query asks:
`WHERE zip_code BETWEEN '10001' AND '10500'` (say $V_{\text{queried}} = 500$ values, matching $Q = 10{,}000$ rows total).
- **Uncompressed Static Bitmap Cost:**
  - Storage: $40{,}000 \times 40 = 1{,}600{,}000$ blocks (**$5.1\times$ larger than the entire base table!**).
  - Query Read: $500 \times 40 = \mathbf{20{,}000\text{ index I/Os}}$ just to OR 500 sparse bitmaps!
- **Standard B-Tree Cost:**
  - $10{,}000 \times 8 / B \approx \mathbf{2\text{ to }3\text{ leaf I/Os}}$!
- **Lesson (Ponniah p. 482):** Static bitmaps belong on **low-cardinality (low-selectivity) columns** (especially DW dimension attributes and `FK`s from small dimensions), **not** high-cardinality unique IDs, names, or continuous measures.

---

## 5. DML & Locking Pitfalls (Why Bitmaps Fail in OLTP)

From `8- Indexing Techniques II.ppt` Slide 12 + Speaker Notes and Oracle internals:

1. **Deletes & Non-Append Inserts:**
   - Appending a row at the very end only appends `1` bit (`1` or `0`) to the end of each bit vector — cheap in batch loads.
   - Deleting a row or inserting into the *middle* shifts bit offsets unless a row-slot table reserves empty holes (leaving `'0'` tombstones across *all* $V$ bitmaps).
   - **New distinct values** (`INSERT` of a brand-new `state_cd = 'PR'`) force allocating/initializing an entire new $r$-bit vector (Ponniah p. 482).
2. **Column Updates:**
   - Changing `education_cd` from `'B'` to `'G'` on row $k$ only flips bit $k$ to `0` in `'B'`'s bitmap and `1` in `'G'`'s bitmap — relatively cheap *for single-user batch*.
3. **Concurrency / Row-Level Locking Disaster (OLTP Trap):**
   - In Oracle, bitmap indexes do **not** store one lock per row; each B-tree leaf entry covers a **segment/chunk of rows** `[Start ROWID, End ROWID, compressed bitmap]`.
   - Updating **1 single row** locks the **entire compressed bitmap segment** (hundreds or thousands of neighboring rows!). Two concurrent OLTP transactions updating different rows that happen to share the same bitmap segment will **block or deadlock** each other!

---

## 6. Real-World Engine Mapping & PostgreSQL Demo

| Engine | Implementation Details |
| :--- | :--- |
| **Oracle Database** | Native `CREATE BITMAP INDEX`. Stores `[Key Value, Start ROWID, End ROWID, BBC-compressed byte stream]` inside B-Tree leaf blocks. Supports **Bitmap Join Indexes** (pre-indexing fact rows by dimension column values!). Strictly discouraged for concurrent OLTP writes due to segment-level locking. |
| **Red Brick / Sybase IQ** | Pioneered DW bitmap engines (Slide 12 Speaker Note). Sybase IQ uses column-oriented bitmaps (High-Group / Bit-Wise indexes) to process aggregations at memory speed without scanning base rows. |
| **ClickHouse / Apache Druid / Pinot** | Use **Roaring Bitmaps** — a hybrid compressed bitmap dividing 32-bit row IDs into $2^{16}$ chunks and storing each chunk dynamically as either a sorted 16-bit array (sparse), an 8 KB bitmap (dense), or run-length intervals. |
| **PostgreSQL** | **Does NOT support `CREATE BITMAP INDEX`** (deliberately omitted because MVCC + segment locking causes massive OLTP contention and index bloat). Instead, Postgres builds **Dynamic Bitmap Scans** (`Bitmap Index Scan` $\rightarrow$ `BitmapAnd`/`BitmapOr` $\rightarrow$ `Bitmap Heap Scan`) at runtime from B-Tree/GIN indexes. |

### Runnable PostgreSQL Simulation: Bitwise `BIT(N)` Logic
Even though PostgreSQL lacks on-disk `CREATE BITMAP INDEX`, you can see the exact mechanics of static bitmap `AND`/`OR`/`NOT` and `POPCNT` in PostgreSQL using the native `BIT` data type:

```sql
DROP TABLE IF EXISTS static_bitmap_demo;
CREATE TEMP TABLE static_bitmap_demo (
    col_name  TEXT,
    col_val   TEXT,
    bitmap    BIT(16)
);

-- Insert exact 16-row bit vectors from Section 2
INSERT INTO static_bitmap_demo VALUES
('state_cd',     'CA', B'1010101010100110'),
('state_cd',     'TX', B'0100000100001000'),
('state_cd',     'NY', B'0001000001000001'),
('education_cd', 'G',  B'1010010101101010'),
('education_cd', 'B',  B'0100100010000101');

-- 1. Evaluate: WHERE (state_cd = 'CA' OR state_cd = 'NY') AND education_cd = 'G'
WITH combined AS (
    SELECT
        ((SELECT bitmap FROM static_bitmap_demo WHERE col_name='state_cd' AND col_val='CA')
       | (SELECT bitmap FROM static_bitmap_demo WHERE col_name='state_cd' AND col_val='NY'))
       & (SELECT bitmap FROM static_bitmap_demo WHERE col_name='education_cd' AND col_val='G')
       AS result_vec
)
SELECT
    result_vec,
    bit_count(result_vec) AS count_star_zero_base_io   -- PG 14+ hardware POPCNT!
FROM combined;

-- 2. Map surviving '1' bits directly to Row # (1..16)
WITH combined AS (
    SELECT
        ((SELECT bitmap FROM static_bitmap_demo WHERE col_name='state_cd' AND col_val='CA')
       & (SELECT bitmap FROM static_bitmap_demo WHERE col_name='education_cd' AND col_val='G'))
       AS result_vec
)
SELECT pos AS matching_row_num
FROM combined, generate_series(0, 15) AS g(idx)
CROSS JOIN LATERAL (SELECT idx + 1 AS pos) p
WHERE get_bit(result_vec, idx) = 1;
```


# 01. Traditional B-Tree & Hash Indexing

> **Sources:**  
> - `7- Indexing Techniques I.ppt` — Slides 4–6  
> - Paulraj Ponniah, *Data Warehousing Fundamentals* — Chapter 18, pp. 479–480 (Figure 18-8)  
> - Real-World Internals: PostgreSQL `nbtree` & `hash`, Oracle B*Tree, MySQL InnoDB B+Tree

---

## 1. Core Concept & Architectural Purpose

**Goal of Indexing (Slide 4):** Reduce the number of disk I/Os required to locate desired record(s), avoiding a full table scan (analogous to using a library card catalog rather than walking every aisle).

Traditional OLTP databases rely on two foundational index structures:

1. **B-Tree (specifically B+Tree in modern DBMSs):**
   * A **self-balancing, sorted multi-way search tree**.
   * Upper levels (Root & Branch blocks) hold routing keys and child block pointers.
   * **Leaf blocks** sit at the exact same depth, hold `(Search Key, RID)` pairs in **sorted key order**, and are linked left-to-right for fast sequential scanning.
   * Ideal for **high-selectivity columns** (Ponniah p. 479: e.g., `Customer_ID`, `City`, `Name`) and supports **both equality (`=`) and range (`<`, `>`, `BETWEEN`, `LIKE 'AB%'`, `ORDER BY`)** queries.

2. **Hash Index (Slide 6):**
   * Does **NOT** keep index values in sorted order.
   * Applies a deterministic hash function $h(\text{key})$ to jump straight to a hash bucket/table address.
   * Each index entry stores the value and its `ROWID` list (kept sorted by `ROWID` to maximize I/O order when fetching base rows).
   * Supports **only exact equality (`=`)** lookups in $O(1)$—**completely unusable** for range queries, inequalities, or sorting.

---

## 2. Physical Disk & Memory Structures (Visual Tables)

### A. Base Table on Disk (`Student`, 8 Rows, $bfr = 2$ rows/block $\implies 4$ Blocks)

| Disk Block | `RID` | `StudentID` | `Name` | `Dept` |
| :---: | :---: | :---: | :--- | :---: |
| **Block 0** | `(0,1)` | `107` | Hira | CS |
| | `(0,2)` | `101` | Ali | EE |
| **Block 1** | `(1,1)` | `104` | Danial | CS |
| | `(1,2)` | `108` | Imran | ME |
| **Block 2** | `(2,1)` | `102` | Bilal | CS |
| | `(2,2)` | `105` | Esha | EE |
| **Block 3** | `(3,1)` | `106` | Fahad | CS |
| | `(3,2)` | `103` | Sara | ME |

*(Notice: Base table rows are unordered heap blocks.)*

---

### B. B+Tree Index on `StudentID` (Sorted Hierarchy, Leaf Pointers Linked)

Suppose each index node holds up to 4 keys/entries:

```
                  [ ROOT NODE:  <= 104  |  > 104 ]
                       /                     \
                      v                       v
  [ LEAF 0: Sorted Keys 101..104 ]  --->  [ LEAF 1: Sorted Keys 105..108 ]
```

| B+Tree Block | Key (`StudentID`) | Target `RID` | Next Leaf Pointer |
| :--- | :---: | :---: | :---: |
| **Root Block** | Routing: `<= 104` $\to$ Leaf 0 \| `> 104` $\to$ Leaf 1 | — | — |
| **Leaf Block 0** | `101` $\to$ `(0,2)`, `102` $\to$ `(2,1)`, `103` $\to$ `(3,2)`, `104` $\to$ `(1,1)` | *(sorted keys)* | $\to$ **Leaf Block 1** |
| **Leaf Block 1** | `105` $\to$ `(2,2)`, `106` $\to$ `(3,1)`, `107` $\to$ `(0,1)`, `108` $\to$ `(1,2)` | *(sorted keys)* | `NULL` |

---

### C. Hash Index on `StudentID` (Unsorted Buckets via $h(k) = k \pmod 4$)

Notice that keys are **scrambled across buckets** rather than sorted by value:

| Hash Bucket | Hashing Rule | Stored Entries `(Key -> Sorted ROWIDs)` |
| :---: | :---: | :--- |
| **Bucket 0** | `ID % 4 == 0` | `104 -> (1,1)` , `108 -> (1,2)` |
| **Bucket 1** | `ID % 4 == 1` | `101 -> (0,2)` , `105 -> (2,2)` |
| **Bucket 2** | `ID % 4 == 2` | `102 -> (2,1)` , `106 -> (3,1)` |
| **Bucket 3** | `ID % 4 == 3` | `103 -> (3,2)` , `107 -> (0,1)` |

---

## 3. Exact Mathematical Formulas

Let $f$ be the **fan-out** (maximum child pointers per internal B-Tree node, typically $100\text{–}1,000$):

1. **B+Tree Height ($h$):**
   $$h = 1 + \left\lceil \log_f \left( b_i \right) \right\rceil \quad \text{where } b_i = \left\lceil \frac{r}{bfri} \right\rceil$$
   *(Note: Root + internal levels are usually cached in RAM; only leaf + base reads hit disk in steady state.)*

2. **B+Tree Cost:**
   * **Point Equality Lookup (Unique Key):**
     $$\text{Cost}_{\text{BTree,=}} = h_{\text{disk}} + 1$$
   * **Range Scan ($Q$ qualifying rows):**
     $$\text{Cost}_{\text{BTree,range}} = (h_{\text{disk}} - 1) + \left\lceil \frac{Q}{bfri} \right\rceil + \min(Q, b)$$

3. **Hash Index Cost:**
   * **Point Equality Lookup (`=`):**
     $$\text{Cost}_{\text{Hash,=}} = 1\text{ (bucket)} + \text{Overflow Blocks} + \min(Q, b)$$
   * **Range Scan (`>`, `<`, `BETWEEN`):**
     **Cannot use Hash Index!** Falls back to Full Table Scan:
     $$\text{Cost}_{\text{Hash,range}} = b$$

---

## 4. Tiny Complete Example Covering Every Case

### Setup
* $r = 100,000$ rows, $B = 4,096\text{ B}$ ($4\text{ KB}$)
* $R = 128\text{ B} \implies bfr = \lfloor 4,096 / 128 \rfloor = 32\text{ rows/block}$
* $b = \lceil 100,000 / 32 \rceil = \mathbf{3,125\text{ base blocks}}$
* $R_i = 16\text{ B} \implies bfri = \lfloor 4,096 / 16 \rfloor = 256\text{ entries/block}$
* $b_i = \lceil 100,000 / 256 \rceil = \mathbf{391\text{ leaf blocks}}$
* Fan-out $f = 200 \implies$ Root ($1$ block) + Branch ($2$ blocks) + Leaf ($391$ blocks) $\implies$ **Height $h = 3$** (Root & Branch cached in RAM $\implies h_{\text{disk}} = 1$ leaf read, or $3$ cold I/Os).

### Case 1: Unique Point Query (`WHERE StudentID = 50420`)
* **Full Table Scan:** $3,125$ I/Os.
* **B+Tree (Cold Disk):** $3\text{ tree levels} + 1\text{ base block} = \mathbf{4\text{ I/Os}}$ *(1 leaf + 1 base = **2 I/Os** when upper levels are cached)*.
* **Hash Index (No Overflow):** $1\text{ bucket read} + 1\text{ base block} = \mathbf{2\text{ I/Os}}$ *(wins slightly on cold tree lookups!)*.

### Case 2: Range Query (`WHERE StudentID BETWEEN 50001 AND 50256` $\implies Q = 256$ rows)
* **B+Tree:**
  * Seek to `50001` (2 upper levels if cold) + scan $\lceil 256 / 256 \rceil = 1$ leaf block + fetch $256$ base blocks (assuming unclustered).
  * Total: $3 + 256 = \mathbf{259\text{ I/Os}}$ (vs. $3,125$ FTS).
* **Hash Index:**
  * Keys `50001..50256` are hashed across **every single bucket**; hash index cannot iterate ranges!
  * Falls back to Full Table Scan = **$\mathbf{3,125\text{ I/Os}}$**!

### Case 3: Low-Selectivity Column (`WHERE Gender = 'F'` $\implies S = 50\%, Q = 50,000$)
* **B+Tree:**
  * Leaf scan: $\lceil 50,000 / 256 \rceil = 196$ leaf blocks.
  * Base table: $50,000 > 3,125 \implies$ reads **all $3,125$ base blocks**.
  * Total = $196 + 3,125 = \mathbf{3,321\text{ I/Os}}$ (**Worse than Full Table Scan!**).
* **Hash Index:**
  * Bucket `'F'` overflows across $\approx 196$ overflow blocks, then reads all $3,125$ base blocks $\implies \mathbf{3,321\text{ I/Os}}$ (**Worse than Full Table Scan!**).

---

## 5. Critical Pitfalls & Textbook Rules (Ponniah pp. 479–480)

1. **Low-Selectivity Failure:** Ponniah warns explicitly that B-Trees fail when a column has few unique values, because leaf keys point to long chains of scattered base rows.
2. **Hash Bucket Overflow & Resizing:** If hash buckets become overloaded (skewed data or table growth), overflow chains degrade $O(1)$ lookup into linear scans, requiring expensive hash table rehashing.
3. **Why Hash Indexes Are Rare in General OLTP:** Because B-Trees handle both `=` and `<, >, BETWEEN, ORDER BY` with only $\sim 2\text{–}3$ extra cached pointer dereferences, most engines default to B+Trees.

---

## 6. Real-World Engine Internals & Runnable PostgreSQL Verification

* **PostgreSQL `nbtree`:** Uses the **Lehman-Yao B-Tree** algorithm (adds right-sibling links and high keys so concurrent readers never block writers). PostgreSQL 13+ added **B-Tree deduplication**, compressing repeated keys into posted TID lists (fixing much of the bloat on low-cardinality B-Trees).
* **PostgreSQL `hash` Index:** Prior to PostgreSQL 10, hash indexes were not WAL-logged (unsafe on crash). PostgreSQL 10+ made them crash-safe and smaller than B-Trees for huge strings (e.g., URLs/UUIDs), storing **only the 4-byte hash code + TID** in the bucket! Still supports **only `=`**.

```sql
DROP TABLE IF EXISTS btree_hash_demo;

CREATE TABLE btree_hash_demo (
    id INT,
    code_btree TEXT,
    code_hash TEXT,
    padding CHAR(100) DEFAULT 'x'
);

INSERT INTO btree_hash_demo (id, code_btree, code_hash)
SELECT i, 'KEY_' || LPAD(i::text, 7, '0'), 'KEY_' || LPAD(i::text, 7, '0')
FROM generate_series(1, 100000) AS i;

CREATE INDEX idx_demo_btree ON btree_hash_demo USING btree (code_btree);
CREATE INDEX idx_demo_hash  ON btree_hash_demo USING hash  (code_hash);
VACUUM ANALYZE btree_hash_demo;

-- 1. Equality lookup: BOTH B-Tree and Hash work cleanly
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM btree_hash_demo WHERE code_btree = 'KEY_0050000';
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM btree_hash_demo WHERE code_hash  = 'KEY_0050000';

-- 2. Range lookup: B-Tree uses Index Scan; Hash CANNOT be used (falls back to Seq Scan!)
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM btree_hash_demo WHERE code_btree BETWEEN 'KEY_0050000' AND 'KEY_0050100';
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM btree_hash_demo WHERE code_hash  BETWEEN 'KEY_0050000' AND 'KEY_0050100';
```


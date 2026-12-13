# Data Warehouse Indexing Techniques — Complete Mastery Library

> **Course:** Data Warehousing & Business Intelligence (DWBI)  
> **Primary Sources:**  
> - `7- Indexing Techniques I.ppt` (Slides 1–42 + Speaker Notes)  
> - `8- Indexing Techniques II.ppt` (Slides 1–29 + Speaker Notes)  
> - `Indexing_PracticeProblem1_Sol.pdf`, `2`, and `3`  
> - Paulraj Ponniah, *Data Warehousing Fundamentals* (Chapter 10: pp. 243–245; Chapter 18: pp. 477–483)  
> - Real-World Engine Internals (PostgreSQL, Oracle, Teradata, MySQL, ClickHouse, Snowflake)

---

## 1. Library Navigation

| File | Technique | Primary Focus & Key Cases |
| :--- | :--- | :--- |
| [01_BTree_and_Hash_Indexing.md](file:///c:/Users/hp/Downloads/DWBI%20chapter/Indexing_Techniques_Notes/01_BTree_and_Hash_Indexing.md) | **B-Tree & Hash Indexing** | Balanced tree traversal vs. O(1) hash buckets; equality vs. range queries; sorted vs. unsorted keys |
| [02_Teradata_Primary_and_Secondary_Indexing.md](file:///c:/Users/hp/Downloads/DWBI%20chapter/Indexing_Techniques_Notes/02_Teradata_Primary_and_Secondary_Indexing.md) | **Teradata UPI, NUPI, USI, NUSI** | Hash-based AMP/VAMP architecture; 1-VAMP vs. 2-VAMP vs. All-VAMP parallel scans; `tx` & `order_header` cases |
| [03_Single_Index_and_BreakEven_Analysis.md](file:///c:/Users/hp/Downloads/DWBI%20chapter/Indexing_Techniques_Notes/03_Single_Index_and_BreakEven_Analysis.md) | **Single Index vs. Full Table Scan** | Cardenas/Yao break-even math ($S < 2\%$); $Q \le b$ win vs. $Q > b$ failure trap; row width sensitivity |
| [04_Combining_Multiple_Indexes.md](file:///c:/Users/hp/Downloads/DWBI%20chapter/Indexing_Techniques_Notes/04_Combining_Multiple_Indexes.md) | **Combining Multiple Indexes** | RID List ANDing / ORing; `SELECT *` vs. `COUNT(*)` (0 base I/O); independence trap; $Q_c > b$ failure |
| [05_Dynamic_Bitmap_Indexing.md](file:///c:/Users/hp/Downloads/DWBI%20chapter/Indexing_Techniques_Notes/05_Dynamic_Bitmap_Indexing.md) | **Dynamic Bitmap Indexing** | Runtime $(n-1)$ hashed bitmaps in RAM; hash synonyms & false positives; `COUNT(*)` must recheck base; PG `TIDBitmap` |
| [06_Static_Bitmap_Indexing.md](file:///c:/Users/hp/Downloads/DWBI%20chapter/Indexing_Techniques_Notes/06_Static_Bitmap_Indexing.md) | **Static Bitmap Indexing** | On-disk bit vectors; $64$-value & $1.6\%$ break-even; `IN`/`OR` bitwise ops; DML locks; Oracle BBC & Roaring Bitmaps |
| [07_Composite_Indexing.md](file:///c:/Users/hp/Downloads/DWBI%20chapter/Indexing_Techniques_Notes/07_Composite_Indexing.md) | **Composite Indexing** | Lexicographical order; Full vs. Leading-Prefix vs. Skipped-Leading-Column; `IN` Cartesian combinations; PG 18 Skip Scan |
| [08_Covered_Indexing.md](file:///c:/Users/hp/Downloads/DWBI%20chapter/Indexing_Techniques_Notes/08_Covered_Indexing.md) | **Covered Indexing** | Index-only reads (`INCLUDE`); Selective Seek vs. Thin Full Scan vs. Direct Joins; width bloat; PG Visibility Map |
| [09_Clustered_Indexing.md](file:///c:/Users/hp/Downloads/DWBI%20chapter/Indexing_Techniques_Notes/09_Clustered_Indexing.md) | **Clustered Indexing** | Physical disk sort order ($\lceil Q / bfr \rceil$); Enforced (IOT/InnoDB) vs. Opportunistic (PG `CLUSTER`); clustering decay |
| [10_Partial_Indexing.md](file:///c:/Users/hp/Downloads/DWBI%20chapter/Indexing_Techniques_Notes/10_Partial_Indexing.md) | **Partial Indexing** | Filtered subset indexing (`WHERE` predicate); NULL exclusion; selective value indexing; unique partial constraints |

---

## 2. Universal Notation & Rounding Rules

Every I/O calculation in this course adheres strictly to the following definitions:

| Symbol | Meaning | Exact Formula / Rule |
| :---: | :--- | :--- |
| **$r$** | Total rows (records) in base table | Given in problem |
| **$B$** | Physical disk block size (bytes) | $1\text{ KB} = 1,024\text{ bytes}$ (e.g., $16\text{ KB} = 16,384\text{ B}$) |
| **$R$** | Base table row width (bytes) | Given in problem |
| **$R_i$** | Index entry width (bytes) | Key value + RID pointer (or composite width) |
| **$K$** | Available RAM memory buffer (blocks) | Given in problem |
| **$bfr$** | Base table blocking factor (rows/block) | $\lfloor B / R \rfloor$ — **ALWAYS FLOOR** |
| **$bfri$** | Index blocking factor (entries/block) | $\lfloor B / R_i \rfloor$ — **ALWAYS FLOOR** |
| **$b$** | Total blocks in base table | $\lceil r / bfr \rceil$ — **ALWAYS CEILING** |
| **$b_i$** | Total blocks in one full index | $\lceil r / bfri \rceil$ — **ALWAYS CEILING** |
| **$S$** | Single predicate selectivity (fraction) | Fraction of rows matching predicate ($0 \le S \le 1$) |
| **$S_c$** | Combined selectivity (fraction) | $S_1 \times S_2 \times \dots \times S_m$ *(assumes independence)* |
| **$Q$** | Qualifying rows | $S \times r$ (or $Q_c = S_c \times r$) |

> **Critical Rounding Rule:**
> - **Capacities (`bfr`, `bfri`):** Always **FLOOR** ($\lfloor \dots \rfloor$). A partial row cannot straddle a block boundary in the standard model.
> - **Block Counts (`b`, `b_i`, I/O costs):** Always **CEILING** ($\lceil \dots \rceil$). Even if 1 entry sits in a block, the disk controller must read the entire block.

---

## 3. Master Technique Comparison Matrix

| Technique | Stored on Disk | Base Table Order | False Positives? | `COUNT(*)` Base I/Os | Sweet Spot / Ideal Case | Primary Weakness |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| **Full Table Scan** | Base heap only | Unordered | No | $b$ | Low selectivity ($S \gg 2\%$) | Reads entire table every time |
| **Single B-Tree Index** | 1 B-Tree | Unordered | No | $\mathbf{0}$ *(if single col)* | Ultra-high selectivity ($S < 1\text{–}2\%$) | Fails on DW selectivity ($> 2\%$) |
| **Combining Indexes** | Multiple B-Trees | Unordered | No | $\mathbf{0}$ | Ad-hoc multi-predicate `AND` queries | High CPU/RAM RID list sorting |
| **Dynamic Bitmap** | Standard B-Trees | Unordered | **Yes** | **$Q_c$ (NOT 0!)** | Multi-predicate `AND`, tight RAM | Must always recheck base rows |
| **Static Bitmap** | Bit vectors / value | Unordered | No | $\mathbf{0}$ | Low cardinality ($\le 64$ raw / thousands compressed) | Severe DML/insert locking cost |
| **Composite Index** | Multi-col B-Tree | Unordered | No | $\mathbf{0}$ *(if cols in key)* | Known queries matching **leading prefix** | Fails if leading column skipped; $n!$ permutations |
| **Covered Index** | Key + `INCLUDE` cols | Unordered | No | $\mathbf{0}$ *(for any covered query!)* | Thin subset of hot columns on wide table | Index width bloat ($R_{i,\text{cov}} \uparrow$); update cost |
| **Clustered Index** | Index + sorted data | **Physically Sorted** | No | $0$ *(if col in key)* | Dominant range / single-key access path | Only **1** per table; reorg/decay cost |
| **Partial Index** | Filtered B-Tree | Unordered | No | $\mathbf{0}$ *(if covered by filter)* | Skewed data; queries targeting rare subset | Ignored if query omits `WHERE` filter |

---

## 4. Textbook Architecture Rules (Paulraj Ponniah, Ch. 10 & Ch. 18)

### A. General Warehouse Indexing Principles (pp. 477–483)
1. **Indexes vs. Table Size:** The maximum sustainable number of indexes varies **inversely** with table size. Huge fact tables cannot support dozens of indexes.
2. **ETL Loading Strategy:** Creating index entries row-by-row during bulk loads severely degrades ETL throughput. **Best Practice:** Drop non-unique indexes before bulk loads, load the data sequentially, and rebuild indexes afterward in batch.
3. **Staged Approach:** Do not guess every index up front. Launch with PK/FK indexes, collect query/optimizer statistics, identify slow-running queries, and add specialized indexes iteratively.

### B. Fact Table vs. Dimension Table Indexing (pp. 482–483)
* **Fact Tables:**
  * Build a concatenated B-Tree index on the **full composite primary key** (concatenation of dimension FKs), placing the most frequently queried dimension keys in the **high-order (leading)** positions.
  * Individually index foreign keys (or subsets) if the DBMS supports multi-index combination or **STARindex** (Ch. 10, p. 244: specialized index on one or more fact FKs accelerating parallel **STARjoin**).
  * Consider B-Tree indexing metric columns (e.g., `sales_dollars`) *only* if queries frequently filter by numeric ranges.
  * **Ponniah's Rule on Bitmaps:** Standard bitmapped indexes generally do *not* apply directly to raw fact columns because fact keys/metrics are high-cardinality (though Oracle *Bitmap Join Indexes* bridge low-cardinality dimension attributes onto fact ROWIDs).
* **Dimension Tables:**
  * Unique B-Tree index on the single-column surrogate primary key.
  * **Bitmapped indexes** on low-cardinality filtering attributes (`gender`, `color`, `region`, `status`).
  * **Composite B-Tree indexes** on attributes queried together along drill-down hierarchies (higher hierarchy level placed first, e.g., `(Year, Quarter, Month)`).

---

## 5. Modern Analytical Data Warehouses (Real-World Evolution)

While traditional row-store warehouses (Oracle, DB2, Teradata, PostgreSQL) rely heavily on the B-Tree, Hash, and Bitmap mechanisms detailed in this library, modern **columnar cloud warehouses** (Snowflake, ClickHouse, DuckDB, BigQuery, Redshift) shift the architecture:

1. **Columnar Storage Eliminates Unqueried Column I/O:** Reading `AVG(salary)` reads *only* the `salary` column file—acting inherently like an automatic covered index for every column subset.
2. **Zone Maps / Min-Max Pruning (Snowflake, Parquet, ORC, Postgres BRIN):** Every micro-partition/block stores `MIN(col)` and `MAX(col)` in metadata. Any block whose min-max range falls outside the `WHERE` filter is **skipped completely with 0 data I/O**.
3. **Sparse Primary Indexes (ClickHouse):** Stores just **1 index mark per granule** (default $8,192$ rows), fitting the entire primary index in RAM and binary-searching directly to target granules, backed by data-skipping indexes (`minmax`, `set`, `bloom_filter`).
4. **Roaring Bitmaps:** Replaced flat BBC/RLE static bitmaps in modern OLAP engines (ClickHouse, Druid, Pinot, Lucene) by dynamically mixing sorted array containers, dense bitsets, and run-length containers across 16-bit chunks.


# 02. Teradata Primary & Secondary Indexing (`UPI`, `NUPI`, `USI`, `NUSI`)

> **Sources:**  
> - `7- Indexing Techniques I.ppt` — Slides 7–22  
> - Real-World Internals: Teradata MPP Architecture (AMPs / VAMPs, RowHash, Subtables)

---

## 1. Core Concept: Hash-Based MPP vs. Page-Based OLTP

Unlike OLTP databases (PostgreSQL, Oracle, MySQL) that use a page-based heap + separate B-Tree primary key index, **Teradata** is an MPP (Massively Parallel Processing) shared-nothing warehouse using a **hash-based file system**:

* Data is distributed across parallel processing units called **VAMPs** (*Virtual Access Module Processors*, commonly called **AMPs**).
* **Primary Index (PI)** is **NOT** a separate index structure on disk—it is the **physical partitioning rule** that hashes a row to its owning VAMP and sorts it within that VAMP's data blocks.
* **Result (Slide 12):** The Primary Index is **free**—zero extra storage cost, zero index build overhead!

---

## 2. The Four Teradata Index Types & Physical Layout

Imagine a 4-VAMP cluster (`VAMP 0` to `VAMP 3`) storing an `Order_Header` table:
* **Base Table PI:** `customer_id` (**NUPI** — Non-Unique Primary Index).
* **NUSI:** `order_status` (Non-Unique Secondary Index — **VAMP-local**).
* **USI:** `order_id` (Unique Secondary Index — **Globally hash-partitioned**).

Suppose the hash function is $\text{VAMP} = \text{Hash}(\text{key}) \pmod 4$:

### A. Base Table Rows Distributed by Primary Index (`customer_id`)

| Base Row | `order_id` | `customer_id` *(PI)* | `order_status` | $\text{Hash}(\text{cust\_id}) \pmod 4$ | Stored On |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **Row A** | `501` | `10` | `'OPEN'` | `10 % 4 = 2` | **VAMP 2** (`RID_2A`) |
| **Row B** | `502` | `10` | `'CLOSED'` | `10 % 4 = 2` | **VAMP 2** (`RID_2B`) |
| **Row C** | `503` | `12` | `'OPEN'` | `12 % 4 = 0` | **VAMP 0** (`RID_0A`) |
| **Row D** | `504` | `13` | `'OPEN'` | `13 % 4 = 1` | **VAMP 1** (`RID_1A`) |

*(Notice: Both orders for `customer_id = 10` sit together on **VAMP 2**!)*

---

### B. Secondary Index Subtables Across the 4 VAMPs (Not Free — Up to 32 per Table)

Look closely at the **architectural difference** between **NUSI** and **USI** inside the hidden subtables on each VAMP:

| VAMP | Base Table Rows (`PI = customer_id`) | **NUSI Subtable** (`order_status`) — *Co-Located!* | **USI Subtable** (`order_id`) — *Hashed by `order_id`!* |
| :---: | :--- | :--- | :--- |
| **VAMP 0** | `Row C (cust=12, ord=503, OPEN)` | `'OPEN' -> [RID_0A]` | *(none: none hash to 0)* |
| **VAMP 1** | `Row D (cust=13, ord=504, OPEN)` | `'OPEN' -> [RID_1A]` | **`501 -> VAMP 2 (RID_2A)`** *(since `501 % 4 = 1`)* |
| **VAMP 2** | `Row A (cust=10, ord=501, OPEN)`<br>`Row B (cust=10, ord=502, CLOSED)` | `'OPEN' -> [RID_2A]`<br>`'CLOSED' -> [RID_2B]` | **`502 -> VAMP 2 (RID_2B)`** *(since `502 % 4 = 2`)* |
| **VAMP 3** | *(empty)* | *(empty)* | **`503 -> VAMP 0 (RID_0A)`**<br>**`504 -> VAMP 1 (RID_1A)`** |

---

## 3. All Cases & Access Mechanics

### Case 1: UPI (Unique Primary Index) — *1-VAMP, 1-I/O*
* **Query:** `WHERE tx_id = 9001` (when `tx_id` is UPI).
* **Execution:** Hash `9001` $\to$ immediately knows the exact VAMP and exact data block.
* **Cost:** **1 VAMP operation**, **1 I/O**, **0 spool space**, automatic uniqueness check.

### Case 2: NUPI (Non-Unique Primary Index) — *1-VAMP, 1+ I/O*
* **Query:** `WHERE customer_id = 10`.
* **Execution:** Hash `10` $\to$ routes directly to **VAMP 2**. Both `Row A` and `Row B` sit together on VAMP 2.
* **Cost:** **1 VAMP operation**, **1 I/O** (if all rows for that NUPI value fit in 1 block), **0 spool space**.
* **Selection Criteria (Slide 8):**
  1. Common join and retrieval key.
  2. Evenly distributes rows across all VAMPs (avoids skew).
  3. **Less than $10,000$ rows per PI value** when NUPI.

### Case 3: The `tx` Table Trick Question (Slides 9–10)
```sql
CREATE TABLE tx (
    tx_id DECIMAL(15,0) NOT NULL,
    account_id DECIMAL(10,0) NOT NULL,
    tx_amt DECIMAL(15,2) NOT NULL,
    tx_dt DATE NOT NULL,
    tx_cd CHAR(2) NOT NULL
) PRIMARY INDEX (???);
```
* **Answer: "It depends."**
  * **Choose `account_id` (NUPI)** if almost all joins/retrievals come through `account_id` *and* accounts have balanced transaction counts.
  * **Choose `tx_id` (UPI)** if data is **"lumpy" (skewed)**—for example, institutional accounts with $10,000+$ transactions would flood one VAMP ("hot AMP"), hurting parallel balance and overflowing blocks.

### Case 4: NUSI (Non-Unique Secondary Index) — *All-VAMP Parallel, Local Subtable*
* **Query:** `WHERE order_status = 'CLOSED'`.
* **Why NUSI is VAMP-local:** If NUSI were hashed globally by `'CLOSED'`, one VAMP would get 100% of all `'CLOSED'` index entries (extreme skew!). Instead, every VAMP stores a **compressed ROWID subtable** only for rows living on *that same VAMP*:
  * Index value stored **once**, followed by sorted base `ROWID`s (allocates overflow subtable blocks if ROWID list exceeds **64 KB** — Slide 15).
* **Execution:** Broadcasts to **All VAMPs in parallel**. Each VAMP scans its local NUSI subtable, builds a `ROWID` spool, and fetches base rows on **the same VAMP** (1-VAMP operation per matching row).
* **When to build NUSI (Slide 17):** Only when selectivity is **very high** (qualifying rows $<$ base table blocks, plus accounting for subtable read + ROWID spool build). Because Teradata's parallel full table scan is extremely fast, NUSI is built far less often than secondary indexes in OLTP engines.

### Case 5: USI (Unique Secondary Index) — *2-VAMP Operation & Join Co-Location*
* **Query:** `WHERE order_id = 501`.
* **Execution (Slide 18 — Two-VAMP Operation):**
  1. **1st I/O (VAMP 1):** Hash `501` $\to$ VAMP 1 reads USI subtable entry `501 -> VAMP 2 (RID_2A)`.
  2. **2nd I/O (VAMP 2):** VAMP 1 messages VAMP 2 $\to$ VAMP 2 fetches `Row A`.
* **The `order_header` $\bowtie$ `order_detail` Co-Location Trick (Slides 20–22):**
  * `order_header` has `PI(customer_id)` and **`USI(order_id)`**.
  * `order_detail` has `PI(order_id)`.
  * Query joins `order_header.order_id = order_detail.order_id` filtered on `'GREEN' 'SOCKS'`.
  * **Why the USI wins:** Because the USI subtable on `order_header` is **hash-partitioned on `order_id`**, it is **physically co-located on the exact same VAMPs** as `order_detail`! This avoids duplicating the intermediate `order_detail * product` spool across every VAMP!

---

## 4. Summary Comparison Table

| Index Type | Storage Cost | Distribution Rule | VAMPs Used (Point Lookup) | I/Os (Point Lookup) | Uniqueness Enforced? |
| :--- | :---: | :--- | :---: | :---: | :---: |
| **UPI** | **Free** (0 extra) | Hash(PI) | **1 VAMP** | **1 I/O** | Yes |
| **NUPI** | **Free** (0 extra) | Hash(PI) | **1 VAMP** | **1 I/O** *(if fits in 1 block)* | No |
| **USI** | Subtable cost | Hash(USI) | **2 VAMPs** | **2 I/Os** (1st USI, 2nd Base) | Yes |
| **NUSI** | Subtable cost | Co-located with Base | **All VAMPs** (broadcast) | Subtable + Spool + Local Base | No |

---

## 5. Real-World Note: Teradata vs. PostgreSQL / Modern MPP

* **Teradata:** Native hash-based primary storage (`RowHash` + `Uniqueness Value` = 64-bit `RowID`).
* **PostgreSQL (Single-Node):** Uses page-based heap storage rather than hash-distributed AMPs, so `PRIMARY KEY` creates a **separate B-Tree index** (not free!).
* **PostgreSQL Distributed (Citus) / Greenplum / Snowflake / Redshift:** Replicate Teradata's `PI` concept via **`DISTRIBUTED BY (col)`** (Greenplum/Citus) or **`DISTKEY`** (Redshift), where choosing a skewed distribution key creates the exact same "lumpy" hot-node problem shown in the `tx` table trick question!


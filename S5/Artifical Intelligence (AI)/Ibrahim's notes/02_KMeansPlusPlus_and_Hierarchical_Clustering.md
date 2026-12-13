# Topic 2: K-Means++ & Hierarchical Clustering

> **Source Slides Covered:** [Lec 29_30 Clustering Algo_Fall2026.pdf](Lec%2029_30%20Clustering%20Algo_Fall2026.pdf) — **Slides 55 to 91**  
> **Goal:** Master **K-Means++** (smart centroid initialization) and **Hierarchical Clustering** (agglomerative vs. divisive, linkages, dendrograms, lifetimes, weaknesses, and BIRCH/ROCK/CHAMELEON) from **first principles** with complete worked examples and visuals.

---

# Part I: K-Means++ *(Slides 55–70)*

## 1. The Problem K-Means++ Solves *(Slide 55)*

Standard K-Means has one huge Achilles' heel: **it drops its starting centroids completely blindfolded.**

Imagine opening **3 coffee shops** in a city with **3 separated neighborhoods** (West, East, and North). If you pick 3 random locations blindfolded:
- Two coffee shops might accidentally land in **West**, leaving **East** and **North** to fight over a single shop!
- Standard K-Means gets trapped in that awkward arrangement (a **local optimum**), giving poor clusters and a much higher SSE.

**K-Means++ fixes ONLY how you pick the initial centroids — and then runs regular K-Means as usual.**

![Standard K-Means random initialization vs K-Means++ smart spreading](assets/kmeanspp_vs_random_intuition.png)

> **Core Idea in One Sentence:** Pick your first centroid randomly, and then make every *next* centroid **far more likely to be picked from regions that are still far away** from all existing centroids!

---

## 2. How K-Means++ Picks Starting Centroids *(Slides 56–60)*

Suppose we want $K$ clusters:

1. **Pick $c_1$:** Choose the 1st centroid **uniformly at random** from the data points.
2. **Measure distance to nearest existing centroid:** For every data point $x$, find its distance $D(x)$ to the **closest** centroid you have already chosen, and square it to get $D(x)^2$.
   - *Think:* "How neglected is this point right now? If a coffee shop is already right next door, $D(x)^2 \approx 0$. If it lives miles away in an empty neighborhood, $D(x)^2$ is huge!"
3. **Spin a weighted raffle wheel:** Pick the next centroid randomly, where each point's chance of winning is proportional to $D(x)^2$:
   $$P(x) = \frac{D(x)^2}{\sum_{\text{all } y} D(y)^2}$$
4. **Repeat Steps 2–3** until all $K$ initial centroids ($c_1, c_2, \dots, c_K$) are chosen.
5. **Run regular K-Means:** Assign each point to its closest centroid, update centroids to cluster means, and repeat until nothing changes.

![Slide 57: K-Means++ selecting 4 well-spread centroids one by one](assets/slide57_kmeanspp_spread.png)
*Notice how each new red dot automatically lands in a completely untouched cluster! (Extracted from Slide 57)*

### Why square $D(x)$ and why use probability instead of always picking the max?
- **Why square $D(x)$?** Squaring exaggerates far distances: a point **3×** farther away gets **9×** the probability, pushing seeds strongly toward unexplored clusters. *(Note: Slide 56 informally summarizes "proportional to distance", while the exact worked K-Means++ formula on Slide 60 uses $D(x)^2 / \sum D(x)^2$.)*
- **Why a random weighted draw instead of deterministically picking the farthest point?** If there is one stray outlier far in the corner, always picking the absolute farthest point would lock onto outliers. A weighted raffle gives faraway *crowds* high total probability while avoiding rigid outlier traps!

---

## 3. Complete Worked Example: K-Means++ with $k = 3$ *(Slides 58–70)*

*(In Step 3, real K-Means++ draws randomly using cumulative probabilities. On Slide 60, the worked example deterministically picks the highest-probability point at each step so every student gets the exact same reproducible trace.)*

**Dataset (7 points) & Euclidean Distance** $d(p, q) = \sqrt{(q_1 - p_1)^2 + (q_2 - p_2)^2}$:

| Point | $P1$ | $P2$ | $P3$ | $P4$ | $P5$ | $P6$ | $P7$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$(x, y)$** | $(1, 1)$ | $(1.5, 2)$ | $(3, 4)$ | $(5, 7)$ | $(3.5, 5)$ | $(4.5, 5)$ | $(3.5, 4.5)$ |

### Step 1: First Centroid *(Slide 61)*
Given starting centroid: **$c_1 = P1 = (1, 1)$**.

### Step 2: Pick $c_2$ using $D(x)^2$ from $c_1$ *(Slides 62–63)*
Compute squared distance $D^2 = (x - 1)^2 + (y - 1)^2$ for every point, sum them ($\sum D^2 = 135.25$), and divide each by $135.25$:

| Point | $(x, y)$ | $d$ to $c_1$ | $D^2$ | $\text{Prob} = D^2 / 135.25$ | Cumulative Prob |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | $(1, 1)$ | 0.000 | 0.00 | 0.000 *(0.0%)* | 0.000 |
| **P2** | $(1.5, 2)$ | 1.118 | 1.25 | 0.009 *(0.9%)* | 0.009 |
| **P3** | $(3, 4)$ | 3.606 | 13.00 | 0.096 *(9.6%)* | 0.105 |
| **P4** | $(5, 7)$ | 7.211 | **52.00** | **0.384 *(38.4%)*** | 0.490 |
| **P5** | $(3.5, 5)$ | 4.717 | 22.25 | 0.165 *(16.5%)* | 0.654 |
| **P6** | $(4.5, 5)$ | 5.315 | 28.25 | 0.209 *(20.9%)* | 0.863 |
| **P7** | $(3.5, 4.5)$ | 4.301 | 18.50 | 0.137 *(13.7%)* | 1.000 |
| **Total** | | | **135.25** | **1.000** | |

- Highest probability belongs to **P4 (38.4%)** $\implies$ **$c_2 = P4 = (5, 7)$**. *(Notice any random number $u \in (0.105, 0.490]$ selects P4!)*

![Slide 63: Selection probabilities and scatter plot choosing c2 = P4](assets/slide63_kmeanspp_choose_c2.png)

### Step 3: Pick $c_3$ using $\min D(x)^2$ to $\{c_1, c_2\}$ *(Slides 64–65)*

> **Crucial Exam Rule:** Now we have **two** centroids ($c_1$ and $c_2$). For every point, compute $D^2$ to $c_1$ AND $D^2$ to $c_2$, then keep **only the smaller one** ($\min D^2$)! Why? Because a point next to $c_2$ (like $P4$) is already well-served!

| Point | $D^2$ to $c_1=(1,1)$ | $D^2$ to $c_2=(5,7)$ | $\min D^2$ | $\text{Prob} = \min D^2 / 33.25$ | Cumulative Prob |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **P1** | 0.00 | 52.00 | 0.00 | 0.000 *(0.0%)* | 0.000 |
| **P2** | 1.25 | 37.25 | 1.25 | 0.038 *(3.8%)* | 0.038 |
| **P3** | 13.00 | 13.00 | **13.00** | **0.391 *(39.1%)*** | 0.429 |
| **P4** | 52.00 | 0.00 | 0.00 | 0.000 *(0.0%)* | 0.429 |
| **P5** | 22.25 | 6.25 | 6.25 | 0.188 *(18.8%)* | 0.617 |
| **P6** | 28.25 | 4.25 | 4.25 | 0.128 *(12.8%)* | 0.744 |
| **P7** | 18.50 | 8.50 | 8.50 | 0.256 *(25.6%)* | 1.000 |
| **Total** | | | **33.25** | **1.000** | |

- Highest probability belongs to **P3 (39.1%)** $\implies$ **$c_3 = P3 = (3, 4)$**.  
- Look at our 3 smart starting centroids: **$c_1 = (1, 1)$** *(bottom-left)*, **$c_2 = (5, 7)$** *(top-right)*, **$c_3 = (3, 4)$** *(middle)*!

![Slide 65: Selection probabilities and scatter plot choosing c3 = P3](assets/slide65_kmeanspp_choose_c3.png)

### Step 4: Run Regular K-Means Until Convergence *(Slides 66–69)*

- **Iteration 1 (assign to nearest of $c_1=(1,1),\; c_2=(5,7),\; c_3=(3,4)$):**
  - $P1, P2$ are closest to $c_1$ $\implies$ $C_1 = \{P1, P2\}$
  - $P4$ is closest to $c_2$ $\implies$ $C_2 = \{P4\}$
  - $P3, P5, P6, P7$ are closest to $c_3$ $\implies$ $C_3 = \{P3, P5, P6, P7\}$
- **Update Centroids:**
  - $c_1 = \left(\dfrac{1+1.5}{2},\; \dfrac{1+2}{2}\right) = \mathbf{(1.25,\; 1.5)}$
  - $c_2 = \mathbf{(5,\; 7)}$ *(single point, doesn't move)*
  - $c_3 = \left(\dfrac{3+3.5+4.5+3.5}{4},\; \dfrac{4+5+5+4.5}{4}\right) = \mathbf{(3.625,\; 4.625)}$
- **Iteration 2 (recheck distances):**
  - Every point stays in its exact same cluster! **Converged in just 2 assignment passes!**
- **Final SSE Check:**
  - $\text{SSE}_{C_1} = (1-1.25)^2+(1-1.5)^2 + (1.5-1.25)^2+(2-1.5)^2 = 0.3125 + 0.3125 = \mathbf{0.625}$
  - $\text{SSE}_{C_2} = \mathbf{0.000}$
  - $\text{SSE}_{C_3} = (3-3.625)^2+(4-4.625)^2 + (3.5-3.625)^2+(5-4.625)^2 + (4.5-3.625)^2+(5-4.625)^2 + (3.5-3.625)^2+(4.5-4.625)^2 = 0.78125 + 0.15625 + 0.90625 + 0.03125 = \mathbf{1.875}$
  - **Total SSE** $= 0.625 + 0 + 1.875 = \mathbf{2.5}$

![Slide 69: Final K-Means++ clusters and Total SSE = 2.5](assets/slide69_kmeanspp_final.png)

### Key Takeaways from Slide 70
1. **Spreads seeds across the map:** $P4$ won $c_2$ because it was farthest from $c_1$, and $P3$ won $c_3$ because it sat farthest from *both* $c_1$ and $c_2$.
2. **Normally a random raffle:** Only the probabilities are fixed — e.g., drawing $u = 0.70$ in Step 2 would pick $P6$ instead of $P4$.
3. **Fast convergence:** Good seeds typically make K-Means converge in very few iterations with low SSE.

---

# Part II: Hierarchical Clustering *(Slides 71–91)*

## 4. Why Build a Family Tree Instead of Flat Groups? *(Slides 71–74)*

With K-Means, you must lock in a number $K$ upfront. But imagine organizing **all species of animals** on Earth:
- Want 2 groups? *Warm-blooded vs. Cold-blooded.*
- Want 5 groups? *Mammals, Birds, Reptiles, Amphibians, Fish.*
- Want 100 groups? *Lions, Tigers, Wolves, ...*

**Hierarchical Clustering** solves this by grouping data **sequentially** into a **nested tree of clusters** — so you **do NOT need to know $K$ in advance!** You build the entire tree once, and later slice it at whatever zoom level you like.

### Two Ways to Build the Tree
1. **Agglomerative ("Bottom-Up" — most common):**
   - Start with every single object in its **own atomic cluster** ($N$ clusters).
   - Repeatedly **merge the two closest clusters** until everything merges into 1 giant cluster.
2. **Divisive ("Top-Down"):**
   - Start with **all objects in 1 single cluster**.
   - Repeatedly **split** the cluster into smaller and smaller subgroups until every object stands alone.

*(Slide 73 also notes **Ensemble clustering**: combining multiple different clustering results for greater robustness and overcoming single-algorithm weaknesses.)*

![Slide 74: Agglomerative bottom-up vs Divisive top-down clustering on {a,b,c,d,e}](assets/slide74_agglom_vs_divisive.png)

---

## 5. How Far Apart Are Two *Clusters*? — Linkage Measures *(Slides 75–76)*

Measuring the distance between two single dots is easy.  
But once `{a, b}` is a **cluster** and `{c, d, e}` is a **cluster**, how do we measure the distance between two *groups* of dots?

Your slides define **three cluster distance ("linkage") rules** (and remember $d(C, C) = 0$):

![Visual comparison of Single, Complete, and Average Linkage](assets/linkage_comparison_visual.png)

![Slide 75: Slide diagram for single link, complete link, and average link](assets/slide75_cluster_linkages.png)

| Linkage Name | Rule / Formula | Plain-English Metaphor | Personality & Risk |
| :--- | :--- | :--- | :--- |
| **Single Link** *(MIN)* | $d(C_i, C_j) = \min \{d(x_{ip}, x_{jq})\}$ | **"Closest Friends":** Distance between the two *closest* members across teams. | Can trace elongated shapes, **but** suffers from **chaining** (one stray bridge point merges two separate blobs!). |
| **Complete Link** *(MAX)* | $d(C_i, C_j) = \max \{d(x_{ip}, x_{jq})\}$ | **"Farthest Strangers":** Distance between the two *farthest* members across teams. | Produces tight, compact round clusters, **but** sensitive to outliers stretching the max span. |
| **Average Link** *(AVG)* | $d(C_i, C_j) = \text{avg}\{d(x_{ip}, x_{jq})\}$ | **"Fair Average":** Mean of *all* pairwise distances between the two teams. | Balanced compromise between Single and Complete linkage. |

### Quick 1D Numerical Check *(Slide 76)*
Suppose 5 points on a line are `a=1, b=2, c=4, d=5, e=6`, and we currently have $C_1 = \{a, b\}$ and $C_2 = \{c, d, e\}$.

The $2 \times 3 = 6$ cross-cluster pairwise distances are:
- $d(a, c) = |1 - 4| = 3$, $d(a, d) = 4$, $d(a, e) = 5$
- $d(b, c) = |2 - 4| = 2$, $d(b, d) = 3$, $d(b, e) = 4$

Now apply the 3 linkage rules:
- **Single link:** $\min\{3, 4, 5, 2, 3, 4\} = \mathbf{2}$
- **Complete link:** $\max\{3, 4, 5, 2, 3, 4\} = \mathbf{5}$
- **Average link:** $\dfrac{3 + 4 + 5 + 2 + 3 + 4}{6} = \dfrac{21}{6} = \mathbf{3.5}$

---

## 6. The Agglomerative Algorithm *(Slide 77)*

Every agglomerative run follows the exact same 3-step loop:

1. **Compute the Distance Matrix** between all $N$ objects.
2. **Make every object its own cluster** ($N$ clusters at the start).
3. **Repeat** until number of clusters $= 1$ (or your target $K$):
   - **Merge** the two closest clusters.
   - **Update the Distance Matrix** using your chosen linkage rule (Single, Complete, or Average).

```mermaid
flowchart TD
    S(["Start"]) --> I[/"Objects & their features"/]
    I --> DM["Compute initial N × N Distance Matrix"]
    DM --> SC["Set each object as its own cluster"]
    SC --> CHK{"Number of clusters = 1<br/>(or target K)?"}
    CHK -- "Yes" --> E(["End"])
    CHK -- "No" --> MRG["Merge the 2 closest clusters"]
    MRG --> UPD["Update Distance Matrix<br/>(Single / Complete / Average linkage)"]
    UPD --> CHK
```

---

## 7. Complete 2D Worked Example (Single Linkage) *(Slides 78–86)*

Let's trace all 4 iterations by hand!

**Points:** $A(1, 1),\; B(1.5, 1.5),\; C(5, 5),\; D(3, 4),\; E(4, 4),\; F(3, 3.5)$  
**Metric:** Euclidean distance, **Linkage:** Single Linkage (**MIN**).

### Start: Initial $6 \times 6$ Distance Matrix *(Slide 79)*
For example: $d(A, B) = \sqrt{(1-1.5)^2 + (1-1.5)^2} = \mathbf{0.71}$, and $d(D, F) = \sqrt{(3-3)^2 + (4-3.5)^2} = \mathbf{0.50}$.

| Dist | A | B | C | D | E | F |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **A** | 0.00 | 0.71 | 5.66 | 3.61 | 4.24 | 3.20 |
| **B** | 0.71 | 0.00 | 4.95 | 2.92 | 3.54 | 2.50 |
| **C** | 5.66 | 4.95 | 0.00 | 2.24 | 1.41 | 2.50 |
| **D** | 3.61 | 2.92 | 2.24 | 0.00 | 1.00 | **0.50** |
| **E** | 4.24 | 3.54 | 1.41 | 1.00 | 0.00 | 1.12 |
| **F** | 3.20 | 2.50 | 2.50 | **0.50** | 1.12 | 0.00 |

- Smallest non-zero distance is **$d(D, F) = 0.50$** $\implies$ **Merge $D$ and $F$ into $(D, F)$!**

---

### Iteration 1: Update Matrix After Merging $(D, F)$ *(Slides 80–81)*
Using **Single Linkage ($\min$)**:
- $d_{(D,F), A} = \min(d_{DA}, d_{FA}) = \min(3.61, 3.20) = \mathbf{3.20}$
- $d_{(D,F), B} = \min(d_{DB}, d_{FB}) = \min(2.92, 2.50) = \mathbf{2.50}$
- $d_{(D,F), C} = \min(d_{DC}, d_{FC}) = \min(2.24, 2.50) = \mathbf{2.24}$
- $d_{(D,F), E} = \min(d_{DE}, d_{FE}) = \min(1.00, 1.12) = \mathbf{1.00}$

| Dist | A | B | C | (D, F) | E |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **A** | 0.00 | **0.71** | 5.66 | 3.20 | 4.24 |
| **B** | **0.71** | 0.00 | 4.95 | 2.50 | 3.54 |
| **C** | 5.66 | 4.95 | 0.00 | 2.24 | 1.41 |
| **(D, F)** | 3.20 | 2.50 | 2.24 | 0.00 | 1.00 |
| **E** | 4.24 | 3.54 | 1.41 | 1.00 | 0.00 |

- Next smallest distance is **$d(A, B) = 0.71$** $\implies$ **Merge $A$ and $B$ into $(A, B)$!**

---

### Iteration 2: Update Matrix After Merging $(A, B)$ *(Slides 82–83)*
Using **Single Linkage ($\min$)**:
- $d_{(A,B), C} = \min(5.66, 4.95) = \mathbf{4.95}$
- $d_{(A,B), (D,F)} = \min(3.20, 2.50) = \mathbf{2.50}$
- $d_{(A,B), E} = \min(4.24, 3.54) = \mathbf{3.54}$

| Dist | (A, B) | C | (D, F) | E |
| :---: | :---: | :---: | :---: | :---: |
| **(A, B)** | 0.00 | 4.95 | 2.50 | 3.54 |
| **C** | 4.95 | 0.00 | 2.24 | 1.41 |
| **(D, F)** | 2.50 | 2.24 | 0.00 | **1.00** |
| **E** | 3.54 | 1.41 | **1.00** | 0.00 |

- Next smallest distance is **$d((D, F), E) = 1.00$** $\implies$ **Merge $(D, F)$ and $E$ into $((D, F), E)$!**

---

### Iteration 3: Update Matrix After Merging $((D, F), E)$ *(Slide 84)*
- $d_{((D,F),E), (A,B)} = \min(2.50, 3.54) = \mathbf{2.50}$
- $d_{((D,F),E), C} = \min(2.24, 1.41) = \mathbf{1.41}$

| Dist | (A, B) | C | ((D, F), E) |
| :---: | :---: | :---: | :---: |
| **(A, B)** | 0.00 | 4.95 | 2.50 |
| **C** | 4.95 | 0.00 | **1.41** |
| **((D, F), E)** | 2.50 | **1.41** | 0.00 |

- Next smallest distance is **$d(((D, F), E), C) = 1.41$** $\implies$ **Merge $((D, F), E)$ and $C$ into $(((D, F), E), C)$!**

---

### Iteration 4: Final Merge *(Slides 85–86)*
- $d_{(((D,F),E),C), (A,B)} = \min(2.50, 4.95) = \mathbf{2.50}$

| Dist | (A, B) | (((D, F), E), C) |
| :---: | :---: | :---: |
| **(A, B)** | 0.00 | **2.50** |
| **(((D, F), E), C)** | **2.50** | 0.00 |

- Final merge combines everything into **`((((D, F), E), C), (A, B))`** at distance **2.50**!

![Slide 86: Nested clusters on 2D scatter plot](assets/slide86_nested_clusters.png)
*Look at the nested circles: `{D, F}` sits inside `{(D,F), E}`, which sits inside `{((D,F),E), C}`, while `{A, B}` sits cleanly in the bottom-left until the outer merge! (Extracted from Slide 86)*

---

## 8. Dendrograms, Lifetimes & Choosing $K$ *(Slides 87–90)*

A **Dendrogram** is simply the **family tree diagram** that records every merge and the exact distance (height) at which it happened.

![Annotated dendrogram explaining Cluster Lifetime vs K-Cluster Lifetime and cutting for K](assets/dendrogram_lifetimes_explained.png)

**Exams love testing the difference between these two similar-sounding terms — look closely at the two panels above!**

### 1. **Cluster Lifetime** *(for ONE specific cluster — Left Panel)*
> **Definition:** How long a **single cluster** exists before it merges into something bigger:
> $$\text{Cluster Lifetime} = (\text{Merge height where it disappears}) - (\text{Merge height where it was created})$$

- **Individual objects** (created at $0.00$):
  - $D$: $0.50 - 0 = \mathbf{0.50}$, $\quad F$: $0.50 - 0 = \mathbf{0.50}$
  - $A$: $0.71 - 0 = \mathbf{0.71}$, $\quad B$: $0.71 - 0 = \mathbf{0.71}$
  - $E$: $1.00 - 0 = \mathbf{1.00}$, $\quad C$: $1.41 - 0 = \mathbf{1.41}$
- **Merged cluster $(A, B)$:** born at $0.71$, vanishes into the root at $2.50$ $\implies$ lifetime $= 2.50 - 0.71 = \mathbf{1.79}$!
- **Merged cluster $(D, F)$:** born at $0.50$, vanishes into $((D, F), E)$ at $1.00$ $\implies$ lifetime $= 1.00 - 0.50 = \mathbf{0.50}$.

### 2. **$K$-Cluster Lifetime** *(for a WHOLE cluster count $K$ — Right Panel)*
> **Definition:** The height range across which **exactly $K$ clusters exist** before dropping to $K - 1$:
> $$\text{K-cluster Lifetime} = (\text{Distance where } K \to K-1) - (\text{Distance where } K \text{ first emerged})$$

From our dendrogram heights ($0.00,\; 0.50,\; 0.71,\; 1.00,\; 1.41,\; 2.50$):
- **5-cluster lifetime:** $0.71 - 0.50 = \mathbf{0.21}$
- **4-cluster lifetime:** $1.00 - 0.71 = \mathbf{0.29}$
- **3-cluster lifetime:** $1.41 - 1.00 = \mathbf{0.41}$
- **2-cluster lifetime:** $2.50 - 1.41 = \mathbf{1.09}$ *(Largest gap!)*

### How Do We Determine $K$ from a Dendrogram? *(Slide 90)*
- **If $K$ is known:** stop early once $K$ clusters remain (or slice horizontally across $K$ vertical stems).
- **If $K$ is unknown (Heuristic Rule):** **Cut the dendrogram through the band with the MAXIMUM $K$-cluster lifetime!**  
  *Why?* A huge vertical gap means those $K$ clusters sit naturally far apart and resist merging for a long time. Above, the **2-cluster lifetime ($1.09$)** is easily the longest $\implies$ cut between $1.41$ and $2.50$ to get **$K = 2$**: `{D, F, E, C}` and `{A, B}`!

---

## 9. Single Linkage vs. Complete Linkage Comparison *(Slide 89)*

Look at what happens at Iteration 1 (right after merging `D` & `F`) if we switch from **Single Linkage ($\min$)** to **Complete Linkage ($\max$)**:

| Distance to `(D, F)` | Single Linkage ($\min$) | Complete Linkage ($\max$) |
| :--- | :---: | :---: |
| **from A** | $\min(3.61, 3.20) = \mathbf{3.20}$ | $\max(3.61, 3.20) = \mathbf{3.61}$ |
| **from B** | $\min(2.92, 2.50) = \mathbf{2.50}$ | $\max(2.92, 2.50) = \mathbf{2.92}$ |
| **from C** | $\min(2.24, 2.50) = \mathbf{2.24}$ | $\max(2.24, 2.50) = \mathbf{2.50}$ |
| **from E** | $\min(1.00, 1.12) = \mathbf{1.00}$ | $\max(1.00, 1.12) = \mathbf{1.12}$ |

In both cases, the smallest distance in the updated matrix is still $d(A, B) = 0.71$ (so `A` & `B` merge next), **but** notice every distance involving `(D, F)` got larger under Complete Linkage! On larger messy datasets, that gap causes Single and Complete linkage to build noticeably different trees.

*(Watch out for a small typo on Slide 89's bottom table: cell `(E, B)` prints `3.25`, while `(B, E)` prints the true Euclidean distance `3.54`.)*

---

## 10. Weaknesses & Modern Improved Variants *(Slides 90–91)*

### Three Major Weaknesses of Standard Agglomerative Clustering
1. **No Undo Button:** Once two clusters merge (or split), the algorithm **can never undo** an early bad decision.
2. **Sensitive to Linkage Choice & Noise/Outliers:** Changing `min` vs. `max` linkage or adding noisy bridge points can drastically reshape the tree.
3. **Expensive on Large Datasets — $O(n^2 \log n)$ time:** Maintaining pairwise distances across $n$ objects blows up quickly as $n$ grows.

### Three Famous Variants Built to Overcome These Weaknesses *(Slide 90)*
- **BIRCH:** Built to **scale to very large datasets** (compresses nearby points into compact summary micro-clusters instead of tracking all $n^2$ pairs).
- **ROCK:** Built for **clustering categorical data** (e.g., shopping baskets or survey categories, using shared neighbor links rather than Euclidean coordinates).
- **CHAMELEON:** Hierarchical clustering using **dynamic modeling** (considers both *how closely points connect inside clusters* and *inter-connectivity between clusters*, avoiding rigid Single/Complete blindness).

---

# Part III: One-Minute Memory Recap & Quick Self-Test

### "Never Forget It" Summary
- **K-Means++:** Fix K-Means' blind random start by picking $c_1$ randomly, then sampling each next seed with probability proportional to **$D(x)^2$** (squared distance to nearest existing centroid) $\to$ spreads seeds cleanly before running regular K-Means.
- **Hierarchical Clustering:** Build a nested tree (**dendrogram**) without needing $K$ upfront — either **Agglomerative** (bottom-up merges) or **Divisive** (top-down splits).
- **Linkage:** `Single` = closest pair (`min`, chaining risk), `Complete` = farthest pair (`max`, tight clusters), `Average` = mean of all cross-pairs.
- **Lifetimes:** **Cluster lifetime** = how long *one cluster* lives before merging; **$K$-cluster lifetime** = height span where *$K$ clusters* exist. Cut at the **longest $K$-cluster lifetime** to pick $K$!

---

### Quick Self-Test (Click to Reveal Answers)

**Q1.** In K-Means++, suppose you already picked $c_1$ and $c_2$. For point $P5$, $D^2(P5, c_1) = 22.25$ and $D^2(P5, c_2) = 6.25$. Which value goes into $P5$'s numerator for picking $c_3$?

<details>
<summary>Check Answer</summary>

**$6.25$** — you always use **$\min D^2$** to the *nearest* already-chosen centroid!

</details>

**Q2.** Look back at Slide 87's dendrogram (`D, F` merge at `0.50`; `A, B` at `0.71`; `(D,F)` + `E` at `1.00`; `((D,F),E)` + `C` at `1.41`; final merge at `2.50`). What is the **Cluster Lifetime of `((D, F), E)`**, and what is the **3-cluster Lifetime**?

<details>
<summary>Check Answer</summary>

- **Cluster Lifetime of `((D, F), E)`:** Created at `1.00`, merges with `C` at `1.41` $\implies 1.41 - 1.00 = \mathbf{0.41}$.
- **3-Cluster Lifetime:** 3 clusters exist from `1.00` (when `(D,F)` and `E` merged, leaving `((D,F),E)`, `C`, and `(A,B)`) until `1.41` (when `C` merged in, leaving 2 clusters) $\implies 1.41 - 1.00 = \mathbf{0.41}$.

</details>

**Q3.** You need to hierarchically cluster **500,000 customer purchase baskets** made only of categorical product tags (`Milk, Bread, Eggs` — no numbers!). Which two variants from Slide 90 directly solve the **scale** and **categorical data** problems?

<details>
<summary>Check Answer</summary>

- **BIRCH** handles **large-scale** datasets efficiently.
- **ROCK** handles **categorical** data!

</details>

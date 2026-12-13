# Topic 1: Clustering Foundations & Distance Measures

> **Source Slides Covered:** `Lec 29_30 Clustering Algo_Fall2026.pdf` — **Slides 1 to 12**  
> **Goal:** Understand *why* clustering exists, *how* different styles of clustering think, and *why* choosing the right "ruler" (distance measure) changes everything — built completely from first principles.

---

## 1. The Superpower You Were Born With

Imagine walking into an alien fruit market on another planet. There are **1,000 weird fruits** dumped onto a giant table. Nobody speaks your language. There are no price tags, no labels, and no encyclopedia.

What does your brain start doing within five seconds?

Without even trying, your eyes look at color, size, texture, and smell — and your mind starts sorting:
- *"These small, fuzzy, sweet-smelling red ones look like they belong together."*
- *"Those giant, spiky green ones clearly form their own group."*
- *"Wait... what is that weird glowing purple cube sitting all alone in the corner?"*

Congratulations — you just discovered **Clustering**.

At its heart, clustering isn't some scary mathematical invention. It is the **natural human instinct to find hidden tribes, patterns, and neighborhoods in raw data when nobody gives you the answers ahead of time.**

---

## 2. Learning With a Teacher vs. Exploring Without a Map *(Slides 2–4)*

In Artificial Intelligence, machines learn in two very different worlds:

### World A: Supervised Learning (Learning with Flashcards)
Imagine studying with flashcards. On the front of each card is a photo of an animal; on the back is the answer key: `"Cat"` or `"Dog"`.
- A human teacher already labeled the training data.
- When a brand-new animal shows up, the machine guesses its label based on what it memorized from the teacher.
- In ML, this is called **Classification** (a type of **Supervised Learning**).

### World B: Unsupervised Learning (Exploring Without a Map)
Now throw away the sticky notes and answer keys. All you get is a list of raw measurements:

$$\{x^{(1)}, x^{(2)}, x^{(3)}, \dots, x^{(m)}\}$$

Don't let the notation scare you — $x^{(1)}$ simply means *"the measurements of item #1"*, $x^{(2)}$ means *"the measurements of item #2"*, all the way up to item $m$.
- **No labels exist.** Nobody told you which group each dot belongs to.
- Your mission isn't to repeat a label — your mission is to **ask the data: *"Hey, do you naturally form groups on your own?"***
- That's **Clustering** (the classic example of **Unsupervised Learning**).

| Feature | Supervised Learning (Classification) | Unsupervised Learning (Clustering) |
| :--- | :--- | :--- |
| **Do we have answers/labels?** | Yes — every example comes with a known class label. | No — class labels are completely unknown. |
| **Main question** | *"Which known category does this new item belong to?"* | *"What natural groups exist inside this raw data?"* |
| **Everyday analogy** | Sorting mail into labeled `Bills`, `Letters`, and `Spam` bins. | Dumping 500 mixed puzzle pieces on a table and grouping them by color & edge shape. |

```mermaid
flowchart LR
    A["Raw Observations<br/>{x⁽¹⁾, x⁽²⁾, ..., x⁽ᵐ⁾}"] --> B{"Do we already know<br/>the correct labels?"}
    B -- "Yes (Teacher gave labels)" --> C["Supervised Learning<br/>(Classification)<br/>Predict known classes"]
    B -- "No (No labels at all!)" --> D["Unsupervised Learning<br/>(Clustering)<br/>Discover hidden groups"]
```

---

## 3. Why Does the Real World Run on Clustering? *(Slides 5–6)*

Whenever you have a mountain of messy, unlabeled things and want structure, clustering shows up like magic. Here are the six applications highlighted in your lecture:

1. **Market & Customer Segmentation**
   - *Story:* An e-commerce store has 2 million shoppers, and nobody filled out a survey saying *"I am a bargain hunter."* By looking at what time people shop, how much they spend, and what they click, clustering uncovers natural customer tribes: *Late-Night Deal Hunters*, *Weekend Bulk-Buying Families*, and *Early-Adopter Gadget Fans*. The company can now talk to each group in a way that actually helps them.

2. **Outlier Detection (Spotting the Oddball)**
   - *Story:* Imagine 999 credit card swipes cluster neatly around your hometown coffee shops and grocery stores. Suddenly, at 3:17 AM, one swipe appears halfway across the world for ten laptops. Because it sits **far outside every natural cluster**, clustering instantly flags it as suspicious! The exact same trick spots broken factory sensors and rare medical anomalies.

3. **Data Segmentation (Turning Chaos into Shelves)**
   - *Story:* A news website collects 100,000 unlabeled articles a day. Clustering groups articles that share similar words so sports, politics, tech, and weather automatically land in separate piles — no human editor needed first.

4. **Social Network Analysis (Finding Friend Circles)**
   - *Story:* Look at who messages, tags, or calls whom on social media. Even without reading a single message, clusters pop out immediately: your university classmates form one tight web, your childhood friends another, and your gaming squad a third.

5. **Organizing Computing Clusters (Smart Server Placement)**
   - *Story:* Inside massive data centers (like Google or AWS), thousands of servers talk to each other nonstop. Grouping servers or workloads that communicate heavily onto nearby machines cuts down travel delay and saves huge amounts of energy.

6. **Astronomical Data Analysis (Mapping Cosmic Neighborhoods)**
   - *Story:* Telescopes capture millions of specks of light in the night sky, measuring brightness, color, temperature, and location. Clustering helps astronomers discover which stars were born together in the same cosmic nursery, identify galaxy families, and notice strange objects that don't fit any known pattern.

---

## 4. What *Actually* Makes a Cluster? *(Slide 7)*

In plain English:

> **Clustering** means splitting a dataset into subsets (**clusters**) so that things inside the *same* group share something in common — usually because they are **close to each other according to some distance measure** — while things in *different* groups are far apart.

![Visual scatter plot of distinct data clusters](https://upload.wikimedia.org/wikipedia/commons/7/7b/Cluster-2.svg)
*Look at the picture above: your eyes immediately see separate "islands" of dots. Each island is a cluster. ([Source: Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Cluster-2.svg))*

Now pause and ask the two questions that drive **the entire rest of clustering**:
1. **How** should we form the groups? *(Strategy)*
2. **What** does "close" or "similar" even mean? *(Measuring Distance)*

Let's tackle **Strategy** first!

---

## 5. Three Big Ways to Group Things *(Slides 8–10)*

Imagine you walk into a room of 100 strangers and want to organize them into groups. There are **three completely different philosophies** for doing it:

### Philosophy 1: All-at-Once Grouping (**Partitional Clustering**)
- **The Idea:** Decide right away how many groups you want (say, $K = 3$), drop 3 flagpoles in the room, and put everyone into the group of whichever flagpole is closest. Adjust the flagpoles until things settle. Everyone gets assigned **all at once**.
- **Two famous flavors (Slide 8):**
  - **$K$-means (Hard grouping):** You belong 100% to Group A *or* Group B. No sitting on the fence.
  - **Fuzzy $c$-means (Soft grouping):** You can belong 75% to Group A and 25% to Group B (useful when items genuinely sit in between, like a song that is both Pop and Rock!).
- **Personality / Traits (Slide 9):**
  - Builds **ball-shaped (spherical)**, mutually exclusive clusters around a center point (**mean** or **medoid** — a medoid is just the actual real data point closest to the middle).
  - Works very efficiently on small- to medium-sized datasets.
  - *Catch:* Struggles when natural clusters aren't nice round blobs!

### Philosophy 2: Family-Tree Grouping (**Hierarchical Clustering**)
- **The Idea:** What if you *don't know* how many groups exist yet? Instead of locking into 3 groups, you build a **complete multi-level family tree** of clusters — so later you can zoom in (many tiny groups) or zoom out (a few giant groups).
- **Two opposite directions (Slides 8 & 10):**
  1. **Agglomerative ("Bottom-Up"):** Every item starts as its own lonely cluster of size 1. At each step, merge the two closest clusters into a bigger one, until everything sits in one giant family.
  2. **Divisive ("Top-Down"):** Start with *everyone* in one giant cluster, then repeatedly split off the most different group until every item stands alone.

Look at the exact `{a, b, c, d, e}` example from **Slide 10**:
- **Going left $\to$ right is Agglomerative (Bottom-Up):** start with 5 solo clusters, merge `a` & `b`, merge `d` & `e`, merge `c` with `{d, e}`, and finally merge `{a, b}` with `{c, d, e}`.
- **Going right $\to$ left is Divisive (Top-Down):** start with `{a, b, c, d, e}` and split step by step!

```mermaid
flowchart LR
    a((a)) --> ab((a, b))
    b((b)) --> ab
    c((c)) --> cde((c, d, e))
    d((d)) --> de((d, e))
    e((e)) --> de
    de --> cde
    ab --> all((a, b, c, d, e))
    cde --> all
```

![Simple hierarchical clustering diagram with dendrogram](https://upload.wikimedia.org/wikipedia/commons/a/ad/Hierarchical_clustering_simple_diagram.svg)
*Left: points clustering step by step. Right: the family tree (called a **dendrogram**) recording every merge. ([Source: Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Hierarchical_clustering_simple_diagram.svg))*

- **Personality / Traits (Slide 9):**
  - Gives multiple levels of detail at once.
  - Can use object **"linkages"** (rules for measuring cluster-to-cluster distance) or microclustering.
  - **Big Weakness:** **No Undo button!** Once two clusters merge (or split) early by mistake, the algorithm can never go back and fix it later.

### Philosophy 3: Crowd-Watching Grouping (**Density-Based Clustering**)
- **The Idea:** Forget flagpoles and round blobs! Think of a drone flying over a park at night. Wherever people are packed **tightly together** (high density), that's a cluster — even if the crowd curves like a snake, a ring, or a banana! Wherever there's empty space (low density), that separates clusters. And a stray person standing alone in the empty grass? **Filtered out as an outlier (noise)!**

![Density-based clustering illustration showing core points and noise](https://upload.wikimedia.org/wikipedia/commons/a/af/DBSCAN-Illustration.svg)
*In density-based clustering (like DBSCAN), points packed closely in a neighborhood grow into a continuous cluster (red & yellow), while the lone blue dot $N$ is recognized as noise! ([Source: Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DBSCAN-Illustration.svg))*

Look how dramatically **Partitional ($K$-means)** vs. **Density-Based (DBSCAN)** behave on tricky curved shapes:

| Partitional ($K$-means) — Forces Round Cuts | Density-Based (DBSCAN) — Follows Natural Shapes |
| :---: | :---: |
| ![K-means failing on non-spherical density clusters](https://commons.wikimedia.org/wiki/Special:FilePath/KMeans-density-data.svg) | ![DBSCAN finding arbitrary density-based clusters](https://commons.wikimedia.org/wiki/Special:FilePath/DBSCAN-density-data.svg) |
| *Chops curved rings awkwardly because it assumes round balls.* ([File](https://commons.wikimedia.org/wiki/File:KMeans-density-data.svg)) | *Traces the natural rings and ignores scattered noise!* ([File](https://commons.wikimedia.org/wiki/File:DBSCAN-density-data.svg)) |

### Quick Cheat Sheet: The 3 Clustering Families *(Slide 9)*

| Method | Shape It Loves | How It Works | Biggest Strength | Biggest Catch |
| :--- | :--- | :--- | :--- | :--- |
| **Partitioning** | Round / spherical blobs | Distance to center (mean/medoid) | Fast & simple on small/medium data | Must guess $K$; hates weird shapes |
| **Hierarchical** | Nested tree structure | Merge bottom-up or split top-down | Shows every level; no $K$ needed upfront | Can **never undo** a bad merge/split |
| **Density-Based** | Any wild shape (snakes, rings) | Dense neighborhoods separated by gaps | Finds arbitrary shapes + spots outliers | Sensitive to neighborhood density settings |

---

## 6. The Secret Superpower: Distance Measures *(Slides 11–12)*

Now let's ask the most curious question of all:

> **Suppose I show you a Penguin, a Whale, and a Sparrow. Which two belong in the same cluster?**
> - If your ruler measures **"Has wings & lays eggs"**, Penguin + Sparrow are close.
> - If your ruler measures **"Lives in freezing ocean water"**, Penguin + Whale are close.

**Data hasn't changed — only your ruler changed!**  
That is why **Slide 11** emphasizes: *the distance measure determines how similarity is calculated, and it directly shapes the clusters you get.*

Let's understand all **6 Distance Measures** from first principles — zero jargon!

---

### 1. Euclidean Distance — *"As the Crow Flies"* *(2-Norm)*
- **First-Principles Intuition:**  
  Imagine standing at street corner $A = (1, 1)$ and looking at a coffee shop at $B = (4, 5)$. If you grew wings like a bird and flew in a **straight diagonal line** directly over all buildings, how far would you travel?
- **How it works:** Just the Pythagorean theorem you learned in school! Square the difference on each axis, add them up, and take the square root:

$$d(x, y) = \sqrt{\sum_{i=1}^{p} |x_i - y_i|^2}$$

- **Tiny Worked Example:**  
  From $(1, 1)$ to $(4, 5)$:  
  - East-West gap: $|4 - 1| = 3$  
  - North-South gap: $|5 - 1| = 4$  
  - Straight-line distance $= \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = \mathbf{5}$
- **Real-Life Example:** Measuring real physical distance on a map, or clustering two sensors measuring height and width in centimeters.

---

### 2. Manhattan Distance — *"Walking City Blocks"* *(Taxicab Norm / 1-Norm)*
- **First-Principles Intuition:**  
  Unless you're a pigeon, you **cannot walk diagonally through brick apartment buildings**! If you take a taxi in Manhattan (or any grid city), you have to drive along the horizontal streets and then turn onto vertical avenues.
- **How it works:** Simply add up the absolute steps along every single direction — no squaring, no square roots:

$$d(x, y) = \sum_{i=1}^{p} |x_i - y_i|$$

- **Tiny Worked Example:**  
  From $(1, 1)$ to $(4, 5)$:  
  - Walk 3 blocks East + 4 blocks North $= |4 - 1| + |5 - 1| = 3 + 4 = \mathbf{7}$ blocks!

![Comparison of Manhattan distance paths vs Euclidean straight line](https://upload.wikimedia.org/wikipedia/commons/e/08/Manhattan_distance.svg)
*Notice something wild: the red, blue, and yellow zigzag routes ALL have the exact same Manhattan length ($12$), while only the green diagonal is the shorter Euclidean shortcut! ([Source: Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Manhattan_distance.svg))*

- **Real-Life Example:** Delivery route distances on city roads, or comparing two customers when you care about total differences across independent features (like number of items bought per category) without over-penalizing one big jump.

---

### 3. Maximum Norm — *"The Bottleneck Rule"* *(Chebyshev / $\infty$-Norm)*
- **First-Principles Intuition:**  
  Imagine a King on a chessboard. A King can move straight OR diagonally by 1 square per turn. To get from $(1, 1)$ to $(4, 5)$, the King moves diagonally 3 times (reaching $(4, 4)$), then steps up 1 time to $(4, 5)$ — **4 moves total**!  
  Or think of two friends getting dressed to leave for a movie: Alice takes 3 minutes, Bob takes 12 minutes. How long until you *both* walk out the door? **12 minutes** — the single biggest delay decides everything!
- **How it works:** Look at the gap along each dimension, and keep **only the single largest gap**:

$$d(x, y) = \max_{1 \le i \le p} |x_i - y_i|$$

- **Tiny Worked Example:**  
  From $(1, 1)$ to $(4, 5)$:  
  - Gaps are $|4 - 1| = 3$ and $|5 - 1| = 4$.  
  - Largest gap $= \max(3, 4) = \mathbf{4}$.

![Visual comparison of Minkowski distances including Manhattan, Euclidean, and Chebyshev](https://commons.wikimedia.org/wiki/Special:FilePath/Minkowski_distance_examples.svg)
*One unified family! Euclidean ($p=2$), Manhattan ($p=1$), and Maximum/Chebyshev ($p=\infty$) are just different ways of counting steps between two points. ([Source: Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Minkowski_distance_examples.svg))*

- **Real-Life Example:** Warehouse cranes/robots that move $X$ and $Y$ motors simultaneously (the crane arrives only when the slower axis finishes!), or checking worst-case sensor error across multiple readings.

---

### 4. Mahalanobis Distance — *"The Fair Ruler for Unequal Scales & Correlations"*
- **First-Principles Curiosity Hook:**  
  Suppose we're clustering people by two measurements:
  - **Height** (in meters, mostly between $1.5$ and $2.0$)
  - **Yearly Salary** (in dollars, mostly between $20,000$ and $120,000$)

  Now run plain Euclidean distance on two people:
  - Person A: $1.60\text{ m}$ tall, earns $50,000$
  - Person B: $2.00\text{ m}$ tall, earns $50,000$ $\to$ Euclidean distance $= 0.40$
  - Person C: $1.60\text{ m}$ tall, earns $50,100$ $\to$ Euclidean distance $= 100$!

  Wait a second!! In real life, a $40\text{ cm}$ height jump is huge, while $100$ dollars of yearly salary is pocket change — yet Euclidean distance screams that Person C is **250× farther** away just because dollars have bigger numbers than meters!

  Even trickier: what about **correlations**? Height and Weight usually rise together along a slanted oval. Someone who is $195\text{ cm}$ and $95\text{ kg}$ sits comfortably inside the normal diagonal cloud. Someone who is $150\text{ cm}$ and $95\text{ kg}$ might be the *same straight-line distance* from the center, yet sits way outside the natural trend!

- **How Mahalanobis Distance Solves Both:**  
  Instead of using a rigid circular ruler, Mahalanobis distance **stretches, shrinks, and tilts the ruler to match the natural spread and correlation of the dataset**. It asks: *"How many standard deviations away from normal is this difference, accounting for how variables move together?"*

![Mahalanobis distance adjusting for correlated oval-shaped data](https://upload.wikimedia.org/wikipedia/commons/e/ec/Mahalanobis-distance-location-and-scatter-methods.png)
*Notice the tilted ellipses! Mahalanobis distance measures along the tilted shape of the data cloud instead of blindly drawing round circles. ([Source: Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Mahalanobis-distance-location-and-scatter-methods.png))*

- **Real-Life Example:** Medical anomaly detection (comparing blood pressure + age + weight together), fraud detection, and datasets mixing completely different units (meters, kilograms, dollars, milliseconds).

---

### 5. Inner Product Space (Angle Distance) — *"Direction Matters More Than Size"*
- **First-Principles Curiosity Hook:**  
  Imagine two movie fans rating Sci-Fi and Comedy movies:
  - **Sara** watched **2** Sci-Fi movies and **1** Comedy movie $\to (2, 1)$
  - **Ali** watched **200** Sci-Fi movies and **100** Comedy movies $\to (200, 100)$

  If you use Euclidean distance, Sara and Ali look **221 units apart** — practically strangers!  
  Yet look at their *taste*: both love Sci-Fi twice as much as Comedy! Ali just has more free time. Both arrows point in the **exact same direction** (angle $= 0^\circ$).

- **How It Works:**  
  Instead of measuring how far apart the *tips* of two arrows are, measure the **angle $\theta$ between the two arrows** (using the inner product / cosine similarity)!
  - Same direction ($\theta = 0^\circ$) $\to$ super similar!
  - Perpendicular ($\theta = 90^\circ$) $\to$ totally unrelated!
  - Opposite ($\theta = 180^\circ$) $\to$ complete opposites!

![Angle between two vectors illustrating cosine similarity](https://upload.wikimedia.org/wikipedia/commons/3/36/CosineSimilarity.png)
*Vectors pointing in nearly the same direction have a tiny angle $\theta$ and high similarity — even if one arrow is much longer than the other. ([Source: Wikimedia Commons](https://upload.wikimedia.org/wiki/File:CosineSimilarity.png))*

- **Why It Shines on High-Dimensional Data (Slide 12):**  
  Suppose you're clustering 50,000 research papers by word counts (so every paper lives in a 50,000-dimensional space!). A 10-page essay and a 100-page book on Black Holes have wildly different total word counts, yet their word proportions point in the exact same direction. Angle distance finds that match effortlessly!

---

### 6. Hamming Distance — *"Spot the Differences"* *(Minimum Substitutions)*
- **First-Principles Intuition:**  
  What if your data isn't even numbers on a number line? What if you're comparing **DNA letters**, **binary codes**, or **multiple-choice exam answers**?
  - Student 1's answers: `A  B  C  D  A`
  - Student 2's answers: `A  C  C  D  B`
  You wouldn't subtract `"B" - "C"` and square it! You simply line them up and count **how many slots don't match**.
- **How It Works:**  
  Count the **minimum number of substitutions** needed to turn one item into the other (positions 2 and 5 differ $\implies$ Hamming distance $= \mathbf{2}$).
  - Example with binary strings: `10110` vs. `10011` $\to$ positions 3 and 5 differ $\implies$ Hamming distance $= \mathbf{2}$.
- *(Quick note on Slide 12)*: Your slide mentions *"sometimes edit distance"* — Hamming distance specifically counts **substitutions** between equal-length sequences, whereas general edit distance (Levenshtein) also allows inserting or deleting characters when lengths differ.

![4-bit binary hypercube showing Hamming distance steps](https://commons.wikimedia.org/wiki/Special:FilePath/Hamming_distance_4_bit_binary_example.svg)
*Every edge in this 4-bit cube flips exactly **1 bit** (Hamming distance = 1). Walking from `0110` to `1110` takes 1 flip; walking to `1001` takes 4 flips! ([Source: Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Hamming_distance_4_bit_binary_example.svg))*

- **Real-Life Example:** Comparing DNA/protein sequences, spell-checkers & error-correcting codes in Wi-Fi/memory, and clustering categorical survey answers (`Yes/No` profiles).

---

## 7. Big-Picture Cheat Sheet: Which Ruler Should You Pick?

| Distance Measure | Everyday Nickname | Formula / Idea | Pick This When... |
| :--- | :--- | :--- | :--- |
| **Euclidean** *(2-norm)* | As the crow flies | $\sqrt{\sum \|x_i - y_i\|^2}$ | Features are continuous numbers on comparable scales. |
| **Manhattan** *(1-norm)* | City-block walking | $\sum \|x_i - y_i\|$ | Movement follows a grid or features add independently. |
| **Maximum Norm** *($\infty$-norm)* | Bottleneck / King's move | $\max_i \|x_i - y_i\|$ | Only the single largest difference matters. |
| **Mahalanobis** | Fair oval ruler | Scales & decorrelates features | Features have different units (height vs. salary) or correlate. |
| **Inner Product / Angle** | Same taste, different size | Angle $\theta$ between vectors | High-dimensional data (text documents, ratings, word counts). |
| **Hamming** | Spot the differences | Count differing positions | Strings, binary flags, DNA sequences, categorical answers. |

---

## 8. Curiosity Check (Test Your Intuition!)

Try answering these three quick brain-teasers before peeking at the answers!

**Q1.** You walk from home $(0, 0)$ to your university gate $(3, 4)$ in a strict city grid where buildings block diagonal paths. What is the **Euclidean** distance, the **Manhattan** distance, and the **Maximum norm** distance?

<details>
<summary>Click to check answer</summary>

- **Euclidean (straight-line fly):** $\sqrt{3^2 + 4^2} = \sqrt{25} = \mathbf{5}$
- **Manhattan (grid walk):** $|3 - 0| + |4 - 0| = 3 + 4 = \mathbf{7}$
- **Maximum norm (largest single axis gap):** $\max(3, 4) = \mathbf{4}$

</details>

**Q2.** Suppose you are clustering two playlists:
- Playlist A has **5 Rock songs** and **5 Jazz songs**.
- Playlist B has **500 Rock songs** and **500 Jazz songs**.
Which distance measure says *"Wait, these two listeners have the EXACT SAME taste (distance = 0)"*?

<details>
<summary>Click to check answer</summary>

**Inner Product Space / Angle (Cosine) Distance!** Both vectors $(5, 5)$ and $(500, 500)$ point at a $45^\circ$ angle in the exact same direction, so the angle between them is $0^\circ$. Euclidean distance, by contrast, would think they are hugely different just because one playlist is 100× bigger!

</details>

**Q3.** A dataset contains two intertwined U-shaped crescent clusters plus 5 stray outlier dots floating far away. Which clustering family handles this naturally without chopping the crescents in half: **Partitioning**, **Hierarchical**, or **Density-Based**?

<details>
<summary>Click to check answer</summary>

**Density-Based Clustering!** Partitioning methods (like $K$-means) prefer round spherical blobs and would slice through the crescents, whereas density-based clustering follows dense connected neighborhoods of arbitrary shape and filters out the 5 stray outliers.

</details>

---

*Ready for the next step? Say **"Let's do Topic 2"** when you want to dive into the **K-Means Algorithm**!*

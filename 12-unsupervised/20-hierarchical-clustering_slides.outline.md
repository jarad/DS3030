# Slide outline: Hierarchical Clustering

(drafted 2026-11-29 and refreshed the same day against the proofread chapter; see the refresh note at the end of this file, freeze hash `d9b5cee34c846160c76089fec8e3655d`)

Outline for `20-hierarchical-clustering_slides.qmd` (Wed 2026-12-02, the second of three lectures on clustering, examined on the final; ISLR2 Section 12.4.2). **This file is the spec; the deck is built from it, and this file describes the deck as it stands.** Edit it freely and ask for the deck to be refreshed.

Drafted against `20-hierarchical-clustering.qmd`; the deck's `derived-from` comment records the chapter's commit (`90c9fdb`). The frozen output `_freeze/12-unsupervised/20-hierarchical-clustering/execute-results/html.json` is current: its recorded `hash` (`d9b5cee34c846160c76089fec8e3655d`) equals the md5 of the chapter file as it stands, which already carries the "Slides for this lecture" link, so, at that time, the chapter had not been edited since the link was added (later edits are in the refresh notes at the end).

**What the deck is.** 43 slides including the title: the agenda, eight transitions, 33 content slides (the last is the Conclusion), six of them optional. The chapter's `## State arrests`, `## Dissimilarity`, `## Agglomerative algorithm`, `## Dendrogram`, `## Scale dependence`, `## Linkage`, `## K-means comparison` and `## Reporting` are the eight parts (each a transition slide). It reuses all 17 PNGs in the chapter's freeze directory (12 of them as the tabs of four tabsets, the other five as single-figure slides), five pipe tables copied from the frozen markdown (the first two are the tabs of Eight states, the other three are one slide each), six code slides (`agglomerate`, `agglomerate-check`, `hclust`, `cutree`, `kmeans-nesting` and `agreement`; all but `agglomerate`, which prints nothing, show console output) and two console-output slides (Two partitions and Four linkages: values, whose chunks are not model fits or are printed without their code, so the deck shows the printouts alone). The deck has no new content: every `show:` is a figure, table, equation, code chunk or console printout the chapter already has, or a list cut from the chapter's own sentences. One running example, `datasets::USArrests` (50 states, `Murder`, `Assault`, `Rape` and `UrbanPop`, $p = 4$, no response).

**Timing.** One full 50-minute period on Wed 2026-12-02. **The core slides come to 40.0 minutes** at the estimates below (agenda 0.5; State arrests 0.5 + 2; Dissimilarity 1 + 1; Agglomerative algorithm 2 + 1.5 + 1 + 2 + 0.5 + 1.5 + 1.5 + 1; Dendrogram 2 + 3 + 1; Scale dependence 3 + 1; Linkage 1.5 + 1 + 3 + 1 + 1; K-means comparison 1.5 + 1.5; Reporting 1.5 + 1; Conclusion 1; that is 0.5 + 2.5 + 2 + 11 + 6 + 4 + 7.5 + 3 + 2.5 + 1 = 40.0). **The six optional slides add 6.0 minutes** (Agreement 1, Assault by cluster 1, Cost 1, No inversions 0.5, Correlation-based distance 1, Horizontal order 1.5), 46.0 for the whole deck, so the core leaves 10 minutes of slack, of which the optional slides use 6 and 4 remain even with every optional slide. The eight transitions are counted as zero minutes. The three dendrogram-heavy slides (Cutting, Unstandardized and standardized, Tree comparison) have three minutes each.

**Drop order, the first to drop first**, with what to say in place of each dropped slide (the words are in the speaker notes of the core slide named, so the instructor has them in the room):

1. Agreement (entry 28, 1): the `agreement` chunk. **If dropped, say on Nesting**: at $K = 4$ each hierarchical cluster has most of its states in its own K-means cluster; 6 of the 50 states are elsewhere.
2. Assault by cluster (entry 19, 1): the `assault-cluster-figure`. **If dropped, say on Unstandardized and standardized**: the unstandardized clusters are bands of assault arrests that do not overlap (45 to 120, 145 to 211, 236 to 300, 335 to 337); standardized they overlap.
3. Cost (entry 30, 1): two bullets. **If dropped, say on Within-cluster variation**: all $n(n - 1)/2$ dissimilarities, 1,225 for the states but 4,999,950,000 for $n = 100{,}000$, about 40 GB at 8 bytes each; one K-means iteration computes $nK$ distances to the centroids.
4. No inversions (entry 26, 0.5): two bullets. **If dropped, say on Inversions**: complete, single and average linkage never invert, because the linkage of a fused cluster to any other is at least the smaller of its parts' linkages, which is at least the height just used.
5. Correlation-based distance (entry 5, 1): the chapter's display and two labels. **If dropped, say on Standardization**: the profile-shape dissimilarity and the shopper example, and that this lecture uses Euclidean distance.
6. Horizontal order (entry 15, 1.5): the `neighbors-figure` alone. **If dropped, say on Height**: $2^{n - 1}$ drawings of the same tree, `hclust()`'s rule for the order, and that similarity is read on the vertical axis. It is dropped last because the chapter's first learning objective rests on it.

No agenda line is skipped when any optional slide is dropped. **The core stands without any optional slide:** nothing on a core slide refers to an optional slide.

**Choices to flag.** (a) **All six of the chapter author's optional subsections are optional slides**, as asked, though three learning objectives rest on them (reading height rather than horizontal proximity, correlation-based dissimilarity, cost and agreement), so each core slide's notes carry the words. (b) **The chapter's `### For example,` callout (Idaho and Arizona) is not in the deck**, nor the `### Beyond this course` callout (Ward's method, leaf order, divisive clustering) or any collapsed `### Code` callout. (c) **The chapter's order of Cutting is changed**: the chapter puts the `cutree()` chunk before the K = 2, 3 and 4 tabs; the deck shows the tabs first (Cutting) and the chunk after (cutree), so the picture of a cut comes before the code. Nothing else is reordered. (d) **Slide titles that are not chapter headings:** Eight states: dendrogram, Fusion table, Complete linkage, Implementation: check, Unstandardized and standardized, Assault by cluster (the chapter's tab name), Two partitions, Four linkages: values, No inversions, cutree. The Scale dependence section has no subsection headings and Fusion table, Eight states: dendrogram and Complete linkage name content the chapter shows under Implementation and Fusions; each is a short noun phrase. (e) **`agglomerate` is on one slide alone** (21 lines with comments, `code-med`, ending at about 610 px of 720) and its check is the next slide; together with the check chunk they would be 28 lines, so they are two slides. The chapter's code is not trimmed. (f) **Two code slides need objects the chapter defines earlier** and which are not on the slide: `D_8` (Implementation: check), `features` (All states, and Nesting). (g) **Two console-output slides show the printouts without the code**: Four linkages: values (`linkage-pair` and `linkage-values`, whose code is a `D_8` subset and a hand-computed centroid distance) and Two partitions (the `versions-table` chunk is `echo: false`, so the chapter shows only its printout). (h) **Not on any slide, in the notes only:** the averaged-squared-distance identity of Euclidean distance (Assault's 95.6% share), `head(arrests)`, Maryland's transcription error, the 366 times in Scale dependence, the 203 pairs of states in Horizontal order, the centroid method's squared distances and the K = 3 window of 0.02. (i) The Conclusion has six items from the chapter's `## Conclusion`, no example numbers, one line each.

**Chapter details that made a slide hard (for the chapter's author).** (1) **The dendrograms are 9 by 4.2 in with 50 leaf labels at 9 pt**: the slide shows them at the full content width (1200 of 1280 px), which is 504 px high on the 1280 by 720 render, so the y ticks are 14.7 px and the leaf labels 15.0 px; the width of a slide is what limits their size, so they cannot be made larger on a slide. (2) `agglomerate` is 21 lines with comments, over the guideline for open code; the chapter's function is the method, as in the K-means lecture. (3) The chapter's long correlation display is one line wide; the slide shows it whole at 0.65em without a break. (4) `linkage-pair` and `linkage-values` are open chunks that are neither a model fit nor a from-scratch method, so the deck shows only their printouts. (5) The Scale dependence section has no subsections, so its three tabs became two slides (a tabset and the optional Assault by cluster) and a table slide with titles the chapter does not use. (6) The no-inversion argument is two sentences, so its optional slide is two bullets. None of these is a defect of the notes.

**Code slides.** Entries 9 (`agglomerate`, core, no output), 10 (`agglomerate-check` and `[1] TRUE`), 13 (`hclust` and its print), 17 (`cutree` and its table), 27 (`kmeans-nesting`, the two seeded `kmeans()` calls and the table) and 28 (`agreement`, optional). Each shows the chunk's source copied verbatim from the chapter (without the `#|` lines) in a ` ```r ` block, which is not executed, followed by the chunk's console output copied verbatim from the frozen markdown (including trailing spaces) in a plain ` ``` ` block. Nothing is trimmed, including comments and `set.seed(seed)`. The code uses `D_8`, `features`, `hc_complete`, `cluster_4` and `seed`, which the chapter defines in earlier chunks; as in the chapter they are not on the slide. The chapter's other open chunks have no code slide: `arrests` (`head(arrests)`, in the notes of Data), `assault-share` and `features` (assignments, nothing printed), and `correlation-pair` (in the For example callout).

**Display punctuation and symbols.** Every display keeps the chapter's trailing comma or period where it has one; the chapter has no `\hat`, so `\widehat` does not appear. **Every equation comes whole before its symbol list**, and each symbol is a short label. The numbers quoted on slides are the frozen markdown's: 4 (Data's $p$), the tables and console blocks, and 1,225, 4,999,950,000 and 40 GB (Cost), 3.26 and 4.40 (Checklist), 50 (Data, Cost); every other number is in the notes only.

**Response variable and explanatory variables.** The Data slide is the structured list asked for: Observations, Response (none), Explanatory variables ($p = 4$) with one sub-bullet each, then the count 50 after a gap.

**Figure legibility.** Effective tick size is 8.8/72 times the rendered display height in px over the figure height in inches (14 px or more is the target). `auto-stretch: false` is set so that a requested height is not capped. The figures are **measured** on the live render at 1280 by 720 (Chrome, headless): Reveal scales the slide by 0.9 there, so a figure set to 560 px renders at 504 px (and 1200 px of width at 1080 px). The tab bars are pulled up by 40 px so the figures end above the footer (the lowest figure ends at 661 px of 720). The grid lines of every figure are even, and none is a boxplot (the Scales figure is a violin plot).

| Figure | Height (in) | Set display height (px) | Rendered height (px) | Tick (px) |
|:--|--:|--:|--:|--:|
| `scales-figure`, `murder-assault-figure`, `urban-rape-figure` (tabs, `.sq-tabs`) | 4.2 | 560 | 504 | 14.7 |
| `full-dendrogram-figure`, `neighbors-figure` (`width=1200`, centered) | 4.2 | 560 | 504 | 14.7 (leaf labels 15.0) |
| `cut-2/3/4-figure`, `raw/std-dendrogram-figure`, `complete/single/average/centroid-figure` (tabs, `.wide-tabs`) | 4.2 | 560 | 504 | 14.7 (leaf labels 15.0) |
| `eight-dendrogram-figure` (`height=560`, centered) | 4.0 | 560 | 504 | 15.4 (labels 17.5) |
| `assault-cluster-figure` (`height=560`, centered) | 4.0 | 560 | 504 | 15.4 |
| `within-figure` (`height=560`, centered) | 4.0 | 560 | 504 | 15.4 |

## How to read an entry

Entries are numbered by content slide; the title and the transitions are not numbered, and the agenda is entry 0, so the deck's footer numbers (which count every slide) run higher than the entry numbers.

- **tag:** core | optional | transition, with the timing in minutes
- **show:** the type (equation, figure, table, tabset, code, none) and the asset
- **words:** the only prose on the slide; omitted on figure and tabset slides
- **reveal:** what appears on each click
- **say:** speaker notes, never on the slide (the notes in the deck carry the full wording)
- **note:** build and provenance details

---

## 0. Today

- **tag:** core (0.5)
- **show:** none, a nested bulleted list in two columns
- **words:** State arrests (Data, Scales); Dissimilarity (Euclidean distance, Standardization); Agglomerative algorithm (Eight states, Fusions, Implementation, All states); Dendrogram (Height, Cutting); Scale dependence (Unstandardized, Standardized); Linkage (Four linkages, Tree comparison, Cluster sizes, Inversions); K-means comparison (Nesting, Within-cluster variation); Reporting (Cluster means, Checklist)
- **say:** distilled from the chapter's five learning objectives; the timing, the drop order and the left-out items are in the notes; no agenda line is skipped when an optional slide is dropped
- **note:** two columns at 0.85em (four parts left, four right, ending at about 600 px of 720). The optional slides are not listed separately.

# State arrests

- **tag:** transition (0)
- **say:** the chapter's Question and Data paragraphs (which states are alike in arrests and in how urban they are); the variables are in different units

## 1. Data

- **tag:** core (0.5)
- **show:** none, the structured list (Observations; Response: none; Explanatory variables with four sub-bullets; States: 50)
- **say:** `datasets::USArrests`, 50 states in 1973; no response; the first six rows of `head(arrests)`; Maryland's transcription error, the data used as recorded
- **note:** the chapter's `**Data.**` paragraph and `arrests` output; 50 is inline R, quoted from the frozen markdown.

## 2. Scales

- **tag:** core (2)
- **show:** tabset — `scales-figure` (Scales), `murder-assault-figure` (Murder and assault), `urban-rape-figure` (Urban population and rape), `.sq-tabs`
- **say:** the standard deviations 4.4, 83.3, 14.5 and 9.4; murder and assault correlation 0.80; rape and urban population 0.41; no clearly separated groups
- **note:** the chapter's `### Scales`; values inline R.

# Dissimilarity

- **tag:** transition (0)
- **say:** a clustering needs a dissimilarity between observations; this part defines the Euclidean distance and the standardized features

## 3. Euclidean distance

- **tag:** core (1)
- **show:** equation — the chapter's display, whole before its symbol list, then two labels
- **reveal:** the display on arrival, then one bullet per click
- **say:** the dissimilarity of the K-means lecture, there squared; each feature contributes its squared difference and its share of the average squared distance is its share of the total variance; Assault 95.6% and Murder 0.26% if the variables enter as recorded; the averaging identity gives twice the variance with divisor $n$, and the standardization's divisor $n - 1$ scales every feature's variance by $n/(n - 1)$, leaving the shares unchanged
- **note:** verbatim display with its trailing comma; the averaging identity and the divisor paragraph are in the notes only.

## 4. Standardization

- **tag:** core (1)
- **show:** equation — $x_{ij} = (v_{ij} - \bar v_j)/s_j$, whole, then three labels
- **reveal:** the display on arrival, then one bullet per click
- **say:** divisor $n - 1$; the same reason as ridge, lasso, PCA, SVM and K-means; **if Correlation-based distance is dropped, say** the profile-shape dissimilarity, the shopper example and that this lecture uses Euclidean distance
- **note:** the chapter's first display of `### Standardization` and its three bullets.

## 5. Correlation-based distance

- **tag:** optional (1), the fifth to drop
- **show:** equation — the chapter's display $1 - r(x_i, x_{i'})$ with its correlation, at 0.65em, then two labels
- **reveal:** the display on arrival, then one bullet per click
- **say:** shape of an observation's profile rather than its level; suits measurements of one kind on one scale; the four features of a state are different quantities
- **note:** the For example callout (Idaho and Arizona) is not used.

# Agglomerative algorithm

- **tag:** transition (0)
- **say:** easiest to follow on a few states: eight states by hand, the algorithm, its implementation, then all 50 states

## 6. Eight states

- **tag:** core (2)
- **show:** tabset — the chapter's `eight_table` (Recorded values) and `dissimilarity_table` (Dissimilarities), copied from the frozen markdown, `.sq-tabs`
- **say:** the smallest dissimilarity 0.98, Vermont and North Dakota; three groups stand out: Iowa, Vermont and North Dakota (within 1.73), Florida, California and Nevada (within 2.03), Mississippi and North Carolina (1.18)
- **note:** features standardized over all 50 states; tables verbatim.

## 7. Fusions

- **tag:** core (1.5)
- **show:** none, the algorithm as an ordered list of the chapter's two numbered steps
- **reveal:** one step per click
- **say:** agglomerative is bottom-up; $m$ is the current number of clusters; after $n - 1$ fusions all observations are in one cluster
- **note:** the chapter's two numbered steps, lightly shortened and without added labels; the sentence "After $n - 1$ fusions" is in the notes, not a third step.

## 8. Complete linkage

- **tag:** core (1)
- **show:** equation — the chapter's complete-linkage display, whole, then two labels
- **reveal:** the display on arrival, then one bullet per click
- **say:** the linkage is the dissimilarity between two clusters; for two single observations it is their dissimilarity; the section on linkage defines three others
- **note:** verbatim display with its trailing comma.

## 9. Implementation

- **tag:** core (2)
- **show:** code — chunk `agglomerate` (21 lines with comments), `code-small`, no output
- **say:** the function is the algorithm for a dissimilarity matrix `D`; each pass computes the complete linkage of every pair of clusters, fuses the smallest, records the height
- **note:** see Choices (e).

## 10. Implementation: check

- **tag:** core (0.5)
- **show:** code — chunk `agglomerate-check` and `[1] TRUE`, `code-med`
- **say:** the fusion heights agree with `hclust()`'s; `D_8` is the matrix of the Eight states slide
- **note:** verbatim.

## 11. Fusion table

- **tag:** core (1.5)
- **show:** table — the chapter's `fusion_table`, copied from the frozen markdown
- **say:** step 4: Iowa joins at 1.73, its dissimilarity to Vermont, not 1.05 to North Dakota (complete linkage takes the larger); the three groups are complete after step 5 and the last two fusions are at 4.42 and 6.08
- **note:** values inline R in the chapter's text; the table verbatim.

## 12. Eight states: dendrogram

- **tag:** core (1.5)
- **show:** figure — `eight-dendrogram-figure`, centered, `height=560`
- **say:** the dendrogram draws the table; each fusion is a bar at its height, each state a leaf at height 0; the 7 bars are the heights in the table and the three groups are the three branches joined by the last two bars

## 13. All states

- **tag:** core (1)
- **show:** code — chunk `hclust` and its print, `code-med`
- **say:** `hclust()` takes `dist()`'s dissimilarities and a linkage; the object stores the 49 fusions (`merge`), their heights (`height`) and the order of the leaves (`order`)
- **note:** the print is copied with its trailing spaces and its blank first line; `features` is `scale(arrests)`, not on the slide.

# Dendrogram

- **tag:** transition (0)
- **say:** reading the 50-state dendrogram and cutting it

## 14. Height

- **tag:** core (2)
- **show:** figure — `full-dendrogram-figure`, `width=1200`, centered
- **say:** the height of a fusion is the linkage of the two clusters it joins; with complete linkage every pair below a bar at $h$ is within $h$; 80% of the 49 fusions are below height 2; the last fusion, at 6.08, joins branches of 31 and 19 states; **if Horizontal order is dropped, say** the $2^{n - 1}$ drawings, `hclust()`'s rule and that similarity is read on the vertical axis

## 15. Horizontal order

- **tag:** optional (1.5), the sixth to drop
- **show:** figure — `neighbors-figure`, `width=1200`, centered
- **say:** Utah and Colorado are side by side but fuse only at the root, height 6.08; their dissimilarity is 2.25 and 203 pairs farther apart fuse lower; similarity is read on the vertical axis
- **note:** the Utah and Colorado figure, as asked; the names are in the chapter's inline R.

## 16. Cutting

- **tag:** core (3)
- **show:** tabset — `cut-2-figure`, `cut-3-figure`, `cut-4-figure` (tabs K = 2, K = 3, K = 4), `.wide-tabs`
- **say:** a horizontal line at height $h$ cuts the tree into the branches below it; between two fusions every cut gives the same $K$ clusters; the clusterings are nested; sizes 31 and 19 at $K = 2$ and 10, 21, 11 and 8 at $K = 4$; the fusions leaving three and two clusters are 0.02 apart; the tree does not say which $K$, which is the next lecture; $K = 4$ for illustration
- **note:** reordered before `cutree`, Choices (c).

## 17. cutree

- **tag:** core (1)
- **show:** code — chunk `cutree` and its table, `code-med`
- **say:** `cutree()` cuts at a number of clusters (`k`) or a height (`h`); it numbers the clusters in the order of the data (Alabama's is 1) while the figures number them from left to right, so these sizes (8, 11, 21, 10) are in another order than the tab's (10, 21, 11, 8)

# Scale dependence

- **tag:** transition (0)
- **say:** the same complete-linkage clustering with the variables as recorded and standardized, each cut into four clusters

## 18. Unstandardized and standardized

- **tag:** core (3)
- **show:** tabset — `raw-dendrogram-figure` (Unstandardized) and `std-dendrogram-figure` (Standardized), `.wide-tabs`
- **say:** unstandardized the heights are in recorded units (last fusion 293.6) and the clusters are bands of assault arrests; correlation of the distance with the assault difference 0.997 against 0.75 standardized; the course uses the standardized clustering; the variances imply assault counts 366 times murder; **if Assault by cluster is dropped, say** the bands (45 to 120, 145 to 211, 236 to 300, 335 to 337)

## 19. Assault by cluster

- **tag:** optional (1), the second to drop
- **show:** figure — `assault-cluster-figure`, centered, `height=560`
- **say:** assault arrests by cluster under each version; the bands do not overlap unstandardized and overlap standardized
- **note:** the chapter's third tab, as its own slide, Choices (d).

## 20. Two partitions

- **tag:** core (1)
- **show:** code — the chapter's `versions_table` printout (console output only, plain block)
- **say:** the two four-cluster partitions, unstandardized in the rows and standardized in the columns; cluster numbers are labels only, and they are `cutree()`'s, in data order, not the left-to-right numbers of the figures and the Cluster means table
- **words:** a one-line label, "Cluster numbers as `cutree()` gives them (data order), not left to right"
- **note:** the printout is copied from the frozen markdown; the chapter's `versions-table` chunk is `echo: false`, so there is no code to show.

# Linkage

- **tag:** transition (0)
- **say:** four ways to turn dissimilarities between observations into one between clusters, the trees they give and the one that inverts

## 21. Four linkages

- **tag:** core (1.5)
- **show:** equation — the chapter's four linkage definitions as one block, then two labels ($|C|$ and the centroid $\bar x_C$)
- **reveal:** the four definitions on arrival, then one label per click
- **say:** each summarizes the block of dissimilarities between members of two clusters, or the clusters' features, by one number
- **note:** verbatim formulas.

## 22. Four linkages: values

- **tag:** core (1)
- **show:** console output — the printouts of `linkage-pair` and `linkage-values`, under a one-line label
- **words:** Clusters {MS, NC} and {FL, CA, NV} of the eight states
- **say:** the two clusters fused at step 6; single 3.00 is North Carolina and Florida, the closest pair; complete 4.42 is Mississippi and California, the farthest; average and centroid fall between
- **note:** Choices (g).

## 23. Tree comparison

- **tag:** core (3)
- **show:** tabset — `complete-figure`, `single-figure`, `average-figure`, `centroid-figure` (tabs Complete, Single, Average, Centroid), `.wide-tabs`
- **say:** the four linkages on the 50 standardized states, each cut into four clusters; the centroid method receives squared distances and the figure plots their square roots; last fusions 6.08, 3.32 and 2.06 for complete, average and single, and a cluster's single linkage is never larger than its average or complete linkage; each tab has a height axis of its own, scaled to its tree with room for the legend (the exception to the aligned-tabset rule, on purpose: a tab's height axis is the tree's own)

## 24. Cluster sizes

- **tag:** core (1)
- **show:** table — the chapter's `sizes_table`, copied from the frozen markdown
- **say:** single linkage puts 46 of the 50 states in one cluster (chaining); complete linkage gives more balanced clusters (21, 11, 10, 8); average has Alaska alone

## 25. Inversions

- **tag:** core (1)
- **show:** none, three statements
- **reveal:** one bullet per click
- **say:** the circled fusions of the Centroid tab, 5 inversions; the new centroid can be closer to a third centroid than its parts were; a horizontal cut no longer gives a clustering for every height; **if No inversions is dropped, say** the two sentences

## 26. No inversions

- **tag:** optional (0.5), the fourth to drop
- **show:** none, two statements
- **reveal:** one bullet per click
- **say:** the chapter's two sentences

# K-means comparison

- **tag:** transition (0)
- **say:** hierarchical against K-means: nesting, agreement, within-cluster variation and cost

## 27. Nesting

- **tag:** core (1.5)
- **show:** code — chunk `kmeans-nesting` (two seeded `kmeans()` calls and the table) and its table, `code-med`
- **say:** hierarchical clustering assumes nested clusters; K-means fits each $K$ separately; one cluster at $K = 4$ draws states from two at $K = 3$, Arkansas moves; **if Agreement is dropped, say** 6 of 50 states are elsewhere

## 28. Agreement

- **tag:** optional (1), the first to drop
- **show:** code — chunk `agreement` and its table, `code-med`
- **say:** each hierarchical cluster has most of its states in its own K-means cluster; 6 of the 50 are elsewhere

## 29. Within-cluster variation

- **tag:** core (1.5)
- **show:** figure — `within-figure`, centered, `height=560`
- **say:** K-means minimizes the total within-cluster variation, twice `tot.withinss`; the cut tree is 2% to 10% larger for $K = 2$ to 8; the tree is greedy and never undoes a fusion; in exchange every $K$ from one deterministic fit; **if Cost is dropped, say** the dissimilarity count and the memory

## 30. Cost

- **tag:** optional (1), the third to drop
- **show:** none, two statements
- **reveal:** one bullet per click
- **say:** all $n(n - 1)/2$ dissimilarities, 1,225 for the states, 4,999,950,000 for $n = 100{,}000$, about 40 GB; one K-means iteration computes $nK$ distances

# Reporting

- **tag:** transition (0)
- **say:** a clustering is interpreted from what its clusters contain, in the units of the data, and reported with the choices made

## 31. Cluster means

- **tag:** core (1.5)
- **show:** table — the chapter's `means_table`, copied from the frozen markdown (in a 0.8em wrapper, so 0.64em in all; only cluster 2's Members wraps)
- **say:** cluster 4 highest murder, 14.1 against 7.8, below-average urban; cluster 3 most urban with the highest rape rate; cluster 1 lowest rates of all three crimes; cluster 2, the largest, between cluster 1 and the overall means

## 32. Checklist

- **tag:** core (1)
- **show:** none, six items
- **reveal:** one item per click
- **say:** a result depends on choices made before any fusion; the cut heights 3.26 to 4.40 for $K = 4$ are the chapter's inline values; the last point is the next lecture

## 33. Conclusion

- **tag:** core (1)
- **show:** none, six takeaways from the chapter's `## Conclusion`
- **say:** the chapter's three conclusion paragraphs and its closing paragraph naming clustering in practice as the next lecture

## Refresh note (2026-11-29, chapter hash `1ec54fe60068a144e5f62c78e3b2a365`)

The chapter changed after the first build (hash `6adc58527ea2d2f7f9d5540b6f98af34` before). Every table, code block and console block was re-compared with the new frozen markdown and is unchanged; the frozen figures are the same files, with 9 pt leaf labels. Changed in the deck: the Euclidean distance notes (the new divisor-$n$ and $n/(n - 1)$ paragraph); the Cluster sizes notes (the cut closing sentence removed); the Nesting notes ("the best four clusters are the best three, with one of them split"); the Conclusion notes (the cost sentence made its own sentence); the Fusions slide (two numbered steps, no added labels or third step; the "after $n - 1$ fusions" sentence moved to the notes); the Implementation slide (`code-med`); the Two partitions slide (a one-line label and notes on the numbering); the Unstandardized and standardized notes (no pointer to the next slide); the Cluster means table (smaller font so Members wraps only in cluster 2); the legibility table (leaf labels 15.0 px, measured). Totals are unchanged: 43 slides, core 40.0 minutes, optional 6.0, 46.0 in all. Declined: the proofread's observation that the Inversions, No inversions and Cost bullets are full sentences (the outline asks for these slides, so they stay), and the observations for the chapter's author (Scale dependence subsections, Dissimilarity section order).

## Refresh note 2 (2026-12-03, chapter hash `d9b5cee34c846160c76089fec8e3655d`)

After the 2026-12-02 class. **Changed in the chapter:** the four Tree comparison tabs have a height axis of their own, running to the tallest fusion of each tree (majors every 0.5, every 1 above a top of 4, 20% headroom for the legend) instead of the shared 0 to 7.3 axis; the sentence after the code now says so. **Changed in the deck:** the Tree comparison notes (the same sentence). The tabs' sizes are unchanged.

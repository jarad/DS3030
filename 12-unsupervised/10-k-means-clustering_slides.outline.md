# Slide outline: K-Means Clustering

(drafted 2026-11-29; refreshed the same day against the proofread chapter, freeze hash `15529166702889b83523ed532bc21d09`)

Outline for `10-k-means-clustering_slides.qmd` (Mon 2026-11-30, the first of three lectures on clustering, examined on the final; ISLR2 Section 12.4.1). **This file is the spec; the deck is built from it, and this file describes the deck as it stands.** Edit it freely and ask for the deck to be refreshed.

Drafted against `10-k-means-clustering.qmd`; the deck's `derived-from` comment records the chapter's commit (`90c9fdb`). The frozen output `_freeze/12-unsupervised/10-k-means-clustering/execute-results/html.json` is current: its recorded `hash` (`15529166702889b83523ed532bc21d09`) equals the md5 of the chapter file as it stands, which already carries the "Slides for this lecture" link, so, at that time, the chapter had not been edited since the link was added (later edits are in the refresh notes at the end). **Refresh (2026-11-29):** the chapter changed after the first draft (hash `c79333e5...` before); every code block and console block was re-compared with the new frozen markdown and is unchanged (the new chunks are inside collapsed Code callouts); the slides and notes whose wording or numbers changed are listed in the refresh note at the end of this file.

**What the deck is.** 44 slides including the title: the agenda, eight transitions, 34 content slides (the last is the Conclusion), four of them optional. The chapter's `## Old Faithful eruptions`, `## Dissimilarity`, `## K-means problem`, `## K-means algorithm`, `## Local optima`, `## Fitting`, `## Number of clusters` and `## Connections` are the eight parts (each a transition slide). It reuses all 22 PNGs in the chapter's freeze directory (19 of them as the tabs of six tabsets, the other 3 as standalone figures), no table (the chapter has no `kable()`), and five code slides carrying six chunks: `lloyd` with `lloyd-run` (one slide, core), `kmeans-fit` (core), `partition-count` (optional), `fit-raw` (optional) and `outlier` (optional); all but `fit-raw`, which assigns and prints nothing, show console output. The deck has no new content: every `show:` is a figure, equation, code chunk or console printout the chapter already has, or a list cut from the chapter's own sentences. One running example, `datasets::faithful` (272 eruptions, `eruptions` and `waiting` in minutes, $p = 2$, no response).

**Timing.** One full 50-minute period on Mon 2026-11-30. **The core slides come to 41.5 minutes** at the estimates below (agenda 0.5; entries 1 to 10 at 0.5 + 1 + 1 + 1.5 + 2 + 1 + 2 + 1.5 + 0.5 + 1.5 = 12.5; entries 13 to 20 at 0.5 + 1.5 + 2 + 2 + 1 + 1.5 + 1 + 1.5 = 11; entries 21 to 24 at 2 + 1 + 1.5 + 1 = 5.5; entries 26 to 31 at 2 + 1 + 2 + 1.5 + 1.5 + 1.5 = 9.5; entry 32 (Limitations) 1.5; entry 34 (Conclusion) 1; 0.5 + 12.5 + 11 + 5.5 + 9.5 + 1.5 + 1 = 41.5). The algorithm part (Starting point to Objective: WSS never increases, entries 13 to 20) takes 11 of them. **The four optional slides add 5.0 minutes** (Within-cluster variation: derivation 1.5, Number of partitions 1, Unstandardized features 1, Outliers 1.5), 46.5 for the whole deck, so the core leaves 8.5 minutes of slack, of which the optional slides use 5. The eight transitions are counted as zero minutes.

**Drop order, the first to drop first**, with what to say in place of each dropped slide (the words are in the speaker notes of the core slide named, so the instructor has them in the room):

1. Unstandardized features (entry 25, 1): the `fit-raw` chunk; nothing later uses it. **If dropped, say on Centroids and sizes**: fit to the minutes, $K = 2$ puts 4 of the 272 eruptions in a different cluster, since waiting time alone already separates the groups, and the distance in minutes is almost all waiting time; the Scale slide shows where the two distances differ.
2. Number of partitions (entry 12, 1): the `partition-count` chunk. **If dropped, say on Within-cluster sum of squares**: $K^n$ labelings, each partition arises from $K!$ of them; 580,606,446 partitions of 20 observations into three clusters and about $3.8 \times 10^{81}$ for the 272 eruptions into two; trying every partition is out of the question.
3. Outliers (entry 33, 1.5): the `outlier` chunk. **If dropped, say on Limitations** (a core slide): a waiting time of 96 recorded as 960 moves the long cluster's centroid to 85.0 minutes from 80.1 and raises the standard deviation of waiting time from 13.6 to 55.6.
4. Within-cluster variation: derivation (entry 11, 1.5), the last to drop because "derive the identity" is a learning objective: the chapter's $a_i$ derivation in three rows. **If dropped, say on Within-cluster sum of squares**: the algebra in words (the notes carry it): with $a_i = x_{ij} - \bar x_{kj}$ the ordered-pair sum is $2|C_k|\sum a_i^2 - 2(\sum a_i)^2$ and the last term is 0.

No agenda line is skipped when any optional slide is dropped. **The core stands without any optional slide:** nothing on a core slide refers to an optional slide (the Limitations slide, a core slide since the proofread, carries the limitations the Conclusion's last item rests on).

**Choices to flag.** (a) **Limitations is core** (promoted after the proofread, so that the learning objective "identify cluster shapes K-means cannot find" and the Conclusion's last bullet rest on a core slide); only the Outliers demonstration after it is optional. (b) **The pairwise-to-centroid derivation is an optional slide** (entry 11, after Within-cluster sum of squares), the chapter's $a_i$ display set in three rows of an `aligned` environment, no term changed, with the lead line defining $a_i$ and the last step as one bullet; the result is on the core Within-cluster sum of squares slide. (c) **The `lloyd` and `lloyd-run` chunks share one code slide** (22 non-blank lines with comments at `code-small`, the output ending at about 590 px of 720); the chapter's function alone is 17 lines, over the ten-line guideline, and splitting it would trim it. Its notes say that `x` is the standardized features (`scale(faithful)`, created on the kmeans slide) and `seed` is 20261129. (d) **The chapter's displays that are one line wide are broken for the slide**, no term changed: the chain of inequalities on Objective: WSS never increases (two rows; the brackets around each argument list are square, `\left[ \right]`, so the round brackets of the superscripts are not nested in round brackets), the equivalences on Perpendicular bisector (two rows), the log-likelihood on Discriminant analysis: likelihood (two rows) and the derivation (three rows). (e) **The update-step identity of Objective: update is the chapter's display** at 0.7em, with the cross-term remark as its lead line. (f) **Not on any slide, in the notes only:** the $K^n/K!$ counting argument (optional slide), LDA with known classes and unequal priors (the shift $\sigma^2\left|\log(\pi_k/\pi_l)\right|/\|\mu_l - \mu_k\|$, with the absolute value), the elbow numbers (542.0 to 79.3, 85%, 13% to 29%), the chapter's `K = 2` runs from 100 starts (100 of 100 at 79.28), and `head(faithful, 3)` and `dim(faithful)` (the chapter's open `faithful-data` chunk has no slide: the Data slide is the structured list). (g) The `Beyond this course` callout (K-means++, Hartigan-Wong, K-medoids, Gaussian mixtures) and every collapsed `### Code` callout are used nowhere; the notes of Multiple starts say only that `kmeans()` runs a refinement not taught (the Today notes name the callout's items only to say they are left out). (h) The Conclusion has six items from the chapter's `## Conclusion`, no example numbers. (i) **Elbow says "WSS never rises when a cluster is added"**, where the chapter says "falls for every added cluster" (the chapter's argument proves non-increase; the notes say it falls here). (j) **Headings with prepositions are left**: `Number of partitions`, `Number of clusters` mirror the chapter's headings, and `Within-cluster sum of squares` is the chapter's own term; the deck keeps them so every slide traces to the chapter. (k) **The agenda names the main subsections only**: Data, Two groups, Starting point, Perpendicular bisector and Limitations (all core) are not listed (the last two are folded into Nearest-centroid rule and Discriminant analysis). (l) **Mostly-empty slides are left as they are**: the figure slides are already centered, and the short text slides follow the minimal-words rule; the Steps list is now 0.7em like the other lists.

**Chapter details that made a slide hard (for the chapter's author).** (1) `lloyd` is 17 lines, over the ten-line guideline for open code, and `lloyd-run` follows it as a separate 4-line chunk. (2) The pairwise-identity derivation, the update-step identity, the chain of inequalities, the equivalence chain and the log-likelihood are single displays over 100 symbols wide, hence the breaks in Choices (d). (3) The chapter's `Multiple starts` text and the `Elbow` text are prose paragraphs with no figure or code of their own, so those slides are bullet lists cut from the chapter's sentences (with the numbers left to the notes). (4) `fit-raw` and `partition-count` define objects or functions with, respectively, no printout and a printout split across two calls. (5) The data chunk `faithful-data` has no slide. (6) The code on the Implementation slide uses `x` and `seed`, defined in earlier chunks the slide does not show (the notes say what they are). None of these is a defect of the notes.

**Code slides.** Entries 12 (`partition-count`, optional), 15 (`lloyd` and `lloyd-run`, core), 23 (`kmeans-fit`, core), 25 (`fit-raw`, optional) and 33 (`outlier`, optional). Each shows the chunk's source copied verbatim from the chapter (without the `#|` lines) in a ` ```r ` block, which is not executed, followed, where the chunk prints something, by the chunk's console output copied verbatim from the frozen markdown in a plain ` ``` ` block. Where a chunk prints more than once (`partition-count`, `kmeans-fit`), the printouts are joined in one block in the order of the calls. Nothing is trimmed, including comments and `set.seed(seed)`. The code uses `x`, `seed` and `fit`, which the chapter defines in earlier chunks; as in the chapter they are not on the slide.

**Display punctuation and symbols.** Every display keeps the chapter's trailing comma or period where it has one; the chapter has no `\hat`, so `\widehat` does not appear. **Every equation comes whole before its symbol list**, and each symbol is a short label. The numbers quoted on slides are the frozen markdown's: 272 (Data), `[1] 4` rounds, the two console blocks, and 4 of 272 (Unstandardized features, an inline value); every other number is in the notes only.

**Response variable and explanatory variables.** The Data slide is the structured list asked for: Observations, Response (none), Explanatory variables ($p = 2$) with one sub-bullet each, then the count 272 after a gap.

**Figure legibility.** Effective tick size is 8.8/72 times the rendered display height in px over the figure height in inches (14 px or more is the target). Reveal scales the 1280 by 720 slide by 0.909 on a 1280 by 720 window and `auto-stretch: false` is set so that a requested height is not capped, so a figure set to `height=H` renders at 0.909 H. The heights below are trimmed figure heights (without the PNG's blank margin), and the ticks are **measured** on the live render in Chrome (trimmed figure height on a 1280 by 720 screenshot over the PNG's trimmed height, times the native 23.47 px tick). The heights in the table are trimmed figure heights (without the PNG's blank margin). The 4.5 in square figures were set to 580 px (570 measured 13.96 px); the tab bars are pulled up by 40 px so the 4.5 in figures end above the footer. The grid lines of every figure are even.

| Figure | Height (in) | Set display height (px) | Rendered height (px) | Tick (px), measured |
|:--|--:|--:|--:|--:|
| `faithful-figure`, `start-figure`, `fit-figure` (`height=580`, centered) | 4.5 | 580 | 507 | 14.2 |
| `neighbors-raw/std-figure`, `partition-data/order/gap-figure`, `start-best/worse-figure`, `k3/k4/k5-figure`, `voronoi-2/3-figure` (tabs, `.sq-tabs`) | 4.5 | 580 | 507 | 14.2 |
| `round-1/2/3/4-figure` (tabs, `.round-tabs`) | 4.2 | 560 | 509 | 14.8 (formula) |
| `wss-round-figure` (tab, `.round-tabs`) | 3.8 | 560 | 509 | 16.4 (formula) |
| `starts-hist-figure`, `elbow-figure` (tabs, `.sq-tabs`) | 3.8 | 580 | 527 | 17.0 (formula) |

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
- **words:** Old Faithful eruptions (Unsupervised learning); Dissimilarity (Euclidean distance, Scale, Standardized features); K-means problem (Candidate partitions, Within-cluster variation, Within-cluster sum of squares); K-means algorithm (Steps, Implementation, Iterations, Objective); Local optima (Random starts, Multiple starts); Fitting (kmeans, Centroids and sizes); Number of clusters (Larger K, Elbow); Connections (Nearest-centroid rule, Discriminant analysis)
- **say:** distilled from the chapter's six learning objectives; the timing, the drop order and the left-out items are in the notes; no agenda line is skipped when an optional slide is dropped
- **note:** two columns at 0.85em (four parts left, four right, ending at about 640 px of 720). The optional slides are not listed separately, and the core slides Data, Two groups, Starting point, Perpendicular bisector and Limitations have no agenda line of their own (the speaker notes say so).

# Old Faithful eruptions

- **tag:** transition (0)
- **say:** the chapter's Question and Data paragraphs (do eruptions come in distinct kinds, and can an algorithm find them from two measurements alone)

## 1. Data

- **tag:** core (0.5)
- **show:** none, the structured list (Observations; Response: none; Explanatory variables with two sub-bullets; Eruptions: 272)
- **say:** `datasets::faithful`, 272 eruptions of Old Faithful; no response, the new idea of the unit; `waiting` is the wait from this eruption to the next one
- **note:** the chapter's `**Data.**` paragraph and `faithful-data` output; 272 is console output (`dim(faithful)`).

## 2. Two groups

- **tag:** core (1)
- **show:** figure — `faithful-figure`, the figure alone, centered, `height=580`
- **say:** two groups, short eruptions followed by waits of about 55 minutes and long ones by about 80; only 12 of 272 between 2.5 and 3.5 minutes; the group of long eruptions is the larger; the axes draw one standard deviation of each variable the same length
- **note:** the chapter's `### Two groups`; 12 is inline R.

## 3. Unsupervised learning

- **tag:** core (1)
- **show:** none, three statements
- **words:** "Supervised: a response $y_i$ for each observation; fits judged by test error, estimated by cross-validation"; "Unsupervised (clustering): only the $n \times p$ matrix of features; each observation assigned to one of $K$ clusters"; "No response: no test error, no training and test split"
- **reveal:** one bullet per click (`.incremental`)
- **say:** the chapter's two paragraphs; $K$ here is the number of clusters (it was classes and neighbors); whether a clustering is good is lecture 3
- **note:** the chapter's `### Unsupervised learning`.

# Dissimilarity

- **tag:** transition (0)
- **say:** a clustering needs closeness as a number; this part defines the Euclidean distance, shows why the features are standardized, and defines them

## 4. Euclidean distance

- **tag:** core (1.5)
- **show:** equation — the chapter's display, whole before its symbol list, then three labels
- **reveal:** the display on arrival, then one bullet per click
- **say:** the distance KNN used; each feature contributes its squared difference, so a wide-ranging feature counts more; K-means uses the square of the distance
- **note:** verbatim display with its trailing comma; the fourth label ("K-means uses the square of this distance") is the chapter's sentence before the display, added after the proofread.

## 5. Scale

- **tag:** core (2)
- **show:** tabset — `neighbors-raw-figure` (Minutes) and `neighbors-std-figure` (Standardized), `.sq-tabs`
- **say:** standard deviations 1.14 and 13.59 minutes; the marked eruption is the long one whose 20 nearest eruptions in minutes include the most short ones, chosen to show the largest difference between the two distances; it lasted 3.8 minutes and was followed by a 64-minute wait; 16 of 20 neighbors short in minutes, none standardized; waiting time supplies 99.3% of the mean squared distance
- **note:** the numbers are inline R, quoted from the frozen markdown.

## 6. Standardized features

- **tag:** core (1)
- **show:** equation — $x_{ij} = (v_{ij} - \bar v_j)/s_j$, whole, then two labels
- **reveal:** the display on arrival, then one bullet per click
- **say:** divisor $n - 1$; the same reason as ridge, lasso, PCA and SVM; whether to standardize is a judgment about what "similar" means

# K-means problem

- **tag:** transition (0)
- **say:** turns "put similar eruptions together" into an objective

## 7. Candidate partitions

- **tag:** core (2)
- **show:** tabset — `partition-data-figure`, `partition-order-figure`, `partition-gap-figure` (tabs Data, Row order, Duration), `.sq-tabs`
- **say:** row order is the first half of the rows of the data against the second half, and its two crosses nearly coincide; lines to the centroids; sums of squared lengths 541.8 and 79.3; K-means picks the smaller
- **note:** the chapter's `### Candidate partitions`; values inline R.

## 8. Within-cluster variation

- **tag:** core (1.5)
- **show:** equation — $W(C_k)$, with a lead line on the partition, then two labels
- **reveal:** lead line and display on arrival, then one bullet per click
- **say:** partition of $\{1, \ldots, n\}$; the sum over ordered pairs divided by the cluster size
- **note:** the chapter's `### Within-cluster variation` first display and bullets.

## 9. K-means problem

- **tag:** core (0.5)
- **show:** equation — the chapter's minimize display, alone
- **say:** the pairwise form says what is minimized; the next slide gives the second form
- **note:** verbatim, with its trailing period.

## 10. Within-cluster sum of squares

- **tag:** core (1.5)
- **show:** equation — the chapter's identity display, then the WSS display on one click, then two labels
- **reveal:** the identity on arrival, the WSS display on click 1, then one bullet per click
- **say:** the lines in the Candidate partitions figure; `tot.withinss`; **if Within-cluster variation: derivation is dropped, say** the $a_i$ algebra in words; **if Number of partitions is dropped, say** the counting sentences
- **note:** the chapter's two displays and the definition of the centroid.

## 11. Within-cluster variation: derivation

- **tag:** optional (1.5), the fourth to drop
- **show:** equation — the chapter's $a_i$ display in three rows (an `aligned` environment, no term changed) under a lead line defining $a_i$, then one bullet for the last step
- **reveal:** the lead line and display on arrival, then the bullet on one click (`.incremental`)
- **say:** with $a_i = x_{ij} - \bar x_{kj}$ the differences are $a_i - a_{i'}$ and the $a_i$ sum to 0; the ordered-pair sum is $2|C_k|\sum a_i^2 - 2(\sum a_i)^2$ and the last term is 0; dividing by $|C_k|$ and summing over the features gives the identity of the previous slide; **if dropped, say** these sentences on Within-cluster sum of squares
- **note:** the chapter's derivation display (inline in the chapter's paragraph on one line), set in three rows; the title follows the colon suffix.

## 12. Number of partitions

- **tag:** optional (1), the second to drop
- **show:** code — chunk `partition-count` and its two printouts
- **say:** $K^n$ labelings, $K!$ per partition, a little less than $K^n/K!$; 580,606,446; about $3.8 \times 10^{81}$
- **note:** verbatim source; the printouts of the two calls joined in one block.

# K-means algorithm

- **tag:** transition (0)
- **say:** the algorithm, its implementation, a run on the eruptions, and the proof that it never increases WSS

## 13. Starting point

- **tag:** core (0.5)
- **show:** figure — `start-figure`, centered, `height=580`
- **say:** two eruptions chosen at random, 2.32 and 1.78 minutes, followed by waits of 50 and 46: both short

## 14. Steps

- **tag:** core (1.5)
- **show:** none, the four steps as an ordered list
- **reveal:** one step per click
- **say:** Lloyd's algorithm; $m_k$ the current centroid; ISLR2 starts by assigning random clusters instead
- **note:** the chapter's `### Steps`, steps shortened; the list is at 0.7em, like the other lists.

## 15. Implementation

- **tag:** core (2)
- **show:** code — chunks `lloyd` and `lloyd-run` (22 lines), `code-small`, with the console output `[1] 4`
- **say:** `dist2`, `max.col(-dist2)`, `rowsum()`; distinct rows for the start; 4 rounds
- **note:** see Choices (c).

## 16. Iterations

- **tag:** core (2)
- **show:** tabset — `round-1-figure` to `round-4-figure` (tabs Round 1 to Round 4, one round each) and `wss-round-figure` (Within-cluster sum of squares), `.round-tabs`
- **say:** round 1 cuts through the short group and by round 3 the line falls between the groups; 67, 5 and 1 eruptions change; WSS 408.7 to 79.3; final sizes 174 and 98
- **note:** values inline R.

## 17. Objective

- **tag:** core (1)
- **show:** equation — $Q(C, m)$, then two labels
- **reveal:** display, then one bullet per click
- **say:** neither step can increase WSS; WSS is $Q$ at the centroids

## 18. Objective: update

- **tag:** core (1.5)
- **show:** equation — the update identity under a lead line on the cross term, then one label
- **say:** adding and subtracting the centroid; smallest at the mean

## 19. Objective: assign

- **tag:** core (1)
- **show:** none, two statements
- **say:** $Q$ is a sum of one term per observation; nearest $m_k$ minimizes each term

## 20. Objective: WSS never increases

- **tag:** core (1.5)
- **show:** equation — the chapter's chain of inequalities in two rows, then three labels
- **say:** first inequality the update, second the assign; finitely many partitions; a local optimum, not necessarily the smallest WSS

# Local optima

- **tag:** transition (0)
- **say:** the algorithm stops at a local optimum that depends on the start, shown with $K = 3$

## 21. Random starts

- **tag:** core (2)
- **show:** tabset — `start-best-figure`, `start-worse-figure`, `starts-hist-figure` (tabs Smallest WSS, Larger WSS, All starts), `.sq-tabs`
- **say:** WSS 56.11 and 64.07; 66 of 100 starts split the long eruptions (WSS 56.11 to 56.62) and 34 the short ones (WSS 63.83 to 64.36); with $K = 2$ all 100 starts reach 79.28

## 22. Multiple starts

- **tag:** core (1)
- **show:** none, four statements
- **reveal:** one bullet per click
- **say:** `nstart`; Hartigan-Wong default (not taught); 20 or 50 starts; likely, not certain; `set.seed()`

# Fitting

- **tag:** transition (0)
- **say:** fit with `kmeans()`, read the centroids in minutes

## 23. kmeans

- **tag:** core (1.5)
- **show:** code — chunk `kmeans-fit` (8 lines with comments) and its two printouts, `code-med`
- **say:** `fit$cluster`, `fit$centers`, `fit$tot.withinss`; cluster numbers are arbitrary labels, and here the long cluster is cluster 1

## 24. Centroids and sizes

- **tag:** core (1)
- **show:** figure — `fit-figure`, centered, `height=580`
- **say:** the figure numbers the clusters by increasing duration, `kmeans()` arbitrarily; centroids 2.05 min followed by a wait of 54.6 and 4.30 followed by 80.1; 98 and 174 eruptions; 64% of the recorded eruptions long; WSS 14.6% of the total (`fit$totss`); K-means as defined is an algorithm, not a model, so no standard error, and the likelihood of Connections is one model under which the centroids are estimates; **if Unstandardized features is dropped, say** the 4 of 272 sentences

## 25. Unstandardized features

- **tag:** optional (1), the first to drop
- **show:** code — chunk `fit-raw` (5 lines), no console output, then one bullet quoting the chapter's inline value (4 of the 272 eruptions)
- **say:** waiting time alone already separates the groups, and the distance in minutes is almost all waiting time

# Number of clusters

- **tag:** transition (0)
- **say:** K-means returns $K$ clusters for any $K$; why WSS cannot choose it

## 26. Larger K

- **tag:** core (2)
- **show:** tabset — `k3-figure`, `k4-figure`, `k5-figure`, `elbow-figure` (tabs K = 3, K = 4, K = 5, Within-cluster sum of squares), `.sq-tabs`
- **say:** each split is a cut through a continuous cloud, not a gap

## 27. Elbow

- **tag:** core (1)
- **show:** none, three statements
- **reveal:** one bullet per click
- **say:** WSS never rises when a cluster is added (the chapter says it falls; it falls here), from 542.0 to 79.3 (85%), then 13% to 29%; the elbow is a judgment, here at 2; choosing $K$ is lecture 3

# Connections

- **tag:** transition (0)
- **say:** the nearest-centroid assignment, its boundaries, and the link to LDA

## 28. Nearest-centroid rule

- **tag:** core (2)
- **show:** tabset — `voronoi-2-figure`, `voronoi-3-figure` (tabs K = 2, K = 3), `.sq-tabs`
- **say:** straight boundaries crossing the segment between two centroids at its midpoint, at a right angle

## 29. Perpendicular bisector

- **tag:** core (1.5)
- **show:** equation — the chapter's equivalence chain in two rows, under a lead line, then two labels
- **say:** linear in $x$; hyperplane for larger $p$; the half-planes' intersection is a convex region (a polygon, possibly unbounded), the Voronoi cell

## 30. Discriminant analysis

- **tag:** core (1.5)
- **show:** equation — the chapter's model display under a lead line, then four labels
- **say:** spherical covariance, classes unknown, the cluster of each observation a parameter

## 31. Discriminant analysis: likelihood

- **tag:** core (1.5)
- **show:** equation — the chapter's log-likelihood in two rows, then three labels (the last the chapter's bold sentence)
- **say:** maximizing minimizes $Q$, whose minimum over the means is WSS; LDA with known classes has the same bisectors; with unequal priors the boundary moves toward the less common class by $\sigma^2\left|\log(\pi_k/\pi_l)\right|/\|\mu_l - \mu_k\|$; K-means has no priors
- **note:** the chain's brackets and the display's two rows are in Choices (d); $\widehat\mu_k$ is the chapter's $\hat\mu_k$.

## 32. Limitations

- **tag:** core (1.5)
- **show:** none, three bullets with bold lead words
- **reveal:** one bullet per click
- **say:** the chapter's three limitations with the eruptions' facts: the long group is slightly more spread out in duration (standard deviation 0.41 against 0.30 minutes) and the $K = 2$ boundary does no harm here; the eruptions have no non-spherical group, and the splits with $K = 3$ to 5 show only that K-means cannot tell a cut through a single cloud from a gap; **if Outliers is dropped, say** the misplaced-decimal sentences
- **note:** promoted from optional to core after the proofread (Choices (a)); the three bullets are the chapter's, with the Outliers demonstration after it.

## 33. Outliers

- **tag:** optional (1.5), the third to drop
- **show:** code — chunk `outlier` (8 lines with comments) and its printout (the cluster means with the error), `code-med`
- **say:** 960 for 96; long centroid 85.0 against 80.1; standard deviation 13.6 to 55.6

## 34. Conclusion

- **tag:** core (1)
- **show:** none, six takeaways from the chapter's `## Conclusion`
- **say:** the chapter's three conclusion paragraphs and its closing paragraph naming hierarchical clustering as the next lecture

## Refresh note (2026-11-29, chapter hash `97e6046ef6a7fddb9e839be40f8b9b39`)

Changed in the deck: the Old Faithful transition and Data notes and the Data slide's `waiting` label (the wait from this eruption to the next one); the Two groups notes (waits "followed by", no "more spread out"); the Euclidean distance slide ($p$ the number of features) and notes (K-means uses the square of the Euclidean distance); the Scale notes (how the marked eruption was chosen, "was followed by a wait of 64 minutes"); the Candidate partitions tab and notes (Row order); the Starting point and Iterations notes (waits "followed by", round 3); the Random starts notes (66 and 34 starts, with the WSS ranges); the kmeans, Centroids and sizes and Unstandardized features notes; the Perpendicular bisector slide and notes (Voronoi cell a convex region, possibly unbounded); Discriminant analysis: likelihood (`\widehat\mu_k`, the chapter's `\hat\mu_k`); and the Limitations slide and the notes of Limitations and of Discriminant analysis: likelihood. Declined: nothing new was added as a slide, and the chapter author's optional list (Number of partitions, the Row order tab, Unstandardized features, the bisector algebra, the unequal-prior shift, the outlier demonstration, the Beyond callout) stays as before: Number of partitions, Unstandardized features and Outliers are optional slides, the Row order tab is kept as a chapter tab on a core slide, the bisector algebra is on the core Perpendicular bisector slide, the unequal-prior shift is in the notes only, and the Beyond callout is not used. (Superseded by the proofread round below.)

## Refresh note 2 (2026-11-29, after the deck proofread; chapter unchanged at hash `97e6046ef6a7fddb9e839be40f8b9b39`)

**Changed.** Limitations is now a core slide (1.5 minutes), and a new optional slide, Within-cluster variation: derivation (1.5), follows Within-cluster sum of squares, so the deck is 44 slides (30 core content slides, four optional, the agenda, eight transitions and the title); **core 41.5 minutes, optional 5.0, 46.5 in all**; the drop order is Unstandardized features, Number of partitions, Outliers, Within-cluster variation: derivation, and entry numbers from 11 on moved up by one. Also: the Outliers and Limitations "if dropped" sentences moved (Outliers on Limitations; the Limitations sentences are no longer a drop note); Hartigan-Wong removed from the Multiple starts notes; the LDA prior-shift formula has the absolute value; the Elbow bullet says WSS never rises; the chain display uses square brackets around its argument lists; `x` and `seed` are defined in the notes of the code slides; the Euclidean distance slide has a bullet saying K-means uses its square; the agenda note now says which core slides it omits; the Steps list is at 0.7em; the outline's counts are corrected (16 figures in tabs, five code slides carrying six chunks, three conclusion paragraphs), and the figure table's heights are the trimmed heights.

**Declined.** Headings with prepositions (`Number of partitions`, `Number of clusters`, `Within-cluster sum of squares`) mirror the chapter's own headings and are kept; no agenda lines were added; the mostly-empty slides stay (the figure slides are already centered, the text slides follow the minimal-words rule); the tutor entry (Important 3) is the assistant's; the stray `.html` and `_files` (M1) are left for the instructor to delete, as reported.

## Refresh note 3 (2026-12-03, chapter hash `15529166702889b83523ed532bc21d09`)

After the 2026-11-30 class. **Changed in the chapter:** the Iterations figure is now four tabs, Round 1 to Round 4 (`round-1-figure` to `round-4-figure`, 5.5 by 4.2 in, legend below, one round each), followed by the Within-cluster sum of squares tab, instead of one faceted figure (`iterations-figure`, no longer used). **Changed in the deck:** the Iterations slide's tabset (tabs Round 1 to Round 4 and Within-cluster sum of squares) and its notes; the figure table row (tick 14.8 px by the formula, not measured on the live render). The count of rounds (4) is checked in the chapter's `iterations` chunk. The old `iterations-figure-1.png` is a stale file in `_freeze/`.

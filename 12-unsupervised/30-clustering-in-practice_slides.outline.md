# Slide outline: Clustering in Practice

(drafted 2026-11-29 against the proofread chapter, refreshed the same day after the deck proofread (see the refresh note at the end), freeze hash `24358b6750c9122900a44f9429e5f565`)

Outline for `30-clustering-in-practice_slides.qmd` (Fri 2026-12-04, the last of three lectures on clustering, examined on the final; ISLR2 Section 12.4.3 and the clustering part of the Chapter 12 lab). **This file is the spec; the deck is built from it, and this file describes the deck as it stands.** Edit it freely and ask for the deck to be refreshed.

Drafted against `30-clustering-in-practice.qmd`; the deck's `derived-from` comment reads `@ uncommitted` because the chapter is not yet committed (the publish step replaces it). The frozen output `_freeze/12-unsupervised/30-clustering-in-practice/execute-results/html.json` is current: its recorded `hash` (`24358b6750c9122900a44f9429e5f565`) equals the md5 of the chapter file as it stands, which already carries the "Slides for this lecture" link, so the chapter was not edited.

**What the deck is.** 46 slides including the title: the agenda, eight transitions (two of them optional), 36 content slides (the last is the Conclusion), nine of them optional. The chapter's `## Scat measurements`, `## Researcher decisions`, `## Number of clusters`, `## Stability`, `## Validation`, `## Principal component scores`, `## Clustering and classification` and `## Reporting` are the eight parts (each a transition slide). It reuses all 19 PNGs in the chapter's freeze directory (14 of them as the tabs of five tabsets, the other five as single figures), four tables copied from the frozen markdown (the decisions table, the ARI-with-species table, the principal-component table and the comparison table), and five code slides: `reference-fit`, `ari-check`, `silhouette-scratch` with `silhouette-package`, `stability-settings` with `stability`, and `lda` (optional); three console-only slides without code (`scat-missing` with `scat-data`, `k2-species` and `reference-species`). The deck has no new content: every `show:` is a figure, table, equation, code chunk or console printout the chapter already has, or a list cut from the chapter's own sentences. One running example, `modeldata::scat` (101 complete scats, six measurements, $p = 6$, no response; the species is used only to validate).

**Timing.** One full 50-minute period on Fri 2026-12-04. **The core slides come to 43.5 minutes** at the estimates below (agenda 0.5; entries 1 to 4 at 0.5 + 1 + 1 + 1.5 = 4; entries 5, 6, 7, 9, 11 and 12 at 1.5 + 1 + 3.5 + 2.5 + 2 + 2.5 = 13; entries 13, 14, 16, 17, 18, 19 and 20 at 1 + 1.5 + 2.5 + 1.5 + 1.5 + 1.5 + 1 = 10.5; entries 21 to 23 at 1 + 1.5 + 2.5 = 5; entries 24 to 27 at 1 + 1 + 1.5 + 3 = 6.5; entries 34 and 35 at 1.5 + 1.5 = 3; entry 36 at 1; 0.5 + 4 + 13 + 10.5 + 5 + 6.5 + 3 + 1 = 43.5). The Silhouette part (entries 16 to 20) takes 8 of them and the Partitions to Agreement table sequence (entries 7, 9, 11, 12) takes 10.5. **The nine optional slides add 13.5 minutes** (Adjusted Rand index: expected pairs 1, Permuted data: stability 1.5, the three slides of Principal component scores 1.5 + 1.5 + 1.5, Partitions: features and K 1.5, Within-cluster variation: proof 1.5, the two slides of Clustering and classification 2 + 1.5), 57.0 in all, which is over the period. So the core leaves 6.5 minutes of the 50, and optional slides are added only as time remains. The eight transitions are counted as zero minutes.

**Drop order, the first to drop first**, with what to say in place of each dropped slide (the words are in the speaker notes of the core slide named, so the instructor has them in the room):

1. Adjusted Rand index: expected pairs (entry 10, 1): the derivation of $E_{\text{pairs}}$ (the formula itself, without its derivation, is on the core two-checks slide, entry 11). **If dropped, say on Adjusted Rand index**: a given pair is together in the second partition with probability $\sum_l\binom{n_{\cdot l}}{2}/\binom{n}{2}$ whatever the first partition does with it, so the expected number together in both is $\sum_k\binom{n_{k\cdot}}{2}\sum_l\binom{n_{\cdot l}}{2}/\binom{n}{2}$. The label on the core slide already defines $E_{\text{pairs}}$ in words.
2. Permuted data: stability (entry 28, 1.5): the Stability tab of the chapter's Permuted data figure. **If dropped, say on Permuted data**: the scats' median subsample ARI at $K = 3$ is higher than that of every permuted data set, yet the mean over the permuted data sets of the median ARI is largest at $K = 6$, and on single permuted data sets it reaches 0.93, because the cut follows the shape of the cloud of points.
3. Principal component scores (entries 29 to 31, 4.5, with its transition): the whole section. **If dropped, say on Checklist, under Features**: clustering on all $p$ scores is the clustering of the standardized features (an orthogonal transformation preserves every Euclidean distance), and on the first $M$ scores it is a different choice of features that changes the partition.
4. Partitions: features and K (entry 8, 1.5): the Raw units, Size only and K = 4 tabs. **If dropped, say on Agreement table**: in raw units the partition is driven by `Mass` and `Diameter` (the largest standard deviations), and size alone gives different groups again; the table has all three rows.
5. Within-cluster variation: proof (entry 15, 1.5): the argument that WSS never increases in $K$. **If dropped, say on Within-cluster variation: WSS**: split one cluster into two and each part's sum of squares about its own mean is at most that about the old centroid, so $K + 1$ clusters do at least as well, and $K = n$ gives 0; an elbow is a judgment read from a picture.
6. Clustering and classification (entries 32 and 33, 3.5, with its transition): the whole section. **If dropped, say on Description, not discovery**: a classifier answers a different question (it predicts known labels, a clustering describes groups in the features); LDA's leave-one-out error rate is 21% against 45% for the most common species, and its ARI with the species is 0.48 where the reference clustering's is 0.23.

Dropping the first three frees 7.0 minutes; keeping the last three costs 6.5. No agenda line is skipped when any optional slide is dropped (the two optional sections have no agenda lines). **The core stands without any optional slide:** nothing on a core slide refers to an optional slide, except the sentence in the notes of Partitions that points to the next slide's extra tabs.

**Choices to flag.** (a) **The learning objective about principal component scores and the classifier comparison rests on optional slides**, as asked: the two whole sections (Principal component scores, 4.5 minutes; Clustering and classification, 3.5 minutes). Their sentences are in the notes of Checklist and of Description, not discovery so the instructor can say them; **whether that objective stays in scope for the final is the instructor's decision**, and the Conclusion slide leaves both out (its notes name them as coming from optional slides). (b) **Two chapter tabsets are split so that an optional tab can drop whole.** Partitions has the four core tabs (Reference, Complete linkage, Average linkage, K = 2) on one slide and the three optional tabs (Raw units, Size only, K = 4) on the next; Permuted data has Clusters and Silhouette, and Stability is its own slide. The tabs are therefore in a different order from the chapter's. (c) **Missing values is a core slide of two console printouts** (the `scat-missing` and `scat-data` outputs, no code, no prose), kept because the chapter says a report must state how missing values were handled; the 7 gray foxes among the 9 dropped scats are in its notes. (d) **Code slides.** `ari-check` shows the two calls and their printouts without the `ari` function (the chapter's open `ari` chunk, ten lines with its comment, is not a slide because the brief's core is "the formula and the two checks"; if the instructor wants it live, add a slide). `silhouette-scratch` with `silhouette-package` and `stability-settings` with `stability` each share one slide (about 16 lines at `code-med`). The chapter's open `scat-features` chunk (two lines, no output) has no slide: the Features slide is the equation. (e) **The four-observation arithmetic** on Adjusted Rand index: two checks ($E_{\text{pairs}} = 2 \times 3/6 = 1$, ARI $= (1 - 1)/(2.5 - 1) = 0$, Rand index $3/6$) is the chapter's hand-written arithmetic for the toy example, copied, not a chunk's output (the chunk prints only the ARI, 0). (f) **Not on any slide, in the notes only:** the Kaufman and Rousseeuw rule of thumb for the average silhouette width (0.25 and 0.50) and the reading of $s_i$ (between -1 and 1; near 1, near 0, negative), the bootstrap versus subsample remark, the percentages (21%, 19%, 17%, 6% drops of WSS; 27% and 59% of subsamples below 0.5 and 0.8), the permuted-data ranges, the ARI-with-species range, and every number of the Missing values prose. (g) The two `Beyond this course` callouts (gap statistic and other indices; model-based, density-based and consensus clustering and imputation) and every collapsed `### Code` callout are used nowhere. (h) **The Conclusion has six items** from the chapter's `## Conclusion`, no example numbers, and leaves out the principal-component and classifier sentences (optional slides). (i) **The `\boldsymbol{\Phi}` of Preserved distances is the chapter's**; the chapter has no `\hat`, so `\widehat` does not appear. (j) **`## Clustering and classification` has a single `###` child (Labeled scats) in the chapter, and the deck mirrors it** (its transition and two slides); the chapter's Reporting has two. The deck's "drop the whole section" logic rests on those headings, so they are left as the chapter has them.

**Chapter details that made a slide hard (for the chapter's author).** (1) The ARI formula is the chapter's single longest display and needs four symbols defined; the slide carries the whole display and four labels plus the reading of the scale, so it is the densest equation slide. (2) The decisions table has four columns and the stock table font wraps the header and the first row and runs off the slide, so all three wide tables (the two decisions tables and the comparison table) are set at 0.8em of the stock size in a wrapper `div` (the table markdown is the frozen markdown, unchanged). (3) The Partitions and Permuted data tabsets mix core and optional tabs, hence the split in Choices (b). (4) The Silhouette subsection has two code chunks (from the definition and from the package) that print the same five values; one slide shows both. (5) The Subsamples paragraph before the loop carries both a procedure and the bootstrap remark; the slide is the three steps, and the remark is in the notes. (6) The `Missing values` subsection's evidence is in prose around two small printouts, so the slide is the printouts and the notes carry the prose. None of these is a defect of the notes.

**Code slides.** Entries 6 (`reference-fit`), 11 (`ari-check`), 17 (`silhouette-scratch` and `silhouette-package`), 22 (`stability-settings` and `stability`) and 32 (`lda`, optional). Each shows the chunk's source copied verbatim from the chapter (without the `#|` lines) in a ` ```r ` block, which is not executed, followed by the chunk's console output copied verbatim from the frozen markdown in a plain ` ``` ` block (including the trailing space the chapter's `summary()` line carries). Where a chunk prints more than once (`ari-check`), the printouts are joined in one block in the order of the calls. Nothing is trimmed, including comments and `set.seed(seed)`. The code uses `X`, `km`, `n`, `seed`, `ari` and `scat`, which the chapter defines in earlier chunks; as in the first lecture they are not on the slide. The console-only slides (entries 2, 20 and 25) copy the printouts verbatim into plain blocks at a larger size.

**Display punctuation and symbols.** Every display keeps the chapter's trailing comma or period where it has one; the chapter has no `\hat`, so `\widehat` does not appear. **Every equation comes whole before its symbol list**, and each symbol is a short label; on Silhouette the chapter's two displays ($a_i$ and $b_i$, then $s_i$) are both on arrival and the labels come one per click. The numbers quoted on slides are the frozen markdown's: 101 and 110 (Data), the printouts, the two tables and the 2 x 3/6 arithmetic; every other number is in the notes only.

**Response variable and explanatory variables.** The Data slide is the structured list asked for: Observations, Response (none; `Species` used only to validate), Explanatory variables ($p = 6$) with three sub-bullets (the measurements grouped as the chapter groups them), then the count of scats (101 of 110) after a gap.

**Figure legibility.** Effective tick size is 8.8/72 times the rendered display height in px over the figure height in inches (14 px or more is the target). `auto-stretch: false` is set so that a requested height is not capped, and every figure is requested at 580 px (`height=580` for single figures, `.sq-tabs` with `max-height: 580px` for tabs), which renders at 522 px in a 1280 by 720 window in Chrome. The ticks below are **measured** on the live render (rendered image height over the PNG's pixel height, times the native 23.47 px tick). The 4.5 in figures reach 14.2 px; the 4.0 in figures reach 16.0 px, so none needs to be shortened. The tab bars are pulled up by 40 px so the 4.5 in figures end at the footer line. The grid lines of every figure are even; every distribution figure in the chapter is a violin.

| Figure | Height (in) | Set display height (px) | Rendered height (px) | Tick (px), measured |
|:--|--:|--:|--:|--:|
| `species-pc-figure`, `species-iso-figure`, `partition-reference/complete/average/k2-figure` (tabs, `.sq-tabs`) | 4.5 | 580 | 522 | 14.2 |
| `partition-raw/size/k4-figure`, `pc-reference/m1/m2-figure` (tabs, `.sq-tabs`, optional) | 4.5 | 580 | 522 | 14.2 |
| `perm-cluster-figure` (tab, `.sq-tabs`; 8 in wide, 928 px wide on the slide) | 4.5 | 580 | 522 | 14.2 |
| `silhouette-figure` (`height=580`, centered) | 4.5 | 580 | 522 | 14.2 |
| `elbow-figure`, `avg-sil-figure`, `stability-figure`, `perm-stab-figure` (`height=580`, centered) | 4.0 | 580 | 522 | 16.0 |
| `perm-sil-figure` (tab, `.sq-tabs`) | 4.0 | 580 | 522 | 16.0 |

## How to read an entry

Entries are numbered by content slide; the title and the transitions are not numbered, and the agenda is entry 0, so the deck's footer numbers (which count every slide) run higher than the entry numbers.

- **tag:** core | optional | transition, with the timing in minutes
- **show:** the type (equation, figure, table, tabset, code, console, none) and the asset
- **words:** the only prose on the slide; omitted on figure and tabset slides
- **reveal:** what appears on each click
- **say:** speaker notes, never on the slide (the notes in the deck carry the full wording)
- **note:** build and provenance details

---

## 0. Today

- **tag:** core (0.5)
- **show:** none, a nested bulleted list in two columns
- **words:** Scat measurements (Data, Missing values, Features, Species); Researcher decisions (Four decisions, Partitions, Adjusted Rand index, Agreement table); Number of clusters (Within-cluster variation, Silhouette, Average silhouette width); Stability (Subsamples, Varying K); Validation (Internal and external validation, Permuted data); Reporting (Checklist, Description, not discovery)
- **say:** distilled from the chapter's six learning objectives; the timing, the drop order, the optional slides and the left-out items are in the notes
- **note:** two columns at 0.85em (two parts left, four right, ending at about 570 px of 720). The two optional sections have no agenda lines, nor do the four optional slides inside core parts, so no agenda line is skipped when an optional slide is dropped.

# Scat measurements

- **tag:** transition (0)
- **say:** the chapter's Question and Data paragraphs (do the measurements of the scats fall into groups, and are the groups the species)

## 1. Data

- **tag:** core (0.5)
- **show:** none, the structured list (Observations; Response: none, `Species` only to validate; Explanatory variables with three sub-bullets; Scats: 101 of 110)
- **say:** `modeldata::scat`, 110 scats from coastal California, species by DNA; no response; the variables left out (`Taper`, `TI`, `Age`, `Number`) are in the next slide's notes
- **note:** the chapter's `### Data`; 101 and 110 are inline R in the chapter (the printout of Missing values gives 101).

## 2. Missing values

- **tag:** core (1)
- **show:** console — the `scat-missing` and `scat-data` printouts (missing counts; scats by species), two plain blocks at 1.3em, no code
- **say:** `Taper` and `TI` missing for 17 scats each, so left out; `Age` and `Number` are integer-valued; 9 scats lack one of the six, so the complete cases are $n = 101$; the dropped scats are 7 gray foxes, 1 bobcat and 1 coyote, so the gray foxes fall from 25 to 18, and the dropped gray foxes have a much higher median `CN`; a report must say so
- **note:** see Choices (c); the numbers are inline R, quoted from the frozen markdown.

## 3. Features

- **tag:** core (1)
- **show:** equation — $x_{ij} = (v_{ij} - \bar v_j)/\text{sd}_j$, whole, then three labels
- **reveal:** the display on arrival, then one bullet per click
- **say:** `Mass` enters as its base-10 logarithm (its largest value is 57 times its smallest); divisor $n - 1$, as `scale()`; feature versus explanatory variable
- **note:** verbatim display with its trailing comma; the chapter's `scat-features` chunk has no slide.

## 4. Species

- **tag:** core (1.5)
- **show:** tabset — `species-pc-figure` (Principal components) and `species-iso-figure` (Isotope ratios), `.sq-tabs`
- **say:** the plane of the first two scores is used in every later figure; the gray foxes on the left, the bobcats in the middle and lower right, the coyotes spread out; the clearest group is not a species but 8 coyote scats with high `d13C` or `d15N`; from here on the species is hidden from every clustering
- **note:** the chapter's `### Species`; the loadings and the 8 are inline R.

# Researcher decisions

- **tag:** transition (0)
- **say:** each step of a clustering is a choice the data do not make; this part lists them, moves one at a time, and measures the movement with the adjusted Rand index

## 5. Four decisions

- **tag:** core (1.5)
- **show:** none, the four decisions as an ordered list, then the term researcher degrees of freedom
- **reveal:** one decision per click (`.incremental`), then the closing line on one more click
- **say:** the chapter's four decisions; the correlation-based dissimilarity $1 - r(x_i, x_{i'})$ ($r$ the correlation, defined on the slide) suits features on a common scale and is here only to show an effect; with no response there is no test error to settle them
- **note:** the chapter's `### Four decisions`, items shortened.

## 6. Four decisions: reference

- **tag:** core (1)
- **show:** code — chunk `reference-fit` and its printout (`[1] 47 41 13`), `code-med`, then one bullet defining the reference clustering
- **say:** K-means on the six standardized features with $K = 3$, chosen because the data contain three species, which is outside knowledge a report must state and which makes the reference less than neutral when compared with the species
- **note:** verbatim source and printout.

## 7. Partitions

- **tag:** core (3.5)
- **show:** tabset — `partition-reference-figure`, `partition-complete-figure`, `partition-average-figure`, `partition-k2-figure` (tabs Reference, Complete linkage, Average linkage, K = 2), `.sq-tabs`
- **say:** one decision changed at a time, drawn on the principal component plane; clusters numbered by increasing mean first score; the reference puts cluster 3 in the upper right, 13 coyote scats, the high-isotope coyote cluster; complete linkage sizes 86, 11, 4; average linkage puts almost every scat in one cluster (97, 3, 1); with $K = 2$ the high-isotope coyote cluster has 14 scats
- **note:** the chapter's `### Partitions` figure without its three optional tabs.

## 8. Partitions: features and K

- **tag:** optional (1.5), the fourth to drop
- **show:** tabset — `partition-raw-figure`, `partition-size-figure`, `partition-k4-figure` (tabs Raw units, Size only, K = 4), `.sq-tabs`
- **say:** in raw units the partition follows `Mass` and `Diameter`; size alone gives different groups again; **if dropped, say** this on Agreement table
- **note:** see Choices (b).

## 9. Adjusted Rand index

- **tag:** core (2.5)
- **show:** equation — the chapter's ARI display, whole, then six labels (the two partitions $C_1, \ldots, C_K$ and $C'_1, \ldots, C'_{K'}$; $n_{kl}$; the row and column totals; the pairs together in both; $E_{\text{pairs}}$ in words, its formula on entry 11; the scale)
- **reveal:** the display on arrival, then one bullet per click
- **say:** cluster numbers are arbitrary labels and the two partitions can have different $K$, so compare on pairs; the two partitions are $C_1, \ldots, C_K$ and $C'_1, \ldots, C'_{K'}$; the first denominator term is the average of the two counts and equals the numerator's sum for identical partitions; the unadjusted Rand index is not near 0 for unrelated partitions; **if Adjusted Rand index: expected pairs is dropped, say** the derivation of $E_{\text{pairs}}$
- **note:** verbatim display with its trailing period; the notes carry the pair counts and the normalization remark.

## 10. Adjusted Rand index: expected pairs

- **tag:** optional (1), the first to drop
- **show:** equation — a lead line with the probability $\sum_l\binom{n_{\cdot l}}{2}/\binom{n}{2}$, then the chapter's $E_{\text{pairs}}$ display
- **reveal:** the lead line on arrival, the display on one click
- **say:** the probability is the same whatever the first partition does with the pair, so the expected number together in both is the first partition's count times it
- **note:** the chapter's `$E_{\text{pairs}}$` display, verbatim with its trailing period (the same display is on entry 11, which is core); the lead line is the chapter's sentence with its inline probability, so this slide adds the derivation only.

## 11. Adjusted Rand index: two checks

- **tag:** core (2)
- **show:** equation and code — the chapter's $E_{\text{pairs}}$ display on top (0.8em), then chunk `ari-check` (two calls) with its two printouts joined in one block (`[1] 1`, `[1] 0`), `code-med`, then one line of arithmetic for the four-observation check
- **say:** the formula behind the first learning objective (the expected number of pairs together in both under a random second partition; derivation on the optional slide); relabeling changes nothing; for $(1, 1, 2, 2)$ against $(1, 1, 1, 2)$, one pair together in both, 2 pairs in the first and 3 in the second, so $E_{\text{pairs}} = 1$ and the ARI is 0 though the Rand index is $3/6$; the function `ari` is the chapter's ten-line chunk, not on a slide
- **note:** see Choices (d) and (e); the display is verbatim with its trailing period, the same one as entry 10.

## 12. Agreement table

- **tag:** core (2.5)
- **show:** table — the chapter's decisions table, copied from the frozen markdown, in a 0.8em wrapper
- **say:** each row changes one decision of the reference clustering; the ARI with the reference ranges from 0.00 (average and single linkage) to 0.76 (standardized with `Mass` not logged, and $K = 4$); no row is correct and the others wrong; **if Partitions: features and K is dropped, say** the raw-units and size-only sentences
- **note:** the chapter's `decision-table-show` output, verbatim; the ARI range is inline R.

# Number of clusters

- **tag:** transition (0)
- **say:** how to choose $K$: why WSS cannot, and the silhouette width, whose average is one criterion

## 13. Within-cluster variation

- **tag:** core (1)
- **show:** equation — the chapter's WSS display under a lead line ($K = 1, \ldots, 10$), whole, then three labels
- **reveal:** lead line and display on arrival, then one bullet per click
- **say:** as in the K-means lecture; `tot.withinss`
- **note:** the chapter's first paragraph of `### Within-cluster variation`; verbatim display with its trailing comma.

## 14. Within-cluster variation: WSS

- **tag:** core (1.5)
- **show:** figure — `elbow-figure`, the figure alone, centered, `height=580`
- **say:** the curve falls at every step (21%, 19%, 17%, then smaller, 6% from 9 to 10) and bends gradually, with no sharp elbow; an elbow is a judgment read from a picture; WSS cannot choose $K$ because its minimum never increases; **if Within-cluster variation: proof is dropped, say** the splitting argument
- **note:** the chapter's figure; the percentages are inline R.

## 15. Within-cluster variation: proof

- **tag:** optional (1.5), the fifth to drop
- **show:** none, four statements (split a cluster; each part's sum of squares; $K + 1$ clusters do at least as well, $K = n$ gives 0; the elbow)
- **reveal:** one bullet per click (`.incremental`)
- **say:** the chapter's paragraph; a computed K-means curve can rise slightly because K-means finds a local minimum, but the criterion it estimates does not
- **note:** the chapter has no heading for the proof; the title is derived from its subsection.

## 16. Silhouette

- **tag:** core (2.5)
- **show:** equation — the chapter's two displays ($a_i$ and $b_i$; $s_i$) under a lead line, whole, then five labels ($d$, $a_i$, $b_i$, $s_i$, the average silhouette width)
- **reveal:** lead line and both displays on arrival, then one bullet per click
- **say:** a criterion for $K$ must penalize clusters that are close to each other, not only reward tight ones; $s_i$ lies between -1 and 1 (near 1, much closer to its own cluster; near 0, between two; negative, closer to another); the $K$ with the largest average is a candidate
- **note:** verbatim displays with their trailing commas; the chapter's inline $\bar s = \frac{1}{n}\sum_i s_i$ is a label.

## 17. Silhouette: code

- **tag:** core (1.5)
- **show:** code — chunks `silhouette-scratch` and `silhouette-package` with their printouts (the same five values twice), `code-med`
- **say:** the width of scats 1 to 5 from the definition, then `cluster::silhouette()` gives the same values in `sil_width`
- **note:** see Choices (d).

## 18. Silhouette: widths

- **tag:** core (1.5)
- **show:** figure — `silhouette-figure`, centered, `height=580`
- **say:** one bar per scat, sorted within cluster; average 0.21; 3 of 101 scats negative; mean width largest in cluster 2 (0.23) and smallest in cluster 1 (0.18); no width exceeds 0.42, far from values near 1
- **note:** values inline R.

## 19. Average silhouette width

- **tag:** core (1.5)
- **show:** figure — `avg-sil-figure`, centered, `height=580`
- **say:** largest at $K = 2$ (0.35), next at $K = 4$ (0.22), and 0.21 at $K = 3$; all are low; the Kaufman and Rousseeuw rule of thumb: 0.25 or less no substantial structure, 0.26 to 0.50 weak structure that could be artificial, so only $K = 2$ reaches the weak band
- **note:** the rule of thumb is in the notes only.

## 20. Average silhouette width: species

- **tag:** core (1)
- **show:** console — the `k2-species` printout (the $K = 2$ clusters against the species), one plain block at 1.6em, no code
- **say:** the silhouette's choice of $K = 2$ has a smaller cluster that is the high-isotope coyote cluster, 14 scats, all coyotes; the criterion found the clearest group in the scatterplots, a group within one species, and nothing that separates bobcats from gray foxes
- **note:** verbatim printout; the chapter now numbers the clusters as the K = 2 tab of Partitions does (the 14-coyote cluster is cluster 2 in both).

# Stability

- **tag:** transition (0)
- **say:** if the same groups exist in the population, a clustering of a somewhat different sample should find them again

## 21. Subsamples

- **tag:** core (1)
- **show:** none, the three steps as an ordered list, then one closing line
- **reveal:** one step per click (`.incremental`), then the closing line on one more click
- **say:** 80% is a convention; $B$ is the number of subsamples (in earlier lectures bootstrap samples and trees); bootstrap samples repeat observations (a copy is at dissimilarity 0; K-means counts it twice), so subsample without replacement; the features are standardized once on all $n$ scats
- **note:** the chapter's `### Subsamples` procedure.

## 22. Subsamples: code

- **tag:** core (1.5)
- **show:** code — chunks `stability-settings` and `stability` with the `summary()` printout, `code-med`
- **say:** $B = 100$, 80% of the scats, reference clustering with $K = 3$; the 100 ARI values run from 0.2282 to 1.0000 with median 0.7684
- **note:** see Choices (d); the printout keeps the trailing space of the chapter's `summary()` header.

## 23. Varying K

- **tag:** core (2.5)
- **show:** figure — `stability-figure` (violins of the ARI for $K = 2, \ldots, 6$), centered, `height=580`
- **say:** median ARI 1.00, 0.77, 0.96, 0.52, 0.61 for $K = 2$ to 6; the median hides the shape at $K = 2$ (27% of subsamples below 0.5); at $K = 3$, 59% below 0.8, so the reference is less stable than $K = 4$; a cluster that appears in some subsamples and not others is a feature of the sample and should not be reported; stability is necessary, not sufficient
- **note:** values inline R; the figure is a violin.

# Validation

- **tag:** transition (0)
- **say:** internal against external validation, the reference clustering against the species, and what a clustering of data with no groups looks like

## 24. Internal and external validation

- **tag:** core (1)
- **show:** none, two bold-led statements
- **reveal:** one bullet per click (`.incremental`)
- **say:** internal: from the features alone (WSS, silhouette widths, stability), always available, says only how well the clusters fit the features; external: against labels recorded independently (the DNA species) by the ARI, possible here only because of the DNA; a clustering is used when there are no labels, so external validation is rarely possible
- **note:** the chapter's first paragraph of `### Internal and external validation`.

## 25. Reference clustering and species

- **tag:** core (1)
- **show:** console — the `reference-species` printout, one plain block at 1.6em, no code
- **say:** the next slide gives the ARI with the species of every clustering of the decisions table
- **note:** verbatim printout; the title is derived (the chapter introduces it with "The reference clustering against the species:").

## 26. ARI with species

- **tag:** core (1.5)
- **show:** table — the chapter's `external-table` output, copied from the frozen markdown, in a 0.8em wrapper
- **say:** no clustering recovers the species well: the reference 0.23, the other rows 0.06 to 0.22, and K-means at most 0.27 across $K = 2, \ldots, 10$ (at $K = 5$); the internal criteria preferred $K = 2$ and the high-isotope coyote cluster; the species are not the dominant structure in these measurements
- **note:** verbatim table; the numbers are inline R.

## 27. Permuted data

- **tag:** core (3)
- **show:** tabset — `perm-cluster-figure` (Clusters) and `perm-sil-figure` (Silhouette), `.sq-tabs`
- **say:** permute each feature's column separately, so every feature keeps its distribution and the associations are destroyed; K-means cuts permuted data into three clusters as readily as the scats; at $K = 3$ the permuted data sets have average silhouette widths 0.15 to 0.26 against 0.21, and 10% score at least as high, so the three clusters are only slightly better separated than unrelated features; the scats stand clearly above only at $K = 2$ (by 0.17), the margin is 0.03 at $K = 3$ and 4, and from $K = 5$ on the permuted data score as high or higher; 20 permutations, so the percentages are rough; **if Permuted data: stability is dropped, say** that at $K = 3$ the two criteria disagree (the scats' median subsample ARI is above that of every permuted data set) and the median-ARI comparison
- **note:** the chapter's `### Permuted data` figure without its Stability tab; see Choices (b).

## 28. Permuted data: stability

- **tag:** optional (1.5), the second to drop
- **show:** figure — `perm-stab-figure`, centered, `height=580`
- **say:** the scats' median ARI at $K = 3$ (0.77) is higher than that of every permuted data set, but averaged over the permuted data sets the median ARI is largest at $K = 6$ (0.67) and reaches 0.93 on single permuted data sets: the cut follows the shape of the cloud of points; so at $K = 3$ the two criteria disagree
- **note:** the third tab of the chapter's Permuted data figure.

# Principal component scores

- **tag:** transition (0), optional with the section
- **say:** the scores of the plane drawn throughout can themselves be the features of a clustering; if the section is dropped, say the Checklist sentences

## 29. Score-based clustering

- **tag:** optional (1.5), the third to drop (with entries 30 and 31)
- **show:** tabset — `pc-reference-figure`, `pc-m1-figure`, `pc-m2-figure` (tabs Standardized features, M = 1, M = 2), `.sq-tabs`
- **say:** with $M = 1$ the clusters are three bands of the first score; with $M = 2$ regions of the plane, drawn as K-means sees them; the reference clustering has a few scats among another cluster's on this plane because it also separates along directions the plane does not show
- **note:** the chapter's `### Score-based clustering`.

## 30. Preserved distances

- **tag:** optional (1.5)
- **show:** equation — the chapter's distance display, whole, then two labels ($z_i$, $\boldsymbol\Phi$)
- **reveal:** the display on arrival, then one bullet per click
- **say:** keeping all $p$ components changes nothing; an orthogonal transformation preserves every Euclidean distance; keeping $M < p$ drops the last $p - M$ components' terms from every squared distance
- **note:** verbatim display with its trailing period, including the chapter's `\boldsymbol{\Phi}`.

## 31. Preserved distances: first M scores

- **tag:** optional (1.5)
- **show:** table — the chapter's `pc_table` output, copied from the frozen markdown
- **say:** distances on all $p$ scores and on the features agree to within $2.7 \times 10^{-15}$; all $p$ scores give ARI 1.00 with the reference; the first $M = 2$ scores carry 55% of the variance and give ARI 0.63 with the reference; clustering on scores is one more feature decision; **if the section is dropped, say** the Features sentence on Checklist
- **note:** verbatim table.

# Clustering and classification

- **tag:** transition (0), optional with the section
- **say:** the species is recorded for every scat, so the same features can train a classifier; if the section is dropped, say the sentences on Description, not discovery

## 32. Labeled scats

- **tag:** optional (2), the last to drop (with entry 33)
- **show:** code — chunk `lda` and its confusion table, `code-med`
- **say:** LDA of the species on the six standardized features, with leave-one-out error (`CV = TRUE`)
- **note:** verbatim source and printout.

## 33. Labeled scats: comparison

- **tag:** optional (1.5)
- **show:** table — the chapter's `compare_table` output, copied from the frozen markdown, in a 0.8em wrapper
- **say:** the two methods answer different questions; LDA is told the species (leave-one-out error 21%, ARI 0.48), K-means is not (32% by resubstitution, ARI 0.23), and always predicting the most common species gives 45%; two clusters get the label bobcat, so gray fox is never predicted; when labels exist and the goal is to predict them, a classifier is the right tool
- **note:** verbatim table; the numbers are inline R.

# Reporting

- **tag:** transition (0)
- **say:** what a report of a clustering must state, and what a clustering is and is not evidence of

## 34. Checklist

- **tag:** core (1.5)
- **show:** none, the seven items of the chapter's checklist
- **say:** a clustering is reproducible and interpretable only if the report states these; in this lecture the reference clustering used outside knowledge to choose $K$ and the complete cases removed 7 gray foxes, 1 bobcat and 1 coyote; **if Principal component scores is dropped, say** the Features sentence (all $p$ scores are the standardized features, an orthogonal transformation preserving every Euclidean distance; the first $M$ are a different choice)
- **note:** the chapter's bullets, shortened; static (no reveal).

## 35. Description, not discovery

- **tag:** core (1.5)
- **show:** none, four statements
- **reveal:** one bullet per click (`.incremental`)
- **say:** the chapter's paragraph: a description of a sample under the analyst's choices; always $K$ clusters; not evidence of natural kinds; clusters of people are labels the analysis created; **if Clustering and classification is dropped, say** the classifier sentences
- **note:** the chapter's `### Description, not discovery`.

## 36. Conclusion

- **tag:** core (1)
- **show:** none, six takeaways from the chapter's `## Conclusion`
- **say:** the chapter's conclusion paragraphs (the principal-component and classifier sentences are marked as coming from optional slides) and its closing sentence: this lecture closes the three clustering lectures
- **note:** no example numbers; see Choices (h).

## Refresh note (2026-11-29, chapter hash `24358b6750c9122900a44f9429e5f565`)

After the deck proofread and the chapter's edits. **Changed in the deck:** the Average silhouette width: species printout (re-copied from the frozen markdown: the 14-coyote cluster is cluster 2, as in the K = 2 tab); the notes of Preserved distances: first M scores and Checklist ("An orthogonal transformation preserves every Euclidean distance", the chapter's new wording); the serial commas of the chapter's quoted wording (the Species notes, the Checklist slide bullets, the Conclusion notes); the $E_{\text{pairs}}$ display, which is now on the core slide Adjusted Rand index: two checks (core 2 minutes, was 1.5) as well as on the optional slide (so the core shows the formula behind "compute the ARI from its formula" and the derivation stays optional); the Partitions notes ("If Partitions: features and K is kept, the next slide has three more tabs"); the Permuted data notes (the claim that the two criteria disagree moved into the "If Permuted data: stability is dropped, say" text); the Subsamples closing line ("the more of them near 1", $B$ subsamples); the Within-cluster variation: proof line ("the minimum WSS never increases"); the labels of Adjusted Rand index (the two partitions $C_1, \ldots, C_K$ and $C'_1, \ldots, C'_{K'}$ defined) and of Four decisions ($r$ the correlation; the linkage between clusters); the `summary()` printout's trailing space (now verbatim); the comparison table at 0.8em like the other two wide tables; the header CSS, with the unused rules (`.round-tabs`, `.code-small`, `.code-wrap` and the `.columns pre` rules) removed. **Totals:** 46 slides; core 43.5 minutes (agenda 0.5 plus 27 content slides); optional 13.5; 57.0 in all; the core leaves 6.5 minutes; dropping the first three optional items frees 7.0, so the whole deck minus them is exactly 50.0. **Declined:** the single `###` under `## Clustering and classification` (Choices (j)); the stray `12-unsupervised/shot.sh` is not this deck's file and was not touched.

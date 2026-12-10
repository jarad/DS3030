# Slide outline: Post-Exam 2 review

(rebuilt 2026-12-09, refreshed 2026-12-10 from the revised chapter)

Outline for `20-after-exam-2_slides.qmd`, a 50-minute review class on everything taught after Exam 2, ahead of the final. **This file is the spec; the deck is built from it, and this file describes the deck as it stands.** Edit it freely and ask for the deck to be refreshed.

**What the deck is.** 49 slides: the title, the agenda (`Today`), five transitions, 41 content slides (tabsets count as one) and the Conclusion. It distills one notes chapter, `review/20-after-exam-2.qmd`: every figure, table, number and equation on a slide comes from that chapter's frozen output (`_freeze/review/20-after-exam-2/execute-results/html.json`) or its static LaTeX, and nothing is executed. The parts, mirroring the chapter, in order: Tree ensembles (11 slides), Support vector machines (5), Bias-variance trade-off (11), Classifier comparison (5), Clustering (9).

**Provenance.** The first slide (`Today`) carries one comment, `<!-- derived-from: review/20-after-exam-2.qmd @ ed207eb -->`, left as it is for the main session to refresh after committing the chapter. The chapter's frozen `hash` (`59d65075b0ce80a719986f3552e77901`) equalled `md5 -q review/20-after-exam-2.qmd` before this refresh, so the freeze was current. The deck uses 31 of the 32 PNGs under `_freeze/review/20-after-exam-2/figure-html/`; the unused `eruptions-figure-1.png` is a leftover of an earlier version of the chapter, which the chapter no longer produces.

**What changed in this refresh.** Three new algorithm slides (Decision tree algorithm, Random forest algorithm, Boosting algorithm, each placed before that method's Fitting slide); the Averaging slide rebuilt on the chapter's variance display with its left-hand side; every clustering slide rebuilt on a random 300 of the `datasets::quakes` earthquakes (longitude and depth), with K = 3 in the fitting code; the fusion-height reading of the Cluster count notes (largest gap favors 2 clusters, the next favors 4, the gap that gives 3 is small, and the full-data sentence); the comparison table's timing column and the two timings in the notes (61 and 0.02 seconds); the Conclusion's clustering takeaway.

**Timing (target 50 minutes).** Per-slide minutes below sum to the per-part totals, checked by script: title and Today 1, Tree ensembles 9, Support vector machines 4.5, Bias-variance trade-off 16.5, Classifier comparison 7, Clustering 11, Conclusion 1: 50 minutes with no slack, so the optional slides are the slack. The three algorithm slides were made room for by lowering the minutes of the support vector data visualization (to 0.5), the Training samples slide (to 1) and the clustering slides (the Dendrogram and Partitions now need less explanation). Transitions take no time.

**Drop order if short** (cumulative minutes saved): the Study of a random forest code (entry 22, 1.0: 1.0), Tuning a support vector machine (entry 29, 1.0: 2.0), Averaging (entry 6, 1.0: 3.0), the credit Data visualization (entry 13, 0.5: 3.5), Fitting a decision tree (entry 4, 0.5: 4.0), the Decision tree algorithm (entry 3, 1.0: 5.0), and last the K-means objective (entry 35, 1.0: 6.0). The Decision tree algorithm goes late because it is the tree the later algorithm slides build on; the Decision trees lecture already covered it. The K-means objective is last because it is the only slide that defines K, C_k and WSS, which Cluster count and the Agreement table use; drop it only if the speaker says those symbols aloud.

**Not in this deck.** The chapter's `Code` callouts and helper chunks, the `compare-fits` chunk (logistic regression and the forests at every `m`, with their OOB output), the chapter's `#### Tuning` text of the three tree methods and the prose paragraphs after each tabset (all in speaker notes), the Support vector classifier's soft-margin bullets, and the long can/cannot prose of Fixed-point decomposition beyond entries 20 and 21. The chapter has no `### For example,` or `### Beyond this course` callouts, and none was used.

**Figure legibility.** Effective tick size is 8.8/72 times the display height in px over the figure height in inches (14 px or more is the target). Figure heights are the PNG heights over 192 dpi; display heights were measured in the rendered deck in headless Chrome (layout px at 1280 by 720). Every reused figure is at least 15.1 px (the lowest are the `bv-*` tabs), so none is flagged. Aligned tabsets keep the chapter's sizes and alignment (the tabs of each set share one display height).

| Figure | Height (in) | Display height (px) | Tick (px) |
|:--|--:|--:|--:|
| `season-figure`, `room-figure` (tabs) | 4.0 | 540 | 16.5 |
| `curve-tree-figure`, `curve-forest-figure`, `curve-boost-figure` (tabs) | 4.0 | 540 | 16.5 |
| `seniority-figure`, `job-figure` (tabs) | 4.0 | 540 | 16.5 |
| `sample-1-figure`, `sample-2-figure`, `sample-3-figure` (tabs) | 4.0 | 540 | 16.5 |
| `spread-small-figure`, `spread-large-figure`, `spread-forest-figure` (tabs) | 4.0 | 540 | 16.5 |
| `bv-tree-figure`, `bv-forest-figure`, `bv-size-figure`, `bv-boost-figure`, `bv-depth-figure` (tabs) | 4.2 | 520 | 15.1 |
| `err-tree-figure`, `err-svc-figure`, `err-gamma-figure`, `err-cost-figure` (tabs) | 4.0 | 540 | 16.5 |
| `compare-figure` | 3.4 | 540 | 19.4 |
| `earthquakes-figure` (new) | 4.2 | 540 | 15.7 |
| `dendrogram-figure` | 4.0 | 540 | 16.5 |
| `partition-kmeans-figure`, `partition-complete-figure`, `partition-average-figure`, `partition-single-figure` (tabs, new, 3.4 in tall) | 3.4 | 540 | 19.4 |
| `wss-figure`, `height-figure` (tabs) | 3.8 | 540 | 17.4 |

**Layout.** The front matter is the CSS block of the earlier version of this deck, trimmed to what the deck uses, plus `.two-col` (two columns for the sub-bullets of a data slide) and `.h540` and `.h520` (the display height of a tabset's figures). Every title is on one line (checked in the rendered deck: no title overflows, the longest is 37 characters). No slide overflows the 720 px height; the three algorithm slides were set at the largest size that keeps the content bottom under about 650 px (0.58 of the base size for the decision tree and boosting slides, 0.6 for the random forest slide; 0.7 overflowed to 750 to 810 px), and the boosting slide writes its step 3 equation inline.

## How to read an entry

Entries are numbered by content slide; the title and the transitions are not numbered, and the agenda is entry 0, so the deck's footer numbers (which count every slide) run higher than the entry numbers.

- **tag:** core | optional, with the timing in minutes
- **show:** the type (equation, figure, table, tabset, code, list) and the asset
- **words:** the only prose on the slide; omitted on figure and tabset slides
- **reveal:** what appears on each click
- **say:** speaker notes, never on the slide
- **note:** build and provenance details

---

## 0. Today

- **tag:** core (1)
- **show:** list, a nested bulleted list in two columns, under the title slide
- **words:** Tree ensembles (Decision trees, Random forests, Boosting); Support vector machines (Support vector classifier, Radial kernel); Bias-variance trade-off (Fixed-point decomposition, Repeated-sample study, Regression and classification curves, Flexibility knobs, Choosing flexibility); Classifier comparison (Tuned fits and test error rates, Method choice); Clustering (K-means, Hierarchical clustering, Cluster count, Agreement)
- **say:** the plan, the three datasets (hotel bookings, credit applicants, Fiji earthquakes), the timing by part and the drop order
- **note:** one top-level item per transition slide, with only the topics the deck spends slides on nested beneath it; the `derived-from` comment sits inside this slide's content

# Tree ensembles

- **tag:** transition (0)
- **show:** none (title only)
- **say:** the question of the hotel bookings, and that a forest reduces variance while boosting reduces bias
- **note:** the chapter's Hotel bookings question

## 1. Hotel bookings

- **tag:** core (0.5)
- **show:** list, a data introduction
- **words:** Response `price`; Explanatory variables ($p = 11$), one sub-bullet each (in two columns); then Training bookings: 500 and Test bookings: 1,000
- **say:** the dataset, the response, the 15,400 bookings after dropping room type b, and why n = 500
- **note:** the variable names are the chapter's `bookings` chunk and Data paragraph; 500 and 1,000 are the chapter's `$n = 500$` and "A random sample of 1,000 bookings", in the frozen markdown

## 2. Data visualization

- **tag:** core (1)
- **show:** tabset, `season-figure`, `room-figure`
- **words:** none
- **say:** the price follows the season; types g and h cost more (values in the notes)
- **note:** the chapter's heading is Training bookings, an incidental word; the title names what the slide shows

## 3. Decision tree algorithm

- **tag:** optional (1)
- **show:** list, the chapter's five numbered steps (the chapter's `#### Algorithm` of Decision trees), then the symbol list
- **words:** the five steps, with the RSS split regions and the cost-complexity criterion $C_\alpha(T)$ as written in the chapter (`\hat` written `\widehat`); six symbol labels, including $n$, the "here only" note on $s$, "$L$ later" on $|T|$ and `rpart()`'s `cp` as $\alpha$ divided by the root's RSS
- **reveal:** the symbol list on one click; the steps are whole on arrival
- **say:** greedy recursive binary splitting; pruning by cost complexity; the `cp` relation; step functions and high variance
- **note:** step 4 begins "For $\alpha \ge 0$," where the chapter says "For a tuning parameter $\alpha \ge 0$" (shortened, since the symbol list names $\alpha$ as the tuning parameter); the chapter's side remarks (s here is a cut point, |T| is L later, `cp` is alpha over the root's RSS) and its Algorithm closing paragraph are in the speaker notes

## 4. Fitting a decision tree

- **tag:** optional (0.5)
- **show:** code, chunk `tree-fit` with its console output
- **words:** none
- **say:** the full tree is grown and pruned at the cp with the smallest 10-fold CV error
- **note:** chunk copied verbatim; output copied verbatim from the frozen markdown (22 leaves, test MSE 1096.678)

## 5. Random forest algorithm

- **tag:** core (1)
- **show:** list and equation, the chapter's two steps (with the bootstrap and the `m` of `p` candidates), the forest average display, then the symbol list
- **words:** two steps with sub-steps a and b; four symbol labels
- **reveal:** the symbol list on one click
- **say:** bootstrap samples, nearly full trees, m of p candidates per split; the star; OOB error chooses m; more trees do not overfit
- **note:** the display is the chapter's, with `\hat` written `\widehat`; the chapter's `#### Tuning` text (OOB, 1/e, B large enough) and the remark on the difference from the study's f bar are in the speaker notes

## 6. Averaging

- **tag:** optional (1)
- **show:** equation, the chapter's variance display with its left-hand side, then the symbol list
- **words:** two labels: sigma squared as the variance of one tree's prediction, and rho as the chapter words it
- **reveal:** the symbol list on one click
- **say:** more trees remove the second term, never the first; random m lowers rho sigma squared; sigma squared is not the error variance
- **note:** copied from the chapter's `#### Averaging`, `\hat` written `\widehat`

## 7. Fitting a random forest

- **tag:** core (0.5)
- **show:** code, chunk `forest-fit` with its printout
- **words:** none
- **say:** the OOB MSE in the printout, m and the test MSE
- **note:** printout copied verbatim; the OOB MSE 978 and test MSE 862 are in the speaker notes from the chapter's sentence

## 8. Boosting algorithm

- **tag:** core (1)
- **show:** list, the chapter's three numbered steps (with sub-steps a to c), then the symbol list
- **words:** three steps, the step 3 formula written inline; six symbol labels, including $n$ and $y_i$ so the slide does not depend on the Decision tree algorithm slide
- **reveal:** the symbol list on one click
- **say:** each tree fits the current residuals; the shrunken sum; which parameters are fixed and which chosen by CV; boosting reduces bias
- **note:** the chapter's note on `xgboost` defaults and its `#### Tuning` text are in the speaker notes; the chapter sets the step 3 formula as a display, written inline here so the slide fits

## 9. Fitting boosting

- **tag:** core (0.5)
- **show:** code, chunk `boost-fit` with its output
- **words:** none
- **say:** B chosen by 10-fold CV; the comparison of test MSEs
- **note:** the chunk uses `d_train` and `B_max`, defined in the chapter's callout; the test MSEs 605, 862, 1,097 and 3,959 are in the speaker notes

## 10. Ensemble summary

- **tag:** core (1)
- **show:** table, the chapter's `ensemble_table`, copied verbatim
- **words:** none
- **say:** forest reduces variance by averaging independent trees; boosting reduces bias
- **note:** the pipe table is the frozen output of the `ensemble-table-display` chunk

## 11. Fitted curves

- **tag:** core (1)
- **show:** tabset, `curve-tree-figure`, `curve-forest-figure`, `curve-boost-figure`
- **words:** none
- **say:** the typical booking, the step functions, the end-of-year jump with the chapter's numbers
- **note:** the typical booking is described in the notes from the chapter's paragraph

# Support vector machines

- **tag:** transition (0)
- **show:** none (title only)
- **say:** the credit question, and that the maximal margin classifier needs separable classes
- **note:** the chapter's Credit applicants question and the Support vector classifier opening

## 12. Credit applicants

- **tag:** core (0.5)
- **show:** list, a data introduction
- **words:** Response `Status`; Explanatory variables ($p = 13$), one sub-bullet each (in two columns); Training applicants: 3,039; Test applicants: 1,000
- **say:** the dataset, 4,454 applications and 4,039 complete, y = 1 for bad, and that the variable meanings are the review's reading of the names
- **note:** 3,039 and 1,000 are the chapter's "the other 3,039" and "A random 1,000 applicants"

## 13. Data visualization

- **tag:** optional (0.5)
- **show:** tabset, `seniority-figure`, `job-figure`
- **words:** none
- **say:** the classes overlap heavily; the numbers are in the notes
- **note:** the chapter's heading is Training applicants, an incidental word

## 14. Fitting a support vector classifier

- **tag:** core (1)
- **show:** code, chunk `svc-fit` with its output
- **words:** none
- **say:** the soft margin, cost against the budget, support vectors, scaling, tuning by tune(); the 13 explanatory variables become q = 23 features
- **note:** output copied verbatim (1397.000 support vectors, test error 0.185); q = 23 is the chapter's `$q = 23$` in the frozen markdown

## 15. Radial kernel

- **tag:** core (1.5)
- **show:** equation, the chapter's display (`\hat` written `\widehat`), then the symbol list
- **words:** seven symbol labels, including $q$, the number of features
- **reveal:** the symbol list on one click
- **say:** the kernel is local; small and large gamma; cost and gamma tuned together
- **note:** the equation is the chapter's display copied from the source with `\hat` replaced by `\widehat`

## 16. Fitting a support vector machine

- **tag:** core (1)
- **show:** code, chunk `svm-fit` with its output
- **words:** none
- **say:** the default gamma is 1/23; the test error rates of the radial machine and the classifier; neither is tuned yet
- **note:** output copied verbatim, including R's scientific notation

# Bias-variance trade-off

- **tag:** transition (0)
- **show:** none (title only)
- **say:** the new material, why the study needs a quantitative response, and that the classification study shows only error rates
- **note:** the chapter's section opening and the Classification curves opening

## 17. Training samples

- **tag:** core (1)
- **show:** tabset, `sample-1-figure`, `sample-2-figure`, `sample-3-figure`
- **words:** none
- **say:** M = 40 samples of n = 500 from the 14,400 remaining bookings; the first two share only 15 bookings
- **note:** the chapter's `samples` chunk is not shown

## 18. Fixed-point decomposition

- **tag:** core (2)
- **show:** equation, the chapter's display, then the symbol list
- **words:** four labels
- **reveal:** the symbol list on one click
- **say:** the variance, the squared bias and the irreducible error at a fixed point; the irreducible error is the variance of the error, not the variance of one tree's prediction
- **note:** the squared bias is written `\left\{Bias\left[\widehat{f}(x_0)\right]\right\}^2` as in the chapter, with `\hat` replaced by `\widehat`

## 19. Repeated-sample study

- **tag:** core (2)
- **show:** equation, the chapter's display of the average prediction and the Variance, then the symbol list
- **words:** five labels
- **reveal:** the symbol list on one click
- **say:** the study estimates the variance at the test bookings from M fits
- **note:** equation copied from the chapter with `\widehat`; the chapter's second display (the MSE) is entry 20

## 20. MSE minus variance

- **tag:** core (1.5)
- **show:** equation, the MSE display, then the identity MSE = Variance + the last term
- **words:** three labels, the last "Last term: estimates the squared bias plus the irreducible error"
- **reveal:** click 1, the identity display; click 2, the three labels
- **say:** the cross term sums to zero; Variance divided by M is ignored and shown to be small
- **note:** both displays copied from the chapter; the closing label is the chapter's sentence "The last term, MSE - Variance, estimates the squared bias plus the irreducible error"

## 21. Squared bias versus irreducible error

- **tag:** core (1.5)
- **show:** list, three bullets
- **words:** the chapter's "What it cannot estimate" and the two consequences, compressed; the first bullet reads "Cannot be estimated separately: needs $f(x_i)$, unknown"
- **say:** f(x_i) is unknown; a difference of two fits estimates a difference in squared bias; the smallest MSE minus Variance is an upper bound for sigma squared, biased low
- **note:** the title differs from the chapter's bold "What it cannot estimate" because two of the three bullets say what the study can estimate

## 22. Study of a random forest

- **tag:** optional (1)
- **show:** code, chunk `study-forest` with its output
- **words:** none
- **say:** each sample gets its own forest; the grids of the other fits
- **note:** the chunk is 15 lines, longer than the eight-line guideline, copied unchanged; uses `samples`, `remaining` and `test` from earlier chunks

## 23. Prediction spread

- **tag:** core (1.5)
- **show:** tabset, `spread-small-figure`, `spread-large-figure`, `spread-forest-figure`
- **words:** none
- **say:** the stump's violins nearly coincide, the 256-leaf tree's spread widely; the standard deviations 7, 20 and 8
- **note:** the standard deviations are in the speaker notes from the chapter's sentence

## 24. Regression curves

- **tag:** core (2.5)
- **show:** tabset, `bv-tree-figure`, `bv-forest-figure`, `bv-size-figure`, `bv-boost-figure`, `bv-depth-figure`
- **words:** none
- **say:** each tab with the chapter's numbers (in the notes); the dotted line is the upper bound for sigma squared, 371
- **note:** all numbers in the speaker notes were copied from the frozen markdown

## 25. Classification curves

- **tag:** core (1.5)
- **show:** tabset, `err-tree-figure`, `err-svc-figure`, `err-gamma-figure`, `err-cost-figure`
- **words:** none
- **say:** the training error falls everywhere; the test error is U-shaped except for the support vector classifier
- **note:** tab titles `SVM, $\gamma$` and `` SVM, `cost` `` are the chapter's

## 26. Flexibility knobs

- **tag:** core (1)
- **show:** table, the chapter's `knob_table`, copied verbatim
- **words:** none
- **say:** which end of each knob gives high bias and which high variance
- **note:** shown at 0.75 of the table size to fit its nine rows

## 27. Choosing flexibility

- **tag:** core (1)
- **show:** table, the chapter's `choice_table`, copied verbatim
- **words:** none
- **say:** chosen without the test data, compared with the study's best; they are in the same region
- **note:** the forest's study test MSEs 661 and 635 are in the speaker notes

# Classifier comparison

- **tag:** transition (0)
- **show:** none (title only)
- **say:** every classifier is tuned on the training applicants and evaluated once on the test applicants
- **note:** the chapter's Tuned fits opening

## 28. Tuned classifiers

- **tag:** core (1)
- **show:** list, five bullets
- **words:** each classifier and its tuning parameter and method, from the chapter's list
- **say:** the grids, from the chapter's bullets
- **note:** the grids and the 16 pairs are in the speaker notes

## 29. Tuning a support vector machine

- **tag:** optional (1)
- **show:** code, chunk `compare-radial` with its output
- **words:** none
- **say:** `radial_costs` and `radial_gammas`; 61 seconds; the default gamma is not on the grid
- **note:** output copied verbatim (cost 10, gamma 0.01); the 61 seconds and the logistic regression's 0.02 seconds are the chapter's refreshed timings

## 30. Test error rates

- **tag:** core (1.5)
- **show:** figure, `compare-figure`
- **words:** none
- **say:** the support vector machine has the smallest test error; differences of a point or two are comparable to the noise; the paired standard error
- **note:** figure alone, per the figure-slide rule

## 31. Tuning values, errors and time

- **tag:** core (1.5)
- **show:** table, the chapter's `comparison_table`, copied verbatim (the refreshed timing column: 0.0, 0.1, 21.1, 15.3 and 61.2 seconds)
- **words:** none
- **say:** the CV and OOB estimates order the methods differently; each is above its test error; the support vector machine's time
- **note:** the chapter's heading Tuned fits is also used by the section, so this title names the table's columns

## 32. Method choice

- **tag:** core (2)
- **show:** list, four bullets
- **words:** the chapter's four "when to prefer which" bullets, compressed
- **say:** on these applicants the flexible methods gain little over a flat boundary; the numbers are in the notes
- **note:** the chapter's heading, verbatim

# Clustering

- **tag:** transition (0)
- **show:** none (title only)
- **say:** whether K-means and hierarchical clustering find the two planes of seismic activity near Fiji and agree on how many groups there are; no response, so no test error
- **note:** the chapter's Fiji earthquakes question

## 33. Fiji earthquakes

- **tag:** core (0.5)
- **show:** list, a data introduction
- **words:** Response: none; Explanatory variables ($p = 2$), two sub-bullets (`long`, longitude in degrees east; `depth`, depth in km); Earthquakes: 300
- **say:** 1,000 earthquakes of magnitude 4.0 or more since 1964, a random 300 used so the dendrogram stays legible; the standardized features; K is the number of clusters
- **note:** there are no training or test earthquakes, so the list uses the chapter's "A random 300 of them" in place of the Training and Test lines; $p = 2$ is the count of the two variables the chapter names, not a value the chapter states (flagged in the report)

## 34. Data visualization

- **tag:** core (1)
- **show:** figure, `earthquakes-figure`
- **words:** none
- **say:** two groups are clear, west and east; splitting the eastern band into a shallow and a deep group is a judgment; depth swamps longitude on the recorded scales
- **note:** figure alone; the counts 61, 239, 103, 107 and 29 are in the speaker notes from the chapter's paragraph

## 35. K-means objective

- **tag:** optional (1)
- **show:** equation, the chapter's WSS, then the symbol list
- **words:** three labels
- **reveal:** the symbol list on one click
- **say:** the algorithm, local optima, `nstart`, standardization
- **note:** the chapter writes the WSS inline in its K-means Problem bullet; the display is the same expression

## 36. Fitting K-means

- **tag:** core (1)
- **show:** code, chunk `kmeans-fit` with its output
- **words:** none
- **say:** K = 3 with 20 random starts; the cluster sizes
- **note:** output copied verbatim (112, 128 and 60)

## 37. Fitting hierarchical clustering

- **tag:** core (1)
- **show:** code, chunk `hclust-fit` with its output
- **words:** none
- **say:** the algorithm, the four linkages, no K in advance, the cut
- **note:** output copied verbatim (137, 102 and 61)

## 38. Dendrogram

- **tag:** core (1.5)
- **show:** figure, `dendrogram-figure`
- **words:** none
- **say:** the last fusion at height 4.20 joins the western cluster to the eastern one; the fusion at 3.23 joins the eastern cluster's deep and shallow parts, so the cut into 3 separates them
- **note:** figure alone; the cluster sizes, mean longitudes and depths are in the speaker notes from the chapter's paragraph

## 39. Partitions

- **tag:** core (2)
- **show:** tabset, `partition-kmeans-figure`, `partition-complete-figure`, `partition-average-figure`, `partition-single-figure`
- **words:** none
- **say:** K = 2 separates west from east in every method; at K = 3 K-means and complete and average linkage split the eastern cluster by depth, single linkage separates 2 earthquakes
- **note:** the cluster sizes and mean depths in the notes are the chapter's

## 40. Cluster count

- **tag:** core (1.5)
- **show:** tabset, `wss-figure`, `height-figure`
- **words:** none
- **say:** the elbow points to 3; the largest fusion-height gap favors 2 and the next favors 4, the gap that gives 3 is small; the disagreement is a feature of this sample, and on all 1,000 earthquakes the largest gap favors 3
- **note:** the drops 300, 223 and 23, the gaps 0.97, 0.83 and 0.31, and the full-data gaps 0.47, 1.24 and 0.25 are in the speaker notes

## 41. Agreement

- **tag:** core (1.5)
- **show:** table, the chapter's `agreement_table`, copied verbatim
- **words:** none
- **say:** at K = 2 the hierarchical clusterings place all but at most 5 earthquakes as K-means does; K-means has the smallest WSS; without standardization the depth dominates and the clusters are depth bands
- **note:** the numbers in the notes are the chapter's

## 42. Conclusion

- **tag:** core (1)
- **show:** list, six takeaways, flat
- **words:** the six takeaways: a forest reduces variance and boosting bias, and more trees overfit only boosting; a large cost is a small budget and gamma sets how local the kernel is; more flexibility gives higher variance, mostly lower bias, and an often U-shaped test error; variance estimable, squared bias only with the irreducible error; choosing flexibility without the test data; clustering depends on scaling and the elbow and fusion heights can disagree on K
- **say:** the chapter's Conclusion and its last paragraph, what to be able to answer for the final
- **note:** drawn from the chapter's `## Conclusion`; no example numbers

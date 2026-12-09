# Slide outline: Review, after Exam 2

(drafted 2026-12-08)

Outline for `20-after-exam-2_slides.qmd` (Wed 2026-12-09, a 50-minute review class on everything taught after Exam 2, ahead of the final). **This file is the spec; the deck is built from it, and this file describes the deck as it stands.** Edit it freely and ask for the deck to be refreshed.

**What the deck is.** 41 slides including the title: the agenda, six transitions, 32 content slides and the Conclusion. It is an overview, not a lecture: every slide except the five tagged `new (authorized)` is a slide block copied from the lecture deck of its chapter (title, figure, equation, speaker notes, with cross-references to slides absent here trimmed), and every figure is the chapter's own PNG, referenced from `_freeze/`. Nothing is executed and no R is run. The parts, in order: Random forests (6), Boosting (5), Support vector machines (7), Bias and variance (5, new), K-means clustering (5), Hierarchical clustering (4). Bias and variance follows the supervised methods, which it needs, and precedes the clustering parts, because clustering has no response and so no test error.

**Provenance.** The first slide carries one `derived-from` comment per source chapter, with `git log -1 --format=%h -- <chapter>` at the time of the build: `08-trees/20-bagging-and-random-forests.qmd` (`60e3dc3`), `08-trees/30-boosting.qmd` (`73d4793`), `08-trees/10-decision-trees.qmd` (`5524cc4`), `09-svm/10-maximal-margin-classifier.qmd` (`ac7908e`), `09-svm/20-support-vector-classifier.qmd` and `09-svm/30-support-vector-machines.qmd` (`e75979c`), `12-unsupervised/10-k-means-clustering.qmd` and `12-unsupervised/20-hierarchical-clustering.qmd` (`90c9fdb`), `02-learning/10-overview.qmd` and `02-learning/20-regression.qmd` (`ff7d57e`), `03-regression/30-feature-engineering.qmd` (`7906abe`), `03-regression/40-flexibility.qmd` (`e171373`), `06-regularization/20-ridge-regression.qmd` (`1ffd3f0`), `06-regularization/30-lasso.qmd` (`bbebcf9`) and `04-classification/60-qda-naive-bayes.qmd` (`d00a0af`). Before the build each chapter's frozen `hash` in `_freeze/<chapter>/execute-results/html.json` equalled `md5 -q <chapter>.qmd` (current), except `02-learning/20-regression.qmd` and `02-learning/30-classification.qmd`, which have no R chunks and no freeze, so the only thing taken from `20-regression.qmd` is its static LaTeX equation.

**Timing (target 50 minutes).** Title and Today 0.5, Random forests 8, Boosting 8, Support vector machines 11, Bias and variance 9, K-means clustering 7, Hierarchical clustering 6, Conclusion 1: about 50.5 minutes, with no slack for transitions, so the optional slides below are the slack. Tabsets count as one slide. Drop order if short: the earlier-lectures table (entry 23, 1.5), Correlated trees (entry 4, 1), Tree depth (entry 10, 1), Random starts (entry 27, 1.5).

**Not in this deck.** Unstable trees, Out-of-bag prediction, Fitting a random forest (code), Forest size, variable importance of either lecture (never taught), the boosting code slides, Cross-validation of boosting, Test error tables, the Fusion table, Clustering in practice and every decision-tree slide except the one figure the Bias and variance tabset needs. The chapters' `### For example,` and `### Beyond this course` callouts are not used.

**Figure legibility.** Effective tick size is 8.8/72 times the display height in px over the figure height in inches (14 px or more is the target). The figure heights are the PNG heights over 192 dpi; the display heights were measured in the rendered deck in headless Chrome (layout px at 16:9, before reveal's scaling). Every reused figure is at 14.1 px or more except the generic bias-variance figure, which is 5.0 inches tall (the notes' default 7 by 5) and so 13.7 px by the formula, but has no tick labels and a 20-point base size (its axis titles are about 31 px).

| Figure | Height (in) | Display height (px) | Tick (px) |
|:--|--:|--:|--:|
| `oob-figure` | 4.2 | 560 | 16.3 |
| `root-figure` | 3.8 | 540 | 17.4 |
| `mtry-figure` (Choosing m) | 4.0 | 560 | 17.1 |
| `mtry-figure` (tab of Flexibility and test error) | 4.0 | 520 | 15.9 |
| `residual-*-figure` (tabs) | 4.2 | 520 | 15.1 |
| `shrinkage-figure`, `depth-figure`, `overfitting-figure` | 4.2 | 560 | 16.3 |
| `overfitting-figure` (tab of Flexibility and test error) | 4.2 | 520 | 15.1 |
| `margin-one-figure` | 4.4 | 520 | 14.5 |
| `budget-*-figure` (tabs) | 4.5 | 520 | 14.1 |
| `gamma-*-figure` (tabs) | 4.6 | 530 | 14.1 |
| `bias-variance-tradeoff` (flagged, see above) | 5.0 | 560 | 13.7 |
| `size-figure` (tab) | 4.2 | 520 | 15.1 |
| `cv-figure` of the support vector classifier and of the support vector machine (tabs) | 4.0 | 520 | 15.9 |
| `round-*-figure` (tabs) | 4.2 | 560 | 16.3 |
| `wss-round-figure` (tab) | 3.8 | 560 | 18.0 |
| `start-best-figure`, `start-worse-figure`, `k3-figure`, `k4-figure`, `k5-figure` (tabs) | 4.5 | 580 | 15.8 |
| `starts-hist-figure`, `elbow-figure` (tabs) | 3.8 | 580 | 18.7 |
| `eight-dendrogram-figure` | 4.0 | 560 | 17.1 |
| `cut-*-figure`, `complete-figure`, `single-figure`, `average-figure`, `centroid-figure` (tabs) | 4.2 | 560 | 16.3 |

**Layout.** The front matter is the CSS block of `08-trees/30-boosting_slides.qmd` plus the lines the clustering and support vector decks add (`.fig-tabs`, `.sq-tabs`, `.round-tabs`, `.wide-tabs`, `.code-med`, `auto-stretch: false` and the `-40px` tabset margin of the clustering decks), so that each tabset keeps the display size its source deck gave it. Every title is on one line (checked in the rendered deck).

## How to read an entry

Entries are numbered by content slide; the title and the transitions are not numbered, and the agenda is entry 0, so the deck's footer numbers (which count every slide) run higher than the entry numbers.

- **tag:** core | optional | new (authorized) | transition, with the timing in minutes
- **show:** the type (equation, figure, table, tabset, none) and the asset
- **words:** the only prose on the slide; omitted on figure and tabset slides
- **reveal:** what appears on each click
- **say:** speaker notes, never on the slide
- **note:** build and provenance details, including, for every `new (authorized)` slide, the chapter file and lines each qualitative statement relies on

The five `new (authorized)` slides (entries 19 to 23) are the one section the instructor explicitly released from the rule that every slide is distilled from a chapter. They are the only slides with content that has not been through the notes' own review, except for the Conclusion's regrouping of the lectures' own conclusions; proofread them first.

---

## 0. Today

- **tag:** core (0.5)
- **show:** none, a nested bulleted list in two columns
- **words:** Random forests (Averaging and bagged trees, Out-of-bag error, Split restriction and m); Boosting (Algorithm and residuals, Shrinkage, depth, overfitting); Support vector machines (Margin and soft margin, Budget and cost, Kernels and the radial kernel); Bias and variance (Expected test error, Flexibility of each method); K-means clustering (Steps and local optima, Larger K); Hierarchical clustering (Dendrogram and cutting, Four linkages)
- **say:** the plan and timing for the review, why Bias and variance comes before the clustering parts, and the drop order
- **note:** one top-level item per transition slide, with only the topics the deck spends slides on nested beneath it; the `derived-from` comments sit inside this slide's content

# Random forests

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** a single tree has high variance; bagging averages large trees, and a random forest decorrelates them
- **note:** the Decision Trees conclusion's last paragraph and the Random Forests lecture's opening

## 1. Averaging

- **tag:** core (1.5)
- **show:** equation, the chapter's variance display, then the symbol list
- **words:** the three symbol labels (B, sigma squared, rho)
- **reveal:** none
- **say:** why averaging helps and what it cannot remove, the rho sigma squared term
- **note:** copied from the Random Forests deck's Averaging slide (`20-bagging-and-random-forests.qmd`); the notes lose the reference to the Unstable trees tabs, which are not in this deck

## 2. Bagged trees

- **tag:** core (1)
- **show:** equation, the bagged prediction
- **words:** two symbol labels and, on a click, "Trees grown full, not pruned"
- **reveal:** the last bullet
- **say:** the bootstrap sample, the 1/e left out, why more trees do not overfit
- **note:** copied from the deck's Bagged trees slide; the notes absorb the Bootstrap samples slide's content (draws with replacement, 36.8% left out)

## 3. Out-of-bag and test error

- **tag:** core (1.5)
- **show:** figure, `oob-figure-1.png` (`20-bagging-and-random-forests`)
- **say:** the out-of-bag prediction and why OOB error estimates test error without refitting
- **note:** the Out-of-bag prediction slide's definition is in the notes only, not on a slide

## 4. Correlated trees

- **tag:** optional (1)
- **show:** figure, `root-figure-1.png`
- **say:** bagged trees nearly all begin with the same split, so they are correlated
- **note:** drop order 2

## 5. Split restriction

- **tag:** core (1.5)
- **show:** bullets, the restriction of each split to m of the p variables
- **words:** the three bullets of the source slide
- **reveal:** the m = p bagging bullet and the default m bullet, one click each
- **say:** the restriction lowers the correlation and raises the variance of one tree; the numbers in the notes come from the chapter's table
- **note:** the chapter's table of rho-hat and sigma-squared-hat (62 to 105, 0.09 to 0.04, 5.8 to 4.4) is quoted in the notes, not on a slide

## 6. Choosing $m$

- **tag:** core (1.5)
- **show:** figure, `mtry-figure-1.png`
- **say:** OOB error chooses m; the default m = 2 predicts worse than bagging here, mostly through bias
- **note:** reused again in entry 22's tabset

# Boosting

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** small trees grown one after another, each fit to the residuals; boosting reduces bias, bagging reduces variance
- **note:** the Boosting chapter's Comparison section

## 7. Algorithm

- **tag:** core (2)
- **show:** numbered list, the chapter's steps, then the symbol list
- **words:** the algorithm's three steps and the symbol labels
- **reveal:** the steps one at a time, then the legend
- **say:** each tree corrects only a fraction nu of what is left; the three tuning parameters B, nu, delta
- **note:** copied from the deck's Algorithm slide

## 8. Residuals

- **tag:** core (2)
- **show:** tabset, `residual-{0,1,10,100,1000}-figure-1.png` (`30-boosting`)
- **say:** the residuals after 0, 1, 10, 100, 1,000 trees of depth 4 with nu = 0.1
- **note:** `.mid-tabs`

## 9. Shrinkage

- **tag:** core (1.5)
- **show:** figure, `shrinkage-figure-1.png`
- **say:** the smaller nu, the more trees; a small nu holds the fit near its starting point
- **note:** the chapter's analogy to a large lambda in ridge regression is in the notes

## 10. Tree depth

- **tag:** optional (1)
- **show:** figure, `depth-figure-1.png`
- **say:** deeper trees learn faster; each leaf is reached through at most delta splits, so interactions among at most delta variables
- **note:** drop order 3

## 11. Overfitting

- **tag:** core (1.5)
- **show:** figure, `overfitting-figure-1.png`
- **say:** boosting overfits when B is too large, so B must be chosen by cross-validation; a smaller nu makes the rise slower
- **note:** reused in entry 22's tabset; the curves use the test specimens for teaching only

# Support vector machines

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** maximal margin, soft margin, kernels; several slides here were not reached in class
- **note:** the three SVM lectures' openings

## 12. Margin

- **tag:** core (1.5)
- **show:** figure, `margin-one-figure-1.png` (`10-maximal-margin-classifier`), with the margin formula as a caption
- **words:** Margin = min over i of y_i f(x_i), with a unit normal vector
- **say:** hyperplane, signed distance, the class coding, and the margin as the smallest distance to a training observation
- **note:** the caption is the source slide's; the figure cannot be read without it. The notes absorb the Equation, Sides, Signed distance and Class coding slides' content

## 13. Optimization problem: maximal margin

- **tag:** core (1.5)
- **show:** equation, the maximal margin problem, then three labels
- **words:** the three labels of the source slide
- **reveal:** the labels one at a time
- **say:** why the squared betas sum to 1; support vectors; the two limitations
- **note:** title shortened from "Optimization problem" to tell it from entry 14; copied from the Maximal Margin Classifier deck

## 14. Optimization problem: soft margin

- **tag:** core (1.5)
- **show:** equation, the support vector classifier problem, then four labels
- **words:** the four labels of the source slide
- **reveal:** the labels one at a time
- **say:** slack, the budget C, the three cases of epsilon_i; cost works opposite to C
- **note:** title shortened from "Optimization problem"; copied from the Support Vector Classifier deck

## 15. Budget

- **tag:** core (1.5)
- **show:** tabset, `budget-{1,2,3,4}-figure-1.png` (`20-support-vector-classifier`), cost 0.01, 0.1, 1, 10
- **say:** small cost is a large budget, a wide margin, more bias; large cost the reverse
- **note:** the source slide's Bias and variance bullets and Cost and budget table are in the notes only; `.mid-tabs`

## 16. Kernel functions

- **tag:** core (1.5)
- **show:** equation, the support vector machine's fitted value, then two labels
- **words:** two labels, on a click
- **reveal:** the labels
- **say:** classification through inner products with the support vectors only; a kernel replaces the inner product, so a curved boundary needs no enlarged features
- **note:** the source deck's Kernel functions slide, with its second bullet replaced by the symbol labels of the Inner products slide (set of support vectors, weight, intercept), so the display is read without that slide

## 17. Kernel functions: three kernels

- **tag:** core (1.5)
- **show:** three equations, the linear, polynomial and radial kernels
- **reveal:** the polynomial and the radial kernel, one click each
- **say:** the radial kernel is local; gamma sets how near
- **note:** copied from the Support Vector Machines deck

## 18. Radial kernel: $\gamma$, cost = 10

- **tag:** core (2)
- **show:** tabset, `gamma-{1,2,3,4}-figure-1.png` (`30-support-vector-machines`), gamma 0.1, 1, 100, 1000
- **say:** small gamma, smooth oval, more bias; large gamma, islands, high variance
- **note:** `.fig-tabs`

# Bias and variance

- **tag:** transition (0), new (authorized)
- **show:** none (transition slide, title only)
- **say:** the bias-variance trade-off for the regression and classification methods, in terms of flexibility; clustering is excluded because it is unsupervised
- **note:** the new section's opening; clustering is excluded because it has no response and so no test error

## 19. Expected test error

- **tag:** new (authorized) (1.5)
- **show:** equation, the decomposition of the expected test error, then the symbol list
- **words:** variance, bias, irreducible error
- **reveal:** the symbol list
- **say:** more flexible lowers bias and raises variance; the first two terms are reducible, the third is the floor
- **note:** equation from `02-learning/20-regression.qmd:101-112` (the section "Bias-variance Tradeoff (Mathematically)"), restated at a fixed point $x_0$ with $Y_0 = f(x_0) + \epsilon_0$ and the bias defined, the same form as the chapter now states (fixed in `ff7d57e`; the chapter had it in terms of a random $X$, correct only at a fixed point), with `\hat` written `\widehat`; the symbol list is its lines 110-112; the notes' sentences are `20-regression.qmd:141-150` (more flexible follows f closely, lowers bias, raises variance; reducible and irreducible error) and, for classification, `02-learning/30-classification.qmd:188-191`; title is the instruction's "Expected test error" in place of the chapter heading (19 characters)

## 20. Bias-variance tradeoff

- **tag:** new (authorized) (1)
- **show:** figure, `_freeze/02-learning/10-overview/figure-html/bias-variance-tradeoff-1.png`
- **say:** the U shape; the best method is neither the least nor the most flexible; training error keeps falling
- **note:** `02-learning/10-overview.qmd:170-177` (the U-shaped sum of squared bias, variance and irreducible error against flexibility; the figure chunk is lines 73-148, the text is in the Conclusion). The two `.jpg` figures of `02-learning/` are not used. 5.0 in tall: 13.7 px (see the legibility note above)

## 21. Flexibility knobs, after Exam 2

- **tag:** new (authorized) (2.5)
- **show:** table, columns Method, Flexibility is set by, Low end (high bias), High end (high variance); rows decision tree, random forest, boosting (B, depth, shrinkage), support vector classifier, support vector machine with the radial kernel (gamma, cost)
- **words:** the table, short cells
- **say:** each row, with the reason for each end; the number of trees in a forest is not a flexibility knob
- **note:** support for each cell. Tree, few leaves (large cp), high bias: `08-trees/30-boosting.qmd:2083-2086` (a small tree's error is mostly bias, with a few leaves) and `10-decision-trees.qmd:827-828, 1976-1979` (cp is alpha over the root's RSS and alpha = 0 gives the full tree, larger alpha fewer leaves, down to the root). Tree, many leaves (small cp), high variance: `10-decision-trees.qmd:1931-1936` and `1985-1987` (a tree has high variance), `1974-1976` (a tree grown until its leaves are tiny fits the training data too closely) and `785-796` (the test MSE is higher for larger trees). Random forest, small m, high bias: `20-bagging-and-random-forests.qmd:1058-1066` (the increase with m = 2 is mostly bias: a tree often cannot split on the variables that matter most). Random forest, m = p (bagging), high variance: `20-bagging-and-random-forests.qmd:885-889, 1058-1060` (the restriction lowers rho sigma squared, the variance averaging cannot remove, from 5.8 to 4.4), so the larger m leaves more of it; the support is for the variance left after averaging. Number of trees not a knob: `20-bagging-and-random-forests.qmd:528-531` (the curve does not trend upward as trees are added, so adding trees does not overfit). Boosting B: `30-boosting.qmd:1143-1145` (a small nu holds the fit near its starting point, more trees let it move further) and `1359` (boosting overfits when B is too large). Boosting depth: stumps `30-boosting.qmd:2083-2086`; deep trees `30-boosting.qmd:365` (large trees, each with low bias and high variance). Boosting shrinkage: `30-boosting.qmd:1143-1145` (small nu) and `1346-1359` (nu = 0.5 rises 8% from its smallest value and nu = 0.1 rises 2%; a smaller nu makes the rise slower). Support vector classifier: `09-svm/20-support-vector-classifier.qmd:810-823` (a small budget C: low bias, high variance; a large C: low variance, more bias) with `316-323` and `868-872` (a small cost is a large budget; a larger cost gives a budget no larger and a margin no wider). Radial kernel, gamma: `09-svm/30-support-vector-machines.qmd:757-770` (small gamma a smooth oval, low variance, more bias; large gamma islands, low bias, high variance) and `1369-1371`. Radial kernel, cost: `09-svm/30-support-vector-machines.qmd:977-979` (a larger cost lets the fit bend further at the price of a narrower margin) with the cost and budget lines above. Cells with indirect support: the random forest's high end (above) and the boosting depth's high end (the chapter says large trees have high variance, in its comparison with bagging, not about the depth parameter)

## 22. Flexibility and test error

- **tag:** new (authorized) (2.5)
- **show:** tabset, five tabs: Tree `08-trees/10-decision-trees/.../size-figure-1.png`, Random forest `08-trees/20-bagging-and-random-forests/.../mtry-figure-1.png`, Boosting `08-trees/30-boosting/.../overfitting-figure-1.png`, Support vector classifier `09-svm/20-support-vector-classifier/.../cv-figure-1.png`, Support vector machine `09-svm/30-support-vector-machines/.../cv-figure-1.png`
- **say:** each tab has its own knob on the horizontal axis; the tree tab shows training error falling while test error is U-shaped
- **note:** an unaligned tabset (each tab shows a different variable), the figures as the chapters set them, no shared axes; `.mid-tabs`. The Tree tab is the chapter's Overfitting figure (training and test MSE by number of leaves, `10-decision-trees.qmd:785-796`), chosen over the chapter's cross-validation curve because it also shows the training error, so the optional slide "training error falls while test error is U-shaped" is this tab. The Random forest tab shows error against m: both errors are highest at m = 1 and nearly flat from m = 3 to 8, so the variance side barely appears on these data (said in the notes); the support vector classifier's cross-validation curve does not rise again at large cost (`20-support-vector-classifier.qmd`, Curve section: a linear boundary in two features has three estimates), so its tab shows the bias side only (said in the notes)

## 23. Flexibility knobs, earlier lectures

- **tag:** new (authorized) (1.5)
- **show:** table, the same four columns; rows polynomial regression (degree), KNN (K, flexibility is 1/K), ridge and lasso (lambda, flexibility rises as lambda falls), LDA versus QDA (shared versus class-specific covariance matrices)
- **words:** the table, short cells
- **say:** each row; delete this one slide if short of time
- **note:** its own slide so it can be dropped with one deletion. KNN: `03-regression/40-flexibility.qmd:203-213` (K = 1 enormous variance, K = n maximum bias and minimum variance, so 1/K plays the role of flexibility). Ridge: `06-regularization/20-ridge-regression.qmd:565-567` (bias zero at lambda = 0 and growing with lambda; variance smaller than least squares for lambda > 0), `1188-1196` (as lambda grows the variance falls and the squared bias rises) and `1677-1681`; "flexibility rises as lambda falls" follows from these. Lasso: `06-regularization/30-lasso.qmd:1808-1816` (the lasso estimators are biased toward zero) and `1606-1613` (with large n least squares has little variance left to remove), indirect support only, as the lasso chapter has no lambda-sweep of bias and variance. LDA versus QDA: `04-classification/60-qda-naive-bayes.qmd:687-731` (LDA's shared Sigma gives the wrong shape however much data, bias; QDA's many class-specific covariance estimates vary from one training set to the next, variance) and `826-834`. Polynomial regression: indirect support only: `03-regression/40-flexibility.qmd:681-683` (every feature added and every reduction of K is a turn of the flexibility dial, the training RSS can only fall and the test MSE need not because bias is traded for variance), `03-regression/30-feature-engineering.qmd:231-236` (the cubic curve nearly interpolates the data; a significant F-test says only that it fits the training data better) and the general statement `02-learning/20-regression.qmd:141-146` (a more flexible method lowers the bias and raises the variance, a less flexible one does the reverse); no chapter sentence says that the degree of a polynomial regression trades bias against variance in those words

# K-means clustering

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** clustering has no response, so no test error; the data are the Old Faithful eruptions
- **note:** the K-means lecture's Unsupervised learning slide

## 24. Within-cluster sum of squares

- **tag:** core (1.5)
- **show:** equation, the within-cluster variation and WSS, then the symbol list
- **words:** the two symbol labels
- **reveal:** the WSS display, then the labels one at a time
- **say:** the K-means problem and why it cannot be solved by trying every partition
- **note:** copied from the K-means deck; the K-means problem display and the derivation slide are in the notes only

## 25. Steps

- **tag:** core (1)
- **show:** numbered list, the four steps
- **reveal:** the steps one at a time
- **say:** neither step can increase WSS, so the algorithm stops at a local optimum
- **note:** copied from the K-means deck; the Objective slides' proof is in the notes only

## 26. Iterations

- **tag:** core (1.5)
- **show:** tabset, `round-{1,2,3,4}-figure-1.png` and `wss-round-figure-1.png` (`12-unsupervised/10-k-means-clustering`)
- **say:** the assignments and centroids each round; WSS falls from 408.7 to 79.3
- **note:** `.round-tabs`

## 27. Random starts

- **tag:** optional (1.5)
- **show:** tabset, `start-best-figure-1.png`, `start-worse-figure-1.png`, `starts-hist-figure-1.png`
- **say:** K = 3 from 100 random starts ends at two different local optima; run many starts and keep the smallest WSS (`nstart`)
- **note:** `.sq-tabs`; drop order 4

## 28. Larger $K$

- **tag:** core (1.5)
- **show:** tabset, `k3-figure-1.png`, `k4-figure-1.png`, `k5-figure-1.png`, `elbow-figure-1.png`
- **say:** WSS never rises with K, so the objective cannot choose K; the elbow is a judgment
- **note:** the source deck's Elbow slide is in the notes only; the WSS tab is the elbow figure; `.sq-tabs`

# Hierarchical clustering

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** a tree from which a clustering for every K is read without refitting; still no response
- **note:** the hierarchical lecture's opening

## 29. Eight states: dendrogram

- **tag:** core (1.5)
- **show:** figure, `eight-dendrogram-figure-1.png` (`12-unsupervised/20-hierarchical-clustering`)
- **say:** the agglomerative algorithm, complete linkage, heights, and why Iowa fuses at 1.73
- **note:** the source deck's Fusions and Complete linkage slides and the Fusion table are in the notes only, to keep the overview short

## 30. Cutting

- **tag:** core (1.5)
- **show:** tabset, `cut-{2,3,4}-figure-1.png`
- **say:** a horizontal cut gives nested clusters; the tree gives every K but does not choose it
- **note:** `.wide-tabs`

## 31. Four linkages

- **tag:** core (1.5)
- **show:** bulleted formulas, the four linkages, then two symbol labels
- **words:** the source slide's four definitions and two labels
- **reveal:** the two labels
- **say:** the four values for two clusters of the eight states: 4.42, 3.00, 3.85, 3.71
- **note:** the four numbers are on the source deck's Four linkages: values slide, in the notes here only

## 32. Tree comparison

- **tag:** core (1.5)
- **show:** tabset, `complete-figure-1.png`, `single-figure-1.png`, `average-figure-1.png`, `centroid-figure-1.png`
- **say:** four different trees from the same dissimilarities; single chains, centroid inverts
- **note:** `.wide-tabs`; the Cluster sizes and Inversions slides are in the notes only

## 33. Conclusion

- **tag:** core (1)
- **show:** a flat list of six takeaways, in the order of the lecture
- **words:** averaging removes variance but not rho sigma squared, and forests decorrelate trees; boosting reduces bias, bagging reduces variance; budget and gamma trade bias against variance; more flexibility lowers bias and raises variance, the best fit is in between; K-means stops at a local optimum, so use many random starts; a dendrogram holds a clustering for every K and linkage decides the tree
- **say:** the same six, with the reminders that tuning parameters are chosen by cross-validation or out-of-bag error and that clustering has no response, so none of the bias-variance discussion applies to it
- **note:** regrouped from the Conclusions of the Random Forests, Boosting, Support Vector Classifier, Support Vector Machines, K-means and Hierarchical lectures and of `02-learning/10-overview.qmd`; no example numbers, no nesting

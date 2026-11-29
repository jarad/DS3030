# Slide outline: Single-Layer Neural Networks

(drafted 2026-11-20; revised after the second proofread and the chapter's seed, counts, skew, step-width and error-model edits)

Outline for `10-single-layer-neural-networks_slides.qmd` (Mon 2026-11-30, the first of five lectures on neural networks, examined on the final; ISLR2 Section 10.1). **This file is the spec; the deck is built from it, and this file describes the deck as it stands.** Edit it freely and ask for the deck to be refreshed.

Drafted against `10-single-layer-neural-networks.qmd`, which is not committed yet, so the deck's `derived-from` comment reads `@ uncommitted` for the instructor's publish step to replace with the chapter's commit. The frozen output `_freeze/10-deep-learning/10-single-layer-neural-networks/execute-results/html.json` is current: its recorded `hash` (`6e67f1f5f855f85aae27bd860635194c`) equals the md5 of the chapter file as it stands, which already carries the "Slides for this lecture" link (`10-single-layer-neural-networks_slides.html`) on the line after `# Single-Layer Neural Networks`.

**What the deck is.** 31 slides including the title: the agenda, four transitions, 25 content slides (the last is the Conclusion), three of them optional. The chapter's `## Cell segmentation`, `## Single-layer network`, `## Hidden units` and `## Flexibility` are the four parts (each a transition slide). It reuses 11 of the 13 PNGs in the chapter's freeze directory (see "Not in this deck"), one kable table (`size-kable`, on Test error), and four code slides: the visible chunks `nnet-fit` (core), `no-hidden-fit` (core), `logistic-fit` (optional) and `output-glm` (optional), each with its console output. The deck has no new content: every `show:` is a figure, table, equation, code chunk or console printout the chapter already has, or a list cut from the chapter's own sentences. The chapter has one running example, `modeldata::cells` (2,019 cells; the class is `class`, `WS`, well segmented, coded $y = 1$, or `PS`; the explanatory variables are `volume`, the measurement `eq_ellipse_prolate_vol_ch_1`, and `intensity`, the measurement `total_inten_ch_2`, $p = 2$), split by the study's own `case` column into training cells (636 `PS` and 373 `WS`) and 1,010 test cells; the inputs $x_1$ and $x_2$ are the standardized base-10 logs of the two measurements.

**Timing.** One full 50-minute period on Mon 2026-11-30. **The core slides come to 45.0 minutes** at the estimates below (0.5 + 1 + 1 + 1 + 1.5 + 3 + 1.5 + 1.5 + 2.5 + 1.5 + 4 + 2 + 1.5 + 2 + 2.5 + 2 + 2 + 2 + 1.5 + 2 + 4 + 3 + 1.5 = 45.0, in the order of the lecture: the agenda, entries 1 to 3, 5 to 17, 19, 21 to 25). **The three optional slides add 5.0 minutes** (Learned features: check 1.5, Linear boundary: fit 1.5, Output estimates: along intensity 2), 50.0 for the whole deck: the optional slides fill the period exactly, so the core leaves 5 minutes of slack and the optional slides are taught only if the instructor has the time. The four transitions are counted as zero minutes.

**Drop order, the first to drop first**, with what to say in place of each dropped slide (the words are in the speaker notes of the slide named, so the instructor has them in the room):

1. Learned features: check (entry 20, 1.5): the `glm()` refit of the fitted activations only confirms what Learned features states. **If dropped, say on Learned features** (the closing sentences of its notes, "If Learned features: check is dropped, say"): refitting `glm()` with the three fitted activations of the training cells as features gives back the output estimates, because at the minimum of $-\ell$ the $\beta_k$ are the maximum likelihood estimates for those features; the two rows of the printout agree to about the third decimal. Nothing later uses it.
2. Linear boundary: fit (entry 4, 1.5): the `glm()` call and its printout; the numbers return in the Test error table and in the `glm` row of Other features: no hidden units. **If dropped, say on Linear boundary** (the sentences are in the notes of the core Linear boundary slide, which now says it is logistic regression on the two features, gives the estimates and the test error rate, and stays on screen when this slide is dropped; the notes of Linear boundary: fit repeat them with a pointer): the test error rate is 27.8%, against 34.3% for classifying every test cell `PS`, and the estimates are the `glm` row on Other features: no hidden units.
3. Output estimates: along intensity (entry 18, 2): the walk up the intensity axis through the three steps; the chapter's numbers (0.024, 0.71 at 69,000, 0.45) illustrate what the Hidden units tabs show. **If dropped, say on Output estimates** (the closing sentences of its notes, "If Output estimates: along intensity is dropped, say"): the three sentences of the chapter.

No agenda line is skipped when any optional slide is dropped: each optional slide sits in a subsection (Linear boundary, Output estimates, Learned features) that keeps a core slide, and the optional slides have no agenda line of their own. **The deck is built so that the core stands without any optional slide:** nothing on a core slide refers to an optional slide (the notes of Linear boundary and Other features: no hidden units name Linear boundary: fit only as "if it is taught" or as a place where the numbers also appear).

**Choices to flag.** (a) **Standardization has no slide.** The chapter's `### Standardization` is prose only (no figure, table or equation), so it is in the notes of Features (the starting weights, the flat sigmoid, the same scale for every weight) and the notes of Fit; the Features slide says the inputs are standardized and the Conclusion has "Standardize the inputs before fitting". (b) The chapter's `network-data-figure` (a repeat of `cell-figure`, "The figure shows the training cells again") and the first tab of Boundaries (`size-data-figure`) are not repeated; the Boundaries tabs are K = 1, 3, 10 and 30. (c) **Steps has no slide for the general claim** (A_k is constant along each line, 0.5 where the combination is 0, direction $(w_{k1}, w_{k2})$): it is in the notes; the slide carries the width formula, the norm display and the three fitted steps. (d) The chapter's display in Activation functions: nonlinear is on one line; the slide breaks it before the second equals sign with an `aligned` environment (no change to the terms). (e) The test error table's footnote sentences (the standard error, 1.3 percentage points; K = 1, 3, 10 within about 1.3 standard errors; K = 30 about 4 standard errors worse) are in the notes of Test error only. (f) The Conclusion has six items; the chapter's $K(p + 2) + 1$ is not among them (it is on Parameter count) and the smooth step is in the notes. (g) The `For example,` callout (one test cell by hand) and the `Beyond this course` callout are used nowhere, in the deck or in its notes. (h) **The chapter's open `cells` chunk (now opening with `seed <- 20261120` and `set.seed(seed)`) has no code slide**: it is not a model fit, the deck never showed it (the 636 and 373 are quoted on Cells), and a slide for it would add about 1.5 minutes and change the totals; the seed is in the notes of Fit instead. A slide can be added on request. (i) Two proofread items are left to the chapter's author and not applied in the deck: the paired comparison of two test error rates (the notes say "about 1.3 standard errors, too little for this one test split to rank them", the chapter's wording) and the stale-reference fix in the chapter (already made: "Why standardize is under Standardization, below"). (j) The Steps bullets and the along-intensity slide are the places where the deck keeps the chapter's numbers but moves its interpretation ("a gradual step", "nearly a hard step", which units are on or off) to the notes.

**Chapter details that made a slide hard (for the chapter's author).** The Steps subsection has no display for the line along which $A_k$ is constant (only inline math); the slide carries one display, the chapter's inline $\|w_k\| = \left(w_{k1}^2 + w_{k2}^2\right)^{1/2}$, with the width $4/\|w_k\|$ in a lead line. Activation functions has the nonlinearity display on one line, wider than a slide at the deck's equation size, hence the break in (d). The chapter's Output layer has inline equations ($p(x)$, $E[Y \mid x]$ and the error model) that the deck sets as displays. None of these is a defect of the notes.

**Code slides.** Entries 4 (`logistic-fit`, optional), 9 (`nnet-fit`), 20 (`output-glm`, optional) and 22 (`no-hidden-fit`). Each shows the chunk's source copied verbatim from the chapter (without the `#|` lines) in a ` ```r ` block, which is not executed, followed by the chunk's console output copied verbatim from the frozen markdown (with its trailing spaces) in a plain ` ``` ` block; `logistic-fit` has two outputs (`coef(logistic_fit)` and the test error rate), shown in one plain block in the order the chunk prints them. Nothing is trimmed, including the comments and the `set.seed(seed)` lines. The code uses `train`, `test`, `x1`, `x2`, `seed`, `beta_hat` and `activations()`, which the chapter defines in earlier chunks or collapsed Code callouts; as in the chapter they are not on the slide. `nnet-fit` (5 lines of source, 10 of output) is followed by a two-bullet legend for the weight names, and ends at 610 px of 720. Every console block was checked to be a substring of the frozen markdown, and every `r` block of the chapter's source. Code and table slides have no fragments.

**Not in this deck.** Every collapsed `### Code` callout (`cell-plot`, `region-plot`, `hidden-plot`, `activation-plot`, `flexibility-plot`), the `### For example,` callout and the `### Beyond this course` callout; the visible chunks `cells` (the 636 and 373 counts are quoted on Cells), `inputs` (a function definition and two assignments, the standardization, which is on Features in words) and, hidden, `cell-summary`, `nnet-check`, `one-cell`, `output-glm-check` and `no-hidden-check`; the figures `network-data-figure` and `size-data-figure` (repeats of `cell-figure`); the chapter's two Bernoulli and $-\ell$ displays are on Model: probability and Loss, but the chapter's statement that $p(x_i)$ depends on all $K(p + 1) + K + 1$ weights is in the notes of Loss only.

**Display punctuation and symbols.** Every display keeps the chapter's trailing comma where it has one, and the bullets that follow play the part of the chapter's "where"; `\hat` is written `\widehat` throughout, including in the tab titles (`\widehat A_1`) and in the notes' sentences. The Output layer's $p(x) = e^{f(x)}/(1 + e^{f(x)})$ and the Learned features' logit display have no trailing punctuation (the chapter's are inline). **The Model slide's whole display comes before its symbol list**, and each symbol is a short label; the last bullet defines the network's weights. The numbers quoted on slides are the frozen markdown's inline values: 13 and 3 (Parameter count), 232, 45,000, 36,000, 25,000, 0.33, 1.01 and 0.012 (Steps), $-6.80$, 6.50, 7.53 and $-4.43$ (Output estimates), and 0.024, 0.71, 69,000 and 0.45 (along intensity).

**Response variable and explanatory variables.** The class is `class`, segmentation (`WS` well segmented, $y = 1$; `PS` poorly segmented); the explanatory variables are `volume` and `intensity`, $p = 2$, shown on the data slide with their measurement names as sub-bullets, a gap, then the training and test cells. The inputs $x_1$ and $x_2$ are features (standardized logs), named on Features.

**Figure legibility.** Effective tick size is 8.8/72 times the display height in px over the figure height in inches (14 px or more is the target). The cell figures (`cell-figure`, `logistic-figure`, the tab figures) are 1036 by 844 px at 192 dpi (5.4 by 4.4 in); `activation-figure` is 1344 by 691 px (7 by 3.6 in). Display heights were measured in the rendered deck (layout px at 16:9, before reveal's scaling; the three sizes below). Every reused figure is at 14.7 px or more. The grid lines of the figures are even (the cell figures' minor lines sit midway between the powers of 10 in log space, by the chapter's design).

| Figure | Height (in) | Display height (px) | Tick (px) |
|:--|--:|--:|--:|
| `cell-figure`, `logistic-figure` (`height=560`) | 4.4 | 560 | 15.6 |
| `hidden-1-figure` to `hidden-3-figure`, `hidden-output-figure`, `size-1-figure` to `size-30-figure` (tabs, `.fig-tabs`) | 4.4 | 530 | 14.7 |
| `activation-figure` (`height=440`, alone on the slide) | 3.6 | 440 | 14.9 |

## How to read an entry

Entries are numbered by content slide; the title and the transitions are not numbered, and the agenda is entry 0, so the deck's footer numbers (which count every slide) run higher than the entry numbers.

- **tag:** core | optional | transition, with the timing in minutes
- **show:** the type (equation, figure, table, tabset, code, none) and the asset
- **words:** the only prose on the slide; omitted on figure and tabset slides
- **reveal:** what appears on each click
- **say:** speaker notes, never on the slide
- **note:** build and provenance details, including the chapter sentences or values the slide relies on

---

## 0. Today

- **tag:** core (0.5)
- **show:** none, a nested bulleted list in two columns
- **words:** Cell segmentation (Cells, Features, Linear boundary); Single-layer network (Model, Loss, Fit, Parameter count); Hidden units (Steps, Activation functions, Output layer, Output estimates, Learned features, Other features); Flexibility (Boundaries, Test error)
- **say:** distilled from the chapter's five learning objectives (the network, its symbols and $K(p + 2) + 1$; hidden units as learned features compared with basis functions, kernels and trees, and logistic regression as the network without hidden units; the three activation functions, why the activation must be nonlinear, and the output layer; fitting with `nnet()` on standardized inputs and interpreting the hidden units and the output estimates, intercept first; $K$ as flexibility, evaluated by training and test error rate); the chapter's introduction (the first of five lectures on neural networks, examined on the final; ISLR2 Section 10.1); the timing, the drop order and the items left out are in the notes; **no agenda line is skipped when an optional slide is dropped**
- **note:** the list names every part and every `###` the deck spends slides on, in the order of the deck, as a two-column nested list (the first part and the second in the left column, 9 lines; the last two in the right column, 10 lines), which ends at 510 px of 720. The figure and code slides under a heading without a chapter title (the optional ones) are not listed separately.

# Cell segmentation

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the chapter's Question: segmenting a cell in an image means finding the cell's outline before measuring it, and some cells are segmented poorly; can two of the image measurements tell whether a cell was segmented well?
- **note:** relies on the chapter's `**Question.**` paragraph under `### Cells`.

## 1. Cells

- **tag:** core (1)
- **show:** none, a words-only data slide: two blocks of bullets with white space between them
- **words:** "Response: `class`, segmentation (`WS`, well segmented: $y = 1$; `PS`, poorly segmented)" and "Explanatory variables ($p = 2$):" with the sub-bullets "`volume` (`eq_ellipse_prolate_vol_ch_1`)" and "`intensity` (`total_inten_ch_2`)"; then, after a gap, "Training cells: 1,009 (636 `PS`, 373 `WS`)" and "Test cells: 1,010"
- **say:** `modeldata::cells` comes from a study (Hill, LaPan, Li, and Haney, 2007, *BMC Bioinformatics*) that developed models to predict which cells in a high-content screen were well segmented; it holds 2,019 cells, each in class `PS` or `WS`; the observations are cells, and the study's own split, the column `case`, gives the training and the test cells; of the 56 measurements the lecture uses two, `volume`, the measurement `eq_ellipse_prolate_vol_ch_1` (an equivalent prolate ellipsoid volume computed from channel 1, by its name), and `intensity`, `total_inten_ch_2` (the total intensity in channel 2, by its name; the package adds 1 to it so that a value of 0 can be logged); the class coded $y_i = 1$ is `WS`, the second level of the factor
- **note:** the chapter's `**Data.**` paragraph and its `cells` chunk output as a data layout, at 0.7em, the second block set off by a 1em top margin. 636 and 373 are console output (the chunk `count(train, class)`), 1,009 and 1,010 are the chapter's inline sentence "The study's split gives 1,009 training cells and 1,010 test cells" and 2,019 and 56 are inline R, all quoted from the frozen markdown. The chapter's `cells` chunk now opens with `seed <- 20261120` and `set.seed(seed)`; it is not a model fit, so it has no code slide (see Choices (h)) and the seed is in the notes of Fit. The title is the chapter's `### Cells`.

## 2. Cells: plot

- **tag:** core (1)
- **show:** figure — `cell-figure` (the training cells by volume and intensity, both log scales labeled in the original units, color and shape by class), the figure alone
- **words:** none
- **say:** the well-segmented cells (triangles) sit in a narrow band of high intensity, from about 30,000 up to 270,000; below 30,000 almost every cell is poorly segmented, 3.5% of those training cells being `WS`, against 54.2% above it; the two classes overlap inside the band, so no line or band separates them perfectly; the axes are the base-10 logs, labeled in the original units, one standard deviation of each log the same length
- **note:** the chapter's `cell-figure`, 5.4 by 4.4 inches, at `height=560`; the values are inline R, quoted from the frozen markdown. **The title is not a chapter heading** (the figure sits under `### Cells`); it follows the "plot" suffix of the earlier decks.

## 3. Features

- **tag:** core (1)
- **show:** none, a short list
- **words:** "Inputs: base-10 logs, standardized with the training cells' means and standard deviations" with the sub-bullets "$x_1$ from `volume`" and "$x_2$ from `intensity`"; "Test cells: the training cells' means and standard deviations"
- **say:** both explanatory variables are right-skewed, the largest `volume` among the training cells about 100 times the smallest and the largest `intensity` about 400,000 times the smallest, so the features that enter every model are their base-10 logs, standardized with the training cells' means and standard deviations; a network calls the features that enter it its inputs; why standardize: `nnet()` draws its starting weights uniformly from $-0.7$ to $0.7$ (`rang`), on an input measured in tens of thousands such as `intensity` unlogged a weight of that size makes the linear combination huge, the sigmoid is flat there at 0 or 1 and the minimization barely moves, on standardized inputs the combinations are of order 1 where the sigmoid is steep; standardizing also puts every weight on the same scale, which matters when the weights are penalized (a later lecture)
- **note:** the chapter's `### Features` and `### Standardization` (the second only in the notes; see Choices (a)); the `inputs` chunk is a function definition, so it is not on a slide. The slide is words-only, a list of the lecture's inputs, not an explanation.

## 4. Linear boundary: fit

- **tag:** optional (1.5), the second to drop
- **show:** code — chunk `logistic-fit` (`glm()` on `x1` and `x2`, `coef()`, the test predictions classified at 0.5 and the test error rate) and its two console outputs
- **words:** none
- **say:** logistic regression on the two features draws a line; its fit to the training cells and its test error rate, classifying at probability 0.5, with `WS` the modeled class; the numbers it prints return in the Test error table and on Other features: no hidden units; **if dropped, nothing to add**: the notes of the core Linear boundary slide already say it is logistic regression on the two features, give the estimates and the test error rate of 27.8%, against 34.3% for classifying every test cell `PS`
- **note:** the chapter's `logistic-fit` chunk (7 lines of source: two comments, three statements, the `mean()` line and a blank line), verbatim, with its two printouts in one block (the coefficient vector and `[1] 0.2782178`); ends at 380 px. Nothing core refers to it.

## 5. Linear boundary

- **tag:** core (1.5)
- **show:** figure — `logistic-figure` (the logistic regression's `WS` region shaded and its boundary $\widehat p(x) = 0.5$ drawn, the training cells on top), the figure alone
- **words:** none
- **say:** the shaded region is classified `WS` and the black line is the boundary; the line runs through the lower part of the band, so the well-segmented cells below it are misclassified, and everything above it is classified `WS`, however bright or large; the test error rate is 27.8%, against 34.3% for classifying every test cell `PS`; this is the model the network has to beat; **it opens by saying the line is logistic regression on the two features (`WS` the modeled class, classified at probability 0.5) and gives the estimates, $-1.3132410$, $-0.1718529$ and $2.5055267$, the `glm` row of Other features: no hidden units, so the sentences survive the drop of Linear boundary: fit**
- **note:** the chapter's `logistic-figure` and the paragraph after it, 5.4 by 4.4 inches at `height=560`; the 27.8% and 34.3% are inline R, quoted from the frozen markdown. The title is the chapter's `### Linear boundary`.

# Single-layer network

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** this lecture builds a neural network with one hidden layer out of two things the course already has, logistic regression and features built from the explanatory variables; the diagram behind the name has three layers: the $p$ inputs, the $K$ hidden units (the hidden layer), each computing $A_k$ from all the inputs, and the output, computing $f(x)$ from all the $A_k$
- **note:** the chapter's opening paragraph and its sentence on the layers (the chapter's repeat of the cells' figure under this heading is not on a slide).

## 6. Model

- **tag:** core (3)
- **show:** equation — the chapter's single-layer network display, whole before its symbol list
- **words:** "$x = (x_1, \ldots, x_p)$ — the $p$ inputs"; "$K$ — number of hidden units"; "$w_{k0}$; $w_{k1}, \ldots, w_{kp}$ — intercept and weights of hidden unit $k$"; "$g$ — activation function, a fixed nonlinear function of one number"; "$A_k$ — activation of hidden unit $k$ at $x$"; "$\beta_0$; $\beta_1, \ldots, \beta_K$ — intercept and weights of the output"; "All the $w_{kj}$ and $\beta_k$ together — the network's weights"
- **reveal:** the display on arrival, then one bullet per click (7 clicks, `.incremental`)
- **say:** a single-layer neural network with $K$ hidden units models a function of $p$ inputs as the display; a single subscript $j$ on a generic point $x$ names its $j$th coordinate, as in the support vector chapters, and observation $i$'s coordinates are always $x_{ij}$; $K$ is the textbook's symbol, not the number of classes of the classification lectures nor the number of neighbors in KNN; $g$ is not the link function of the generalized linear models lecture; all the $w_{kj}$ and $\beta_k$ are parameters, estimated from the training data
- **note:** the chapter's `### Model` display (verbatim, with its trailing comma) and its symbol list compressed to labels; the notes carry the chapter's two clarifying parentheses ($K$, $g$) and the subscript remark. The chapter's sentence about the three layers is in the notes of the Single-layer network transition.

## 7. Model: probability

- **tag:** core (1.5)
- **show:** equation — the chapter's Bernoulli model display for two classes, then two labels
- **words:** "Two classes:" above the display; then "$p(x)$ — probability that a cell with inputs $x$ is well segmented" and "$p = 2$ for the cells: the inputs are $x_1$ and $x_2$"
- **reveal:** the lead line and the display on arrival, then one bullet per click (2 clicks, `.incremental`)
- **say:** for the cells, $p = 2$: the inputs are the features $x_1$ and $x_2$; with two classes the model for the observations is the display, where $p(x)$ is the probability that a cell with inputs $x$ is well segmented; the bare $p$ is the number of inputs, $p(x)$ with its argument is the probability, as in the logistic regression lectures
- **note:** the chapter's second display under `### Model`, verbatim with its trailing comma; the title is the chapter's `### Model` with a suffix (the chapter's subsection holds both displays; one idea per slide).

## 8. Loss

- **tag:** core (1.5)
- **show:** equation — the chapter's $-\ell$ display, then three lines
- **words:** "Negative log-likelihood of the Bernoulli model: $n$ times the training log loss"; "No closed-form minimizer; can have several local minima"; "Quantitative response: residual sum of squares, $\sum_i\left[y_i - f(x_i)\right]^2$"
- **reveal:** the display on arrival, then one bullet per click (3 clicks, `.incremental`)
- **say:** for two classes the weights are estimated by minimizing the negative log-likelihood of the Bernoulli model, which is $n$ times the training log loss, as in logistic regression; for a quantitative response the loss is the residual sum of squares; $p(x_i)$ depends on all $K(p + 1) + K + 1$ weights, nonlinearly, and $-\ell$ has no closed-form minimizer and can have several local minima; `nnet()` minimizes it numerically, starting from random weights; how the minimization works, and what the starting weights do to it, is the next lecture
- **note:** the chapter's `### Loss`, display verbatim with its trailing comma, three statements cut to fragments.

## 9. Fit

- **tag:** core (2.5)
- **show:** code — chunk `nnet-fit` (`set.seed(seed)`, `nnet(class ~ x1 + x2, ..., size = 3, maxit = 2000, trace = FALSE)` and `summary(fit)`) and its console printout, then a two-bullet legend for the weight names
- **words:** "`b->h1`: $\widehat w_{10}$; `i1->h1`, `i2->h1`: $\widehat w_{11}$, $\widehat w_{12}$" and "`b->o`: $\widehat\beta_0$; `h1->o` to `h3->o`: $\widehat\beta_1$ to $\widehat\beta_3$"
- **reveal:** none (a code slide has no fragments; the legend is shown at once)
- **say:** `nnet()` takes a formula, like `glm()`; with a two-level factor response it models the probability of the second level, `WS`, with the logistic output and the negative log-likelihood above (its entropy fitting); `size` is $K$; `maxit` raises the limit on the number of iterations from its default of 100 so that the minimization finishes; `trace = FALSE` silences the progress report; the first line of the printout says the network is 2-3-1, $p = 2$ inputs, $K = 3$ hidden units, one output, with 13 weights; each row of weights is one unit and the last row is the output; `nnet()` writes `b` for bias, the machine learning word for an intercept, and these notes use intercept; the inputs are standardized, for the reason in the notes of Features; the seed is 20261120, the date the chapter was created, set in the chapter's first open chunk and before every fit that starts from random weights
- **note:** the chapter's `nnet-fit` chunk (5 lines of source, with its comment, `set.seed(seed)` and the wrapped call), verbatim, and its printout verbatim from the frozen markdown (10 lines, with trailing spaces); the legend is the chapter's paragraph after the chunk cut to two lines; ends at 610 px of 720. The weights quoted later ($-6.80$, 6.50, 7.53, $-4.43$) are the last row of this printout.

## 10. Parameter count

- **tag:** core (1.5)
- **show:** equation — the chapter's count display, with a lead line and two lines
- **words:** "Hidden unit: $p + 1$ weights; output: $K + 1$ weights" above the display; then "Cells: $3(2 + 2) + 1 = 13$" and "Logistic regression on the same inputs: $p + 1 = 3$"
- **reveal:** the lead line and the display on arrival, then one bullet per click (2 clicks, `.incremental`)
- **say:** each hidden unit has an intercept and one weight per input, $p + 1$ weights, and the output has an intercept and one weight per hidden unit, $K + 1$; every hidden unit costs $p + 2$ parameters; **this derivation is an assessed result** (the learning objective says derive)
- **note:** the chapter's `### Parameter count`, display verbatim with its trailing comma; 13 and 3 are inline R (the `3(2 + 2) + 1` is the chapter's own inline expression), quoted from the frozen markdown.

# Hidden units

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the tabs show the training cells with the activation of each fitted hidden unit, shaded from white ($\widehat A_k = 0$) to grey ($\widehat A_k = 1$), with a dashed line where $\widehat A_k = 0.5$; the last tab shades the estimated probability $\widehat p(x)$ the same way and draws the boundary $\widehat p(x) = 0.5$
- **note:** the chapter's sentence introducing the tabs.

## 11. Hidden units

- **tag:** core (4)
- **show:** tabset — `hidden-1-figure`, `hidden-2-figure`, `hidden-3-figure` and `hidden-output-figure` (tabs $\widehat A_1$, $\widehat A_2$, $\widehat A_3$ and $\widehat p(x)$), `.fig-tabs`
- **words:** none (the tab titles are the quantities)
- **say:** the tabs show the training cells with the activation of each fitted unit of the $K = 3$ network (the shading from white to grey and the dashed line at 0.5 are in the transition's notes); each $\widehat A_k$ is a smooth step across a line, and the three lines run across the intensity axis, tilted a little with volume; the last tab's boundary encloses a band, tilted with volume; the network misclassifies 23.3% of the training cells and 23.7% of the test cells, against 27.8% for logistic regression (the Test error table has them)
- **note:** the chapter's `## Hidden units` tabs (chunk `hidden-plot`), 5.4 by 4.4 inches at 530 px (see the legibility table); the tab titles are the chapter's (with `\widehat`); the 23.3%, 23.7% and 27.8% are inline R, quoted from the frozen markdown. The title is the chapter's `## Hidden units`, the same as its transition.

## 12. Steps

- **tag:** core (2)
- **show:** equation and statements — the chapter's inline norm as a display, with a lead line and three statements
- **words:** "$A_k$ goes from 0.12 to 0.88 over $4/\|w_k\|$ standard deviations across its line:" above the chapter's norm display $\|w_k\| = \left(w_{k1}^2 + w_{k2}^2\right)^{1/2}$, then "At the training cells' median volume, 232:"; then "$\widehat A_1$ rises to 1 as intensity rises past 45,000, over 0.33 standard deviations across its line", "$\widehat A_2$ falls to 0 as intensity rises past 36,000, over 1.01 standard deviations across its line" and "$\widehat A_3$ falls to 0 as intensity rises past 25,000, over 0.012 standard deviations across its line" (the chapter's "a gradual step" and "nearly a hard step" are in the notes only)
- **reveal:** the lead line, the display and the median-volume line on arrival, then one bullet per click (3 clicks, `.incremental`)
- **say:** each $\widehat A_k$ in the tabs is a smooth step across a line, which follows from the form of $h_k$, a linear combination of the inputs passed through $g$: with the sigmoid activation that `nnet()` uses (defined on the next slides), $A_k$ is constant along each line $w_{k0} + w_{k1}x_1 + w_{k2}x_2 = c$, equal to 0.5 on the line where the combination is 0, rising toward 1 on one side and falling toward 0 on the other; the direction of the step is $(w_{k1}, w_{k2})$ and its steepness grows with $\|w_k\|$, $A_k$ going from 0.12 to 0.88 as the combination goes from $-2$ to 2, a distance of $4/\|w_k\|$ standard deviations across the line; $\widehat A_3$'s step is that sharp because nothing in $-\ell$ stops its weights from growing, $\|\widehat w_3\| = 321$, and a penalty on the size of the weights, as in ridge regression, is the next lecture's remedy
- **note:** the chapter's `### Steps`, the three bullets verbatim in meaning (the numbers are inline R, quoted from the frozen markdown: 232, 45,000, 36,000, 25,000, 0.33, 1.01, 0.012 and, in the notes, 321); the general claim is in the notes only (see Choices (c)).

## 13. Activation functions

- **tag:** core (1.5)
- **show:** figure — `activation-figure` (the sigmoid, hyperbolic tangent and ReLU against $z$), the figure alone
- **words:** none
- **say:** the figure plots three activation functions against $z$, the linear combination $w_{k0} + \sum_jw_{kj}x_j$ a hidden unit computes; the next slide defines them; `nnet()`'s hidden units use the sigmoid, so each fitted $\widehat A_k$ in the tabs is the sigmoid along the direction $(\widehat w_{k1}, \widehat w_{k2})$
- **note:** the chapter's `activation-figure`, 7 by 3.6 inches at `height=440` (14.9 px ticks).

## 14. Activation functions: definitions

- **tag:** core (2)
- **show:** equation — the chapter's three activation functions, each a display under a label
- **words:** "Sigmoid, from 0 to 1:", "Hyperbolic tangent, from $-1$ to 1:" and "ReLU (rectified linear unit):"
- **reveal:** the sigmoid on arrival; click 1: the hyperbolic tangent; click 2: the ReLU
- **say:** the sigmoid is the logistic function of the logistic regression lectures; the hyperbolic tangent is a sigmoid stretched to run from $-1$ to 1; the ReLU, as in the lasso lecture, is 0 for negative $z$ and $z$ itself for positive $z$, the usual choice in large networks, where it is fast to compute and its slope does not vanish for large $z$
- **note:** the chapter's three-item list; the three formulas verbatim (no trailing punctuation); labels at 0.7em, displays at 0.8em. **The title is not a chapter heading** (the chapter's `### Activation functions` holds the figure, the list and the nonlinearity argument); it follows the colon suffix of the earlier decks.

## 15. Activation functions: nonlinear

- **tag:** core (2.5)
- **show:** equation — the chapter's linear-activation display for $g(z) = z$, broken on two lines (see Choices (d)), then three lines
- **words:** "With $g(z) = z$:" above the display; then "$\beta_0 + \sum_k\beta_kw_{k0}$ — intercept", "$\sum_k\beta_kw_{kj}$ — slope of $x_j$" and "A linear function of the inputs: the hidden layer adds parameters and no flexibility"
- **reveal:** the lead line and the display on arrival, then one bullet per click (3 clicks, `.incremental`)
- **say:** the activation must be nonlinear; with $g(z) = z$ the network is a linear function of the inputs with the intercept and slopes in the legend, so the hidden layer adds parameters and no flexibility; on the cells the three fitted units would then add up to a single line, the boundary logistic regression already drew
- **note:** the chapter's paragraph and display after the list, the display verbatim except for the line break; the closing line is the chapter's own sentence.

## 16. Output layer

- **tag:** core (2)
- **show:** equation — the chapter's two output equations, each a display under a lead line
- **words:** "Two classes: $f(x)$ is on the log-odds scale" above the first display; then "`WS` when $\widehat p(x) > 0.5$, that is, when $\widehat f(x) > 0$"; "Quantitative response: the output is $f(x)$ itself" above the second display; then "$\sigma^2$ — error variance; minimizing the residual sum of squares is maximum likelihood" and "`nnet()`: `linout = TRUE`"; the second display is $E[Y \mid x] = f(x)$ and $Y_i = f(x_i) + \epsilon_i$ with $\epsilon_i \stackrel{ind}{\sim} N\left(0, \sigma^2\right)$, on two aligned lines
- **reveal:** the two-class block on arrival; click 1: the quantitative block (one fragment)
- **say:** two classes: the output $f(x)$ is on the log-odds scale, and the logistic function turns it into the probability $p(x)$ of the class coded 1, exactly as the linear predictor does in logistic regression, and a new observation is classified `WS` when $\widehat p(x) > 0.5$, that is, when $\widehat f(x) > 0$; quantitative response: the output is $f(x)$ itself, the identity, modeling the mean as linear regression does, with $Y_i = f(x_i) + \epsilon_i$ and the $\epsilon_i$ independent $N(0, \sigma^2)$, under which minimizing the residual sum of squares is maximum likelihood ($\sigma^2$ is the error variance), which `nnet()` fits with `linout = TRUE` (linear output); the hidden layer is unchanged, only the last step and the loss differ (the loss is the residual sum of squares, on Loss)
- **note:** the chapter's `### Output layer`, two bold paragraphs; the chapter's inline $p(x) = e^{f(x)}/\left(1 + e^{f(x)}\right)$ and the quantitative response's $E[Y \mid x] = f(x)$ and $Y_i = f(x_i) + \epsilon_i$ with $\epsilon_i \stackrel{ind}{\sim} N\left(0, \sigma^2\right)$ are set as displays (the chapter's sentence about maximum likelihood is the first bullet after the second display).

## 17. Output estimates

- **tag:** core (2)
- **show:** none, two statements with the four estimates
- **words:** "$\widehat\beta_0 = -6.80$ — estimated log-odds of `WS` with every hidden unit off ($\widehat A_k = 0$)"; "$\widehat\beta_k$ — change in the estimated log-odds when unit $k$ turns fully on" with the sub-bullet "$\widehat\beta_1 = 6.50$, $\widehat\beta_2 = 7.53$, $\widehat\beta_3 = -4.43$"
- **reveal:** one bullet per click (the sub-bullet is its own fragment under `.incremental`; 3 clicks)
- **say:** the intercept comes first: $\widehat\beta_0 = -6.80$ is the estimated log-odds of `WS` when every hidden unit is off, and each $\widehat\beta_k$ is the change in the estimated log-odds when unit $k$ turns fully on, 6.50, 7.53 and $-4.43$, the last row of the printout on Fit; unlike a logistic regression estimate, $\widehat\beta_k$ is not the change per unit of an input, because $\widehat A_k$ is not one, it is a feature the fit built; **if Output estimates: along intensity is dropped, say** the chapter's three sentences (intensity 1: $\widehat p(x) = 0.024$; the peak 0.71 at 69,000; intensity 300,000: 0.45)
- **note:** the chapter's first paragraph of `### Output estimates`, the intercept first; the numbers are inline R, quoted from the frozen markdown. The "not the change per unit of an input" sentence is the chapter's and is in the notes only.

## 18. Output estimates: along intensity

- **tag:** optional (2), the third to drop
- **show:** none, a lead line and three statements
- **words:** "At the training cells' median volume, up the intensity axis:" above the list; then "Intensity 1: $\widehat p(x) = 0.024$", "Intensity 69,000: $\widehat p(x)$ peaks at 0.71" and "Intensity 300,000: $\widehat p(x) = 0.45$" (which units are on or off, the chapter's interpretation, is in the notes only)
- **reveal:** the lead line on arrival, then one bullet per click (3 clicks, `.incremental`)
- **say:** this follows the median volume, 232, up the intensity axis through the three steps of the Hidden units tabs, $\widehat p(x)$ being the last tab's shading along that line; the notes carry the chapter's three sentences with which units are on or off; **if dropped, say** the three sentences in the notes of Output estimates (the same sentences)
- **note:** the chapter's second paragraph of `### Output estimates`, cut to the three probabilities; the numbers (1, 0.024, 0.71, 69,000, 300,000, 0.45) are inline R, quoted from the frozen markdown. The chapter's closing sentences of that paragraph (the boundary encloses a band, the error rates) are in the notes of Hidden units and of Test error. The title adds a suffix to the chapter's `### Output estimates`.

## 19. Learned features

- **tag:** core (2)
- **show:** equation — the chapter's logit display for the logistic regression on the $K$ features, then three lines
- **words:** "Given the $A_k$, a logistic regression on $K$ features:" above the display; then "$A_k = h_k(x)$ — a feature, entering linearly with weight $\beta_k$", "Feature engineering: the $h_j$ fixed before the fit, only the $\beta_j$ estimated" and "Network: each $h_k$ has its own weights $w_{k0}, \ldots, w_{kp}$, estimated with the $\beta_k$; it learns its features"
- **reveal:** the lead line and the display on arrival, then one bullet per click (3 clicks, `.incremental`)
- **say:** each $A_k = h_k(x)$ is a feature, a function of the inputs that enters $f(x)$ linearly with weight $\beta_k$; given the $A_k$ the model is a logistic regression on $K$ features, which is the model of the feature engineering lecture with $h_k$ in place of $h_j$, and one difference: there the basis functions were fixed before the fit (a square, a product) and only the $\beta_j$ were estimated, here each $h_k$ has its own weights, estimated together with the $\beta_k$, so the network learns its features from the data; **if Learned features: check is dropped, say** that refitting `glm()` with the three fitted activations as features gives back the output estimates, because at the minimum of $-\ell$ the $\beta_k$ are the maximum likelihood estimates for those features, the two rows agreeing to about the third decimal (the printout's values are in the notes)
- **note:** the chapter's `### Learned features` first paragraph; the chapter's inline logit display is set as a display, without punctuation. The title is the chapter's.

## 20. Learned features: check

- **tag:** optional (1.5), the first to drop
- **show:** code — chunk `output-glm` (`activations(fit, train)`, `glm()` on the activations and the `rbind()` of the two sets of estimates) and its console output
- **words:** none
- **say:** logistic regression on the fitted activations as features: the `glm()` row is the maximum likelihood estimates for those three features, and it gives back the network's output estimates (the `nnet` row), because at the minimum of $-\ell$ the $\beta_k$ are the maximum likelihood estimates for those features; `activations()` is the chapter's helper (in a collapsed Code callout) and `A_train` holds the fitted activations of the training cells; **if dropped, say** the sentence in the notes of Learned features
- **note:** the chapter's `output-glm` chunk (4 lines of source with its comment), verbatim, with its printout (the two rows, with the values to six decimals); ends at 300 px. Nothing core refers to it.

## 21. Other features

- **tag:** core (1.5)
- **show:** none, three statements
- **words:** "Basis functions chosen by hand: fixed before the fit"; "Kernels: inner product of enlarged features, never listed"; "Trees: indicators $\mathrm{I}(x \in R_\ell)$, found by greedy splits"
- **reveal:** one bullet per click (3 clicks, `.incremental`)
- **say:** the course has built features three other ways; basis functions chosen by hand (feature engineering: powers, products, indicators of bins) are fixed before the fit, so the fit estimates only their weights; kernels (support vector machines): a polynomial or radial kernel is the inner product of an enlarged set of features, fixed by the kernel and its tuning parameters, never listed; trees: each leaf is an indicator feature of a rectangular region and the regions are found from the data by greedy splits on one explanatory variable at a time; a network is closest to a tree in that its features are found from the data and closest to basis functions in that its features are smooth functions of all the inputs; unlike a tree's, its steps can face any direction, not only along an axis
- **note:** the chapter's `### Other features` three bullets compressed to fragments (the chapter's closing comparison is in the notes only).

## 22. Other features: no hidden units

- **tag:** core (2)
- **show:** equation and code — the chapter's $f(x) = \beta_0 + \sum_j\beta_jx_j$ for $K = 0$, then chunk `no-hidden-fit` and its console output
- **words:** "Logistic regression is the network without hidden units, $K = 0$:" above the display
- **reveal:** none (a code slide has no fragments)
- **say:** with $K = 0$ and the inputs connected directly to the output, $f(x) = \beta_0 + \sum_j\beta_jx_j$, the linear predictor of logistic regression; `nnet()` fits that network with `size = 0` and `skip = TRUE` (skip-layer connections, from the inputs straight to the output), and on the cells its estimates are those of `glm()`, the two rows of the printout agreeing to about six decimals
- **note:** the chapter's bold sentence and inline display under `### Other features`, then the `no-hidden-fit` chunk (5 lines of source, with its comment, `set.seed(seed)` and the wrapped call), verbatim, with its printout (the `nnet` and `glm` rows); ends at 495 px. **The title is not a chapter heading** (the chunk sits under `### Other features`), with the colon suffix.

# Flexibility

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the number of hidden units $K$ controls the flexibility; the tabs show networks with $K = 1$, 3, 10 and 30 hidden units, each the best of 5 fits from random starting weights, by the minimized $-\ell$ (different starts can stop at different local minima, the next lecture's subject); the $K = 3$ network is the fit of the Fit slide
- **note:** the chapter's paragraph after the Boundaries tabs, in its first sentence.

## 23. Boundaries

- **tag:** core (4)
- **show:** tabset — `size-1-figure`, `size-3-figure`, `size-10-figure` and `size-30-figure` (tabs K = 1, 3, 10, 30: the `WS` region shaded and the boundary $\widehat p(x) = 0.5$ drawn), `.fig-tabs`
- **words:** none (the tab titles are the values of $K$)
- **say:** the tabs show the networks with $K = 1$, 3, 10 and 30 hidden units (the chapter's first tab, the training cells alone, is not repeated), each the best of 5 fits from random starting weights; with $K = 1$ the boundary is a line, $\widehat p(x)$ being an increasing or decreasing function of the one unit's linear combination, but different from logistic regression's line, because $\widehat p(x)$ runs only between 0.034 and 0.637 rather than from 0 to 1; with $K = 3$ the boundary encloses the band; with $K = 10$ and $K = 30$ it bends around small groups of training cells and adds regions where there are few cells or none, including thin slivers where $\widehat p(x)$ only just reaches 0.5
- **note:** the chapter's `### Boundaries` tabs (chunk `flexibility-plot`), 5.4 by 4.4 inches at 530 px; the tab titles are the chapter's; 0.034 and 0.637 are inline R, quoted from the frozen markdown. The title is the chapter's `### Boundaries`.

## 24. Test error

- **tag:** core (3)
- **show:** table — the chapter's `size_kable` (logistic regression and the networks with $K = 1$, 3, 10 and 30: parameters, training log loss, training error rate, test error rate), the frozen pipe table verbatim, in an `auto-table` div
- **words:** none
- **say:** the training log loss falls as $K$ grows, from 0.471 with $K = 1$ to 0.326 with $K = 30$, and the test error rate does not follow; with 1,010 test cells the standard error of a test error rate near 23.7% is 1.3 percentage points; the networks with $K = 1$, 3 and 10 differ by at most 1.8 percentage points, about 1.3 standard errors, too little for this one test split to rank them; $K = 30$ is 5.1 percentage points worse than $K = 3$, about 4 standard errors, and worse than logistic regression's 27.8%, the overfitting of every flexible method in the course; $K$ is a tuning parameter, and choosing it by cross-validation on the training cells, with the penalty that controls flexibility without changing $K$, is for later lectures, which also compare networks with the course's other classifiers
- **note:** the chapter's `size-table` output, copied from the frozen markdown as is; the numbers in the notes are inline R in the chapter's paragraph. The title is the chapter's `### Test error`.

## 25. Conclusion

- **tag:** core (1.5)
- **show:** a flat list of six takeaways, in the order of the lecture, no nesting, no example numbers
- **words:** "Hidden units are features learned from the data"; "With no hidden units, the network is logistic regression"; "The activation must be nonlinear"; "The output: a probability (two classes) or $f(x)$ itself"; "Standardize the inputs before fitting"; "$K$ sets the flexibility: choose it by cross-validation, not by training error"
- **say:** the chapter's `## Conclusion`: a single-layer network models a function of $p$ inputs as $f(x) = \beta_0 + \sum_k\beta_kA_k$ with $A_k$ a nonlinear activation function of a linear combination of the inputs; the hidden units are features like the basis functions of feature engineering but their weights are estimated with the output's, so the network learns its features from the data, whereas kernels fix them in advance and trees learn indicator features of rectangles; with no hidden units and the inputs connected to the output the network is logistic regression; it has $K(p + 2) + 1$ parameters; the activation must be nonlinear or the network collapses to a linear model, the sigmoid, hyperbolic tangent and ReLU being the common choices, and with the sigmoid each hidden unit is a smooth step across a line in the inputs; for two classes the output is passed through the logistic function and the weights minimize the negative log-likelihood, $n$ times the training log loss, and for a quantitative response the output is $f(x)$ itself and the loss is the residual sum of squares; inputs are standardized before fitting; the number of hidden units sets the flexibility, few giving a boundary close to a line and many eventually overfitting, so $K$ is a tuning parameter chosen by cross-validation on the training data, not by training error, and a single test split with its standard error often cannot separate neighboring values of $K$; the next lecture, fitting neural networks, opens the minimization this lecture left to `nnet()`: gradient descent, backpropagation, the starting weights and penalties on the weights
- **note:** the six items are the chapter's `## Conclusion` paragraphs compressed in its order (hidden units as learned features, logistic regression as the network without hidden units, the nonlinear activation, the output layer, standardization, flexibility and $K$). They do not repeat the agenda item for item and restate no example numbers; $K(p + 2) + 1$ and the smooth step are in the notes only; the next lecture is in the notes only.

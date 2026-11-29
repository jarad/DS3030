# Slide outline: Fitting Neural Networks

(drafted 2026-11-20 from the chapter as proofread and fixed, freeze hash current)

Outline for `20-fitting-neural-networks_slides.qmd` (Wed 2026-12-02, the second of five lectures on neural networks, examined on the final; ISLR2 Section 10.7). **This file is the spec; the deck is built from it, and this file describes the deck as it stands.** Edit it freely and ask for the deck to be refreshed.

Drafted against `20-fitting-neural-networks.qmd`, which is not committed yet, so the deck's `derived-from` comment reads `@ uncommitted` for the instructor's publish step to replace with the chapter's commit. The frozen output `_freeze/10-deep-learning/20-fitting-neural-networks/execute-results/html.json` is current: its recorded `hash` (`14c5b75c1d211c3dd5ba9aaca7a33372`) equals the md5 of the chapter file as it stands, which already carries the "Slides for this lecture" link (`20-fitting-neural-networks_slides.html`) on the line after `# Fitting Neural Networks`, so the chapter was not edited.

**What the deck is.** 45 slides including the title: the agenda, eight transitions, 35 content slides (the last is the Conclusion), four of them optional. The chapter's `## Cell segmentation`, `## Fitting problem`, `## Loss`, `## Gradient descent`, `## Backpropagation`, `## Stochastic gradient descent`, `## Regularization` and `## Tuning` are the eight parts (each a transition slide). It reuses all 14 PNGs in the chapter's freeze directory (eight of them as the tabs of three tabsets), two kable tables (`decay-kable` on Weight decay: table and `comparison-kable` on Test error), and six code slides: `gradient-descent` (whole chunk, core), `gradient-def` (core), `gradient-check` (core), `null-start` (optional), `fit-best` (optional) and `minibatch-descent` (optional), two of them with console output (`gradient-check` and `null-start`; the others define functions and print nothing). The deck has no new content: every `show:` is a figure, table, equation, code chunk or console printout the chapter already has, or a list cut from the chapter's own sentences. The chapter has one running example, `modeldata::cells` (the study's 1,009 training cells and 1,010 test cells; class `WS`, well segmented, coded $y = 1$, or `PS`; the inputs $x_1$ and $x_2$ are the standardized base-10 logs of `volume` and `intensity`, $p = 2$), as in the previous lecture.

**Timing.** One full 50-minute period on Wed 2026-12-02. **The core slides come to 45.0 minutes** at the estimates below (0.5 + 1 + 1 + 2 + 1.5 + 2 + 0.5 + 1.5 + 1.5 + 1.5 + 1.5 + 1.5 + 1.5 + 2 + 1.5 + 1.5 + 1 + 1.5 + 1 + 1 + 1.5 + 1 + 1.5 + 1.5 + 1.5 + 2 + 1.5 + 1.5 + 1.5 + 1.5 + 2 + 1 = 45.0, in the order of the lecture: the agenda, then entries 1 to 4, 7, 9 to 24, 26 to 35). The backpropagation part (entries 13 to 22) takes 14 of them (1.5 + 1.5 + 1.5 + 2 + 1.5 + 1.5 + 1 + 1.5 + 1 + 1 = 14). **The four optional slides add 5.0 minutes** (Mini-batch gradient descent: code 1.5, Two classes: plot 1.5, Local minima: null start 1 and Local minima: several starts 1), 50.0 for the whole deck: the optional slides fill the period exactly, so the core leaves 5 minutes of slack and the optional slides are taught only if the instructor has the time. The eight transitions are counted as zero minutes.

**Drop order, the first to drop first**, with what to say in place of each dropped slide (the words are in the speaker notes of the core slide named, so the instructor has them in the room):

1. Mini-batch gradient descent: code (entry 25, 1.5): the `minibatch_descent()` function, 16 lines; nothing later uses it. **If dropped, say on Mini-batch gradient descent** (the closing sentence of its notes, "If Mini-batch gradient descent: code is dropped, say"): the function takes a fresh random split into mini-batches in every epoch, one gradient step per mini-batch, and records the training log loss on all the cells after each epoch.
2. Two classes: plot (entry 8, 1.5): the per-observation loss curves with the training cells on them. **If dropped, say on Two classes** (the closing sentences of its notes): a well-segmented cell costs $-\log\widehat p(x_i)$, nothing at 1 and without bound toward 0, and a poorly segmented cell is the mirror image; the median loss is 0.377, the largest, 4.11, a `WS` cell given probability 0.016 of `WS`; a confident mistake costs far more than a hesitant one; the training log loss, the mean of the points, is 0.456.
3. Local minima: null start (entry 5, 1): the `round(fit_null$wts, 2)` printout of the one start with $K = 1$ that stopped at the null model. **If dropped, say on Local minima** (the closing sentences of its notes): its hidden unit's intercept, 21.05, makes the unit on everywhere (within $4.6 \times 10^{-7}$ of 1), and the output reads $-6.75 + 6.21 = -0.53$, the log odds of the proportion 0.370: the null model. The core Flat regions slide, which comes later, restates the one-unit-on-everywhere fact in its first bullet, so it stands without this slide.
4. Local minima: several starts (entry 6, 1): the `fit_best()` function. **If dropped, say on Local minima**: the remedy is several starts, keeping the fit with the smallest minimized loss, as the previous lecture's $K$ sweep did. The Conclusion's first item ("fit from several random starts") is on a core slide.

No agenda line is skipped when any optional slide is dropped: each optional slide sits in a subsection (Local minima, Two classes, Mini-batch gradient descent) that keeps a core slide, and the optional slides have no agenda line of their own. **The deck is built so that the core stands without any optional slide:** nothing on a core slide refers to an optional slide (the notes of Local minima carry the sentences of both optional Local minima slides).

**Choices to flag.** (a) **The cells' fit has no code slide.** The chapter's `nnet-fit` chunk (`fit <- nnet(...)`, `fit$value / nrow(train)`, output 0.4557635) is the previous lecture's fit again; it is not a new method, so the notes of Cell segmentation: plot carry it (the call, the 0.456, which the dashed lines in the later figures mark). A slide would cost about 1 minute. The chunks `gd-setup` (the model matrix and the starting weights), `gd-run` (2,000 steps from 0.7015 to 0.4650; the Learning rate figure and its notes carry the run) and `tuned-fit` (the refit, test error 0.2316832 and test log loss 0.4557136; the Test error table has both) are also open chunks without a slide, each for the same reason: the numbers are on a figure or table already on a slide. (b) **The `gradient-descent` chunk holds two functions** (`log_loss()` and `gradient_descent()`, 20 lines with comments) and is shown whole on Implementation at `code-med` (0.5em, 20 px type, ending at 585 px of 720) because splitting one chunk across two slides would trim it; the chapter's guideline is about ten lines. (c) **The chapter's displays that are one line wide are broken for the slide:** Forward pass (the four equations on one line with `\qquad`) is set in two rows with an `aligned` environment, Output layer and Hidden layer (long chains of equalities) are broken before the second and third equals signs; no term is changed. (d) **Several displays are inline math in the chapter and are set as displays here** (the chapter's own expressions, nothing added): the slope $\partial\widehat p_i/\partial f_i$ and $\partial f_i/\partial\beta_k$ (lead lines), the hidden-layer gradient $\partial L/\partial w_{kj} = \frac1n\sum_i\delta_{ik}x_{ij}$, the central difference, the penalty's gradient $n\nabla L(\theta) + 2\lambda\theta$, $E[\nabla L_{\mathcal B}(\theta)] = \nabla L(\theta)$, and the numbers on Flat regions. (e) The chapter's `$$ ... $$` display on weight decay's update ends with a colon; the slide drops it. (f) **Not on any slide, in the notes only:** the Taylor expansion after the update rule (a derivation), the quantitative response's $\partial L_i/\partial f_i = 2(f_i - y_i)$, the statement that $-\ell = nL$, the BFGS remark on Learning rate (the Beyond this course callout on BFGS, momentum and Adam is in no slide or note), the intercepts being penalized, the standard-error sentences of Test error and the cross-validation counts (4 of 25 infinite, 16 of 25 within one standard error). (g) The `Beyond this course` callouts (BFGS and Adam; dropout) and the collapsed `### Code` callouts are used nowhere. (h) The Conclusion has six items from the chapter's `## Conclusion`; the squared residual, the swapped-unit count and the next lecture are in its notes only. (i) **Backpropagation is the lecture's heart: 10 content slides and 14 of the core's 45 minutes.** One idea per slide (forward pass, output error, output-layer gradient, hidden error, hidden-layer gradient and the four steps, matrix form, code, flat regions, the numerical check and its output), each equation whole before its symbol list, with one bullet per click. (j) **Symbols defined on the slide where they first appear** (proofread, minimal words): $p$ in the lead line of No closed form, $\mathbf{W}$ and $\mathbf{X}$ in the last bullet of Forward pass (the bullet now reads "$n \times K$ activations; $\mathbf{W}$ the $K \times (p + 1)$ hidden weights, $\mathbf{X}$ the model matrix"), and $h$ in the lead line of Numerical check; $\mathbf{A}$, $e$ and $\boldsymbol{\Delta}$ were already in the legend of Hidden layer: matrix form. (k) The Hidden layer: gradient display is the chapter's `\sum_i` (the limits $i = 1$ to $n$ added earlier were dropped to match the chapter), the mini-batch slide now says "Each observation equally likely to be in $\mathcal{B}$" (the condition for unbiasedness), and the sentence that backpropagation costs one forward and one backward pass is in the notes of Hidden layer: matrix form only, where the chapter has it. (l) Declined: the title Hidden layer: code stays (the chapter displays `gradient()` there by `ref.label`), and the chapter wording nits about typed run settings are the chapter's to fix.

**Chapter details that made a slide hard (for the chapter's author).** (1) The `gradient-descent` chunk defines two functions of different roles; two chunks (`log_loss()` under Forward pass, `gradient_descent()` under Implementation) would let each slide show one function in about ten lines. (2) `minibatch-descent` is 16 lines with comments, over the ten-line guideline for open code. (3) `fit-best` is a function definition with no output, so its code slide shows no console output. (4) The Forward pass, Output layer and Hidden layer displays are single lines over 100 symbols wide, wider than a slide at the deck's equation size, hence the breaks in Choices (c). (5) The numerical-check subsection's central difference, the penalty gradient and the Flat regions numbers are inline math only; the deck sets them as displays or bullets. (6) The Flat regions text says "the null-model start of the Local minima section", whose estimates are in a chunk an optional slide shows; the core Flat regions slide restates the fact in its first bullet. (7) The cross-validation heat maps carry the "Inf" meaning in prose only (it is in the notes of the slide). None of these is a defect of the notes.

**Code slides.** Entries 5 (`null-start`, optional), 6 (`fit-best`, optional), 11 (`gradient-descent`, core), 19 (`gradient-def`, core), 22 (`gradient-check`, core) and 25 (`minibatch-descent`, optional). Each shows the chunk's source copied verbatim from the chapter (without the `#|` lines) in a ` ```r ` block, which is not executed, followed, where the chunk prints something, by the chunk's console output copied verbatim from the frozen markdown (with its trailing spaces) in a plain ` ``` ` block. Nothing is trimmed, including the comments and the `set.seed(seed)` line of `null-start`. `gradient-def` is the chapter's hidden chunk, which the chapter displays by `ref.label` in Hidden layer, so the slide quotes the displayed code. The code uses `W_start`, `beta_start`, `X`, `y`, `weight_names`, `numerical_gradient()`, `train`, `seed` and `nnet()`, which the chapter defines in earlier chunks or collapsed Code callouts; as in the chapter they are not on the slide. The slide files were generated by copying, so every source block is a verbatim copy of the chapter's chunk and every console block a verbatim substring of the frozen markdown; the three long code slides (`gradient-descent`, `gradient-check` with its output and `minibatch-descent`) use the `code-med` class (0.5em) and end at 585, 405 and 490 px of 720. Code, table and tab slides have no fragments.

**Not in this deck.** Every collapsed `### Code` callout (the `cells`, `surface-plot`, `starts-plot`, `loss-plot`, `rate-plot`, `numerical-gradient`, `paths-plot`, `decay-plot`, `stopping-plot`, `cv-plot` and `comparison-table` chunks), the two `### Beyond this course` callouts, and the open chunks without a slide (`nnet-fit`, `gd-setup`, `gd-run`, `tuned-fit`; see Choices (a)); the hidden chunks (`swap-setup`, `null-start-check`, `fit-best-check`, `gd-setup-check`, `null-gradient`). The chapter's data paragraph and the first figure `cell-figure` are one slide (Cell segmentation: plot); no bullet list of the response and explanatory variables is on it (they are in the notes of Cell segmentation, the transition, and in the previous lecture). The `decay-1-figure` to `decay-4-figure` PNGs are the four tabs of Weight decay: plot, the `cv-loss-figure` and `cv-error-figure` PNGs the two tabs of Cross-validation: heat maps, and the `one-weight-figure` and `segment-figure` PNGs the two tabs of Non-convex loss.

**Display punctuation and symbols.** Every display keeps the chapter's trailing comma or period where it has one (Weight decay: update's colon is dropped; the inline-math displays have none), and the bullets that follow play the part of the chapter's "where"; `\hat` is written `\widehat` throughout, including in the Weight decay: table header (`\sum\widehat\theta_m^2`, copied from the frozen markdown with `\hat` replaced) and in the slides' lead lines. **Every equation comes whole before its symbol list**, and each symbol is a short label. The numbers quoted on slides are the frozen markdown's inline values: 13 (No closed form), $4.6 \times 10^{-7}$, $2.8 \times 10^{-8}$ and 0.126 (Flat regions), and the two tables and the console output, copied verbatim. Every other number is in the notes only.

**Response variable and explanatory variables.** The slide that introduces the data is a figure (Cell segmentation: plot), so, per the deck rules, it carries no bullet list; the class is `class` (`WS`, $y = 1$; `PS`) and the explanatory variables are `volume` and `intensity` ($p = 2$), named in the notes of the Cell segmentation transition.

**Figure legibility.** Effective tick size is 8.8/72 times the display height in px over the figure height in inches (14 px or more is the target). The cell figure is 1075 by 883 px at 192 dpi (5.6 by 4.6 in); the two tab figures and the starts, loss, stopping and cross-validation figures are 6.0 to 6.5 by 4.0 in; the learning-rate and paths figures are the chapter's two three-panel figures, 1440 by 652 px (7.5 by 3.4 in), shown at the full slide width (Quarto's `r-stretch` class sizes them to 1280 by 580 px, measured in Chrome at 1280 by 720, so the images carry no `width` attribute), which is far above the 14 px target (at the default `max-height` of 420 px a 4.0 in tabs figure would be 12.8 px, so the tabs use `.wide-tabs` at 500 px). Display heights are the CSS heights set in the deck (layout px at 16:9, before reveal's scaling). Every reused figure is at 14.3 px or more; the grid lines of the figures are even.

| Figure | Height (in) | Display height (px) | Tick (px) |
|:--|--:|--:|--:|
| `cell-figure` (`height=560`) | 4.6 | 560 | 14.9 |
| `one-weight-figure`, `segment-figure` (tabs, `.wide-tabs`) | 4.0 | 500 | 15.3 |
| `starts-figure`, `loss-figure`, `stopping-figure` (`height=500`) | 4.0 | 500 | 15.3 |
| `rate-figure`, `paths-figure` (full width, `r-stretch`) | 3.4 | 580 | 20.8 |
| `decay-1-figure` to `decay-4-figure` (tabs, `.fig-tabs`) | 4.6 | 540 | 14.3 |
| `cv-loss-figure`, `cv-error-figure` (tabs, `.wide-tabs`) | 4.0 | 500 | 15.3 |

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
- **words:** Cell segmentation; Fitting problem (No closed form, Non-convex loss, Local minima); Loss (Two classes, Quantitative response); Gradient descent (Update rule, Implementation, Learning rate); Backpropagation (Forward pass, Output layer, Hidden layer, Flat regions, Numerical check); Stochastic gradient descent (Mini-batch gradient, Paths); Regularization (Weight decay, Early stopping); Tuning (Cross-validation, Test error)
- **say:** distilled from the chapter's six learning objectives (why the weights are estimated by an iterative algorithm, from the shape of the loss, and why fits use several random starts; the loss and gradient descent with a learning rate that is too small or too large; backpropagation, its output-layer part as the logistic regression gradient, and the numerical check; batch, mini-batch and stochastic gradient descent and the epoch; weight decay as the ridge penalty, its gradient, and early stopping; tuning $K$ and $\lambda$ by 10-fold cross-validation and the test comparison with logistic regression); the chapter's introduction (the second of five lectures on neural networks, examined on the final; ISLR2 Section 10.7); the timing, the drop order and the items left out are in the notes; **no agenda line is skipped when an optional slide is dropped**
- **note:** the list names every part and every `###` the deck spends slides on, in the order of the deck, as a two-column nested list at 0.85em (the first four parts in the left column, 12 lines; the last four in the right, 15 lines, ending at 640 px of 720). The optional slides are not listed separately. The chapter's `### Two classes` and `### Quantitative response` are under Loss, and the cells' slide is the chapter's `## Cell segmentation`.

# Cell segmentation

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the chapter's Question and Data paragraphs: as in the previous lecture, can two measurements of a cell's outline tell whether imaging software segmented the cell well, and now, how are the weights of a network that answers it estimated; the data are `modeldata::cells` with the study's own training cells and test cells; the inputs are $x_1$ and $x_2$, the standardized base-10 logs of `volume` and `intensity`; $y_i = 1$ when the cell is `WS`, 0 when `PS`
- **note:** relies on the chapter's `**Question.**` and `**Data.**` paragraphs under `## Cell segmentation`.

## 1. Cell segmentation: plot

- **tag:** core (1)
- **show:** figure — `cell-figure` (the training cells by volume and intensity, both log scales labeled in the original units, color and shape by class), the figure alone
- **words:** none
- **say:** the 1,009 training cells are the points; the well-segmented cells (triangles) sit in a band of high intensity that a line cannot follow, and the previous lecture's network with $K = 3$ hidden units enclosed the band; that fit, `nnet(class ~ x1 + x2, data = train, size = 3, maxit = 2000, trace = FALSE)` from the seed 20261120, has minimized negative log-likelihood `fit$value`, and divided by $n = 1{,}009$ it is the training log loss, 0.456, the dashed line in the later figures
- **note:** the chapter's `cell-figure`, 5.6 by 4.6 inches, at `height=560`; the 1,009 and 0.456 are inline R, quoted from the frozen markdown. **The title is not a chapter heading** (the figure sits under `## Cell segmentation`); it follows the "plot" suffix of the earlier decks. The chapter's `nnet-fit` chunk has no slide (see Choices (a)).

# Fitting problem

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the training cells of the first figure and the network is the $K = 3$ fit to them; this part says why the minimization needs an algorithm: no closed form, a loss that is not convex, and local minima
- **note:** relies on the chapter's one-sentence introduction to `## Fitting problem`.

## 2. No closed form

- **tag:** core (1)
- **show:** none, a lead line and three statements
- **words:** "$\theta$ — all the weights ($K$ hidden units, $p$ inputs: 13 for $K = 3$, $p = 2$); $\widehat\theta$ minimizes the loss"; then "Least squares, ridge regression: linear equations, solved in closed form", "Logistic regression: nonlinear equations, no closed form; the loss is convex, so iteration finds the minimum" and "Network: nonlinear equations; the loss is not convex, so a solution need not be the minimum"
- **reveal:** the lead line on arrival, then one bullet per click (3 clicks, `.incremental`)
- **say:** collect all of a network's weights into one vector $\theta$; with $K = 3$ and $p = 2$ it has $K(p + 2) + 1 = 13$ entries ($K$ counts hidden units, as in the previous lecture); $\widehat\theta$ minimizes the loss; least squares and ridge regression set the gradient to zero and get linear equations; logistic regression gets equations that are nonlinear in $\beta$, but its loss is convex, so `glm()` solves them by iteration and any solution is the minimum; a network's equations are nonlinear too, because every $p(x_i)$ depends on the hidden weights through $g$, and its loss is not convex, so a solution need not be the minimum
- **note:** the chapter's `### No closed form`, three statements cut to fragments; 13 is inline R (`length(fit$wts)`), quoted from the frozen markdown.

## 3. Non-convex loss

- **tag:** core (2)
- **show:** tabset — `one-weight-figure` and `segment-figure` (tabs One weight and Swapped hidden units: the training log loss of the $K = 3$ network along two lines through its estimates), `.wide-tabs`
- **words:** none (the tab titles are the quantities)
- **say:** the tabs show the training log loss of the $K = 3$ network along two lines through $\widehat\theta$, the dashed line the loss at the estimates and the dotted lines the estimates; one weight: far below its estimate $w_{20}$ turns unit 2 off for every training cell and the loss levels off at 0.739, far above it the unit is on for every cell and the loss levels off at 1.664, and a bounded convex function of one variable is constant, so the loss is not convex; swapped hidden units: swapping two units changes nothing the network computes, so $\widehat\theta'$ has the same loss, between them the loss rises to 0.852 at $t = 0.5$, above the chord (the dashed line), so again not convex; every minimum of a network with $K$ hidden units, no two of them identical, has $K!$ copies, one per order of the units, 6 for $K = 3$, and the sigmoid's $g(-z) = 1 - g(z)$ multiplies the count by $2^K$
- **note:** the chapter's `### Non-convex loss` tabs (chunks `one-weight-figure` and `segment-figure`), 6.5 by 4.0 inches at 500 px (see the legibility table); the tab titles are the chapter's; 0.739, 1.664, 0.852, 6 and the 0.456 are inline R, quoted from the frozen markdown. The title is the chapter's `### Non-convex loss`.

## 4. Local minima

- **tag:** core (1.5)
- **show:** figure — `starts-figure` (the training log loss at which each of 20 starts stopped, for $K = 1$, 3 and 10, with the null model's loss dashed), the figure alone
- **words:** none
- **say:** an algorithm that only moves downhill stops wherever the loss stops decreasing, which depends on the start; `nnet()` starts from random weights drawn uniformly from $-0.7$ to 0.7; with $K = 1$, 19 of the 20 starts stopped at the same training log loss, 0.471, and one at the null model's, 0.659; with $K = 3$ the starts stopped from 0.456 to 0.466, and with $K = 10$ from 0.421 to 0.439: different starts, different local minima, spread more widely as $K$ grows; **if Local minima: several starts is dropped, say** that the remedy is several starts, keeping the fit with the smallest minimized loss, as the previous lecture's $K$ sweep did; **if Local minima: null start is dropped, say** that the first $K = 1$ start stopped at the null model: its hidden unit's intercept, 21.05, makes the unit on everywhere, within $4.6 \times 10^{-7}$ of 1, and the output reads $-6.75 + 6.21 = -0.53$, the log odds of the proportion 0.370
- **note:** the chapter's `starts-figure`, 6.0 by 4.0 inches, at `height=500`; the counts and values are inline R, quoted from the frozen markdown. The title is the chapter's `### Local minima`.

## 5. Local minima: null start

- **tag:** optional (1), the third to drop
- **show:** code — chunk `null-start` (`set.seed(seed)`, `nnet(..., size = 1, ...)` and `round(fit_null$wts, 2)`) and its console output
- **words:** none
- **say:** the first $K = 1$ start is the one that stopped at the null model, and these are its estimates: the hidden unit's intercept 21.05, its two weights 0.22 and $-5.15$, then the output's intercept $-6.75$ and weight 6.21; the intercept is so large that the unit is on for every training cell, within $4.6 \times 10^{-7}$ of 1, and every cell gets $\widehat f(x) = -0.53$, the log odds of 0.370, the proportion of well-segmented training cells: the null model; the Backpropagation part shows why a start that reaches this point does not leave it; **if dropped, say** the sentences in the notes of Local minima
- **note:** the chapter's `null-start` chunk (5 lines of source with its comment, `set.seed(seed)` and the wrapped call), verbatim, with its printout (`[1] 21.05  0.22 -5.15 -6.75  6.21`); ends at 275 px. Nothing core refers to it.

## 6. Local minima: several starts

- **tag:** optional (1), the fourth to drop
- **show:** code — chunk `fit-best` (the function that keeps the best of several starts), no console output
- **words:** none
- **say:** the remedy is several starts, keeping the fit with the smallest minimized loss, as the previous lecture's $K$ sweep did; `fit_best()` sets the seed, fits the network from five random starts, takes each fit's minimized criterion `value` and returns the fit with the smallest; its argument `decay` is the penalty of the Regularization part and is 0 until then; the chapter uses it for every network below; **if dropped, say** the sentences in the notes of Local minima
- **note:** the chapter's `fit-best` chunk (12 lines with its comment), verbatim; it is a function definition, so it has no output; ends at 425 px. Nothing core refers to it.

# Loss

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the training cells of the first figure, with the probabilities of the $K = 3$ fit; this part defines the loss gradient descent will minimize, for a two-class response and for a quantitative one
- **note:** relies on the chapter's sentence introducing `## Loss`.

## 7. Two classes

- **tag:** core (2)
- **show:** equation — the chapter's per-observation loss $L_i(\theta)$ and mean $L(\theta)$ display, whole before its symbol list, then four labels
- **words:** "$\theta$ — all of the network's weights"; "$p(x_i)$ — probability that observation $i$ is in the class coded 1"; "$L_i(\theta)$ — minus the log of the probability given the observed class"; "$L(\theta)$ — mean over the $n$ training observations: the training log loss"
- **reveal:** the display on arrival, then one bullet per click (4 clicks, `.incremental`)
- **say:** for a two-class response the per-observation loss of observation $i$ is minus the log of the probability the network gives the observed class, $-\log p(x_i)$ when $y_i = 1$ and $-\log[1 - p(x_i)]$ when $y_i = 0$, and $L$ is its mean, the training log loss of the classification lecture; the negative log-likelihood of the previous lecture is $-\ell(\theta) = nL(\theta)$, the quantity `nnet()` minimizes and reports as `value`, and minimizing either gives the same $\widehat\theta$; this lecture works with the mean, whose size does not grow with $n$; **if Two classes: plot is dropped, say** the closing sentences of the notes (the median loss 0.377, the largest 4.11, a confident mistake costs far more than a hesitant one, the training log loss 0.456)
- **note:** the chapter's `### Two classes` display (verbatim, with its trailing comma, on one line with `\qquad`, which fits the slide at 0.8em) and its four bullets compressed to labels; the $-\ell = nL$ remark is in the notes only. The title is the chapter's.

## 8. Two classes: plot

- **tag:** optional (1.5), the second to drop
- **show:** figure — `loss-figure` (the per-observation loss of each class against the estimated probability of `WS`, with each training cell at its estimated probability), the figure alone
- **words:** none
- **say:** the figure draws $L_i$ against $p(x_i)$ for the two classes and puts each training cell at its estimated probability from the $K = 3$ fit; a well-segmented cell (solid curve) costs $-\log\widehat p(x_i)$, nothing when $\widehat p(x_i) = 1$ and without bound as it goes to 0, and a poorly segmented cell (dashed curve) is the mirror image; most training cells sit near the bottom of their curve, the median loss is 0.377, the largest, 4.11, is a `WS` cell given probability 0.016 of `WS`; a confident mistake costs far more than a hesitant one, and the training log loss, the mean of the points, is 0.456; **if dropped, say** the same sentences on Two classes
- **note:** the chapter's `loss-figure`, 6.0 by 4.0 inches, at `height=500`; 0.377, 4.11, 0.016 and 0.456 are inline R, quoted from the frozen markdown. **The title is not a chapter heading** (the figure sits under `### Two classes`); it follows the "plot" suffix.

## 9. Quantitative response

- **tag:** core (0.5)
- **show:** equation — the chapter's squared-residual display ($L_i$ and $nL = \text{RSS}$), then one label
- **words:** "RSS — the loss of least squares"
- **reveal:** the display on arrival, then the label on one click (`.incremental`)
- **say:** for a quantitative response the output is $f(x)$ itself and the per-observation loss is the squared residual, with $f(x_i)$ a function of $\theta$; $n$ times the mean is the residual sum of squares, the loss of least squares; everything below holds with this loss in place of the log loss; only the first step of backpropagation changes
- **note:** the chapter's `### Quantitative response` display, verbatim with its trailing comma.

# Gradient descent

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the training cells of the first figure, as a model matrix $\mathbf{X}$ with a column of ones and the inputs $x_1$ and $x_2$, and a response vector $y$ of 0s and 1s; the starting weights are the ones `nnet()` drew for the $K = 3$ fit, hidden units first (one row $(w_{k0}, w_{k1}, w_{k2})$ per unit), then the output's $(\beta_0, \ldots, \beta_3)$
- **note:** relies on the chapter's paragraph introducing `## Gradient descent` and its `gd-setup` chunk (which has no slide; see Choices (a)).

## 10. Update rule

- **tag:** core (1.5)
- **show:** equation — the chapter's gradient descent update display, whole before its symbol list, then three labels
- **words:** "$\theta^{(t)}$ — weights after $t$ steps; $\theta^{(0)}$ — starting weights"; "$\nabla L(\theta)$ — gradient of the loss: the partial derivatives $\partial L/\partial\theta_m$, one per weight"; "$\eta > 0$ — learning rate, the size of each step"
- **reveal:** the display on arrival, then one bullet per click (3 clicks, `.incremental`)
- **say:** gradient descent starts from $\theta^{(0)}$ and repeats the display; the gradient points in the direction in which $L$ increases fastest, so $-\nabla L$ is the direction of steepest descent; by a first-order Taylor expansion $L[\theta - \eta\nabla L(\theta)] \approx L(\theta) - \eta\|\nabla L(\theta)\|^2$, which is smaller than $L(\theta)$ for a small enough $\eta$ whenever $\nabla L(\theta) \ne 0$; the steps stop changing $\theta$ where $\nabla L(\theta) = 0$: at the minimum, at a local minimum, or on a flat region such as the null-model start; the textbook writes $\rho$ for the learning rate, and $\eta$ here is unrelated to the linear predictor $\eta_i$ of the generalized linear models lecture
- **note:** the chapter's `### Update rule` display (verbatim, with its trailing comma) and its three bullets compressed to labels; the Taylor expansion (a derivation) is in the notes only.

## 11. Implementation

- **tag:** core (1.5)
- **show:** code — chunk `gradient-descent` (`log_loss()` and `gradient_descent()`, 20 lines with comments), whole, at `code-med`
- **words:** none
- **say:** two short functions carry out the method; `log_loss()` computes $L$ for hidden weights `W`, a $K \times (p + 1)$ matrix with one row per hidden unit, and output weights `beta`, of length $K + 1$, with the log of the probability of the observed class computed on the log scale; `gradient_descent()` takes `steps` steps from the starting weights and records $L$ after each, calling `gradient()`, which returns the gradient in the same two blocks and is the next part's subject; run for 2,000 steps with learning rate 3 from the starting weights it takes the training log loss from 0.7015 to 0.4650, and the Learning rate figure follows the first 200 steps
- **note:** the chapter's `gradient-descent` chunk, verbatim, shown whole (see Choices (b)); ends at 585 px of 720. The chapter's `gd-run` chunk has no slide (Choices (a)); its two numbers are in the notes.

## 12. Learning rate

- **tag:** core (1.5)
- **show:** figure — `rate-figure` (the training log loss after each of the first 200 steps, one panel per learning rate $\eta = 0.3$, 3, 30, on a log scale, the dashed line `nnet()`'s minimum), the figure alone, at full width
- **words:** none
- **say:** the starting weights have training log loss 0.702; too small, $\eta = 0.3$: the loss falls at every step, slowly, to 0.565 after 200 steps and still falling; about right, $\eta = 3$: falls at every step to 0.484; too large, $\eta = 30$: the steps overshoot, the loss rises at 117 of the steps, reaching 6.14, and ends at 1.057; none reaches the dashed line, 0.456, in 200 steps, and the about-right rate run for 2,000 steps is still at 0.465; `nnet()` does not use gradient descent: it uses the BFGS method of `optim()`, which uses the same gradient but scales each step by an approximation to the curvature of the loss and gets there in far fewer steps
- **note:** the chapter's `rate-figure`, 7.5 by 3.4 inches at full slide width (1280 by 580 px, 20.8 px ticks); the values are inline R, quoted from the frozen markdown. The Beyond this course callout on BFGS, momentum and Adam is not used. The title is the chapter's `### Learning rate`.

# Backpropagation

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the training cells and the weights are the starting weights of the previous part; gradient descent needs the gradient, one partial derivative per weight, at every step; backpropagation computes it with the chain rule: a forward pass, then the errors passed backward through the layers
- **note:** relies on the chapter's paragraph introducing `## Backpropagation`.

## 13. Forward pass

- **tag:** core (1.5)
- **show:** equation — the chapter's forward pass display ($z_{ik}$, $A_{ik}$, $f_i$, $\widehat p_i$), whole before its symbol list, then five labels
- **words:** "$z_{ik}$ — linear combination of hidden unit $k$, observation $i$"; "$A_{ik}$ — activation of hidden unit $k$, with $g$ the sigmoid"; "$f_i = f(x_i)$ — output, on the log-odds scale"; "$\widehat p_i = p(x_i)$ — probability of the class coded 1 at the current weights"; "$g\left(\mathbf{X}\mathbf{W}^\top\right)$ — $n \times K$ activations; $\mathbf{W}$ the $K \times (p + 1)$ hidden weights, $\mathbf{X}$ the model matrix"
- **reveal:** the display on arrival, then one bullet per click (5 clicks, `.incremental`)
- **say:** for observation $i$ the network computes in order the four equations (the chapter writes them on one line, the slide in two rows); $z_{ik}$ is the linear combination hidden unit $k$ computes, the $z$ of the previous lecture's activation-function figure; in matrices, with $\mathbf{W}$ the $K \times (p + 1)$ matrix of hidden weights, the $n \times K$ matrix of activations is $g(\mathbf{X}\mathbf{W}^\top)$; this forward pass is what `log_loss()` computes
- **note:** the chapter's `### Forward pass` display (verbatim except for the two-row layout, Choices (c), with its trailing comma) and its list compressed to labels; the matrix form is the chapter's paragraph after the list.

## 14. Output layer

- **tag:** core (1.5)
- **show:** equation — the chapter's chain-rule display for $\partial L_i/\partial f_i = e_i$ (three rows), whole, under the lead line $\partial\widehat p_i/\partial f_i = \widehat p_i(1 - \widehat p_i)$, then one label
- **words:** "$\partial\widehat p_i/\partial f_i = \widehat p_i\left(1 - \widehat p_i\right)$, so" above the display; then "$e_i$ — output error of observation $i$: its estimated probability minus its response"
- **reveal:** the lead line and the display on arrival, then the label on one click (`.incremental`)
- **say:** the chain rule through $\widehat p_i$: since $\partial\widehat p_i/\partial f_i = \widehat p_i(1 - \widehat p_i)$ the display follows, and $e_i$ is the output error, the estimated probability minus the response; for a quantitative response $L_i = (y_i - f_i)^2$ and $\partial L_i/\partial f_i = 2(f_i - y_i)$, which is the output error, and every step below is unchanged
- **note:** the chapter's `### Output layer` first display (verbatim, broken before the second and third equals signs, Choices (c), with its trailing comma); the quantitative response's version is in the notes only.

## 15. Output layer: gradient

- **tag:** core (1.5)
- **show:** equation — the chapter's output-weight gradients ($\partial L/\partial\beta_0$ and $\partial L/\partial\beta_k$) under the lead line $\partial f_i/\partial\beta_0 = 1$, $\partial f_i/\partial\beta_k = A_{ik}$, then two statements
- **words:** "$\partial f_i/\partial\beta_0 = 1$, $\partial f_i/\partial\beta_k = A_{ik}$, so" above the display; then "Logistic regression's gradient: $\frac1n\sum_i\left(\widehat p_i - y_i\right)x_{ij}$" and "Here the same, with the activations $A_{ik}$ in place of the features $x_{ij}$"
- **reveal:** the lead line and the display on arrival, then one bullet per click (2 clicks, `.incremental`)
- **say:** because $f_i$ is linear in the output weights, the derivatives of $f_i$ are 1 and $A_{ik}$, so the gradient is the mean of $e_i$ and of $e_iA_{ik}$; this is the gradient of logistic regression's log loss with the activations in place of the features: given the hidden units, the output layer is a logistic regression on them, as the previous lecture found; this is the learning objective's "show that its output-layer part is the logistic regression gradient"
- **note:** the chapter's `### Output layer` second display (verbatim, with its trailing period) and the paragraph after it; the lead line is the chapter's inline derivatives.

## 16. Hidden layer

- **tag:** core (2)
- **show:** equation — the chapter's hidden-layer chain rule display ($\partial L_i/\partial w_{kj}$ as the product of four derivatives, then $e_i\beta_kg'(z_{ik})x_{ij}$, then $\delta_{ik}x_{ij}$ with $\delta_{ik}$), whole before its symbol list, then three labels
- **words:** "$x_{i0} = 1$ — so $j = 0$ gives the intercept $w_{k0}$"; "$g'$ — derivative of the activation; sigmoid: $g'(z_{ik}) = A_{ik}(1 - A_{ik})$"; "$\delta_{ik}$ — hidden error of unit $k$ for observation $i$: the output error passed back through $\beta_k$ and $g'$"
- **reveal:** the display on arrival, then one bullet per click (3 clicks, `.incremental`)
- **say:** a hidden weight $w_{kj}$ reaches $L_i$ only through $z_{ik}$, then $A_{ik}$, then $f_i$, and the chain rule multiplies the derivative of each link; for the sigmoid $g'(z) = g(z)[1 - g(z)]$; $\delta_{ik}$ is the hidden error: the output error passed back through the weight $\beta_k$ and the slope $g'$ of the unit's activation; it is unrelated to the boosting lecture's depth $\delta$, which carries no subscript
- **note:** the chapter's `### Hidden layer` display (verbatim, broken before the second and third equals signs, Choices (c), with its trailing comma) and its three bullets compressed to labels.

## 17. Hidden layer: gradient

- **tag:** core (1.5)
- **show:** equation and steps — the hidden weights' gradient $\partial L/\partial w_{kj} = \frac1n\sum_i\delta_{ik}x_{ij}$, then the four steps of backpropagation as an ordered list
- **words:** "Backpropagation:" above the list; "Forward pass", "Output errors $e_i$", "Hidden errors $\delta_{ik}$, from the output errors" and "Multiply each error by what feeds its layer"
- **reveal:** the display and the lead line on arrival, then one step per click (4 clicks, `.incremental`)
- **say:** the gradient is the mean of $\delta_{ik}x_{ij}$, the same form as the output layer's, error times input, one layer further back; that is all backpropagation is: compute the forward pass, then the output errors, then the hidden errors from them, and multiply each error by what feeds its layer
- **note:** the chapter's paragraph after the hidden-layer bullets, its inline $\partial L/\partial w_{kj}$ set as a display and its sentence cut to four steps.

## 18. Hidden layer: matrix form

- **tag:** core (1.5)
- **show:** equation — the chapter's matrix gradients $\nabla_\beta L$ and $\nabla_{\mathbf{W}}L$, whole before its symbol list, then four labels
- **words:** "$\mathbf{A}$ — $n \times (K + 1)$ matrix of activations, with a column of ones"; "$e$ — $n$-vector of output errors"; "$\boldsymbol{\Delta}$ — $n \times K$ matrix of hidden errors"; "$\nabla_{\mathbf{W}}L$ — $K \times (p + 1)$ matrix, laid out like $\mathbf{W}$"
- **reveal:** the display on arrival, then one bullet per click (4 clicks, `.incremental`)
- **say:** in matrices the gradient is the display, the second a $K \times (p + 1)$ matrix laid out like $\mathbf{W}$; the cost is one forward pass and one backward pass, a small constant multiple of the cost of computing $L$ itself, however many weights there are
- **note:** the chapter's matrix display (verbatim, with its trailing comma) and the paragraph before it, compressed to labels.

## 19. Hidden layer: code

- **tag:** core (1)
- **show:** code — chunk `gradient-def` (the chapter's hidden chunk, displayed in the chapter by `ref.label` in Hidden layer; 11 lines with its two comment lines), no console output
- **words:** none
- **say:** `gradient()` is the forward pass followed by these two matrix products; `A` holds the activations, `A1` the activations with a column of ones, `e` the output errors and `delta` the hidden errors; the list it returns has the gradient with respect to `W` in the first block and with respect to `beta` in the second, the same two blocks `gradient_descent()` uses
- **note:** the chapter's `gradient-def` chunk, verbatim; ends at 400 px. The title is the chapter's `### Hidden layer` with a suffix.

## 20. Flat regions

- **tag:** core (1.5)
- **show:** none, four statements
- **words:** "Null-model start: the one hidden unit is on for every training cell"; "$g'(z_{i1}) = A_{i1}(1 - A_{i1})$ is at most $4.6 \times 10^{-7}$: every $\delta_{i1}$ nearly 0"; "Largest entry of $\nabla L$ there: $2.8 \times 10^{-8}$, against 0.126 at the starting weights"; "Saturated unit — activation flat at 0 or 1 over the data: stops learning"
- **reveal:** one bullet per click (4 clicks, `.incremental`)
- **say:** the hidden error explains the null-model start of the Local minima part; its one hidden unit is on for every training cell, so $g'(z_{i1})$ is at most $4.6 \times 10^{-7}$ and every $\delta_{i1}$ is nearly 0 whatever the output errors, so the hidden weights get almost no gradient; the output weights solve the output layer's logistic regression on a unit that is always on, so their gradient is 0 too; the largest entry of $\nabla L$ there is $2.8 \times 10^{-8}$, against 0.126 at the starting weights, and any method that follows the gradient stays put; a saturated unit stops learning this way, which is one reason inputs are standardized and starting weights are small
- **note:** the chapter's `### Flat regions` paragraph cut to four statements; the numbers are inline R, quoted from the frozen markdown. The first bullet restates the null-model start so the slide stands without Local minima: null start (Choices of the drop order).

## 21. Numerical check

- **tag:** core (1)
- **show:** equation — the chapter's central difference (inline in the chapter) as a display under a lead line, then two labels
- **words:** "Central difference; $h$ small, $u_m$ has 1 in position $m$ and 0 elsewhere:" above the display; then "Approximates $\partial L/\partial\theta_m$, with an error of order $h^2$" and "Two evaluations of $L$ per weight: too slow to fit with"
- **reveal:** the lead line and the display on arrival, then one bullet per click (2 clicks, `.incremental`)
- **say:** a derivative can be checked without calculus: the central difference, with $u_m$ the vector with 1 in position $m$ and 0 elsewhere and $h$ small, approximates $\partial L/\partial\theta_m$ with an error of order $h^2$; it needs two evaluations of $L$ per weight, so it is too slow to fit with, but it checks the backpropagation formulas; this is the learning objective's "verify it against a numerical gradient"
- **note:** the chapter's `### Numerical check` paragraph, the central difference set as a display (no `≈` added: the "approximates" is the first bullet).

## 22. Numerical check: output

- **tag:** core (1)
- **show:** code — chunk `gradient-check` (the `backprop` and `numerical` vectors, `cbind()`, the row names, `round(t(check), 5)`) and its console output, the two rows of the 13 partial derivatives
- **words:** none
- **say:** at the starting weights, the 13 partial derivatives by backpropagation and by central differences; `numerical_gradient()` is the chapter's helper in a collapsed Code callout and the weight names are $w_{kj}$ (hidden unit $k$, by column $j$) and then $\beta_0$ to $\beta_3$; the largest absolute difference between the two is $4.0 \times 10^{-12}$, against partial derivatives as large as 0.126
- **note:** the chapter's `gradient-check` chunk (6 lines of source with its comment), verbatim, with its printout verbatim from the frozen markdown (the two rows, in two blocks of five and eight columns); ends at 405 px. The values in the notes are inline R, quoted from the frozen markdown.

# Stochastic gradient descent

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the training cells and the starting weights are those of the Gradient descent part; each step of gradient descent computes the gradient over all 1,009 training cells
- **note:** relies on the chapter's paragraph introducing `## Stochastic gradient descent`.

## 23. Mini-batch gradient

- **tag:** core (1.5)
- **show:** equation — the chapter's mini-batch gradient display, whole before its symbol list, then two labels, then a fragment holding the unbiasedness statement as a display with one line
- **words:** "$\mathcal{B}$ — mini-batch: a subset of the training observations"; "$|\mathcal{B}|$ — its size, the batch size"; then "$E\left[\nabla L_{\mathcal{B}}(\theta)\right] = \nabla L(\theta)$" and "Each observation equally likely to be in $\mathcal{B}$: unbiased, at a fraction $|\mathcal{B}|/n$ of the cost"
- **reveal:** the display on arrival, then one bullet per click (2 clicks), then the last display and its line together on one click (one fragment)
- **say:** the loss is a mean, so its gradient is the mean of the per-observation gradients; for a set $\mathcal{B}$ of observations drawn at random the display is the mean over the batch; when each observation is equally likely to be in $\mathcal{B}$ it is in it with probability $|\mathcal{B}|/n$, so the expectation of the mini-batch gradient is $\nabla L(\theta)$: the mini-batch gradient is an unbiased estimate of the gradient at a fraction $|\mathcal{B}|/n$ of the cost
- **note:** the chapter's `### Mini-batch gradient` display (verbatim, with its trailing comma) and bullets, and its expectation sentence, which is inline in the chapter and set as a display here (Choices (d)).

## 24. Mini-batch gradient descent

- **tag:** core (1)
- **show:** none, four statements
- **words:** "Shuffle the training observations, split into mini-batches, one step per mini-batch"; "Epoch: one pass through all $n$ observations, about $n/|\mathcal{B}|$ steps"; "$|\mathcal{B}| = n$: batch gradient descent, one step per epoch"; "$|\mathcal{B}| = 1$: stochastic gradient descent, $n$ steps per epoch"
- **reveal:** one bullet per click (4 clicks, `.incremental`)
- **say:** mini-batch gradient descent shuffles the training observations, splits them into mini-batches and takes one step with each mini-batch's gradient; one pass through all $n$ observations is an epoch; with $|\mathcal{B}| = n$ it is the gradient descent of the previous parts, one step per epoch; with $|\mathcal{B}| = 1$ it is stochastic gradient descent, $n$ steps per epoch, each with one observation's gradient; **if Mini-batch gradient descent: code is dropped, say** that `minibatch_descent()` takes a fresh random split into mini-batches in every epoch, one gradient step for each mini-batch, and records the training log loss on all the cells after each epoch
- **note:** the chapter's paragraph defining the bolded terms, cut to four statements. **The title is the chapter's `### Mini-batch gradient` with a suffix** (the chapter's subsection holds the definition and the code; one idea per slide).

## 25. Mini-batch gradient descent: code

- **tag:** optional (1.5), the first to drop
- **show:** code — chunk `minibatch-descent` (the function, 16 lines with comments), at `code-med`, no console output
- **words:** none
- **say:** `sample(n)` shuffles the observations, `split()` with `ceiling(seq_len(n) / batch_size)` cuts the shuffle into batches, the inner loop takes one gradient step per batch with `gradient()` on that batch's rows, and the loss after each epoch is computed on all the training cells; with `batch_size = n` it is `gradient_descent()`; **if dropped, say** the sentence in the notes of Mini-batch gradient descent
- **note:** the chapter's `minibatch-descent` chunk, verbatim; 16 lines, over the ten-line guideline (see "Chapter details", item 2); ends at 490 px. Nothing core refers to it.

## 26. Paths

- **tag:** core (1.5)
- **show:** figure — `paths-figure` (the training log loss after each of 100 epochs, one panel per batch size: batch, mini-batch of 32, stochastic of 1), the figure alone, at full width
- **words:** none
- **say:** the same starting weights and learning rate, $\eta = 1$, in each panel; an epoch is 1 step of batch gradient descent, 32 steps with mini-batches of 32 and 1,009 steps of stochastic gradient descent, each step cheaper as the batch shrinks; batch: the smoothest path and the slowest, from 0.680 after one epoch to 0.522 after 100; mini-batch: 0.470 after 100 epochs, with wiggles from 0.469 to 0.507 over the last 50; stochastic: 0.665 after one epoch but the noisiest path, from 0.472 to 0.802 over the last 50, each step following one cell's gradient and, with a fixed learning rate, bouncing around the minimum instead of settling; large networks are fit with mini-batches, since a gradient over a few dozen or a few hundred observations is a good enough direction and the data need not fit in memory at once
- **note:** the chapter's `paths-figure`, 7.5 by 3.4 inches at full slide width (1280 by 580 px, 20.8 px ticks); the values are inline R, quoted from the frozen markdown. The title is the chapter's `### Paths`.

# Regularization

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the training cells of the first figure; the previous lecture found that a network with many hidden units bends its boundary around small groups of training cells, and with $K = 10$ its test error rate was above that of $K = 3$
- **note:** relies on the chapter's paragraph introducing `## Regularization`.

## 27. Weight decay

- **tag:** core (1.5)
- **show:** equation — the chapter's penalized criterion display, whole before its symbol list, then two labels
- **words:** "the sum runs over all the weights, the $w_{kj}$ and the $\beta_k$"; "$\lambda \ge 0$ — tuning parameter, `nnet()`'s argument `decay`"
- **reveal:** the display on arrival, then one bullet per click (2 clicks, `.incremental`)
- **say:** weight decay adds the ridge penalty to the loss; for a quantitative response $nL(\theta)$ is the RSS and the criterion is the ridge regression criterion with a network's weights in place of the regression estimates; as in ridge regression the penalty charges the same for a weight on any input, so the inputs must be standardized first; unlike the ridge lecture, `nnet()` penalizes the intercepts $w_{k0}$ and $\beta_0$ too
- **note:** the chapter's `### Weight decay` display (verbatim, with its trailing comma) and its two bullets compressed to labels.

## 28. Weight decay: update

- **tag:** core (1.5)
- **show:** equation — the penalty's gradient $n\nabla L(\theta) + 2\lambda\theta$ (inline in the chapter), then the chapter's update display, then one line
- **words:** "Gradient of the criterion:" above the first display; "Gradient descent on the mean, dividing by $n$:" above the second; then "Every weight is multiplied by a factor just below 1 before each step"
- **reveal:** the first lead line and display on arrival; one click: the second lead line, display and the last line together (one fragment)
- **say:** the penalty's partial derivative with respect to a weight $w$ is $2\lambda w$, so the gradient of the criterion is $n\nabla L(\theta) + 2\lambda\theta$; dividing by $n$, as gradient descent on the mean does, the update becomes the second display: before each step every weight is multiplied by a factor just below 1, so it decays toward 0 unless the loss pulls it back, hence the name; a hidden unit whose weights are kept small stays in the steep middle of the sigmoid, away from the hard steps of large weights
- **note:** the chapter's two paragraphs after the criterion, the gradient as a display (Choices (d)) and the chapter's update display without its trailing colon (Choices (e)). **The title is not a chapter heading** (the chapter's `### Weight decay` holds the criterion, the update, the tabs and the table); it follows the colon suffix of the earlier decks.

## 29. Weight decay: plot

- **tag:** core (2)
- **show:** tabset — `decay-1-figure` to `decay-4-figure` (tabs $\lambda = 0$, 0.01, 0.1, 1: the $K = 10$ network's `WS` region shaded and boundary $\widehat p(x) = 0.5$ drawn, each the best of five starts), `.fig-tabs`
- **words:** none (the tab titles are the values of $\lambda$)
- **say:** the tabs show the $K = 10$ network, each the best of five starts, with weight decay from 0, the previous lecture's fit, to 1; with $\lambda = 0$ the boundary bends around small groups of training cells and adds fragments where there are none, among them a thin diagonal strip across the poorly segmented cells; with $\lambda = 0.01$ it still has holes in the band; with $\lambda = 0.1$ it is a smooth band that closes at large volumes; with $\lambda = 1$ the band's upper edge is gone and the boundary is a single curve, not far from logistic regression's line; the next slide puts numbers on it
- **note:** the chapter's `### Weight decay` tabs (chunks `decay-1-figure` to `decay-4-figure`), 5.6 by 4.6 inches at 540 px (14.3 px ticks, see the legibility table); the tab titles are the chapter's. **The title is not a chapter heading**; it follows the "plot" suffix.

## 30. Weight decay: table

- **tag:** core (1.5)
- **show:** table — the chapter's `decay-kable` (for $\lambda = 0$, 0.01, 0.1, 1: the sum of the squared estimates, training log loss, training error rate, test log loss, test error rate), the frozen pipe table copied verbatim except `\hat` written `\widehat` in the header, in an `auto-table` div
- **words:** none
- **say:** without the penalty the sum of the squared estimates is 1,624,262, because some hidden units are hard steps; with $\lambda = 0.01$ it falls to 938 and with $\lambda = 1$ to 28.6; the training log loss rises with $\lambda$, from 0.424 to 0.490; the test log loss of the unpenalized network is listed as infinite, which is `nnet()`'s arithmetic, not the network's: `nnet()` returns a probability of exactly 0 or 1 when $|f(x)| > 15$, and the hard steps put 11 test cells on the wrong side with $|f(x)|$ up to 199; computed by `log_loss()` on the log scale from the same weights the test log loss is finite but large, 1.829; among the penalized networks it is smallest, 0.459, at $\lambda = 0.1$; the test error rates differ less, from 23.3% to 25.0%; choosing $\lambda$ by the test cells would make them validation data, and the Tuning part chooses it by cross-validation instead
- **note:** the chapter's `decay-table` output, copied from the frozen markdown (the `Inf` is the chapter's); the numbers in the notes are inline R in the chapter's paragraph. **The title is not a chapter heading**; it follows the colon suffix.

## 31. Early stopping

- **tag:** core (1.5)
- **show:** figure — `stopping-figure` (the training and test log loss of a $K = 30$ network every 10 of 10,000 gradient descent steps, on a log scale, the test minimum dotted), the figure alone
- **words:** none
- **say:** the figure follows `gradient_descent()` on a network with $K = 30$ hidden units, for 10,000 steps with $\eta = 1$ from `nnet()`'s starting weights; the training log loss falls throughout, to 0.459; the test log loss falls with it at first, reaches its smallest value, 0.456, after 4,390 steps (the dotted line) and then rises to 0.460 while the training log loss keeps falling: the network has started fitting the training cells' noise; gradient descent from small starting weights fits the broad pattern first and the details later, so stopping before the loss is minimized also regularizes; early stopping ends the fit where the log loss of validation data, observations held out from the fit, is smallest; the test cells play that role in the figure only to show the shape, and in practice the stopping step is chosen with validation data and the test cells are used once, at the end
- **note:** the chapter's `stopping-figure`, 6.5 by 4.0 inches, at `height=500`; the values are inline R, quoted from the frozen markdown. The Beyond this course callout on dropout is not used. The title is the chapter's `### Early stopping`.

# Tuning

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the training cells of the first figure; the number of hidden units $K$ and the weight decay $\lambda$ are both tuning parameters, and they interact: a large $K$ with a large $\lambda$ can be as smooth as a small $K$
- **note:** relies on the chapter's paragraph introducing `## Tuning`.

## 32. Cross-validation

- **tag:** core (1.5)
- **show:** equation — the chapter's $\text{CV}_{(10)}(K, \lambda)$ display, whole before its symbol list, then three labels
- **words:** "$\text{Err}_\ell$ — error rate on fold $\ell$"; "$n_\ell$ — number of cells in fold $\ell$"; "Log loss: $\text{Err}_\ell$ replaced by the log loss on fold $\ell$"
- **reveal:** the display on arrival, then one bullet per click (3 clicks, `.incremental`)
- **say:** the training cells are split at random into 10 folds, the same for every setting; for each pair $(K, \lambda)$ in a grid and each fold $\ell$ the network is fit, the best of three starts, to the other nine folds and its probabilities are computed for the cells in fold $\ell$; as in the cross-validation lecture the display is the size-weighted mean of the fold error rates, and the cross-validation estimate of the log loss replaces $\text{Err}_\ell$ by the log loss on fold $\ell$
- **note:** the chapter's `### Cross-validation` display (verbatim, with its trailing comma) and the sentence after it, compressed to labels; the folds' construction is in the notes only. The title is the chapter's.

## 33. Cross-validation: heat maps

- **tag:** core (1.5)
- **show:** tabset — `cv-loss-figure` and `cv-error-figure` (tabs Log loss and Error rate: the cross-validation estimate for every $K$ and $\lambda$, the chosen pair outlined), `.wide-tabs`
- **words:** none (the tab titles are the estimates)
- **say:** the heat maps show both estimates for every pair with the chosen pair outlined; a cell reads "Inf" when some held-out cell was given probability exactly 0 of its own class; 4 of the 25 settings have an infinite cross-validation log loss, 3 of them without weight decay; the smallest estimate of the log loss, 0.470, is at $K = 3$ and $\lambda = 0.01$, the chosen setting, with error rate 23.9%; the error rates are close together, 16 of the 25 within one standard error (about 1.3 percentage points) of the chosen one's, and the smallest, 23.8%, belongs to the unpenalized $K = 5$ network whose cross-validation log loss is infinite; the log loss uses the probabilities, so it separates settings that the error rate cannot; the chosen network is refit to all the training cells (best of five starts), with test error rate 23.2% and test log loss 0.456
- **note:** the chapter's `### Cross-validation` tabs (chunks `cv-loss-figure` and `cv-error-figure`), 6.0 by 4.0 inches at 500 px; the tab titles are the chapter's; the counts and values are inline R, quoted from the frozen markdown. The chapter's `tuned-fit` chunk has no slide (Choices (a)). **The title is not a chapter heading**; it follows the colon suffix.

## 34. Test error

- **tag:** core (2)
- **show:** table — the chapter's `comparison-kable` (logistic regression, the $K = 3$ network without decay and the tuned network: cross-validation error rate and log loss, then test error rate and log loss), the frozen pipe table verbatim, in an `auto-table` div
- **words:** none
- **say:** the table picks up the previous lecture's comparison, with cross-validation estimates from the same folds before the test values; the tuned network's cross-validation log loss is the smallest of the 25 settings', since it was chosen by it, and so is optimistic; its cross-validation error rate, 23.9%, is not the smallest, which is 23.8%; the test columns are the fair comparison; both networks beat logistic regression on every column: the tuned network misclassifies 23.2% of the 1,010 test cells against 27.8% for logistic regression, and its test log loss is 0.456 against 0.512; the two networks are close, their test error rates differing by 0.5 percentage points, less than the standard error of about 1.3; on two inputs a band needs only a few hidden units, and weight decay's gain shows in the heat map rather than here: with $\lambda = 0.1$ every $K$ in the grid has a cross-validation log loss between 0.473 and 0.478; the next lecture compares networks with the course's other classifiers on all of the study's measurements
- **note:** the chapter's `comparison-display` output (`comparison-kable`), copied from the frozen markdown as is; the numbers in the notes are inline R in the chapter's paragraph. The title is the chapter's `### Test error`.

## 35. Conclusion

- **tag:** core (1)
- **show:** a flat list of six takeaways, in the order of the lecture, no nesting, no example numbers
- **words:** "The loss has no closed-form minimizer and is not convex: fit from several random starts"; "Gradient descent steps against the gradient: the learning rate matters"; "Backpropagation computes the gradient: output errors, then hidden errors"; "Mini-batches give cheap, unbiased gradient estimates"; "Weight decay (the ridge penalty) and early stopping regularize"; "Choose $K$ and $\lambda$ together by cross-validation; judge the tuned network once on the test cells"
- **say:** the chapter's `## Conclusion`: no closed-form estimate and a loss that is not convex (swapped hidden units give copies of every minimum, saturated units give flat regions, different starts stop at different local minima); the loss is the mean of per-observation losses and is minimized by following its gradient, $\theta \leftarrow \theta - \eta\nabla L(\theta)$, too small a learning rate crawling and too large a one overshooting; backpropagation computes the gradient with the chain rule, the output error $\widehat p_i - y_i$ giving the logistic regression gradient with the activations as features and the hidden errors, the output error passed back through $\beta_k$ and $g'$, the hidden weights'; a numerical gradient checks it; a mini-batch's gradient is an unbiased estimate of the full gradient at a fraction of the cost; weight decay is the ridge penalty and shrinks every weight toward 0 at each step, and early stopping ends the fit where the validation loss is smallest; in practice standardize the inputs, fit from several random starts and keep the best, and choose the number of hidden units and the weight decay together by cross-validation, judging the chosen network once on the test data; the next lecture, multilayer neural networks, stacks hidden layers and extends the output layer to more than two classes with the softmax function
- **note:** the six items are the chapter's `## Conclusion` paragraphs compressed in its order (the non-convex loss and several starts, gradient descent and the learning rate, backpropagation, mini-batches, the two regularizers, tuning by cross-validation and the single test evaluation). They do not repeat the agenda item for item and restate no example numbers; the squared residual and the next lecture are in the notes only.

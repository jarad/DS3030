# Slide outline: Multilayer Neural Networks

(drafted 2026-11-20 from the chapter as proofread and fixed, freeze hash current)

Outline for `30-multilayer-neural-networks_slides.qmd` (Fri 2026-12-04, the third of five lectures on neural networks, examined on the final; ISLR2 Sections 10.2 and 10.6). **This file is the spec; the deck is built from it, and this file describes the deck as it stands.** Edit it freely and ask for the deck to be refreshed.

Drafted against `30-multilayer-neural-networks.qmd`, which is not committed yet, so the deck's `derived-from` comment reads `@ uncommitted` for the instructor's publish step to replace with the chapter's commit. The frozen output `_freeze/10-deep-learning/30-multilayer-neural-networks/execute-results/html.json` is current: its recorded `hash` (`06b9f3557758b717c603f02a0b40f454`) equals the md5 of the chapter file as it stands, which already carries the "Slides for this lecture" link (`30-multilayer-neural-networks_slides.html`) on the line after `# Multilayer Neural Networks`, so the chapter was not edited.

**What the deck is.** 43 slides including the title: the agenda, eight transitions, 33 content slides (the last is the Conclusion), six of them optional. The chapter's `## Cell segmentation`, `## Two hidden layers`, `## Backpropagation`, `## Fitting`, `## Depth`, `## Vanishing gradients`, `## Softmax output` and `## Comparison` are the eight parts (each a transition slide). It reuses 8 of the 11 PNGs in the chapter's freeze directory (three PNGs there, `output-shade-figure-1`, `single-figure-1` and `single-again-figure-1`, are not referenced by the frozen markdown: leftovers of an earlier draft of the chapter), four of them as the tabs of three tabsets, two kable tables (`width-table` on Width and depth and `comparison-table` on Results), and seven code slides: `backprop` (core), `scat-fit` (core), `scat-predict` (core), `scat-confusion` (core), `forward` (optional), `gradient-check` (optional) and `train-network` (optional), four of them with console output (`gradient-check`, `scat-fit`, `scat-predict`, `scat-confusion`). The deck has no new content: every `show:` is a figure, table, equation, code chunk or console printout the chapter already has, or a list cut from the chapter's own sentences. The chapter has two datasets: `modeldata::cells` as in the previous two lectures (1,009 training cells and 1,010 test cells; class `WS` coded $y = 1$, or `PS`; the inputs $x_1$ and $x_2$ standardized base-10 logs of `volume` and `intensity`, $p = 2$; all 56 measurements in Comparison) and `modeldata::scat` for the softmax output (110 scats, 101 complete, six measurements, three species).

**Timing.** One full 50-minute period on Fri 2026-12-04. **The core slides come to 45.0 minutes** at the estimates below (0.5 + 1 + 3 + 1 + 1.5 + 1 + 2.5 + 1 + 2.5 + 1 + 2 + 1.5 + 1 + 2.5 + 1.5 + 3 + 0.5 + 2.5 + 1.5 + 1.5 + 1.5 + 1 + 1 + 1.5 + 3 + 2.5 + 1 + 1 = 45.0, in the order of the lecture: the agenda, then entries 1 to 4, 6 to 11, 14, 16 to 20, 22, 24 to 33). The backpropagation part (entries 6 to 11) takes 10 of them (1 + 2.5 + 1 + 2.5 + 1 + 2 = 10). **The six optional slides add 9.0 minutes** (Adaptive learning rate 1.5, Forward pass: code 1, Scats: plot 1.5, Two classes 1.5, Numerical check 1.5 and Learned features 2), 54.0 for the whole deck, more than the period, so they are not all taught. The core leaves 5 minutes of slack, which the last three to drop (Two classes 1.5, Numerical check 1.5 and Learned features 2, 5.0 minutes) fill exactly. The eight transitions are counted as zero minutes.

**Drop order, the first to drop first**, with what to say in place of each dropped slide (the words are in the speaker notes of the core slide named, so the instructor has them in the room):

1. Adaptive learning rate (entry 13, 1.5): the `train_network()` function, 24 lines, shown at `code-small`. **If dropped, say on Two-layer fit** (the closing sentences of its notes): the fits are by gradient descent with an adaptive learning rate, each step kept and its rate grown by 10% if the criterion falls, rejected and its rate halved if it does not, each fit the best of several random starts. The Width and depth table does not refer to the function.
2. Forward pass: code (entry 5, 1): the `sigmoid` list and `forward()`, 22 lines. **If dropped, say on Forward pass** (the closing sentences of its notes): `forward()` computes this pass for any number of layers; the weights are a list of matrices, `weights[[l]]` is $\mathbf{W}^{(l)}$ and $\mathbf{A}^{(l)}$ is `A[[l + 1]]`, since R counts from 1; the loop computes $\mathbf{Z}$ and then $\mathbf{A}$ layer by layer and the last $\mathbf{A}$ is the vector of probabilities; the default `act = sigmoid` is a list holding the activation `g` (`plogis`) and its slope $g'(z) = g(z)[1 - g(z)]$, which `backprop()` calls as `act$slope`. The core Hidden layers: code slide calls `forward()` and, through the default `act = sigmoid`, `act$slope`, all defined on this optional slide; the notes of Forward pass therefore also say that the default `act = sigmoid` is a list holding the activation `g` (`plogis`) and its slope $g'(z) = g(z)[1 - g(z)]$, which `backprop()` calls as `act$slope`, and the notes of Hidden layers: code say that `backprop()` calls `forward()` and `act$slope`.
3. Scats: plot (entry 21, 1.5): the two tabs of the training scats on isotope ratios and on size. **If dropped, say on Scats** (the closing sentences of its notes): the coyote scats have the highest nitrogen ratio (median 8.9 against 6.1 for bobcats), the gray fox scats are the narrowest (median diameter 15.2 against 18.0), and the three species overlap on every measurement.
4. Two classes (entry 23, 1.5): the softmax with $M = 2$ as the logistic function. **If dropped, say on Softmax function** (the closing sentences of its notes): dividing numerator and denominator by $e^{f_2}$ gives the logistic function of $f_2(x) - f_1(x)$; only the difference is determined, so set $f_1(x) = 0$, and $p_2(x) = e^{f(x)}/(1 + e^{f(x)})$ is the first lecture's output layer.
5. Numerical check (entry 12, 1.5): the `gradient-check` chunk and its printout (largest partial derivative $1.0 \times 10^{-2}$, difference $5.8 \times 10^{-12}$). **If dropped, say on Hidden layers: code** (the closing sentences of its notes): central differences, two evaluations per weight, check the formulas; at starting weights for $K_1 = 6$, $K_2 = 4$ the largest of the 51 partial derivatives is $1.0 \times 10^{-2}$ and the two agree to $5.8 \times 10^{-12}$.
6. Learned features (entry 15, 2): the six first-layer and four second-layer activations as two tabs of figures. **If dropped, say on Composed features** (the closing sentences of its notes): every first-layer unit is a smooth step across a straight line, a second-layer unit is $g$ of a combination of those steps, so its 0.5 contour is a curve.

The agenda lists only subsections with a core slide, so **no agenda line is skipped when any optional slide is dropped**: Forward pass and Scats keep a core slide, and Numerical check, Adaptive learning rate, Learned features and Two classes have no agenda line. **The deck is built so that the core stands without any optional slide:** no core slide refers to an optional slide, except that the core Hidden layers: code slide's code uses `forward()`, `sigmoid` and `act$slope`, which are defined on the optional Forward pass: code slide; the notes of Forward pass and of Hidden layers: code carry the words for them (drop order, item 2).

**Objectives that rest on an optional slide.** The chapter's objectives "verify it against a numerical gradient" and "show that with $M = 2$ it is the logistic output" have their slide only in Numerical check (the fifth to drop) and Two classes (the fourth to drop). Each has a spoken "if dropped, say" paragraph in the notes of a core slide (Hidden layers: code and Softmax function, now worded as those objectives), which states the check and the division by $e^{f_2(x)}$ verbally; if either objective should be on a slide, make that slide core (1.5 minutes each, within the 5 minutes of slack).

**Choices to flag.** (a) **The core is the spine.** Two hidden layers (Model, Parameter count, Forward pass), the general backpropagation recursion (Output layer to Hidden layers: code, one idea per slide, each equation whole before its symbol list), Two-layer fit, depth against width (Composed features and the Width and depth table), vanishing gradients with the gradient-size figure, the softmax with the scat example, and the Comparison table with the hedged reading and the paired standard errors. The optional slides are the numerical check, the adaptive learning rate code, the Two classes subsection, the scat plots, the `forward()` code and the learned-features figure. (b) **Single-figure slides are centered** (`fig-align="center"`, with the height set): Cell segmentation: plot and Vanishing gradients: plot; the earlier decks' left-aligned `height=` figures leave the left half blank. (c) **The chapter's displays that are one line wide are broken for the slide:** Hidden layers (the chain-rule display, three equal signs) is set in three rows, the Softmax function display in two rows and Multi-class log loss: gradient in two rows, each broken before an equals sign or after the comma; no term is changed. (d) **Several displays are inline math in the chapter and are set as displays or lead lines here:** $\delta^{(l)}_{ik} = \partial L_i/\partial z^{(l)}_{ik}$ (lead line of Output layer), $z^{(l)}_{ik} = \sum_j w^{(l)}_{kj}A^{(l-1)}_{ij}$ (lead line of Hidden layers: gradient), $6(2 + 1) + 4(6 + 1) + 4 + 1 = 51$ (Parameter count, from the frozen markdown's inline R) and $p_2(x)$ on Two classes. (e) **The Model slide has no bullet for the two-class output** $p(x) = e^{f(x)}/(1 + e^{f(x)})$ and its log loss (the chapter's paragraph after the symbol list): it did not fit under the three-row display at the deck's sizes, so it is in the notes of Model; the same fact is a bullet of Forward pass and the whole of Two classes. The Model display is set at 0.65em instead of 0.8em for the same reason. (f) **Not on any slide, in the notes only:** the Bernoulli model and the log loss of the two-class output (Model), that the single layer with $K = 12$ has 49 weights, within 2 of the two-layer network's 51 ($K = 13$ would be as close; the chapter's "comes nearest" does not say so) (Parameter count), the starting weights of the numerical check (drawn as `nnet()` draws them), the criterion $L + (\lambda/n)\sum\theta_m^2$ and its gradient (Adaptive learning rate), the sentence that the standard error reflects the test cells, not the random starts (Width and depth), that large weights can make the gradient explode (Vanishing gradients: slopes), that adding $c$ to every $f_m$ changes no probability (Softmax function), the standardization of the scats, the standard error of the scat error rate (about 7 percentage points), the chosen settings of the Comparison (cost 1; $K = 2$ and weight decay 1 for the single layer; weight decay 1 for the two-layer network; notes of Classifiers), the lasso's 27 of 56 features, the muffled glm warning in one of ten folds and the range of the held-out probabilities (notes of Results), and the closing paragraph on tabular data and the next lecture. (g) The `### For example,` callout (the first test scat's softmax) and the two `### Beyond this course` callouts (depth separation; scaled starting weights, batch normalization and residual connections) are used nowhere. (h) The Conclusion has six items from the chapter's `## Conclusion`, the weights count and the matrix forward pass being in its notes only. (i) **Width and depth carries one line under its table** (the difference 0.0006 and standard error 0.0024 of the paired test log loss, inline R in the chapter, as a click-in fragment), an exception to "a table slide is the title and the table": the number is not in the table and carries the result of the slide. (j) **Symbols are defined on the slide where they first appear**; $M$ is called "number of classes, indexed $m$ (not the hidden units' $K$)" because the chapter's Softmax function bullet says the later lectures call it $K$.

**Chapter details that made a slide hard (for the chapter's author).** (1) The `forward` chunk defines two objects (`sigmoid` and `forward()`), 22 lines, the `backprop` chunk is 15 lines, the `train-network` chunk is 24 lines and the `scat-fit` chunk is 14 lines (standardization plus the fit), all over the ten-line guideline for open code; the deck shows each whole at `code-med` or `code-small`. (2) The Learned features figures are too tall for the 14 px tick target: `layer-1-figure` is 7.5 by 5.6 inches and `layer-2-figure` 6 by 5.6 inches, so at the 540 px the slide has room for their ticks are 11.8 px (see the table); they would need to be about 4.5 inches tall. (3) The chain-rule display of Hidden layers, the softmax display and the multi-class gradient display are single lines wider than a slide (Choices (c)). (4) The `scat-confusion` chunk has two outputs (the table and the error rate), which the frozen markdown stores as two cells; the slide shows them in one plain block in the order the chunk prints them. (5) The Composed features subsection is one paragraph of prose with no display or figure, so its slide is three bullets cut from it. (6) The Comparison's paired standard errors (lasso 2.6, logistic regression 1.6, two-layer network 1.2 and single-layer network 0.8) exist only as inline R in a sentence, so the slide is a bullet, not a table. (7) The `comparison-fits` chunk, an open chunk that prints the chosen settings, has no slide: its result (cost 1, single-layer $K = 2$ and weight decay 1, two-layer weight decay 1) is in the notes of Classifiers. None of these is a defect of the notes except (2).

**Code slides.** Entries 5 (`forward`, optional), 11 (`backprop`, core), 12 (`gradient-check`, optional), 13 (`train-network`, optional), 26 (`scat-fit`, core), 27 (`scat-predict`, core) and 28 (`scat-confusion`, core). Each shows the chunk's source copied verbatim from the chapter (without the `#|` lines) in a ` ```r ` block, which is not executed, followed, where the chunk prints something, by the chunk's console output copied verbatim from the frozen markdown (with its trailing spaces) in a plain ` ``` ` block; `scat-confusion` has two outputs, shown in one plain block in the order the chunk prints them. Nothing is trimmed, including the comments and the `set.seed(seed)` lines. The code uses `train`, `y_train`, `K_1`, `K_2`, `seed`, `start_weights()`, `numerical_gradient()`, `log_loss()`, `scat_train`, `scat_test` and `nnet()`, which the chapter defines in earlier chunks or collapsed Code callouts; as in the chapter they are not on the slide. Every `r` block was checked to be a substring of the chapter's source and every console block a substring of the frozen markdown. The code slides have no fragments; `forward`, `backprop` and `scat-fit` use `code-med` (0.5em) and `train-network` `code-small` (0.46em); the deepest bottoms are 663 px (`forward`), 481 px (`backprop`), 569 px (`scat-fit`) and 665 px (`train-network`) of 720.

**Not in this deck.** Every collapsed `### Code` callout (the `cells`, `check-helpers`, `feature-plot`, `width-table`, `vanishing-plot`, `scat-plot`, `comparison-setup` and `comparison-table` chunks), the `### For example,` callout and the two `### Beyond this course` callouts; the open chunks `fit-network` (several starts; its idea is in the notes of Two-layer fit), `deep-fit` (the two fits and their printout, repeated by the Width and depth table), `scat` (the split; its counts are on Scats) and `comparison-fits` (the chosen settings), and the hidden chunks (`count-setup`, `gradient-check-test`, `deep-plot`, `vanishing-setup`, `scat-summary`, `scat-check`, `scat-error`, `comparison-notes`). The chapter's data paragraph and first figure are one slide (Cell segmentation: plot) with no bullet list. **The chapter's `### Measures` subsection has no slide**: its sentences (the two evaluations, the support vector machine's missing log loss, the favorable cross-validation estimates of the tuned classifiers, the muffled glm warning and its probability range, the time) are in the notes of Results.

**Display punctuation and symbols.** Every display keeps the chapter's trailing comma or period where it has one; `\hat` is written `\widehat` throughout (only `\widehat p` and `\widehat{\mathbf{P}}` occur). **Every equation comes whole before its symbol list**, and each symbol is a short label. The numbers quoted on slides are the frozen markdown's: 51 (Parameter count), $4^{H} = 1{,}024$ for $H = 5$ (Vanishing gradients: slopes), 0.0006 and 0.0024, the two tables, the confusion matrix and probabilities, the paired standard errors and the 17.4% to 19.0% error range (Results: standard errors), 56 (Classifiers), and the console output. Every other number is in the notes only.

**Response variable and explanatory variables.** The slide that introduces the cells is a figure (Cell segmentation: plot), so it carries no bullet list (the response `class` and the explanatory variables `volume` and `intensity` are in the previous lectures and the notes of the Cell segmentation transition). The slide that introduces the scats is words-only (Scats): the response `Species`, the six explanatory variables, a gap, then the training and test scats.

**Figure legibility.** Effective tick size is 8.8/72 times the display height in px over the figure height in inches (14 px or more is the target). Display heights were MEASURED on the rendered deck in headless Chrome (the live layout, reveal's auto-stretch applied; they equal the CSS heights set in the deck, which is why every figure has an explicit height: `height=560` and `height=500` with `fig-align="center"` on the two single figures, and `max-height` on the tab images). The cell figures are 5.6 by 4.6 inches, the two scat figures 5.6 by 4.2, the gradient-size figure 6 by 4.0, and the learned-feature figures 7.5 and 6.0 by 5.6. **Learned features is below the target (11.8 px)**; the other figures are at 14.4 px or more. The grid lines of the figures are even (the cell figures' minor lines sit midway between powers of 10 in log space, by the chapter's design; the gradient-size figure's minor lines likewise).

| Figure | Height (in) | Display height (px) | Tick (px) |
|:--|--:|--:|--:|
| `cell-figure` (`height=560`) | 4.6 | 560 | 14.9 |
| `narrow-figure`, `deep-figure` (tabs, `.fig-tabs`) | 4.6 | 540 | 14.4 |
| `layer-1-figure`, `layer-2-figure` (tabs, `.fig-tabs`) | 5.6 | 540 | 11.8 |
| `vanishing-figure` (`height=500`) | 4.0 | 500 | 15.3 |
| `isotope-figure`, `size-figure` (tabs, `.wide-tabs`) | 4.2 | 500 | 14.6 |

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
- **words:** Cell segmentation; Two hidden layers (Model, Parameter count, Forward pass); Backpropagation (Output layer, Hidden layers); Fitting (Two-layer fit); Depth (Composed features, Width and depth); Vanishing gradients; Softmax output (Scats, Softmax function, Multi-class log loss, Fit); Comparison (Classifiers, Results)
- **say:** distilled from the chapter's five learning objectives (the two-hidden-layer network and its parameter count; backpropagation for any number of layers and its numerical check; features of features, depth against width, vanishing gradients and the ReLU; the softmax output, its equivalence with the logistic output for $M = 2$, the multi-class log loss gradient and `nnet()`; the comparison with logistic regression, the lasso, a random forest and a support vector machine and what it shows); the chapter's introduction (the third of five lectures on neural networks, examined on the final; ISLR2 Sections 10.2 and 10.6); the timing, the drop order and the items left out are in the notes; **no agenda line is skipped when an optional slide is dropped**
- **note:** the list names every part and every `###` that has a core slide, in the order of the deck, as a two-column nested list at 0.85em (10 lines on the left, 12 on the right, ending at 577 px of 720). Numerical check, Adaptive learning rate, Learned features and Two classes, whose slides are all optional, are not listed.

# Cell segmentation

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the chapter's Question and Data paragraphs: as in the previous two lectures, can two measurements of a cell's outline tell whether imaging software segmented the cell well, and now, does a network with more than one hidden layer tell it better than one with one; the data are `modeldata::cells` with the study's own training cells and test cells; the inputs $x_1$ and $x_2$ are the standardized base-10 logs of `volume` and `intensity`; $y_i = 1$ when `WS`, 0 when `PS`
- **note:** relies on the chapter's `**Question.**` and `**Data.**` paragraphs under `## Cell segmentation`.

## 1. Cell segmentation: plot

- **tag:** core (1)
- **show:** figure — `cell-figure` (the training cells by volume and intensity, both log scales labeled in the original units, color and shape by class), the figure alone, centered
- **words:** none
- **say:** the 1,009 training cells are the points; the well-segmented cells (triangles) sit in a band of high intensity that a line cannot follow, and the first lecture's network with $K = 3$ hidden units enclosed the band with a boundary built from three smooth steps
- **note:** the chapter's `cell-figure`, 5.6 by 4.6 inches, `fig-align="center"` and `height=560` (measured 682 by 560 px); 1,009 is inline R, quoted from the frozen markdown. **The title is not a chapter heading** (the figure sits under `## Cell segmentation`); it follows the "plot" suffix of the earlier decks.

# Two hidden layers

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the training cells of the first figure; a network with two hidden layers feeds the activations of the first hidden layer into a second hidden layer, and the second layer's into the output
- **note:** relies on the chapter's sentence introducing `## Two hidden layers`.

## 2. Model

- **tag:** core (3)
- **show:** equation — the chapter's three-line display ($A^{(1)}_k$, $A^{(2)}_q$, $f(x)$), whole before its symbol list, then five labels; the display at 0.65em
- **words:** "$x = (x_1, \ldots, x_p)$ — the $p$ inputs"; "$K_1$, $K_2$ — hidden units of layers 1 and 2, indexed $k$ and $q$"; "$w^{(1)}_{k0}, w^{(1)}_{kj}$; $w^{(2)}_{q0}, w^{(2)}_{qk}$ — intercepts and weights"; "$A^{(1)}_k$, $A^{(2)}_q$ — activations, $g$ the activation function; the superscript names the layer"; "$\beta_0$, $\beta_q$ — intercept and weights of the output"
- **reveal:** the display on arrival, then one bullet per click (5 clicks, `.incremental`)
- **say:** the first hidden layer's activations feed a second hidden layer and the second's feed the output; $K_1$ and $K_2$ count the units of the two layers, the first layer's indexed $k$ and the second's $q$; a first-layer unit has an intercept and one weight per input, a second-layer unit an intercept and one weight per unit of the first layer; the superscript in parentheses names the layer and is not a power; $g$ is the same in both layers; with two classes the output layer is the first lecture's, $p(x) = e^{f(x)}/(1 + e^{f(x)})$, and the weights minimize the training log loss; more layers repeat the second line
- **note:** the chapter's `### Model` display (verbatim, with its trailing comma, the three rows of its `aligned` environment) and its list compressed to labels; the two-class output paragraph is in the notes only (Choices (e)).

## 3. Parameter count

- **tag:** core (1)
- **show:** equation — the chapter's count $K_1(p + 1) + K_2(K_1 + 1) + K_2 + 1.$, whole before three labels, then a fragment with the cells' arithmetic
- **words:** "$K_1(p + 1)$ — first layer: an intercept and $p$ weights per unit"; "$K_2(K_1 + 1)$ — second layer: an intercept and $K_1$ weights per unit"; "$K_2 + 1$ — output: an intercept and $K_2$ weights"; then "Cells, $p = 2$, $K_1 = 6$, $K_2 = 4$:" above $6(2 + 1) + 4(6 + 1) + 4 + 1 = 51$
- **reveal:** the display on arrival, one bullet per click (3 clicks, `.incremental`), then the cells' lead line and display together on one click (one fragment)
- **say:** each unit of the first layer has an intercept and $p$ weights, each unit of the second an intercept and $K_1$ weights, and the output an intercept and $K_2$ weights; the second term is the new one and it is a product: every unit of the second layer is connected to every unit of the first; for the cells the count is 51; a single layer, with $K(p + 2) + 1$ weights, comes within 2 weights with $K = 12$ and 49 weights ($K = 13$ would be as close, on the other side; the chapter says "comes nearest"), the single layer of the Width and depth table
- **note:** the chapter's `### Parameter count` display (verbatim, with its trailing period) and its first sentence compressed to labels; the arithmetic is the chapter's inline R, `$6(2 + 1) + 4(6 + 1) + 4 + 1 = 51$`, as a display.

## 4. Forward pass

- **tag:** core (1.5)
- **show:** equation — the chapter's matrix forward pass ($\mathbf{Z}^{(l)}$ and $\mathbf{A}^{(l)}$), whole before its symbol list, then five labels
- **words:** "$\mathbf{A}^{(0)} = \mathbf{X}$ — $n \times (p + 1)$ model matrix, with a column of ones; $l = 1, 2, \ldots$"; "$\mathbf{W}^{(l)}$ — $K_l \times (K_{l-1} + 1)$ weights of layer $l$, one row per unit; $K_0 = p$"; "$\mathbf{Z}^{(l)}$ — $n \times K_l$ linear combinations $z^{(l)}_{ik}$ of layer $l$'s units"; "$\mathbf{A}^{(l)}$ — $n \times (K_l + 1)$ activations, with a column of ones $\mathbf{1}$ for the next layer's intercepts"; "Output, layer $H + 1$: $\mathbf{W}^{(H+1)} = (\beta_0, \beta_1, \ldots, \beta_{K_H})$, $\mathbf{Z}^{(H+1)}$ the outputs $f(x_i)$; the logistic function gives $\widehat p$"
- **reveal:** the display on arrival, then one bullet per click (5 clicks, `.incremental`)
- **say:** in matrices, with $n$ observations, the inputs are $\mathbf{X}$ and for each layer the display; $\mathbf{W}^{(l)}$ has one row per unit as $\mathbf{W}$ did in the previous lecture; $\mathbf{Z}^{(l)}$ holds the linear combinations and $\mathbf{A}^{(l)}$ the activations with a column of ones; the output layer is layer $H + 1$ ($H$ counts hidden layers, because $L$ is the loss); **if Forward pass: code is dropped, say** the closing sentences of the notes (`forward()` computes the pass for any number of layers, a list of weight matrices, `A[[l + 1]]` for $\mathbf{A}^{(l)}$)
- **note:** the chapter's `### Forward pass` display (verbatim, with its trailing comma) and its list compressed to labels, the output-layer paragraph as the last label.

## 5. Forward pass: code

- **tag:** optional (1), the second to drop
- **show:** code — chunk `forward` (the `sigmoid` list and `forward()`, 22 lines with comments), at `code-med`, no console output
- **words:** none
- **say:** `forward()` computes the pass for any number of layers; the weights are a list of matrices, `weights[[l]]` is $\mathbf{W}^{(l)}$ and $\mathbf{A}^{(l)}$ is `A[[l + 1]]`; the sigmoid is a list with the activation and its slope; $\mathbf{Z}$ is $\mathbf{A}$ times the transpose of the weights, a hidden layer's $\mathbf{A}$ a column of ones next to $g$ of $\mathbf{Z}$, the output layer's the logistic function of $\mathbf{Z}$; with `backprop()` it generalizes the previous lecture's `log_loss()` and `gradient()`; **if dropped, say** the sentences in the notes of Forward pass
- **note:** the chapter's `forward` chunk, verbatim, 22 lines (over the ten-line guideline, see "Chapter details", item 1); ends at 663 px of 720. Its code is used by the core Hidden layers: code slide (`forward()`, `sigmoid`, `act$slope`); the notes of Forward pass and of Hidden layers: code carry the words for them.

# Backpropagation

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the training cells, as the model matrix $\mathbf{X}$ with a column of ones and the inputs $x_1$ and $x_2$, and the response vector $y$ of 0s and 1s; the previous lecture derived the gradient for one hidden layer, and the same chain rule, applied one layer at a time, gives it for any number
- **note:** relies on the chapter's paragraph introducing `## Backpropagation`.

## 6. Output layer

- **tag:** core (1)
- **show:** equation — the chapter's output error display $\delta^{(H+1)}_i = \partial L_i/\partial f_i = \widehat p_i - y_i$, under the lead line defining $\delta^{(l)}_{ik}$, then two labels
- **words:** "$\delta^{(l)}_{ik} = \partial L_i/\partial z^{(l)}_{ik}$ — error of unit $k$ of layer $l$, observation $i$; at the output, layer $H + 1$:" above the display; then "$\delta^{(H+1)}_i = e_i$ — the output error" and "$\boldsymbol{\Delta}^{(H+1)} = \widehat p - y$ — in matrices, an $n \times 1$ matrix"
- **reveal:** the lead line and the display on arrival, then one bullet per click (2 clicks, `.incremental`)
- **say:** write $\delta^{(l)}_{ik}$ for the derivative of $L_i$ with respect to $z^{(l)}_{ik}$, the error of unit $k$ of layer $l$ for observation $i$: how the observation's loss changes with the linear combination the unit computes; at the output the previous lecture found the display, the output error $e_i$; in matrices $\boldsymbol{\Delta}^{(H+1)} = \widehat p - y$, an $n \times 1$ matrix
- **note:** the chapter's `### Output layer` paragraph (the inline definition of $\delta$ as the lead line) and display (verbatim, with its trailing comma).

## 7. Hidden layers

- **tag:** core (2.5)
- **show:** equation — the chapter's chain-rule display for $\delta^{(l)}_{ik}$ (three rows), whole before its symbol list, then three labels
- **words:** "$q$ — the units of layer $l + 1$, the only route from unit $k$ of layer $l$ to the loss"; "$w^{(l+1)}_{qk}$ — weight from unit $k$ of layer $l$ to unit $q$ of layer $l + 1$"; "$g'$ — derivative of the activation"
- **reveal:** the display on arrival, then one bullet per click (3 clicks, `.incremental`)
- **say:** a unit $k$ of hidden layer $l$ reaches the loss only through the units $q$ of layer $l + 1$, each of which receives its activation with weight $w^{(l+1)}_{qk}$, as in the two-layer model; the chain rule sums over those routes (the chapter writes the display on one line, the slide breaks it before the second and third equals signs): the error of a unit is the sum of the next layer's errors, each passed back through its weight, times the slope $g'$ of the unit's activation
- **note:** the chapter's `### Hidden layers` first display (verbatim, broken before the second and third equals signs, Choices (c), with its trailing period).

## 8. Hidden layers: gradient

- **tag:** core (1)
- **show:** equation — the chapter's $\partial L_i/\partial w^{(l)}_{kj} = \delta^{(l)}_{ik}A^{(l-1)}_{ij}$ under the lead line $z^{(l)}_{ik} = \sum_j w^{(l)}_{kj}A^{(l-1)}_{ij}$, then one label
- **words:** "$z^{(l)}_{ik} = \sum_{j=0}^{K_{l-1}} w^{(l)}_{kj}A^{(l-1)}_{ij}$, with $A^{(l-1)}_{i0} = 1$ for the intercept, so" above the display; then "Error times what feeds the unit"
- **reveal:** the lead line and the display on arrival, then the label on one click (`.incremental`)
- **say:** a weight enters only $z^{(l)}_{ik}$, so its derivative is the unit's error times the activation of the unit that feeds it: the output layer's form, error times input, one layer further back
- **note:** the chapter's second paragraph and display of `### Hidden layers` (the inline $z^{(l)}_{ik}$ as a lead line, the display verbatim with its trailing period); the label is the chapter's "its errors times what feeds it".

## 9. Hidden layers: matrix form

- **tag:** core (2.5)
- **show:** equation — the chapter's matrix recursion and gradient ($\boldsymbol{\Delta}^{(l)}$ and $\nabla_{\mathbf{W}^{(l)}}L$), whole before its symbol list, then five labels
- **words:** "$\boldsymbol{\Delta}^{(l)}$ — $n \times K_l$ matrix of the errors $\delta^{(l)}_{ik}$"; "$\mathbf{W}^{(l+1)}_{-0}$ — $\mathbf{W}^{(l+1)}$ without its first column, the intercepts"; "$\odot$ — entry-by-entry product of two matrices of the same size"; "$\nabla_{\mathbf{W}^{(l)}}L$ — $K_l \times (K_{l-1} + 1)$ matrix, laid out like $\mathbf{W}^{(l)}$"; "$H = 1$: the previous lecture's formulas"
- **reveal:** the display on arrival, then one bullet per click (5 clicks, `.incremental`)
- **say:** the display, with $\boldsymbol{\Delta}^{(l)}$ the $n \times K_l$ matrix of errors; $\mathbf{W}^{(l+1)}_{-0}$ drops the intercepts, which no unit of layer $l$ feeds, and $\odot$ multiplies entry by entry; with one hidden layer these are the previous lecture's formulas, whose $\boldsymbol{\Delta}$ and $\mathbf{A}$ are $\boldsymbol{\Delta}^{(1)}$ and $\mathbf{A}^{(1)}$ here, with $\boldsymbol{\Delta}^{(2)} = e$ and $\mathbf{W}^{(2)}_{-0} = (\beta_1, \ldots, \beta_K)$
- **note:** the chapter's matrix display (verbatim, with its trailing comma) and its three-item list, with the $H = 1$ sentence as the last label.

## 10. Hidden layers: steps

- **tag:** core (1)
- **show:** steps — the chapter's sentence "Backpropagation is the forward pass, then the output error, then the recursion run backward from the output to the first hidden layer, each layer's gradient its errors times what feeds it" as an ordered list of four
- **words:** "Backpropagation:" above the list; "Forward pass", "Output error $\widehat p - y$", "Errors $\boldsymbol{\Delta}^{(l)}$, run backward from layer $H$ to layer 1" and "Each layer's gradient: its errors times what feeds it"
- **reveal:** the lead line on arrival, then one step per click (4 clicks, `.incremental`)
- **say:** backpropagation is the forward pass, then the output error, then the recursion run backward from the output to the first hidden layer, each layer's gradient its errors times what feeds it
- **note:** the chapter's bolded definition sentence cut to four steps. **The title is not a chapter heading** (the chapter's `### Hidden layers` holds the recursion, the gradient and the code); it follows the colon suffix of the earlier decks.

## 11. Hidden layers: code

- **tag:** core (2)
- **show:** code — chunk `backprop` (the function, 15 lines with its comment), at `code-med`, no console output
- **words:** none
- **say:** `backprop()` runs the forward pass, takes the output error as `delta` and loops from the output layer back to layer 1: each layer's gradient is `crossprod()` of its errors with the activations that feed it, over $n$, and for every layer after the first the previous layer's errors are `delta` times the weights without the intercept column, times the slope of the activation at that layer's $\mathbf{Z}$; the list it returns has one gradient matrix per layer, laid out like the weights; **the notes also say that `backprop()` calls `forward()` and `act$slope`, defined on the optional Forward pass: code slide; if Numerical check is dropped, say** the closing sentences of the notes, worded for the objective to verify the gradient against a numerical one (central differences check the formulas; at starting weights for $K_1 = 6$, $K_2 = 4$ the largest of the 51 partial derivatives is $1.0 \times 10^{-2}$ and the two agree to $5.8 \times 10^{-12}$)
- **note:** the chapter's `backprop` chunk, verbatim; ends at 481 px. 15 lines, over the ten-line guideline for open code (item 1 of "Chapter details"), but it is the method.

## 12. Numerical check

- **tag:** optional (1.5), the fifth to drop
- **show:** code — chunk `gradient-check` (the model matrix and response, `weights_start`, `backprop_grad`, `numerical` and the two-element `c(largest, difference)`) and its console output, at the default code size
- **words:** none
- **say:** as in the previous lecture, central differences of the loss approximate each partial derivative; starting weights are drawn as `nnet()` draws them, uniformly from $-0.7$ to 0.7, and `start_weights()`, `log_loss()` and `numerical_gradient()` are the chapter's helpers in a collapsed Code callout; the largest of the 51 partial derivatives is $1.0 \times 10^{-2}$ and the two agree to $5.8 \times 10^{-12}$; **if dropped, say** the sentences in the notes of Hidden layers: code
- **note:** the chapter's `gradient-check` chunk (11 lines of source with its comments), verbatim, with its printout (`largest 1.001923e-02`, `difference 5.843943e-12`) verbatim from the frozen markdown, trailing spaces kept; ends at 473 px. The numbers in the notes are the chapter's inline R. Nothing core refers to it.

# Fitting

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the training cells; the previous lecture's gradient descent needed a learning rate chosen by trial and with a fixed rate it was still short of the minimum `nnet()` found after thousands of steps
- **note:** relies on the chapter's paragraph introducing `## Fitting`.

## 13. Adaptive learning rate

- **tag:** optional (1.5), the first to drop
- **show:** code — chunk `train-network` (the function, 24 lines with its three comment lines), at `code-small`, no console output
- **words:** none
- **say:** the fits minimize the previous lecture's weight decay criterion divided by $n$, $L(\theta) + (\lambda/n)\sum_m\theta_m^2$, whose gradient is $\nabla L(\theta) + (2\lambda/n)\theta$; each step tries $\theta - \eta\nabla$; if the criterion falls the step is kept and $\eta$ grows by 10%, if not the step is rejected and $\eta$ is halved (a version of the bold driver rule), so the starting rate, 1, is arbitrary; each fit keeps the best of several random starts, as `nnet()`'s fits did; **if dropped, say** these sentences on Two-layer fit
- **note:** the chapter's `train-network` chunk, verbatim, 24 lines; ends at 665 px (the type is 18.4 px). The criterion display and the `fit-network` chunk (best of several starts) have no slide (Choices (f), "Not in this deck"). **The title is the chapter's `### Adaptive learning rate`.** Nothing core refers to it.

## 14. Two-layer fit

- **tag:** core (1.5)
- **show:** tabset — `narrow-figure` and `deep-figure` (tabs $K = 3$ single layer and $K_1 = 6$, $K_2 = 4$ two layers: the region classified `WS` shaded and the boundary $\widehat p(x) = 0.5$), `.fig-tabs`
- **words:** none (the tab titles are the networks)
- **say:** the first lecture's single layer with $K = 3$ and the two-layer network with $K_1 = 6$ and $K_2 = 4$, both fit by gradient descent with an adaptive learning rate, best of five starts of 2,000 steps, with $\lambda = 0.01$, the weight decay the previous lecture chose for the single layer (not tuned for the two-layer network); the two boundaries enclose the same band and differ where there are few training cells or none, at the ends of the band and above it; their losses and test error rates are in the Width and depth table; **if Adaptive learning rate is dropped, say** that the fits are by gradient descent with an adaptive learning rate (kept and grown by 10% if the criterion falls, rejected and halved if not), each the best of several random starts
- **note:** the chapter's `### Two-layer fit` tabs (chunks `narrow-figure` and `deep-figure`), 5.6 by 4.6 inches at 540 px (14.4 px ticks); the tab titles are the chapter's headings with $K$ set in math. The chapter's `deep-fit` chunk (its printout repeats the Width and depth table's rows) has no slide. The title is the chapter's `### Two-layer fit`.

# Depth

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the training cells, and the network is the two-layer fit of the previous section
- **note:** relies on the chapter's sentence introducing `## Depth`.

## 15. Learned features

- **tag:** optional (2), the last to drop
- **show:** tabset — `layer-1-figure` and `layer-2-figure` (tabs Layer 1 and Layer 2: every hidden unit's activation shaded from white (0) to grey (1) over the cells' plot, a dashed line where it is 0.5), `.fig-tabs`
- **words:** none (the tab titles are the layers)
- **say:** the tabs shade the activation of every hidden unit of the two-layer fit, the 6 units of the first layer and the 4 of the second; every first-layer unit is a smooth step across a straight line, as in the first lecture, $g$ of one linear combination of $x_1$ and $x_2$; a second-layer unit is $g$ of a linear combination of those steps, so its 0.5 contour is a curve, not a line; **if dropped, say** these sentences on Composed features
- **note:** the chapter's `### Learned features` tabs (chunks `layer-1-figure`, 7.5 by 5.6 inches, and `layer-2-figure`, 6 by 5.6), at 540 px: **11.8 px ticks, below the 14 px target** (see the table; the slide has no room for a taller figure); the facet strip labels (Unit 1 to Unit 6) are about 0.8 of that, 9.4 px, and the x tick labels are rotated. The title is the chapter's.

## 16. Composed features

- **tag:** core (1)
- **show:** none, three statements cut from the chapter's paragraph
- **words:** "Single layer: the output is a logistic regression on the activations $A_k$"; "Two layers: a logistic regression on the activations $A^{(2)}_q$, each a learned function of the $A^{(1)}_k$"; "Features of features, like $x_1x_2$ built by feature engineering, but both levels estimated from the data"
- **reveal:** one bullet per click (3 clicks, `.incremental`)
- **say:** the first lecture read a single-layer network as a logistic regression on features it learned; with two layers the output is a logistic regression on the second layer's activations, each a learned function of the first layer's: the network builds features of features, as feature engineering builds a product $x_1x_2$, but with both levels estimated from the data; **if Learned features is dropped, say** the closing sentences of the notes (the first-layer steps and the second layer's curved 0.5 contour)
- **note:** the chapter's `### Composed features` paragraph, three sentences cut to fragments; no display or figure in the chapter (item 5 of "Chapter details"). The title is the chapter's.

## 17. Width and depth

- **tag:** core (2.5)
- **show:** table — the chapter's `width-table` (the single layer with $K = 3$, the single layer with $K = 12$ and the two-layer network: weights, training log loss, test log loss, test error rate), the frozen pipe table verbatim, in an `auto-table` div, then one fragment line
- **words:** "Wide single layer against two layers, test log loss: difference 0.0006, standard error 0.0024" under the table
- **reveal:** the table on arrival, the line on one click (one fragment)
- **say:** the table compares the single layer with $K = 3$, a single layer with $K = 12$ units and 49 weights and the two-layer network with 51 weights, all fit with $\lambda = 0.01$, best of five starts; the training log losses are within 0.006 of each other; between the wide single layer and the two-layer network, which have nearly the same number of weights, the test log loss differs by 0.0006 with a standard error of 0.0024 from the 1,010 paired test-cell losses (a standard error that reflects the sample of test cells, not the random starts): no difference the test cells can detect; on these two inputs depth gains nothing detectable over width
- **note:** the chapter's `width-figure` output (`width-kable`), copied from the frozen markdown as is; the values in the line and the notes are inline R in the chapter's paragraph (the 0.0006 is the absolute difference). The exception to "a table slide is the title and the table" is Choices (i). The Beyond this course callout on depth separation is not used. The title is the chapter's `### Width and depth`.

# Vanishing gradients

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the training cells; the network is deeper than any so far, $H = 5$ hidden layers of 10 units each, at starting weights
- **note:** relies on the chapter's paragraph introducing `## Vanishing gradients`.

## 18. Vanishing gradients: slopes

- **tag:** core (1.5)
- **show:** none, a lead line and three statements
- **words:** "$H = 5$ hidden layers of 10 units, at starting weights"; "Layer 1's errors: the output error times $H$ weight matrices $\mathbf{W}^{(l+1)}_{-0}$ and $H$ slopes $g'\left(\mathbf{Z}^{(l)}\right)$"; "Sigmoid: $g'(z) \le g'(0) = \tfrac14$, a factor of at least 4 per layer: $4^{H} = 1{,}024$"; "ReLU, $g(z) = (z)_+$: slope 1 on an active unit ($z > 0$), 0 otherwise"
- **reveal:** the lead line on arrival, then one bullet per click (3 clicks, `.incremental`)
- **say:** unrolling the recursion of the Backpropagation section, layer 1's errors are the output error multiplied, layer by layer, by a weight matrix and by the slopes: a product of $H$ weight matrices and $H$ slopes; a sigmoid's slope is at most $g'(0) = \tfrac14$, so the slopes alone shrink the error by at least a factor of 4 per layer, $4^H = 1{,}024$ over 5 layers; the weights multiply it by their own sizes, which may or may not make up for that (large weights can make the gradient explode instead); the ReLU has slope 1 on an active unit and 0 otherwise, so on active units its slope does not shrink the error
- **note:** the chapter's two paragraphs after the `vanishing-setup` chunk cut to a lead line and three statements; 5, 10 and 1,024 are inline R in the chapter. **The title is not a chapter heading** (the chapter's `## Vanishing gradients` has no subsections); it follows the colon suffix.

## 19. Vanishing gradients: plot

- **tag:** core (3)
- **show:** figure — `vanishing-figure` (the size of the gradient of each layer's weights, layers 1 to 6 with 6 the output, sigmoid and ReLU hidden units, log scale), the figure alone, centered
- **words:** none
- **say:** the root mean square of the entries of the gradient of $L$ with respect to $\mathbf{W}^{(l)}$, the median over 20 sets of starting weights, the same starting weights for both activations; with sigmoid hidden units the gradient shrinks at every layer going back from the output, and the output layer's gradient is 1,634 times the first hidden layer's, more than $4^5$: at these starting weights the weights do not make up for the slopes; with ReLU the ratio is 6.6; this, with its cheap slope, is why ReLU is the usual activation in deep networks, and the two-layer network above is shallow enough for the sigmoid
- **note:** the chapter's `vanishing-figure`, 6 by 4.0 inches, `fig-align="center"` and `height=500` (measured 750 by 500 px, 15.3 px ticks); 1,634, 6.6 and 20 are inline R, quoted from the frozen markdown. The Beyond this course callout is not used. **The title is not a chapter heading**; it follows the "plot" suffix.

# Softmax output

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** a second dataset, because the cells have two classes
- **note:** relies on the chapter's sentence introducing `## Softmax output`.

## 20. Scats

- **tag:** core (0.5)
- **show:** none, a structured data list
- **words:** "Response: `Species` (bobcat, coyote, gray fox)"; "Explanatory variables ($p = 6$): `Length`, `Diameter`, `Mass`; `d13C`, `d15N`, `CN`"; a gap; "Training scats: 35 bobcat, 20 coyote, 12 gray fox"; "Test scats: 34"
- **say:** question: can measurements of a scat found on a trail tell which carnivore left it; `modeldata::scat` holds 110 scats collected in coastal California, each identified by DNA (Reid, 2015, *Wildlife Biology*); six continuous, mostly complete measurements, the carbon and nitrogen isotope ratios `d13C` and `d15N` and the carbon-to-nitrogen ratio `CN` among them; the 101 scats with all six recorded are split at random into training scats (two thirds) and test scats; **if Scats: plot is dropped, say** the closing sentences of the notes (the median `d15N` of coyotes, 8.9 against 6.1 for bobcats, the narrowest gray fox scats, median diameter 15.2 against 18.0, and the overlap of the species)
- **note:** the chapter's `### Scats` Question and Data paragraphs and the `count(scat_train, Species)` printout (35, 20, 12); 34 is inline R in the chapter's text before the confusion matrix. The unit word is "scats". The title is the chapter's `### Scats`.

## 21. Scats: plot

- **tag:** optional (1.5), the third to drop
- **show:** tabset — `isotope-figure` and `size-figure` (tabs Isotopes and Size: the training scats by `d13C` and `d15N`, and by `Diameter` and `Mass` on a log scale, color and shape by species), `.wide-tabs`
- **words:** none (the tab titles are the pairs)
- **say:** the tabs show the training scats on two pairs of measurements; coyote scats (triangles) tend to have the highest nitrogen ratio, a median `d15N` of 8.9 against 6.1 for bobcats; gray fox scats (squares) are the narrowest, a median diameter of 15.2 against 18.0 for bobcats; the three species overlap on every measurement, and bobcats, the most common, overlap with both of the others; **if dropped, say** these sentences on Scats
- **note:** the chapter's `### Scats` tabs (chunks `isotope-figure` and `size-figure`), 5.6 by 4.2 inches at 500 px (14.6 px ticks); the tab titles are the chapter's; the medians are inline R. **The title is not a chapter heading**; it follows the "plot" suffix. Nothing core refers to it.

## 22. Softmax function

- **tag:** core (2.5)
- **show:** equation — the chapter's output-unit and softmax display ($f_m(x)$ and $p_m(x)$, two rows), whole before its symbol list, then five labels
- **words:** "$M$ — number of classes, indexed $m$ (not the hidden units' $K$)"; "$A_1, \ldots, A_K$ — activations of the last hidden layer"; "$\beta_{m0}$, $\beta_{mk}$ — intercept and weights of output unit $m$"; "$p_m(x)$ — probability of class $m$ at $x$"; "Softmax: every $p_m(x)$ is positive, and they add to 1"
- **reveal:** the display on arrival, then one bullet per click (5 clicks, `.incremental`)
- **say:** for a response with $M$ classes the output layer has $M$ units, one per class, each a linear combination of the last hidden layer's activations; $M$ is indexed $m$ (the later classification lectures call it $K$, but here $K$ counts hidden units); the function taking $(f_1, \ldots, f_M)$ to $(p_1, \ldots, p_M)$ is the softmax; the observations are categorical with these probabilities; adding the same $c$ to every $f_m$ changes no probability, so only the differences are determined; **if Two classes is dropped, say** the closing sentences of the notes, worded for the objective to show that with $M = 2$ the softmax is the logistic output (with $M = 2$ the softmax is the logistic function of $f_2(x) - f_1(x)$, and with $f_1 = 0$ it is the first lecture's output layer)
- **note:** the chapter's `### Softmax function` display (verbatim, with its trailing comma, broken into two rows, Choices (c)) and its four-item list compressed to labels, with the chapter's definition sentence as the last. The title is the chapter's.

## 23. Two classes

- **tag:** optional (1.5), the fourth to drop
- **show:** equation — the chapter's $p_2(x)$ display, whole before its list, then three labels
- **words:** "The logistic function of $f_2(x) - f_1(x)$"; "Only the difference is determined: set $f_1(x) = 0$, so $f = f_2$"; "The first lecture's output layer: the softmax with $M = 2$ and one output unit fixed at 0"
- **reveal:** the display on arrival, then one bullet per click (3 clicks, `.incremental`)
- **say:** with $M = 2$, dividing the numerator and denominator by $e^{f_2(x)}$ gives the display, the logistic function of $f_2(x) - f_1(x)$; since only the difference is determined, set $f_1(x) = 0$, and then $p_2(x) = e^{f(x)}/(1 + e^{f(x)})$ with $f = f_2$, the first lecture's output layer; this is why the two-class networks had one output; **if dropped, say** these sentences on Softmax function
- **note:** the chapter's `### Two classes` display (verbatim, with its trailing comma) and paragraph cut to three statements. The title is the chapter's. Nothing core refers to it.

## 24. Multi-class log loss

- **tag:** core (1.5)
- **show:** equation — the chapter's multi-class loss display ($L_i$ and $L$), whole before its symbol list, then two labels
- **words:** "$y_{im} = \mathrm{I}(y_i = m)$ — one-hot coding: 1 for observation $i$'s class, 0 for the others"; "$L_i(\theta)$ — minus the log of the probability of the observed class"
- **reveal:** the display on arrival, then one bullet per click (2 clicks, `.incremental`)
- **say:** with the one-hot coding the per-observation loss is minus the log of the probability of the observed class and $L$ is its mean, the log loss of the classification lecture, with $M$ for its $C$ and $y_{im}$ for its $\mathrm{I}(y_i = c)$
- **note:** the chapter's first `### Multi-class log loss` display (verbatim, with its trailing comma) and its lead sentence compressed to labels.

## 25. Multi-class log loss: gradient

- **tag:** core (1.5)
- **show:** equation — the chapter's second display ($L_i$ rewritten and $\partial L_i/\partial f_{im}$, two rows), whole before its symbol list, then three labels
- **words:** "$f_{im} = f_m(x_i)$ — output unit $m$ for observation $i$"; "$\widehat p_{im} = p_m(x_i)$ — its probability of class $m$ at the current weights"; "$\boldsymbol{\Delta}^{(H+1)} = \widehat{\mathbf{P}} - \mathbf{Y}$ — $n \times M$ probabilities minus one-hot responses"; "The rest of backpropagation is unchanged"
- **reveal:** the display on arrival, then one bullet per click (4 clicks, `.incremental`)
- **say:** writing $\log p_m = f_m - \log\sum_{m'}e^{f_{m'}}$ and using $\sum_my_{im} = 1$ gives the first row, and differentiating gives the second; the output error is again the probability minus the response, now one per class, $\boldsymbol{\Delta}^{(H+1)} = \widehat{\mathbf{P}} - \mathbf{Y}$ in matrices; the rest of backpropagation is unchanged
- **note:** the chapter's second display (verbatim, with its trailing comma, in two rows, Choices (c)) with its two-item list and the paragraph after it, compressed to labels. **The title is not a chapter heading**; it follows the colon suffix.

## 26. Fit

- **tag:** core (1.5)
- **show:** code — chunk `scat-fit` (standardize with the training scats' means and standard deviations, `set.seed(seed)`, `nnet(Species ~ ., ...)`, `scat_fit`; 14 lines with comments) and its console output, at `code-med`
- **words:** none
- **say:** `nnet()` fits a softmax output when the response is a factor with three or more levels; `size = 3` hidden units and weight decay `decay = 0.1`, chosen in advance rather than tuned for these few scats, on the six measurements standardized with the training scats' means and standard deviations; the network is 6-3-3, $p = 6$ inputs, $K = 3$ hidden units and $M = 3$ output units, so $K(p + 1) + M(K + 1) = 33$ weights
- **note:** the chapter's `scat-fit` chunk, verbatim, with its printout verbatim from the frozen markdown (trailing spaces kept); ends at 569 px. 14 lines (item 1 of "Chapter details"). The title is the chapter's `### Fit`.

## 27. Fit: probabilities

- **tag:** core (1)
- **show:** code — chunk `scat-predict` (`round(head(predict(scat_fit, scat_test), 3), 3)`) and its console output
- **words:** none
- **say:** each test scat gets 3 probabilities that add to 1, here the first three test scats
- **note:** the chapter's `scat-predict` chunk, verbatim, with its printout. **The title is not a chapter heading**; it follows the colon suffix.

## 28. Fit: confusion matrix

- **tag:** core (1)
- **show:** code — chunk `scat-confusion` (`predict(..., type = "class")`, `table(Predicted, Observed)` and the error rate) and its two console outputs in one plain block
- **words:** none
- **say:** a scat is classified to the class with the largest probability; on the 34 test scats the network misclassifies 23.5%, against 38.2% for calling every scat a bobcat; with 34 test scats the standard error of that rate is about 7 percentage points
- **note:** the chapter's `scat-confusion` chunk, verbatim, with its two printouts (the table and `[1] 0.2352941`) joined in the order the chunk prints them (item 4 of "Chapter details"); the values in the notes are the chapter's inline R. **The title is not a chapter heading**; it follows the colon suffix.

# Comparison

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the cells again, now with all 56 of the study's measurements as explanatory variables, the same training cells and test cells
- **note:** relies on the chapter's paragraph introducing `## Comparison`; 56 is inline R.

## 29. Classifiers

- **tag:** core (1.5)
- **show:** none, a lead line and six items
- **words:** "56 measurements; each tuning parameter chosen by 10-fold cross-validation, the same folds"; "Logistic regression: every feature linear"; "Lasso: penalty $\lambda\sum_j|\beta_j|$, `glmnet::cv.glmnet()`"; "Random forest: `randomForest()` defaults, not tuned"; "Support vector machine: radial kernel, `cost` from 0.1, 1, 10"; "Single-layer network: `nnet()`, $K$ from 2, 5, 10; weight decay $\lambda$ from 0.1, 1, 10"; "Two-layer network: $K_1 = 6$, $K_2 = 4$; weight decay $\lambda$ from 0.1, 1, 10"
- **say:** each measurement that is positive and spans more than a factor of 10 enters as its base-10 logarithm (34 of the 56), every feature standardized with the training cells' means and standard deviations; the lasso is logistic regression with the penalty $\lambda\sum_j|\beta_j|$, $\lambda$ chosen by log loss, the support vector machine's cost by error rate and the networks' $K$ and weight decay by log loss; the lasso's $\lambda$ and the networks' weight decay are on different scales and are not compared; each network setting is fit from one start per fold and the two-layer network takes 500 steps per fit, a fixed budget that acts as early stopping; the chosen networks are refit to all the training cells, best of three starts; the tuned single-layer network has $K = 2$, the smallest value tried; the chosen settings are the support vector machine's cost 1, the single-layer network's $K = 2$ with weight decay 1 and the two-layer network's weight decay 1
- **note:** the chapter's `### Classifiers` list, near-verbatim and static (no clicks, since it is a list of items, not steps); the 56, 34 and $K = 2$ are inline R in the chapter. The title is the chapter's.

## 30. Results

- **tag:** core (3)
- **show:** table — the chapter's `comparison-kable` (the six classifiers: CV error rate and log loss, test error rate and log loss, time in seconds), the frozen pipe table verbatim with the support vector machine's dashes (`&mdash;`) as the chapter renders them, in an `auto-table` div
- **words:** none
- **say:** each classifier is evaluated twice, as in the support vector classifier lecture, by 10-fold cross-validation on the training cells and by the 1,010 test cells, with the error rate and the log loss in each; the support vector machine gives a class and no probability, so it has no log loss (the dashes); the cross-validation estimates of the tuned classifiers are those of the chosen setting, from the same folds that chose it, and so favorable to them; the time is the elapsed seconds of the cross-validation over every setting tried, on the computer that rendered the chapter; `glm()` gives no estimate for 6 features that are exact sums of others, which does not change its probabilities; in one of the ten cross-validation fits of logistic regression `glm()` warns that some fitted probabilities are numerically 0 or 1 (the fold's training cells are nearly separated), the warning is muffled and every held-out probability stays strictly between 0 and 1, from $5.5 \times 10^{-6}$ to $1 - 1.0 \times 10^{-7}$, so the log loss is finite
- **note:** the chapter's `comparison-results` output (`comparison-kable`), copied from the frozen markdown as is (the dashes are `&mdash;` in the markdown, as in the chapter). The title is the chapter's `### Results`.

## 31. Results: standard errors

- **tag:** core (2.5)
- **show:** none, a lead line and three statements
- **words:** "Paired on the same test cells:"; "Test error rate, 17.4% to 19.0%: every classifier within two standard errors of the smallest"; "Test log loss above the random forest's, in standard errors: lasso 2.6, logistic regression 1.6, two-layer network 1.2, single-layer network 0.8"; "Only the lasso is more than two standard errors worse"
- **reveal:** the lead line on arrival, then one bullet per click (3 clicks, `.incremental`)
- **say:** the test error rates run from 17.4% to 19.0%, against 34.3% for classifying every cell `PS`; the two-layer network has the smallest, but paired on the same test cells every other classifier's test error rate is within two standard errors of it, and cross-validation ranks the classifiers differently: the random forest has the smallest cross-validation error rate and the two-layer network is fifth of six; differences in error rate of this size are more than these test cells and ten folds can resolve; the log loss separates more: the random forest has the smallest log loss in cross-validation and on the test cells, from 0.387 to 0.413; paired on the test cells the others are larger than the random forest's by 2.6 (lasso), 1.6, 1.2 and 0.8 standard errors; only the lasso is more than two standard errors worse
- **note:** the chapter's two paragraphs after the table cut to a lead line and three statements; the values are inline R, quoted from the frozen markdown. **The title is not a chapter heading** (the chapter's `### Results` holds the table and the paragraphs); it follows the colon suffix.

## 32. Results: reading

- **tag:** core (1)
- **show:** none, two statements
- **words:** "On this one dataset, with these lightly tuned networks, neither network is clearly better than the methods the course already had"; "It shows how these classifiers do on these cells, not how they rank on tabular data in general"
- **reveal:** one bullet per click (2 clicks, `.incremental`)
- **say:** the lasso keeps 27 of the 56 features and gives a model that can be read; the random forest needs no standardization and was not tuned; each took less time than either network's cross-validation, which fit 90 single-layer and 30 two-layer networks; a comparison like this does not show how the classifiers rank on tabular data in general, and more tuning or a different architecture could change the networks' rows; it agrees with common experience that on a few dozen measurements in columns, with no order or neighborhood among them, trees and penalized regression are hard to beat, and that networks pay off when the features are hard to engineer and there are many observations to learn them from, as in images, sound and text, the next lecture's subject
- **note:** the first bullet is the chapter's hedged sentence verbatim ("On this one dataset, with these lightly tuned networks, neither network is clearly better than the methods the course already had"); the second is its "does not show how they rank on tabular data in general" cut to a fragment; the rest is in the notes only. **The title is not a chapter heading**; it follows the colon suffix.

## 33. Conclusion

- **tag:** core (1)
- **show:** a flat list of six takeaways, in the order of the lecture, no nesting, no example numbers
- **words:** "Hidden layers build features of features"; "Backpropagation passes the output error back through the weights and slopes $g'$, for any number of layers"; "A wider single layer can match a deeper one on a few inputs"; "A sigmoid's slope is at most $\tfrac14$: gradients vanish in deep networks, and ReLU reduces the shrinkage"; "Softmax gives $M$ classes one output each; the output error is still $\widehat p - y$"; "Compare a network with other classifiers by cross-validation and test error: on tabular data it need not win"
- **say:** the chapter's `## Conclusion`: a multilayer network stacks hidden layers, each applying the activation to linear combinations of the previous layer's activations, with $K_1(p + 1) + K_2(K_1 + 1) + K_2 + 1$ weights for two hidden layers and the matrix forward pass; backpropagation computes the gradient for any number of layers, with the output error and the recursion, checked by a numerical gradient and fit by gradient descent with an adaptive learning rate, weight decay and several starts; deeper layers build features of features, a wider single layer can do as well on a few inputs, vanishing gradients and the ReLU; for $M$ classes the softmax, the logistic output for $M = 2$, the output errors $\widehat p_{im} - y_{im}$; one flexible classifier among several, compared by cross-validation and test error and log loss with paired standard errors; the next lecture, an overview of deep learning that is not examined on the final, describes the networks behind images and sequences: convolutional networks, which share weights across the positions of an image, and recurrent networks for sequences such as text
- **note:** the six items are the chapter's `## Conclusion` paragraphs compressed in its order (features of features, backpropagation for any depth, width against depth, vanishing gradients, the softmax, the comparison). They do not repeat the agenda item for item and restate no example numbers; the weights count, the numerical check, the adaptive learning rate and the next lecture are in the notes only.

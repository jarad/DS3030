# Slide outline: Deep Learning

(drafted 2026-11-20 from the chapter as proofread and fixed, freeze hash current)

Outline for `40-deep-learning_slides.qmd` (Mon 2026-12-07, the fourth of five lectures on neural networks and the first of two overview lectures that are **not examined**; optional reading ISLR2 Sections 10.3 to 10.6). **This file is the spec; the deck is built from it, and this file describes the deck as it stands.** Edit it freely and ask for the deck to be refreshed.

Drafted against `40-deep-learning.qmd`, which is not committed yet, so the deck's `derived-from` comment reads `@ uncommitted` for the instructor's publish step to replace with the chapter's commit. The frozen output `_freeze/10-deep-learning/40-deep-learning/execute-results/html.json` is current: its recorded `hash` (`a641ed99c5a7731c1c1740e585b0dfff`) equals the md5 of the chapter file as it stands, which already carries the "Slides for this lecture" link (`40-deep-learning_slides.html`) on the line after `# Deep Learning`, so the chapter was not edited.

**What the deck is.** 35 slides including the title: the agenda, six transitions, 27 content slides (the last is the Conclusion), four of them optional. The chapter's `## Course networks`, `## Three changes`, `## Convolutional networks`, `## Sequences`, `## Representation learning` and `## Practical issues` are the six parts (each a transition slide). It is a figure-led lecture: it reuses all ten PNGs in the chapter's freeze directory (the volcano image, its vertical-edge, horizontal-edge and blur outputs, the activation, pooled and second-layer maps, the chicks, the three hidden units and the overfitting figure; five of them as the tabs of two tabsets), two kable tables (`networks-table` on Course networks: table and `connections-display` on Connections), and five code slides: `wide-fit` (core, with its console output), `volcano` (core, with its console output), `filters` (core, with the printout of `vertical`), and the two optional function definitions `convolve` and `pooling`. The deck has no new content: every `show:` is a figure, table, equation, code chunk or console printout the chapter already has, or a list cut from the chapter's own sentences. The mathematics is light, as for a lecture that is not examined: one convolution display, one parameter count, one pooling display and one recurrent display, each whole before its labels. The chapter has two running examples: `modeldata::cells` (the training cells of the previous lectures, on the table and the hidden-unit figure) and `datasets::volcano` (the image, 61 rows by 87 columns), with `datasets::ChickWeight` for the sequences.

**Timing.** One full 50-minute period on Mon 2026-12-07. **The core slides come to 37.5 minutes** at the estimates below (0.5 + 1 + 2 + 1.5 + 1 + 1.5 + 2.5 + 1 + 2 + 2 + 1.5 + 3.5 + 1 + 1 + 1.5 + 1 + 2.5 + 0.5 + 2.5 + 1.5 + 2.5 + 1.5 + 1 + 1 = 37.5, in the order of the lecture: the agenda, then entries 1 to 6, 8, 9, 11, 12, 14 to 22 and 24 to 27). The convolutional networks part (entries 4 to 16, core only) takes 17 of them (1 + 1.5 + 2.5 + 1 + 2 + 2 + 1.5 + 3.5 + 1 + 1 = 17). **The four optional slides add 5.5 minutes** (Connections 2, Pooling: code 1, Convolution: code 1, Convolution: other filters 1.5), 43.0 for the whole deck, so even with every optional slide the period has 7 minutes left. The lecture is not examined, so the slack is meant for questions; the chapter is long for 50 minutes, and the deck's core leaves out the chapter's Tuning, Computation and Interpretability subsections altogether (see Not in this deck). The six transition slides count as zero minutes.

**Drop order, the first to drop first**, with what to say in place of each dropped slide (the words are in the speaker notes of the core slide named, so the instructor has them in the room):

1. Connections (entry 23, 2): the table of the course's ways of building features. **If dropped, say on Transfer learning** (the closing sentences of its notes): every way the course has built features ends in a simple model on top of features, and the ways differ in where the features come from and whether they are found before the model is fit (feature engineering, principal components, kernels, transfer learning) or together with it, using the response (trees, neural networks); transfer learning is closest to principal components regression, a representation learned in one step without the response of the task at hand and then a linear model on it, and a kernel, like a deep network, gives features that are never listed one by one but fixed before the fit.
2. Pooling: code (entry 13, 1): the `max_pool()` function, 12 lines. **If dropped, say on Pooling** (the closing sentence of its notes): `max_pool()` takes the largest value in each size-by-size block by looping over the four offsets of a block and keeping the entrywise maximum, with `pmax()`, of the shifted images.
3. Convolution: code (entry 7, 1): the `convolve_image()` function, 13 lines. **If dropped, say on Convolution** (the closing sentence of its notes): the function loops over the nine filter weights rather than over the positions, adding each weight times the whole image shifted by that weight's offset, so entry $(r - 1, c - 1)$ of the result holds $z_{rc}$.
4. Convolution: other filters (entry 10, 1.5): the horizontal-edge and blur outputs (two tabs). **If dropped, say on Convolution: vertical edges** (the closing sentences of its notes): the horizontal-edges filter gives the same for slopes from top to bottom, picking out the upper and lower flanks instead, and the blur filter gives the image smoothed, the stair steps left by digitizing the map softened.

No agenda line is skipped when any optional slide is dropped: the optional slides have no agenda line of their own, and each sits in a subsection (Convolution, Pooling) or beside core subsections (Connections, beside Learned features and Transfer learning) that keep a core slide. **The deck is built so that the core stands without any optional slide:** nothing on a core slide refers to an optional slide (the Pooling: plot tabs use `max_pool()`, but its notes say only what the tabs show).

**Choices to flag.** (a) **The two function definitions are optional code slides, not core.** `convolve_image()` is 13 lines and `max_pool()` is 12 with their comments, over the "about ten lines" guideline, and the lecture is figure-led, so the equations and the figures carry the idea and the code is the first thing a short period drops after the table. They are copied verbatim, in a `code-med` block, with no console output (a function definition prints nothing). (b) **Course networks: code** is the chapter's one model-fitting snippet (`fit_best(30, decay = 0.01)`, four lines with its comment, and the tibble it prints); it is core because the rule is to show the call and its output, and it costs 1 minute. It calls `fit_best()` and `error_of()`, which the chapter defines in a collapsed `### Code` callout and which the earlier lectures taught. (c) **Three changes is one slide, not three.** The slide is titled "What deep learning changes" so that it does not repeat the title of the transition before it (the chapter's heading is "Three changes"). The chapter's `### Depth`, `### Scale` and `### Learned representations` are explanation in prose with no figure, table or equation, so the slide is the three names with a few words each and the paragraphs are in the speaker notes; the agenda still names the three. (d) **The recurrent display's symbol list is core.** The proof-reader suggested presenting the idea in one picture (the same box at every step), but the chapter has no such figure and the deck may not draw one, so the display and its labels stand, with the closing "the same weights at every step" as the last click. (e) **The color-image sentence, the reach arithmetic's derivation, the symbol that W excludes the intercepts, and the sentence on gradient computation through the steps are in the notes only.** (f) **The `Images` slide shows both outputs of the `volcano` chunk** (`dim(elevation)` and the corner of the matrix) in one plain block, in the order R printed them.

**Chapter details that made a slide hard (for the chapter's author).** (1) The `convolve` and `pooling` chunks are 13 and 12 lines, over the ten-line guideline for open code; they are optional slides here. (2) The chapter's open `wide-fit` chunk depends on `fit_best()` and `error_of()` from collapsed callouts, so the code slide cannot stand alone without the earlier lectures. (3) The tabs of the two maps tabsets are 6.0 by 4.3 inches, taller than the 4.0 inches of most earlier figures, so they need a display height of 550 px for a 14.1 px tick and leave little room under the title, close to the footer (see the legibility table).

**Code slides.** Entries 1 (`wide-fit`, core), 4 (`volcano`, core), 7 (`convolve`, optional), 8 (`filters`, core) and 13 (`pooling`, optional). Each shows the chunk's source copied verbatim from the chapter (without the `#|` lines) in a ` ```r ` block, which is not executed, followed, where the chunk prints something, by the chunk's console output copied verbatim into a plain ` ``` ` block. The `convolve` and `pooling` slides print nothing; the `filters` slide shows only the printout of `vertical`, the one value the chunk prints.

**Not in this deck.** Every collapsed `### Code` callout (the `cells`, `network-fits`, `elevation-plot`, `filter-plot`, `layer-plot`, `chicks-plot`, `hidden-plot`, `connections-table` and `overfit-plot` chunks), the `### Beyond this course` callout (batch normalization, momentum and Adam, residual networks, LSTM, software), and three subsections of `## Practical issues`: `### Tuning`, `### Computation` and `### Interpretability`, which the proof-reader's length guidance suggests reading rather than presenting. Their content is in the notes of the Practical issues transition, in a few sentences, so the instructor has them in the room if a question comes. The chapter's hidden chunks (`parameter-count`, `operations`) feed numbers into prose and have no slide of their own; the Shared weights slide quotes the parameter count from the frozen markdown.

**Display punctuation and symbols.** Every display keeps the chapter's trailing comma or period where it has one (the convolution display, the pooling display and the recurrent display end with a comma; the parameter count ends with a period). The chapter has no `\hat`, so `\widehat` does not appear. The `$A_{rc} = g\left(F_0 + z_{rc}\right)$` on Shared weights is the chapter's inline formula shown as a display; the parameter count is copied from the frozen markdown (`3\,(5{,}307 + 1) = 15{,}924`, `= 30`).

**Response variable and explanatory variables.** The only slide that touches the cells' data is the table (Course networks: table) and the figure of hidden units; the response is `class` (`WS`, well segmented; `PS`) and the explanatory variables are `volume` and `intensity`, entering as the standardized base-10 logs $x_1$ and $x_2$; the slides carry no bullet list of them and the notes of the Course networks transition name them.

**Figure legibility.** Effective tick size is 8.8/72 times the rendered display height in px over the figure height in inches (14 px or more is the target). The pixel sizes are at 192 dpi. Two settings of the deck matter: reveal scales the 1280 by 720 slide by 1/(1 + margin) = 0.909 on a 1280 by 720 window, so a figure set to `height=H` renders at 0.909 H, and the deck sets `auto-stretch: false` so that the requested height is not capped further by the stretch rule. The sizes below were chosen so that the **measured** tick (trimmed figure height on a 1280 by 720 screenshot over the PNG's trimmed height, times the native 23.47 px tick) reaches 14 px; the first sizes (520, 540 and 500 px, 14.8 to 15.3 px by the plain formula) measured 13.4 to 13.8 px on the live render.

| Figure | Height (in) | Set display height (px) | Rendered height (px) | Tick (px), measured |
|:--|--:|--:|--:|--:|
| `elevation-figure` (`height=560`, centered) | 4.30 | 560 | 509 | 14.4 |
| `vertical-figure` (`height=560`, centered) | 4.30 | 560 | 509 | 14.4 |
| `horizontal-figure`, `blur-figure` (tabs, `.fig-tabs`, 550) | 4.30 | 550 | 500 | 14.1 |
| `activation-figure`, `pooled-figure`, `ridge-figure` (tabs, `.fig-tabs`, 550) | 4.30 | 550 | 500 | 14.1 |
| `chicks-figure` (`height=520`, centered) | 4.00 | 520 | 473 | 14.3 |
| `hidden-figure` (`width=1160`) | 4.20 | 541 | 492 | 14.2 |
| `overfit-figure` (`height=520`, centered) | 4.00 | 520 | 473 | 14.4 |

Every figure reaches 14 px on the live render, by 0.1 to 0.4 px, so the figures cannot be made taller without a shorter title area or a smaller figure in the chapter. The volcano maps' grid lines are even (majors every 20 pixels, minors midway), the overfitting figure's majors are every 5 points with minors midway, and the hidden-unit figure's majors are at powers of 10 with minors midway in log space; none is flagged.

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
- **show:** none, a nested bulleted list in two columns, then a one-line note
- **words:** Course networks; Three changes (Depth, Scale, Learned representations); Convolutional networks (Images, Convolution, Shared weights, Pooling, Stacked layers, Learned filters); Sequences (Sequence data, Fixed-length inputs, Recurrent networks, Attention); Representation learning (Learned features, Transfer learning); Practical issues (Overfitting, Regularization, Simpler methods); then "An overview: not on the final exam"
- **say:** distilled from the chapter's five learning objectives (what deep learning adds, as extensions of features, flexibility and regularization; the convolution with shared weights, pooling and stacked layers; why a fully connected network does not suit sequences and the recurrent idea; representation learning and transfer learning; how overfitting, regularization, held-out tuning and simpler methods carry over); the lecture is the fourth of five, the first of two not examined, and the mathematics stays light; the timing paragraph, with the drop order and the arithmetic (37.5 minutes of core, 5.5 of optional, 43.0 in all, 7 minutes of slack for questions)
- **note:** the list names every part and every subsection the deck spends slides on, in the order of the deck, as a two-column nested list at 0.85em (the first three parts in the left column, 12 lines; the last three in the right, 12 lines). The note line is at 0.6em and says the lecture is not examined, as the brief asks. The optional slides are not listed separately, and Tuning, Computation and Interpretability are not listed because the deck has no slide for them.

# Course networks

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the cells of the previous lectures: the study's training cells and test cells, each `PS` or `WS`, with inputs $x_1$ and $x_2$, the standardized base-10 logs of `volume` and `intensity`; the previous lectures fit logistic regression and single-layer networks with $K$ hidden units, without weight decay and with $\lambda = 0.01$; this part lines them up as the starting point for what deep learning changes
- **note:** relies on the chapter's `## Course networks` opening paragraph and the two sentences before the `wide-fit` chunk.

## 1. Course networks: code

- **tag:** core (1)
- **show:** code — chunk `wide-fit` (`fit_best(30, decay = 0.01)` and the tibble of the number of weights and the test error rate) and its console output
- **words:** none
- **say:** a network with 30 hidden units and weight decay, the best of five random starts; `fit_best()` is the previous lecture's helper, which sets the seed, fits five random starts and keeps the one with the smallest minimized criterion; it has 121 weights and its test error rate is 0.232
- **note:** the chapter's `wide-fit` chunk (4 lines with its comment), verbatim, with its printout (`# A tibble: 1 x 2`, ending `1     121      0.232`); `fit_best()` and `error_of()` are in the chapter's collapsed Code callouts. The title is not a chapter heading; it follows the "code" suffix of the earlier decks.

## 2. Course networks: table

- **tag:** core (2)
- **show:** table — the chapter's `networks-table` (logistic regression, the $K = 3$ network, the $K = 30$ network without and with weight decay: features, parameters, training error rate, test error rate), the frozen pipe table copied verbatim, in an `auto-table` div with no wrapping of cells (`nowrap-table`) at 0.8em, so each row is one line
- **words:** none
- **say:** read down the table: logistic regression has 3 parameters and hand-built features, test error 27.8%; $K = 3$ learns three features with 13 weights, test error 23.7%; $K = 30$ has 121 weights, training error falls to 16.6% and test error rises to 28.8%; weight decay on the same 121 weights gives 23.2%; deep learning pushes every row further: many more weights, features learned rather than built, flexibility held in check by regularization and judged on held-out data
- **note:** the chapter's `networks-table` output, copied from the frozen markdown as is; the numbers in the notes are inline R in the chapter's "Read down the table" bullets. The title is not a chapter heading; it follows the "table" suffix.

# Three changes

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** this part names what deep learning changes about the networks of the previous lectures: depth, scale, and learned representations, each an extension of something the course taught
- **note:** relies on the chapter's `## Three changes` heading (it has no introductory sentence); the content slide is titled "What deep learning changes" so that it does not repeat the transition's title.

## 3. What deep learning changes

- **tag:** core (1.5)
- **show:** none, three labeled items
- **words:** "**Depth** — many hidden layers"; "**Scale** — many inputs, observations, and weights"; "**Learned representations** — features learned from raw inputs"
- **reveal:** one item per click (3 clicks, `.incremental`)
- **say:** depth: hidden layers stacked, features of features; one hidden layer with enough units can already approximate any continuous function on a closed and bounded set of inputs as closely as we like, depth builds complicated functions from simple pieces, and the gradient reaching the first layers can vanish, which the ReLU reduces; scale: the cells have 1,009 training observations and two inputs, a small grayscale image has thousands of inputs and a color image three numbers per pixel, networks have millions of weights, and fitting is feasible because of mini-batch gradient descent, backpropagation and hardware that does many operations at once; learned representations: every model in the table enters $x_1$ and $x_2$, which someone chose, a deep network is given pixels, characters or sound samples and its hidden layers learn the features, the activations of a hidden layer being a representation of the observation
- **note:** the chapter's `### Depth`, `### Scale` and `### Learned representations`, each cut to a name and a few words (see Choices (c)); the 1,009 is inline R in the chapter, quoted from the frozen markdown.

# Convolutional networks

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are now an image, a matrix of elevations of a volcano; this part shows what a convolution does to an image, why its shared weights need so few parameters, and what pooling and stacked layers add; nothing here was trained, the filters are chosen by hand
- **note:** relies on the chapter's `## Convolutional networks` heading and the sentence at the end of `### Learned filters` ("Nothing here was trained").

## 4. Images

- **tag:** core (1)
- **show:** code — chunk `volcano` (`elevation <- t(datasets::volcano)`, `dim(elevation)`, `elevation[1:5, 1:8]`) and its console output, both outputs in one plain block
- **words:** none
- **say:** an image is a matrix of numbers; `datasets::volcano` records the elevation of Maunga Whau (Mount Eden), a volcano in Auckland, on a 10 m by 10 m grid (its help page does not give the unit of the elevations); turned on its side it is an image of 61 rows and 87 columns, one pixel per grid point, and the printout is its top-left corner
- **note:** the chapter's `volcano` chunk (4 lines with its comment), verbatim, with its two printouts (`[1] 61 87` and the matrix corner); the 61 and 87 are inline R in the chapter. The title is the chapter's `### Images`.

## 5. Images: plot

- **tag:** core (1.5)
- **show:** figure — `elevation-figure` (the volcano image, each pixel shaded by its elevation, row 1 at the top), the figure alone
- **words:** none
- **say:** the figure draws the whole matrix; elevations run from 94 to 195, a horseshoe of high ground on the left with a crater inside it near column 30, and lower ground falling away to the right
- **note:** the chapter's `elevation-figure`, 6.0 by 4.3 inches, at `height=560`, centered with `fig-align="center"` (see the legibility table); the 94 and 195 are inline R, quoted from the frozen markdown. The title follows the "plot" suffix.

## 6. Convolution

- **tag:** core (2.5)
- **show:** equation — the chapter's convolution display $z_{rc}$, whole before its three labels
- **words:** "$x_{rc}$ — pixel in row $r$, column $c$; $R$ and $C$ rows and columns"; "$\mathbf{F}$ — the filter, a $3 \times 3$ matrix of weights $F_{ab}$"; "$z_{rc}$ — filter laid over the patch centered on $(r, c)$, multiplied entry by entry, summed"
- **reveal:** the display on arrival, then one label per click (3 clicks, `.incremental`)
- **say:** a convolution slides a small matrix of weights, a filter, over the image and computes, at every position, the sum of the filter's weights times the pixels under it; the filter fits only where the whole patch is inside the image, so the output has $R - 2$ rows and $C - 2$ columns and the figures draw each output at the center of its patch; signal processing calls this sum a cross-correlation, deep learning uses the word convolution for the sum as written; **if Convolution: code is dropped, say** the sentences in the notes
- **note:** the chapter's `### Convolution` display (verbatim, with its trailing comma) and the three bullets after it, compressed to labels; the chapter's sentence on the output size and the cross-correlation parenthesis are in the notes only. The title is the chapter's `### Convolution`.

## 7. Convolution: code

- **tag:** optional (1), the third to drop
- **show:** code — chunk `convolve` (the function `convolve_image()`), no console output
- **words:** none
- **say:** the function loops over the nine filter weights rather than over the positions: for each weight it adds the weight times the image shifted by $a - 1$ rows and $b - 1$ columns, restricted to the positions where the filter fits, so all positions are computed at once and entry $(r - 1, c - 1)$ of the result holds $z_{rc}$; it prints nothing; the next slides apply it
- **note:** the chapter's `convolve` chunk (13 lines with its comment), verbatim, in a `code-med` block; a function definition, so it has no output; ends at about 425 px. Nothing core refers to it.

## 8. Convolution: filters

- **tag:** core (1)
- **show:** code — chunk `filters` (the `vertical`, `horizontal` and `blur` matrices) and its console output, the printout of `vertical`
- **words:** none
- **say:** three filters, chosen by hand; `vertical` subtracts the three pixels on the left of the patch from the three on the right, so $z_{rc}$ is large where the image gets higher from left to right and negative where it gets lower; `horizontal`, its transpose, does the same from top to bottom; `blur` averages the nine pixels; the next slide shows the output of `vertical`
- **note:** the chapter's `filters` chunk (5 lines with its comment), verbatim, with its printout (the matrix `vertical`); the code's own comment names the three filters, so the slide has no bullets. The title follows the "filters" noun after the chapter's `### Convolution`.

## 9. Convolution: vertical edges

- **tag:** core (2)
- **show:** figure — `vertical-figure` (the output of the vertical-edge filter on the volcano image), the figure alone
- **words:** none
- **say:** the output runs from $-47$ to 51: large and positive on the left flank, where the ground rises toward the rim from left to right, negative just right of the rim where the ground falls into the crater, positive again where it climbs out, near 0 on flat ground; each output is a new image of the same scene, a feature with one value per position: where the slopes are; **if Convolution: other filters is dropped, say** the closing sentences in the notes
- **note:** the chapter's `vertical-figure` (the first tab of its filter tabs), 6.0 by 4.3 inches, at `height=560`, centered; the $-47$ and 51 are inline R, quoted from the frozen markdown. The title is the chapter's tab title "Vertical edges" under `### Convolution`.

## 10. Convolution: other filters

- **tag:** optional (1.5), the fourth to drop
- **show:** tabset — `horizontal-figure` and `blur-figure` (tabs Horizontal edges and Blur: the outputs of the other two filters), `.fig-tabs`
- **words:** none (the tab titles are the filters)
- **say:** horizontal edges: the same for slopes from top to bottom, so it picks out the upper and lower flanks; blur: the image smoothed, the stair steps left by digitizing the map softened
- **note:** the chapter's second and third filter tabs (chunks `horizontal-figure` and `blur-figure`), 6.0 by 4.3 inches at 550 px (14.1 px ticks); the tab titles are the chapter's. Nothing core refers to it. The title follows the colon suffix.

## 11. Shared weights

- **tag:** core (2)
- **show:** equation — the chapter's convolutional layer $A_{rc} = g\left(F_0 + z_{rc}\right)$ (an inline formula shown as a display), then the chapter's parameter-count display $K(RC + 1)$ against $K\left(3^2 + 1\right)$ with its numbers
- **words:** "$F_0$ — intercept; $g$ — activation function. One hidden unit per position, the same 10 weights at every position: **weight sharing**"; "$K(RC + 1)$ — fully connected hidden layer with $K = 3$ units on an image of $R = 61$ rows and $C = 87$ columns"; "$K\left(3^2 + 1\right)$ — convolutional layer with $K = 3$ filters of size $3 \times 3$"
- **reveal:** the layer display on arrival; click 1, the line on the intercept, activation function and weight sharing; click 2, the count display; click 3, its two labels (3 clicks, `.fragment` blocks)
- **say:** a convolution is a hidden layer, one hidden unit per position, each connected to the $3 \times 3$ patch under it, all with the same 10 weights; sharing suits images because the same pattern, such as an edge, can occur at any position; a fully connected layer with $K$ units on an $R$ by $C$ image has $K(RC + 1)$ weights and a convolutional layer with $K$ filters has $K(3^2 + 1)$, whatever the size of the image; for the volcano, 15,924 against 30; the comparison understates the saving: the convolutional layer has 5,015 activations per filter, 15,045 in all, and a fully connected layer with that many hidden units would have 79,858,860 weights, against 30; a color image has three numbers per pixel and its filters are $3 \times 3 \times 3$
- **note:** the chapter's `### Shared weights` (the layer formula, the parameter-count display copied from the frozen markdown, `3\,(5{,}307 + 1) = 15{,}924` and `= 30`, and the two definitions as labels); the 61, 87, 5,307, 15,924, 5,015, 15,045 and 79,858,860 are inline R in the chapter, quoted from the frozen markdown. The title is the chapter's `### Shared weights`.

## 12. Pooling

- **tag:** core (1.5)
- **show:** equation — the chapter's max-pooling display $P_{rc}$ with its index ranges, whole before its labels, under one lead line (the slide sets the display in two rows with an aligned environment, the maximum on the first and the ranges on the second, so that it fits the slide)
- **words:** "Max pooling over $2 \times 2$ blocks keeps the largest of four activations:"; "$A_{rc}$ — activations of a convolutional layer"; "$P_{rc}$ — pooled value of block $(r, c)$; for the volcano image $r$ runs to 29 and $c$ to 42; no weights"; "A quarter as many values"
- **reveal:** the lead line and the display on arrival, then one label per click (3 clicks, `.incremental`)
- **say:** a pooling layer summarizes each small block by one number; the pooled value of block $(r, c)$ is drawn at the center of its four activations, with $r$ and $c$ running from 1 to the floor of $(R - 2)/2$ and of $(C - 2)/2$ (29 and 42 for the volcano image); it has no weights, the pooled image has a quarter as many values, and it records whether a feature is present near a position while forgetting exactly where, so that a shift of a pixel or two changes it little; **if Pooling: code is dropped, say** the closing sentence in the notes
- **note:** the chapter's `### Pooling` display (verbatim, with its index ranges, its trailing comma and its `\ ` spacing, broken after the first row; the 29 and 42 are quoted from the frozen markdown) and the sentences after it, compressed to labels. The title is the chapter's `### Pooling`.

## 13. Pooling: code

- **tag:** optional (1), the second to drop
- **show:** code — chunk `pooling` (the function `max_pool()`), no console output
- **words:** none
- **say:** `rows` and `cols` are the first row and column of every block, the loops go over the four offsets within a block, keeping with `pmax()` the entrywise maximum of the shifted images, so the result has one value per block; it prints nothing; the next slide's tabs use it
- **note:** the chapter's `pooling` chunk (12 lines with its comment), verbatim, in a `code-med` block; ends at about 405 px. Nothing core refers to it.

## 14. Pooling: plot

- **tag:** core (3.5)
- **show:** tabset — `activation-figure`, `pooled-figure` and `ridge-figure` (tabs Activation, Pooling and Second layer: the vertical-edge filter through a convolutional layer with the ReLU, through max pooling, and through a second convolutional layer), `.fig-tabs`
- **words:** none (the tab titles are the stages)
- **say:** the tabs follow the vertical-edge filter through a convolutional layer with intercept $F_0 = 0$ and the ReLU of the first lecture, then through max pooling, and then through a second convolutional layer; activation: the ReLU sets the negative outputs to 0, leaving the slopes that rise from left to right (the same filter with its signs flipped gives a map of the slopes that fall, not shown); pooling: each $2 \times 2$ block becomes one tile, a 29 by 42 image, the rising slopes still there at half the resolution; second layer: a filter applied to the two pooled maps at once, with weights on the rising map's left column and the falling map's right column, large where the ground rises and then falls, from left to right: a ridge running up and down the image, strongest near column 20, on the crater's left rim; it is the only demonstration in the lecture of features of features
- **note:** the chapter's `### Pooling` tabs (chunks `activation-figure`, `pooled-figure` and `ridge-figure`), 6.0 by 4.3 inches at 550 px (14.1 px ticks); the tab titles are the chapter's; the 29, 42 and 20 are inline R, quoted from the frozen markdown. The title follows the "plot" suffix.

## 15. Stacked layers

- **tag:** core (1)
- **show:** none, three statements
- **words:** "Convolution, activation, pooling, repeated"; "Then fully connected layers and an output layer"; "One activation sees a $3 \times 3$ block of pixels in the first layer, $8 \times 8$ in the second, because of the pooling between them"
- **reveal:** one statement per click (3 clicks, `.incremental`)
- **say:** the second layer's filter never sees the elevations, only the first layer's slope features: it builds a feature (ridge) out of features (rising and falling slope); each of its activations depends on a block of $8 \times 8$ pixels against $3 \times 3$ for the first layer, because of the pooling between them (one pooled value depends on 4 pixels in each direction, neighboring pooled values are 2 pixels apart, and the second filter's $3 \times 3$ patch adds $2 \times 2$ pixels to that reach); a convolutional neural network stacks many such layers so that later layers respond to larger and more complex patterns built from the simpler ones below, and ends with one or more fully connected layers and an output layer, as in the previous lectures
- **note:** the chapter's `### Stacked layers`, cut to three fragments; the 3 and 8 are inline R in the chapter, quoted from the frozen markdown. The title is the chapter's `### Stacked layers`.

## 16. Learned filters

- **tag:** core (1)
- **show:** none, three statements
- **words:** "Filter weights $F_{ab}$ are parameters, estimated like every other weight: backpropagation, mini-batch gradient descent"; "Task: photograph pixels in, probability of each of $M$ classes out (softmax, log loss)"; "First-layer filters often look like edge detectors"
- **reveal:** one statement per click (3 clicks, `.incremental`)
- **say:** the filters above were chosen by hand to show what a filter does; in a convolutional network the filter weights are parameters, estimated by minimizing the loss with backpropagation and mini-batch gradient descent; a standard task is classifying photographs, the probability of each of $M$ classes (a dog, a cat, a truck) with the softmax output of the previous lecture and the log loss; the network learns whatever filters help the task, and those of the first layer often look like edge detectors, not unlike `vertical` and `horizontal`; nothing here was trained
- **note:** the chapter's `### Learned filters`, cut to three fragments. The title is the chapter's `### Learned filters`.

# Sequences

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are now sequences: the weights of chicks over time and, in the same family, text, audio and time series; this part shows why a fully connected network does not suit them and what replaces it
- **note:** relies on the chapter's `## Sequences` heading and the closing paragraph of `### Sequence data`.

## 17. Sequence data

- **tag:** core (1.5)
- **show:** figure — `chicks-figure` (one line per chick, weight against days since birth, the chicks weighed every time grey, the five that stopped early black with points), the figure alone
- **words:** none
- **say:** `datasets::ChickWeight` records the weights, in grams, of chicks in an experiment on the effect of diet on early growth (Crowder and Hand, 1990), each weighed at birth, every second day until day 20 and on day 21; of the 50 chicks, 45 were weighed all 12 times and the other 5 stopped early, after 2 to 11 weighings; the order of the weighings matters, a chick's weight on day 2 and on day 20 mean different things, and the curve's shape is the information a model would use, say, to tell the diets apart; text, audio and time series are sequences too: a sentence is a sequence of words, a recording a sequence of sound pressures sampled thousands of times a second, a series of prices a sequence of numbers in time
- **note:** the chapter's `chicks-figure`, 6.5 by 4.0 inches, at `height=520`, centered; the 50, 45, 12, 5 and 2 to 11 are inline R, quoted from the frozen markdown. The title is the chapter's `### Sequence data`.

## 18. Fixed-length inputs

- **tag:** core (1)
- **show:** none, a lead line and two statements
- **words:** "A fully connected network has a fixed number $p$ of inputs, and input $j$ has one fixed meaning, with its own weights $w_{kj}$"; "**Variable length**: padding with zeros or cutting are workarounds"; "**Order**: the same pattern can occur at any point, and needs separate weights at every position"
- **reveal:** the lead line on arrival, then one statement per click (2 clicks, `.incremental`)
- **say:** a sequence breaks both; variable length: a chick weighed 2 times and one weighed 12 times do not give the same number of inputs, and sentences run from a few words to dozens, padding the short ones with zeros or cutting the long ones are workarounds; order: the same pattern, a growth spurt or a phrase, can occur at any point, and a fully connected network has to learn it separately at every position with separate weights, as it would an edge at every position of an image
- **note:** the chapter's `### Fixed-length inputs`, cut to a lead line and two fragments. The title is the chapter's `### Fixed-length inputs`.

## 19. Recurrent networks

- **tag:** core (2.5)
- **show:** equation — the chapter's recurrent display $A_t$, whole before its labels
- **words:** "$x_t$ — element of the sequence at step $t$; $T$ the length"; "$A_t$ — the $K$ hidden activations after step $t$: a summary of the sequence so far, $A_0 = 0$"; "$w_0$ — intercepts; $\mathbf{W}$, $\mathbf{U}$ — weights on the current element and on the previous activations"; "$g$ — activation function"; "The same weights at every step: any length, a fixed number of weights"
- **reveal:** the display on arrival, then one label per click (5 clicks, `.incremental`)
- **say:** a recurrent network reads the sequence one element at a time and carries a vector of activations forward from each step to the next; $\mathbf{W}$ here excludes the intercepts, unlike the matrix of the second lecture; the same weights are used at every step, as a convolution uses the same filter at every position, so any length with a fixed number of weights; the output layer acts on the last activations $A_T$ for one prediction per sequence (which diet) or on every $A_t$ for a prediction at every step (the next word); the gradient is computed by backpropagation through the steps, unrolled into one long network, and information from early steps must survive many multiplications by $\mathbf{U}$ and by the slopes $g'$, the vanishing gradients of the previous lecture, so in plain recurrent networks it tends to fade over long sequences
- **note:** the chapter's `### Recurrent networks` display (verbatim, with its trailing comma) and its four-item symbol list plus the sentence "The same weights are used at every step", compressed to labels (see Choices (d)). The title is the chapter's `### Recurrent networks`.

## 20. Attention

- **tag:** core (0.5)
- **show:** none, two statements
- **words:** "Each position takes a weighted average of all the positions"; "Building block of the transformer: the next lecture"
- **reveal:** one statement per click (2 clicks, `.incremental`)
- **say:** attention takes a different route: instead of passing a summary forward one step at a time, each position computes a weighted average of all the positions, with weights computed from the positions themselves, so any element can draw directly on any other, however far apart; it is the building block of the transformer, the network behind large language models, and the next lecture's subject
- **note:** the chapter's `### Attention`, two sentences cut to two fragments. The title is the chapter's `### Attention`.

# Representation learning

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the cells again and the $K = 3$ network of the table; this part looks at what its hidden layer learned and at what a learned representation is good for
- **note:** relies on the chapter's `## Representation learning` heading and the first sentence of `### Learned features`.

## 21. Learned features

- **tag:** core (2.5)
- **show:** figure — `hidden-figure` (the training cells and the three hidden units of the $K = 3$ network, each shading the input space from white to grey), the figure alone
- **words:** none
- **say:** each hidden unit is a smooth step across a line in the inputs, in the first lecture's words a feature the network built; together the three activations $(A_1, A_2, A_3)$ are a new representation of each cell, and given them the output is a logistic regression (the first lecture showed it: `glm()` on the three fitted activations returns the network's output estimates); in a deep network every hidden layer is a representation of the input, each built from the one below, as the volcano's ridge map was built from its slope maps; representation learning is the view that the main thing a deep network does is learn these representations, with the output layer, often a logistic regression or its softmax extension, a simple model on top
- **note:** the chapter's `hidden-figure`, 9.0 by 4.2 inches, at `width=1160` (541 px high, see the legibility table). The title is the chapter's `### Learned features`.

## 22. Transfer learning

- **tag:** core (1.5)
- **show:** none, a numbered list of three steps and one sub-item
- **words:** "Take the trained network and remove its output layer"; "Pass each observation of the new task through it; keep the last hidden layer's activations as features"; "Fit a simple model to those features, such as a logistic regression, perhaps with a ridge penalty"; "Optionally, continue training some weights with a small learning rate (**fine-tuning**)"
- **reveal:** one step per click (3 clicks, `.incremental`, the sub-item with step 3)
- **say:** a representation learned for one task is often useful for another; a network trained on a very large set of photographs has learned filters for edges, textures and shapes useful for many image tasks, and transfer learning reuses it on a new, smaller task, which often needs far fewer observations when only the last step is estimated from them; the cells are an example of where this could apply: `volume` and `intensity` are imaging measurements, features computed from images of the cells, and with the images themselves, which `modeldata::cells` does not include, the activations of a network pretrained on photographs could be used as features; **if Connections is dropped, say** the closing sentences in the notes
- **note:** the chapter's `### Transfer learning` list, near-verbatim (it is already terse). The title is the chapter's `### Transfer learning`.

## 23. Connections

- **tag:** optional (2), the first to drop
- **show:** table — the chapter's `connections-display` (feature engineering, principal components regression, SVM with a kernel, trees, neural network, transfer learning: the features, and where they come from), the frozen pipe table copied verbatim, in an `auto-table` div at 0.8em
- **words:** none
- **say:** every way the course has built features ends in a simple model on top of features; the ways differ in where the features come from, and in whether they are found before the model is fit (feature engineering, principal components, kernels, transfer learning) or together with it, using the response (trees, neural networks); transfer learning is closest to principal components regression, both learn a representation in one step without the response and then fit a linear model on it, the difference being the source of the representation; a kernel, like a deep network, gives features never listed one by one, but fixed before the fit
- **note:** the chapter's `connections-display` output (`connections_kable`), copied from the frozen markdown as is; the wrapper font is 0.8em so its six rows fit (at the default the table overflows the slide); the principal components row reads "Scores on the first few principal components" as in the current frozen table. Nothing core refers to it. The title is the chapter's `### Connections`.

# Practical issues

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the data are the networks of the table; this part says how the course's lessons about overfitting, regularization and held-out evaluation carry over to deep networks, and when a simpler method is better; the chapter's Tuning, Computation and Interpretability subsections are not on slides: tuning parameters are chosen as the course chooses any, by the error on data not used for the fit, never the test data, with the validation set approach when fits take hours; a graphics processing unit does thousands of independent arithmetic operations at once, such as the 5,015 positions times 9 multiplications, 45,135 multiplications, of the volcano's convolution with one $3 \times 3$ filter, a large part of what made today's large networks practical; the hidden units of a small network can be read, those of a deep network mostly cannot, though permutation importance applies to any fitted model
- **note:** relies on the chapter's `## Practical issues` heading and its `### Tuning`, `### Computation` and `### Interpretability` subsections, which the deck cuts to this transition's notes (see Not in this deck); the 45,135 is inline R in the chapter, quoted from the frozen markdown.

## 24. Overfitting

- **tag:** core (2.5)
- **show:** figure — `overfit-figure` (the training and test error rates of the networks with $K$ = 1, 3, 10 and 30 hidden units, without weight decay and with weight decay 0.01, two panels), the figure alone
- **words:** none
- **say:** without weight decay the training error rate falls as $K$ grows, to 16.6% with $K = 30$, while the test error rate is lowest at $K = 3$ and rises to 28.8%: the bias-variance tradeoff of every flexible method in the course; with weight decay the training error rate falls only from 24.8% to 23.0% and the test error rate stays between 23.2% and 25.1% for every $K$; deep networks often have more weights than training observations, so the same two tools, regularization to control flexibility and held-out data to measure it, are part of every fit
- **note:** the chapter's `overfit-figure`, 7.0 by 4.0 inches, at `height=520`, centered; the values are inline R, quoted from the frozen markdown. The title is the chapter's `### Overfitting`.

## 25. Regularization

- **tag:** core (1.5)
- **show:** none, four labeled items
- **words:** "**Weight decay** — the ridge penalty $\lambda\sum_m\theta_m^2$ on all the weights"; "**Early stopping** — stop where the loss on validation data is smallest"; "**Dropout** — set each hidden unit to 0 with some probability, a different random set at each step"; "**Data augmentation** — transformed copies of each observation that keep its label"
- **reveal:** one item per click (4 clicks, `.incremental`)
- **say:** the regularizers of deep learning are the ones the course already has, and a few more; weight decay is the ridge penalty, as in the second lecture and the figure of the previous slide; early stopping ends gradient descent where the validation loss is smallest, before the network fits the noise (the second lecture's figure); dropout sets each hidden unit's activation to 0 with some probability, a different random set at each step of mini-batch gradient descent, so no unit can depend on any other being present, and the result behaves like an average of many smaller networks, as a random forest averages many trees; data augmentation enlarges the training data with transformed copies that keep the label (a flipped, shifted or brightened photograph of a dog is still a dog), so the network cannot fit details the transformations change, a way to tell it what should not matter, much as pooling does
- **note:** the chapter's `### Regularization` list, each item cut to a label; the course taught only the first two, which the notes say. The title is the chapter's `### Regularization`.

## 26. Simpler methods

- **tag:** core (1)
- **show:** none, three statements
- **words:** "Advantage largest: many raw, individually meaningless inputs (pixels, sound samples, words) and large training data"; "Tabular data: tree ensembles and penalized regression are often as accurate, with less tuning and computation"; "Few training observations: a network's flexibility mostly adds variance"
- **reveal:** one statement per click (3 clicks, `.incremental`)
- **say:** on tabular data, a data frame of measurements each of which already means something, like the cells' measurements, there are fewer features left to learn, and random forests, boosting and penalized regression are often as accurate as a network, with less tuning and computation; in the previous lecture's comparison on all of the cells' measurements the networks were not clearly better than the methods the course already had; a simpler model that predicts as well is easier to fit, to tune and to explain
- **note:** the chapter's `### Simpler methods`, cut to three fragments; the chapter's inline count of the cells' measurements is not quoted on the slide. The title is the chapter's `### Simpler methods`.

## 27. Conclusion

- **tag:** core (1)
- **show:** a flat list of five takeaways, in the order of the lecture, no nesting, no example numbers
- **words:** "Deep learning adds depth, scale, and learned representations to the networks of the course"; "A convolution shares one small filter across positions; pooling and stacking build larger patterns"; "Sequences need weights reused at every step: recurrent networks, then attention"; "A trained network's hidden layers are features that transfer to new tasks"; "Overfitting, weight decay, and held-out tuning carry over; on tabular data a simpler method often predicts as well"
- **say:** the chapter's `## Conclusion`, in its four paragraphs: the three ways deep learning extends the networks of the previous lectures; architectures built to fit the structure of the data (the convolution with few shared weights, pooling, stacked layers building features of features; recurrent networks reusing weights at every step and attention letting every position draw on every other); the hidden layers as a representation reused through transfer learning, the same two-step pattern as principal components regression; and the course's lessons carried over intact (flexible models overfit, weight decay is the ridge penalty, early stopping, dropout and data augmentation are further regularizers, tuning on held-out data, a simpler method often as good on tabular data); the next lecture, large language models, follows the attention idea to the transformer and to the networks that generate text, one word at a time
- **note:** the five items are the chapter's `## Conclusion` paragraphs compressed in its order (the three changes, convolution and its relatives, sequences, transfer learning, and the carried-over lessons). They do not repeat the agenda item for item and restate no example numbers; the next lecture is in the notes only.

# Slide outline: Large Language Models

(drafted 2026-11-20 from the chapter as proofread and fixed, freeze hash current)

Outline for `10-large-language-models_slides.qmd` (Wed 2026-12-09, the fifth of five lectures on neural networks, the second of two overview lectures that are **not examined**, and the course's last lecture; a final review follows on Fri 2026-12-11). **This file is the spec; the deck is built from it, and this file describes the deck as it stands.** Edit it freely and ask for the deck to be refreshed.

Drafted against `10-large-language-models.qmd`, which is not committed yet, so the deck's `derived-from` comment reads `@ uncommitted` for the instructor's publish step to replace with the chapter's commit. The frozen output `_freeze/14-language-models/10-large-language-models/execute-results/html.json` is current: its recorded `hash` (`1cfac64ed718b9f4edca246519d9cacf`) equals the md5 of the chapter file as it stands, which already carries the "Slides for this lecture" link (`10-large-language-models_slides.html`) on the line after `# Large Language Models`, so the chapter was not edited.

**What the deck is.** 44 slides including the title: the agenda, seven transitions, 35 content slides (the last is the Conclusion), five of them optional. The chapter's `## Austen novels`, `## Next-token prediction`, `## Bigram model`, `## Embeddings`, `## Attention`, `## Training scale` and `## Limits` are the seven parts (each a transition slide). The spine of the lecture is next-token prediction as classification, the bigram model with held-out log loss and perplexity, shrinkage, longer contexts overfitting, embeddings, attention as a weighted average linked to kernels, and the limits (hallucination, memorization, leakage, calibration). It reuses all six PNGs the chapter's text references (`alpha-figure`, `light-figure`, `tuned-figure`, `pca-figure`, `calibration-bigram-figure`, `calibration-trigram-figure`; four of them as the tabs of two tabsets), five kable tables (`classes-figure`, `subword-figure`, `next-words-figure`, `contexts-figure`, `test-table-figure`), six code slides (`novels`, `split-names`, `vocabulary`, `bigram-counts`, `generate-bigram`, `attention`; three of them with the chunk's console output) and two plain text blocks of the chapter's own console output on slides of their own (the passage on Long-range context and the 4-gram sample on Plausible text). The deck has no new content: every `show:` is a figure, table, equation, code chunk or console printout the chapter already has, or a list cut from the chapter's own sentences. The mathematics is light, as for a lecture that is not examined: the class probability and the softmax, the log loss, the bigram estimate, the unigram estimate, the perplexity, the shrunk estimate and the attention weights, each whole before its labels. The running example is the six novels of Jane Austen from `janeaustenr` (training: four novels; validation: *Northanger Abbey*; test: *Persuasion*).

**Timing.** One full 50-minute period on Wed 2026-12-09. **The core slides come to 41.0 minutes** at the estimates below (0.5 for the agenda, then entries 1 to 6 = 6.5, entries 9 to 16 = 10.5, 18 and 19 = 4.5, 20 and 21 = 3.5, 22 to 24 = 5.0, 26 = 1.5, 27 and 28 = 2.0, 29 to 32 = 5.0, 34 and 35 = 2.0; 0.5 + 6.5 + 10.5 + 4.5 + 3.5 + 5.0 + 1.5 + 2.0 + 5.0 + 2.0 = 41.0, in the order of the lecture). The Bigram model part (entries 9 to 19, core only) takes 15 of them (1.5 + 1 + 1.5 + 1 + 1 + 1 + 2 + 1.5 + 2.5 + 2 = 15). **The five optional slides add 6.5 minutes** (Tokens: subwords 1, Counts: code 1, Training text 1, Attention weights 2, Longer contexts: table 1.5), 47.5 for the whole deck, so with the core alone the period has 9 minutes left, for the questions an unexamined last lecture can afford, and even with every optional slide it has 2.5. The chapter is long for 50 minutes, so the core is cut to the spine and the rest is optional. The seven transition slides count as zero minutes.

**Drop order, the first to drop first**, with what to say in place of each dropped slide (the words are in the speaker notes of the core slide named, so the instructor has them in the room):

1. Tokens: subwords (entry 7, 1): the 13-row table of the passage's rare words spelled from pieces. **If dropped, say on Tokens** (the closing sentences of its notes): large language models use subword tokens, frequent words and frequent pieces of words learned from the training text, so a rare word is spelled from pieces and no word is unknown; the rest of the lecture uses words.
2. Counts: code (entry 8, 1): the `bigram-counts` chunk. **If dropped, say on Counts** (the closing sentence of its notes): the estimate comes from counting every pair of consecutive words in the training novels, $n_{rm}$, and dividing by the count of the previous word, $n_r$.
3. Training text (entry 33, 1): the she/he associations. **If dropped, say on Calibration** (the closing sentences of its notes): a model learns the associations in its training text, a large language model reproduces them, including stereotypes about groups of people, and adaptation after pretraining can reduce some of them.
4. Attention weights (entry 25, 2): the four-word example with made-up embeddings, code and printout. **If dropped, say on Weighted averages: kernels** (the closing sentences of its notes): in a trained model the embeddings and the maps are estimated, so which words attend to which is learned from the text; with embeddings in which `walter` and `he` are similar, `he` gives most of its weight to `walter` and to itself, 0.81 together, so its new representation is mostly an average of those two embeddings.
5. Longer contexts: table (entry 17, 1.5): possible contexts, contexts in training and the share of validation words with an unseen context. **If dropped, say on Longer contexts: plot** (the closing sentences of its notes; the definition of the trigram and 4-gram models, each shrunk toward the model with one word less, opens the notes of Longer contexts: plot, so it is said either way): the number of possible contexts of a trigram or 4-gram model grows with the context and the training novels do not, with 563,503 training words the 4-gram model has far more possible contexts than words to estimate them from, and 49.3% of the scored validation words come after three words never seen together in training.

No agenda line is skipped when any optional slide is dropped: the optional slides have no agenda line of their own, and three of them sit in a subsection that keeps a core slide (Tokens, Counts, Longer contexts) and two beside core subsections (Attention weights beside Weighted averages and Transformer, Training text beside Calibration and Responsible use). **The deck is built so that the core stands without any optional slide:** nothing on a core slide refers to an optional slide. If time runs short, drop the optional slides in the order above; the Limits part (entries 29 to 35) is the end of the lecture and the course.

**Choices to flag.** (a) **Calibration is a tabset, not two slides**, because the chapter's calibration figures are 4.4 inches tall and need the full 540 px of the `.fig-tabs` class to reach 15.0 px ticks. (b) **The Tokens slide is the `vocabulary` chunk (10 lines with its blank line and comment), not a table or a bullet list**, because it is the chapter's open code and the numbers the chapter quotes (M = 2,001, 11.8% of the test novel to `UNK`) are in the notes. It calls `tokenize()`, which the chapter shows in an open chunk with a short printout; that chunk is **not** a slide (it is 8 lines of string handling, and the Classes table already shows what it produces). (c) **The Counts: code slide is optional** because the equation carries the estimate and the chunk is 9 lines of `dplyr`. It calls `train_ids`, built in a collapsed `### Code` callout. (d) **Classes: model carries two displays on one slide** (the probability display with its labels, and the softmax as a fragment), because the chapter gives the softmax in one inline sentence ("one output unit per word, with score $f_m$, and $p_m = e^{f_m}/\sum_{m'=1}^M e^{f_{m'}}$"), and the display copies that inline formula verbatim, with its slash. (e) **Perplexity has no heading of its own in the chapter**; it is a paragraph inside `### Held-out log loss`, so its slide is titled "Held-out log loss: perplexity" and the three slides of the subsection (unigram, unseen pairs, perplexity) share the chapter's heading as a prefix. (f) **Memorization, Leakage and Training text have no figure or table in the chapter**, only inline numbers, so they are short bullet slides of those numbers (all pulled from the frozen markdown), not invented tables. (g) **Long-range context shows the chapter's passage as a plain text block** (the `passage-again` chunk's output, which the chapter hides its code for) with three bullets: the position of `he` and what the two models see. (h) **The Network form slide's count line** is the chapter's inline count shown as a display, with the two numbers as labels. (i) **The Responsible use slide is core**: the course's last lecture is the right place for it, and the four bullets are the chapter's four items, compressed. (j) **Closing slide**: six one-line takeaways, drawn from the chapter's `## Conclusion` and in its order, restating no example number; the last paragraph of the Conclusion (the course's path through supervised learning and the final review) is in the notes only.

**Chapter details that made a slide hard (for the chapter's author).** (1) **`Tokens: subwords` has 13 rows**, one more than the slide holds at the deck's table size, so its wrapper is set to 0.75em; at 0.8em the last two rows run off the slide. (2) **The chapter's `vocabulary`, `bigram-counts`, `generate-bigram` and `attention` chunks all depend on objects from collapsed callouts or from earlier chunks** (`tokenize()`, `train_ids`, `ids()`, `bigram`, `vocab`, `seed`), so each code slide cannot stand alone. (3) **The same value, 18.1%, appears twice for two unrelated quantities** (the share of the 4-gram sample's 8-word runs found in the training novels, in Memorization, and the lightly shrunk trigram's share of correct top choices, in Calibration); both are inline R, so they are right, but a student comparing the two slides may take it for a typo. (4) **`scale-figure-1.png` sits in the chapter's freeze folder** (`_freeze/14-language-models/10-large-language-models/figure-html/`) but no chunk of the chapter makes it and the frozen markdown never references it; it looks left over from an earlier version of the chapter and is not used. (5) The held-out and shrinkage prose gives several validation values at once (5.549, 5.210, 4.682, 4.608, 4.602, 5.71, 1.12, 5.06, 6.27); they are all in the speaker notes, and the slides carry only the few that a figure or table of the deck does not already show (5.549 on Held-out log loss: unseen pairs, 4.682, 4.608 and 4.602 in the Test results table, 1.12 on Memorization).

**Code slides.** Entries 1 (`novels`, core, with its printout), 2 (`split-names`, core), 6 (`vocabulary`, core), 8 (`bigram-counts`, optional), 11 (`generate-bigram`, core, with its printout) and 25 (`attention`, optional, with its two printouts in one block). Each shows the chunk's source copied verbatim from the chapter (without the `#|` lines) in a ` ```r ` block, which is not executed, followed, where the chunk prints something, by the chunk's console output copied verbatim into a plain ` ``` ` block. The `split-names`, `vocabulary` and `bigram-counts` slides print nothing. All six are at the default code size (the longest, entry 11, is 11 lines of code and 3 of output).

**Not in this deck.** The `tokenize` chunk (8 lines, an open chunk), the `passage` chunk (the opening of *Persuasion*; the same text appears on Long-range context), the `### Beyond this course` callout (byte-pair encoding, positional encoding, scaling laws, reinforcement learning from human feedback, judging answers, the transformer paper), every collapsed `### Code` callout, and the chapter's hidden chunks that feed numbers into prose. The chapter's last Conclusion paragraph is in the notes of the Conclusion slide.

**Display punctuation and symbols.** Every display keeps the chapter's trailing comma or period where it has one. The chapter's `\hat` is `\widehat` throughout (`\widehat p`, `\widehat\pi_m`, `\widehat{\pi}_m`); the deck uses `\widehat{\pi}_m` on the unigram slide and `\widehat\pi_m` in the shrinkage display, both from the chapter's `\hat\pi_m`. The softmax display is the chapter's inline formula verbatim. The Network form display (`2 \times 50 \times 2{,}001 = 200{,}100` against `4{,}004{,}001`) is built from the chapter's inline-R values as the frozen markdown shows them.

**Response variable and explanatory variables.** The words-only data slides are Novels and Split (code); the response is the next word (the class) and the explanatory variables are the words before it (the context), said on Classes and in the notes of Novels, not as a bullet list.

**Figure legibility.** Effective tick size is 8.8/72 times the display height in px (at the 1280 by 720 design size) over the figure height in inches (14 px or more is the target). Heights are the CSS heights set by the deck (verified with `getComputedStyle` in headless Chrome at the design size); tab images take the `.fig-tabs` height of 540 px.

| Figure | Height (in) | Display height (px) | Tick (px) |
|:--|--:|--:|--:|
| `alpha-figure` (`height=480`) | 3.80 | 480 | 15.4 |
| `light-figure`, `tuned-figure` (tabs, `.fig-tabs`) | 4.00 | 540 | 16.5 |
| `pca-figure` (`height=520`) | 4.40 | 520 | 14.4 |
| `calibration-bigram-figure`, `calibration-trigram-figure` (tabs, `.fig-tabs`) | 4.40 | 540 | 15.0 |

Every figure reaches 14 px. The shrinkage figure's majors are every two doublings with minors midway in log space, the context and calibration figures' majors every 1 and every 0.2 with minors midway, and the word-vector figure's majors every 0.2 with minors midway; none is flagged.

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
- **words:** Austen novels; Next-token prediction (Classes, Log loss, Tokens); Bigram model (Counts, Generation, Held-out log loss, Shrinkage, Longer contexts, Test results); Embeddings (Word vectors, Network form); Attention (Weighted averages, Transformer); Training scale (Pretraining, Instruction tuning); Limits (Plausible text, Memorization, Leakage, Calibration, Responsible use); then "An overview: not on the final exam"
- **say:** distilled from the chapter's five learning objectives (a language model as a classifier over a vocabulary, with a softmax, trained by the log loss; held-out log loss and perplexity, shrinkage, overfitting as the context grows; embeddings and attention related to features, principal components and kernels; pretraining and instruction tuning; the limits explained from the objective and the held-out discipline); the lecture is the fifth of five, the second not examined and the course's last, and the mathematics stays light; the timing paragraph, with the drop order and the arithmetic (41.0 minutes of core, 6.5 of optional, 47.5 in all, 9 minutes of slack with the core alone and 2.5 with everything)
- **note:** the list names the parts and their main subsections, in the order of the deck; Novels and Split (the data) and Long-range context (the motivation for attention) are core slides without an agenda line of their own, as a two-column nested list at 0.8em (Austen novels, Next-token prediction and Bigram model in the left column, 12 lines; the last four parts in the right, 15 lines). The note line is at 0.6em and says the lecture is not examined, as the brief asks. The optional slides are not listed separately.

# Austen novels

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the question is how well the next word of a novel can be predicted from the words before it; the data are Jane Austen's six completed novels, one row per line of the printed text; the observations are words, each in its place in a novel
- **note:** relies on the chapter's `## Austen novels` heading and the `**Question.**` and `**Data.**` paragraphs of `### Novels`.

## 1. Novels

- **tag:** core (1)
- **show:** code — chunk `novels` (`austen_books()` and `count(novels, book)`) and its console output, the six novels with their line counts
- **words:** none
- **say:** `janeaustenr::austen_books()` holds the six novels, one row per line, the novel in the column `book`, and the printout counts the lines of each; *Persuasion* opens with the passage whose first eight words are the Classes table and which returns in the Attention part; the response is the next word and the explanatory variables are the words before it, which the next part makes precise
- **note:** the chapter's `novels` chunk (3 lines with its comment), verbatim, with its printout (`# A tibble: 6 x 2` to `6 Persuasion           8328`). The title is the chapter's `### Novels`.

## 2. Split

- **tag:** core (0.5)
- **show:** code — chunk `split-names` (the four training novels, the validation novel and the test novel), no console output
- **words:** none
- **say:** each novel goes whole to one role; training: *Sense and Sensibility*, *Pride and Prejudice*, *Mansfield Park*, *Emma*; validation, used to choose tuning parameters and to study the fitted models: *Northanger Abbey*; test, scored once, in the test results table, with no model fit or tuned on it, its text also supplying the example passage: *Persuasion*; the course's training, validation and test data, with whole novels in place of random rows
- **note:** the chapter's `split-names` chunk (5 lines with its comment), verbatim; it prints nothing. The title is the chapter's `### Split`.

# Next-token prediction

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** this part turns text into a classification problem: the classes, the probabilities a model gives them, the log loss that judges them and the vocabulary that fixes the classes
- **note:** relies on the chapter's `## Next-token prediction` heading (it has no introductory sentence).

## 3. Classes

- **tag:** core (1)
- **show:** table — the chapter's `classes-figure` (the first eight words of *Persuasion*, each with the words before it and the next word as the class), the frozen pipe table copied verbatim, in an `auto-table` div
- **words:** none
- **say:** a text is turned into words by lowercasing, dropping apostrophes and splitting at every character that is not a letter (the chapter's `tokenize()`); each row is one observation of a classification problem; the response is the next word, a categorical variable whose classes are the words of a fixed list, the vocabulary; the explanatory variables are the words before it, its context
- **note:** the chapter's `classes-figure` output, copied from the frozen markdown as is. The `tokenize()` chunk and its printout are not on a slide (Choices (b)). The title is the chapter's `### Classes`.

## 4. Classes: model

- **tag:** core (1.5)
- **show:** equation — the chapter's class-probability display $\Pr(Y_t = m \mid y_1, \ldots, y_{t-1})$, whole before its three labels, then the chapter's softmax formula as a second display
- **words:** "$Y_t$ — word at position $t$, a random variable; $y_t$ its observed value"; "$y_1, \ldots, y_{t-1}$ — the words before it, the context"; "$M$ — number of classes, the words of the vocabulary"; "$f_m$ — score of the output unit for word $m$: the softmax of the multilayer networks lecture"
- **reveal:** the display on arrival; clicks 1 to 3, one label each (`.incremental`); click 4, the softmax display and its label (one `.fragment` block)
- **say:** with the words of the vocabulary numbered $m = 1, \ldots, M$ a language model estimates the probability that the word at position $t$ is word $m$ given the words before it; $M$ is the number of classes, as in the multilayer networks lecture; a neural network gives these probabilities with that lecture's softmax, one output unit per word with score $f_m$, and $p_m = e^{f_m}/\sum e^{f_{m'}}$
- **note:** the chapter's `### Classes` display (verbatim, with its trailing comma) and its three-item symbol list compressed to labels, then the chapter's inline softmax formula copied verbatim as a display (Choices (d)). The title follows the colon suffix.

## 5. Log loss

- **tag:** core (1.5)
- **show:** equation — the chapter's log loss display, whole before its two labels
- **words:** "$T$ — number of words scored (in this lecture, every word from the fourth on, so that each has a full context)"; "$\widehat p(y_t \mid y_1, \ldots, y_{t-1})$ — estimated probability of the word that came next, $y_t$, given the words before it"
- **reveal:** the display on arrival, then one label per click (2 clicks, `.incremental`)
- **say:** a model is judged by the probability it gave to the word that actually came next; over the $T$ words of a text that are scored, the log loss averages minus the log of those probabilities, with $T$ every word from the fourth on in this lecture so that each has a full context; this is the log loss of the classification lecture with the words as the observations and the vocabulary as the classes; minimizing it over the training text is maximum likelihood, as in logistic regression and in fitting a neural network, and a large language model is trained by minimizing it
- **note:** the chapter's `### Log loss` display (verbatim, `\hat` written `\widehat`, with its trailing comma) and its two-item list, compressed; the maximum-likelihood sentence is in the notes only. The title is the chapter's `### Log loss`.

## 6. Tokens

- **tag:** core (1)
- **show:** code — chunk `vocabulary` (`tokenize` over every novel, the training words, the 2,000 most frequent words and `UNK`), no console output
- **words:** none
- **say:** a model can only predict a class it has, so the vocabulary is fixed before fitting: the 2,000 most frequent words of the 563,503 training words (12,212 distinct ones) plus one class, `UNK`, for every other word, so $M = 2{,}001$; in the test novel 11.8% of the words become `UNK`; the units a language model predicts are called tokens; **if Tokens: subwords is dropped, say** the closing sentences in the notes
- **note:** the chapter's `vocabulary` chunk (10 lines with its comment and blank line), verbatim; the 563,503, 12,212, 2,001 and 11.8% are inline R in the chapter, quoted from the frozen markdown. The title is the chapter's `### Tokens`.

## 7. Tokens: subwords

- **tag:** optional (1), the first to drop
- **show:** table — the chapter's `subword-figure` (the 13 words of the passage that became `UNK`, each spelled from pieces), the frozen pipe table copied verbatim, in an `auto-table` div at 0.75em
- **words:** none
- **say:** the words of the passage that became `UNK`; a toy version of subword tokens splits a word greedily into the vocabulary's words, frequent strings of two to four letters and single letters, so every word has a spelling in a fixed vocabulary, here of 2,429 tokens; the rest of the lecture uses words
- **note:** the chapter's `subword-figure` output, copied from the frozen markdown as is; the wrapper is 0.75em so its 13 rows fit (Chapter detail (1)). Nothing core refers to it. The 2,429 is inline R, quoted from the frozen markdown. The title follows the colon suffix.

# Bigram model

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** the simplest model with a context uses only the previous word; this part fits it, generates text from it, scores it on held-out text, shrinks it, lengthens its context and tests it: the course's whole discipline on one small language model
- **note:** relies on the chapter's `## Bigram model` heading and the first paragraph of `### Counts`.

## 8. Counts: code

- **tag:** optional (1), the second to drop
- **show:** code — chunk `bigram-counts` (the pairs of consecutive words, their counts and the share), no console output
- **words:** none
- **say:** the chunk takes every pair of consecutive words in each training novel, previous word $r$ and next word $m$, counts each pair, $n_{rm}$, and divides by the count of the previous word, $n_r$, to get `p_hat`; `train_ids` is the training novels as integer ids in the vocabulary, built in a collapsed callout; it prints nothing
- **note:** the chapter's `bigram-counts` chunk (9 lines with its comment), verbatim; a data-manipulation chunk with no printout. Nothing core refers to it. The title is the chapter's `### Counts` plus the "code" suffix.

## 9. Counts

- **tag:** core (1.5)
- **show:** equation — the chapter's bigram estimate $\widehat p(m \mid r) = n_{rm}/n_r$, whole before its three labels
- **words:** "$r$, $m$ — previous word and next word, words of the vocabulary"; "$n_{rm}$ — times word $m$ follows word $r$ in the training novels"; "$n_r = \sum_{m=1}^M n_{rm}$ — times $r$ is followed by any word"
- **reveal:** the display on arrival, then one label per click (3 clicks, `.incremental`)
- **say:** a bigram is a pair of consecutive words, and the model estimates the probability that word $m$ follows word $r$ from the pairs in the training novels, as the share of the times $r$ was followed by $m$; these are the maximum likelihood estimates, from maximizing $\sum_m n_{rm}\log p(m \mid r)$ subject to the probabilities adding to 1; row $r$ of the $M \times M$ matrix of estimates is the estimated distribution of the next word after $r$; **if Counts: code is dropped, say** the closing sentence in the notes
- **note:** the chapter's `### Counts` display (verbatim, `\hat` written `\widehat`, with its trailing comma) and its three-item list, compressed; the maximum-likelihood sentence is in the notes only. The title is the chapter's `### Counts`.

## 10. Counts: next words

- **tag:** core (1)
- **show:** table — the chapter's `next-words-figure` (the five most likely next words, with their estimated probabilities, after `mr`, `miss`, `she`, `could` and `very`), the frozen pipe table copied verbatim, in an `auto-table` div at 0.85em
- **words:** none
- **say:** the table shows the 5 most likely next words after a few words, each with its estimated probability; after `could` comes `not` with probability 0.312; after `very` the most likely class is `UNK`; names follow `mr` and `miss`, verbs follow `she`
- **note:** the chapter's `next-words-figure` output, copied from the frozen markdown as is; the 0.312 is inline R, quoted from the frozen markdown. The title follows the colon suffix.

## 11. Generation

- **tag:** core (1.5)
- **show:** code — chunk `generate-bigram` (the function `generate_bigram()` and a 40-word sample starting from `she`) and its console output, the three lines of sampled text
- **words:** none
- **say:** a language model generates text by sampling: draw the next word from the estimated distribution after the previous word, append it, and repeat with it as the new previous word; this is how a large language model writes, one token at a time; each pair of consecutive words is plausible, the whole is not a sentence, because the model sees one word back
- **note:** the chapter's `generate-bigram` chunk (11 lines with its comment), verbatim, with its printout (`she had moreover if quick return` to `away from the UNK since we wanted him she would not to your friend`); it depends on `ids()`, `bigram`, `vocab` and `seed`. The title is the chapter's `### Generation`.

## 12. Held-out log loss: unigram

- **tag:** core (1)
- **show:** equation — the chapter's unigram estimate $\widehat\pi_m = (n_m + 1)/(N + M)$, whole before its three labels
- **words:** "$n_m$ — times word $m$ occurs in the training novels"; "$N$ — number of training words"; "$+1$ — every word gets a positive probability, even one absent from the training text"
- **reveal:** the display on arrival, then one label per click (3 clicks, `.incremental`)
- **say:** the bigram model is compared on the validation novel with the unigram model, which ignores the context and gives word $m$ its share of the training words; the 1 added to each count gives every word a positive probability, even one absent from the training text, and the estimate plays the part of the class proportions of the discriminant analysis lectures; every model is scored on the same 77,738 words of the validation novel, the fourth word on, and the unigram model's log loss is 5.549
- **note:** the chapter's `### Held-out log loss` unigram display (verbatim, `\hat` written `\widehat`, with its trailing comma) and its three-item list, compressed; the 77,738 and 5.549 are inline R, quoted from the frozen markdown. The title is the chapter's `### Held-out log loss` plus a colon suffix.

## 13. Held-out log loss: unseen pairs

- **tag:** core (1)
- **show:** none, two statements, the second with two sub-statements
- **words:** "Unigram log loss on the validation novel: 5.549"; "Bigram log loss: infinite"; "11.1% of the scored words follow a word they never followed in the training novels"; "$n_{rm} = 0$, $\widehat p(m \mid r) = 0$, $-\log 0 = \infty$"
- **reveal:** one statement per click (4 clicks, `.incremental`)
- **say:** the bigram model's log loss is infinite: 11.1% of the scored words follow a word they never followed in the training novels, so $n_{rm} = 0$, the estimated probability is 0, and $-\log 0$ is infinity; one zero probability on a word that occurred makes the whole log loss infinite, the same failure as the unpenalized networks of the fitting lecture with a probability of exactly 0 or 1
- **note:** the chapter's sentences after the unigram display ("The unigram model's log loss is 5.549. The bigram model's is infinite: 11.1% of the scored words follow a word they never followed in the training novels, so $n_{rm} = 0$, ..."), compressed; the 5.549 and 11.1% are inline R, quoted from the frozen markdown. The fitting-lecture link is in the notes only. The title follows the colon suffix.

## 14. Held-out log loss: perplexity

- **tag:** core (1)
- **show:** equation — the chapter's perplexity display, whole before its two labels
- **words:** "Perplexity $k$ — as uncertain, on average, as a uniform choice among $k$ words"; "Unigram, validation novel: 257, against $M = 2{,}001$ for the uniform choice"
- **reveal:** the display on arrival, then one label per click (2 clicks, `.incremental`)
- **say:** the perplexity of a model on a text is the exponential of its log loss, with the natural logarithm; a model that gives all $M$ words probability $1/M$ has log loss $\log M$ and perplexity $M$, so a perplexity of $k$ means the model is as uncertain as a uniform choice among $k$ words; the unigram model's validation perplexity is 257, against 2,001; perplexity is per token, so it compares models only on the same tokens: `UNK` lumps every rare word into one class, and other tokens would give a different perplexity on the same text
- **note:** the chapter's perplexity display (verbatim, with its trailing comma) and the sentences after it, compressed; the 257 and 2,001 are inline R, quoted from the frozen markdown. The same-tokens caution is in the notes only. The title follows the colon suffix.

## 15. Shrinkage

- **tag:** core (2)
- **show:** equation — the chapter's shrunk estimate $\widehat p_\alpha(m \mid r)$, both forms on one line, whole before its four labels, at 0.75em
- **words:** "$\alpha \ge 0$ — tuning parameter"; "$n_r/(n_r + \alpha)$ — weight on the bigram estimate"; "$\alpha/(n_r + \alpha)$ — weight on the unigram estimate"; "$\alpha = 0$ gives the bigram model; a very large $\alpha$ the unigram model"
- **reveal:** the display on arrival, then one label per click (4 clicks, `.incremental`)
- **say:** the fix shrinks each row of the bigram matrix toward the unigram probabilities, so that, for $\alpha > 0$, the estimate is never 0; $\alpha$ is unrelated to the trees chapters' cost-complexity $\alpha$ and the support vector weights; ridge regression shrinks estimates toward 0, this shrinks them toward the unigram, less for a frequent previous word than for a rare one, because the weight on the bigram estimate grows with $n_r$; $\alpha$ is chosen on the validation novel
- **note:** the chapter's `### Shrinkage` display (verbatim, `\hat` written `\widehat`, with its trailing comma) and its three-item list plus the sentence "For $\alpha > 0$ the estimate is never 0; $\alpha = 0$ gives the bigram model and a very large $\alpha$ the unigram model", compressed; the ridge comparison and the unrelated-$\alpha$ note are in the notes only. The title is the chapter's `### Shrinkage`.

## 16. Shrinkage: plot

- **tag:** core (1.5)
- **show:** figure — `alpha-figure` (the validation log loss of the shrunk bigram over a grid of $\alpha$, on a log scale, the unigram's value dashed, the smallest circled), the figure alone
- **words:** none
- **say:** with $\alpha = 0.25$ many words keep a probability near 0 and the validation log loss is 5.210; the smallest validation log loss, 4.682, is at $\alpha = 128$ (circled), against 5.549 for the unigram, the dashed line
- **note:** the chapter's `alpha-figure`, 6.5 by 3.8 inches, at `height=480` with `fig-align="center"` (see the legibility table); the 0.25, 5.210, 4.682, 128 and 5.549 are inline R, quoted from the frozen markdown. The title follows the "plot" suffix.

## 17. Longer contexts: table

- **tag:** optional (1.5), the fifth to drop
- **show:** table — the chapter's `contexts-figure` (bigram, trigram and 4-gram: previous words, possible contexts, contexts in training, validation words with an unseen context), the frozen pipe table copied verbatim, in an `auto-table` div
- **words:** none
- **say:** a trigram model conditions on the previous two words and a 4-gram model on the previous three, each estimated the same way and shrunk toward the model with one word less; the number of possible contexts grows with the context and the training novels do not; with 563,503 training words the 4-gram model has far more possible contexts than words to estimate them from, and 49.3% of the scored validation words come after three words never seen together in training
- **note:** the chapter's `contexts-figure` output, copied from the frozen markdown as is; the 563,503 and 49.3% are inline R, quoted from the frozen markdown. Nothing core refers to it. The title follows the colon suffix.

## 18. Longer contexts: plot

- **tag:** core (2.5)
- **show:** tabset — `light-figure` and `tuned-figure` (tabs Light shrinkage and Tuned shrinkage: training and validation log loss against the number of previous words in the context), `.fig-tabs`
- **words:** none (the tab titles are the shrinkage settings)
- **say:** a trigram model conditions on the previous two words and a 4-gram model on the previous three, each estimated the same way and shrunk toward the model with one word less; the tabs show the training and validation log loss as the context grows from no previous words to three, with light shrinkage ($\alpha = 1$ at every step) and with $\alpha$ chosen on the validation novel at each step; the context length is a flexibility; with light shrinkage the training log loss falls from 5.71 to 1.12 and the validation log loss is U-shaped, smallest with one previous word (5.06) and 6.27 with three, the held-out curve of the bias-variance tradeoff; with tuned shrinkage ($\alpha$ of 128, 256 and 256) the validation log loss falls to 4.608 with two previous words and barely changes (4.602) with three, while the gap between training and validation widens; **if Longer contexts: table is dropped, say** the closing sentences in the notes
- **note:** the chapter's two tabs (chunks `light-figure` and `tuned-figure`), 6.0 by 4.0 inches at 540 px (16.5 px ticks); the tab titles are the chapter's; the 5.71, 1.12, 5.06, 6.27, 128, 256, 4.608 and 4.602 are inline R, quoted from the frozen markdown. The title follows the "plot" suffix.

## 19. Test results

- **tag:** core (2)
- **show:** table — the chapter's `test-table-figure` (the unigram, bigram, trigram and 4-gram models: $\alpha$, validation and test log loss and perplexity), the frozen pipe table copied verbatim, in an `auto-table` div
- **words:** none
- **say:** the models with $\alpha$ chosen on the validation novel are scored on the test novel once, here; on the 83,611 scored words the previous word cuts the perplexity from 249 to 104, and three previous words only to 97: counts of a context say nothing about a similar context never seen, the limit of counting that the next part replaces with learned features
- **note:** the chapter's `test-table-figure` output, copied from the frozen markdown as is (its `$\alpha$` header and `&mdash;` cell render as in the chapter); the 83,611, 249, 104 and 97 are inline R, quoted from the frozen markdown. The title is the chapter's `### Test results`.

# Embeddings

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** counting treats every word as unrelated to every other; this part describes a word by the words that follow it, then writes the bigram model as a neural network that learns the description, an embedding
- **note:** relies on the chapter's `## Embeddings` heading and the opening paragraph of `### Word vectors`.

## 20. Word vectors

- **tag:** core (2)
- **show:** figure — `pca-figure` (the first two principal component scores of the next-word distributions of the 500 most frequent words, 33 words marked by the part they play in a sentence, some labeled), the figure alone
- **words:** none
- **say:** row $r$ of the bigram matrix describes word $r$ by the words that follow it, and words used alike should have similar rows; the figure takes the rows of the 500 most frequent words, their square roots, and plots their first two principal component scores, the principal components of the earlier lecture; nothing in the computation knows the parts of speech, and the 33 marked words fall in separate regions: the names, the nouns, the determiners, the verbs, the pronouns (in two clusters) and the prepositions apart from `to`; the two components carry 17.0% of the variance of the rows
- **note:** the chapter's `pca-figure`, 6.2 by 4.4 inches, at `height=520` with `fig-align="center"` (see the legibility table); the 500, 33 and 17.0% are inline R, quoted from the frozen markdown. The title is the chapter's `### Word vectors`.

## 21. Network form

- **tag:** core (1.5)
- **show:** none, three statements, then the chapter's count display with two labels
- **words:** "Input — the previous word as $M$ dummy variables, one of them 1"; "Hidden layer — $K$ units, identity activation; its values are the $K$ weights from that word: its **embedding**"; "Output — softmax with $M$ units, the next-word probabilities"; "$K = 50$: $2 \times 50 \times 2{,}001 = 200{,}100$ against $4{,}004{,}001$"; "about $200{,}100$ — weights of the network"; "$4{,}004{,}001$ — cells in the bigram matrix"
- **reveal:** one statement per click (3 clicks, `.incremental`); click 4, the count display with its two labels (one `.fragment` block)
- **say:** a word represented as a learned vector is an embedding; a bigram model written as a neural network learns embeddings directly: since one input is 1 and the rest 0, the hidden layer's values are the $K$ weights from that word; the network is fit by minimizing the log loss and the embedding's length is $K$; with $K = 50$ it has about 200,100 weights against 4,004,001 cells in the bigram matrix; words followed by similar words get similar embeddings, as the principal components give words with similar rows similar scores; a context never seen in training is still made of words with embeddings, so a model built on embeddings can predict from it
- **note:** the chapter's `### Network form` three-item list, near-verbatim, and its inline count (`2 \times 50 \times 2{,}001 = 200{,}100`, `4{,}004{,}001`) shown as a display (Choices (h)); the 50, 2,001, 200,100 and 4,004,001 are inline R, quoted from the frozen markdown. The title is the chapter's `### Network form`.

# Attention

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** embeddings describe single words, and the word to predict can depend on words far back; this part shows the problem, the weighted average that attention takes over the context, its likeness to the kernels of the support vector lectures and the transformer that stacks it
- **note:** relies on the chapter's `## Attention` heading (it has no introductory sentence).

## 22. Long-range context

- **tag:** core (1)
- **show:** none, the chapter's passage as a plain text block (the output of the `passage-again` chunk) and three statements
- **words:** "`he` is word 26 and refers to Sir Walter Elliot, 24 words earlier"; "Bigram model sees: `he`"; "4-gram model sees: `baronetage there he`"
- **reveal:** the text on arrival; one statement per click (3 clicks, `.incremental`)
- **say:** in the passage from *Persuasion*, `he` is word 26 and refers to Sir Walter Elliot, 24 words earlier; the word after `he` depends on who `he` is; the bigram model sees only `he`, and the 4-gram model only `baronetage there he`
- **note:** the output of the chapter's `passage-again` chunk (3 lines), verbatim, in a plain block; the 26, 24, `he` and `baronetage there he` are inline R, quoted from the frozen markdown. The title is the chapter's `### Long-range context`.

## 23. Weighted averages

- **tag:** core (2)
- **show:** equation — the chapter's attention display $A_t$ and $\omega_{ts}$, whole before its four labels, at 0.75em
- **words:** "$x_s$ — embedding, a vector, of the word at position $s$"; "$x_t^\top x_s$ — inner product: how similar two embeddings are"; "$\omega_{ts}$ — weight word $t$ gives word $s$: positive, adding to 1 over $s \le t$"; "$A_t$ — new representation of the word at position $t$, an activation"
- **reveal:** the display on arrival, then one label per click (4 clicks, `.incremental`)
- **say:** attention, introduced in the deep learning lecture, gives each word a new representation, a weighted average of the representations of the words in its context, with weights from a softmax of similarities; the weights are positive and add to 1 over the positions up to $t$; $A_t$ is an activation, as in the deep learning lecture
- **note:** the chapter's `### Weighted averages` display (verbatim, with its trailing comma) and its four-item list, compressed. The title is the chapter's `### Weighted averages`.

## 24. Weighted averages: kernels

- **tag:** core (2)
- **show:** none, four statements, the second with the chapter's radial kernel formula
- **words:** "**KNN** — weight $1/K$ on each of the $K$ nearest responses, 0 on the rest"; "**Radial kernel** $\exp\left[-\gamma\sum_j(x_{ij} - x_{i'j})^2\right]$ — large nearby, nearly 0 far away"; "**Kernel regression** — weights proportional to the radial kernel: a softmax of $-\gamma\sum_j(x_{ij} - x_{i'j})^2$"; "**Attention** — the same normalized weighting, with the inner product as similarity"
- **reveal:** one statement per click (4 clicks, `.incremental`)
- **say:** the course has used this kind of weighted average before: KNN averages the $K$ nearest training responses; the radial kernel of the support vector machines lecture is large for a nearby observation and nearly 0 for a distant one, and kernel regression, not taught in this course, averages the training responses with weights proportional to it, a softmax of minus $\gamma$ times the squared distance; attention is the same normalized weighting, with the inner product as the similarity and the other words of the text in place of the training observations; in a transformer the similarity and the average use three learned linear maps of the embeddings (the query, the key and the value); **if Attention weights is dropped, say** the closing sentences in the notes
- **note:** the chapter's `### Weighted averages` bullets on KNN and the radial kernel and the sentence "Attention is the same normalized weighting ...", cut to four fragments; the radial kernel and the softmax of $-\gamma\sum_j(\cdots)^2$ are copied from the chapter. The query-key-value sentence and the remark that kernel regression is not taught in this course are in the notes only; the list is at 0.9em, as the other bullet-only slides. The title follows the colon suffix.

## 25. Attention weights

- **tag:** optional (2), the fourth to drop
- **show:** code — chunk `attention` (four made-up two-dimensional embeddings, the similarities of `he` with each word, the softmax weights and the new representation) and its two printouts, in one plain block
- **words:** none
- **say:** four words of the passage with made-up two-dimensional embeddings, chosen so that `walter` and `he` are similar; the printout gives the similarity of `he` with each word, the softmax weights and the new representation of `he`; `he` gives weight 0.406 to `walter`, 0.402 to itself and 0.085 to `there`, so 0.81 of its weight goes to `walter` and itself, and its new representation, $(0.666, 0.252)$, is mostly an average of those two embeddings; in a trained model the embeddings and the maps are estimated, so which words attend to which is learned from the text
- **note:** the chapter's `attention` chunk (10 lines with its comments and blank line), verbatim, with its two printouts (the matrix of similarities and weights, then `[1] 0.666 0.252`) in one plain block in the order R printed them; the 0.406, 0.402, 0.085, 0.666 and 0.252 are inline R, quoted from the frozen markdown. Nothing core refers to it. The title is the chapter's `### Attention weights`.

## 26. Transformer

- **tag:** core (1.5)
- **show:** none, five statements
- **words:** "Each layer: attention at every position, several times in parallel (heads)"; "Then a small neural network, the same at every position"; "Each layer's output is the next layer's input"; "A position attends only to itself and the positions before it"; "Last layer: a softmax over the vocabulary, the probabilities of word $t + 1$"
- **reveal:** one statement per click (5 clicks, `.incremental`)
- **say:** a transformer stacks layers, each of which computes attention at every position, several times in parallel with different maps (called heads), and passes each position's result through a small neural network of the kind in the first lecture, the same at every position; in a language model a position attends only to itself and the positions before it, so the model cannot see the word it is predicting; the last layer's representation of position $t$ goes to a softmax over the vocabulary, and all the weights are estimated together by minimizing the log loss with the gradient methods of the fitting lecture
- **note:** the chapter's `### Transformer`, cut to five fragments (the chapter's two-item list and the closing sentences). The title is the chapter's `### Transformer`.

# Training scale

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** a large language model is this model, scaled, and then adapted; this part says how, at a high level
- **note:** relies on the chapter's `## Training scale` heading (it has no introductory sentence).

## 27. Pretraining

- **tag:** core (1)
- **show:** none, three statements
- **words:** "Next-token prediction on a very large collection of text, minimizing the log loss over subword tokens"; "A transformer with many layers and a very large number of weights"; "Data, weights and computation increased together: the held-out log loss has been found to fall steadily"
- **reveal:** one statement per click (3 clicks, `.incremental`)
- **say:** a large language model is first pretrained on a very large collection of text by next-token prediction, minimizing the log loss of this lecture over subword tokens; it is a transformer with many layers and a very large number of weights, fit to text many orders of magnitude longer than the six novels; as with the n-gram models a more flexible model needs more data, so the data, the weights and the computation are increased together, and the held-out log loss has been found to fall steadily as they grow
- **note:** the chapter's `### Pretraining`, cut to three fragments. The title is the chapter's `### Pretraining`.

## 28. Instruction tuning

- **tag:** core (1)
- **show:** none, two statements
- **words:** "**Instruction tuning** — training continues on instructions paired with good responses"; "**Learning from human preferences** — people rank responses, a model is fit to the rankings, and the language model is adjusted toward highly ranked responses"
- **reveal:** one statement per click (2 clicks, `.incremental`)
- **say:** a pretrained model continues text; it does not, by itself, answer a question or follow an instruction; it is then adapted in two common ways: instruction tuning, a kind of fine-tuning, continues training on instructions paired with good responses, with the same log loss on the response tokens; learning from human preferences has people rank several responses to the same prompt, fits a model to predict those rankings, and adjusts the language model toward responses the fitted model ranks highly
- **note:** the chapter's `### Instruction tuning`, cut to two fragments. The title is the chapter's `### Instruction tuning`.

# Limits

- **tag:** transition (0)
- **show:** none (transition slide, title only)
- **say:** each limit of a large language model follows from what it is: a model trained to predict likely text, which can memorize, which must be evaluated on text it has not seen, and whose probabilities need not be calibrated; the small models of this lecture show each one
- **note:** relies on the chapter's `## Limits` heading and the Conclusion's sentence on the limits.

## 29. Plausible text

- **tag:** core (1)
- **show:** none, a lead line, the chapter's 4-gram sample as a plain text block (the output of the `generated-text` chunk) and one labeled term
- **words:** "4-gram model, no shrinkage, sampled as the bigram model was:"; "**Hallucination** — fluent, confident text that is false"
- **reveal:** the lead line and the text on arrival; click 1, the term (one `.fragment` block)
- **say:** a 4-gram model without shrinkage, sampled as the bigram model was, reads better than the bigram's output and joins runs of words copied from the training novels into a text none of them contains; nothing in the log loss rewards a true statement over a likely one; a large language model can likewise produce fluent, confident text that is false, such as a citation to a paper that does not exist, called hallucination; one reason is the objective: a model trained to produce likely text produces false text wherever false text is likely
- **note:** the output of the chapter's `generated-text` chunk (5 lines), verbatim, in a plain block; the lead line is the chapter's own sentence compressed. The title is the chapter's `### Plausible text`.

## 30. Memorization

- **tag:** core (1)
- **show:** none, two statements, the first with two sub-statements
- **words:** "Share of the 8-word runs, in 200 generated words, found word for word in the training novels"; "4-gram model: 18.1%"; "Bigram model: 0.0%"; "4-gram training log loss, light shrinkage: 1.12"
- **reveal:** one statement per click (4 clicks, `.incremental`)
- **say:** of the 8-word runs in 200 words generated by the 4-gram model 18.1% occur word for word in the training novels, against 0.0% for the bigram model; the 4-gram model's low training log loss, 1.12 in the Light shrinkage tab, is memorization, and its samples reproduce stretches of its training text; a large language model can likewise reproduce passages of its training text, including private or copyrighted material
- **note:** the chapter's `### Memorization` numbers, all inline R quoted from the frozen markdown, as short statements (Choices (f)); the 18.1% also appears on Calibration for a different quantity (Chapter detail (3)). The title is the chapter's `### Memorization`.

## 31. Leakage

- **tag:** core (1)
- **show:** none, three statements, the first with two sub-statements
- **words:** "Trigram log loss on *Northanger Abbey*"; "held out: 4.608 (perplexity 100)"; "among the training novels: 3.770 (perplexity 43)"; "Trigram training log loss: 3.799"; "**Contamination** — a benchmark's questions or answers appeared in the pretraining text"
- **reveal:** one statement per click (5 clicks, `.incremental`)
- **say:** refit with *Northanger Abbey* among the training novels, the trigram model's log loss on it is 3.770 (perplexity 43), against 4.608 (perplexity 100) when it was held out, and the leaked number is close to the trigram's training log loss, 3.799; large language models are compared on benchmarks, fixed sets of questions with known answers; when a benchmark's questions or answers appeared in the pretraining text, called contamination, a form of leakage, the benchmark partly measures memorization, and because the pretraining text is very large and often not published, contamination can be hard to rule out
- **note:** the chapter's `### Leakage` numbers, all inline R quoted from the frozen markdown, and its definition of contamination, as short statements (Choices (f)). The title is the chapter's `### Leakage`.

## 32. Calibration

- **tag:** core (2)
- **show:** tabset — `calibration-bigram-figure` and `calibration-trigram-figure` (tabs Tuned bigram and Trigram, light shrinkage: the share of correct top choices against the probability of the top choice, with the dashed line of a calibrated model), `.fig-tabs`
- **words:** none (the tab titles are the models)
- **say:** a model is calibrated if, among the words where its most probable next word has probability about 0.3, the top choice is right about 30% of the time; the tabs group the scored words of the validation novel by that probability and plot the share of correct top choices; points above the dashed line are underconfident, points below it overconfident; the tuned bigram's top choice has probability 0.130 on average and is right 16.0% of the time, so shrinking toward the unigram leaves it underconfident; the lightly shrunk trigram's has 0.244 and is right 18.1% of the time, so overfitting makes it overconfident; a two-word context seen once in training puts about half its probability on the word that followed it there, and the 5,840 words whose top choice has probability between 0.5 and 0.6 are predicted correctly 17.7% of the time; for a large language model too, neither the confidence of its wording nor a stated probability is evidence of correctness until it has been checked against held-out data; **if Training text is dropped, say** the closing sentences in the notes
- **note:** the chapter's two tabs (chunks `calibration-bigram-figure` and `calibration-trigram-figure`), 4.6 by 4.4 inches at 540 px (15.0 px ticks); the tab titles are the chapter's; the 0.130, 16.0%, 0.244, 18.1%, 5,840 and 17.7% are inline R, quoted from the frozen markdown. The title is the chapter's `### Calibration`.

## 33. Training text

- **tag:** optional (1), the third to drop
- **show:** none, one statement with two sub-statements
- **words:** "Words that follow `he` or `she` at least 60 times in the training novels"; "`she` is followed by `felt` 3.4 times as often as `he` is"; "`he` is followed by `replied` 3.8 times as often as `she` is"
- **reveal:** one statement per click (3 clicks, `.incremental`)
- **say:** a model learns the associations in its training text; among the words that follow `he` or `she` at least 60 times in the training novels, `she` is followed by `felt` 3.4 times as often as `he` is, and `he` by `replied` 3.8 times as often as `she` is, facts about novels whose central characters are women that the model reproduces; a large language model reproduces the associations of its training text, including stereotypes about groups of people, and adaptation after pretraining can reduce some of them
- **note:** the chapter's `### Training text` numbers, all inline R quoted from the frozen markdown, as short statements. Nothing core refers to it. The title is the chapter's `### Training text`.

## 34. Responsible use

- **tag:** core (1)
- **show:** none, four statements
- **words:** "Treat the output as a draft to be checked, not as a source"; "Give the model nothing private or confidential"; "Follow course and employer rules; say when and how you used one"; "You are responsible for the work you hand in, and can explain it line by line"
- **reveal:** one statement per click (4 clicks, `.incremental`)
- **say:** for coursework and for work as a data scientist: treat the output as a draft to be checked, not as a source, verifying facts and citations against the sources themselves and running and testing any code; give the model nothing private or confidential, such as data you are not permitted to share; follow each course's and employer's rules about such tools, and say when and how you used one; you, not the tool, are responsible for the work you hand in, which you should be able to explain line by line
- **note:** the chapter's four `### Responsible use` bullets, each compressed to a clause. The title is the chapter's `### Responsible use`.

## 35. Conclusion

- **tag:** core (1)
- **show:** a flat list of six takeaways, in the order of the lecture, no nesting, no example numbers
- **words:** "A language model is a classifier trained by log loss"; "Held-out log loss judges it; shrinkage fixes zero counts"; "Longer contexts are more flexible and overfit"; "Embeddings are features; attention is a kernel-like average"; "A large language model is a pretrained, adapted transformer"; "It predicts likely text, not true text: verify its output"
- **say:** the chapter's `## Conclusion`, in its three paragraphs: a language model as a classifier over a vocabulary trained by minimizing the log loss, evaluated on held-out text by log loss or perplexity, with shrinkage fixing zero counts and longer contexts more flexible; embeddings as learned features and attention as a softmax-weighted average of the kind KNN and kernels use, a transformer stacking such layers, pretrained and then adapted, and the limits that follow from what it is (likely text, not true text; memorization, so held-out evaluation must be truly held out; probabilities not calibrated; the associations of the training text); and the course's path through supervised learning, from linear and logistic regression through classification, resampling, regularization, trees, support vector machines and neural networks, each method a model, a loss to minimize, a flexibility tuned on held-out data and a test the tuning never saw; the final review follows
- **note:** the six items are the chapter's `## Conclusion` paragraphs compressed in its order; each is one line (a seventh line, or a two-line item, pushes the list into the footer at the deck's text size). They do not repeat the agenda item for item and restate no example numbers; the last Conclusion paragraph is in the notes only.

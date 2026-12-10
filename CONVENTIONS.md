# DS 3030 - Notation and Naming Conventions

Specific symbol- and word-level decisions for this course's notes, settled
once here so they don't have to be re-decided (or silently redecided
differently) chapter by chapter. `CLAUDE.md` covers the broader authoring
rules these decisions sit inside; this file is the reference for "which
symbol wins" and "which of two near-synonyms to use."

When a decision below turns out to be wrong for a specific case, fix the case
and this file together — don't quietly drift away from a documented
convention.

## Notation

- **The model matrix is $\mathbf{X}$ (bold). A row of the matrix is lowercase
  $x_i$ or $x_{ij}$, unbolded** — e.g. $x_i = (1, x_{i1}, \ldots, x_{ip})$.
  Bare capital $X$ (or $X_1, \ldots, X_p$, subscripted by *feature* rather
  than observation) is reserved for a scalar explanatory variable or a
  generic random variable, and students taking this course are
  simultaneously seeing that use of $X$ in their first statistical theory
  course. Lowercase for the row is deliberate, not arbitrary: a row of
  $\mathbf{X}$ is conditioned on throughout — every assumption and every
  derivation in this book treats $x_i$ as a known, fixed value, never as a
  random variable — and lowercase is the standard way to write a fixed value
  of a random variable. (This reverses an earlier version of this
  convention, which documented capital $X_i$/$X_{ij}$ for the row; that
  version was never applied consistently, and lowercase is the better
  choice for the reason above, not merely the more common one in practice.)
  The generative-classifier chapters are the one exception, where the
  features are random; see the independence bullet below.
- **Nested delimiters cycle `()`, then `[]`, then `{}`, then back to `()`**
  for a fourth level, innermost first. A single, non-nested delimiter
  defaults to `()`. Two levels are `[(\cdot)]`; three are `{[(\cdot)]}`.
  Never repeat the same bracket at two nested levels, and never use a level's
  bracket out of cycle order. Example: $E[(Y - \hat f(X))^2]$, not
  $E\{[Y-\hat f(X)]^2\}$ and not $E(Y-\hat f(X))^2$. This governs any nested
  mathematical expression, including a function's argument such as
  $\exp\left[-\tfrac{1}{2}\left(x-\mu\right)^2/\sigma^2\right]$.
  **The one exception is the expectation-type operators $E[\cdot]$,
  $Var[\cdot]$, $Cov[\cdot]$, and $Bias[\cdot]$: their own brackets are
  always square, at any depth, so $Var[E[Y \mid X]]$ is correct as written.**
  Groupings inside one of these brackets still follow the cycle from $()$
  (so $E[(Y - \hat f(X))^2]$), and a grouping that contains one, which must
  sit outside the $[\cdot]$ it holds, takes $\{\cdot\}$:
  $\left\{E[Y_i \mid x_i]\right\}^2$.
- **Every model statement writes its independence assumptions in the
  notation**, not only in words. Observations are indexed $i = 1, \ldots, n$
  and independence over them is shown with $\stackrel{ind}{\sim}$, e.g.
  $Y_i \mid x_i \stackrel{ind}{\sim} \text{Bernoulli}\left[p(x_i)\right]$, or
  for a generative classifier
  $Y_i \stackrel{ind}{\sim} \text{Categorical}\left(\pi_1, \ldots, \pi_K\right)$,
  $X_i \mid Y_i = k \stackrel{ind}{\sim} N_p\left(\mu_k, \Sigma\right)$. Where
  features are also assumed independent, the index runs over them too: naive
  Bayes writes $X_{ij} \mid Y_i = k \stackrel{ind}{\sim} f_{kj}$ over $i$ and
  $j$, and the prose after the display says which index carries which
  assumption. The book uses $\stackrel{ind}{\sim}$ only, never
  $\stackrel{iid}{\sim}$; identical distribution is visible from parameters
  that do not depend on $i$. A bare $\sim$ is for a distribution that is not
  a model for the observations, such as a derived one
  (the difference $D$ of two independent normal variables with means $\mu_2$
  and $\mu_1$ and common variance $\sigma^2$,
  $D \sim N\left(\mu_2 - \mu_1, 2\sigma^2\right)$). In the
  generative-classifier chapters (`04-classification/50-lda.qmd` and
  `60-qda-naive-bayes.qmd`) the features of observation $i$ are random and
  written capital, $X_i$ or $X_{ij}$, with observed values $x_i$ and
  $x_{ij}$: the lowercase-for-fixed-values reasoning of the model-matrix
  convention above, applied to a model that does not condition on the
  features. There $x_i = (x_{i1}, \ldots, x_{ip})^\top$ is the observed
  $p$-vector of features, a column without the leading $1$ (it is the
  argument of a multivariate density), not a row of $\mathbf{X}$.
- **The indicator function is $\mathrm{I}(\cdot)$**, upright, never plain
  italic $I(\cdot)$ — it names a function, not a variable.
- **"Reference," not "baseline,"** for the category or bin a set of dummy
  variables or step-function indicators is measured against — one word for
  both the categorical-factor case and the binned-quantitative-feature case.
- **"Explanatory variable" and "feature" are not interchangeable.** An
  explanatory variable is a raw column recorded in the data. A feature is the
  value of a basis function $h_j$ applied to one or more explanatory
  variables — the column that actually enters the model as $h_j(X)$. They
  coincide only when $h_j$ is the identity on a single explanatory variable,
  which is every model before `03-regression/30-feature-engineering.qmd`
  introduces basis functions: a polynomial term $h_j(X) = X_1^2$ is a feature
  built from one explanatory variable, and an interaction term
  $h_j(X) = X_1 X_2$ is a feature built from two. Use "explanatory variable"
  for the raw recorded quantity and "feature" for whatever actually enters
  the model, rather than treating either as a general-purpose synonym for
  the other.
- **$K$ is the number of classes**, with classes indexed $k = 1, \ldots, K$,
  matching ISLR2. This applies from `04-classification/50-lda.qmd` onward,
  including `55-classifier-evaluation.qmd` and `60-qda-naive-bayes.qmd`.
  $C$ is not used for class count going forward:
  `55-classifier-evaluation.qmd` (split out of `50-lda.qmd`) uses $c$ for an
  ROC cutoff and $c_{FN}$/$c_{FP}$ for misclassification costs, so $C$ would
  collide. The earlier chapters `02-learning/30-classification.qmd`
  and `04-classification/10-logistic-regression.qmd` write $C$ (and index
  classes by $c$); that predates this decision and is not being retroactively
  renamed, and `50-lda.qmd` says so in a bridging sentence where $K$ is
  introduced.
- **$K$ is also the number of neighbors in KNN**, again matching ISLR2
  (`03-regression/40-flexibility.qmd` onward). The two meanings are
  contextual. A passage that uses KNN alongside a class count (e.g. KNN
  classification compared with the generative classifiers) must make clear
  which $K$ is meant rather than introduce a new symbol for either. In the
  clustering chapters (`12-unsupervised/`) $K$ is the number of clusters;
  see the clustering bullet below.
- **$D$ is an indicator (dummy) variable**, e.g.
  $D = \mathrm{I}(\texttt{student} = \texttt{Yes})$ in the `Default`
  examples. A diagonal covariance matrix (Gaussian naive Bayes, in
  `04-classification/60-qda-naive-bayes.qmd`) is therefore written
  $\Lambda_k = \text{diag}(\sigma_{k1}^2, \ldots, \sigma_{kp}^2)$, not $D_k$.
  $D$ is also, contextually, the **residual deviance** of a fitted model
  (`04-classification/20-multiple-logistic-regression.qmd`, where
  $G^2 = D_r - D_f$, and `04-classification/70-generalized-linear-models.qmd`).
  The two meanings do not appear in the same passage; a chapter that uses $D$
  for the deviance says so in one sentence where it first appears.
- **Generalized linear models write $\mu_i = E[Y_i \mid x_i]$ for the mean,
  $\eta_i = x_i\beta$ for the linear predictor, and $g$ for the link**, with
  $g(\mu_i) = \eta_i$ (`04-classification/70-generalized-linear-models.qmd`
  onward). This departs from ISLR2 in two places, each noted in a bridging
  sentence in that chapter: ISLR2 writes $\eta$ for the link function itself,
  but these notes already used $\eta$ for the linear predictor in the
  logistic regression chapters; and ISLR2 writes $\lambda$ for the Poisson
  mean, where these notes use the general GLM symbol $\mu_i$. The variance is
  written $Var[Y_i \mid x_i] = \phi\, V(\mu_i)$, with $V$ the variance
  function and $\phi$ the dispersion parameter. The observation-indexed mean
  $\mu_i$ is distinct from the class mean $\mu_k$ of the discriminant
  analysis chapters; the GLM chapter says so where $\mu_i$ is defined. In
  the GLM chapter the logistic-regression probability is written $\mu_i$
  (identified once with the earlier $p(x_i)$), which avoids a new bare-$p$
  probability.
- **"Rate ratio"** names $e^{\beta_j}$ in Poisson regression: the factor by
  which the mean count is multiplied per one-unit increase in feature $j$,
  the analogue of the odds ratio.
- **In the resampling chapters (`05-resampling/`), the number of folds is
  lowercase $k$**, matching "$k$-fold" and $\text{CV}_{(k)}$, with the folds
  indexed $\ell$. It is unrelated to $K$ (neighbors or classes) and indexes
  no class; each chapter says so where $k$ first appears. Polynomial degree is
  $d$. The number of bootstrap samples is $B$, a bootstrap replicate of a
  statistic $\hat\theta$ is $\hat\theta^{*b}$, and the bootstrap standard
  error is $\text{SE}_B$. $\theta$ is the quantity whose standard error is
  wanted (not the Bernoulli parameter $\theta_{kj}$ of
  `04-classification/60-qda-naive-bayes.qmd`; the passages are far apart).
- **In the model selection chapters (`06-regularization/`), $d$ is the number
  of features in a model**, $\mathcal{M}_d$ is the best model of size $d$
  ($\mathcal{M}_0$ the null model), $p$ is the number of candidate features,
  and $\text{CV}_{(k)}(d)$ is the $k$-fold cross-validation estimate for
  size $d$. $d$ is also the polynomial degree in the resampling chapters; the
  meanings coincide for a polynomial, which has $d$ features, and
  `06-regularization/10-subset-selection.qmd` says so where it first uses $d$.
  The $p$ in $C_p$ is Mallows' historical subscript, not the feature count.
- **In the ridge chapter (`06-regularization/20-ridge-regression.qmd`),
  $\lambda$ is the tuning parameter**, $\tilde x_{ij}$ the standardized
  features (divisor $n$), and $\beta_0$, $\beta_j$ the coefficients on the
  standardized scale ($\beta_j$ equals $s_j$ times the original-scale
  coefficient); the chapter says which scale is meant wherever it matters. The
  number of repeated training samples is $M$ (indexed $m$), never $R$, which
  would collide with $R^2$ and $B$ is reserved for bootstrap samples. The
  test orders at which the repeated-sample predictions are made are the set
  $\mathcal{T}$ (for test; the course names no separate "evaluation" role),
  and the samples are drawn from "the remaining test orders."
- **In the lasso chapter (`06-regularization/30-lasso.qmd`)**, the penalty is
  $\lambda\sum_j|\beta_j|$ with $\hat\beta^L_{\lambda j}$ the lasso and
  $\hat\beta^R_{\lambda j}$ the ridge estimate, $\lambda_{\max}$ the smallest
  $\lambda$ giving the null model, $(u)_+ = \max(u, 0)$, and $s$ the budget of
  the constrained form (as in the textbook; unrelated to $s_j$ and $s_y$, the
  standard deviations of a feature and of the response). The lasso chapter
  reuses the ridge chapter's seed, split and notation.
- **In the principal components chapter
  (`06-regularization/40-principal-components.qmd`)**, $M$ is the number of
  components kept (as in the textbook; it is the number of repeated training
  samples in the ridge and lasso chapters), $\phi_{jm}$ the loadings and
  $z_{im}$ the scores (the symbol $\phi$ is the dispersion parameter in the
  generalized linear models chapter), $v_m$ the variance of the $m$th component
  (never $\lambda$, the ridge and lasso tuning parameter), and $\mathbf{R}$ the
  correlation matrix, a matrix unrelated to the coefficient of determination
  $R^2$.
- **In the PCR and PLS chapter (`06-regularization/50-pcr-and-pls.qmd`)**,
  $n$ is the training sample size (not the count of retained diamonds, as in
  the principal components chapter), $M$ the number of components or
  directions kept, $\theta_0, \theta_1, \ldots, \theta_M$ the coefficients
  of the regression on the scores ($\theta$ is also the bootstrap estimand
  and the naive Bayes Bernoulli parameter; the passages are far apart),
  $\boldsymbol{\Phi}_M$ the $p \times M$ matrix of the first $M$ loading
  vectors, $\mathbf{Z}_M$ the $n \times M$ matrix of scores, and
  $\hat\beta = \boldsymbol{\Phi}_M\hat\theta$ the standardized-scale
  estimate (of PCR, or of PLS in its section); the least squares estimate on
  the standardized scale is $\hat\beta^{\text{LS}}$, by analogy with the
  lasso chapter's $\hat\beta^L$ and $\hat\beta^R$. The PLS directions are $\phi^{\text{PLS}}_m$ (unit length) with
  scores $z^{\text{PLS}}_{im}$, so the unsuperscripted $\phi_m$ and $z_{im}$
  stay the principal components'; $g_j$ is the simple regression estimate
  (equal to the sample covariance) of the response on standardized feature
  $j$, $\tilde{\mathbf{X}}^{(m)}$ the $n \times p$ matrix of residual features
  used for direction $m$, with column $j$ written
  $\tilde{\mathbf{x}}^{(m)}_{\cdot j}$; the $n$-vector of feature $j$ (column $j$
  of $\tilde{\mathbf{X}}$) is $\tilde{\mathbf{x}}_{\cdot j}$, bold with a dot
  for the row index, so it cannot be mistaken for the unbolded row
  $\tilde x_i$ of one observation, and $r_m$ the $p$-vector with
  $z^{\text{PLS}}_m = \tilde{\mathbf{X}}r_m$.
  For a unit vector $a$, $R_a^2$, $s_a^2$, and $s_y^2$ are the squared sample
  correlation of its scores with the response, the sample variance of its
  scores, and the sample variance of the response (divisor $n$); sample
  quantities are named this way rather than with $Var[\cdot]$, which is
  reserved for expectation-type variances.
  $\text{CV}_{(k)}(M)$ is the $k$-fold cross-validation estimate for $M$
  components, and the ridge shrinkage factor on component $m$ is
  $v_m/(v_m + \lambda/n)$, with $\lambda$ the ridge chapter's.
- **In the high-dimensions chapter
  (`06-regularization/60-high-dimensions.qmd`)**, an observation is a
  **meat** (one sample of chopped meat, named after the data set), so
  "sample" always means a set of observations ("a training sample of 50
  meats", "the test meats"), never one observation, as the ridge and lasso
  chapters say "orders". $n$ is the training sample size and $p$ the number
  of candidate features, the 100 absorbance
  **channels** of `modeldata::meats`; a channel's absorbance is an
  explanatory variable, entering least squares unchanged and the other
  methods standardized as $\tilde x_{ij}$. $d$ is the number of features in
  a least squares model, the subset selection chapter's meaning, here the
  first $d$ channels of a random ordering (the **channel sweep**) rather than
  the best subset of size $d$. $\lambda$, $M$, $\hat\beta^R_\lambda$,
  $\hat\beta^L_\lambda$, $v_m$, and $\tilde{\mathbf{x}}_{\cdot j}$ keep their meanings from the ridge,
  lasso, and PCR and PLS chapters. The subgradient conditions
  $\tilde{\mathbf{x}}_{\cdot j}^\top r = (\lambda/2)\,\text{sign}(\hat\beta^L_{\lambda j})$
  or $|\tilde{\mathbf{x}}_{\cdot j}^\top r| \le \lambda/2$ are called the
  **lasso conditions** (not "KKT conditions"), with $r$ the $n$-vector of
  lasso residuals (unrelated to the PLS vectors $r_m$ of the previous
  chapter, which always carry a subscript).
- **In the method comparison chapter
  (`06-regularization/70-method-comparison.qmd`)**, an observation is a
  **home**, as in `05-resampling/15-cv-in-practice.qmd`, and "sample" always
  means a set of homes ("a training sample of 200 homes", "the test
  homes"). The response is the natural log of `Sale_Price`, the log of the
  other Chapter 6 lectures (the cross-validation in practice lecture used
  $\log_{10}$; the chapter says so). $n$ is the training sample size and $p$
  the number of candidate features left by the chapter's three rules (rare
  levels merged into the reference, dummy variables, constant or collinear
  columns dropped); the rules use the training sample's explanatory
  variables, so $p$ changes from one repeated training sample to the next.
  The **reference** level of each categorical variable is its most common
  level among the training homes. $d$ (forward stepwise size), $\lambda$
  (ridge and lasso, each on its own lecture's scale, so the two are not
  compared), and $M$ (PCR components and PLS directions) keep their earlier
  meanings. Because $M$ is the number of directions here, the number of
  repeated training samples gets no symbol in this chapter and is written as
  a number. The repeated samples are drawn from "the remaining test homes",
  and every prediction is made at "the test homes at which every prediction
  is made", mirroring the ridge and lasso chapters' test orders.
- **In the decision trees chapter (`08-trees/10-decision-trees.qmd`)**,
  the $L$ regions (leaves) are $R_1, \ldots, R_L$ and are indexed by
  $\ell$, the lower-case letter of the count $L$, not by the textbook's $j$
  or $m$: $j$ indexes the explanatory variable a split uses, and $m$ is the
  number of explanatory variables tried at each split of a random forest. A
  split of region $R$ at cut point $s$ makes
  $R_1(j, s) = \{X \in R \mid X_j < s\}$ and
  $R_2(j, s) = \{X \in R \mid X_j \ge s\}$. $x$ (unsubscripted) is a value
  of $X = (X_1, \ldots, X_p)$, and $x_i = (x_{i1}, \ldots, x_{ip})$ the values
  of observation $i$, so a single subscript on $x$ always means an
  observation. A tree splits on explanatory variables as recorded, so there
  each feature is an explanatory variable. $\hat y_{R_\ell}$ is the mean
  training response in $R_\ell$; $n_1, n_2$ and $\bar y_1, \bar y_2$ are the
  sizes and means of the two regions of a split, and $n_R = n_1 + n_2$ the
  size of the region being split ($n$, the training sample size, only at the
  root). $T_0$ is the full tree, $T$ a subtree,
  $|T|$ its number of leaves (the $L$ of that subtree, so a sum over its
  leaves runs $\ell = 1, \ldots, |T|$), $\alpha$ the cost-complexity tuning
  parameter,
  and $C_\alpha(T)$ the criterion; `rpart()`'s `cp` is $\alpha$ divided by
  the RSS of the root. For classes, $K$ is the number of classes,
  $\hat p_{\ell k}$ the proportion of class $k$ in $R_\ell$, $n_\ell$ the
  number of training observations in $R_\ell$, and the impurities are $E_\ell$
  (classification error rate), $G_\ell$ (Gini index) and $D_\ell$ (entropy,
  natural log); $\ell$ also indexes the folds of cross-validation in the
  Cross-validation and Boosting lectures, where no region is indexed; $Q$
  stands for any one of the three, with $Q_1, Q_2$ its values in the two
  regions of a split (not $I$, which would read as the indicator
  $\mathrm{I}(\cdot)$). $D$ is
  thus a third contextual meaning, after the indicator and the residual
  deviance; the chapter never uses $D$ for either of those, and calls the
  `deviance` column of `rpart()`'s printout the node's RSS. The concrete
  observation is a **specimen** (one cylinder of one mix crushed at one
  age), with "training specimens" and "test specimens"; a penguin is a
  **penguin**. The **full tree** is the tree grown with `cp = 0`,
  `minsplit = 2`, `minbucket = 1`; the **default tree** is `rpart()` with its
  default stopping rules; the **pruned tree** is the full tree pruned at the
  `cp` with the smallest cross-validation estimate. A **halving** splits the
  training specimens at random into two halves.
- **In the bagging and random forests chapter
  (`08-trees/20-bagging-and-random-forests.qmd`)**, $B$ is the number of
  bootstrap samples, and so of trees, indexed $b$. The chapter defines $B$
  and the bootstrap sample itself, consistently with the bootstrap chapter's
  use, without relying on that chapter, which was not taught in Fall 2026
  and is linked as optional. $\hat f^{*b}(x)$ is the prediction of the tree
  fit to bootstrap sample $b$, the star marking a quantity computed from a
  bootstrap sample (as $\hat\theta^{*b}$ does in the bootstrap chapter), and
  $\hat f_{\text{bag}}(x)$ their average. $\sigma^2$ and $\rho$ in the variance of an average,
  $\rho\sigma^2 + \left(1 - \rho\right)\sigma^2/B$, are the variance of
  one tree's prediction at $x$ and the correlation between two trees'
  predictions, not the error variance; the chapter says so where they are
  defined. $m$ is the number of explanatory variables tried at each split of
  a random forest, as in the textbook. A random forest is defined by three
  named ingredients: bootstrap samples (one per tree), averaging, and
  random variable inclusion (the split restriction); bagged trees have the
  first two. "Least squares" in a comparison of test errors says what the
  model contained: "main effects" for each explanatory variable entering
  linearly, with no interactions or polynomial terms. $\mathcal{O}_i$ is the set of bootstrap samples that leave out
  observation $i$ (out of bag), with $\hat f_{\text{OOB}}(x_i)$ the
  out-of-bag prediction. The observation words are those of the decision
  trees chapter (specimen, penguin, halving), and its training and test
  splits are reused exactly. $k$ counts the first $k$ trees of a bagged
  fit or forest, $k = 1, \ldots, B$, in the curves of error against the
  number of trees; it is unrelated to the number of folds $k$ of the
  resampling chapters, and the two do not appear in the same passage.
  Estimates of $\rho$ and $\sigma^2$ from the data carry hats,
  $\hat\rho$ and $\hat\sigma^2$.
- **In the boosting chapter (`08-trees/30-boosting.qmd`)**, $B$ is the number
  of trees, indexed $b$, as in the bagging chapter. The **shrinkage** (learning
  rate) is $\nu$, $0 < \nu \le 1$, not the textbook's $\lambda$, which is the
  ridge and lasso tuning parameter here. Tree size is the **depth** $\delta$,
  the largest number of splits on a path from the root to a leaf (`rpart()`'s
  `maxdepth`, `xgboost`'s `max_depth`; a **stump** has $\delta = 1$), not the textbook's number of
  splits $d$, which is the number of features in the subset selection
  chapters; a tree of depth $\delta$ has at most $2^\delta$ leaves. It can
  split on more than $\delta$ explanatory variables in all, but each leaf is
  reached through at most $\delta$ splits, so a boosted model of such trees
  is a sum of terms that each involve at most $\delta$ explanatory variables.
  Bare $\delta$ is unrelated to the discriminant functions $\delta_k(x)$ of
  the discriminant analysis chapters and to the interaction estimates
  $\delta_j$ of `04-classification/30-flexible-logistic-regression.qmd`,
  which always carry a subscript; the chapter says so.
  $\hat f^b$ is the $b$th tree (superscript, no star: it is not fit to a
  bootstrap sample, unlike $\hat f^{*b}$), $\hat f_b$ the boosted model after
  $b$ trees, $\hat f_b = \hat f_{b-1} + \nu\hat f^b$ with $\hat f_0 = 0$ (the loop;
  `xgboost` starts from the mean response, `base_score`), and
  $r_i = y_i - \hat f_b(x_i)$ the current residual (not the lasso residual
  vector $r$, which carries no subscript). $a_j(x)$ is the sum of the
  shrunken stumps that split on $X_j$, a function of $x$ only through the
  value of $X_j$, so a model of stumps is $\sum_j a_j(x)$. It is written
  $a_j(x)$, not $g_j(x_j)$, because $g_j$ is the PLS simple regression
  estimate and the naive Bayes log density ratio, and a single subscript on
  $x$ means an observation. The `xgboost` arguments are mapped to these
  symbols, never the other way round: `learning_rate` (alias `eta`) is
  $\nu$, `max_depth` is $\delta$, `nrounds` is $B$. `xgboost`'s leaf
  penalty is written as code, `lambda` (or $\texttt{lambda}$ inside math),
  never as $\lambda$, which stays the ridge and lasso tuning parameter. The
  number a leaf predicts is a **leaf prediction**, never a "leaf value"
  (in prose, headings, chunk comments and symbol lists); in `xgboost` a
  leaf's prediction, before the shrinkage, is
  $\sum_{i \in \text{leaf}} r_i/(n_{\text{leaf}} + \texttt{lambda})$,
  and `lambda` shrinks leaf predictions toward 0. A split's **gain** (the
  word `xgboost` uses for its decrease in RSS) is written with $S_1, S_2$,
  the residual sums of its two parts, $S = S_1 + S_2$, and the Decision
  Trees chapter's $n_1, n_2$. $B$, $\nu$ and $\delta$ are the chapter's
  tuning parameters: $\nu$ and $\delta$ are fixed in advance, $B$ is
  chosen by cross-validation, and the test-MSE curves are illustrations
  that choose nothing. The comparison table's column "CV/OOB MSE" is each
  fit's own estimate of its test MSE from the training specimens: the
  pruned tree's `rpart()` `xerror` at the chosen cp times the root node's
  MSE (`xerror` is relative to the root node's RSS), the OOB MSE of the
  bagging and random forest fits, and boosting's $\text{CV}_{(10)}(B)$ at
  the chosen $B$; a fit without one gets an en dash.
  Variable importance is the decrease in RSS summed over the trees,
  reported as `xgb.importance()`'s `Gain` share. Cross-validation uses
  $\text{CV}_{(10)}(B)$, folds $\mathcal{F}_\ell$ of size $n_\ell$,
  $\text{MSE}_\ell(B)$ the MSE on fold $\ell$, and $\hat f_B^{(-\ell)}$ as
  in the resampling chapters; the fold RMSE is $\text{RMSE}_\ell(B)$,
  defined in words as the root mean squared error on fold $\ell$ (no
  `\sqrt` in its display or symbol list); `xgb.cv()`'s `test_rmse_mean` and
  `test_rmse_std` are written $\overline{\text{RMSE}}(B)$ and
  $s_{\text{RMSE}}(B)$ (divisor 9), with
  $\text{CV}_{(10)}(B) = \tfrac{1}{10}\sum_\ell \text{RMSE}_\ell(B)^2 = \overline{\text{RMSE}}(B)^2 + \tfrac{9}{10}s_{\text{RMSE}}(B)^2$,
  which holds only for equal folds;
  $B_{\max}$ is the length of the run whose first $B$ trees give the model of
  $B$ trees. The curves of error against the number of trees use $b$ (the
  bagging chapter's $k$ would collide with the number of folds in the same
  chapter). The observation words and split are those of the decision trees
  chapter (specimen, training specimens, test specimens), reproduced by
  repeating that chapter's random draws after its seed, 20261031 (set in the
  split chunk); this chapter's seed, 20261101, is set right after those
  draws rather than in the `packages` chunk, where it would be overwritten
  before any draw.
- **In the support vector machine chapters (`09-svm/`, from
  `10-maximal-margin-classifier.qmd` on)**, the two classes are coded
  $y_i \in \{-1, 1\}$, a coding for the geometry (the sign says which side of
  the hyperplane observation $i$ belongs on), never a response for
  regression; the chapter says so where it is introduced. The class coded 1
  is named in each chapter (`heik` for the flea beetles, the second factor
  level). Classes are not indexed by $k$ there, and $K$ is not needed for two
  classes. A hyperplane is $\beta_0 + \beta_1 X_1 + \cdots + \beta_p X_p = 0$,
  with $X = (X_1, \ldots, X_p)^\top$ a point, $x$ a value of it,
  $x_i = (x_{i1}, \ldots, x_{ip})^\top$ observation $i$ (a column without a
  leading 1, as in the decision trees chapter), and $x^*$ a new observation.
  In the coordinate form $f(x) = \beta_0 + \beta_1 x_1 + \cdots + \beta_p x_p$
  (and $x^*_j$), a single subscript $j$ on a generic point $x$ names its
  $j$th coordinate, an exception to the decision trees rule that a single
  subscript on $x$ names an observation; the chapter says so where $f(x)$ is
  defined, and an observation's coordinates are always double-subscripted,
  $x_{ij}$.
  The **normal vector** is $\beta = (\beta_1, \ldots, \beta_p)^\top$, without
  $\beta_0$, with length $\|\beta\| = (\sum_j \beta_j^2)^{1/2}$, and
  $f(x) = \beta_0 + \beta^\top x$, $\hat f$ the fitted version; the signed
  distance is $f(x)/\|\beta\|$. $M$ is the **margin**, as in the textbook
  (it is the number of repeated training samples in the ridge and lasso
  chapters and the number of components in Chapter 6's dimension reduction
  chapters; the passages are far apart), $\hat M$ its estimate.
  $\Delta(\beta)$ is the **gap** between the classes along a unit $\beta$,
  $\min_{y_i = 1}\beta^\top x_i - \max_{y_i = -1}\beta^\top x_i$ (not
  $g$, which is the link and the PLS estimate). With $p = 2$, $\theta$ is the
  angle of a unit normal vector, $\beta = (\cos\theta, \sin\theta)^\top$, in
  degrees (unrelated to the bootstrap estimand $\theta$). $w_0 = \beta_0/M$
  and $w = \beta/M$ are the rescaled intercept and normal vector of the form
  `e1071::svm()` solves (minimize $\|w\|$ subject to
  $y_i(w_0 + w^\top x_i) \ge 1$), so $\hat\beta = \hat w/\|\hat w\|$,
  $\hat\beta_0 = \hat w_0/\|\hat w\|$, $\hat M = 1/\|\hat w\|$; the fitted
  object stores, in its own sign, $\sum$ `coefs` $\times$ `SV` $= \pm\hat w$
  and `rho` $= \mp\hat w_0$, a sign that makes `svm()`'s decision values
  positive for the class of the first training observation
  (`fit$levels[fit$labels[1]]`), not necessarily the first factor level;
  the chapter fixes $\hat w$ to the class coded $+1$, decides the flip from
  the fit, and checks it against `predict(..., decision.values = TRUE)`. **`e1071`'s `cost` is
  written as code, `cost`, never as $C$.** It is a penalty on margin
  violations, so a large `cost` is a small violation budget; ISLR2's $C$ in
  the support vector classifier is that budget, which works the other way.
  $C$ is free for the budget there, since the class count has been $K$ from
  the LDA chapter on; the support vector classifier chapter uses $C$ as
  ISLR2 does and says, in one sentence, that `cost` is not $C$. The maximal
  margin classifier is fit as `svm(kernel = "linear", cost = 1e5,
  scale = FALSE, tolerance = 1e-8)`: a very large `cost` gives the
  hard-margin fit on separable data, `scale = FALSE` when the features share
  units, and the tighter `tolerance` makes the estimates accurate to six
  decimal places. The observation is a **beetle** (`Sleuth3::ex1613`, flea
  beetles `conc` and `heik`, measurements `Jnt1` and `Jnt2` in
  micrometers). Words: **separating hyperplane**, **separable**, **maximal
  margin hyperplane**, **maximal margin classifier**, **support vectors**
  (observations with $y_i\hat f(x_i) = \hat M$, on the margin), and
  **margins** (plural) for the two dashed lines $\hat f(x) = \pm\hat M$.
  "Optimal separating hyperplane" is not used as a synonym.
- **In the support vector classifier chapter
  (`09-svm/20-support-vector-classifier.qmd`)**, the slack variables are
  $\epsilon_i$, as in the textbook (not the regression error term
  $\epsilon$; the chapter says so), and $C$ is the **budget**,
  $\sum_i\epsilon_i \le C$. The rescaled (penalty) form that `svm()` solves
  uses the same $\epsilon_i$, not `libsvm`'s $\xi_i$ (mentioned once):
  minimize $\tfrac12\|w\|^2 + \texttt{cost}\sum_i\epsilon_i$ subject to
  $y_i(w_0 + w^\top x_i) \ge 1 - \epsilon_i$. `cost` is always code
  ($\texttt{cost}$ inside math), never $C$; a larger `cost` is a smaller
  budget, and the budget a fit uses is written $\sum_i\hat\epsilon_i$. The
  three kinds of training observation are **on or outside the margin**
  ($\epsilon_i = 0$), **inside the margin** ($0 < \epsilon_i \le 1$), and
  **wrong side** (of the hyperplane, $\epsilon_i > 1$). **Support vectors**
  are now the observations with $y_i\hat f(x_i) \le \hat M$. Features are
  standardized, $\tilde x_{ij} = (x_{ij} - \bar x_j)/s_j$ with the training
  means and standard deviations (divisor $n - 1$, as `sd()` and
  `svm(scale = TRUE)` compute; the ridge chapter's $\tilde x_{ij}$ uses
  divisor $n$), so $\hat\beta$, $\hat f$ and $\hat M$ are in standard
  deviations; figures in kilograms and grams are drawn with
  `coord_fixed(ratio = s_Hwt / s_Bwt)` so that one standard deviation of
  each measurement has the same length. Heart weight is $x_1$, on the
  horizontal axis, and body weight $x_2$, on the vertical axis, so the
  formula is `Sex ~ Hwt + Bwt`, the first component of $\hat\beta$ is heart
  weight's, and a fitted hyperplane is a nearly horizontal line (the data
  are 5.8 standard deviations wide and 4.4 tall, a landscape figure rather
  than the portrait one that body weight on the horizontal axis gave). Fits are `svm(kernel = "linear",
  cost = ..., tolerance = 1e-8)` with the default `scale = TRUE`; `tune()`
  keeps the default `tolerance` (the tighter one hits the solver's iteration
  limit on some folds). `svm()`'s decision values are positive for the class
  of its first training observation (`fit$levels[fit$labels[1]]`), not
  necessarily the first factor level, so the sign flip is decided from the
  fit. Cross-validation is `e1071::tune()` with its default 10 folds:
  $\text{CV}_{(10)}(\texttt{cost}) = \tfrac{1}{10}\sum_\ell \text{Err}_\ell$,
  the equal-weight mean of the fold error rates (the chapter notes that
  this differs slightly from the resampling chapters' size-weighted mean);
  `tune()`'s `performances$error` is that estimate (misclassification rate
  by default), `dispersion` the standard deviation of the fold error rates,
  `best.parameters` the `cost` with the smallest `error`, and `best.model`
  the refit to all training observations. The comparison section fits
  logistic regression (main effects; with the `Hwt`:`Bwt` interaction; with
  both squares and the interaction), LDA, QDA and `randomForest()` with its
  defaults to the same training cats, and compares their 10-fold CV and test
  error rates, the same folds (a seed set in the chunk) for every classifier
  and the support vector classifier refit at its chosen `cost`, plus **log
  loss** (two words, as in the classification lecture;
  $-\tfrac1n\sum_i\log\hat p_i$ with $\hat p_i$ the probability given the
  observed sex) for the classifiers that give a probability; the support
  vector classifier gets "&mdash;" because it has none. The results are one
  table, the CV columns (error rate, then log loss) before the test columns,
  as in the trees chapters' tables of CV/OOB then test values.
  The observation is a **cat**
  (`MASS::cats`, `Sex` `F`/`M` with `M` coded $y = 1$, `Hwt` in g, `Bwt`
  in kg), with "training cats" and "test cats" (96 and 48, a simple random
  split drawn after the seed 20261114 in the `packages` chunk); the test
  confusion matrix takes `M` as the positive class. The **support vector
  form** (its own subsection under Support vectors) writes
  $\hat w = \sum_{i \in \mathcal{S}}\hat\alpha_i\tilde x_i$ and
  $\hat f(x) = \left(\hat w_0 + \sum_{i \in \mathcal{S}}\hat\alpha_i
  \langle\tilde x, \tilde x_i\rangle\right)/\|\hat w\|$, with
  $\mathcal{S}$ the set of support vectors, $\hat\alpha_i$ the weight of
  support vector $i$ signed like $y_i$ (`coefs` with `M` positive, the
  same symbol and sign as in the support vector machines chapter),
  $\tilde x_i$ support vector $i$'s standardized features (a row of `SV`),
  $\tilde x$ a point standardized with the training means and standard
  deviations, and $\langle\tilde x, \tilde x_i\rangle =
  \sum_j\tilde x_j\tilde x_{ij}$ the inner product; the term in parentheses
  is `svm()`'s decision value. The bound $|\hat\alpha_i| \le
  \texttt{cost}$ appears only in the first `Beyond this course` callout
  (after the Test error section), with the dual multipliers $a_i$,
  $\hat\alpha_i = y_i\hat a_i$; it is not stated in the body or the
  Conclusion. The maximal margin chapter's callout writes the unsigned
  multipliers as $\alpha_i$ (not assessed).
- **In the support vector machines chapter
  (`09-svm/30-support-vector-machines.qmd`)**, $f(x)$ is on the rescaled
  scale of the penalty form, $f(x) = w_0 + w^\top x$, the scale of
  `svm()`'s decision values, so the kernel form is
  $f(x) = w_0 + \sum_{i \in \mathcal{S}}\alpha_i K(x, x_i)$ with
  $w_0 = \beta_0/M$, the intercept of the rescaled problem (as defined in
  the support vector classifier chapter), not ISLR2's unit-norm $\beta_0$
  (the chapter says so once); fitted quantities carry hats, $\hat f$, $\hat w_0$,
  $\hat w$, $\hat\alpha_i$. $\mathcal{S}$ is the set of support vectors
  and $\alpha_i$ the weight of support vector $i$, signed like $y_i$
  (`svm()`'s `coefs`, in its sign); the unsigned dual multipliers, only in
  the `Beyond this course` callout, are $a_i$, with $\alpha_i = y_ia_i$ and
  $0 \le a_i \le \texttt{cost}$. Both are unrelated to the trees chapters'
  cost-complexity $\alpha$, which carries no subscript. Coordinates are
  written only as $x_{ij}$ (the polynomial-kernel derivation uses two
  observations, $x_i$ and $x_{i'}$), so the single-subscript coordinate
  exception of the maximal margin classifier chapter is not used. $p$ is
  the number of explanatory variables (2 here); the number of enlarged
  polynomial features is $q = \binom{p + d}{d} - 1$ (the same letter as
  the number of explanatory variables used in the cross-validation in
  practice chapter, a count of features in both; the chapters are far
  apart). The inner-product and kernel sums run over the $p$ explanatory
  variables, and the chapter says once that on enlarged features they run
  over the $q$ features. Fitted polynomial-feature estimates are
  $\hat w_j$, per standard deviation of each feature, since `svm()`
  standardizes each feature. The
  chapter states that classifying needs only inner products with the
  support vectors; that fitting does too is said only as a fact flagged as
  not derived, with the dual in the callout. The inner product is
  $\langle x_i, x_{i'}\rangle = \sum_j x_{ij}x_{i'j}$, with $x_i$ the
  standardized features. A **kernel** is always written with its two
  arguments, $K(x_i, x_{i'})$ or $K(x, x_i)$; bare $K$ stays the number of
  classes, which the chapter's multi-class section says. The radial
  kernel's parameter is $\gamma$ in math and `gamma` in code, as in
  `e1071`; it is unrelated to `xgboost`'s `gamma` (always code, in the
  boosting chapter) and to the group difference $\gamma$ of
  `04-classification/30-flexible-logistic-regression.qmd`. The polynomial
  kernel's degree is $d$ (`degree`), ISLR2's form
  $\left(1 + \langle x, x'\rangle\right)^d$ (`e1071`'s polynomial kernel,
  $(\texttt{gamma}\langle x, x'\rangle + \texttt{coef0})^{\texttt{degree}}$
  on the standardized features, matches it with `gamma = 1, coef0 = 1`;
  the chapter fits one polynomial kernel only in a collapsed check, against
  the linear fit to $h$ with `scale = FALSE`). The Enlarged features
  subsection's scaled degree-2 features are
  $h(x_i) = (\sqrt2 x_{i1}, \sqrt2 x_{i2}, x_{i1}^2, x_{i2}^2,
  \sqrt2 x_{i1}x_{i2})^\top$, without a constant, so that
  $\langle h(x_i), h(x_{i'})\rangle = (1 + \langle x_i, x_{i'}\rangle)^2 - 1$;
  `svm()`'s default standardization undoes the $\sqrt2$ factors, so $h$
  fit with `scale = TRUE` is the Degree 2 tab's fit; $h$ fit with
  `scale = FALSE` is a different fit, and the chapter says so. The weights
  of a fit add to 0 (the dual's constraint $\sum_i y_ia_i = 0$, stated in
  the callout), so the constant in $(1 + \langle x, x'\rangle)^2$ adds
  nothing to $\hat f$. Figures of a fit over the training
  homes circle its support vectors (`shape = 1`, from `fit$index`), as the
  support vector classifier chapter's figures do; figures over the test
  homes do not. The
  **support vector machine** is the support vector classifier with a
  kernel. Loss words: the **hinge loss**
  $\max\left[0, 1 - y_if(x_i)\right]$ and the **logistic loss**
  $\log\left(1 + e^{-y_if(x_i)}\right)$, both written in $y_if(x_i)$; the
  loss-plus-penalty form uses $\lambda\sum_j w_j^2$ with
  $\lambda = 1/(2\,\texttt{cost})$, the ridge chapter's $\lambda$ in the same
  role. Multi-class approaches are **one-versus-one** and
  **one-versus-all** (hyphenated as adjectives, "one versus one" as an
  adverbial phrase), with $\binom{K}{2}$ and $K$ classifiers. The
  observation is a **home** (`modeldata::Sacramento`, `place` `Other`/
  `Sacramento` with `Sacramento` coded $y = 1$, `longitude` and `latitude`
  in degrees), with "training homes" and "test homes" (621 and 311, a
  simple random split drawn after the seed 20261114 in the `packages`
  chunk); the test confusion matrices take `Sacramento` as the positive
  class. The three-class variable is `three` (`Elk Grove`, `Other`,
  `Sacramento`). Figures in degrees use `coord_fixed(ratio = s_longitude /
  s_latitude)`, as the cats figures do.
- **In the clustering chapters (`12-unsupervised/`)** there is **no
  response**: no $Y$, no training and test split, no test error, and no
  cross-validation of a prediction (each chapter says so). $n$ observations
  and $p$ features; $x_i = (x_{i1}, \ldots, x_{ip})^\top$ is observation
  $i$'s feature vector, a column without a leading 1. "Explanatory variable"
  is the recorded column, written $v_{ij}$, and "feature" the standardized
  column that enters the clustering, $x_{ij} = (v_{ij} - \bar v_j)/s_j$ with
  divisor $n - 1$ (`scale()`, `sd()`). $K$ is the **number of clusters**
  $C_1, \ldots, C_K$, sets of observation indices that **partition**
  $\{1, \ldots, n\}$; every chapter says, where $K$ first appears, that it
  was the number of classes in the discriminant analysis chapters and of
  neighbors in KNN. The **centroid** of $C_k$ is $\bar x_{C_k}$, with
  coordinates $\bar x_{kj}$ (a generic cluster's is $\bar x_C$). The
  **within-cluster variation** is ISLR2's pairwise form
  $W(C_k) = \frac{1}{|C_k|}\sum_{i, i' \in C_k}\sum_j(x_{ij} - x_{i'j})^2$
  (ordered pairs), equal to $2\sum_{i \in C_k}\|x_i - \bar x_{C_k}\|^2$, and
  the **within-cluster sum of squares** is $\text{WSS} =
  \frac12\sum_kW(C_k) = \sum_k\sum_{i \in C_k}\|x_i - \bar x_{C_k}\|^2$,
  `kmeans()`'s `tot.withinss`; "total within-cluster variation"
  $\sum_kW(C_k)$ is twice WSS. A **dissimilarity** between observations is
  $d(x_i, x_{i'})$, Euclidean unless said otherwise. Fitted centroids, sizes
  and criteria are described with "estimate" where the word is needed, never
  "coefficient". Cluster numbers are labels only; figures renumber them by a
  rule each chapter states. Symbols reused from earlier chapters: $C$ (clusters;
  the support vector classifier's budget and the early chapters' class
  count), $W$ (within-cluster variation; the neural network chapters' weight
  matrix $\mathbf{W}$, bold), $Q$ (the K-means objective; the trees
  chapters' impurity), $m$ (K-means centroids $m_k$ and the hierarchical
  chapter's current number of clusters; the random forest's variables per
  split and the softmax class index), $d$ (dissimilarity, always with
  arguments; the polynomial degree), $B$ (subsamples; bootstrap samples and
  trees, acknowledged in `30-clustering-in-practice.qmd`), $E_{\text{pairs}}$
  (always subscripted; expectation $E[\cdot]$ and the classification error
  impurity $E$), $r(x_i, x_{i'})$ (a correlation, always with arguments;
  residuals and the language model's previous word), and $s_i$ (silhouette
  width; the standard deviation $s_j$, which the third chapter writes
  $\text{sd}_j$ instead, and the trees' cut point $s$). Only $K$ (all three
  chapters) and $B$ (the third) are acknowledged in the text. The seed is
  20261129, the date the files were created, set in the `packages` chunk,
  with `set.seed(seed)` before every set of random K-means starts and every
  random draw.
- **In the K-means clustering chapter
  (`12-unsupervised/10-k-means-clustering.qmd`)**, the observation is an
  **eruption** (`datasets::faithful`, `eruptions` the duration and `waiting`
  the waiting time to the next eruption, both in minutes); $v_{ij}$ is
  duration ($j = 1$) or waiting time ($j = 2$) in minutes. The **K-means
  problem** minimizes $\sum_kW(C_k)$, equivalently WSS; the **K-means
  algorithm** (Lloyd's algorithm) starts from $K$ distinct observations
  drawn at random as centroids (not ISLR2's random initial assignment,
  which the chapter mentions), then alternates **assign** and **update**.
  $m_k$ is the current centroid of cluster $k$, a point in feature space,
  equal to $\bar x_{C_k}$ after an update; $Q(C, m) = \sum_k\sum_{i \in
  C_k}\|x_i - m_k\|^2$ is the objective for any partition $C = (C_1, \ldots,
  C_K)$ and points $m = (m_1, \ldots, m_K)$, so WSS is $Q(C, \bar x)$;
  $C^{(t)}$ and $\bar x^{(t)}$ are the partition and centroids after round
  $t$. A **round** is one assign step with the centroids it used (and the
  update that follows). The square of the Euclidean distance $d(x_i,
  x_{i'}) = \|x_i - x_{i'}\|$ enters the objective. Words: **unsupervised**,
  **clusters**, **partition**, **centroid**, **within-cluster variation**,
  **within-cluster sum of squares** (WSS), **local optimum**, **random
  starts** (`nstart`), **elbow**, **perpendicular bisector**, **Voronoi
  cell**, **spherical** covariance, **hard assignment**. The likelihood
  writes $X_i \stackrel{ind}{\sim} N_p(\mu_k, \sigma^2\mathbf{I})$ for
  $i \in C_k$, with $\mu_k$ the cluster mean (estimated by
  $\bar x_{C_k}$), and $\pi_k$ appears only for LDA's priors. The
  derivation of the pairwise identity uses $a_i = x_{ij} - \bar x_{kj}$
  locally (unrelated to the silhouette's $a_i$ and the support vector dual
  multipliers $a_i$; the chapters are apart). Figures are in minutes with
  `coord_fixed(ratio = s_eruptions / s_waiting)`, so a distance on the page
  is a distance between standardized features, and clusters in figures are
  numbered in order of increasing mean duration (`kmeans()`'s own numbers
  are arbitrary). `kmeans()` uses `nstart = 20`.
- **In the hierarchical clustering chapter
  (`12-unsupervised/20-hierarchical-clustering.qmd`)**, the observation is a
  **state** (`datasets::USArrests`, `Murder`, `Assault` and `Rape` arrests
  per 100,000 and `UrbanPop`, a percent; used as recorded, including the
  Maryland `UrbanPop` error the help page notes, which the chapter states).
  States are labeled by postal abbreviation (`state.abb`). The dissimilarity
  is the Euclidean distance $d(x_i, x_{i'})$ itself, not squared, as
  `dist()` and `hclust()` use it. Dot notation marks the index averaged
  over: $\bar x_{\cdot j}$ is the mean of feature $j$ over observations and
  $\bar x_{i\cdot}$ the mean of observation $i$'s features (in the
  correlation-based dissimilarity $1 - r(x_i, x_{i'})$). The **linkage** is
  $d(C, C')$ for clusters $C$ and $C'$, with $|C|$ the size and $\bar x_C$
  the centroid; **complete**, **single**, **average** and **centroid**
  linkage. In the agglomerative algorithm $m = n, n - 1, \ldots, 2$ is the
  current number of clusters (not the K-means chapter's centroids $m_k$;
  the chapter does not say so). $h$ is a cut height (unrelated to the basis
  functions $h_j$ and the support vector machines chapter's $h(x)$). Words:
  **dendrogram**, **agglomerative**, **fuse**/**fusion**, **height** (the
  linkage at which a fusion happens), **leaf**, **cut**, **nested**,
  **chaining**, **inversion**. The total within-cluster variation
  $\sum_kW(C_k)$ is used for the comparison with K-means and is twice
  `tot.withinss` (the chapter says so). Centroid linkage is fit as
  `hclust(dist(features)^2, method = "centroid")`, and its heights are
  plotted as square roots so all linkages share the units of distance.
  `cutree()` numbers clusters in the order their first member appears in
  the data; figures and the cluster-means table number them from left to
  right in the dendrogram, and the chapter says so. The illustration cuts
  at $K = 4$; `kmeans()` uses `nstart = 50`.
- **In the clustering in practice chapter
  (`12-unsupervised/30-clustering-in-practice.qmd`)**, the observation is a
  **scat** (`modeldata::scat`, `Species` `bobcat`/`coyote`/`gray_fox`,
  identified by DNA), restricted to the $n = 101$ **complete cases** on six
  measurements (`Length`, `Diameter`, `Mass`, `d13C`, `d15N`, `CN`; `Taper`
  and `TI`, often missing, and the integer `Age` and `Number` left out).
  $v_{ij}$ is the recorded measurement (with $\log_{10}$ `Mass` in place of
  `Mass`) and $x_{ij} = (v_{ij} - \bar v_j)/\text{sd}_j$ the feature, with
  $\text{sd}_j$, not $s_j$, because $s_i$ is the silhouette width. The
  **reference clustering** is K-means with $K = 3$ on the six standardized
  features (25 random starts), chosen from the outside knowledge of three
  species, which the chapter states. The **adjusted Rand index** (ARI)
  compares partitions $C_1, \ldots, C_K$ and $C'_1, \ldots, C'_{K'}$
  ($K'$ clusters, indexed $l$) through $n_{kl} = |C_k \cap C'_l|$ and the
  totals $n_{k\cdot}$, $n_{\cdot l}$ (dot notation as in the hierarchical
  chapter), with $E_{\text{pairs}}$ the expected number of pairs together
  in both by chance; the unadjusted **Rand index** is named once. The
  **silhouette** uses $a_i$ (mean dissimilarity to the rest of its
  cluster), $b_i$ (smallest mean dissimilarity to another cluster), the
  **silhouette width** $s_i = (b_i - a_i)/\max(a_i, b_i)$, and the
  **average silhouette width** $\bar s$. **Stability** uses $B$
  **subsamples** of 80% of the observations without replacement (the
  chapter says $B$ was the number of bootstrap samples and of trees),
  compared with the clustering of all observations by the ARI. Principal
  component scores are $z_i = \boldsymbol{\Phi}^\top x_i$ with
  $\boldsymbol{\Phi}$ the $p \times p$ loading matrix, each loading vector
  signed so its largest loading in absolute value is positive, and $M$ the
  number of scores kept, as in the principal components chapters. Words:
  **researcher degrees of freedom**, **reference clustering**, **internal
  validation** and **external validation**, **permuted** data (each feature
  permuted separately), **high-isotope coyote cluster** (the upper-right
  cluster of coyote scats, in whichever clustering finds it),
  **resubstitution** error. In figures on the principal component plane,
  clusters are numbered in increasing order of their mean first score. The
  scat data also appear in the multilayer neural networks chapter, with
  training and test scats; here there is no split.
- **In the single-layer neural networks chapter
  (`10-deep-learning/10-single-layer-neural-networks.qmd`)**, a network with
  $K$ **hidden units**, indexed $k$, is $f(x) = \beta_0 + \sum_k\beta_kA_k$
  with $A_k = h_k(x) = g\left(w_{k0} + \sum_j w_{kj}x_j\right)$: $w_{k0}$
  and $w_{kj}$ are hidden unit $k$'s intercept and weights, $\beta_0$ and
  $\beta_k$ the output's intercept and weights, $A_k$ the **activation** of
  unit $k$, and $g$ the **activation function**. $g$ is not the link of the
  generalized linear models chapter (the chapter says so) nor the PLS
  estimate $g_j$, which carries a subscript. $K$ is the textbook's symbol,
  and the chapter says it is neither the number of classes, which two
  classes do not need, nor the number of neighbors in KNN. All the $w_{kj}$
  and $\beta_k$ together are the network's **weights**, and the fitted ones
  are estimates; an intercept is an **intercept**, never a "bias" (the word
  behind the `b` in `nnet()`'s printout, named once). The features that
  enter a network are its **inputs**. $z$ is the linear combination
  $w_{k0} + \sum_jw_{kj}x_j$ a hidden unit computes, and the ReLU is written
  $(z)_+ = \max(0, z)$, the lasso chapter's notation. $p$ is the number of
  inputs and $p(x)$, always with its argument, the probability of the class
  coded 1; the chapter says so where $p(x)$ appears. A single subscript $j$
  on a generic point $x$ names its $j$th coordinate, as in the support
  vector chapters, and an observation's coordinates are $x_{ij}$. The
  parameter count is $K(p + 2) + 1$. The observation is a **cell**
  (`modeldata::cells`, `class` `PS`/`WS` with `WS`, the second level, coded
  $y = 1$), with "training cells" and "test cells" from the study's own
  split, the column `case`. The two explanatory variables are named
  `volume` (`eq_ellipse_prolate_vol_ch_1`) and `intensity`
  (`total_inten_ch_2`); the features $x_1$ and $x_2$ are their base-10
  logarithms standardized with the training cells' means and standard
  deviations (`sd()`, divisor $n - 1$), and the test cells are standardized
  with the same values. Figures are drawn in the base-10 logs, labeled in
  the original units, with `coord_fixed(ratio = s_volume / s_intensity)`
  (the standard deviations of the logs), so that one standard deviation of
  each has the same length. The seed is 20261120, set in the `cells` chunk,
  with `set.seed(seed)` before every fit from random weights; a fit in a
  sweep over $K$ is the best of five starts by the minimized $-\ell$.
- **In the fitting neural networks chapter
  (`10-deep-learning/20-fitting-neural-networks.qmd`)**, $\theta$ is the
  vector of all of a network's weights (unrelated to the bootstrap
  estimand $\theta$, the PCR coefficients $\theta_m$, the naive Bayes
  parameter $\theta_{kj}$, and the support vector chapters' angle $\theta$;
  the chapter does not say so, and the passages are far apart), and
  $\theta_m$ is one weight, so $m$ indexes weights here. $L_i(\theta)$ is
  the **per-observation loss** (minus the log of the probability of the
  observed class for two classes, the squared residual for a quantitative
  response), and $L(\theta) = \frac1n\sum_iL_i(\theta)$ its mean, the
  training **log loss** for two classes; the negative log-likelihood is
  $-\ell(\theta) = nL(\theta)$, `nnet()`'s `value`. $L$ is unrelated to the
  number of leaves $L$ of the trees chapters. The **learning rate** is
  $\eta$, not the textbook's $\rho$, which is the bagging chapter's
  correlation; $\eta$ is unrelated to the linear predictor $\eta_i$ of the
  generalized linear models chapter. The chapter names the textbook's
  $\rho$ and the $\eta_i$ collision, not the bagging reason. $\theta^{(t)}$ is the
  weights after $t$ steps, $\theta^{(0)}$ the starting weights, and
  $\nabla L(\theta)$ the gradient. The forward pass for observation $i$ is
  $z_{ik}$, $A_{ik} = g(z_{ik})$, $f_i = f(x_i)$ and $\hat p_i = p(x_i)$;
  in matrices $\mathbf{W}$ is the $K \times (p + 1)$ matrix of hidden
  weights, one row $(w_{k0}, \ldots, w_{kp})$ per unit, $\mathbf{X}$ the
  model matrix with a column of ones, and $\mathbf{A}$ the
  $n \times (K + 1)$ matrix of activations with a column of ones. The
  **output error** is $e_i = \hat p_i - y_i$ ($e$ the $n$-vector) and the
  **hidden error** $\delta_{ik} = e_i\beta_kg'(z_{ik})$, with
  $\boldsymbol{\Delta}$ the $n \times K$ matrix of them; $\delta_{ik}$ is
  unrelated to the boosting depth $\delta$, which carries no subscript (the
  chapter says so), and to the discriminant functions $\delta_k(x)$. A
  **mini-batch** is $\mathcal{B}$, the **batch size** $|\mathcal{B}|$, and
  an **epoch** one pass through the $n$ training observations; **batch**,
  **mini-batch** and **stochastic** gradient descent have $|\mathcal{B}| =
  n$, between, and 1. A **saturated** unit has an activation flat at 0 or
  1 over the data. **Weight decay** minimizes $-\ell(\theta) +
  \lambda\sum_m\theta_m^2 = nL(\theta) + \lambda\sum_m\theta_m^2$, on the
  sum scale so that $\lambda$ is `nnet()`'s `decay`, with the intercepts
  $w_{k0}$ and $\beta_0$ penalized, unlike the ridge chapter (the chapter
  says so). **Early stopping** uses validation data. Cross-validation uses
  ten folds $\mathcal{F}_\ell$ of size $n_\ell$ and
  $\text{CV}_{(10)}(K, \lambda) = \sum_\ell(n_\ell/n)\text{Err}_\ell$,
  size-weighted as in the resampling chapters, with the fold log loss in
  place of $\text{Err}_\ell$ for the log loss estimate; $K$ and $\lambda$
  are chosen by the cross-validation log loss. The chapter thus writes
  $\ell$ both for the fold index (Tuning section) and in $-\ell$, the
  negative log-likelihood; the passages are sections apart. In code, `W`
  is $K \times (p + 1)$, `beta` has length $K + 1$, `X` has a column of
  ones, and `y` is coded 0/1. Observation words, split, features and seed
  (20261120, in the `packages` chunk) are the single-layer chapter's. The
  comparison table puts the cross-validation columns (error rate, log
  loss) before the test columns.
- **In the multilayer neural networks chapter
  (`10-deep-learning/30-multilayer-neural-networks.qmd`)**, a network with
  two hidden layers has $K_1$ and $K_2$ units, the first layer's indexed
  $k$ and the second's $q$ (not ISLR2's $\ell$, which indexes the folds of
  cross-validation; the chapter says so; unrelated to the support vector
  machines chapter's count $q$ of polynomial features), with weights
  $w^{(1)}_{k0}, w^{(1)}_{kj}$ and $w^{(2)}_{q0}, w^{(2)}_{qk}$,
  activations $A^{(1)}_k$ and $A^{(2)}_q$, and output weights $\beta_0,
  \beta_q$; a superscript in parentheses names the layer, not a power. $H$
  is the number of hidden layers, because $L$ is the loss, and the output is
  layer $H + 1$. In matrices, $\mathbf{A}^{(0)} = \mathbf{X}$,
  $\mathbf{Z}^{(l)} = \mathbf{A}^{(l-1)}\mathbf{W}^{(l)\top}$ ($n \times
  K_l$, unrelated to the PCR chapter's score matrix $\mathbf{Z}_M$, which
  carries a subscript), $\mathbf{A}^{(l)} = [\mathbf{1},
  g(\mathbf{Z}^{(l)})]$, and $\mathbf{W}^{(l)}$ is $K_l \times (K_{l-1} +
  1)$ with $K_0 = p$. The error of unit $k$ of layer $l$ is
  $\delta^{(l)}_{ik} = \partial L_i/\partial z^{(l)}_{ik}$, collected in
  $\boldsymbol{\Delta}^{(l)}$; $\mathbf{W}^{(l+1)}_{-0}$ is
  $\mathbf{W}^{(l+1)}$ without its intercept column, and $\odot$ the
  entrywise product. The adaptive learning rate is a version of the **bold
  driver** rule: $\eta$ grows by 10% after a step that lowers the criterion
  and halves after one that would not, which is then not taken. Deeper
  layers build **features of features**; **vanishing gradients** names the
  shrinking of the gradient toward the first layers. For more than two
  classes, $M$ is the number of classes, indexed $m$, because $K$ is the
  number of hidden units (the chapter says so; $M$ is also the support
  vector margin, the ridge chapters' repeated samples and the dimension
  reduction chapters' components, and $m$ the random forest's variables
  per split and the fitting chapter's weight index; the passages are far
  apart). The **softmax** output is $f_m(x) = \beta_{m0} +
  \sum_k\beta_{mk}A_k$ and $p_m(x) = e^{f_m(x)}/\sum_{m'}e^{f_{m'}(x)}$,
  with $Y_i \mid x_i \stackrel{ind}{\sim} \text{Categorical}[p_1(x_i),
  \ldots, p_M(x_i)]$, one-hot $y_{im} = \mathrm{I}(y_i = m)$, $f_{im} =
  f_m(x_i)$, $\hat p_{im} = p_m(x_i)$, and $\hat{\mathbf{P}}$ and
  $\mathbf{Y}$ the $n \times M$ matrices of probabilities and one-hot
  responses; the multi-class log loss uses $M$ for the classification
  lecture's $C$. The second dataset's observation is a **scat**
  (`modeldata::scat`, `Species` `bobcat`/`coyote`/`gray_fox`, six
  measurements, complete cases), with "training scats" (a random two
  thirds, drawn after `set.seed(seed)`) and "test scats". The comparison
  uses all the cells' measurements, a measurement entering as its base-10
  logarithm when it is positive and spans more than a factor of 10 among the
  training cells, then standardized; every classifier uses the same ten
  folds, and the table puts the cross-validation columns before the test
  columns, then the time, with a dash for the support vector machine's log
  loss. The seed is 20261120, in the `packages` chunk.
- **In the deep learning chapter (`10-deep-learning/40-deep-learning.qmd`,
  not examined)**, an image is a matrix of pixels $x_{rc}$, row $r$ and
  column $c$, with $R$ rows and $C$ columns (unrelated to the regions
  $R_\ell$, to $R^2$, to the support vector classifier's budget $C$ and to
  the early chapters' class count $C$; the chapter does not say so). A
  **filter** is $\mathbf{F}$, a $3 \times 3$ matrix of weights $F_{ab}$,
  with intercept $F_0$; $z_{rc}$ is its output at position $(r, c)$,
  $A_{rc} = g(F_0 + z_{rc})$ a **convolutional layer**'s activation, and
  $P_{rc}$ a max-pooled value. **Convolution** means the sum as written,
  with the filter unflipped (signal processing's cross-correlation; the
  chapter says so). In the parameter count $K$ is the number of hidden
  units or filters. The recurrent update is $A_t = g(w_0 + \mathbf{W}x_t +
  \mathbf{U}A_{t-1})$, $t = 1, \ldots, T$, with $A_0 = 0$, $x_t$ the element
  at step $t$, $w_0$ the vector of $K$ intercepts (not the support vector
  chapters' $w_0$) and $\mathbf{W}$ without the intercepts, unlike the
  fitting chapter's (the chapter says so). Words: **filter**,
  **convolutional layer**, **weight sharing**, **pooling** (**max
  pooling**), **convolutional neural network**, **recurrent neural
  network**, **attention**, **representation**, **representation
  learning**, **transfer learning**, **fine-tuning**, **data
  augmentation**. The datasets are the cells, `datasets::volcano`
  (transposed, an image of elevations) and `datasets::ChickWeight`; the seed
  is 20261120, in the `packages` chunk.
- **In the large language models chapter
  (`14-language-models/10-large-language-models.qmd`, not examined)**, the
  observations are **words**, each in its place in a novel
  (`janeaustenr::austen_books()`): four **training novels**, one
  **validation novel** (*Northanger Abbey*, used to choose tuning
  parameters and to study the fitted models) and one **test novel**
  (*Persuasion*, used once, in the test results table). Words:
  **vocabulary** (the most frequent training words plus `UNK`), **context**
  (the words before), **token**, **subword**, **bigram**, **unigram**,
  **perplexity**, **embedding**, **attention**, **transformer**,
  **pretraining**, **instruction tuning**, **hallucination**,
  **contamination**, **calibrated**. $Y_t$ is the word at position $t$ and
  $y_t$ its value; $M$ is the vocabulary size, the number of classes,
  indexed $m$, as in the multilayer chapter, with softmax scores $f_m$ and
  probabilities $p_m$. The log loss is over the $T$ scored words, and
  **perplexity** is $\exp(\text{log loss})$ with the natural log. In the
  bigram model $r$ is the previous word and $m$ the next, $n_{rm}$ the
  count of $m$ after $r$, $n_r = \sum_mn_{rm}$, and $\hat p(m \mid r) =
  n_{rm}/n_r$ ($r$ is unrelated to the residuals $r_i$ and $r$ of the
  boosting and lasso chapters). The unigram is $\hat\pi_m = (n_m + 1)/(N +
  M)$, with $n_m$ the count of word $m$ and $N$ the number of training
  words, playing the part of the class proportions $\hat\pi_k$. The shrunk
  estimate is $\hat p_\alpha(m \mid r) = (n_{rm} + \alpha\hat\pi_m)/(n_r +
  \alpha)$, with $\alpha \ge 0$ a tuning parameter unrelated to the trees
  chapters' cost-complexity $\alpha$ and the support vector weights
  $\alpha_i$ (the chapter says so). An embedding's length is the number of
  hidden units $K$. Attention is $A_t = \sum_{s \le t}\omega_{ts}x_s$, with
  $x_s$ the embedding of the word at position $s$ and $\omega_{ts}$ the
  **attention weights**, a softmax of the inner products $x_t^\top x_s$;
  $A_t$ is called an activation, as in the deep learning chapter, where
  the same symbol is the recurrent network's activations. The seed is
  20261120, in the `packages` chunk.
- **In the post-Exam 2 review (`review/20-after-exam-2.qmd`)**, three
  datasets carry the chapter. A **booking** (`modeldata::hotel_rates`, one
  hotel in Portugal, the documentation's "Resort Hotel"; the response
  `price` is `avg_price_per_room`, the price per night, shown without a
  unit because the documentation gives no currency; $p = 11$
  explanatory variables, among them `arrival_day`, the day of the year of
  arrival; the two bookings of room type b dropped): 1,000 **test
  bookings**, the **remaining bookings** (every other booking, the set from
  which every training sample is drawn, never a synonym for training
  data), and the **training bookings**, one random sample of $n = 500$
  remaining bookings. An **applicant** (`modeldata::credit_data`, complete
  cases, `Status` `good`/`bad` with `bad` the second level, coded
  $y_i = 1$): 1,000 **test applicants**, the rest the **training
  applicants**; in the classification study the training applicants are
  called the **applicant pool**, the set training samples are drawn from,
  as the remaining bookings are in the regression study; $p = 13$ is the
  applicants' number of explanatory variables and $q = 23$ their number of
  features after dummy coding, the support vector machines chapter's $q$,
  used for the support vector weights and kernel sums. An **earthquake**
  (`datasets::quakes`, a random 300 of the 1,000, with `long` in degrees
  east and `depth` in km; depth axes increase downward), with the K-means
  chapter's words and standardized features, $K$ the number of clusters,
  and clusters numbered west to east by mean longitude. The tree
  algorithms use the lectures' symbols: $(j, s)$ a split on variable $j$
  at cut point $s$ (the decision trees lecture's symbol, flagged where it
  appears because $s$ later indexes training samples), $T_0$, $T$, $|T|$,
  $R_\ell$, $\hat y_{R_\ell}$ and $C_\alpha(T)$ as in that lecture,
  $\hat f^{*b}$ the tree grown on bootstrap sample $b$, $\hat f^b$ and
  $\hat f_b$ the $b$th boosted tree and the boosted model after $b$ trees,
  and $r_i$ the current residual. The forest's prediction is
  $\hat f_{\text{rf}}(x) = \frac{1}{B}\sum_b\hat f^{*b}(x)$, written with
  a subscript, like the bagging lecture's $\hat f_{\text{bag}}$, because
  $\bar f(x_i)$ is the bias-variance study's average over training
  samples; in its variance $\rho\sigma^2 + (1 - \rho)\sigma^2/B$,
  $\sigma^2$ is the variance of one tree's prediction. The bias-variance study
  uses the ridge chapter's notation except for the sample index: $M$
  training samples indexed $s$ (not $m$, which keeps its meaning, the
  number of variables tried per split), the test bookings
  $i \in \mathcal{T}$, $\hat f^{(s)}(x_i)$ the prediction of one method at
  one tuning value from sample $s$, $\bar f(x_i)$ their
  average, and $\text{Variance}$ and $\text{MSE}$ in roman with no tuning
  argument. $\text{MSE} - \text{Variance}$ is the estimate of the **squared
  bias plus the irreducible error** (the figures' "Squared bias +
  irreducible error") and is never called the squared bias alone; its
  smallest value over all fits is called the estimated upper bound for
  $\sigma^2$. Because $M$ is the sample count, the support vector margin is
  named only in words. $K(x, x_i)$ is the radial kernel, always with its
  arguments, and bare $K$ the number of clusters, so KNN's number of
  neighbors is named only in words. The slack $\epsilon_i$ and the
  cost-complexity $\alpha$ are flagged as unrelated to the regression error
  and to the support-vector weights $\hat\alpha_i$, and $C_k$ (a cluster) to
  the budget $C$, where each appears. $L$ is the number of
  leaves a tree is pruned to (the subtree of the cost-complexity sequence
  with at most $L$ leaves), $k$ the number of first trees of a forest used,
  as in the bagging chapter, and $B$, $\nu$, $\delta$, $m$, `cost` and
  $\gamma$ keep their lectures' meanings. The seed is 20261209, set in
  the `packages` chunk and set again at the start of the Clustering
  section, so that section's draws do not depend on the sections before
  it.
- **The $p$ collision (feature count vs. fitted probability) is open —
  no decision yet.** `$p$` is used throughout for the number of features in a
  model, and Classification chapters also use $p(X)$ for the fitted
  probability of the event, bare $p$ for a probability in odds expressions
  like $p/(1-p)$, and (in the problems-in-logistic-regression chapter) $p$
  for a p-value as well. Do not silently pick a fix — flag instances but
  leave the resolution pending until the instructor decides.

## Naming

- **A chapter folder's `NN-` prefix is the ISLR2 chapter number it
  covers.** `10-deep-learning/` holds the ISLR2 Chapter 10 material, the
  neural network and deep learning lectures. ISLR2 has thirteen chapters,
  so `14-` is the prefix for material beyond them: `14-language-models/`
  holds the large language models lecture, which has no ISLR2 chapter, and
  sorts after every ISLR2 folder. `12-unsupervised/` holds the clustering
  lectures of ISLR2 Chapter 12 (Section 12.4); principal components
  (Sections 12.2-12.3) are taught in `06-regularization/`. The folder sorts
  after `10-deep-learning/` although clustering is taught (and listed in
  `_quarto.yml`) before it.
- **Collapsed callouts use exactly one of three fixed headings** — never a
  variant or a bespoke alternative:
  - `### For example,` — a short illustrative aside inside a theory
    subsection.
  - `### Code` — extensive setup code (simulating data, fitting several
    models, building a table or figure), always this exact heading and never
    "Code for the figure/table/plots below" or any other description of what
    the code produces.
  - `### Beyond this course` — a pointer to related material that is
    mentioned but not taught or tested. Always `.callout-note`, never
    `.callout-important` or another callout class — the point is that it
    reads as calmly out-of-scope, not urgent.
- **No heading uses an `Example:` prefix, or the bare word "Example," ever.**
  A heading that names a worked example is named after what the example
  actually is (`## Credit card default probability`, not
  `## Example: credit card default`) — see `CLAUDE.md`'s heading rules for
  the full statement of this convention. The one exception is a `##` section
  that exists purely to group several worked examples together and is named
  for that grouping function rather than mislabeling any one example — e.g.
  `04-classification/30-flexible-logistic-regression.qmd`'s `## Examples`,
  whose own `###` children are still named for their content, not "Example:
  ...". This exception is for a container heading only, never for a heading
  that names a single example.

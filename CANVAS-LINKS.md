# DS 3030 - Canvas Link Changes

A running list of `.qmd` chapter files that were **renamed** or **introduced**,
so Canvas can be kept in sync. A renamed file breaks any existing Canvas link
that points at its old rendered page directly (see `CLAUDE.md`); a new file
has no Canvas link yet. Check off a row once Canvas has been updated.

Update this whenever a chapter file is renamed or a new one is registered in
`_quarto.yml`.

## Fall 2026

| Date | Change | Old path | New path | Done |
| ---- | ------ | -------- | -------- | ---- |
| 2026-09-17 | Rename | regression/03-1-slr.qmd | regression/03-10-slr.qmd | x |
| 2026-09-17 | Rename | regression/03-2-mlr.qmd | regression/03-20-mlr.qmd | x |
| 2026-09-17 | Rename | regression/03-3-feature-engineering.qmd | regression/03-30-feature-engineering.qmd | x |
| 2026-09-17 | Rename | regression/03-4-flexibility.qmd | regression/03-40-flexibility.qmd | x |
| 2026-09-17 | New | | regression/03-15-capm.qmd | x |
| 2026-09-19 | Rename | learning/02-1-overview.qmd | 02-learning/10-overview.qmd | x |
| 2026-09-19 | Rename | learning/02-2-regression.qmd | 02-learning/20-regression.qmd | x |
| 2026-09-19 | Rename | learning/02-3-classification.qmd | 02-learning/30-classification.qmd | x |
| 2026-09-19 | Rename | regression/03-10-slr.qmd | 03-regression/10-slr.qmd | x |
| 2026-09-19 | Rename | regression/03-15-capm.qmd | 03-regression/15-capm.qmd | x |
| 2026-09-19 | Rename | regression/03-20-mlr.qmd | 03-regression/20-mlr.qmd | x |
| 2026-09-19 | Rename | regression/03-30-feature-engineering.qmd | 03-regression/30-feature-engineering.qmd | x |
| 2026-09-19 | Rename | regression/03-40-flexibility.qmd | 03-regression/40-flexibility.qmd | x |
| 2026-09-19 | New | | 04-classification/10-logistic-regression.qmd | x |
| 2026-09-19 | New | | 04-classification/20-multiple-logistic-regression.qmd | x |
| 2026-09-19 | New | | 04-classification/30-flexible-logistic-regression.qmd | x |
| 2026-09-19 | New | | 04-classification/40-problems-in-logistic-regression.qmd | x |
| 2026-10-01 | New | | 04-classification/50-lda.qmd | x |
| 2026-10-01 | New | | 04-classification/60-qda-naive-bayes.qmd | x |
| 2026-10-01 | New | | 04-classification/70-generalized-linear-models.qmd | x |
| 2026-10-06 | New (split from 04-classification/50-lda.qmd) | | 04-classification/55-classifier-evaluation.qmd | x |
| 2026-10-08 | New | | 05-resampling/10-cross-validation.qmd | x |
| 2026-10-08 | New | | 05-resampling/20-bootstrap.qmd | x |
| 2026-10-15 | New | | 05-resampling/15-cv-in-practice.qmd | x |
| 2026-10-17 | New | | 06-regularization/10-subset-selection.qmd | x |
| 2026-10-17 | New | | 06-regularization/20-ridge-regression.qmd | x |
| 2026-10-17 | New | | 06-regularization/30-lasso.qmd | x |
| 2026-10-21 | New | | 06-regularization/40-principal-components.qmd | x |
| 2026-10-22 | New | | 06-regularization/50-pcr-and-pls.qmd | x |
| 2026-10-22 | New | | 06-regularization/60-high-dimensions.qmd | x |
| 2026-10-28 | New | | 06-regularization/70-method-comparison.qmd | x |
| 2026-10-31 | New | | 08-trees/10-decision-trees.qmd | x |
| 2026-10-31 | New | | 08-trees/20-bagging-and-random-forests.qmd | x |
| 2026-11-01 | New | | 08-trees/30-boosting.qmd | x |
| 2026-11-14 | New | | 09-svm/10-maximal-margin-classifier.qmd | |
| 2026-11-14 | New | | 09-svm/20-support-vector-classifier.qmd | |
| 2026-11-14 | New | | 09-svm/30-support-vector-machines.qmd | |
| 2026-11-20 | New | | 10-deep-learning/10-single-layer-neural-networks.qmd | |
| 2026-11-20 | New | | 10-deep-learning/20-fitting-neural-networks.qmd | |
| 2026-11-20 | New | | 10-deep-learning/30-multilayer-neural-networks.qmd | |
| 2026-11-20 | New | | 10-deep-learning/40-deep-learning.qmd | |
| 2026-11-20 | New | | 14-language-models/10-large-language-models.qmd | |
| 2026-11-29 | New | | 12-unsupervised/10-k-means-clustering.qmd | |
| 2026-11-29 | New | | 12-unsupervised/20-hierarchical-clustering.qmd | |
| 2026-11-29 | New | | 12-unsupervised/30-clustering-in-practice.qmd | |
| 2026-12-09 | New | | review/20-after-exam-2.qmd (appendix) | |

The 2026-10-06 split moved LDA's Classifier evaluation, Credit card findings,
and Student strata sections out of `04-classification/50-lda.html` into
`04-classification/55-classifier-evaluation.html`. A Canvas link to one of
those sections by anchor (for example `50-lda.html#threshold-choice`,
`#roc-curve`, `#auc`, or `#student-strata`) must now point at the same
anchor on `55-classifier-evaluation.html`. Adding the chapter also shifts
the book's chapter numbers from it on: QDA and naive Bayes is now chapter 15
and generalized linear models chapter 16.

The 2026-10-15 chapter `05-resampling/15-cv-in-practice.qmd` sits between
cross-validation and the bootstrap, so the bootstrap chapter is now the book's
chapter after it (its chapter number shifts by one). The bootstrap lecture was
dropped from the class schedule; its chapter stays in the book as optional
reading.

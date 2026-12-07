# Kahoot! for the Exam 1 and Exam 2 review

Source of the 20 questions in the Kahoot! titled "DS 3030 Review: Exams 1 and
2", written 2026-12-07 for the review session on material through Exam 2. The
questions are original and drawn from the public chapters' learning
objectives; none comes from a homework, quiz or exam. The Kahoot! itself lives
in the instructor's Kahoot! account, so this file is the copy to rebuild or
edit it from.

| # | Chapter | Question | Correct answer |
|--:|:--|:--|:--|
| 1 | `02-learning/20-regression` | As model flexibility increases, training MSE usually... | Decreases, so it cannot choose the model |
| 2 | `02-learning/20-regression` | Plotted against flexibility, test MSE usually has which shape? | U shape |
| 3 | `02-learning/20-regression` | Expected test MSE = variance + squared bias + ? | Irreducible error |
| 4 | `03-regression/10-slr` | In log(y) = β0 + β1x + ε, one more unit of x multiplies the median of y by... | exp(β1) |
| 5 | `03-regression/40-flexibility` | In KNN regression, which change makes the fit more flexible? | Smaller K |
| 6 | `04-classification/10-logistic-regression` | In logistic regression, exp(β1) is the multiplicative change in the ___ for one more unit of x. | Odds |
| 7 | `04-classification/40-problems-in-logistic-regression` | If the classes are completely separated, the logistic regression MLE... | Does not exist; the estimates diverge |
| 8 | `04-classification/10-logistic-regression` | True or false: a linear model fit by least squares is a good model for a binary response because fitted values stay between 0 and 1. | False |
| 9 | `04-classification/50-lda` | Which of the following is NOT a generative classifier? (LDA, QDA, logistic regression, naive Bayes) | Logistic regression |
| 10 | `04-classification/60-qda-naive-bayes` | Which method classifies a new observation by a vote among its closest training observations? | K-nearest neighbors |
| 11 | `04-classification/50-lda` | What distinguishes LDA from QDA? | LDA uses one covariance matrix shared by all classes |
| 12 | `04-classification/55-classifier-evaluation` | A classifier's AUC depends only on its... | Ordering of observations by score |
| 13 | `04-classification/60-qda-naive-bayes` | Naive Bayes assumes the features are... | Independent within each class |
| 14 | `04-classification/70-generalized-linear-models` | For a Poisson response with mean μ, the variance is... | μ |
| 15 | `05-resampling/15-cv-in-practice` | The smallest CV estimate among many candidate models tends to be... | Optimistic, below the selected model's test error |
| 16 | `06-regularization/10-subset-selection` | Best subset selection with p = 10 features fits how many models? | 1024 |
| 17 | `06-regularization/30-lasso` | Which method can set some estimates exactly to zero? | The lasso |
| 18 | `06-regularization/60-high-dimensions` | Least squares with p + 1 > n and X of rank n has training R² equal to... | Exactly 1 |
| 19 | `06-regularization/50-pcr-and-pls` | True or false: principal components regression chooses its components using the response. | False |
| 20 | `06-regularization/20-ridge-regression` | Why standardize the features before ridge, the lasso or PCA? | Results depend on each feature's units |

Questions 1 to 8 are Exam 1 material (the Part 1 slide) and 9 to 20 are Exam 2
material (the Part 2 slide); questions 9 and 10 name a method as the answer.
Time limits are 20 seconds, or 30 seconds for the longer questions.

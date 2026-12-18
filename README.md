 Many important outcomes are categorical rather than numerical. Examples include satis
faction levels, disease severity, credit ratings, occupations, and travel choices. The aim is
to estimate the probability of each possible category and examine how those probabilities
change with observed predictors.
Linear regression is generally unsuitable because numerical category labels need not represent
equal distances. It may also produce fitted values that do not correspond to any possible
category.
Binary probit is insufficient when more than two outcomes are possible. Combining several
categories into two groups discards information, while fitting separate binary models does
not ensure that the resulting category probabilities sum to one.
Probit models address this problem using unobserved continuous scores and normally dis
tributed errors.1 The observed category is determined either by comparing a score with
category boundaries or by comparing the scores assigned to different alternatives.
The report first studies the ordered probit, generalized ordered probit, and multinomial
probit models. It then applies the multinomial probit model to the TravelMode data. Each
section presents only the model-specific formulation, estimation, results, and limitations.

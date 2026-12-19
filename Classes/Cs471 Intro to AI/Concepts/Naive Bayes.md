---
class: CS 471
unit: 4
scope: class
tags: [cs, concept]
---
Class: [Cs 471 Intro to AI](../Cs%20471%20Intro%20to%20AI.md)

A probabilistic classifier that combines [Bayes' Rule](Bayes%27%20Rule.md) with the "naive" assumption that features (such as words) are conditionally independent given the class. Often used for spam filtering. Laplace smoothing stops one unseen word from making the whole probability zero.

## Search for
- naive Bayes spam filter
- conditional independence
- Laplace smoothing
- log probabilities underflow
- bag of words

## Easy to mix up
The assumption is rarely true, but the classifier can still pick the right class. Its probabilities are less trustworthy.

## Related
[Bayes' Rule](Bayes%27%20Rule.md), [Evaluation Metrics](Evaluation%20Metrics.md), [Logistic Regression](Logistic%20Regression.md), [Bayesian Networks](Bayesian%20Networks.md)

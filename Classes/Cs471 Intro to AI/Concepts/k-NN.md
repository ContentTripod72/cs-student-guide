---
class: CS 471
unit: 7
scope: class
tags: [cs, concept]
---
Class: [Cs 471 Intro to AI](../Cs%20471%20Intro%20to%20AI.md)

k-nearest neighbors classifies a point by majority vote among its k closest training points. It has no real training phase, so the work happens at prediction time. Small k means low bias and high variance.

## Search for
- k-nearest neighbors
- choosing k
- Euclidean vs Manhattan distance
- distance-weighted k-NN
- curse of dimensionality

## Easy to mix up
Not the same as [k-means](K-Means%20Clustering.md). k-NN is supervised and votes, while k-means is unsupervised and groups. Scale the features first.

## Related
[Bias and Variance](Bias%20and%20Variance.md), [SVM](SVM.md), [Feature Engineering](Feature%20Engineering.md), [Retrieval-Augmented Generation](Retrieval-Augmented%20Generation.md)

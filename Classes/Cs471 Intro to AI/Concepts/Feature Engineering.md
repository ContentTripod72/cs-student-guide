---
class: CS 471
unit: 6
scope: class
tags: [cs, concept]
---
Class: [Cs 471 Intro to AI](../Cs%20471%20Intro%20to%20AI.md)

Turning raw data into inputs a model can use well. It includes standardization, min-max normalization, quantization (binning), one-hot and label encoding, and new features based on domain knowledge.

## Search for
- standardization vs normalization
- one-hot vs label encoding
- binning
- feature scaling
- log transform skewed data

## Easy to mix up
Label encoding implies an order (0 < 1 < 2). For categories with no order, one-hot is usually safer. Also, compute scaling values from the training data only.

## Related
[Exploratory Data Analysis](Exploratory%20Data%20Analysis.md), [k-NN](k-NN.md), [Tokens and Embeddings](Tokens%20and%20Embeddings.md)

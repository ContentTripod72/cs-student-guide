---
class: CS 471
unit: 8
scope: added
tags: [cs, concept]
---
Class: [Cs 471 Intro to AI](../Cs%20471%20Intro%20to%20AI.md)

How a neural network works out how much each weight contributed to the error. It applies the chain rule from the output layer backward, and gradient descent then uses the results to update the weights.

## Search for
- backpropagation explained
- chain rule computational graph
- automatic differentiation
- vanishing and exploding gradients

## Easy to mix up
Backpropagation computes the gradients. [Gradient Descent](Gradient%20Descent.md) uses them. They are two separate steps.

## Related
[Gradient Descent](Gradient%20Descent.md), [Dense Neural Networks](Dense%20Neural%20Networks.md), [Activation Functions](Activation%20Functions.md)

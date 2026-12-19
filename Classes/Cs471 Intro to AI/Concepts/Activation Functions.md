---
class: CS 471
unit: 8
scope: class
tags: [cs, concept]
---
Class: [Cs 471 Intro to AI](../Cs%20471%20Intro%20to%20AI.md)

The non-linear step after each layer. Without it, any number of layers collapses into a single linear model. Common choices are sigmoid, tanh, ReLU, leaky ReLU, ELU and maxout.

## Search for
- activation functions compared
- vanishing gradient
- dying ReLU
- leaky ReLU
- GELU

## Easy to mix up
Sigmoid is fine for a binary output, but in deep hidden layers it can cause vanishing gradients. ReLU is a common default there.

## Related
[Dense Neural Networks](Dense%20Neural%20Networks.md), [Backpropagation](Backpropagation.md), [RNN](RNN.md)

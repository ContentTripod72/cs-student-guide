---
class: CS 471
unit: 8
scope: class
tags: [cs, concept]
---
Class: [Cs 471 Intro to AI](../Cs%20471%20Intro%20to%20AI.md)

Models built on attention. Each token produces a Query, Key and Value. Query-Key similarity gives the attention weights, which combine the Values. All tokens are processed in parallel during training, avoiding the RNN's sequential bottleneck.

## Search for
- Attention Is All You Need
- self-attention
- multi-head attention
- positional encoding
- The Illustrated Transformer

## Easy to mix up
Attention alone ignores word order, so position information has to be added.

## Related
[RNN](RNN.md), [Tokens and Embeddings](Tokens%20and%20Embeddings.md), [Large Language Models](Large%20Language%20Models.md), [Vision Transformers](Vision%20Transformers.md)

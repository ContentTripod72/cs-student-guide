---
class: CS 471
unit: 7
scope: class
tags: [cs, concept]
---
Class: [Cs 471 Intro to AI](../Cs%20471%20Intro%20to%20AI.md)

Several expert models plus a gating network that decides, for each input, how much weight each expert gets. In the sparse version only the top experts run, which saves computation. Some modern LLMs use this.

## Search for
- mixture of experts explained
- gating network
- sparse MoE
- top-k routing LLM

## Easy to mix up
Bagging uses every model on every input. Sparse MoE picks a few experts for each input.

## Related
[Bagging and Boosting](Bagging%20and%20Boosting.md), [Large Language Models](Large%20Language%20Models.md)

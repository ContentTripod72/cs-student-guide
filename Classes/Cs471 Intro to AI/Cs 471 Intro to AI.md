---
class: CS 471
title: Intro to Artificial Intelligence
status: completed
tags: [class, cs]
---

# CS 471 Intro to AI

## My take
The hardest part was the math you do by hand, like [k-fold](Concepts/Model%20Selection%20and%20Cross-Validation.md) and especially [entropy](Concepts/Entropy%20and%20Information%20Gain.md). I focused on the concepts way more than remembering how to compute things, so practice both.

Definitely learn Python first and be proficient in it. I already was, and that helped a lot. I heard other people struggled with it for the first few weeks. You barely use Python in the CS major outside of this class, which is crazy to me. CSUSM does have [CS 321, Programming for Data Science](https://catalog.csusm.edu/preview_course_nopop.php?catoid=11&coid=43358&print=), which covers the basics.

I really enjoyed the final project, but don't procrastinate. I did, and my last weekend was really stressful, but I locked in and got it done.

## Who I watched
- [CS50's Introduction to AI with Python](https://youtu.be/WbzNRTTrX0g): my best friend for concepts. I watched these on cardio days too.

## Description
Introduces how intelligent systems are built: problem solving with search, game playing, knowledge representation, reasoning, planning, language processing and machine learning, with hands-on assignments. The section these notes come from spent most of its time on machine learning and deep learning.

**Helps to know first:** [CS 311](../Cs311%20Data%20Structures%20and%20Algorithms/Cs%20311%20Data%20Structures%20and%20Algorithms.md), basic statistics and some Python. Check the current catalog for the official prerequisites.

## How to use this guide
This is a map, not a textbook. Each note tells you what a topic is, **what to search for**, and what people often mix up.

1. Work through the units in order. If your class starts with machine learning, go to units 4 and 6 first.
2. Read the short note, then search the listed terms.
3. Move on when you can explain the topic in your own words.

Each topic is marked:
- **Class:** appeared in one student's lecture notes
- **Catalog:** named in the CSUSM course description, but not found in those notes
- **Extra:** common in AI courses elsewhere, such as Berkeley, Stanford and Purdue

> [!NOTE]
> **Not official course material**
>
> This comes from one student's notes plus added topics. Each professor covers different things, so follow your own syllabus.

## Topics

### 1. Foundations
*What AI is, where it came from, and its risks.*

- [History of AI](Concepts/History%20of%20AI.md) (Class)
- [Intelligent Agents](Concepts/Intelligent%20Agents.md) (Extra)
- [AI Ethics](Concepts/AI%20Ethics.md) (Class)
- [MP Neuron and Perceptron](Concepts/MP%20Neuron%20and%20Perceptron.md) (Class)

### 2. Search and problem solving
*Finding a good path, move or setting.*

- [Search Problems](Concepts/Search%20Problems.md) (Catalog)
- [Uninformed Search](Concepts/Uninformed%20Search.md) (Catalog)
- [Informed Search and A-Star](Concepts/Informed%20Search%20and%20A-Star.md) (Catalog)
- [Local Search](Concepts/Local%20Search.md) (Class)
- [Gradient Descent](Concepts/Gradient%20Descent.md) (Class)
- [Adversarial Search](Concepts/Adversarial%20Search.md) (Catalog)
- [Constraint Satisfaction Problems](Concepts/Constraint%20Satisfaction%20Problems.md) (Extra)

### 3. Knowledge and planning
*Storing facts and reasoning with them.*

- [Knowledge Representation](Concepts/Knowledge%20Representation.md) (Catalog)
- [Logical Reasoning](Concepts/Logical%20Reasoning.md) (Catalog)
- [Planning](Concepts/Planning.md) (Catalog)

### 4. Uncertainty
*Reasoning when you are not sure.*

- [Probability Basics](Concepts/Probability%20Basics.md) (Class)
- [Bayes' Rule](Concepts/Bayes%27%20Rule.md) (Class)
- [Naive Bayes](Concepts/Naive%20Bayes.md) (Class)
- [Maximum Likelihood Estimation](Concepts/Maximum%20Likelihood%20Estimation.md) (Class)
- [Bayesian Networks](Concepts/Bayesian%20Networks.md) (Extra)
- [Hidden Markov Models](Concepts/Hidden%20Markov%20Models.md) (Extra)

### 5. Making decisions over time
*Acting when results are uncertain.*

- [Markov Decision Processes](Concepts/Markov%20Decision%20Processes.md) (Extra)
- [Reinforcement Learning](Concepts/Reinforcement%20Learning.md) (Extra)

### 6. Machine learning basics
*The ideas every model depends on.*

- [Types of Machine Learning](Concepts/Types%20of%20Machine%20Learning.md) (Class)
- [Model Selection and Cross-Validation](Concepts/Model%20Selection%20and%20Cross-Validation.md) (Class)
- [Bias and Variance](Concepts/Bias%20and%20Variance.md) (Class)
- [Hyperparameter Tuning](Concepts/Hyperparameter%20Tuning.md) (Class)
- [Regularization](Concepts/Regularization.md) (Extra)
- [Evaluation Metrics](Concepts/Evaluation%20Metrics.md) (Class)
- [Exploratory Data Analysis](Concepts/Exploratory%20Data%20Analysis.md) (Class)
- [Feature Engineering](Concepts/Feature%20Engineering.md) (Class)
- [Imbalanced Data and Outliers](Concepts/Imbalanced%20Data%20and%20Outliers.md) (Class)
- [Machine Learning Project Workflow](Concepts/Machine%20Learning%20Project%20Workflow.md) (Class)

### 7. Machine learning models
*The main models and when each fits.*

- [Linear Regression](Concepts/Linear%20Regression.md) (Class)
- [Logistic Regression](Concepts/Logistic%20Regression.md) (Class)
- [k-NN](Concepts/k-NN.md) (Class)
- [K-Means Clustering](Concepts/K-Means%20Clustering.md) (Class)
- [Entropy and Information Gain](Concepts/Entropy%20and%20Information%20Gain.md) (Class)
- [Decision Trees](Concepts/Decision%20Trees.md) (Class)
- [SVM](Concepts/SVM.md) (Class)
- [Bagging and Boosting](Concepts/Bagging%20and%20Boosting.md) (Class)
- [Mixture of Experts](Concepts/Mixture%20of%20Experts.md) (Class)
- [Dimensionality Reduction](Concepts/Dimensionality%20Reduction.md) (Extra)

### 8. Deep learning
*Neural networks and their main designs.*

- [Deep Learning Overview](Concepts/Deep%20Learning%20Overview.md) (Class)
- [Dense Neural Networks](Concepts/Dense%20Neural%20Networks.md) (Class)
- [Activation Functions](Concepts/Activation%20Functions.md) (Class)
- [Backpropagation](Concepts/Backpropagation.md) (Extra)
- [CNN](Concepts/CNN.md) (Class)
- [RNN](Concepts/RNN.md) (Class)
- [LSTM and GRU](Concepts/LSTM%20and%20GRU.md) (Class)
- [Transformers](Concepts/Transformers.md) (Class)
- [Vision Transformers](Concepts/Vision%20Transformers.md) (Class)
- [Generative Models](Concepts/Generative%20Models.md) (Class)
- [Graph Neural Networks](Concepts/Graph%20Neural%20Networks.md) (Class)

### 9. Language
*Working with text.*

- [Natural Language Processing](Concepts/Natural%20Language%20Processing.md) (Catalog)
- [Tokens and Embeddings](Concepts/Tokens%20and%20Embeddings.md) (Class)
- [Large Language Models](Concepts/Large%20Language%20Models.md) (Extra)
- [Retrieval-Augmented Generation](Concepts/Retrieval-Augmented%20Generation.md) (Class)

## Which model should I look up?
| You want to | Start with |
|---|---|
| Predict a number | [Linear Regression](Concepts/Linear%20Regression.md) |
| Predict a category | [Logistic Regression](Concepts/Logistic%20Regression.md) or [Decision Trees](Concepts/Decision%20Trees.md) |
| Get strong results on a table of data | [Bagging and Boosting](Concepts/Bagging%20and%20Boosting.md) |
| Classify text simply | [Naive Bayes](Concepts/Naive%20Bayes.md) |
| Group unlabeled data | [K-Means Clustering](Concepts/K-Means%20Clustering.md) |
| Work with images | [CNN](Concepts/CNN.md) |
| Work with text | [Transformers](Concepts/Transformers.md) |
| Find a path | [Informed Search and A-Star](Concepts/Informed%20Search%20and%20A-Star.md) |
| Play a game against an opponent | [Adversarial Search](Concepts/Adversarial%20Search.md) |
| Learn from rewards | [Reinforcement Learning](Concepts/Reinforcement%20Learning.md) |

## Example project
- [Forest Fire Linear Regression](../../Projects/Forest%20Fire%20Linear%20Regression.md)

## Not sure about
- Topics from the end of the class: the lecture notes stop before then
- The official syllabus and learning objectives: not found

## Sources for the topic list
- One student's lecture notes
- [CSUSM CS 471 course description](https://www.coursicle.com/csusm/courses/CS/471/)
- [Berkeley CS 188](https://inst.eecs.berkeley.edu/~cs188/assets/cs188-syllabus-print-version.pdf)
- [Stanford CS 221](https://stanford-cs221.github.io/autumn2025)
- [Purdue CS 471](https://mingyin.org/CS471/Fall2025/calendar.html)

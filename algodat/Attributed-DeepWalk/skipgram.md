---
title: Skip-Gram model
---


# Theoretical Background

## Skip-gram Model (Word2Vec-style)

* **Goal**: Learn vector embeddings for nodes (or words) by predicting surrounding context nodes given a center node.
* **Key Idea**: For a given center node $`c`$ in a sequence (or random walk), the model predicts the nodes within a specified window around $`c`$. Each (center, context) pair forms a training example.
* **Training Objective**: For each pair $`(c, o)`$
  * Increase the dot product $`\mathbf{v}_c \cdot \mathbf{v}_o`$ for a true context node o (positive pair).
  * Decrease the dot product $`\mathbf{v}_c \cdot \mathbf{v}_n`$ for a set of negative samples $`n`$ (nodes not in the context).

## Negative Sampling

* **Problem**: A full softmax over all nodes is computationally expensive.
 * The DeepWalk paper proposes using a hierarchical softmax but later methods (e. g.) node2vec use negative sampling instead. This also much simpler to implement.
* **Solution**: Instead, update only the positive example and a small number ($`k`$) of negative examples per training instance.
* **Loss Function**: The objective for a single pair $`(c, o)`$with negative samples is given by

```math
\log \sigma(\mathbf{v}_c \cdot \mathbf{v}_o)+ \sum_{n \in \text{negatives}} \log \sigma(-\mathbf{v}_c \cdot \mathbf{v}_n)
```

where $`\sigma(x)=\frac{1}{1+e^{-x}}`$. This objective is typically minimized as the negative log-likelihood.

## DeepWalk Integration

* **Context**: DeepWalk generates random walks on graphs. Each walk is treated like a sentence, and nodes are analogous to words.
* **Application**: The skip-gram model is applied to these walks to learn node embeddings that capture the graph structure.
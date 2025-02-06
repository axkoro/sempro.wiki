---
title: Skip-Gram model
---
# Theoretical Background

## Skip-gram Model (Word2Vec-style)

- **Goal**: Learn vector embeddings for nodes (or words) by predicting surrounding context nodes given a center node.
- **Key Idea**: For a given center node $<span dir="">c</span>$ in a sequence (or random walk), the model predicts the nodes within a specified window around $<span dir="">c</span>$. Each (center, context) pair forms a training example.
- **Training Objective**: For each pair $<span dir="">(c, o)</span>$
  - Increase the dot product $<span dir="">\\mathbf{v}\_c \\cdot \\mathbf{v}\_o</span>$ for a true context node <span dir="">o</span> (positive pair).
  - Decrease the dot product $<span dir="">\\mathbf{v}\_c \\cdot \\mathbf{v}\_n</span>$ for a set of negative samples $<span dir="">n</span>$ (nodes not in the context).

## Negative Sampling

- **Problem**: A full softmax over all nodes is computationally expensive.
- **Solution**: Instead, update only the positive example and a small number ($<span dir="">k</span>$) of negative examples per training instance.
- **Loss Function**: The objective for a single pair $<span dir="">(c, o)</span>$ with negative samples is given by

$<span dir="">\\log \\sigma(\\mathbf{v}\_c \\cdot \\mathbf{v}\_o)+ \\sum\_{n \\in \\text{negatives}} \\log \\sigma(-\\mathbf{v}\_c \\cdot \\mathbf{v}\_n)</span>$

where $<span dir="">\\sigma(x)=\\frac{1}{1+e^{-x}}</span>$. This objective is typically minimized as the negative log-likelihood.

## DeepWalk Integration

- **Context**:\
  DeepWalk generates random walks on graphs. Each walk is treated like a sentence, and nodes are analogous to words.
- **Application**:\
  The skip-gram model is applied to these walks to learn node embeddings that capture the graph structure.
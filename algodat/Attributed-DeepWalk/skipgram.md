---
title: Skip-Gram model
---







# Theoretical Background

## Skip-gram Model (Word2Vec-style)

* **Goal**: Learn vector embeddings for nodes by training a neural network to predict surrounding nodes in a Random Walk given a center node (so-called "context nodes").
  * Originally, the paper did this for words and sentences instead of nodes and random walks.
* **Key Idea**: For a given center node in a random walk, the model predicts the nodes within a specified window around. Each (center, context) pair forms a training example.
* **Model**: The model consists of only one hidden layer.
<details><summary>The Model</summary>
![Model](uploads/deb430bab61c2eca9b41cdf303bdefaf/Model.jpg)
</details>
<details><summary>Forward Pass (using negative sampling optimization)</summary>
![Forward_Pass](uploads/7d29c2a714510692948c5fa4ac9477a0/Forward_Pass.jpg)
</details>

## Optimization: Negative Sampling

* **Problem**: A full softmax over the entire output vector is computationally expensive.
  * The DeepWalk paper proposes using a hierarchical softmax but later methods (e. g.) node2vec use negative sampling instead. This also much simpler to implement.
* **Solution**: Instead, update only:
  * the weights corresponding to the output component of the true ("positive") result, and
  * the weights corresponding to a small number ($`k`$) of nodes that shouldn't have been predicted by the model ("negative") per training instance.
* **Loss Function**: The training objective for a single pair $`(c, o)`$ with negative samples is given by

```math
\log \sigma(\mathbf{v}'_o \cdot \mathbf{v}_c)+ \sum_{n \in \text{negatives}} \log \sigma(-\mathbf{v}'_n \cdot \mathbf{v}_c)
```

   where $`\sigma(x)=\frac{1}{1+e^{-x}}`$.

* Sources: [original paper](https://arxiv.org/pdf/1402.3722), [simple explanation](https://mccormickml.com/2017/01/11/word2vec-tutorial-part-2-negative-sampling/)
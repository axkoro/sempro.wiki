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


## Forward Pass (using negative sampling optimization)
![Forward_Pass](uploads/7d29c2a714510692948c5fa4ac9477a0/Forward_Pass.jpg)

## Backpropagation

### Derivation of Gradients for the SkipGram Model with Negative Sampling

We start from the objective for a given center word vector $`v_c`$,
a positive (target) output vector $`v'_o`$, and a set of negative samples with output vectors $`v'_n`$:

```math
J = \log \sigma\bigl(v'_o \cdot v_c\bigr)
  + \sum_{n \in \text{negatives}} \log \sigma\bigl(-v'_n \cdot v_c\bigr),
```

where the sigmoid function is defined as

```math
\sigma(x) = \frac{1}{1 + e^{-x}}.
```

1. **Gradient with Respect to $`v'_o`$**

Focus on the positive term:

```math
f(v'_o) = \log \sigma\bigl(v'_o \cdot v_c\bigr).
```

Let

```math
x = v'_o \cdot v_c.
```

Then, using

```math
\frac{d}{dx} \log \sigma(x) = 1 - \sigma(x),
```

the chain rule gives:

```math
\frac{\partial f}{\partial v'_o} 
  = (1 - \sigma(x))\, \frac{\partial x}{\partial v'_o}
  = \bigl(1 - \sigma(v'_o \cdot v_c)\bigr) \, v_c.
```

Thus,

```math
\boxed{
\frac{\partial J}{\partial v'_o} = \bigl(1 - \sigma(v'_o \cdot v_c)\bigr) \, v_c.
}
```

2. **Gradient with Respect to Each Negative Sample $`v'_n`$**

For a negative sample, consider:

```math
g(v'_n) = \log \sigma\bigl(-v'_n \cdot v_c\bigr).
```

Let

```math
y = -v'_n \cdot v_c.
```

Then,

```math
\frac{d}{dy} \log \sigma(y) = 1 - \sigma(y).
```

Applying the chain rule:

```math
\frac{\partial g}{\partial v'_n} 
  = (1 - \sigma(y)) \, \frac{\partial y}{\partial v'_n}
  = (1 - \sigma(-v'_n \cdot v_c))\, \bigl(-v_c\bigr).
```

Since

```math
\sigma(-x) = 1 - \sigma(x) \quad \Longrightarrow \quad 1 - \sigma(-x) = \sigma(x),
```

we have:

```math
\boxed{
\frac{\partial J}{\partial v'_n} = -\sigma\bigl(v'_n \cdot v_c\bigr) \, v_c.
}
```

3. **Gradient with Respect to $`v_c`$**

The center word vector $`v_c`$ appears in both positive and negative terms.

- *From the positive term*:

```math
\frac{\partial}{\partial v_c} \log \sigma\bigl(v'_o \cdot v_c\bigr)
  = \bigl(1 - \sigma(v'_o \cdot v_c)\bigr) \, v'_o.
```

- *From each negative term*:

```math
\frac{\partial}{\partial v_c} \log \sigma\bigl(-v'_n \cdot v_c\bigr)
  = (1 - \sigma(-v'_n \cdot v_c)) \, \frac{\partial (-v'_n \cdot v_c)}{\partial v_c}.
```

Since

```math
\frac{\partial (-v'_n \cdot v_c)}{\partial v_c} = -v'_n,
```

and using

```math
1 - \sigma(-v'_n \cdot v_c) = \sigma(v'_n \cdot v_c),
```

it follows that:

```math
\frac{\partial}{\partial v_c} \log \sigma\bigl(-v'_n \cdot v_c\bigr)
  = -\sigma\bigl(v'_n \cdot v_c\bigr) \, v'_n.
```

Summing over all terms:

```math
\boxed{
\frac{\partial J}{\partial v_c} 
  = \bigl(1 - \sigma(v'_o \cdot v_c)\bigr) \, v'_o 
    - \sum_{n \in \text{negatives}} \sigma\bigl(v'_n \cdot v_c\bigr) \, v'_n.
}
```

**Summary of the Gradients:**

- **Positive output vector $`v'_o`$:**

```math
\frac{\partial J}{\partial v'_o} = \bigl(1 - \sigma(v'_o \cdot v_c)\bigr) \, v_c.
```

- **Negative sample vector $`v'_n`$:**

```math
\frac{\partial J}{\partial v'_n} = -\sigma\bigl(v'_n \cdot v_c\bigr) \, v_c.
```

- **Center word vector $`v_c`$:**

```math
\frac{\partial J}{\partial v_c} 
  = \bigl(1 - \sigma(v'_o \cdot v_c)\bigr) \, v'_o 
    - \sum_{n \in \text{negatives}} \sigma\bigl(v'_n \cdot v_c\bigr) \, v'_n.
```

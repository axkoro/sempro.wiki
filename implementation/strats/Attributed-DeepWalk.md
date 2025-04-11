# Algorithm

1. Calculate edge weights based on feature similarity and structural similarity → [[EdgeWeightCalculator]]
2. Perform random walks (that take these edge weights into account) → [[RandomWalkGenerator]]
3. Generate node embeddings by training the Skip-gram model (using the random walk results) → [[SkipGram]]
4. Impute missing features using nodes that have similar embeddings → [[Imputation Using Embeddings]]

Source: [original paper](https://link.springer.com/article/10.1007/s00607-021-00982-2) & lecture slides

# Parameters

1. Calculating the edge weights
   * `no_edge_weights`
   * `fusion_coefficient`
     * Typical values: 0.5-0.6[^1]
2. Random Walks
   * `walk_length`
     * Typical values: 80[<sup>1</sup>](#fn-1), 10-80[^2]
   * `num_walks`
     * Typical values: 10[<sup>1</sup>](#fn-1), 1-50[<sup>2</sup>](#fn-2)
3. Training the Skip-gram model
   * `embedding_size`
     * Typical values: 128[<sup>1</sup>](#fn-1)[<sup>2</sup>](#fn-2), 32-256[<sup>2</sup>](#fn-2)
   * `context_window`
     * Typical values: 10[<sup>1</sup>](#fn-1)[<sup>2</sup>](#fn-2)
   * `num_negative_samples`
     * Typical values: 5–20 and 2-5 for "large" datasets[^3]
   * `smoothing_exponent`
     * Typical values: 0.75[<sup>3</sup>](#fn-3)
     * Actually, the distribution from which the negative samples are drawn is itself a parameter.
       * The _unigram distribution_ with an exponent of 3/4 outperformed other distributions in Word2vec[<sup>3</sup>](#fn-3).
       * Our way of actually _measuring_ the distribution and then smoothing it by exponentiating is probably more accurate (but also more expensive).
   * `num_epochs`
     * Typical values: 1[<sup>1</sup>](#fn-1)[<sup>2</sup>](#fn-2), 1-3[^4]
   * `learning_rate`
     * Typical values: 2.5 %[<sup>2</sup>](#fn-2)[<sup>4</sup>](#fn-4)
4. Imputing features
   * `top_similar`
   * `similarity_metric`
     * Choices: "cosine" or "dot_product"

### Potential parameters & tuning

1. How to use the embeddings for imputation
   * Find the k most similar neighbors and use their features
     * What similarity metric to use for the node embeddings
       * dot product
       * **cosine similarity**
       * euclidian distance
     * How to use the features
       * average
       * **weighted average**, e.g. $`f_i = \frac{\sum_{j \in N(i)} \text{sim}(i,j) \cdot f_j}{\sum_{j \in N(i)} \text{sim}(i,j)}`$
   * Train a model that predicts features based on node embeddings
     * Perform supervised training using the subset of nodes where the features are observed
2. Somehow increase the features influence on the embeddings
   * Within SkipGram
     * **Before starting the training, initialize the embedding vectors with the feature vectors** (scaled to the correct dimension of course)
     * Add a term to the cost function that penalizes differences in embedding vectors between nodes with similar features
       * This could use the precomputed feature similarity values (from EdgeWeightCalculator) for determining the cost
   * Within Random Walks
     * make it over-proportionally more likely to visit a node if the edge-weight is high (not just linearly)
3. Tune Random Walks
   * dynamically adjust transition probabilities
     * e.g. make it less like to revisit a node you came from (like in node2vec)
4. Add an additional smoothing step after the imputation
   * E.g. like where each (missing) feature is iteratively smoothed like this $`f_i^{(t+1)} = \alpha \, f_i^{(t)} + (1-\alpha) \frac{\sum_{j \in N(i)} \text{sim}(i,j) \, f_j^{(t)}}{\sum_{j \in N(i)} \text{sim}(i,j)}`$
   * Non-missing features may or may not be fixed here

[^1]: [Attributed DeepWalk paper](https://link.springer.com/article/10.1007/s00607-021-00982-2e) [:leftwards_arrow_with_hook:<sup>2</sup>](#fnref-1-2) [:leftwards_arrow_with_hook:<sup>3</sup>](#fnref-1-3) [:leftwards_arrow_with_hook:<sup>4</sup>](#fnref-1-4) [:leftwards_arrow_with_hook:<sup>5</sup>](#fnref-1-5) [:leftwards_arrow_with_hook:<sup>6</sup>](#fnref-1-6)

[^2]: [DeepWalk paper](https://arxiv.org/abs/1403.6652) [:leftwards_arrow_with_hook:<sup>2</sup>](#fnref-2-2) [:leftwards_arrow_with_hook:<sup>3</sup>](#fnref-2-3) [:leftwards_arrow_with_hook:<sup>4</sup>](#fnref-2-4) [:leftwards_arrow_with_hook:<sup>5</sup>](#fnref-2-5) [:leftwards_arrow_with_hook:<sup>6</sup>](#fnref-2-6) [:leftwards_arrow_with_hook:<sup>7</sup>](#fnref-2-7)

[^3]: [Negative Sampling paper](https://arxiv.org/abs/1310.4546) [:leftwards_arrow_with_hook:<sup>2</sup>](#fnref-3-2) [:leftwards_arrow_with_hook:<sup>3</sup>](#fnref-3-3)

[^4]: [Word2vec paper](https://arxiv.org/pdf/1301.3781) [:leftwards_arrow_with_hook:<sup>2</sup>](#fnref-4-2)

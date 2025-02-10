# Algorithm

1. Calculate edge weights based on feature similarity and structural similarity
2. Perform random walks (that take these edge weights into account)
3. Generate node embeddings by training the Skip-gram model (using the random walk results)
4. Impute missing features using nodes that have similar embeddings

Source: [original paper](https://link.springer.com/article/10.1007/s00607-021-00982-2) & lecture slides

# Parameters

1. Calculating the edge weights
   * `fusion_coefficient`
     * Typical values: between 0.5 and 0.6[^1]
2. Random Walks
   * `walk_length`
     * Typical values: 80[^1]
   * `num_walks`
     * Typical values: 10[^1]
3. Training the Skip-gram model
   * `embedding_size`
     * Typical values: 128[^1]
   * `context_window`
     * Typical values: 10[^1]
   * `num_negative_samples`
     * Typical values: 
   * `smoothing_exponent`
     * Typical values: 
   * `num_epochs`
     * Typical values: 1[^1]
   * `learning_rate`
     * Typical values: 
4. Imputing features
   * TODO


[^1]: Berahmand, K., Nasiri, E., Rostami, M. et al. A modified DeepWalk method for link prediction in attributed social network. Computing 103, 2227–2249 ([2021](https://link.springer.com/article/10.1007/s00607-021-00982-2e)).
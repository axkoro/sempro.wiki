# Algorithm

1. Calculate edge weights based on feature similarity and structural similarity
2. Perform random walks (that take these edge weights into account)
3. Generate node embeddings by training the Skip-gram model (using the random walk results)
4. Impute missing features using nodes that have similar embeddings

Source: [original paper](https://link.springer.com/article/10.1007/s00607-021-00982-2) & lecture slides

# Parameters

1. Calculating the edge weights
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
     * Typical values: 2,5 %[<sup>2</sup>](#fn-2)[<sup>4</sup>](#fn-4)
4. Imputing features
   * TODO

[^1]: [Attributed DeepWalk paper](https://link.springer.com/article/10.1007/s00607-021-00982-2e) [:leftwards_arrow_with_hook:<sup>2</sup>](#fnref-1-2) [:leftwards_arrow_with_hook:<sup>3</sup>](#fnref-1-3) [:leftwards_arrow_with_hook:<sup>4</sup>](#fnref-1-4) [:leftwards_arrow_with_hook:<sup>5</sup>](#fnref-1-5) [:leftwards_arrow_with_hook:<sup>6</sup>](#fnref-1-6)

[^2]: [DeepWalk paper](https://arxiv.org/abs/1403.6652) [:leftwards_arrow_with_hook:<sup>2</sup>](#fnref-2-2) [:leftwards_arrow_with_hook:<sup>3</sup>](#fnref-2-3) [:leftwards_arrow_with_hook:<sup>4</sup>](#fnref-2-4) [:leftwards_arrow_with_hook:<sup>5</sup>](#fnref-2-5) [:leftwards_arrow_with_hook:<sup>6</sup>](#fnref-2-6) [:leftwards_arrow_with_hook:<sup>7</sup>](#fnref-2-7)

[^3]: [Negative Sampling paper](https://arxiv.org/abs/1310.4546) [:leftwards_arrow_with_hook:<sup>2</sup>](#fnref-3-2) [:leftwards_arrow_with_hook:<sup>3</sup>](#fnref-3-3)

[^4]: [Word2vec paper](https://arxiv.org/pdf/1301.3781) [:leftwards_arrow_with_hook:<sup>2</sup>](#fnref-4-2)

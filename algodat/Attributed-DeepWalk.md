### Algorithm

1. Calculate edge weights based on feature similarity and structural similarity
2. Perform random walks (that take these edge weights into account)
3. Generate node embeddings using stochastic gradient descent (from the random walk results)
4. Impute missing features using nodes that have similar embeddings

Source: [original paper](https://link.springer.com/article/10.1007/s00607-021-00982-2) & lecture slides
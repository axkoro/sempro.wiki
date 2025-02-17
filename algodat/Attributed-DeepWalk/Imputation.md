### How to impute from node embeddings?

- **Take the (weighted) average of a feature from the k nearest neighbours**
- Train a classifier / regression model to predict the value of a feature from a node embedding
  - Use nodes where the feature is present to train the model (supervised)

### How to find nearest neighbours _efficiently_?
* kd-Trees
  * Only feasible up to dimensions ~30 (we have 32-256)
* HNSW - Hierarchical Navigable Small World
  * Probably the best method
  * Too complex to implement
    * [Open-Source-Implementierung](https://github.com/nmslib/hnswlib) has at least 1400 lines of code
* **LSH** - Locality-sensitive hashing
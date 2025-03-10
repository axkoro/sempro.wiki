---
title: CLI Documentation
---
# CLI Tool Usage Documentation

This CLI tool performs graph data imputation using one of three strategies: **kNN**, **Community**, or **Attributed DeepWalk**. It also supports evaluation of imputation quality (with an option to train a neural network for downstream evaluation) and timing of major processing steps.

## Usage Examples

### Using a Pre-configured Dataset
```bash
graph-impute --strategy knn --dataset amazon
```
*Loads file paths from `datasets.yaml` for the `amazon` dataset and applies KNN imputation.*

### Using Custom File Paths
```bash
graph-impute --strategy deepwalk --edges path/to/edges.txt --features path/to/features.txt
```
*Specifies custom file paths and applies DeepWalk imputation.*

### Enabling Evaluation, Timing, and Training
```bash
graph-impute --strategy community --dataset amazon --evaluate --time --train
```
*Uses the `amazon` dataset, performs community-based imputation, evaluates results, prints timing details, and trains a neural network to assess downstream task quality.*

## Command-Line Arguments

### General Options
- **`--strategy`** (required):  
  Choose the imputation strategy. Options: `knn`, `community`, `deepwalk`.

- **`--dataset`**:  
  Pre-configured dataset name (e.g., `"amazon"`). When provided, file paths for edges and features are loaded from the config.

- **`--edges`**:  
  File path for edge data.

- **`--features`**:  
  File path for feature data.

- **`--output`**:  
  File path to store imputed features. *(Default: `./imputed_features.txt`)*

- **`--feature-type`**:  
  Data type for features. Options: `bool`, `int`, `float`. *(Default: `float`)*

- **`--config`**:  
  YAML file mapping dataset names to file paths. *(Default: `./datasets.yaml`)*

### Evaluation Options
- **`--evaluate`**:  
  Evaluate the quality of imputed features.

- **`--reference`**:  
  Reference data file path for evaluation.

- **`--train`**:  
  Train a neural network using the imputed data to evaluate downstream task quality. Has to be passed in combination with `--evaluate`.

- **`--time`**:  
  Print timing for major processing steps.

### KNN Imputer Options
- **`--k`**:  
  The number of neighbors to use for KNN imputation (or number of hops if `--use-k-hop` is set). *(Default: `100`)*

- **`--use-k-hop`**:  
  Use neighbors within k hops instead of the k nearest (for KNN imputation). *(Default: `False`)*

### Community Imputer Options
- **`--community-algorithm`**:  
  Algorithm for community detection (e.g., `louvain`). *(Default: `"louvain"`)*

- **`--max-levels`**:  
  Maximum number of coarsening levels for the Louvain method. *(Default: `10`)*

- **`--max-iterations`**:  
  Maximum number of iterations per coarsening level. *(Default: `50`)*

- **`--tolerance`**:  
  Minimum improvement in modularity required to proceed with the next iteration. *(Default: `1e-4`)*

### DeepWalk Imputer Options
- **`--no-edge-weights`**:  
  Flag to skip the edge weight preprocessing step. *(Default: `False`)*

- **`--fusion-coefficient`**:  
  Fusion coefficient for DeepWalk imputation. *(Default: `0.6`)*

- **`--walk-length`**:  
  Length of each random walk. *(Default: `80`)*

- **`--num-walks`**:  
  Number of walks per node. *(Default: `10`)*

- **`--embedding-size`**:  
  Size of the embedding vector. *(Default: `128`)*

- **`--context-window`**:  
  Context window size for embedding learning. *(Default: `10`)*

- **`--num-negative-samples`**:  
  Number of negative samples per positive sample. *(Default: `10`)*

- **`--smoothing-exponent`**:  
  Smoothing exponent for the sampling distribution. *(Default: `0.75`)*

- **`--num-epochs`**:  
  Number of training epochs. *(Default: `1`)*

- **`--learning-rate`**:  
  Learning rate for the optimizer. *(Default: `0.025`)*

- **`--top-similar`**:  
  Number of most similar nodes (based on DeepWalk embeddings) to use for imputation. *(Default: `10`)*

- **`--similarity-metric`**:  
  Similarity metric to compare node embeddings. *(Default: `"cosine"`)*

## The `datasets.yaml` Config

Each dataset is defined as a top-level key with a custom name (e.g., "amazon"). For each dataset, specify:
- **feature_type:** the data type of features (e.g., bool, float, int).
- **edges:** path to the file containing edge data.
- **features:** path to the file containing feature data.
- **reference:** (optional) path to the reference features file; include this only if you plan to use the `--evaluate` flag.

The file uses YAML format, where each dataset key maps to its properties.

### Example Config

```yaml
amazon:
  feature_type: bool
  edges: ./data/input/amazon_edges.txt
  features: ./data/input/amazon_features.txt
  reference: ./data/reference/amazon_features.txt

amazon_fraud:
  feature_type: float
  edges: ./data/input/amazon_fraud_edges.txt
  features: ./data/input/amazon_fraud_features.txt
```
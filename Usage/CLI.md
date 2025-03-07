---
title: CLI Documentation
---



# CLI Tool Usage Documentation

This CLI tool performs graph data imputation using one of three strategies: **kNN**, **Community**, or **Attributed DeepWalk**. It supports evaluation of imputation quality and timing of processing steps.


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

### Enabling Evaluation and Timing
```bash
graph-impute --strategy community --dataset amazon --evaluate --time
```
*Uses the `amazon` dataset, performs community-based imputation, evaluates results, and prints timing details.*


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

- **`--time`**:  
  Print timing for processing steps.

### KNN Imputer Options
- **`--depth`**:  
  Recursion depth for KNN imputation. *(Default: `2`)*

### Community Imputer Options
- **`--community-algorithm`**:  
  Algorithm for community detection (e.g., `louvain`). *(Default: `louvain`)*
- **`--max-levels`**:  
  The maximum number of coarsening levels for the Louvain method. *(Default: `10`)*
- **`--max-iterations`**:  
  The maximum number of iterations in each coarsening level of the Louvain method. *(Default: `50`)*
- **`--tolerance`**:  
  The minimum improvement in modularity required to continue with the next iteration within the Louvain method. *(Default: `1e-4`)*

### DeepWalk Imputer Options
- **`--fusion-coefficient`**:  
  Fusion coefficient for imputation. *(Default: `0.6`)*

- **`--walk-length`**:  
  Length of each random walk. *(Default: `40`)*

- **`--num-walks`**:  
  Number of walks per node. *(Default: `10`)*

- **`--embedding-size`**:  
  Size of the embedding vector. *(Default: `128`)*

- **`--context-window`**:  
  Context window size for embedding learning. *(Default: `10`)*

- **`--num-negative-samples`**:  
  Number of negative samples per positive sample. *(Default: `10`)*

- **`--smoothing-exponent`**:  
  Smoothing exponent for sampling distribution. *(Default: `0.75`)*

- **`--num-epochs`**:  
  Number of training epochs. *(Default: `5`)*

- **`--learning-rate`**:  
  Learning rate for the optimizer. *(Default: `0.025`)*


# The `datasets.yaml` Config

Each dataset is defined as a top-level key with a custom name (e.g., "amazon"). For each dataset, you specify:
- **feature_type:** the data type of features (e.g., bool, float, int).
- **edges:** path to the file containing edge data.
- **features:** path to the file containing feature data.
- **reference:** (optional) path to the reference features file; include this only if you plan to use the "--evaluate" flag.

The file uses YAML format, where each dataset key maps to its set of properties.

### Example config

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
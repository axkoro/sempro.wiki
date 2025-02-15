* How to use the CLI tool? → [[CLI documentation]]
* How to use the package in Python? → [[API documentation]]
* What do the input files have to look like? → [[Input files]]

# Python API

TODO

### Example API Usage

```python
# Load graph
graph = Graph("path/to/edges.txt", "path/to/features.txt", feature_type=float)

# Create imputer via factory function and optionally pass additional parameters
imputer = create_imputer("knn", graph, depth=3)

# Impute missing features (in-place on the Graph that was passed)
imputer.impute()

# Optionally, evaluate imputation
metrics = evaluate_imputation(graph, "path/to/reference.txt")
print(metrics)

# Save results
graph.save("path/to/imputed_features.txt")
```

# Input files

- Assumptions about the Graph
  - undirected / symmetric
  - no self-loops
  - node numbering: 0..n
    - all nodes in this range will be assumed to exist (i.e. $`V=\{0,2,3,4\}`$ is not possible)
- Edges file
  - Edge list format
  - Ordering
  - Symmetric Graph
  - Example:
- Features file
  - Ordering
  - Each node must have a corresponding line that specifies the features
  - Labels
  - Separators tabs, spaces and commas
  - Missing features → #
  - Example:
 

# The `datasets.json` Config

- maps dataset names (such as "amazon") to paths for the edges, features (and optionally references) files
- TODO
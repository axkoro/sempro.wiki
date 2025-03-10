---
title: API Documentation
---



# Python API

### Example Usage

```python
edges_path = "path/to/edges.txt"
features_path = "path/to/features.txt"
reference_path = "path/to/reference_features.txt"
output_path = "path/to/imputed_features.txt"

graph = Graph.load(edges_path, features_path, feature_type=float)

imputer = create_imputer("knn", graph, k=150, use_k_hops=false)

imputer.impute()

graph.save(output_path)
metrics = evaluate_imputed_features_file(
    imputed_features_path=output_path,
    reference_path=reference_path,
    input_features_path=features_path
)

print(metrics)
```

### API

TODO
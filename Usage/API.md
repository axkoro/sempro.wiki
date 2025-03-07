---
title: API Documentation
---

# Python API

### Example Usage

```python
graph = Graph("path/to/edges.txt", "path/to/features.txt", feature_type=float)

imputer = create_imputer("knn", graph, depth=3)

imputer.impute()

output_path = "path/to/imputed_features.txt"
graph.save(output_path)
evaluate_imputed_features_file(output_path)

metrics = evaluate_imputed_graph(graph, "path/to/reference.txt")
print(metrics)
```

### API

TODO
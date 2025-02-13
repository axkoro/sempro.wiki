# CLI
```bash
graph-impute --strategy [knn|community|deepwalk] [--dataset NAME] [--edges PATH] [--features PATH] [--output PATH] [--feature-type [bool|int|float]] [--evaluate] [--reference REFERENCE_PATH] [--time] [--config PATH]
```

### Flags

- `strategy`: the imputation strategy to use.
- `dataset` (optional): name of a pre-configured dataset (e.g., "amazon").  
  - When provided, the program will scan the working directory for a configuration file (default: `datasets.json` or similar) that maps dataset names to their file paths.
  - The preset file paths (for edges, features, and evaluation) will override the defaults for `--edges`, `--features`, and `--evaluate`.
- `edges` (optional): path to the file containing the edge data (see formatting specification).
  - Default: searches working directory for a "*edges.txt" file.
- `features` (optional): path to the file containing the feature data (see formatting specification).
  - Default: searches working directory for a "*features.txt" file.
- `output` (optional): path to the file where the imputed feature data should be stored.
  - The file will be created or you'll be prompted to overwrite if it already exists.
  - Default: `./imputed_features.txt`.
- `feature-type` (optional): the data type of the features in the graph.
  - The imputed features will match this data type.
  - Default: determined by iterating over the entire feature file (this might take some time).
- `evaluate` (optional): evaluate the quality of the imputed features using reference features provided either by the config or via the `reference` flag.
- `reference` (optional): specifies the path to the reference data with which the imputed features will be evaluated when `--evaluate` is passed
- `time` (optional): time all major substeps of the process (e.g., loading the graph, detecting communities for the community strategy, imputing the features, printing to file, etc.).
- `config` (optional): specify an alternative path for the configuration file that maps dataset names to file paths.
  - Default: searches the working directory for a config file (e.g., `datasets.json`).


# Python API

### 1. Graph Class

This class wraps the C++ graph (templated on the feature type) and handles file loading/saving.

```python
from typing import Union, Type

class Graph:
    def __init__(self, edges_file: str, features_file: str, feature_type: Union[Type[float], Type[int], Type[bool]]):
        """
        Loads a graph from the given edge and feature files.
        The underlying C++ implementation is selected based on feature_type.
        """
        # Wrap C++ Graph constructor, e.g., using pybind11
        self._cpp_graph = load_cpp_graph(edges_file, features_file, feature_type)
    
    def save(self, output_file: str) -> None:
        """Saves the (imputed) graph to a file."""
        self._cpp_graph.save(output_file)
```

*Note:* `load_cpp_graph` is a hypothetical binding function to create the C++ graph instance.

---

### 2. Imputer Base Class & Concrete Strategies

Define an abstract imputer with a standard `impute()` method. Each strategy subclass implements its own logic by calling the respective C++ function.

```python
from abc import ABC, abstractmethod

class BaseImputer(ABC):
    def __init__(self, graph: Graph):
        self.graph = graph

    @abstractmethod
    def impute(self) -> Graph:
        """
        Impute missing node features and return a new Graph with imputed data.
        """
        pass

class KNNImputer(BaseImputer):
    def impute(self) -> Graph:
        # Call the C++ KNN imputation routine
        imputed_cpp_graph = cpp_knn_impute(self.graph._cpp_graph)
        return Graph.from_cpp(imputed_cpp_graph)

class CommunityImputer(BaseImputer):
    def impute(self) -> Graph:
        # Call the C++ community detection based imputation
        imputed_cpp_graph = cpp_community_impute(self.graph._cpp_graph)
        return Graph.from_cpp(imputed_cpp_graph)

class DeepWalkImputer(BaseImputer):
    def impute(self) -> Graph:
        # Call the C++ deepwalk-based imputation
        imputed_cpp_graph = cpp_deepwalk_impute(self.graph._cpp_graph)
        return Graph.from_cpp(imputed_cpp_graph)
```

*Note:*  
- The helper method `Graph.from_cpp(...)` would wrap an existing C++ graph object.
- Functions like `cpp_knn_impute`, `cpp_community_impute`, and `cpp_deepwalk_impute` are assumed binding functions that interface with your C++ code.

---

### 3. Imputer Factory Function

A helper to create the appropriate imputer from a strategy name.

```python
def create_imputer(strategy: str, graph: Graph) -> BaseImputer:
    strategy = strategy.lower()
    if strategy == "knn":
        return KNNImputer(graph)
    elif strategy == "community":
        return CommunityImputer(graph)
    elif strategy == "deepwalk":
        return DeepWalkImputer(graph)
    else:
        raise ValueError(f"Unknown strategy: {strategy}")
```

---

### 4. Optional Helpers for Evaluation & Config Management

You might add utility functions for tasks like evaluation and loading datasets from a config file.

```python
def evaluate_imputation(imputed: Graph, reference_file: str) -> dict:
    """
    Evaluates the imputed features against reference data.
    Returns metrics (e.g., accuracy, RMSE, etc.)
    """
    reference = load_reference_data(reference_file)
    return cpp_evaluate(imputed._cpp_graph, reference)

def load_dataset_config(dataset: str, config_path: str = "datasets.json") -> dict:
    """
    Loads dataset paths (edges, features, [reference]) from a JSON config.
    """
    import json
    with open(config_path) as f:
        config = json.load(f)
    return config.get(dataset, {})
```

---

### 5. Example API Usage

```python
# Load graph (directly from files or using a config)
graph = Graph("path/to/edges.txt", "path/to/features.txt", feature_type=float)

# Create imputer via factory function
imputer = create_imputer("knn", graph)

# Impute missing features
imputed_graph = imputer.impute()

# Optionally, evaluate imputation
metrics = evaluate_imputation(imputed_graph, "path/to/reference.txt")
print(metrics)

# Save results
imputed_graph.save("path/to/imputed_features.txt")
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
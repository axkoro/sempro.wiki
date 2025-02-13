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

---

This design allows you to run commands like:

```bash
graph-impute --strategy knn --dataset amazon --time
```

And have your program automatically look up the appropriate file paths for the "amazon" dataset from the configuration file in the working directory, while still allowing command-line overrides.


# Python API

**Very rough example usecase**:
```python
graph = Graph(edges_file, features_file, feature_type=[float, int, bool])
imputer = ConcreteImputer(graph)
imputed_graph = imputer.impute()
imputed_graph.save(output_file)
```

The python Graph class will wrap the actual C++ graph class (i.e. Graph\<double\>, Graph\<int\>, Graph\<bool\>) depending on the `feature_type` that was passed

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
 
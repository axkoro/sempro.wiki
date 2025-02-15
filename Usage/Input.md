---
title: Input Files
---
### **Assumptions about the Graph**

- undirected / symmetric
- no self-loops
- node numbering: 0..n
  - all nodes in this range will be assumed to exist (i.e. $`V={0,2,3,4}`$ is not possible)

### Edges file

- The file lists each (undirected) edge
- Ordering
  * Within one edge: the nodes corresponding to the edge are ordered descending, i. e. if a line reads \`node1 node2\` it must hold that node2 \< node1.
  * All edges are ordered in an ascending manner, i. e. `2 0` must come before `3 0` and before `2 1`
- **Example:**

```text
2 0
3 2
5 2
5 3
6 0
6 5
```

### Features file - TODO

- Ordering
- Each node must have a corresponding line that specifies the features
- Labels
- Separators tabs, spaces and commas
- Missing features → #
- Example:
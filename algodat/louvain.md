---
title: Louvain Community Detection
---

# Current Issues

1. Modularity seems to decrease following the last call of `optimize_modularity()` before the algorithm terminates.
   * Indicates logic error because no node movement should take place if it doesn't lead to a gain in modularity.
   * Not _that_ important because the algorithm terminates as soon as it registers no improvement.
   * Might also be an issue with the way `get_modularity()` works in contrast to how `calculate_modularity_gain()` works.
2. Once the algorithm enters the second `aggregate_communities()` phase, the `community_connections` map holds values that indicate connections between communities that don't exist anymore.
   * This indicates that `community_connections` isn't properly updated when nodes are being moved.
   * This is provisionally "fixed" by skipping non-existent communities when building `new_community_connections`.
3. Modularity seems to increase following `aggregate_communities()` but since no nodes are moved the modularity should probably not be changing (since inner weights and total weights don't change).

# Formulas

* Formula for calculating modularity gain from moving a node:
  * ![Bildschirmfoto 2025-01-23 um 15.43.54.png](uploads/d612ab437efdb4ea8ea9623143e820ef/Bildschirmfoto_2025-01-23_um_15.43.54.png){width="542" height="129"}
  * Source: [Implementation by the authors of the Louvain method](https://sourceforge.net/p/louvain/louvain/ci/default/tree/community.h#l134)
* Formula for calculating graph modularity:
  * ![Bildschirmfoto 2025-01-23 um 15.00.23.png](uploads/75b2318050a243595efe3a1507aa4c0b/Bildschirmfoto_2025-01-23_um_15.00.23.png){width="270" height="140"}
  * [Source](https://eecs.wsu.edu/\~ananth/papers/Ghosh_IPDPS18.pdf)
---
title: LouvainCommunityDetection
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

# Algorithm

* Formula for calculating modularity gain from moving a node:
  * ![Bildschirmfoto 2025-01-23 um 14.40.43.png](uploads/24956163cf3594644e5ee9f7a037c68b/Bildschirmfoto_2025-01-23_um_14.40.43.png){width=623 height=75}
  * [Source](https://arxiv.org/abs/0803.0476)
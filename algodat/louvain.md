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
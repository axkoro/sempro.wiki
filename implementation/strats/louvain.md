---
title: Louvain Community Detection
---
# Potential Parameters

* CommunityImputer
  * How to use the community information for imputation
    * Use the feature's mean within the community
    * Use the feature's median within the community
      * probably only useful for non-continuous features
    * Use a weighted mean based on some community-intrinsic centrality or similarity measure
      * It is much cheaper to calculate these values in the limited scopes of our pre-computed communities
  * What to do if feature is not observed within the community
    * Use values of neighboring communities
    * Use global average
    * Use some constant
* Louvain method (probably not that important)
  * max_levels
  * max_iterations
  * tolerance / min_modularity_gain
  * resolution parameter to adjust the size of communities
    * see [implementation in NetworkX](https://networkx.org/documentation/stable/reference/algorithms/generated/networkx.algorithms.community.louvain.louvain_communities.html) for example

### Even more ideas (probably no time left)

* Run Louvain multiple times and, if a node is in multiple communities, use the multiple community averages to impute the node average

# Formulas

* Formula for calculating modularity gain from moving a node:
  * ![Bildschirmfoto 2025-01-23 um 15.43.54.png](uploads/d612ab437efdb4ea8ea9623143e820ef/Bildschirmfoto_2025-01-23_um_15.43.54.png){width="542" height="129"}
  * Source: [Implementation by the authors of the Louvain method](https://sourceforge.net/p/louvain/louvain/ci/default/tree/community.h#l134)
* Formula for calculating graph modularity:
  * ![Bildschirmfoto 2025-01-23 um 15.00.23.png](uploads/75b2318050a243595efe3a1507aa4c0b/Bildschirmfoto_2025-01-23_um_15.00.23.png){width="270" height="140"}
  * [Source](https://eecs.wsu.edu/\~ananth/papers/Ghosh_IPDPS18.pdf)
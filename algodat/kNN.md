[First draft](uploads/31b94ec63186ba8aa7ba47ba738eb532/kNN.pdf) with explanation for design decisions

## Potential Optimizations

* Strategy for filling features that couldn't be imputed from the neighbourhood
  * Current: calculate global average of the feature on-demand and every time this case occurs
  * Optimization: store the calculated result (e.g. in a HashMap), instead of calculating it repeatedly
    * might lead to worse performance, because changes in the actual global average will not be represented
    * will increase solving times, especially in graphs with a lot of isolated nodes
* In the second for-loop: Iterate over neighbourhood instead of iteration over the features (see [draft](uploads/31b94ec63186ba8aa7ba47ba738eb532/kNN.pdf))
  * Might improve cache efficiency because all operations on the feature vector of a neighbour are performed in a batch (see [principle of locality](https://en.wikipedia.org/wiki/Locality_of_reference)).
  * Will need three additional arrays, on the other hand.
  * → Benchmark this, if there's time

## Other Things to Try

* Encapsulate member variable access (i.e. use setters and getters)
  * What's the impact on performance? (→ Benchmark)
    * Should be negligible, since compilers usually optimize **inline** setters & getters
* Flag imputed features, so that they may be ignored for future imputations
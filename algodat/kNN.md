[First draft](uploads/31b94ec63186ba8aa7ba47ba738eb532/kNN.pdf) with explanation for design decisions

## Possible Optimizations

* In the second for-loop: Iterate over neighbourhood instead of iteration over the features (see [draft](uploads/31b94ec63186ba8aa7ba47ba738eb532/kNN.pdf))
  * Might improve cache efficiency because all operations on the feature vector of a neighbour are performed in a batch (see [principle of locality](https://en.wikipedia.org/wiki/Locality_of_reference)).
  * Will need three additional arrays, on the other hand.
  * → Benchmark this, if there's time
[First draft](uploads/31b94ec63186ba8aa7ba47ba738eb532/kNN.pdf) with explanation for design decisions

# Potential Optimizations

* [x] Strategy for filling features that couldn't be imputed from the neighbourhood
  * Before: calculate global average of the feature on-demand and every time this case occurs
  * Current: calculate global average of the feature on-demand and store the result (e.g. in a HashMap), instead of calculating it repeatedly
    * might lead to worse quality, because changes in the actual global average will not be represented
    * will increase solving times, especially in graphs with a lot of isolated nodes
* [x] **Parallelization**
* [ ] In the second for-loop: Iterate over neighbourhood instead of iteration over the features (see [draft](uploads/31b94ec63186ba8aa7ba47ba738eb532/kNN.pdf))
  * Might improve cache efficiency because all operations on the feature vector of a neighbour are performed in a batch (see [principle of locality](https://en.wikipedia.org/wiki/Locality_of_reference)).
  * Will need three additional arrays, on the other hand.
  * → Benchmark this
* [ ] Use iterators instead of copying vectors (e.g. in `get_neighbours`)
* [ ] Inline getters and setters

## Other Things to Try

* Flag imputed features, so that they may be ignored for future imputations

# Benchmarks

* kNN on Twitch data set (M2 MacBook Air)
  * !28: \~ 7,5 s
  * https://gitlab.informatik.hu-berlin.de/axkoro/sempro/-/merge_requests/29: \~ 8,8 s
    * Probably due to the virtual functions introduced
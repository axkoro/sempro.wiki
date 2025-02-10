The NegativeSampler builds an [alias table](https://en.wikipedia.org/wiki/Alias_method) in $`O(n)`$ to efficiently draw negative samples from a discrete distribution (such as the node frequencies in our random walks) in $`O(1)`$ time.

It uses [Vose's algorithm](https://ieeexplore.ieee.org/document/92917) for building the table.

See [here](https://www.keithschwarz.com/darts-dice-coins/) for an extremely good and intuitive explanation on how this works.
[Graph data structure](/axkoro/sempro/-/wikis/uploads/dcf4516cc0c80ada9111b6937186f4ed/Graph.pdf) with explanation for design decisions

### Potential improvements for slow reading speeds

* [Use memory-mapped files](https://stackoverflow.com/questions/17925051/fast-textfile-reading-in-c)
* Use bigger buffer to read bigger chunks from the hard disk at once
* (Multithread)
  * Might not lead to speed up if only one read from hard disk is performed at once
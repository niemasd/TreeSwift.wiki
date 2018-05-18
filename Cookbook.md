This page contains many examples of TreeSwift usage. In all of the examples, I will assume that the tree is in the Newick format in a file called `example.tre` (unless stated otherwise).

## Loading a Tree
To load a tree, one must use the `treeswift.read_tree_newick` function. As implied by the name, it only reads Newick strings, and TreeSwift does not currently support other tree formats.

```python
from treeswift import read_tree_newick
tree_string = open('example.tre').read()
t = read_tree_newick(tree_string)
```

Because TreeSwift reads trees from Newick strings, one can easily load a gzipped tree as well:

```python
from treeswift import read_tree_newick
import gzip
tree_string = gzip.open('example.tre.gz').read().decode()
t = read_tree_newick(tree_string)
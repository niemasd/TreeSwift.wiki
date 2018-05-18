This page contains many examples of TreeSwift usage. In all of the examples, I will assume that the tree is in the Newick format in a file called `example.tre` and the loaded `Tree` object is stored in a variable called `tree` (unless stated otherwise).

## Loading a Tree
To load a tree, one must use the `treeswift.read_tree_newick` function. As implied by the name, it only reads Newick strings, and TreeSwift does not currently support other tree formats.

```python
from treeswift import read_tree_newick
tree_string = open('example.tre').read()
tree = read_tree_newick(tree_string)
```

Because TreeSwift reads trees from Newick strings, one can easily load a gzipped tree as well:

```python
from treeswift import read_tree_newick
import gzip
tree_string = gzip.open('example.tre.gz').read().decode()
tree = read_tree_newick(tree_string)
```

## Performing a Tree Traversal
Currently, TreeSwift supports the following tree traversals:
* [Pre-Order](https://en.wikipedia.org/wiki/Tree_traversal#Pre-order_(NLR))
    ```python
    for node in tree.traverse_preorder():
        print(node)
    ```
* [Post-Order](https://en.wikipedia.org/wiki/Tree_traversal#Post-order_(LRN))
* [In-Order](https://en.wikipedia.org/wiki/Tree_traversal#In-order_(LNR)) (only for fully-bifurcating trees, i.e., all nodes have 0 or 2 children)
* [Level-Order](https://en.wikipedia.org/wiki/Tree_traversal#Breadth-first_search)
* Root-Distance-Order (in ascending or descending order of distance from the root)
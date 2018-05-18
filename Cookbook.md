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
* [Pre-Order](https://en.wikipedia.org/wiki/Tree_traversal#Pre-order_(NLR))
    ```python
    for node in tree.traverse_preorder():
        print(node)
    ```
* [Post-Order](https://en.wikipedia.org/wiki/Tree_traversal#Post-order_(LRN))
    ```python
    for node in tree.traverse_postorder():
        print(node)
    ```
* [In-Order](https://en.wikipedia.org/wiki/Tree_traversal#In-order_(LNR)) (only for fully-bifurcating trees, i.e., all nodes have 0 or 2 children)
    ```python
    for node in tree.traverse_inorder():
        print(node)
    ```
* [Level-Order](https://en.wikipedia.org/wiki/Tree_traversal#Breadth-first_search)
    ```python
    for node in tree.traverse_levelorder():
        print(node)
    ```
* Root-Distance-Order (in ascending or descending order of distance from the root)
    ```python
    for node in tree.traverse_rootdistorder():
        print(node)
    ```

## Tree Properties
* Average Branch Length
    ```python
    all_branches  = t.avg_branch_length()               # include all branches
    only_internal = t.avg_branch_length(terminal=False) # exclude terminal branches
    only_terminal = t.avg_branch_length(internal=False) # exclude internal branches
    ```
* Closest Leaf to Root
    ```python
    leaf,distance = t.closest_leaf_to_root() # returns a (leaf,distance) tuple
    ```
* Diameter (i.e., maximum leaf-to-leaf distance)
    ```python
    d = tree.diameter()
    ```
* Distance Matrix (patristic distances between leaves)
    ```python
    M = tree.distance_matrix()
    ```
* Edge Length Sum (i.e., Tree Length)
    ```python
    all_edges = tree.edge_length_sum()                   # include all branches
    only_internal = tree.edge_length_sum(terminal=False) # exclude terminal branches
    only_terminal = tree.edge_length_sum(internal=False) # exclude internal branches
    ```
* Furthest Node from Root
    ```python
    node,distance = t.furthest_from_root() # returns a (node,distance) tuple
    ```

## Iterating Over Lengths
* Branch Lengths
    ```python
    for branch_length in tree.branch_lengths():               # include all branches
        print(branch_length)
    for branch_length in tree.branch_lengths(terminal=False): # exclude terminal branches
        print(branch_length)
    for branch_length in tree.branch_lengths(internal=False): # exclude internal branches
        print(branch_length)
    ```
* Coalescence Times
    ```python
    for time in tree.coalescence_times():               # backward in time (leaves to root)
        print(time)
    for time in tree.coalescence_times(backward=False): # forward in time (root to leaves)
        print(time)
    ```
* Coalescence Waiting Times
    ```python
    for delta in tree.coalescence_waiting_times():               # backward in time (leaves to root)
        print(delta)
    for delta in tree.coalescence_waiting_times(backward=False): # forward in time (root to leaves)
        print(delta)
    ```
* Distances from Root
    ```python
    for d in tree.distances_from_root():               # include all nodes
        print(d)
    for d in tree.distances_from_root(leaves=False):   # exclude leaves
        print(d)
    for d in tree.distances_from_root(internal=False): # exclude internal nodes
        print(d)
    ```

## Tree Modifications
* Collapse Short Branches
    ```python
    t.collapse_short_branches(0.05) # collapse all branches <= 0.05 in length
    ```
* Extracting Subtree With Labels
    ```python
    labels_to_keep = {'A','B','C'}
    t2 = t.extract_tree_with(labels_to_keep)
    ```
* Extracting Subtree Without Labels
    ```python
    labels_to_remove = {'A','B','C'}
    t3 = t.extract_tree_with(labels_to_remove)
    ```
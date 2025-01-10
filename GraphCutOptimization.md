https://vision.cs.uwaterloo.ca/code/, section "Multi-label optimization" (`gco-v3.0` library)

Code with my fixes ([commit d7477e9](https://github.com/LIHPC-Computational-Geometry/validity-first-polycube-labeling/commit/d7477e91d17a1c3d0fcc3530adb1c313e0ea9e8b)): https://github.com/LIHPC-Computational-Geometry/validity-first-polycube-labeling/tree/main/ext/GraphCutOptimization

Also take a look at what Marco Livesu did: https://github.com/mlivesu/GraphCuts

# Problem formulation

In the most general case (see `GeneralGraph_DArraySArraySpatVarying()` in their `example.cpp`), given a set of connected sites and a set of labels, the problem is to assign a label to each site, depending on:
- the **data cost**, the cost of assigning each site to each label
- the **smooth cost**, the adjacency cost of pairs of labels
- the **neighborhood cost**, the proximity of two sites, encouraging the same label for both or not

# Data structures

TODO

# Launch optimizer

TODO

# Read results

TODO
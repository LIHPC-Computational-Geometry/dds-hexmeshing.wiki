> [!WARNING]
> The documentation is not ready yet.
> 
> Wait for my PhD to finish or dive into the code at your own risk.

# Overview

# Installation

For Python environment management, I'm testing [Rye](https://github.com/mitsuhiko/rye), which is still experimental.

Installation should be just a matter of:

1. Install Rye on your system
2. Go to your copy of HexMeshWorkshop
3. `rye sync`
4. `rye shell` to launch the Python environment

To interact with the data folder from the command line (like in the README), move to the `cli/` subfolder. The `python/` subfolder contains script showing how to interact directly with Python, for complex operations applied once.

# Tutorial

# Subfolder types

## `step`

Store a CAD model in the [STEP format](https://en.wikipedia.org/wiki/ISO_10303)

## `tet_mesh`

Store a tetrahedral mesh

## `labeling`

Store a polycube labeling (+/-{X,Y,Z} association to each surface triangle)

## `hex_mesh`

Store an hexahedral mesh

# Algorithms

## `Gmsh`

## `naive_labeling`

## `labeling_painter`

## `graphcut_labeling`

## `evocube`

## `automatic_polycube`

## `HexBox`

## `AlgoHex`

## `marchinghex`

## `polycube_withHexEx`

## `robustPolycube`

## `global_padding`
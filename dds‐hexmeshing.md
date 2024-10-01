> [!WARNING]
> The documentation is not ready yet.
> 
> Wait for my PhD to finish or dive into the code at your own risk.

# Overview

# Installation

> [!IMPORTANT]
> HexMeshWorkshop is just a set of wrappers, **dependencies must be installed manually** and the path to the executables must be given through `settings.json`.

Dependency | Notes | Required for
-----------|-------|-------------
[automatic_polycube](https://github.com/LIHPC-Computational-Geometry/automatic_polycube) | labeling algorithm. not public yet | most of the things
[Mayo](https://github.com/fougue/mayo) | CAD viewer | `view` called on a `CAD` data folder
[Graphite](https://github.com/BrunoLevy/GraphiteThree) | mesh processing platform | `view` called on a `tet_mesh` data folder
[Gmsh](http://gmsh.info/) | mesh generation | `Gmsh` script
[fastbndpolycube](https://github.com/fprotais/fastbndpolycube) | surface polycube generation from a labeling | `fastbndpolycube` script or `view --what fastbndpolycube` called on a `labeling` data folder
[preprocess_polycube](https://github.com/fprotais/preprocess_polycube) | tet mesh preprocessing for a given labeling | not needed in the pipeline but called by the `preprocess_polycube` script
[HexBox](https://github.com/cg3hci/HexBox) | interactive hex mesh creation/edition | `HexBox` script
[evocube](https://github.com/LIHPC-Computational-Geometry/evocube) | labeling algorithm | `evocube` script
[ovm.io](https://github.com/LIHPC-Computational-Geometry/ovm.io) | conversion tool for the OVM file format | to convert the output of `AlgoHex` (while calling `view` for ex.)
[AlgoHex](https://github.com/cgg-bern/AlgoHex) | hex mesh generation | `AlgoHex` script
[polycube_withHexEx](https://github.com/fprotais/polycube_withHexEx) | hex mesh extraction from polycube labelings | `polycube_withHexEx` script
[robustPolycube](https://github.com/fprotais/robustPolycube) | hex mesh extraction from polycube labelings | `robustPolycube` script
[marchinghex](https://github.com/fprotais/marchinghex) | grid-based hex meshing | `marchinghex` script

For HexMeshWorkshop itself, I'm using [Rye](https://github.com/astral-sh/rye), the hassle-free Python experience. It's an all-in-one tool for environment management, Python version management, package building and management, code linting and formatting. See [all commands you have access to](https://rye-up.com/guide/commands/) in a single executable!

Installation should be just a matter of:

1. [Install Rye](https://rye.astral.sh/guide/installation/) on your system
2. Go to your copy of HexMeshWorkshop
3. `rye sync` to create/update the virtualenv based on `pyproject.toml`
4. `source .venv/bin/activate` to activate the virtualenv

To interact with the data folder from the command line (like in the README), move to the `from_cli/` subfolder. The `from_python/` subfolder contains script showing how to interact directly with Python, for complex operations applied once.

> [!WARNING]
> The code, config and CLI will completely change soon (project renamed `dds`, see WIP [`yaml-based`](https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/tree/yaml-based) branch)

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
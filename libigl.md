[libigl](https://libigl.github.io/) is the mesh processing library of the [Interactive Geometry Lab](https://igl.ethz.ch) from ETH Zürich.

Its design principle are
- header-only
- the use of [Eigen](https://eigen.tuxfamily.org/index.php?title=Main_Page) matrices to store everything, no complex data types
- minimal dependencies
- each function has a dedicated .h/.cpp pair of the same name

# Mesh representation

to complete [their documentation](https://libigl.github.io/tutorial/#mesh-representation).

## `V` : vertices - a *nb_vertices* by 3 matrix of `double`

Each row i represent a vertex with its $x$, $y$ and $z$ coordinates. i $\in$ [0,nb_vertices-1]

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/2de66e6c-2f85-4d7d-8057-56bb1ab6b845">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/769f5eb3-9d1c-42e4-915a-4f90e2006536">
  <img alt="A drawing of the data stored in matrix V." src="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/769f5eb3-9d1c-42e4-915a-4f90e2006536" style="width: 687px;">
</picture>
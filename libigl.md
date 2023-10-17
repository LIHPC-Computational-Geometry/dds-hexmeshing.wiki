[libigl](https://libigl.github.io/) is the mesh processing library of the [Interactive Geometry Lab](https://igl.ethz.ch) from ETH Zürich.

Its design principle are
- header-only
- the use of [Eigen](https://eigen.tuxfamily.org/index.php?title=Main_Page) matrices to store everything, no complex data types
- minimal dependencies
- each function has a dedicated .h/.cpp pair of the same name

# Mesh representation

to complete [their documentation](https://libigl.github.io/tutorial/#mesh-representation).

## `V` : vertices

A *nb_vertices* by 3 matrix of `double`. Each row i represent a vertex with its $x$, $y$ and $z$ coordinates. i $\in$ [0,nb_vertices-1]

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/2de66e6c-2f85-4d7d-8057-56bb1ab6b845">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/769f5eb3-9d1c-42e4-915a-4f90e2006536">
  <img alt="A drawing of the data stored in matrix V." src="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/769f5eb3-9d1c-42e4-915a-4f90e2006536" style="width: 687px;">
</picture>

## `F` : faces (triangles)

A *nb_faces* by 3 matrix of `int`. Each row i represent a face, with the vertices index at the 3 corners $\in \{0,1,2\}$. i $\in$ [0,nb_faces-1] ; {F(i,0),F(i,1),F(i,2)} $\in$ [0,nb_vertices-1]. :warning: the vertex order determines the orientation (right-hand rule).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/9e43edce-d867-4d9b-9a43-ab28ae092770">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/f56f44b8-139a-459b-b67c-da4b741e3f46">
  <img alt="A drawing of the data stored in matrix F" src="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/f56f44b8-139a-459b-b67c-da4b741e3f46" style="width: 664px;">
</picture>

## `TT` : triangle-triangle adjacency

A *nb_faces* by 3 matrix of `int`. At (i,local_edge) is the face index of the neighbor of face i on its local_edge. i $\in$ [0,nb_faces-1] ; local_edge $\in \{0,1,2\}$ ; TT(i,local_edge) $\in$ [0,nb_faces-1]

:warning: TT and TTi are the only data structure where libigl defines local edge $x$ as the local edge between corner $x$ and $(x+1)\%3$. For E, EMAP, uE2E, EF, EI, local edge $x$ is the local edge opposite to corner $x$.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/97b975c0-45db-4ae4-8479-7491fcf1ec9f">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/5878b3a4-b8e9-43ef-b16c-ecf535c2b1e2">
  <img alt="A drawing of the data stored in matrix TT" src="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/5878b3a4-b8e9-43ef-b16c-ecf535c2b1e2" style="width: 797px;">
</picture>

## `TTi` : inverse triangle-triangle adjacency

A *nb_faces* by 3 matrix of `int`. At (i,local_edge) is the local edge of face TT(i,local_edge) to go back to face i. i $\in$ [0,nb_faces-1] ; local_edge $\in \{0,1,2\}$ ; TTi(i,local_edge) $\in \{0,1,2\}$

:warning: TT and TTi are the only data structure where libigl defines local edge $x$ as the local edge between corner $x$ and $(x+1)\%3$. For E, EMAP, uE2E, EF, EI, local edge $x$ is the local edge opposite to corner $x$.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/53d59338-c21b-4799-8e55-558234a65488">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/de238fe3-4e0c-40bf-8163-0ffaf06cd2f7">
  <img alt="A drawing of the data stored in matrix TTi" src="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/de238fe3-4e0c-40bf-8163-0ffaf06cd2f7" style="width: 796px;">
</picture>

## `E` : oriented edges

A *nb_edges* (= *nb_faces* $\times$ 3) by 2 matrix of `int`. At row i + nb_faces $\times$ c is the edge opposite to vertex F(i,c). The two columns are for beginning and ending vertex index. i is a face index $\in$ [0,nb_faces-1] ; c is a corner $\in \{0,1,2\}$ ; {E(i + nb_faces $\times$ c,0),E(i + nb_faces $\times$ c,1)} $\in$ [0,nb_vertices-1]

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/5993d442-52b5-441b-9dc0-e4850a42d2c5">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/0313ba04-5943-4542-bb63-2bdf871c1489">
  <img alt="A drawing of the data stored in matrix E" src="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/0313ba04-5943-4542-bb63-2bdf871c1489" style="width: 1136px;">
</picture>

## `uE` : unique edges

A *nb_uedges* = *nb_edges*/2 by 2 matrix of `int`. The two columns are for vertex indices.

## `EMAP` : oriented edge to unique edge

A *nb_edges* vector of `int` such that EMAP(i + nb_faces $\times$ c)} is the unique edge corresponding to the row (i + nb_faces $\times$ c) of E.

## `uE2E` : unique edge to oriented edges

*nb_uedges* vectors of size-2 vectors. Each value is directed edge (a row number of E).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/606c7958-42c5-4e4d-b8bc-6d25f672c57b">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/27895972-cf3e-4883-b880-0f97fe39007b">
  <img alt="A drawing of the data stored in matrices uE, EMAP and the vector uE2E" src="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/27895972-cf3e-4883-b880-0f97fe39007b" style="width: 1294px;">
</picture>

## `EF` : edge flaps

I didn't use them but may be useful

## `EI` : edge flaps corners

I didn't use them but may be useful

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/1aca4605-3c32-4e48-a972-7c2268b64622">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/f256ccbf-7459-4ea8-85ee-69e1a5cdc353">
  <img alt="A drawing of the data stored in matrices EF and EI " src="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/f256ccbf-7459-4ea8-85ee-69e1a5cdc353" style="width: 906px;">
</picture>

## `VF` : vertex-face adjacency

VF[v][n] is the n-th neighbor of vertex v. The face at a given row (a given vertex) are sorted by ascending index order.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/d7421fd7-c7d3-428f-ab75-df05bdf13fb2">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/3232d5eb-7e9b-49da-a2b6-a39fb29dc404">
  <img alt="A drawing of the data stored in vector VF" src="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/3232d5eb-7e9b-49da-a2b6-a39fb29dc404" style="width: 993px;">
</picture>

## `VFi` : inverse vertex-face adjacency

VFi[v][n] is the corner of VF[v][n] where v is.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/c058b169-bac1-4228-b61f-a8a0a815d1fb">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/2d40296a-1c67-42a9-9a70-ffef4abb6944">
  <img alt="A drawing of the data stored in vector VFi" src="https://github.com/LIHPC-Computational-Geometry/HexMeshWorkshop/assets/94627691/2d40296a-1c67-42a9-9a70-ffef4abb6944" style="width: 648px;">
</picture>




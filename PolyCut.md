> M. Livesu, N. Vining, A. Sheﬀer, J. Gregson, and R. Scateni, "PolyCut: Monotone Graph-Cuts for PolyCube Base-Complex Construction", _ACM Transactions on Graphics_, Volume 32, Issue 6 (SIGGRAPH ASIA 2013 Papers), p.853‑860, doi: [10.1145/1186562.1015810](https://doi.org/10.1145/2508363.2508388)

Project page : http://www.cs.ubc.ca/labs/imager/tr/2013/polycut/

Patented, see https://patentscope.wipo.int/search/en/detail.jsf?docId=WO2015061914 (but "withdrawn" status at European Patent Office since 2020)

# Demo executables

http://www.cs.ubc.ca/labs/imager/tr/2018/HexDemo/

There is also an executable for their [untangler (Edge-Cone Rectification)](http://www.cs.ubc.ca/labs/imager/tr/2015/untangler/)

> [!IMPORTANT]
> Executable provided for Windows only.

> [!IMPORTANT]
> Contrary to what is written in the 8th clause of their software license agreement, the demo is available for **7 days**, not 30.
> You will need a new Windows VM if you exceed 7 days since first use.

## Input file format

The required file format for the `polycut.exe` input is VTU (.vtu).

They provide a MEDIT-to-VTU converter, `mesh2vtu.exe`.

> [!IMPORTANT]
> This is not written in their README : the input MEDIT tetrahedral mesh must contain the surface (triangle) mesh in the same file. See [this program](https://github.com/LIHPC-Computational-Geometry/automatic_polycube/blob/main/app/extract_surface.cpp) and [this commit](https://github.com/LIHPC-Computational-Geometry/automatic_polycube/commit/d253a60ef00cb1a73c82c097a9e2ae23f84a9eda) to generate such mesh with [Geogram](https://github.com/BrunoLevy/geogram).

> [!NOTE]
> Provided .vtu example meshes have a raw binary section. [meshio](https://github.com/nschloe/meshio) can read but cannot write such VTU files (not valid XML, see [issue #483](https://github.com/nschloe/meshio/issues/483#issuecomment-555036891)), but `mesh2vtu.exe` shows that `polycut.exe` accepts other kinds of VTUs, because `mesh2vtu.exe` writes VTUs with a base64 section, instead of embedded raw binary. So meshio could be used to substitute `mesh2vtu.exe`.

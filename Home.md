#Welcome to the CPPTRAJ wiki!

Here you will find (hopefully) useful information on using and developing CPPTRAJ.

##New In CPPTRAJ
_Warning: This functionality by and large pertains to the development version of CPPTRAJ and should be used with caution._

This list is by no means complete...

* Ability to perform math from command line, including limited ability to perform math on 1D data sets.
* Non-linear curve fitting via **curvefit**.
* Visualize pairwise distance matrix from cluster analysis in 2D (**drawgraph**) or 3D (**drawgraph3d**).
* Non-orthogonal grids (new keyword for **grid**, **boxref**). Usage:
`grid <filename> boxref <ref name/tag> <nx> <ny> <nz>`
* K-means clustering (new keyword for **cluster**, **kmeans**, requires keyword **clusters**).
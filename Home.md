#Welcome to the CPPTRAJ wiki!

Here you will find (hopefully) useful information on using and developing CPPTRAJ.

##New In CPPTRAJ
**_Warning: This functionality by and large pertains to the development version of CPPTRAJ and should be used with caution._**

### As of March 15, 2016
#### File Formats
* Charmm COR (read only)
* Gromacs XVG (read only)
* Gromacs GRO (read only)
* Gromacs TOP (read only)
* CCP4 Grid Density (read/write)

#### General
* Non-data set file output from most Actions (e.g. `hbond avgout`) can be combined.
* **rotdif** is now an Analysis.
* Improved PDB handling:
    * Read and write more information (insertion codes, chain IDs, CRYST1, CONECT records, etc).
    * When using PDB as topology CONECT records now used in addition to automatic bond determination; can be turned off with `noconect`.
* Can be configured to use FFTW3 (`configure -fftw3 --with-fftw3=`).
* Will now compile under Windows.
* Data sets can be concatenated with `dataset cat <dataset> <dataset> ...`
* Can manipulate reference structures using **crdaction**, so e.g. reference coordinates can be stripped, translated, rotated, etc.
* Can now read/write force information from NetCDF trajectory files.

#### Actions
* New keyword `parmout <top file>` added to **closest** and **strip** commands for writing out topology files.
* **nastruct**
    * Base pairing detection improved. Can detect non-WC base pairing, and base pairs in multi-stranded systems (e.g. G-quadruplex.
    * Better handling of systems where base pairs break and reform.
    * `allframes`: Recalculate base pairing each frame.
    * `groovecalc`: Can now specify `3dna` to perform groove calculation of El Hassan and Calladine (as opposed to `simple` which is just based on phosphate/O4' distances).
    * Calculation of Zp.
    * New output column for `BP.<suffix>` file: `BP`, set to 1 if base pair present and 0 otherwise.
    * `calcnohb`: If specified base pair parameters will be calculated even if no hydrogen bonds present between previously found base pair.
* **closest**: `center` option added for using center of mass of solute (instead of all atoms).
* **symmrmsd**: Speedup; fixed bug in Hungarian algorithm that caused slow convergence.

#### Analysis
* **vectormath**: Perform math with vector data sets (dot/cross product, angle from dot product, etc). Can perform calculations on two vectors each of size N, or one vector of size 1 and another vector of size N.
* **wavelet**: Wavelet analysis on Cartesian coordinates.
* **calcstate**: Assign states to frames based on data set criteria; resulting sets can be used in e.g. `lifetime` analysis.
* **multicurve**: Non-linear curve fitting for multiple input data sets.
* **avg**: `oversets` keyword; can now calculate average over multiple sets (as opposed to average of each individual set).
* **ti**: Calculate average DV/DL from input data sets and perform Gaussian quadrature integration.

### As of September 24, 2015
* Ability to read and process constant pH REMD logs.
* Ability to determine stats for different dimensions in `remlog` analysis.
* CONECT records used to determine bonds from PDB files. Also add `noconect` option to PDB `parm` read to prevent using CONECT records to determine bonds.
* Fix segfault when using DataSet_Coords_TRJ with trajectories containing velocity information.
* Fix to Kullback-Liebler divergence analysis in `kde` that occasionally resulted in 'nan' being written.
* Improvements to IRED; fixes for the relaxation calculation (integration of Cm(t) and calculation of Cj(t)). Add full delta*S^2 matrix output option, `ds2matrix <file>`.
* NAstruct: Add Zp calculation (3DNA style). Better determination of base pairing; can now recognize non-WC base pairs. Also improved determination of base pair steps.
* Fix reading MDOUT from pememd TI run.
* Fix residue single char output (TYR mistakenly converted to R instead of Y).
* Add ability to calculate average over multiple sets to `avg` analysis command.
* Add GROMACS '.gro' file read.
* Data sets should now be properly appended to by `readdata`.
* Fixes to `dpeaks` clustering. Add option to choose points manually, `choosepoints manual` via options `distancecut <distcut>` and `densitycut <densitycut>`. Probably more reliable than `choosepoints auto` at the moment.
* Ability to configure with FFTW3 (`-fftw3`, `-with-fftw3=`).
* `multicurve` command for non-linear curve fitting for multiple data sets.
* `calcstate` command for assigning state IDs from data sets based on specified criteria.
* For PDB write, add `include_ep` keyword to enable write of extra points.
* Add `around <mask>` functionality to `check` command to restrict part of the system checked.
* Data sets can now be selected using wildcard chars '*' and '?', so one could for example specify C?[Life*] to get C1[Lifetime], C2[Lifelink], etc.
* Add `wavelet` analysis command.

### As of May 1, 2015
* Ability to perform math from command line, including limited ability to perform math on 1D data sets.
* Non-linear curve fitting via **curvefit**.
* Visualize pairwise distance matrix from cluster analysis in 2D (**drawgraph**) or 3D (**drawgraph3d**).
* Non-orthogonal grids (new keyword for **grid**, **boxref**). Usage:
`grid <filename> boxref <ref name/tag> <nx> <ny> <nz>`
* K-means clustering (new keyword for **cluster**, **kmeans**, requires keyword **clusters**).
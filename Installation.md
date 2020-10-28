# Installation
## Basic instalation

So far the installation is only tested on few linux systems and one mac system, this site aims to help during the installation process.

Current prerequisites for compiling Matjes:
* Fortran and C++ compiler (eg. gfortran/g++)
* cmake
* intel math kernel library (mkl) (soon to be optional)
* Eigen 3.3  (soon to be optional)

The installation process is initiated by calling the ${MATJESDIR}/compile.sh script from the Matjes main directory (${MATJESDIR}).

Installation options have to be provided by a config.cmake file in ${MATJESDIR}, example config.cmake files can be found in ${MATJESDIR}/cmake/configlist/.

Within the config.cmake compilers can be specified, compile options can be specified, and Preprocessor flags can set.

## Preprocessor flags
### Hamiltonian description
The following preprocessor flag modify the Hamiltonian description in order of decreasing priority
* CPP_MKL_SPBLAS : Using the sparse matrix implementation of the [Intel Inspector-executor Sparse BLAS Routines](https://software.intel.com/content/www/us/en/develop/documentation/mkl-developer-reference-fortran/top/blas-and-sparse-blas-routines/inspector-executor-sparse-blas-routines.html)
* CPP_DENSE_BLAS : Saves the Hamiltonian in dense format and uses BLAS routines (ONLY FOR TESTING, very slow and memory intensive)
* CPP_DENSE_BARE : Saves the Hamiltonian in dense format and used matmul routines (ONLY FOR TESTING, even slower and memory intensive). Could later be used for compilation without external libraries.

### Other flags
* CPP_BRUTDIP : Related to dipolar calculations and has to be set currently, probably no impact.
* CPP_DEBUG : Provides some additional output.


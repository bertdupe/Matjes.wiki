# Installation

All instructions on this page are written with regards to the **patrick-dev**-branch and may be entirely wrong for other branches.

So far the installation is only tested on few linux systems and one mac system, this page aims to help during the installation process.

## Basic installation

Current prerequisites for compiling Matjes:
* Fortran and C++ compiler (eg. gfortran/g++)
* Cmake
* Intel math kernel library (mkl) (soon to be optional)
* Eigen 3.3  (soon to be optional)

After obtaining the source code (branch: patrick-dev), the config.cmake file has to be chosen as described in the following [section](https://github.com/bertdupe/Matjes/wiki/Installation#configcmake-file).

Afterwards, the installation process is initiated by calling the ./compile.sh script from the Matjes main directory. The shell asks to enter an additional keyword (debug, check, release) and confirm with enter, which chooses from an internal set of compiler flags (e.g. optimization level, options are set in ./cmake/compilerflags.cmake). No input chooses the release options. 

Then, Matjes is compiled in the build_cmake directory and a link to the executable is set in the main directory.

## config.cmake-File
The config.cmake file located in the main directory is used to specify installation options, such as linking directories, compiler flags, and Preprocessor flags.

Example config.cmake files can be obtained from ./cmake/configlist/ (removing the respective suffix from the file name).

Additional linking and include commands for the compiler can be added using the `add_lib` or the `add_inc` cmake-variables, respectively.
For example:
* `set(MKLROOT $ENV{MKLROOT})`
* `set(add_lib ${add_lib} "-L${MKLROOT}/lib/intel64 -Wl,--no-as-needed -lmkl_gf_lp64 -lmkl_gnu_thread -lmkl_core -lgomp -lpthread -lm -ldl")`
* `set(add_inc ${add_inc} ${MKLROOT}/include" )`

MKL linking instructions can be conveniently obtained from the [Intel® Math Kernel Library Link Line Advisor](https://software.intel.com/content/www/us/en/develop/articles/intel-mkl-link-line-advisor.html)

The [preprocessor flags](https://github.com/bertdupe/Matjes/wiki/Installation/_edit#preprocessor-flags) should be added here using the `add_compile_definitions(CPP_EXAMPLE)` cmake-command.

## Preprocessor flags
### Hamiltonian description
The following preprocessor flag modify the Hamiltonian description in order of decreasing priority:
* CPP_MKL_SPBLAS : Using the sparse matrix implementation of the [Intel Inspector-executor Sparse BLAS Routines](https://software.intel.com/content/www/us/en/develop/documentation/mkl-developer-reference-fortran/top/blas-and-sparse-blas-routines/inspector-executor-sparse-blas-routines.html).
* CPP_EIGEN_H : Describes the Hamiltonian using the [Eigen library](http://eigen.tuxfamily.org).
* CPP_DENSE : Saves the Hamiltonian in dense format (ONLY FOR TESTING or very small systems, very slow and extremely memory intensive).

### Other flags
* CPP_BLAS : Uses BLAS routines to speed up a few operations.
* CPP_BRUTDIP : Related to dipolar calculations and has to be set currently, probably no impact.
* CPP_DEBUG : Provides some additional output.

## Known Problems
### During compilation
**Error**:
Cannot find Eigen3Config.cmake or eigen3-config.cmake.

**Solution**:
Set Eigen3-DIR as described on the [Eigen website](https://eigen.tuxfamily.org/dox/TopicCMakeGuide.html) in case of multiple installations (using the Matjes config.cmake) and make sure you have an installation including the cmake files there. In case of Ubuntu those files were included in the eigen-dev package.

### After compilation
**Error message**:
error while loading shared libraries: libmkl_gf_lp64.so: cannot open shared object file: No such file or directory

**Solution**:
The Matjes executable doesn't find the mkl-libraries, manually set the LD_LIBRARY_PATH to the directory including the mkl libraries (eg.`export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/intel/mkl/lib/intel64`), or try to resolve this with the mklvars.sh script provided with mkl.



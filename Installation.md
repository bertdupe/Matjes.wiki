# Installation

So far the installation is only tested on few Linux systems and one mac system, this page aims to help during the installation process.

## Basic installation

Current prerequisites for compiling Matjes:
* Fortran and C++ compiler (eg. gfortran/g++)
* Cmake
 
Additional libraries which can speed up evaluations or enable further functionalities:
* Eigen 3.3
* FFTW3
* CUDA
* MPI
* MKL (Intel math kernel library) (For Inspector-executor Sparse BLAS and FEAST diagonalization)
* LAPACK
* BLAS

After obtaining the source code (branch: patrick-dev), the config.cmake file has to be chosen as described in the following [section](https://github.com/bertdupe/Matjes/wiki/Installation#configcmake-file).

Afterwards, the installation process is initiated by calling the ./compile.sh script from the Matjes main directory. The shell asks to enter an additional keyword (debug, check, release) and confirm with enter, which chooses from an internal set of compiler flags (e.g. optimization level, options are set in ./cmake/compilerflags.cmake). No input chooses the release options. 

Then, Matjes is compiled in the build_cmake directory and a link to the executable is set in the main directory.

## config.cmake-File
The config.cmake file located in the main directory is used to specify installation options, such as linking directories, compiler flags, and Preprocessor flags.

Example config.cmake files can be obtained from ./cmake/configlist/ (removing the respective suffix from the file name).

Additional linking and include commands for the compiler can be added using the `add_lib` cmake-variables, respectively.
For example:

    set(add_lib ${add_lib} "-L$$NV{MKLROOT}/lib/intel64 -Wl,--no-as-needed -lmkl_gf_lp64 -lmkl_gnu_thread -lmkl_core -lgomp -lpthread -lm -ldl") 
    include_directories( $ENV{MKLROOT}}/include )

MKL linking instructions can be conveniently obtained from the [Intel® Math Kernel Library Link Line Advisor](https://software.intel.com/content/www/us/en/develop/articles/intel-mkl-link-line-advisor.html)

The [preprocessor flags](https://github.com/bertdupe/Matjes/wiki/Installation/_edit#preprocessor-flags) should be added here using the `add_compile_definitions(CPP_EXAMPLE)` cmake-command.

CPP_CUDA, CPP_EIGEN, CPP_LAPACK, CPP_BLAS, and CPP_MKL are set automatically, depending whether the required executable or library is found. 
It is possible to enforce the usage of the respective option though 

    set(USE_CUDA TRUE)   #ENFORCE/DISABLE usage of Cuda
    set(USE_EIGEN TRUE)  #ENFORCE/DISABLE usage of Eigen
    set(USE_MKL TRUE)    #ENFORCE/DISABLE usage of MKL
    set(USE_LAPACK TRUE) #ENFORCE/DISABLE usage of LAPACK
    set(USE_BLAS TRUE)   #ENFORCE/DISABLE usage of BLAS

or respectively disable it with `FALSE`. 

The MKL-library is located using the environment variable MKLROOT, which has to be set to the top mkl directory which includes `include` and `lib`. The include and link directories are set as `MKLROOT/include` and `${MKLROOT}/lib/intel64`, if this is incorrect it should be possible to add the correct directories directly in the config.cmake file.

The Eigen-library is located using the cmake find_package function.

The CUDA choice requires the environment $CUDA_PATH to be set, otherwise the cmake enable_language feature is used.

Additional helpful cmake-variables are:

    set(CMAKE_CUDA_ARCHITECTURES 75)
    set(MKL_linker "-Wl,--no-as-needed -lmkl_gf_lp64 -lmkl_gnu_thread -lmkl_core -lgomp -lpthread -lm -ldl")

which are set here with the default values.

### Example config.cmake

    #manually set compiler
    #set(CMAKE_CXX_COMPILER "g++")
    #set(CMAKE_Fortran_COMPILER "gfortran")
    set(CMAKE_CXX_COMPILER "mpicxx")
    set(CMAKE_Fortran_COMPILER "mpif90")

    #set faster release flags
    set(CMAKE_Fortran_FLAGS_RELEASE "-O3 -fno-protect-parens -ffast-math -fopenmp")
    set(CMAKE_CXX_FLAGS_RELEASE "-Ofast -march=native -mtune=intel")

    include_directories( /usr/include ) #FFTW directory include

    set(USE_CUDA TRUE)     #Enforce usage of CUDA
    set(USE_EIGEN TRUE)    #Enforce usage of Eigen
    set(USE_MKL TRUE)      #Enforce usage of MKL

    set(MKL_linker "-Wl,--no-as-needed -lmkl_gf_lp64 -lmkl_gnu_thread -lmkl_core -lgomp -lpthread -lm -ldl")
    set(CMAKE_CUDA_ARCHITECTURES 75)

    #MANUALLY SET PREPROCESSOR FLAGS
    add_compile_definitions(CPP_FFTW3)
    add_compile_definitions(CPP_MPI)
    add_compile_definitions(CPP_MRG)
    #add_compile_definitions(CPP_DEBUG)


## Preprocessor flags
### Hamiltonian description
The following preprocessor flag are automatically set and allow different Hamiltonian implementations in normal space:

* CPP_MKL : Using the sparse matrix implementation of the [Intel Inspector-executor Sparse BLAS Routines](https://software.intel.com/content/www/us/en/develop/documentation/mkl-developer-reference-fortran/top/blas-and-sparse-blas-routines/inspector-executor-sparse-blas-routines.html).
* CPP_EIGEN : Describes the Hamiltonian using the [Eigen library](http://eigen.tuxfamily.org).
* CPP_CUDA : Enables the evaluation the Hamiltonian (and also the FFT Hamiltonian) on the graphic-card.

### Other flags
* CPP_FFTW3 : Signifies the [FFTW3 library](http://www.fftw.org) is installed which is necessary for the discrete fourier implementation of the magnetic-dipolar Hamiltonian.
* CPP_BLAS : Uses BLAS routines to speed up a few operations and dense matrix vector product.
* CPP_LAPACK : Necessary for most dense diagonalization routines.
* CPP_DEBUG : Provides some additional output.
* CPP_MRG : Uses the Mersenne Twister algorithm for generating pseudo-random sequences (Same Random number every time, problem with integer boundary appears after many interations).
* CPP_MPI : Enables some MPI-parallelization (should be expanded and described elsewhere in more detail).
* CPP_SCRIPT : Changes some stops to warnings when inserting zero Hamiltonian entries

## Known Problems
### During compilation
**Error**:
Cannot find Eigen3Config.cmake or eigen3-config.cmake.

**Solution**:
Set Eigen3-DIR as described on the [Eigen website](https://eigen.tuxfamily.org/dox/TopicCMakeGuide.html) in case of multiple installations (using the Matjes config.cmake) and make sure you have an installation including the cmake files there. In case of Ubuntu those files were included in the eigen-dev package.

**Error**:
At linking stage of the compilation (the end) a gigantic number of errors with complaining about invalid characters appears (This happened on archer 2 with the gnu environment).

**Solution**:
Set the linker language to C++ using the manual variable `set(manual_linker_language "CXX")` in the config.cmake file.


### After compilation
**Error message**:
error while loading shared libraries: libmkl_gf_lp64.so: cannot open shared object file: No such file or directory

**Solution**:
The Matjes executable doesn't find the mkl-libraries, manually set the LD_LIBRARY_PATH to the directory including the mkl libraries (eg.`export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/intel/mkl/lib/intel64`), or try to resolve this with the mklvars.sh script provided with mkl.
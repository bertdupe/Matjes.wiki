The Matjes code has several level of parallelization to allow the a significant speedup on cluster. At the moment, we have implemented a two level Message Passing Interface (MPI) or CUDA and one level OpenMP.

### OpenMP parallelization

The openMP parallelization is used when large sums are calculated. Large involves typically 1M terms. This can occur when the lattice size is higher than 1000x1000 for example. It can also be used to accelerate the FFTW.
If the sums are too small then the code slows down with OpenMP is used because of the time offset necessary to block the memory on each thread. Do a simple test on your architecture to evaluate if this parallelization is worth it.

### Cuda parallelization

to come

### MPI parallelization

The MPI parallelization is the more advanced because it is used more often. It have the advantage of being
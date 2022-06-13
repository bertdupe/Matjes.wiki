The Matjes code has several level of parallelization to allow the a significant speedup on cluster. At the moment, we have implemented a two level Message Passing Interface (MPI) or CUDA and one level OpenMP.

### crash course

there are many courses online about the different parallelization. We will give here only a very small introduction so that a beginner user can start with the topic and use basic parallelizations
The different parallelization procedure are divided into 2 parts: the one that share the memory (OpenMP for example) and those who do not share the memory (MPI).
When the parallelization shares memory, there is no need of a communicator to exchange information. The compiler only books some memory regions and executes the calculations on separate cores but on the same node.

![-](https://user-images.githubusercontent.com/26724856/173395706-cd6999ef-39be-4c10-a5e2-3ccc1bf9b7bb.png)

### OpenMP parallelization

The openMP parallelization is used when large sums are calculated. Large involves typically 1M terms. This can occur when the lattice size is higher than 1000x1000 for example. It can also be used to accelerate the FFTW.
If the sums are too small then the code slows down with OpenMP is used because of the time offset necessary to block the memory on each thread. Do a simple test on your architecture to evaluate if this parallelization is worth it.

### Cuda parallelization

to come

### MPI parallelization

The MPI parallelization is the more advanced because it is used more often. It have the advantage of being a splitting the memory used per MPI processes and allow larger calculations
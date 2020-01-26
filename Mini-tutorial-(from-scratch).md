The first step is to log-in to the computer you will be using for running DDalphaAMG. Once there, chose a directory (or create a new one) to host the whole code. Then, from that directory, execute:

```console
git clone https://github.com/Gustavroot/DDalphaAMG.git
cd DDalphaAMG/
make -j 8
```

where we have chosen here **N=8** for the amount of jobs to run simultaneously (i.e. this will be a parallel compilation, which will be much faster than just running `make`).

Most likely, the last line above (i.e. `make -j 8`) will throw multiple errors. We start now fixing those.

## make: mpicc: Command not found

If this error is present, it is most likely due to MPI not being installed or loaded.

If working in a cluster for which you did not configure its interface, then look for either OpenMPI, MVAPICH or any other implementation of MPI, and load the one of your choice (we use OpenMPI). **IMPORTANT**: the MPI implementation to use here has to be **CUDA-aware**.







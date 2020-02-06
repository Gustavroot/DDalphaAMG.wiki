## INSTALLATION AND SETUP

Prior, here are some of our versions:

```console
ramirez@aicomp03:~> mpicc --version
gcc (SUSE Linux) 4.8.5

ramirez@aicomp03:~> mpirun --version
mpirun (Open MPI) 1.10.6

ramirez@aicomp03:~> nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2017 NVIDIA Corporation
Built on Fri_Sep__1_21:08:03_CDT_2017
Cuda compilation tools, release 9.0, V9.0.176
```


The first step is to log-in to the computer you will be using for running DDalphaAMG. Once there, chose a directory (or create a new one) to host the whole code. Then, from that directory, execute:

```console
git clone https://github.com/Gustavroot/DDalphaAMG.git
cd DDalphaAMG/
make -j 8
```

where we have chosen here **N=8** for the amount of jobs to run simultaneously (i.e. this will be a parallel compilation, which will be much faster than just running `make`).

Most likely, the last line above (i.e. `make -j 8`) will throw multiple errors. We start now fixing those.

### make: mpicc: Command not found

If this error is present, it is most likely due to MPI not being installed or loaded.

If working in a cluster for which you did not configure its interface, then look for either OpenMPI, MVAPICH or any other implementation of MPI, and load the one of your choice (we use OpenMPI).

**IMPORTANT**: the MPI implementation to use here has to be **CUDA-aware**.

If you are in the situation of using a cluster you did not configure, then consult your system administrator (or the documentation of said cluster) on how to load a module containing an MPI implementation (**remember**, it has to be CUDA-aware!).

If you are using either your own laptop or a computer system simpler than a cluster (for example, a single node with 2 or 3 or 4 GPUs), then the following will be useful for you: we will describe next how to set-up a combined CUDA+MPI arrangement. Let us do this in a few simple steps:

1. check that you have CUDA installed. If you have a local system administrator, ask for an installation of CUDA to your system. If not, then check [here](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html) for a thorough guide on how to install CUDA from scratch (that installation of CUDA will modify driver-level code, therefore you will need sudo capabilities; if you don't have them, then contact the person that does for a full installation of CUDA to your system). From hereon, we will assume that you have CUDA installed and accessible at CUDA_PATH=/usr/local/cuda/ .

2. now, we need an implementation of MPI installed. Note that we are not using sudo here, i.e. this is a local-user installation. You can find more information on building CUDA-aware OpenMPI [here](https://www.open-mpi.org/faq/?category=buildcuda). For this (we are using OpenMPI here):

   * download the OpenMPI code. Check [this link](https://www.open-mpi.org/software/ompi/) for the latest version. Look for the **current stable release** and download your preferred compression format. In our case: `mkdir ~/installs/; mkdir ~/installs/openmpi/; cd ~/installs/openmpi/; wget https://download.open-mpi.org/release/open-mpi/v4.0/openmpi-4.0.3rc1.tar.gz;`
   * extract: `tar -xvzf openmpi-4.0.3rc1.tar.gz; cd openmpi-4.0.3rc1/;`
   * **this is the most relevant part to link MPI and CUDA**: `./configure --prefix=/home/USER/installs/openmpi/ --with-cuda`. Note that we expressed the value assigned to --prefix as an absolute path and not a relative one. Also, in the output of this execution, check for **CUDA support** (it should say **yes**).
   * compile: `make -j N all`
   * install: `make install`

To make both CUDA and MPI available for execution, set the following two environment variables (preferably, put these two lines in your `.bashr` file):

```console
export PATH=/usr/local/cuda/bin/:$PATH
export PATH=/home/USER/installs/openmpi/bin/:$PATH
```

Finally, specify through the following environment variable the location of the CUDA lib (in case the CUDA installations are not very clean; this can also be set in your `.bashrc`):

```console
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/usr/local/cuda/lib64"
```

-------------------------------------

Once we have CUDA and OpenMPI installed, then it is time to change the Makefile to our specific
needs. For this, go to the Makefile in the main directory of your local clone of DDalphaAMG, and then
change the following variables (we are giving examples here according to our specific installation):

```console
MPI_INCLUDE = /home/USER/installs/openmpi/include/
MPI_LIB = /home/USER/installs/openmpi/lib64/
CUDA_INCLUDE = /usr/local/cuda/include/
CUDA_LIB = /usr/local/cuda/lib64/
```

to the values corresponding to your local installations.

Still in the Makefile, change now the variable NVCC_EXTRA_COMP_FLAGS to the corresponding compute
capability of your GPU. For the variable COMMON_FLAGS, remove the flag -DCUDA_OPT in case no GPU
usage. (when comparing CPU vs GPU performances, a simple way to run both from the same code is to
simply remove the flag -DCUDA_OPT to turn-off GPU usage completely, then compile again and then
run, which will run only on CPU; to enable GPU usage again, add the -DCUDA_OPT flag, compile again
and then run, this will use both CPU and GPU)

**NOTE: this section is incomplete. Currently, although functional (and well-performing), the code with GPU additions is not fully portable. The "environment" on which it is known to work is: gcc-4.8.5, openmpi-1.10.6, nvcc-9.0.176, gcc-std=gnu11. General modifications (in 'form', not in 'content') are currently being implemented in order to make the code fully portable (or as much as possible).**

-------------------------------------

## RUNNING

After setting up everything as specified above, the compilation of DDalphaAMG goes as follows:

```console
make -f Makefile -j N wilson
```

and to run an example of an inversion (note the dot at the beginning of the line):

```console
. run -i sample_devel.ini
```

which will run the configuration located (from the cloning of DDalphaAMG) at conf/ of size 8^4
i.e. conf/8x8x8x8b6.0000id3n1.

-------------------------------------

```console
**LIVE RUN OF EXAMPLE HERE**

Lattice = 16^4

TURN-OFF -DCUDA_OPT

1. set "number of openmp threads: 1" ------> . run -i sample_devel_16to4.ini
   ( times ~ SAP=2.189 s, "WHOLE"=2.81 s )
2. set "number of openmp threads: 2" ------> . run -i sample_devel_16to4.ini
   ( times ~ SAP=1.614 s, "WHOLE"=2.3659 s )

TURN-ON -DCUDA_OPT

1. set "number of openmp threads: 1" ------> . run -i sample_devel_16to4.ini
   ( times ~ SAP=0.167 s, "WHOLE"=2.6107 s )
2. set "number of openmp threads: 2" ------> . run -i sample_devel_16to4.ini
   ( times ~ SAP=0.199 s, "WHOLE"=1.1015 s )

and **NOTE** that in the last case, the coarsest solve consumes ~ 45% of
the whole solve.

```

## INPUT PARAMETERS

Explain what the different parameters in the .ini file mean. Take sample_devel_16to4.ini as an example.

## EXECUTION-TIME EXAMPLES (AND THE RECENTLY-ENABLED OPENMP+CUDA FEATURE)

DDalphaAMG outperforms the Inexact Deflation solver. (show Fig. 8.9 from Matthias Rottmann's thesis; this is with MPI+OpenMP+SSE)

On top of that MPI+OpenMP+SSE high-performing version of DDalphaAMG, the so-far-implemented GPU improvements bring a further speedup:

```console
Lattice=32^4, nr_gpus=2, nr_procs=2

**CPU**
nr_threads= 1, SAP ~ 39.72 s, WHOLE ~ 42.10 s
nr_threads= 2, SAP ~ 29.43 s, WHOLE ~ 32.21 s
nr_threads= 4, SAP ~ 30.76 s, WHOLE ~ 33.57 s

**GPU**
nr_threads= 1, SAP ~ 01.78 s, WHOLE ~ 17.27 s
nr_threads= 2, SAP ~ 01.73 s, WHOLE ~ 13.07 s
nr_threads= 4, SAP ~ 01.83 s, WHOLE ~ 13.46 s
nr_threads= 8, SAP ~ 02.04 s, WHOLE ~ 13.89 s
```

We can also perform tests by fixing the number of OpenMP threads to 1, and changing the number of MPI processes:

```console
Lattice=32^4, nr_gpus=2

**CPU**
nr_mpi_procs= 4, SAP ~ 21.02 s, WHOLE ~ 54.67 s
nr_mpi_procs= 8, SAP ~ 10.96 s, WHOLE ~ 21.20 s
nr_mpi_procs=16, SAP ~ 06.80 s, WHOLE ~ 09.04 s

**GPU**
nr_mpi_procs= 4, SAP ~ 01.90 s, WHOLE ~ 09.70 s
nr_mpi_procs= 8, SAP ~ 02.23 s, WHOLE ~ 08.07 s
nr_mpi_procs=16, SAP ~ 02.93 s, WHOLE ~ 05.73 s
```

## TUNING (THE SMOOTHER, IN PARTICULAR)

From the execution times above, a fair comparison is:

```console
Lattice=32^4, nr_gpus=2, nr_procs=2

**CPU**
nr_threads= 1, SAP ~ 39.72 s, WHOLE ~ 42.10 s

**GPU**
nr_threads= 1, SAP ~ 01.78 s, WHOLE ~ 17.27 s
```

Now, from the input parameters of this solve, we have set:

```console
d0 post smooth iter: 3
```

What if we tune this parameter?


```console
Lattice=32^4, nr_gpus=2, nr_procs=2

**CPU**
iter= 3, SAP ~ 39.72 s, WHOLE ~ 42.10 s (outer FGMRES iters: 14)
iter=15, SAP ~ 94.59 s, WHOLE ~ 96.48 s (outer FGMRES iters:  7)

**GPU**
iter= 1, SAP ~ 02.20 s, WHOLE ~ 36.52 s
iter= 3, SAP ~ 01.77 s, WHOLE ~ 20.86 s
iter=10, SAP ~ 01.81 s, WHOLE ~ 06.37 s
iter=15, SAP ~ 02.10 s, WHOLE ~ 05.50 s (outer FGMRES iters:  4)
```

and with this tuning, we bring the speedup from  ~2.4 up to ~7.65. The reason for this improvement is simple: the smoother GPU-computations are surrounded by sending and retrieving data to-from the GPUs, and sending/receiving is expensive (and algorithmically useless), therefore we increase the intensity of computations by increasing the number of post-smoothing iterations, which doesn't increase the smoothing time too much, but reduces the number of iterations of the outer FGMRES.

Some further tuning possibilities:

 - having tuned the smoother changes the algorithmic setup, which implies that for example some parameters of the K-Cycle have to be re-tuned
 - due to the different way in which cache behaves in the case of GPUs (vs CPUs), a tuning of the block-size might bring further speedups

Let us run again with 16 MPI processes and 1 OpenMP threads (where `iter` is, again, the number of post-smoothing iterations):

```console

**CPU**
iters= 3, WHOLE ~ 09.04 s
iters=15, WHOLE ~ 13.21 s

**GPU**
iters=15, WHOLE ~ 03.64 s
```

## WHEN DOES IT MAKE SENSE TO ENABLE THE `-DCUDA_OPT` FLAG ?

The following examples are based on the above 32^4 lattice times.

**DOES**

Take for example that you choose to use 2 GPUs per node, with a 32^4 local lattice, 2 MPI processes and 1 OpenMP thread. Then:

```console
speedup = 42.0993 / 17.27 = 2.44
```

and in that situation, we are using the most out of those 2 GPUs.

Along the same line, if there is for example a node with 4 GPUs, then using 4 or 8 associated MPI processes might make sense.

In general, it makes sense to enable `-DCUDA_OPT` as long as the smoother at the finest level takes a considerable amount of time compared to the rest of the solve, combined with the possibility to submit jobs to a queueing system that allows you to launch N MPI processes with the same number N of GPUs i.e. a 1-to-1 between GPUs and MPI processes (and perhaps, some further performance could come from launching 2 hyperthreads per MPI process.. compare the lines `nr_threads= 1, SAP ~ 01.78 s, WHOLE ~ 17.27 s` and `nr_threads= 2, SAP ~ 01.78 s, WHOLE ~ 17.27 s` above).

**DOESN'T**

If your hardware consists for example of a blade with 128 cores (say, 256 with hyperthreading) and only 2 GPUs, then it will most likely be a waste of energy and compute time to try and boost your computation with DDalphaAMG+GPU.

## USING THE LIBRARY (as in `main.c` & `main.h`)

Explain the main calls in main.c and main.h

## FUNDAMENTAL GPU-TODOs

1. comparison against QUDA.
2. tests in Juelich machines.
3. creation of Bash scripts that automate everything (installation, setup, tests, etc.).
4. use of pinned memory and (Domain Decomposition) pipelining.
5. switch to half precision for the smoother.
6. GPU threads tuning (we have the option, internally, of changing the number of GPU threads in charge of each lattice site).
7. "traditional" GPU tuning (number of CUDA threads per CUDA block, etc.).
8. further tuning.
9. others ...

## WHAT OTHER IMPROVEMENTS ON DDalphaAMG ARE COMING (SOON) ?

1. coarsest-level GMRES: pipelining, deflation, GPU usage, etc.
2. port prolongation, restriction and intermediate-level smoothers to use GPUs ... ?
3. others ...
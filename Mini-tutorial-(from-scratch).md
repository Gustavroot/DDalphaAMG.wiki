## INSTALLATION AND SETUP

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

F.

## INPUT PARAMETERS

F.

## EXECUTION-TIME EXAMPLES

F.

## WHEN IS IT CONVENIENT TO ENABLE THE `-DCUDA_OPT` FLAG ?

F.

## USING THE LIBRARY (as in `main.c` & `main.h`)

F.

## FUNDAMENTAL GPU-TODOs

F.

## WHAT IMPROVEMENTS ON DDalphaAMG ARE COMING (SOON) ?

F.
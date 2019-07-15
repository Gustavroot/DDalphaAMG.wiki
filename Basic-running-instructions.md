First of all, clone the DDalphaAMG repository locally:

```console
git clone https://github.com/Gustavroot/DDalphaAMG.git
```

This package runs through the use of MPI. There are multiple implementations of MPI, and one
option is OpenMPI. To install OpenMPI do e.g.:

```console
wget https://download.open-mpi.org/release/open-mpi/v1.10/openmpi-1.10.7.tar.gz
tar -xvzf openmpi-1.10.7.tar.gz
cd openmpi-1.10.7/
./configure --prefix=$DIR_USED_FOR_INSTALLATIONS/openmpi/ --with-cuda
make -j 8 all
make install
```

But notice: we are passing here the --with-cuda flag, which will look for an installation of CUDA at
/usr/local/cuda/ (to add more specific flags in your OpenMPI+CUDA installation, please read [this link](https://www.open-mpi.org/faq/?category=buildcuda)). Make sure you have CUDA installed before
proceeding. If DDalphaAMG will be used without GPUs, then simply remove the flag --with-cuda above.

Once we have CUDA and OpenMPI installed, then it's time to change a bit the Makefile to our specific
needs. For this, go to the Makefile in the main directory of your local clone of DDalphaAMG, and then
change the following variables:

CC, MPI_INCLUDE, MPI_LIB, NVCC, CUDA_INCLUDE, CUDA_LIB

to the values corresponding to your local installations.

Change now, still in the Makefile, the variable NVCC_EXTRA_COMP_FLAGS to the corresponding compute
capability of your GPU. For the variable COMMON_FLAGS, remove the flag -DCUDA_OPT in case no GPU
usage. (when comparing CPU vs GPU performances, a simple way to run both from the same code is to
simply remove the flag -DCUDA_OPT to turn-off GPU usage completely, then compile again and then
run, which will run only on CPU; to enable GPU usage again, add the -DCUDA_OPT flag, compile again
and then run, this will use both CPU and GPU)

Finally, specify through the following environment variable the location of the CUDA lib:

```console
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/usr/local/cuda/lib64"
```

-------------------------------------

After setting up everything as specified above, the compilation of DDalphaAMG goes as follows:

```console
make -f Makefile -j 8 wilson
```

and to run an example configuration inversion:

```console
. run -i sample_devel.ini
```

which will run the configuration located (from the cloning of DDalphaAMG) at conf/ of size 8^4
i.e. conf/8x8x8x8b6.0000id3n1.

-------------------------------------

WARNING: if CUDA's compiler (nvcc) is not available, this library won't be able to be compiled, because
(as you can see in the Makefile) the whole linkage process is done through nvcc. The linkage:

```console
dd_alpha_amg : $(OBJ) $(OBJ_CUDA)
	$(NVCC) --compiler-options='$(OPT_VERSION_FLAGS)' $(NVCC_EXTRA_COMP_FLAGS) $(LIMEH) -o $@ $(OBJ) $(OBJ_CUDA) $(H5LIB) $(LIMELIB) -lm

dd_alpha_amg_db : $(OBJDB) $(OBJ_CUDADB)
	$(NVCC) -g --compiler-options='$(DEBUG_VERSION_FLAGS)' $(NVCC_EXTRA_COMP_FLAGS) $(LIMEH) -o $@ $(OBJDB) $(OBJ_CUDADB) $(H5LIB) $(LIMELIB) -lm
```

will have to be changed to use mpicc instead of nvcc, in case of not having CUDA installed.
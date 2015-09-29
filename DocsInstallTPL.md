Taxila LBM is built upon PETSc http://www.mcs.anl.gov/petsc/ , the Portable Extensible Toolkit for Scientific Computing.  All of our data structures, I/O, and parallelization strategies are provided by PETSc.

###Getting PETSc

See the PETSc download website at http://www.mcs.anl.gov/petsc/download/index.html

We recommend installing the most recent release version.


###Installing PETSc

Installing PETSc (version 3.3 or higher required) can take some effort.  Here are some detailed instructions for local machines and for parallel machines.  Most PETSc dependencies can be installed automatically by PETSc.  Here we'll do a default install, using gnu compilers and debugging flags for development.

Note there are many more sets of installation possibilities -- see the PETSc website at http://www.mcs.anl.gov/petsc/


    1. Make sure you have a blas/lapack installation.  Most machines have these in a default location:

    ls -l /usr/lib/libblas* /usr/lib/liblapack* 

    If not, fear not -- PETSc can install these for you (see PETSc installation documentation).

    2. Check if you have an MPICH2/Open-MPI installation.  

    2a. If you use modules (to check, do a "module avail"):
  
      # load the MPI module
      module load [mpi_module_name] 

      # note the MPIHOME -- this will be called $MPIHOME from here on out.
      module display [mpi_module_name] 

    2b. If you don't use modules, check and see if MPI is already installed:

      which mpicc 

    If so, MPIHOME is given by the result of the above command, minus the {{{bin/mpicc}} part.

    2c. If none of the above works, fear not -- PETSc can install MPICH2 for you.  

    3. Configure PETSc with a chosen PETSC_DIR and PETSC_ARCH.  PETSC_DIR is simply the top level directory where you downloaded PETSc.  PETSC_ARCH is simply a reference to keep multiple PETSc installations separate.  You can use ANYTHING for PETSC_ARCH, but some things make more sense than others.  On most machines, I'd recommend the format "OS-COMPILER-LANGUAGE-DEBUG", so, for instance, "linux-gnu-c-debug", or, "linux-pgi-cxx-opt", or similar.  Here we'll install a vanilla version, so we'll use "linux-gnu-c-debug". 

    in bash:

    cd petsc-3.3-p2/
    export PETSC_DIR=`pwd`
    export PETSC_ARCH=linux-gnu-c-debug


    in tcsh:

    cd petsc-3.3-p2/
    setenv PETSC_DIR `pwd`
    setenv PETSC_ARCH linux-gnu-c-debug


    Then, configure:

    ./config/configure.py --download-hdf5=1 --with-blas-lapack-dir=/usr/lib --with-mpi-dir=${MPIHOME}

    or, if you don't have MPI installed,

    ./config/configure.py --download-hdf5=1 --with-blas-lapack-dir=/usr/lib --download-mpich=1

     or as appropriate for your blas/lapack/mpi installation.

    This step takes the longest.  Here we build with HDF5 -- this is not necessary but is convenient for 3D visualization.


    4. Once this has succeeded, follow the instructions given by PETSc, which will include a step to "make", "make install", and "make test".


    5. You should now be able to use the Makefiles provided with lbm code, which use the mpif90 environments set by 

    ${PETSC_DIR}/${PETSC_ARCH}/bin/mpif90.



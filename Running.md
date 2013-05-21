After succesfully [[compiling]] the code, one has access to several executables.  The main code for wave propagation simulations is

```
[home dir]/quake/forward/psolve
```

Running [[Hercules]] entails executing `psolve`. How to actually get `psolve` running depends on the parallel engine and machine being used. The most simple way to run the program is in sequential mode.  That is as simple as:

```
./psolve <input file>
```

On the other hand, running in parallel may require additional instructions. If using Open MPI or MPICH on a Mac or Linux computer, the executing command will look something like this:

```
./mpirun -n <num of pes> psolve <input file>
```

In more sophisticated supercomputers, the running command may look different and require some kind of scripts, but the basic principle is the same. Running in a Cray supercomputer like Kraken or Blue Waters, the final executing command may be similar to one of the following:

```bash
aprun -n <num of cores> psolve <input file>

aprun -n ${PBS_NNODES} psolve <input file>

aprun -B psolve <input file>
```

We will explain what the input file requires later. Running the program also requires to set up correctly a companion set files and output directories.


The input files may vary depending on the options given in the main input file. The main input file is traditionally called: `parameters.in`. The following set up is the most commonly 



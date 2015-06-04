Here are some basic instructions on how to run Hercules-GPU on OLCF's Titan.

**Step 1: SSH Key**

The first step is to make sure you have setup your SSH key correctly in your Titan environment, and that you have also registered the SSH key with your account on Github. For this, you can review the instructions in the [[Download]] documentation, and follow the steps provided by Github [here](http://help.github.com/articles/generating-ssh-keys).

**Step 2: Download Hercules**

This is the same as documented in the [[Download]] page. Once you are logged-in on Titan, simply type the following to load the git version control system:

```
> module add git
```

Then create a local clone of the Hercules repository with the command:

  ```
> git clone -b gpudev git@github.com:CMU-Quake/hercules.git
  ```

and everything should smoothly (provided your SSH key is correctly setup). Again, the [[Download]] page offers additional details of what you should expect to see upon a successful download.

**Step 3: Create a User File**

This is probably the key aspect to compiling the code successfully on Titan. Go into the Hercules directory and create a file called `user.mk`, as follows

```
> cd hercules
> touch user.mk
> emacs user.mk
```
and insert the following text in that file

```bash
# System definition
# -----------------

SYSTEM = XK7

# Main compilation setup
# ----------------------

CFLAGS = -O3
NVFLAGS += --compiler-options "-O3"

# Compilation flags
# -----------------

# CVM and IO related:
IO_CFLAGS = -DUSECVMDB -DSCEC -DPROCPERNODE=1 -DNO_OUTPUT
IO_CPPFLAGS = -DUSECVMDB -DSCEC -DPROCPERNODE=1 -DNO_OUTPUT

# Earthquake related
SOLVE_CFLAGS = -DHALFSPACE -DBOUNDARY
SOLVE_CPPFLAGS = -DHALFSPACE -DBOUNDARY

# IOBUF
IOBUF_INC = ${CRAY_IOBUF_DIR}
```

Both the Hercules-CPU and Hercules-GPU executables may be instrumented to collect performance statistics (CPU and GPU FLOPS, MPI bytes sent/received), which are saved in the output file stat-perf.txt. However, the CUDA performance instrumentation is currently inoperative on Titan so GPU statistics cannot be collected for Hercules-GPU on that system. To activate performance instrumentation for both executables, one can set these compilation flags in user.mk:

```
# Performance related
# Enable FLOP/MPI performance tracking
ENABLE_PERF = 1
# Utilize MPICH2 API (enable only if using MPICH2 MPI library)
PERF_MPI_MPICH2 = 1
```

**Step 4: Compile**

Titan has different compilation environments.  Using the `user.mk` shown above one should compile using the Cray compiler environment without problem. As Hercules-GPU is a hybrid CPU/GPU application, activate the CUDA toolkit module. On Titan, the IOBUF filesystem buffering module also must be activated. If you wish to compile Hercules with performance tracking enabled, load the PAPI module.

```
> module load cudatoolkit
> module load iobuf
> module load papi
> make
```
Recall you can see what modules you have active with the `module list` command, and what is available in the system with the `module avail` command.

**Step 5: Preparing for a Run --- Setting up the Etree**

You will obviously need all the necessary input files in order to run Hercules. The typical list of files is detailed in the [[Running]] documentation. Here we simply add some additional explanation about preparing your crustal structure database (etree). Etrees are typically large files, so they need to be distributed in the Lustre system for optimal querying performance. For that you need to prepare the file accordingly.

First, go to your scratch and create the directory where you will place your etrees.

```
> cd ~scratch/
> mkdir cvmetrees
```

Now, configure this directory so that all the files in it be distributed among the available OSTs.

```
> lfs setstripe -s 1g -c 160 cvmetrees
> lfs gestripe cvmetrees
```

The first line prepares the directory to have files distributed among 160 OSTs with stripes of size 1 Gb. The second line is for you to confirm that the operation was correct. Now you can copy any etree from other directory or from NCSA's Nearline into this directory and it will immediately be distributed in the same way.

```
> cp ~scratch/tmp-etree-location/myetree.e ~scratch/cvmetrees/.
> cd ~scratch/cvmeetrees
> lfs getstripe myetree.e
```

The above instructions copy an existing etree at a temporary location into the `cvmetrees` directory and then lists the file's stripes. This should generate a long list of 160 lines, one for each OST.

**Step 6: Preparing for a Run --- Preparing the runscript**

The next step is preparing the run shell script. Here is an example that will serve most purposes for Titan. The run here is configured to use 64 nodes, with 16 cores and one GPU per node, for a total of 1024 CPU cores and 64 GPUs. The request is for 1 hour and 0 minutes. The run is identified with "myRunName".  These are all things the user will need to define for each particular case. Pay particular attention to the fact that the total number of cores needs to be given when calling `aprun`.

```bash
#!/bin/bash
#PBS -l nodes=64
#PBS -l walltime=01:00:00
#PBS -N myRunMame
#PBS -j oe
#PBS -A <your project account>

# Number of cores to use
NUM_CORES=1024
PROC_PER_NUMA=8
AFINITY_FLAG="-j 0"
#AFINITY_FLAG="-j 1"

# Enable GPU to be shared among all processes on node
export CRAY_CUDA_PROXY=1

echo
cd $PBS_O_WORKDIR
date
echo

# --------------------------------------------------------------------
# IOBUF
# --------------------------------------------------------------------

module load iobuf

export IOBUF_PARAMS="*slip*.in:count=160:shared,*force_process*.*:size=1M:count=160:prefetch=0:shared,*.e:size=1G:co
unt=160:prefetch=0:shared,*station.*:size=1M:count=160:prefetch=0:shared,planedisplacement*:size=1M:count=160:shared,*stat-*:size=1M:count=4:prefetch=0:shared"

# -------------------------------------------------------------------
# Run Parameters
# -------------------------------------------------------------------

PSOLVE=psolve.gpu
MY_JOB_DIR=/lustre/atlas/scratch/USER/PROJDIR/hercules/run

# -------------------------------------------------------------------
# print PBS parameters for logging purpose
# -------------------------------------------------------------------

echo "Initial dir ..."
pwd
echo
echo "Changing to PBS_O_WORKDIR ..."
cd ${PBS_O_WORKDIR}
pwd
echo
echo "The job parameters are ..."
echo
echo "Number of compute nodes: " ${PBS_NUM_NODES}
echo "Number of cores        : " ${NUM_CORES}
echo "Processes per NUMA     : " ${PROC_PER_NUMA}
echo
echo "The code running is ..."
echo ${PSOLVE}
echo

# -------------------------------------------------------------------
# print some of the simulation parameters from numerical.in
# -------------------------------------------------------------------

grep -i = inputfiles/parameters.in | grep -v '#'

# -------------------------------------------------------------------
# run psolve
# -------------------------------------------------------------------

echo
echo THE RUN...
echo

aprun -n ${NUM_CORES} -S ${PROC_PER_NUMA} ${AFINITY_FLAG} ${MY_JOB_DIR}/${PSOLVE} ${MY_JOB_DIR}/inputfiles/parameters.in

# EOF

```

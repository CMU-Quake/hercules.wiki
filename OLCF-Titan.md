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

To activate the performance instrumentation, one can set these compilation flags:

```
# Performance related
# Enable FLOP/COMM/MPI performance tracking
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

The next step is preparing the run shell script. Here is an example that will serve most purposes for Titan. The run here is configured to use X nodes, with X cores per node, for a total of cores equal X. The request is for X hour and XX minutes. Emails are sent when the run starts and ends/fails. The run is identified with "myRunName".  These are all things the user will need to define for each particular case. Pay particular attention to the fact that the total number of cores needs to be given when calling `aprun`.

TBD

The following are the necessary steps to successfully download and install Hercules on [Blue Waters](https://bluewaters.ncsa.illinois.edu/) at [NCSA](http://www.ncsa.illinois.edu/).

**Step 1: SSH Key**

The first step is to make sure you have setup your SSH key correctly in your Blue Waters environment, and that you have also registered the SSH key with your account on Github. For this, you can review the instructions in the [[Download]] documentation, and follow the steps provided by Github [here](http://help.github.com/articles/generating-ssh-keys).

**Step 2: Download Hercules**

This is the same as documented in the [[Download]] page. Once you are logged-in on Blue Waters, simply type:

  ```
> git clone git@github.com:CMU-Quake/hercules.git
  ```

and everything should smoothly (provided your SSH key is correctly setup). Again, the [[Download]] page offers additional details of what you should expect to see upon a successful download.

**Step 3: Create a User File**

This is probably the key aspect to compiling the code successfully on Blue Waters. Go into the Hercules directory and create a file called `user.mk`, as follows

```
> cd hercules
> touch user.mk
> emacs user.mk
```
and insert the following text in that file

```bash
SYSTEM = XT5

CPPFLAGS += -DUSE_IOBUF=1
IOBUF_INC=/opt/cray/iobuf/default/lib/iobuf.o

ifdef IOBUF_INC
CPPFLAGS += -I$(IOBUF_INC)
endif

CFLAGS += -O3
CPPFLAGS += -DUSE_IOBUF=1

# I/O
# definining the SCEC macro prevents CVM database replication

IO_CPPFLAGS = -DUSECVMDB -DSCEC -DPROCPERNODE=4000 -DNO_OUTPUT
IO_CFLAGS = -DUSECVMDB -DSCEC -DPROCPERNODE=4000 -DNO_OUTPUT

# Earthquake related
SOLVE_CFLAGS = -DHALFSPACE -DBOUNDARY
SOLVE_CPPFLAGS = -DHALFSPACE -DBOUNDARY
```

Alternatively, one can use other compilation flags such as

```
CFLAGS += -fastsse
```

This particular flag, however, cannot be used with all compilers. See details in the next section.

**Step 4: Compile**

Blue Waters has different compilation environments.  We have tested Hercules with the default Cray compiler and with both GNU and PGI compilers. Using the `user.mk` shown above one should compile using the GNU environment without problem.  For that you first need to unload the Cray environment and load the GNU environment.

```
> module swap PrgEnv-cray PrgEnv-gnu
> module load iobuf
> make
```

Note that we also loaded the `iobuf` module to activate IO buffering libraries. If you want to use the `-fastsse` option for additional optimization, then add the flag to the `user.mk` file and compile using PGI compilers

```
> module unload PrgEnv-cray
> module load PrgEnv-pgi
> module load iobuf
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

The next step is preparing the run shell script. Here is an example that will serve most purposes for Blue Waters and for other similar systems. The run here is configured to use 10 nodes, with 32 cores per node, for a total of cores equal 320, using the XE partition of Blue Waters. The request is for 1 hour and 30 minutes. Emails are sent when the run starts and ends/fails. The run is identified with "myRunName".  These are all things the user will need to define for each particular case. Pay particular attention to the fact that the total number of cores needs to be given when calling `aprun`.

```bash
#!/bin/bash -l
#PBS -l nodes=10:ppn=32:xe
#PBS -l walltime=01:30:00 
#PBS -N myRunName
#PBS -j oe
#PBS -M myemail@my.institution.edu
#PBS -m abe

echo
cd $PBS_O_WORKDIR
date
echo

# --------------------------------------------------------------------
# Flags especific to Cray Systems
# --------------------------------------------------------------------

MPICH_PTL_UNEX_EVENTS=480000
export MPICH_PTL_UNEX_EVENTS
ulimit -c unlimited

# --------------------------------------------------------------------
# IOBUF parameters
# --------------------------------------------------------------------

module load iobuf

export IOBUF_PARAMS="*slip*.in:count=160:shared,*force_process*.*:size=1M:count=160:prefetch=0:shared,*.e:size=1G:count=160:prefetch=0:shared,*station.*:size=1M:count=160:prefetch=0:shared,planedisplacement*:size=1M:count=160:shared,*stat-*:size=1M:count=4:prefetch=0:shared"

# -------------------------------------------------------------------
# Run Parameters
# -------------------------------------------------------------------

PSOLVE=psolve
MY_JOB_DIR=/path/to/my/job/dir

# -------------------------------------------------------------------
# print PBS parameters for logging purpose
# -------------------------------------------------------------------

echo "Initial dir ..."
pwd
echo
echo "Changing to PBS_O_WORKDIR ..."
cd ${PBS_O_WORKDIR}
pwd  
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

aprun -n 320 ${PSOLVE} ${MY_JOB_DIR}/inputfiles/parameters.in

# EOF

date
```

We typically save the above script with the names `run.sh` or `run.pbs`.

**Step 7: Running**

Once you have all of the above under control, you can send the run with the simple queue command

```
> qsub run.pbs
```
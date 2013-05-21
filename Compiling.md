Compiling [[Hercules]], as any other software, depends on the machine specifications, available compilers, and user preferences.  Here, we explain only the basic information for compiling the code on two basic systems of most common use by Hercules team of developers.

## Just compiling ##

Assuming the code were ready to be compiled "out of the box" using the default options stored in the repository version, compiling the code is as simple as typing:

```
> make
```

However, having a clean compilation just after downloading is very unlikely. The most plausible scenario is that you will need to set up a personalized `user.mk` file before compiling.  Once that is done properly, compiling is just as simple as indicated above.  

To clean a pre-compiled version on disk (to compile again from scratch), one can use two different options:

```
> make clean
```

which cleans all the libraries and temp files (\*.o,\*~) but preserves the executables, or

```
> make cleanall
```

which cleans all the libraries, temp files, and the executables (target) files as well.

### Warning! ###

When compiling, the command `make` will call the `Makefile` script that contains the compiling sequence. This file, in turn, will call two additional configuration files, `common.mk` and `system.mk`.  As a general rule, **do not change these files**. If you need to add a new system configuration to `system.mk`, consult first with the code administrator. If you need to change anything else in these files, use the `user.mk` file instead, as explained below.

## Compiling using _user.mk_ (preferred option) ##

The above "out of the box" compilation procedure, however, will most probably not work in all systems just like that.  The user will then need to use a configuration file to set up his/her options, and either define a system configuration or use one of the pre-configured systems. For this purpose, both the `Makefile` and the `system.mk` files have an `-include` flag that invoques a user define file called `user.mk`, where the user can override and/or define specific compilation flags and definitions. The following is a standard `usr.mk` file.

```bash

# System definition
# -----------------

SYSTEM = XT5

# Main compilation setup
# ----------------------

CFLAGS += -fastsse -O3
#CFLAGS += -g -O0 -DDEBUG

# Compilation flags
# -----------------

# CVM and IO related:

IO_CFLAGS = -DUSECVMDB -DSCEC -DPROCPERNODE=1 -DNO_OUTPUT
IO_CPPFLAGS = -DUSECVMDB -DSCEC -DPROCPERNODE=1 -DNO_OUTPUT

# Earthquake related

SOLVE_CFLAGS = -DHALFSPACE -DBOUNDARY
SOLVE_CPPFLAGS = -DHALFSPACE -DBOUNDARY
```

## Predefined systems ##

The `system.mk` file has various predefined systems that have been used in the past or are currently being used.  They two most commonly employed today, provided here only for reference, are, first, for a Mac:

```bash
ifeq ($(SYSTEM), MACBOOK)
    MPI_DIR       = /usr/
    MPI_INCLUDE   = $(MPI_DIR)/include/openmpi/ompi/mpi/cxx
    CC            = $(MPI_DIR)/bin/mpicc
    CXX           = $(MPI_DIR)/bin/mpicxx
    LD            = $(MPI_DIR)/bin/mpicxx
    CXXFLAGS     += -DMPICH_IGNORE_CXX_SEEK
    CFLAGS       += -Wall
    CPPFLAGS     += -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
endif
```

and, second, for a Cray supercomputer like Kraken or Blue Waters:

```bash
ifeq ($(SYSTEM), XT5)
    CC            = cc
    CXX           = CC
    LD            = CC
    CFLAGS       += -DBIGBEN 
    LDFLAGS      += 
    ifdef IOBUF_INC
        CPPFLAGS += -I${IOBUF_INC}
    endif        
    CPPFLAGS     += -D_USE_FILE_OFFSET64 -D_FILE_OFFSET_BITS=64 -D_USE_LARGEFILE64
endif
```

## Special notes ##

### Blue Waters ###

To compile in Blue Waters at NCSA, copy the `user.mk` file above and use the PGI programing environment.  Change from Cray to PGI following:

```bash
> module unload PrgEnv-cray
> module lad PrgEnv-pgi
> make clean
> make
```












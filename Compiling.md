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

### <span style="color: #CC0033">Warning!</span> ###

When compiling, the command `make` will call the `Makefile` script that contains the compiling sequence. This file, in turn, will call two additional configuration files, `common.mk` and `system.mk`.  As a general rule, **do not change these files**. If you need to add a new system configuration to `system.mk`, consult first with the code administrator. If you need to change anything else in these files, use the `user.mk` file instead, as explained below.

## Compiling using _user.mk_ (preferred option) ##

The above "out of the box" compilation procedure, however, will most probably not work in all systems.  The user will then need to use a configuration file to set up his/her options and either define a system configuration or use one of the pre-configured systems.
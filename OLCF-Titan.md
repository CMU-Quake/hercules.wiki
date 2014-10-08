Here are some basic instructions on how to run Hercules on OLCF's Titan.

### Downloading

Titan has git active on the login nodes, so there is no need of loading a module to use git commands. But before you attempt to download the code from GitHub, make sure you have registered your SSH key in your .ssh/ directory in Titan on GitHub ([[https://help.github.com/articles/generating-ssh-keys/]]).  If you have already done so, downloading the code is as simple as:

`git clone git@github.com:CMU-Quake/hercules.git`

### Compiling

**CPU**

The default programming environment in Titan is `PrgEnv-pgi`, which works well with the CPU version of the code. If no special 
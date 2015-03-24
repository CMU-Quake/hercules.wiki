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
and insert the following in that file

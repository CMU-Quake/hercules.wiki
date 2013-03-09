There are several ways to download Hercules from the CMU-Quake GitHub repository. They can vary depending on your organization membership status and permissions. Currently, we are only granting access to the CMU developers. We plan to extend access to SCEC developers in the future upon request. As a general rule, the easiest way to download the code is following GitHub standards. Assuming you have an active GitHub account and have been added to the member's list of the CMU-Quake GitHub organization (otherwise you woldn't even be reading this), the following is a summary of the steps you will have to take:

1. Setup your SSH key. You may already have an SSH key in your ~/.ssh directory. If you do not have one, you can see instructions to set it up [here](https://help.github.com/articles/generating-ssh-keys).

2. Send your SSH public key to the group owner to be granted access. You will not be able to download the code until your key has been registered.

3. Get a local copy of your repository. If you are downloading the code from a terminal, simply type:

  ```
> git clone git@github.com:CMU-Quake/hercules.git
  ```
 
  If everything goes right, you should see something similar to the following output:
  
  ```bash
Cloning into 'hercules'...
remote: Counting objects: 162, done.
remote: Compressing objects: 100% (136/136), done.
remote: Total 162 (delta 15), reused 162 (delta 15)
Receiving objects: 100% (162/162), 4.57 MiB | 3.34 MiB/s, done.
Resolving deltas: 100% (15/15), done.
  ```
  
  And you should now have a copy of hercules in the local directory from which you cloned the code.
  
  ```bash
> ls -lat | grep hercules
drwxr-xr-x  9  userid groupid  4.0K  Month D  hh:mm  hercules
  ```

Congratulations! Now you can work on your local copy, make modifications, compile and run Hercules. 

**Note:** Depending on your membership you may be able to push changes back to the GitHub repository or not.
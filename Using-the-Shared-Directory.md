# The Shared Directory

Sharing files between your host machine and the docker container is handled by a shared directory. Any files in the shared directory are shared between both the host machine and the container. Both can read, write and change files found there.

The shared directory is created for you automatically when you run the `docker create ...` command described in the installation instructions. On your host the shared directory is the directory you were in when you ran `docker create`. On the container the shared directory is available in `/data`.

If you do all of your work in the container from within `/data` that work will automatically be saved and available on the host machine.


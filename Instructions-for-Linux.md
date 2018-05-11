# Instructions for linux
## For popular Distributions
If you are running a popular distribution of linux such as Ubuntu, Debian, Fedora, or CentOS please refer to your distributions page here:

 * [ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
 * [debian](https://docs.docker.com/install/linux/docker-ce/debian/)
 * [centos](https://docs.docker.com/install/linux/docker-ce/centos/)
 * [fedora](https://docs.docker.com/install/linux/docker-ce/fedora/)

Otherwise, check your system's package manager or help documents.

## Acquire the Docker Image

### Using DockerHub

`docker pull fssc/fermibottle`

### Or using a local tarball

`unzip fermibottle.tar.zip && docker load < fermibottle.tar`

## Create a container from the FermiBottle image (Linux)

1. Open a terminal and navigate to your desired working directory. This directory will be shared with the container so you can save work onto your local machine. `cd my/awesome/shared/directory`
1. Create a new FermiBottle container:
```
docker create -it \
-e HOST_USER_ID=`id -u $USER` \
-e DISPLAY=$DISPLAY \
-v /tmp/.X11-unix:/tmp/.X11-unix \
-v "`pwd`":/data \
-p 8888:8888 \
fssc/fermibottle
```

## Using the container

1. A long string of numbers and letters should be printed to your screen from the `create` command. This is your _CONTAINER ID_. You can use this directory. Also you can use the container name docker assigned. Look it up with `docker ps -a`
1. Start and enter the container with `docker start CONTAINER_ID_OR_NAME && docker attach CONTAINER_ID_OR_NAME`. Be sure to replace CONTAINER_ID_OR_NAME with your container's ID or its Name.
1. Welcome to FermiBottle! You can exit the container and shut it down by typing `exit` into the container's terminal. Or you can leave the container running in the background with `Ctrl-p + Ctrl-q`.
1. If you shut down a container, return to it with `docker start CONTAINER_ID_OR_NAME && docker attach CONTAINER_ID_OR_NAME`.
1. If a container is already running, reattach to a it (get into the command line) with `docker attach CONTAINER_ID_OR_NAME`.
1. The shared directory is in the container at `/data`.

If you were successful, we recommend you try not to make duplicate containers by running `docker create` again. It can be frustrating if you lose track of which one all of your work was done in if it wasn't saved to the shared directory.


#### Jupyter Notebooks

Run a jupyter notebook from within the container with `notebook`
That command is an alias provided for you. It is equivalent to
`jupyter notebook --ip 0.0.0.0 --no-browser`.
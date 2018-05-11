# Instructions for Linux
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

The big string of numbers and letters that gets printed out is your _Container ID_. That can be hard to remember so you may instead want to use the _NAME_. These should both be listed for you if you run `docker ps -a`.

If you were successful, we recommend you try not to make duplicate containers by running `docker create` again. It can be frustrating if you lose track of which one all of your work was done in if it wasn't saved to the shared directory.


# Instructions for linux
## For popular Distributions
If you are running a popular distribution of linux such as Ubuntu, Debian, Fedora, or CentOS please refer to your distributions page here:

 * [ubuntu](https://docs.docker.com/install/linux/docker-ce/ubuntu/)
 * [debian](https://docs.docker.com/install/linux/docker-ce/debian/)
 * [centos](https://docs.docker.com/install/linux/docker-ce/centos/)
 * [fedora](https://docs.docker.com/install/linux/docker-ce/fedora/)

Otherwise, check your system's package manager or help documents.

### Acquire the Docker Image

##### Using DockerHub

`docker pull areustle/fermibottle`

##### Using local tarball

`unzip fermibottle.tar.zip && docker load < fermibottle.tar`

### Run the image to create a container (Linux)

```
docker run -it \
-e HOST_USER_ID=`id -u $USER` \
-e DISPLAY=$DISPLAY \
-v /tmp/.X11-unix:/tmp/.X11-unix \
-v `pwd`:/data \
-p 8888:8888 \
areustle/fermibottle
```

## Usage instructions

Exit and shutdown an existing container with `exit` in the container's shell

Find the CONTAINER_ID of a container with `docker ps -a`

Restart a stopped container in the background with `docker start CONTAINER_ID` or `docker start CONTAINER_NAME`

Attach to a running container (get into the shell) with `docker attach CONTAINER_ID` or `docker attach CONTAINER_NAME`

#### Jupyter Notebooks

Run a jupyter notebook from within the container with `notebook`
That command is an alias provided for you. It is equivalent to
`jupyter notebook --ip 0.0.0.0 --no-browser`.
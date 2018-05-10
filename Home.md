# FermiBottle documentation
Welcome to the FermiBottle Wiki, home for documentation in support of the Fermi Summer School containerized analysis environment.

## Getting Started

In 2018 the Fermi Summer School will be distributing a Docker container pre-loaded with many of the necessary tools you will require to do Fermi Analysis. This Docker container is called FermiBottle and includes the Fermi ScienceTools, the Heasarc Ftools, Python 2.7 and associated libraries along with a host of other programs.

## Install instructions

To get set up and running you will need to first install Docker, then install the FermiBottle container. Documentation has been prepared for each of the 3 main operating systems we will support. Of them we recommend you use one of the Unix based systems (Mac OS, or Linux) as they have the fewest gotchas.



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

### Run the image to create a container (MacOS)
This requires XQuartz to be installed and the "Allow Connections from Network Clients" option to be selected in 
XQuartz > Preferences > Security. 

Quit XQuartz after setting this option.

On the command line run:

```
xhost + 127.0.0.1 && \
docker run -it \
-e HOST_USER_ID=`id -u $USER` \
-e DISPLAY=docker.for.mac.localhost:0 \
-v `pwd`:/data \
-p 8888:8888 \
areustle/fermibottle
```

### Run the image to create a container (Windows)
For instructions on running on Windows, see the [Instructions for installing Docker on Windows](https://github.com/FermiSummerSchool/FermiBottle/wiki/Instructions-for-installing-Docker-on-Windows) wikipage 


## Usage instructions

Exit and shutdown an existing container with `exit` in the container's shell

Find the CONTAINER_ID of a container with `docker ps -a`

Restart a stopped container in the background with `docker start CONTAINER_ID` or `docker start CONTAINER_NAME`

Attach to a running container (get into the shell) with `docker attach CONTAINER_ID` or `docker attach CONTAINER_NAME`

#### Jupyter Notebooks

Run a jupyter notebook from within the container with 
`jupyter notebook --ip 0.0.0.0 --no-browser`

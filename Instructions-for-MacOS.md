# Mac OS

## Acquire Docker

The Docker Community Edition (CE) installer is an open source program provided for the docker community.
Docker provides installation instructions [Here](https://docs.docker.com/docker-for-mac/install/)


## Acquire the Docker Image

### Using DockerHub

`docker pull fssc/fermibottle`

### Using local tarball

`unzip fermibottle.tar.zip && docker load < fermibottle.tar`


## Create a container from the FermiBottle image (MacOS)

1. This requires XQuartz to be installed and the _"Allow Connections from Network Clients"_ option to be selected in XQuartz > Preferences > Security. This menu is accessed from the
1. **Quit XQuartz after setting this option.**
1. Open a terminal and navigate to your desired working directory. This directory will be shared with the container so you can save work onto your local machine. `cd my/awesome/shared/directory`
1. Create a new FermiBottle container:
```
xhost + 127.0.0.1 && \
docker create -it \
-e HOST_USER_ID=`id -u $USER` \
-e DISPLAY=docker.for.mac.localhost:0 \
-v "`pwd`":/data \
-p 8888:8888 \
fssc/fermibottle
```

## Using the container.

1. A long string of numbers and letters should be printed to your screen from the `create` command. This is your _CONTAINER ID_. You can use this directory. Also you can use the container name docker assigned. Look it up with `docker ps -a`
1. Start and enter the container with `docker start CONTAINER_ID_OR_NAME && docker attach CONTAINER_ID_OR_NAME`. Be sure to replace CONTAINER_ID_OR_NAME with your container's ID or its Name.
1. Welcome to FermiBottle! You can exit the container and shut it down by typing `exit` into the container's terminal. Or you can leave the container running in the background with `Ctrl-p + Ctrl-q`.
1. If you shut down a container, return to it with `docker start CONTAINER_ID_OR_NAME && docker attach CONTAINER_ID_OR_NAME`.
1. The directory you shared from your host machine is mounted to `/data`.

If you were successful, we recommend you try not to make duplicate containers by running `docker create` again. It can be frustrating if you lose track of which one all of your work was done in if it wasn't saved to the shared directory.


## Jupyter Notebooks

Run a jupyter notebook from within the container with `notebook`
That command is an alias provided for you. It is equivalent to
`jupyter notebook --ip 0.0.0.0 --no-browser`.
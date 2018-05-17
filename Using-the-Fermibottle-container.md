# Using the container

1. A long string of numbers and letters should be printed to your screen from the `create` command. This is your _CONTAINER ID_. You can use this directly. Also you can use the container _NAME_ docker assigned. Look it up with `docker ps -a`
1. Start and enter the container with `docker start CONTAINER_ID_OR_NAME && docker attach CONTAINER_ID_OR_NAME`. Be sure to replace CONTAINER_ID_OR_NAME with your container's ID or its Name.
1. Welcome to FermiBottle! You can exit the container and shut it down by typing `exit` into the container's terminal. Or you can leave the container running in the background with `Ctrl-p + Ctrl-q`.
1. If you shut down a container, return to it with `docker start CONTAINER_ID_OR_NAME && docker attach CONTAINER_ID_OR_NAME`.
1. If a container is already running, reattach to a it (get into the command line) with `docker attach CONTAINER_ID_OR_NAME`.
1. The shared directory is in the container at `/data`.

## Jupyter Notebooks

Run a jupyter notebook from within the container with `notebook`.
That command is an alias provided for you. It is equivalent to
`jupyter notebook --ip 00.00.00.00 --no-browser`.

You cannot have more than one jupyter notebook running at a time in FermiBottle by default. Forward more ports during the create step if you want to run more notebooks.
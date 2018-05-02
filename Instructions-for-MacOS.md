a
## Usage instructions

Exit and shutdown an existing container with `exit` in the container's shell

Find the CONTAINER_ID of a container with `docker ps -a`

Restart a stopped container in the background with `docker start CONTAINER_ID` or `docker start CONTAINER_NAME`

Attach to a running container (get into the shell) with `docker attach CONTAINER_ID` or `docker attach CONTAINER_NAME`

#### Jupyter Notebooks

Run a jupyter notebook from within the container with `notebook`
That command is an alias provided for you. It is equivalent to
`jupyter notebook --ip 0.0.0.0 --no-browser`.
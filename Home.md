# FermiBottle documentation
Welcome to the FermiBottle Wiki, home for documentation in support of the Fermi Summer School containerized analysis environment.

## Getting Started

In 2018 the Fermi Summer School will be distributing a Docker container pre-loaded with many of the necessary tools you will require to do Fermi Analysis. This Docker container is called FermiBottle and includes the Fermi ScienceTools, the Heasarc Ftools, Python 2.7 and associated libraries along with a host of other programs.

## Install instructions

To get set up and running you will need to first install Docker, then install the FermiBottle container. Documentation has been prepared for each of the 3 main operating systems we will support. Of them we recommend you use one of the Unix based systems (Mac OS, or Linux) as they have the fewest gotchas.

* [Linux](https://github.com/FermiSummerSchool/FermiBottle/wiki/Instructions-for-Linux)
* [Mac OS](https://github.com/FermiSummerSchool/FermiBottle/wiki/Instructions-for-MacOS)
* [Windows](https://github.com/FermiSummerSchool/FermiBottle/wiki/Instructions-for-installing-Docker-on-Windows)

## Usage instructions

FermiBottle is a Docker _Image_. From this image, Docker builds a _Container_. The image is the base, and you will do all of your work in a new container, based on that image. It is possible to build multiple containers from the same image, and possible to exit a container, then start it back up again from where you left off later on. 

Exit and stop an existing container with `exit` in the container's shell, or `Ctrl-d`.

Get out of the container, but leave it running with `Ctrl-p + Ctrl-q`.

Find the CONTAINER_ID or NAME of a container with `docker ps -a`

Restart a stopped container in the background with `docker start CONTAINER_ID` or `docker start CONTAINER_NAME`

Attach to a running container (get into the shell) with `docker attach CONTAINER_ID` or `docker attach CONTAINER_NAME`

#### Jupyter Notebooks

Run a jupyter notebook from within the container with 
`jupyter notebook --ip 0.0.0.0 --no-browser`

The version of Docker you need depends on the version of Windows you are running.  

## Windows 10 Pro or Server
If you are running Windows 10 Pro or Windows Server (unlikely) then you can use the current [Docker for Windows Community Edition](https://store.docker.com/editions/community/docker-ce-desktop-windows) which is the recommended version if possible.  Follow the link above to download Docker and install it.  Note that this version of Docker requires activation of the Hyper-V hypervisor and doing so disables the ability to run Virtual Box or VMWare. 

***(Note to self: add example error to watch for)***

## All other Windows versions
If you are running a Home version of Windows 10 or older versions of Windows, then the current Docker for Windows will not run on your system and you will need to run [Docker Toolkit](https://docs.docker.com/toolbox/overview/) instead.  You can find [installation instructions for Docker Toolkit](https://docs.docker.com/toolbox/toolbox_install_windows/) on the Docker Wiki.

## Installing an XWindows server
In addition to installing Docker, you'll need an XWindows server installed as well.  We have tested the Xming XWindows server and found it to work just fine.  

To install Xming, download the installer from the [software homepage](https://sourceforge.net/projects/xming/). When you run the installer, be sure to install the XLaunch application and select the "Associate XLaunch with the .xlaunch file extension" option during installation.

This installation process also installs VirtualBox which is needed to run the Fermi Software Docker container.  If you already have Virtual Box installed, you should be able to uncheck that box on the appropriate dialog box (***Note: verify that this is true.***).  Otherwise, be sure that it is installed.

***(Note to self: double check installation process for any other suggestions)***

### Starting the Xserver
To start the Xserver for the first time, run XLaunch and make the following selections on the various dialog boxes:
1. No changes on the first screen, click "Next".
2. No changes on the second screen, click "Next".
3. Select "No Access Control" on screen three. Click "Next".
4. If you want to not have to go through this each time, select "Save Configuration" and name your .xlaunch file. You can then just double click this file to start in the future.
5. Click "Finish" to start the X11 server.

## Staring the fermibottle Docker container
This will depend slightly on the version of Docker you are using.  Follow the instructions below noting any specific variations for the appropriate version you have installed.

### Start Docker (if it's not already running)
* **Docker for Windows**: Click on the "Docker for Windows" entry in the start menu.
* **Docker Toolkit**:  ***???***

### Open a command shell
* **Docker for Windows**: You can open either a PowerShell or command prompt window.
* **Docker Toolkit**:  In this version you need to use the shell window provided by Docker that has been pre-configured to work properly.  Click on the ***???*** entry under the Docker menu in the start menu.

### Gather a couple more pieces of information
We're almost there.  You just need a little bit more information. For the docker container to connect to the Xserver, it needs to know your computer's IP address.  Then we'll set a variable to hold that information.  We also need to decide where we're going to store the data we're working with on the local drive and set up that path.

#### XServer data
On the command line:
1. Run `ipconfig /all` and find the IP address for your primary network connection.  Note this down somewhere.
2. Select an existing directory to store your data and note the path (e.g. d:/data/FERMI)
3. Run `set-variable -name DISPLAY -value <ip address>:0.0`

#### Getting the data path
Pick a directory on your computer where you would like to have the data you are working with stored.  The docker container is designed to share this directory with the host operating system.  You can pick any directory you like on your Windows computer but it will located at /data in the container making it easy to access.  We need to note down the path to this directory for use when launching the container.  The format will depend on the version of docker you are using.
* **Docker for Windows**:  This is uses the simple Windows path directly. For example, if you have a directory on your C: drive called "FermiSummerSchool" that you want to store data in, the path would simply be C:/FermiSummerSchool.  We strongly recommend you have a path with no spaces in it for simplicity.
* **Docker Toolkit**:  This uses a slightly modified version of the path.  If you were using the same FermiSummerSchool directory as above the path would be written out as //c/FermiSummerSchool instead.

Note down the path in whichever format is needed for your version of Docker.  We'll be using it in the next step.

***(Note to self:  Check out how to handle paths with spaces.)***

### Starting the Docker container itself
Okay.  Now we're ready to go.  You start the docker container by running:
```
docker run -it \
-e DISPLAY=$DISPLAY \
-v '<path to data>:/data' \
-p 8888:8888 \
areustle/fermibottle
```
where *\<path to data\>* is simply the path you selected in the previous step.  *Note: If the selected directory isn't set up for sharing, Docker will ask if you want to share it.  Select 'Share' and then enter your password at the prompt.  You need to be an administrator in order to do this.*

You are now ready to start your analysis.

This should start up the docker container with a command prompt and be ready to go.  If this is your first time running the container, it will need to download it (about 3 GB of data) so it may take a few minutes to get started depending on your network connection.  Be patient and it provides updates as it goes.
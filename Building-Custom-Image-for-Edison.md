## Building Custom Image for Edison

This documentation goes though the process of manually building a Yocto image for the Intel Edison hardware that we can use for running the SmartHome Demo.

Instructions in this document are valid for a recent Ubuntu Linux distribution and should be valid for other distributions with minor changes.

###1. System Requirements

The following list shows what you need in order to use a Linux-based build host to use the Yocto Project to build images:
* Use Ubuntu 14.04
* At least 50 GB of free space

###2. Build Host Packages

Install the prerequisite packages with the following command:

    $ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential \
    chrpath socat libsdl1.2-dev xterm

###3. Setup Repos 
The requirement you need to meet before using the Yocto Project is getting a Yocto Project release. Here is an example from an Ubuntu build host that clones the poky repository and then checks out the stable branch:

    $ git clone git://git.yoctoproject.org/poky
    $ cd poky
    $ git checkout -b krogoth origin/krogoth

#####3.1 Fetch the required layers:
    - IoTivity layer: 
    $ git clone https://git.yoctoproject.org/git/meta-oic
    
    - IoTivity Node.JS bindings and SmartHome layers:
    $ git clone https://github.com/ostroproject/meta-iot-web.git
    
    - BSP layers for your Edsion:
    $ git clone https://github.com/ostroproject/meta-ostro-bsp.git
    
    - Middleware layer for the IoT:
    $ git clone https://github.com/ostroproject/meta-intel-iot-middleware.git

###4. Configure the build 
Use the setup.sh script to initialize the build environment for Edison. 

    $ source oe-init-build-env

####4.1 Set up layer configuration:
Add required layers by opening conf/bblayers.conf which is found on the build directory.

    BBLAYERS += " \
      <your-path-to>/poky/meta-ostro-bsp \
      <your-path-to>/poky/meta-ostro-bsp/meta-edison-bsp \
      <your-path-to>/poky/meta-iot-web \
      <your-path-to>/poky/meta-oic \
      <your-path-to>/poky/meta-intel-iot-middleware \
      "

####4.2 Set up the machine architecture:
Specify the machine architecture as Edison.

    $ echo "MACHINE = \"edison\"" >> conf/local.conf

####4.3 SmartHome OCF servers and dependencies in the image
Tell the build system to install SmartHome OCF servers along with the dependencies in the image by adding the following lines in 'conf/local.conf':

    IMAGE_INSTALL_append = " \
        iotivity \
        iotivity-simple-client \
        iotivity-resource \
        iotivity-resource-samples \
        iotivity-node \
        iot-rest-api-server \
        node-mraa \
        node-upm \
        connman \
        connman-client \
        wpa-supplicant \
        nodejs \
        systemd-watchdog \
        smarthome-ocf-servers \
        "

####4.4 Enable mraa nodejs bindings only:
Demo needs only the Node.js mraa and upm bindings, so add the following lines at the end of conf/local.conf to built/package only Node.js bindings.

    BINDINGS_pn-mraa = "nodejs"
    BINDINGS_pn-upm = "nodejs"

####4.5 Use systemd
Add the following lines at the end of conf/local.conf to use the systemd

    DISTRO_FEATURES_append = " systemd"
    VIRTUAL-RUNTIME_init_manager = "systemd"
    DISTRO_FEATURES_BACKFILL_CONSIDERED += "sysvinit"
    VIRTUAL-RUNTIME_initscripts = ""

####4.6 Build the image for Edison:
    $ bitbake core-image-minimal
# UNDER DEVELOPMENT!!!! USE WITH CARE!!!!!

# Libreshot deploy how to

Suggested operating system is ubuntu 14.04 LTS

Our tests are based on ubuntu LTS NetInstall (mini.iso) with "Manual package Selection". You can download them here:

**_i386_**
http://archive.ubuntu.com/ubuntu/dists/trusty-updates/main/installer-i386/current/images/netboot/mini.iso

**_amd64_**
http://archive.ubuntu.com/ubuntu/dists/trusty-updates/main/installer-amd64/current/images/netboot/mini.iso


***

Then, install suggested standard packages with this code:

       sudo apt-get update; sudo apt-get install  build-essential openshot blender frei0r-plugins libmlt6 libav-tools frei0r-plugins-dev python-mlt swh-plugins git

at this stage, you should choose your desktop of choice. we will use lxde for our development machine:

    sudo apt-get install lxde

Next is clone & install libreshot git with:

    git clone https://github.com/XXLRay/libreshot.git ~/libreshot
    cd libreshot
    sudo python ./setup.py install




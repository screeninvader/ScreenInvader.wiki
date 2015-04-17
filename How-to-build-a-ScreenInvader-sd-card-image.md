This a guide for how to build a ScreenInvader sd card image. There are 2 targets: release and debug. "release" builds an armhf image that you can write to a sd card and boot with your Bananapi. "debug" builds a _x86_64_ image suitable for booting with QEMU _only_. If you want to test or implement new features you are strongly adviced to build a "debug" image.

We will start with building a debian wheezy chroot with all required tools and dependencies and use that to create the actual Screeninvader image.

#### Debootstrap a debian wheezy with build essentials

    debootstrap --variant=buildd --arch amd64 wheezy ScreenInvaderBuild/ http://debian.inode.at/debian

#### Setup the chroot environment to bind /dev tree

    mount --bind /dev ScreenInvaderBuild/dev

#### "chroot in" to the chroot environment
    chroot ScreenInvaderBuild /bin/bash

#### *** At this point you are in the chroot environment

    mount -t proc none proc
    mount -t sysfs none sys
    mount -t tmpfs none tmp
    mount -t devpts none dev/pts

#### Install additional dependencies in the chroot build-environment

    echo "deb http://debian.inode.at/debian sid main" >> /etc/apt/sources.list
    dpkg --add-architecture armhf
    apt-get update
    apt-get install binfmt-support qemu qemu-user-static debootstrap dosfstools parted kpartx apt-cacher-ng whois extlinux git-core dpkg-sig nodejs g++-arm-linux-gnueabihf u-boot-tools libncurses5-dev npm
    ln -s /usr/bin/arm-linux-gnueabihf-gcc-4.9 /usr/bin/arm-linux-gnueabihf-gcc
    ln -s /usr/bin/nodejs /usr/bin/node

#### Start apt-cacher-ng in chroot

    /etc/init.d/apt-cacher-ng start

#### Create a local GPG Key for package signing

You may first need to install rng-tools to generate enough entropy in the debroot:

    apt-get install rng-tools
    echo HRNGDEVICE=/dev/urandom >> /etc/default/rng-tools
    /etc/init.d/rng-tools start

Then, generate a key:

    gpg --gen-key

If gpg complains about needing a local (chroot) folder to store the key, make it in the debroot and retry..

#### Make a ScreenInvader disk image
This takes up to an hour. please be patient.

    git clone https://github.com/screeninvader/ScreenInvader.git
    cd ScreenInvader
    make debug

screeninvader.dd file will now contain a bootable virtual image for your needs:

#### [Boot your newly-made ScreenInvader.dd image](https://github.com/screeninvader/ScreenInvader/wiki/Booting-a-Debug-(x86_64)-image)

#### Setting up the frontend:

first clone outta_space:
```
git clone https://github.com/screeninvader/outta_space
```
install build and production dependencies
```
npm install
```
run the app once to build the dependencies:
```
npm start
```
at this point you should be able to:
```
xdg-open /path/to/outta_space/index.html
```
the theme 'should just work'(tm)

to get the theme into production use rsync or scp

command line interfaces for all of those features coming soon.
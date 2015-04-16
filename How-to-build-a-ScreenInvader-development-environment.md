
This a guide for how to build a ScreenInvader development environment in the form of a QEMU-bootable disk image with _x86_64_ as the target ScreenInvader host architecture, allowing a ScreenInvader instance on common (PC) hardware.  

By following these steps, you'll build a virtual ScreenInvader that you can boot and use to implement and test new features.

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
    apt-get install binfmt-support qemu qemu-user-static debootstrap dosfstools parted kpartx apt-cacher-ng whois extlinux git-core dpkg-sig nodejs g++-arm-linux-gnueabihf u-boot-tools libncurses5-dev
    ln -s /usr/bin/arm-linux-gnueabihf-gcc-4.9 /usr/bin/arm-linux-gnueabihf-gcc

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

#### Bootstrap a ScreenInvader file system 

Remember: At this point you are in the chroot environment, which will build ScreenInvader from the source repository:

    git clone https://github.com/screeninvader/ScreenInvader.git
    cd ScreenInvader
    #using apt-cacher-ng port 3142 (-p), install extra packages (-x) and create the filesystem in directory sifs
    ./bootstrap.sh -a amd64 -x -p 3142 sifs
    
This can take a little while, so be please patient. After this sifs file system is built, it can later be updated with new code from the src directory.  To do this, later, re-enter the chroot environment, and then rerun bootstrap.sh like this:

    ./bootstrap.sh -p3142 -u sifs

This will only update the core packages which are composed from the src tree.

#### To continue to make a bootable image, now Leave the chroot Environment

    $ exit

#### Create a ~4000MB disk image for ScreenInvader

    # -x = install extlinux
    ./makeimage.sh -s 4000 -x ScreenInvader.dd

#### Now, move in to it as a fresh disk image: 

    # mount the second partition of the disk image - your loopback #'s may differ!
    kpartx -av ScreenInvader.dd
    mount /dev/mapper/loop0p2 /media
    
#### Copy the root filesystem from the newly generated sifs/ tree from above

    cp -a sifs/* /media

#### Finished with the disk image  - disconnect the media

    umount /media

#### Finally dismount the loops:

    kpartx -dv ScreenInvader.dd

ScreenInvader.dd file will now contain a bootable virtual image for your needs:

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
This a guide on how to build a ScreenInvader development environment. By following it you'll build a ScreenInvader _x86_64_ VM image that you can boot and use to implement and test new features.
We will start with building a debian wheezy chroot with all required tools and dependencies and use that to create the actual Screeninvader image.

#### Debootstrap a debian wheezy with build essentials

    debootstrap --variant=buildd --arch amd64 wheezy ScreenInvaderBuild/ http://ftp.de.debian.org/debian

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

    apt-get install binfmt-support qemu qemu-user-static debootstrap dosfstools parted kpartx apt-cacher-ng whois extlinux git-core dpkg-sig

#### Start apt-cacher-ng in chroot

    /etc/init.d/apt-cacher-ng start

#### Create a local GPG Key for package signing

* You may first need to install rng-tools to generate enough entropy in the debroot:

    apt-get install rng-tools && echo HRNGDEVICE=/dev/urandom >> /etc/default/rng-tools && /etc/init.d/rng-tools start

* Then, generate a key:

    gpg --gen-key

(If gpg complains about needing a folder, make it in the debroot and retry..)

#### Boostrap a ScreenInvader file system 

*** Remember: At this point you are in the chroot environment

    git clone https://github.com/screeninvader/ScreenInvader.git
    cd ScreenInvader
    #using apt-cacher-ng port 3142 (-p), install extra packages (-x) and create the filesystem in directory sifs
    ./bootstrap.sh -a amd64 -x -p 3142 sifs
    # (This can take a little while, be patient..)

* After you build this image, you can later update the stuff in the src directory and rerun bootstrap like this:

````./bootstrap -p3142 -u sifs````

This will only update the core packages which are composed from the src tree

#### Leave the chroot environment

    $ exit

#### Create a ~400meg disk image for ScreenInvader

    ./makeimage.sh -s 4000 -x ScreenInvader.dd

#### Now, move in to it - Mount the second partition of the disk image

    kpartx -av ScreenInvader.dd
    mount /dev/mapper/loop0p2 /media
    
#### Copy the root filesystem

    cp -a sifs/* /media

#### Finish moving in - disconnect the media
    umount /media

#### Finally dismount the loops:
    kpartx -dv ScreenInvader.dd

#### [Boot your newly-made ScreenInvader.dd image](https://github.com/screeninvader/ScreenInvader/wiki/Booting-a-Debug-(x86_64)-image)

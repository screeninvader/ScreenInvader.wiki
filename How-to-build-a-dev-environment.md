This a guide on how to build a ScreenInvader development environment. By following it you'll build a ScreenInvader _x86_64_ VM image that you can boot and use to implement and test new features.
We will start with building a debian wheezy chroot with all required tools and dependencies and use that to create the actual Screeninvader image.

#### Debootstrap a debian wheezy with build essentials

    debootstrap --variant=buildd --arch amd64 wheezy ScreenInvaderBuild/ http://ftp.de.debian.org/debian

#### Setup the chroot environment

    mount --bind /dev ScreenInvaderBuild/dev
    chroot ScreenInvaderBuild /bin/bash
    mount -t proc none proc
    mount -t sysfs none sys
    mount -t tmpfs none tmp
    mount -t devpts none dev/pts


*** At this point you are in the chroot environment


#### Install additional dependencies

    apt-get install binfmt-support qemu qemu-user-static debootstrap dosfstools parted kpartx apt-cacher-ng whois extlinux git-core dpkg-sig

#### Start apt-cacher-ng

    /etc/init.d/apt-cacher-ng start

#### Create a GPG Key for package signing

    gpg --gen-key

*** ??? Is this supposed to be run in the chroot?  gpg complains about not being able to access the external home folder .. ???

#### Boostrap a ScreenInvader file system 

*** ??? In the chroot? ???

    git clone https://github.com/screeninvader/ScreenInvader.git
    cd ScreenInvader
    #using apt-cacher-ng port 3142 (-p), install extra packages (-x) and create the filesystem in directory sifs
    ./bootstrap.sh -a amd64 -x -p 3142 sifs

#### Create a disk image for a vm

    # (-x) install extlinux
    ./makeimage.sh -s 4000 -x image.dd

#### Mount the second partition of the disk image

    kpartx -av image.dd
    mount /dev/mapper/loopXp2 /media

#### Copy the root filesystem

    cp -a sifs/* /media
    umount /media
    kpartx -dv image.dd

#### [Boot it](https://github.com/screeninvader/ScreenInvader/wiki/Booting-a-Debug-(x86_64)-image)

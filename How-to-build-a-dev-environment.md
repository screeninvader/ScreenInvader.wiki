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

* You may first need to install rng-tools to generate enough entropy in the debroot:

    apt-get install rng-tools && echo HRNGDEVICE=/dev/urandom >> /etc/default/rng-tools && /etc/init.d/rng-tools start

* Then, generate a key:

    gpg --gen-key

(If gpg complains about needing a folder, make it in the debroot..)

#### Boostrap a ScreenInvader file system 

(Remember - in the debroot)

    git clone https://github.com/screeninvader/ScreenInvader.git
    cd ScreenInvader
    #using apt-cacher-ng port 3142 (-p), install extra packages (-x) and create the filesystem in directory sifs
    ./bootstrap.sh -a amd64 -x -p 3142 sifs
    # (This can take a little while, be patient..)

* Later on you can update the stuff in the src directory and rerun bootstrap like this:

    ./bootstrap -p3142 -u chroot

    # that will only update the core packages which are composed from the src tree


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

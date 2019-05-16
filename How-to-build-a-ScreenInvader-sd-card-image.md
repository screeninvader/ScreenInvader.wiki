This a guide for how to build a ScreenInvader sd card image. There are 2 targets: release and debug. "release" builds an armhf image that you can write to a sd card and boot with your Bananapi. "debug" builds a _x86_64_ image suitable for booting with QEMU _only_. If you want to test or implement new features you are strongly adviced to build a "debug" image.

We will start with building a debian jessie chroot with all required tools and dependencies and use that to create the actual Screeninvader image.

#### Debootstrap a debian jessie with build essentials

    debootstrap --variant=buildd --arch amd64 jessie ScreenInvaderBuild/ http://ftp.at.debian.org/debian/

#### Setup the chroot environment to bind /dev tree

    mount --bind /dev ScreenInvaderBuild/dev

#### Load required kernel modules

    modprobe binfmt_misc
    modprobe loop maxpart=63

#### "chroot in" to the chroot environment

    chroot ScreenInvaderBuild

#### *** At this point you are in the chroot environment

    export PATH=/bin:/sbin:/usr/bin:/usr/sbin
    mount -t proc none proc
    mount -t sysfs none sys
    mount -t tmpfs none tmp

#### Install additional dependencies in the chroot build-environment

    dpkg --add-architecture armhf
    apt-get update
    apt-get install binfmt-support qemu qemu-user-static debootstrap dosfstools parted kpartx apt-cacher-ng whois extlinux git-core dpkg-sig nodejs u-boot-tools libncurses5-dev npm sshpass node-ws gcc-arm-none-eabi sudo

    ln -s /usr/bin/nodejs /usr/bin/node

#### Start apt-cacher-ng and binfmt-support in chroot

    /etc/init.d/apt-cacher-ng start
    /etc/init.d/binfmt-support start

#### Create a local GPG Key for package signing

You may first need to install rng-tools to generate enough entropy in the debroot:

    apt-get install rng-tools
    echo HRNGDEVICE=/dev/urandom >> /etc/default/rng-tools
    /etc/init.d/rng-tools start

Then, generate a key:

    gpg --gen-key

#### Install qemu-user-static workaround for release builds (versions older than 2.7 hang on git-clone)
    wget http://ftp.at.debian.org/debian/pool/main/q/qemu/qemu-system_3.1+dfsg-7_amd64.deb
    wget http://ftp.at.debian.org/debian/pool/main/q/qemu/qemu-user-static_3.1+dfsg-7_arm64.deb
    dpkg -i qemu-system_3.1+dfsg-7_amd64.deb
    dpkg -i qemu-user-static_3.1+dfsg-7_arm64.deb

#### Make a ScreenInvader disk image (This takes up to an hour. please be patient.)

    git clone https://github.com/screeninvader/ScreenInvader.git
    cd ScreenInvader
    make debug

screeninvader.dd file will now contain a bootable virtual image for your needs:

#### [Boot your newly-made ScreenInvader.dd image](https://github.com/screeninvader/ScreenInvader/wiki/Booting-a-Debug-(x86_64)-image)
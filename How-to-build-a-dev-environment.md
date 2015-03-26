This document is a work in progress and by no means complete or functional.

Following commands will be executed as root user.

### Debootstrap a debian wheezy with build essentials
<pre>
debootstrap --variant=buildd --arch amd64 wheezy ScreenInvaderBuild/ http://ftp.de.debian.org/debian
</pre>
### Setup the chroot environment
<pre>
mount --bind /dev ScreenInvaderBuild/dev
chroot ScreenInvaderBuild
mount -t proc none proc
mount -t sysfs none sysfs
mount -t tmpfs none tmp
mount -t devpts none dev/pts
</pre>

### Install additional dependencies
<pre>
apt-get install binfmt-support qemu qemu-user-static debootstrap dosfstools parted kpartx
git clone https://github.com/screeninvader/ScreenInvader.git
</pre>

### Boostrap a ScreenInvader file system 
<pre>
cd ScreenInvader
mkdir sifs
./bootstrap.sh -d sifs
</pre>


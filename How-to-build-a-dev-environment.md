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
apt-get install binfmt-support qemu qemu-user-static debootstrap dosfstools parted kpartx apt-cacher-ng makepasswd extlinux
git clone https://github.com/screeninvader/ScreenInvader.git
</pre>

### Start apt-cacher-ng
<pre>
/etc/init.d/apt-cacher-ng start
</pre>

### Boostrap a ScreenInvader file system 
<pre>
cd ScreenInvader
#using default apt-cacher-ng port 3142 and create the filesystem in directory sifs
./bootstrap.sh -p 3142 -d sifs
</pre>

### Create a disk image for a vm
<pre>
./makeimage.sh image.dd
</pre>

### Mount the second partition of the disk image
<pre>
kpartx -av image.dd
mount /dev/mapper/loopXp2 /media
</pre>

### Copy the root filesystem
<pre>
cp -a sifs/* /media
umount /media
kpartx -dv image.dd
</pre>

### [Boot it](Testing-in-a-VM)



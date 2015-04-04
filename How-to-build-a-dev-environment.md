This a guide on how to build a ScreenInvader development environment. By following it you'll build a ScreenInvader _x86_64_ VM image that you can boot and use to implement and test new features.
We will start with building a debian wheezy chroot with all required tools and dependencies and use that to create the actual Screeninvader image.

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
apt-get install binfmt-support qemu qemu-user-static debootstrap dosfstools parted kpartx apt-cacher-ng whois extlinux
</pre>

### Start apt-cacher-ng
<pre>
/etc/init.d/apt-cacher-ng start
</pre>

### Boostrap a ScreenInvader file system 
<pre>
git clone https://github.com/screeninvader/ScreenInvader.git
cd ScreenInvader
#using default apt-cacher-ng port 3142 (-p), install extra packages (-x) and create the filesystem in directory sifs
./bootstrap.sh -x -p 3142 sifs
</pre>

### Create a disk image for a vm and install extlinux (-x)
<pre>
./makeimage.sh -x image.dd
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
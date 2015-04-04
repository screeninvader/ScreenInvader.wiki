You can use virtual machines to test your ScreenInvader release (arm) builds if you don't have spare hardware at hands. Anyway, if you plan on hacking on a screeninvader you don't need it, since we use [x86_64](https://github.com/screeninvader/ScreenInvader/wiki/How-to-build-a-dev-environment) for development!

Currently this is a rather theoretical document since there is no arm release of the screeninvader yet. Anyway, if you still feel like you really should have a release image for testing try to ask for it on the [mailing list](https://lists.metalab.at/mailman/listinfo/screeninvader).

We are going to use a kernel for the vexpress-a9 because a full blown a20 kernel won't boot. please note that the emualted hardware is quite different (though functional) - if you need to test e.g. video playback performance or want to hack on the alsa configuration, you will need real hardware.

# Get the kernel

<pre>
wget https://mirrors.romanrm.net/sunxi/qemu/initrd.img-3.2.0-4-vexpress
wget https://mirrors.romanrm.net/sunxi/qemu/vmlinuz-3.2.0-4-vexpress
</pre>
# Install Qemu

<pre>
apt-get install qemu-system
</pre>

# Boot the screeninvader
You'll need to replace image.dd with a screeninvader image file.

<pre>
qemu-system-arm -M vexpress-a9 -kernel vmlinuz-3.2.0-4-vexpress -initrd initrd.img-3.2.0-4-vexpress -append root=/dev/mmcblk0p2 -drive if=sd,cache=unsafe,file=image.dd -sdl -net user,hostfwd=tcp::2222-:22,hostfwd=tcp::8000-:80,hostfwd=tcp::8080-:8080, -net nic
</pre>

Note that "-net user,hostfwd=tcp::2222-:22,hostfwd=tcp::8000-:80,hostfwd=tcp::8080-:8080" does not allow any incoming network traffic to the guest system except for tcp connections on port 2222, 8000 and 8080 of the host system which are forwarded to the webserver and ssh server of the guest system. Please refer to the qemu documentation for more information on how to configure network settings.

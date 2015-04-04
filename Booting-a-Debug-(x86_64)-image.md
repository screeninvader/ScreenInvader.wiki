This is a guide on how to boot a ScreenInvader Debug (_x86_64_) VM image in qemu.

# Install Qemu

    apt-get install qemu-system

# Boot the screeninvader
You'll need to replace image.dd with a screeninvader image file.

<pre>
kpartx -av image.dd
qemu-system-x86_64 -sdl -soundhw ac97  -enable-kvm -hda /dev/mapper/loopXp2  -net user,hostfwd=tcp::2222-:22,hostfwd=tcp::8000-:80,hostfwd=tcp::8080-:8080 -net nic -m 2048
</pre>

Note that "-net user,hostfwd=tcp::2222-:22,hostfwd=tcp::8000-:80,hostfwd=tcp::8080-:8080" does not allow any incoming network traffic to the guest system except for tcp connections on port 2222, 8000 and 8080 of the host system which are forwarded to the webserver and ssh server of the guest system. Please refer to the qemu documentation for more information on how to configure network settings.

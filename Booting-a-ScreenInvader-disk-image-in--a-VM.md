### Get a disk image


### Install Qemu

    apt-get install qemu-system

### Boot the screeninvader
You'll need to replace image.dd with a screeninvader image file.

##### Debug (amd64) image
<pre>
runimage.sh -a amd64 image.dd
</pre>

##### Release (armhf) image
<pre>
runimage.sh -a armhf image.dd
</pre>

Note that the vm does not allow any incoming network traffic to the guest system except for tcp connections on port 2222 (ssh), 8000 (http) and 8080 (websocket) of the host system which are forwarded to the guest system. 

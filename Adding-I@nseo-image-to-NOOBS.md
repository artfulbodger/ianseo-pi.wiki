#### Creating partition archives

```bash
# Most of the time you need to use the root user. Be careful!

# Also note the size in MB (round up) for the partition_size_nominal value.
# Commands inside parted: print quit
parted ubuntu-mate-15.10.1-desktop-armhf-raspberry-pi-2.img

# Create loopback devices for mounting
# Then mount the partitions via GUI or command line
sudo kpartx -av ubuntu-mate-15.10.1-desktop-armhf-raspberry-pi-2.img

# Pack the files. root/ has to be packed with root user. This takes quite some time.
# Get the size of the extracted tar archive we create.
# Note the values for the uncompressed_tarball_size.
cd /media/$USER/PI_BOOT
bsdtar --numeric-owner --format gnutar -cpf /tmp/boot.tar .
ls /tmp/boot.tar -l --block-size=1MB
xz -9 -e /tmp/boot.tar 
cd /media/$USER/PI_ROOT
sudo bsdtar --numeric-owner --format gnutar --one-file-system -cpf /tmp/root.tar .
ls /tmp/root.tar -l --block-size=1MB
xz -9 -e /tmp/root.tar 

# Unmount the partitions via gui or command line. Then do:
sudo kpartx -dv ubuntu-mate-15.10.1-desktop-armhf-raspberry-pi-2.img
```
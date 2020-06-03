#### Creating partition archives

```bash
# Most of the time you need to use the root user. Be careful!

# Pack the files. root/ has to be packed with root user. This takes quite some time.
# Get the size of the extracted tar archive we create.
# Note the values for the uncompressed_tarball_size.
cd /media/$USER/PI_BOOT

# Create tarball of the boot partition in /tmp
bsdtar --numeric-owner --format gnutar -cpf /tmp/boot.tar .
# Get the size of the uncompressed tarball in MB
ls /tmp/boot.tar -l --block-size=1MB
# Compress the tarball ready to copy into os folder
xz -9 -e /tmp/boot.tar 
# navigate to the root partition
cd /media/$USER/PI_ROOT
# Create tarball of the root partition in /tmp
sudo bsdtar --numeric-owner --format gnutar --one-file-system -cpf /tmp/root.tar .
# Get the size of the uncompressed tarball in MB
ls /tmp/root.tar -l --block-size=1MB
# Compress the tarball ready to copy into os folder
xz -9 -e /tmp/root.tar 

```
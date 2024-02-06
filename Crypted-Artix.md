In this wiki you’ll see how to setup a secure artix linux (with dinit) on your machine as well as rice the distro to be both usefull and pretty on the eye. It will contain detailed informations to guide you through the install process. 

# Create a bootable USB (TODO)

First download the latest iso on the artix website. Use a tool like dd or rufus to flash the usb.

You might need to edit the boot options depending on your hardware. Press e on the first option of the menu and add ‘nomodeset’ at the end of the line that starts with linux. Press f10 to boot.
You should now have access to the root terminal of your USB Arch.

## Change your keyboard

Change your keyboard mapping using 

```sh
loadkeys <keymap>
```

# Open source BIOS

TODO

# Wipe your disk

This step ensure that you start with a fresh disk. You can use whatever disk manager tool you’re comfortable with. Be careful if you have data on this drive it **will be deleted**!

List your partitions and disks:

```sh
lsblk
```

Wipe the data: 

```sh
dd bs=4096 if=/dev/urandom iflag=nocache of=/dev/your-disk oflag=direct status=progress || true
```

# Create the Partitions

Create a new MBR partition:

```sh
parted -s /dev/your-disk mklabel msdos
```

Create the partitions

```sh
parted -s -a optimal /dev/your-disk mkpart "primary" "ext4" "0%" "100%"
parted -s /dev/your-disk set 1 boot on
parted -s /dev/your-disk set 1 lvm on
```

Print the partition table of a drive and see if the alignment of your partition is optimal

```sh
lsblk
parted -s /dev/your-disk align-check optimal 1
```

# Cryptsetup

Now we're going to encrypt our disk. To get started run

```sh
cryptsetup benchmark
```
To generate a strong password, you can use this tool:
https://rumkin.com/tools/password/

# Logical Volume

TODO

# Mount partitions

TODO

# Install Artix

It's time to install all the necessary packages for your brand new os.

```sh
basestrap -i /mnt base base-devel linux linux-firmware grub dinit cryptsetup seatd seatd-dinit amd-ucode nvidia vim neofetch
```

# Chroot

```sh
artix-chroot /mnt /bin/bash
```

Set your new root password

```sh
passwd
```

# Locale, Timezone, Hostname


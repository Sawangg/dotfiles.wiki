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

Next we're going to encrypt the disk using one of the stronger cipher proposed by the benchmark.

```sh
cryptsetup --verbose --type luks1 --cipher serpent-xts-plain64 --key-size 512 --hash sha512 --iter-time 10000 --use-random --verify-passphrase luksFormat /dev/your-disk-partition
```

Then we mount using the device mapper. A possible reboot here can fix issues mounting the partition.

```sh
cryptsetup luksOpen /dev/your-disk-partition lvm-system
```

# Logical & Physical volume

Now it's possible to create the physical volume

```sh
pvcreate /dev/mapper/lvm-system
```
And finally the logical volume that we'll call alpha

```sh
vgcreate alpha /dev/mapper/lvm-system
```

# Partitions

Next we can create the 3 partitions needed: boot swap and root

```sh
lvcreate --contiguous y --size 1G lvmSystem --name volBoot
lvcreate --contiguous y --size 16G lvmSystem --name volSwap
lvcreate --contiguous y --extents +100%FREE lvmSystem --name volRoot
```

## Format the partitions

We can format each partition to use the correct file system.

```sh
mkfs.fat -n BOOT /dev/alpha/volBoot
```
The next command will print an UUID that you **must save** for later.

```sh
mkswap -L SWAP /dev/alpha/volSwap
```

Format the root partition.

```sh
mkfs.ext4 -L ROOT /dev/alpha/volRoot
```

## Mount the partitions

We can finally mount our newly created partitions:

```sh
swapon /dev/alpha/volSwap
mount /dev/alpha/volRoot /mnt
mkdir /mnt/boot
mount /dev/alpha/volBoot /mnt/boot
```

We did it! We can finally install Artix to our system.

# Install Artix

It's time to install all the necessary packages for your brand new os.

```sh
basestrap -i /mnt base base-devel linux linux-firmware grub dinit cryptsetup seatd seatd-dinit amd-ucode nvidia vim neofetch
```

## Fstab

Generate the fstab

```sh
fstabgen -U /mnt >> /mnt/etc/fstab
```

## Chroot

```sh
artix-chroot /mnt /bin/bash
```

Set your new root password

```sh
passwd
```

# Locale, Timezone, Hostname

First we need to generate our local. It is recommanded to use en_US

```sh
echo -e "en_US.UTF-8 UTF-8" >> /etc/locale.gen
locale-gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
```

Then we need to switch our timezone

```sh
ln -s /usr/share/zoneinfo/your-continent/your-city /etc/localetime
hwclock --systohc
```

And finally setup your hostname, in this example "Artix"

```sh
echo "Artix" > /etc/hostname
```

# Kernel parameters



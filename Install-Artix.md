# Create a bootable USB (TODO)

First download the latest iso on the artix website. Use a tool like dd or rufus to flash the usb.

You might need to edit the boot options depending on your hardware. Press e on the first option of the menu and add ‘nomodeset’ at the end of the line that starts with linux. Press f10 to boot.
You should now have access to the root terminal of your USB Arch.

## Login

Use the default credentials
```sh
username: root
password: artix
```

## Change your keyboard

Change your keyboard mapping if you didn't change the keytable in the GRUB options.
```sh
loadkeys <keymap>
```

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

## Install parted

We're going to use the parted tool to create our partitions. Let's download it
```sh
pacman -Syu
pacman -S parted
```

Create a new GPT partition:
```sh
parted -s /dev/your-disk mklabel gpt
```
We're going to use the UEFI & GPT combo. The first partition is going to hold our bootloader and the rest will be encrypted using LVM on LUKS.

```sh
parted -s -a optimal /dev/your-disk mkpart "primary" "fat32" "0%" "512MiB"
parted -s /dev/your-disk set 1 esp on
parted -s -a optimal /dev/your-disk mkpart "primary" "ext4" "512MiB" "100%"
parted -s /dev/your-disk set 2 lvm on
```

Print the partition table of a drive and see if the alignment of your partition is optimal
```sh
lsblk
parted -s /dev/your-disk align-check optimal 1
parted -s /dev/your-disk align-check optimal 2
```

# Cryptsetup

Now we're going to encrypt our disk. To get started run the next command to try to force the unlocking of stronger ciphers

```sh
cryptsetup benchmark
```
If that didn't work and you get an N/A on serpent-xts, try rebooting your live environment.

To generate a strong password, you can use this tool:
https://rumkin.com/tools/password/

Next we're going to encrypt the disk using one of the stronger cipher proposed by the benchmark.

```sh
cryptsetup --verbose --type luks1 --cipher serpent-xts-plain64 --key-size 512 --hash sha512 --iter-time 10000 --use-random --verify-passphrase luksFormat /dev/your-disk-partition
```

Then we mount using the device mapper. A possible reboot here can fix issues mounting the partition.

```sh
cryptsetup luksOpen /dev/your-disk-partition alpha
```

# Logical & Physical volume

Now it's possible to create the physical volume

```sh
pvcreate /dev/mapper/alpha
```
And finally the logical volume that we'll call alpha

```sh
vgcreate alpha /dev/mapper/alpha
```

# Partitions

Next we can create the 3 partitions needed: swap user and root

```sh
lvcreate --contiguous y --size 16G alpha --name volSwap
lvcreate --contiguous y --size 200G alpha --name volUser
lvcreate --contiguous y --extents +100%FREE alpha --name volRoot
```

## Format the partitions

We can format each partition to use the correct file system.

The next command will print an UUID that you **must save** for later.

```sh
mkswap -L SWAP /dev/alpha/volSwap
```

Format the root and user partition.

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
basestrap -i /mnt base base-devel linux-hardened linux-firmware grub dinit cryptsetup lvm2 lvm2-dinit mkinitcpio seatd seatd-dinit amd-ucode nvidia vim neofetch
```
Feel free to replace the amd-ucode & nvidia packages with the necessary drivers for your CPU & GPU.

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

# Locale, Timezone, Hostname and Hosts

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

Setup your hostname, in this example "Artix"

```sh
echo "Artix" > /etc/hostname
```

And finally we need to add our static hosts

```sh
vim /etc/hosts
```

And insert this

```
127.0.0.1    localhost
::1          localhost
127.0.1.1    myhostname.localdomain    myhostname
```

### Optional

Add your keymaps in vconsole
```sh
echo "KEYMAP=fr" > /etc/vconsole.conf
```

# Kernel parameters

```sh
vim /etc/mkinitcpio.conf
```

And insert encrypt lvm2 and resume between the block and filesystems parameters

```sh
HOOKS=(base udev autodetect modconf kms keyboard keymap consolefont block filesystems fsck)
```
Should become
```sh
HOOKS=(base udev autodetect modconf kms keyboard keymap consolefont block encrypt lvm2 resume filesystems fsck)
```

Recompile

```sh
mkinitcpio -p linux-hardened
```

# GRUB

First grab the UUID of your partition

```sh
blkid -s UUID -o value /dev/your-disk-partition
```

```sh
vim /etc/default/grub
```

And edit the following

```
GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet"
```
To
```
GRUB_CMDLINE_LINUX_DEFAULT="cryptdevice=UUID=xxx:lvm-system loglevel=3 quiet resume=UUID=yyy net.ifnames=0"
```

Where xxx is the UUID of the previous command and yyy is the UUID of the swap you saved earlier

Uncomment
```
GRUB_ENABLE_CRYPTODISK="y"
```



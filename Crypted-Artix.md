In this wiki you’ll see how to setup a secure artix linux (with dinit) on your machine as well as rice the distro to be both usefull and pretty on the eye. It will contain detailed informations to guide you through the install process. 

## Step 1: Create a bootable USB (TODO)

First download the latest iso on the arch website. Use a tool like rufus to flash the usb.

You might need to edit the boot options depending on your hardware. Press e on the first option of the menu and add ‘nomodeset’ at the end of the line that starts with linux. Press f10 to boot.
You should now have access to the root terminal of your USB Arch.

### Step 1.5:

Change your keyboard mapping using 

`loadkeys <keymap>`


##  Step 2: Wipe your disk

This step ensure that you start with a fresh disk. You can use whatever disk manager tool you’re comfortable with. Be careful if you have data on this drive it will be deleted!

List your partitions and disks:

`lsblk`

Wipe the data: 

`dd bs=4096 if=/dev/urandom iflag=nocache of=/dev/sdX oflag=direct status=progress || true`

## Step 3:

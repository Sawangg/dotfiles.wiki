To emulate any OS on our machine, we're going to use the QEMU emulator with the KVM hypervisor.

# KVM

Follow [this article](https://wiki.archlinux.org/title/KVM) to see if your hardware supports KVM and if it's currently running on your machine.

# QEMU

```sh
sudo pacman -S qemu-desktop libvirt virt-manager
```

One you've installed those packages, reboot your pc and you should now have access to virt-manager.
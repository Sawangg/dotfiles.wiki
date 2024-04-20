To emulate any OS on our machine, we're going to use the QEMU emulator with the KVM hypervisor.

# KVM

Follow [this article](https://wiki.archlinux.org/title/KVM) to see if your hardware supports KVM and if it's currently running on your machine.

# QEMU

```sh
sudo pacman -S qemu-desktop libvirt libvirt-dinit dnsmasq dnsmasq-dinit virt-manager dbus dbus-dinit
sudo dinitctl enable dbus
sudo dinitctl enable dnsmasq
sudo dinitctl enable libvirtd
sudo usermod -aG libvirt $(whoami)
sudo usermod -aG dnsmasq $(whoami)
sudo virsh net-start default 
```
To emulate any OS on our machine, we're going to use the QEMU emulator with the KVM hypervisor.

# KVM

Follow [this article](https://wiki.archlinux.org/title/KVM) to see if your hardware supports KVM and if it's currently running on your machine.

# QEMU

Install all the necessaries dependencies and start the services.
```sh
sudo pacman -S qemu-desktop libvirt libvirt-dinit dnsmasq dnsmasq-dinit virt-manager
sudo dinitctl enable dnsmasq
sudo dinitctl enable libvirtd
sudo usermod -aG libvirt,dnsmasq $(whoami)
```

## Network

You need to setup the network so your VMs will be able to access the internet.
```sh
sudo EDITOR=vim virsh net-edit default
sudo virsh net-start default
```
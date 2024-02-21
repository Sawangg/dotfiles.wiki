# Cryptoboot

[Cryptoboot](https://github.com/xmikos/cryptboot) prevent from Evil Maid attacks

```
yay -S cryptboot
sudo cryptboot-efikeys create
sudo cryptboot-efikeys enroll
sudo cryptboot-efikeys sign /boot/efi/EFI/artix/grubx64.efi
```

# Firewall

```sh
sudo pacman -S nftables nftables-dinit
```

Edit and comment the tcp sshd line
```sh
sudo pacman -S /etc/nftables.conf
```

And start it
```sh
dinitctl enable nftables
dinitctl start nftables
```

You can see the rules using
```sh
sudo nft list ruleset
```

# Kernel parameters

```sh
sudo mkdir /etc/sysctl.d/
```

```sh
sudo touch /etc/sysctl.d/99-network.conf
sudo vim /etc/sysctl.d/99-network.conf
```

Add this config
```
# Do not act as a router
net.ipv4.ip_forward = 0

# SYN flood protection
net.ipv4.tcp_syncookies = 1

# Disable ICMP redirect
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0
net.ipv4.conf.all.secure_redirects = 0
net.ipv4.conf.default.secure_redirects = 0

# Don't send ICMP redirects
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0
```

Finally apply your changes by running
```sh
sysctl --system
```

## Disable ipv6

If you want to disable ipv6 you can do so by creating the file `/etc/sysctl.d/40-ipv6.conf` and add this config
```
# Disable IPv6
net.ipv6.conf.all.disable_ipv6 = 1
```

Don't forget to reload your config

You also need to edit your dhcpcd config located at `/etc/dhcpcd.conf`
```
noipv6rs
noipv6
```

If you disabled ipv6, check that you don't have any ipv6 left
```sh
ip -c address
```

You can now test pinging something with ipv6. It should fail!
```sh
ping -6 wiki.archlinux.org
```
# MAC address & Host randomization

The MAC address of an interface is a unique identifier that can be used to track us. We're going to randomize it when we boot our system. To achieve that, we can install a GNU package called `macchager`
```sh
yay -S macchanger-git
```

Next we're going to create a `udev` rule called `81-mac-spoof.rules` and paste this
```sh
ACTION=="add", SUBSYSTEM=="net", ATTR{address}=="original MAC of interface", RUN+="/usr/bin/macchanger -r interfaceName"
```

The `original MAC of interface` is the orginal address of your interface and `interfaceName` is the name of the interface. You can find both by running
```
ip -c addr
```

You can add a new line for each interface your PC has but do not change your `lo` MAC adress. Now, each time you reboot you'll get a new MAC address!

TODO: wifi (https://wiki.archlinux.org/title/MAC_address_spoofing#iwd)

# DNS traffic encryption

TODO DNSCrypt
https://dnsleaktest.com/

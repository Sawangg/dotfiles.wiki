# Cryptoboot

https://github.com/xmikos/cryptboot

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
dinitctl start nftables
dinitctl enable nftables
```

You can see the rules using
```sh
sudo nft list ruleset
```

# Kernel parameters


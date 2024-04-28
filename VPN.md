# Setup WireGuard

```sh
sudo pacman -S wireguard-tools openresolv
mkdir -p /etc/wireguard
chown root:root /etc/wireguard
chmod 700 /etc/wireguard
```

# Connect

Make sure your config does not contain ipv6 addresses. Move your config file to `/etc/wireguard` and run

```sh
wg-quick up myconf
```

# SSH and SFTP

Install `openssh` to be able to use this 
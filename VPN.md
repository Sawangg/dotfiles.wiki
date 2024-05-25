# Setup WireGuard

```sh
doas pacman -S wireguard-tools wireguard-dinit openresolv
mkdir -p /etc/wireguard
chown root:root /etc/wireguard
chmod 700 /etc/wireguard
doas dinitctl enable wireguard # Will connect to the wg0 interface when booting
```

# Connect

Make sure your config does not contain ipv6 addresses. Move your config file to `/etc/wireguard` and ru
```sh
wg-quick up myconf
```

# SSH and SFTP

Install `openssh` to be able to use this 
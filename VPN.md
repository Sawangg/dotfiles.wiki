# Setup WireGuard

```sh
doas pacman -S wireguard-tools wireguard-dinit openresolv
mkdir -p /etc/wireguard
chown root:root /etc/wireguard
chmod 700 /etc/wireguard
doas dinitctl enable wireguard # Will connect to the wg0 interface when logging in
```

# Connect

Make sure your config does not contain ipv6 addresses if you disabled ipv6 on your . Move or create your config file (in this example `wg0.conf`) to `/etc/wireguard` and run
```sh
doas wg-quick up wg0
```
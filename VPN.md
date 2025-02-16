# Setup WireGuard locally
This is the list of commands to install your local Wireguard client. If you don't want to start connecting to your `wg0` interface automatically when booting up, you can remove the package `wireguard-dinit`.
```sh
doas pacman -S wireguard-tools wireguard-dinit
mkdir -p /etc/wireguard
doas chown root:root /etc/wireguard
doas chmod 700 /etc/wireguard
doas dinitctl enable wireguard # Will connect to the wg0 interface when booting up
```

# Connect to your Wireguard server

Make sure your config does not contain ipv6 addresses if you disabled ipv6 on your machine. Move or create your config file (in this example `wg0.conf`) to `/etc/wireguard` and run
```sh
doas wg-quick up wg0
```

# Add a kill switch
To block any packet potentially leaking outside of the Wireguard tunnel, also called split-tunneling, we can create a so called "kill switch" to drop any packet. We're going to use `nftables` because `iptables` is deprecated. Open your wireguard config file for example `/etc/wireguard/wg0.conf` and add the following in the `[Interface]` section:
```sh
PostUp = nft insert rule inet filter output oifname != "%i" mark != $(wg show %i fwmark) fib daddr type != local counter reject
PostDown = nft delete rule inet filter output handle $(nft -a list table inet filter | grep -A 1 'oifname != "%i"' | grep -oP 'handle \K\d+' | head -n 1)
```

Restart your VPN and try to ping with a different interface than the `wg0` or whatever name you used for your VPN interface.
```sh
[Artix ~]> ping -I eth0 gnu.org
PING gnu.org (209.51.188.116) from 172.20.10.6 eth2: 56(84) bytes of data.
From 172.20.10.6 icmp_seq=1 Destination Port Unreachable
```

You can also see the number of packets rejected for running outside of the tunnel by using
```sh
doas nft list ruleset
```
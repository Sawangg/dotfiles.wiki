Docker is a lightweight container manager. We can install it following the commands
```sh
doas pacman -S docker docker-dinit
doas dinitctl enable dockerd # Don't forget sudo to start the service as root
```
We can add the current user to use Docker by running
```sh
doas usermod -aG docker $(whoami)
doas setfacl --modify user:$(whoami):rw /var/run/docker.sock
```
Now you can run any Docker commands as a user
```sh
docker info
```

## Issue with Wireguard
You might encounter connectivity issues when connected to a Wireguard VPN. Check that your `docker0` interface's MTU value is inferior or equal to the MTU value of your `wg0` interface.

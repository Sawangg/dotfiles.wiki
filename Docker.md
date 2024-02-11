# Install

```sh
sudo pacman -S docker docker-dinit
sudo dinitctl enable dockerd # Start the service as root instead
sudo usermod -aG $(whoami)
sudo setfacl --modify user:$(whoami):rw /var/run/docker.sock
docker info
```




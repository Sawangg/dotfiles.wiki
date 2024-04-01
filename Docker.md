Docker is a lightweight container manager. We can install it following the commands
```sh
sudo pacman -S docker docker-dinit
sudo dinitctl enable dockerd # Don't forget sudo to start the service as root
```
We can add the current user to use Docker by running
```sh
sudo usermod -aG docker $(whoami)
sudo setfacl --modify user:$(whoami):rw /var/run/docker.sock
```
Now you can run any Docker commands as a user
```sh
docker info
```


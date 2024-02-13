# Steam

Go to `/etc/pacman.d/mirrorlist` and uncomment
```
#[lib32]
#Include = /etc/pacman.d/mirrorlist
```

Add at the bottom
```
[universe]
Server = https://universe.artixlinux.org/$arch
```

Install
```
sudo pacman -Syu steam
```
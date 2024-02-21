# Install
You need to follow [this](https://github.com/Sawangg/dotfiles/wiki/AUR-on-Artix#add-additional-repositories) to add the correct repository before installing.  

Next you'll need to enable 32 bits repositories (thanks Valve...)
Go to `/etc/pacman.conf` and uncomment
```
#[lib32]
#Include = /etc/pacman.d/mirrorlist
```

Install and be careful to choose the correct vulkan driver.
```
sudo pacman -Syu steam
```

Once you're done go back and comment the `lib32` support.

# Run

The steam client is only working with X11 currently so you need `xorg-xwayland` to launch it.
```sh
Xwayland :1 | DISPLAY=:1 steam
```

You might need to enable user namespace
```
sudo sysctl kernel.unprivileged_userns_clone=1
```
DWL is a fork for Wayland of the suckless DWM software. It was my previous Wayland compositor and is much more simple that Hyprland.
```sh
git clone https://codeberg.org/dwl/dwl.git
```

# Wallpaper

We're going to use the package `swaybg` for our wallpaper
```sh
sudo pacman -S swaybg
```

Add the next command to your starting script
```sh
swaybg -i /path/to/image
```

## Create a startw script

Similarly to the startx Xorg command, we can create a startw script that will launch our wayland compositor
Feel free to edit this script to change your keyboard layout and more.
```
#!/bin/sh

dwl -s '/home/$USER/init-dwl'
```

```sh
chmod +x startw
sudo mv startw /usr/local/bin
startw
```
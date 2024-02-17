# DWL

DWL is a fork for Wayland of the suckless DWM software.
```sh
git clone https://codeberg.org/dwl/dwl.git
```

# Terminal emulator

We're going to use the Alacritty terminal emulator. It is a fast emulator accelerated by your GPU.
```sh
yay -S alacritty-git
```

# Screen resolution

You'll need to have the AUR setup. Install the package using the following

```sh
yay -S wlr-randr
```

Once it's installed, you can run the command
```sh
wlr-randr
```

To see all the info about your monitor. For example you can change the scale of your display to be 150%
```sh
wlr-randr --output myoutput --scale 1.5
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

# Keyboard binding

We're going to want global macros, something easy to do with X11 but not with Wayland. Thankfully, we can use 

# Taskmanager

A well known package called `htop` can be installed to view our tasks, CPU, memory usage and more
```sh
sudo pacman -S htop
htop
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
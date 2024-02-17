# Hyprland

Hyprland is a modern Wayland compositor with all the eye candy and built in features we'd want. Install it running
```sh
sudo pacman -S hyprland
```

You can then clone my dotfiles from this repository. Remember that the keyboard used is a french layout.

## Terminal emulator

We're going to use the Alacritty terminal emulator instead of kitty. It is a fast emulator accelerated by your GPU and does not have any built in tracking.
```sh
yay -S alacritty-git
```

## Screen resolution

Install the package using the following and run the command to see all the info about your monitor
```sh
yay -S wlr-randr
wlr-randr
```

For example you can change the scale of your display to be 150%
```sh
wlr-randr --output myoutput --scale 1.5
```

## Taskmanager

A well known package called `htop` can be installed to view our tasks, CPU, memory usage and more
```sh
sudo pacman -S htop
htop
```

## Pause any process

https://github.com/Zerodya/hyprfreeze
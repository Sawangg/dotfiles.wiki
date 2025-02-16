# Hyprland

Hyprland is a modern Wayland compositor with all the eye candy and built in features we'd want as well as a nice [documentation](https://wiki.hyprland.org/). Install it running
```sh
yay -S hyprland-nosystemd-git --mflags "-dd"
```

If you want to automatically run Hyprland once you're connected, add the `Hyprland` command to your `.bash_profile`.  
You can then clone my dotfiles from this repository. Remember that the keyboard used is a french layout.
Exit your current session and login. You should have the Hyprland desktop on your screen. You can then press `WIN+Q` to open up a terminal.
Run this command to check your hyprland version. Because we installed the git version of the repository, we're on the latest commit.
```sh
hyprctl version
```

## Application launcher

We're going to use `tofi` to start our applications
```sh
doas yay -S tofi
```

## Notification daemon

```sh
doas pacman -S libnotify dunst
```

## Pause any process

https://github.com/Zerodya/hyprfreeze
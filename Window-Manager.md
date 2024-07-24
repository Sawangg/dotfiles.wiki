# Hyprland

Hyprland is a modern Wayland compositor with all the eye candy and built in features we'd want as well as a nice [documentation](https://wiki.hyprland.org/). Install it running
```sh
yay -S hyprland-nosystemd-git --mflags "-dd"
```

If you want to automatically run Hyprland once you're connected, add the `Hyprland` command to your `.bash_profile`.  
You can then clone my dotfiles from this repository. Remember that the keyboard used is a french layout.
Exit your current session and login. You should have the Hyprland desktop on your screen. You can then press `WIN+Q` to open up a terminal.
Run this command to check your hyprland version. Because we installed the git version of the repository, we're on the latest version.
```sh
hyprctl version
```

## Terminal emulator

We're going to use the Alacritty terminal emulator instead of kitty. It is a fast emulator accelerated by your GPU and does not have any built in tracking.
```sh
doas pacman -S alacritty
```

## File explorer
We're going to install `yazi` for a terminal file explorer
```sh
doas pacman -S yazi fzf fd
```

## Application launcher

We're going to use `wofi` to start our applications
```sh
doas pacman -S wofi
```

## Notification daemon

```sh
doas pacman -S libnotify dunst
```

## Wallpaper
```sh
doas pacman -S hyprpaper
```

## Screenshot

Screenshoting can be achieved using two packages called `grim` and `slurp`.
```
doas pacman -S grim slurp
```

Now we can create a bind in our Hyprland config. Don't forget the `wl-clipboard` support we added previously
```
bind = , Print, exec, grim -g "$(slurp -d)" - | wl-copy
```

## Pause any process

https://github.com/Zerodya/hyprfreeze

## Color picker

The author of Hyprland created an additional package to get a nice color picker. Install it
```sh
yay -S hyprpicker-git
```

And add the bind in your Hyprland config (to use `-a` you need `wl-clipboard`)
```
bind = $mainMod, H, exec, hyprpicker -a -r -n
```
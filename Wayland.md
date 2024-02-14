You've managed to install a secure OS but now you'd like to get a graphical interface. Look no further than this guide that will help you install Wayland on Artix and install the DWL Window Manager.

# Setup your user environment

## Seatd

Firstly, you need to add your current user to those groups
```sh
sudo usermod -aG seat,video,audio,input $(whoami)
```

You can check you groups using the `groups` command.

Next enable the service
```sh
sudo dinitctl enable seatd
sudo dinitctl start seatd
```

## Dinit user services

After **long hours** trying to figure this one out, execute the following commands
```sh
sudo pacman -S turnstile turnstile-dinit pambase-turnstile
```

Make sure you have this line in the file `/etc/pam.d/system-login` and check that the elogind one if starting with a `-`
```sh
session    optional    pam_turnstile.so
-session    optional    pam_elogind.so
```

Next enable the service **AS ROOT**
```sh
sudo dinitctl enable turnstiled
sudo dinitctl start turnstiled
```

Exit your current session and log back in. You can now use `dinitctl list` as a non-root user. If you want to add your user services, place them in this folder `~/.config/dinit.d/`

## Dbus as a user

Because we're not using elogind, we don't have proper user dbus support. We're going to create our own user dbus service to be able to start a graphical interface.
First create a file called `dbus.user` in `~/.config/dinit.d/`
Since we want it to be started after the user logins, we're going to create a symlink like this
```sh
ln -s ~/.config/dinit.d/dbus.user ~/.config/dinit.d/boot.d/
```

Next paste this code in your `dbus.user` file
```
type = process
load-options = sub-vars
logfile = $HOME/.local/share/dinit/dbus.log
command = /etc/dinit.d/user/scripts/dbus-session --print-address 3
smooth-recovery = true
ready-notification = pipefd:3
```

Create the log folder
```sh
mkdir -p ~/.local/share/dinit
```

Finally create a script called `dbus-session` located at `/etc/dinit.d/user/scripts/` with this content
```
#!/bin/sh

export DBUS_SESSION_BUS_ADDRESS="unix:path=/run/user/`id -u`/bus"
dinitctl setenv DBUS_SESSION_BUS_ADDRESS || :
exec dbus-daemon --session --address="$DBUS_SESSION_BUS_ADDRESS" "$@"
```

Don't forget to make it executable
```sh
chmod +x dbus-session
```

You can now exit the session and relogin. If you execute `dinitctl list` you should see your newly created service running.

# Install Wayland

Wayland is the successor of Xorg that we're not going to use in our case since it's security is subpar. 

Install all the packages
```sh
sudo pacman -S wlroots wayland-protocols
```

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

export XKB_DEFAULT_LAYOUT=fr
dwl
```

```sh
chmod +x startw
sudo mv startw /usr/local/bin
```
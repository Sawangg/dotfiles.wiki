You've managed to install a secure OS but now you'd like to get a graphical interface. This page will add the display server protocol called Wayland to your machine. We're choosing Wayland because it is future proof and more secure than it's predecessor Xorg with X11.

# Setup your user environment

## Seatd

We previously installed seatd so you just need to add your current user to those groups
```sh
sudo usermod -aG seat,video,audio,input $(whoami)
```

_You can check you groups using the `groups` command._

Next enable the service and start it if necessary
```sh
sudo dinitctl enable seatd
```

## Dinit user services

After **long hours** trying to figure this one out, execute the following commands
```sh
sudo pacman -S turnstile turnstile-dinit pambase-turnstile
```

Make sure you have this first line in the file `/etc/pam.d/system-login` if it wasn't added automatically and check that the elogind one is starting with a `-`
```sh
session    optional    pam_turnstile.so
-session    optional    pam_elogind.so
```

Next enable the service **AS ROOT** and start it if necessary
```sh
sudo dinitctl enable turnstiled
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

Now that our environment is ready, we can install the needed Wayland packages
```sh
sudo pacman -S wlroots wayland-protocols
```

## Clipboard support

To be able to copy and paste from our clipboard, we're going to add the package `wl-clipboard`
```sh
sudo pacman -S wl-clipboard
```

We now have access to the `wl-copy` and `wl-paste` commands
In this section we're going to add audio to our system. Once again we're not going the easy route. For this to work properly, you must setup dinit user services first.

# Packages

We're going to install 3 packages
```sh
sudo pacman -S pipewire pipewire-pulse wireplumber
```

Once installed, let's create our 3 user services with dinit

# Services

First we're going to create the pipewire service. Go to ~/.config/dinid.d and create `pipewire.user` with the content
```
type = process
load-options = sub-vars
logfile = $HOME/.local/share/dinit/pipewire.log
command = pipewire 
restart = true
depends-on = dbus.user
```

For the second service, create `pipewire-pulse.user` with
```
type = process
load-options = sub-vars
logfile = $HOME/.local/share/dinit/pipewire-pulse.log
command = pipewire-pulse
restart = true
depends-on = pipewire.user
```

Finally, let's create our `wireplumber.user` service
```
type = process
load-options = sub-vars
logfile = $HOME/.local/share/dinit/wireplumber.log
command = wireplumber
restart = true
smooth-recovery = true
depends-on = pipewire.user
depends-on = pipewire-pulse.user
```

Don't forget to symlink them so they can start with your user session
```sh
ln -s ~/.config/dinit.d/pipewire.user ~/.config/dinit.d/boot.d
ln -s ~/.config/dinit.d/pipewire-pulse.user ~/.config/dinit.d/boot.d
ln -s ~/.config/dinit.d/wireplumber.user ~/.config/dinit.d/boot.d
```

# Usefull commands

You can check all your sources and more using
```sh
wpctl status
```

To turn your volume up or down, you can use this command
``````
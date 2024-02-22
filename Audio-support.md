In this section we're going to add audio to our system. We're going to setup a better way than pulseaudio using pipewire and wireplumber. For this to work properly, you must setup dinit user services first.

# Packages

We're going to install 3 packages
```sh
sudo pacman -S pipewire pipewire-pulse wireplumber
```

Once installed, let's create our 3 user services with dinit. If you haven't setup dinit user services yet, follow [this](https://github.com/Sawangg/dotfiles/wiki/User-environment#dinit-user-services).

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

Exit your session and login. You should see all the services running using `dinitctl list`

# Usefull commands

You can check all your sources and more using
```sh
wpctl status
```

You'll maybe want to change your default sink (input), you can do so using
```sh
wpctl set-default ID
```

To get your current volume, run
```sh
wpctl get-volume @DEFAULT_AUDIO_SINK@
```

More info here: [https://wiki.archlinux.org/title/WirePlumber](https://wiki.archlinux.org/title/WirePlumber).

# Media support

To be able to pause a media and more, we're going to install the `playerctl` package in the `extra` Arch Linux repository. If you don't have setup this repository yet, follow [this](https://github.com/Sawangg/dotfiles/wiki/Manage-your-packages#arch-repositories).
```sh
sudo pacman -S playerctl
```

Now you're able to use the `playerctl` commands such the pause command to pause the audio currently playing.
```sh
playerctl pause
```
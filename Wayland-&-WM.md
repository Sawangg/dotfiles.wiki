You've managed to install a secure OS but now you'd like to get a graphical interface. Look no further than this guide that will help you install Wayland on Artix and install the DWL Window Manager.

# Install Wayland

Wayland is the successor of Xorg that we're not going to use in our case since it's security is subpar. 

Install all the packages

```sh
sudo pacman -S wlroots wayland-protocols xdg-desktop-portal xdg-desktop-portal-wlr
```
```sh
sudo usermod -aG video,audio,input myuser
```


# DWL

DWL is a fork for Wayland of the suckless DWM software.
```sh
git clone https://codeberg.org/dwl/dwl.git
```

```sh
sudo usermod -aG seat myuser
```

Next start seatd
```sh
dinitctl enable seatd
dinitctl start seatd
```
```sh
dinitctl enable dbus
dinitctl start dbus
```

You also need to install this package and logout from your session
```sh
sudo pacman -S pam_rundir
exit
```

Once you relogin, you can build dwl and run it

## Terminal emulator

We're going to use the Kitty terminal emulator. It is a fast emulator accelerated by your GPU.
```sh
sudo pacman -S kitty
```

## Screen resolution

```sh
sudo pacman -S kanshi
```


## Create a startw script

Similarly to Xorg, we can create a startw script that will launch our wayland compositor
Feel free to edit this script to change your keyboard layout and more.
```sh
chmod +x startw
sudo mv startw /usr/local/bin
```
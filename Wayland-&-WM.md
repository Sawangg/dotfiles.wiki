You've managed to install a secure OS but now you'd like to get a graphical interface. Look no further than this guide that will help you install Wayland on Artix and install the DWL Window Manager.

# Install Wayland

Wayland is the successor of Xorg that we're not going to use in our case since it's security is subpar. 

Install all the packages
```sh
sudo pacman -S wlroots wayland-protocols
```

You need to add your user to this groups
```sh
sudo usermod -aG seat,video,audio,input myuser
```

Next start the services
```sh
dinitctl enable seatd
dinitctl start seatd
```
```sh
dinitctl enable dbus
dinitctl start dbus
```

## Dependencies

Some applications need a portal to work
```sh
sudo pacman -S xdg-desktop-portal xdg-desktop-portal-wlr
```

Others need QT5
```sh
sudo pacman -S qt5-wayland
```

# DWL

DWL is a fork for Wayland of the suckless DWM software.
```sh
git clone https://codeberg.org/dwl/dwl.git
```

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

Similarly to the startx Xorg command, we can create a startw script that will launch our wayland compositor
Feel free to edit this script to change your keyboard layout and more.
```sh
chmod +x startw
sudo mv startw /usr/local/bin
```
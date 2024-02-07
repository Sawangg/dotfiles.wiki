You've managed to install a secure OS but now you'd like to get a graphical interface. Look no further than this guide that will help you install Wayland on Artix and install the DWL Window Manager.

# Install Wayland

Wayland is the successor of Xorg that we're not going to use in our case since it's security is subpar. 

Install all the packages

```sh
sudo pacman -S wlroots wayland-protocols
```

Clone DWL
```sh
git clone https://codeberg.org/dwl/dwl.git
```


## Create a startw script


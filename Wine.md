Wine is a compatibility layer to run Windows app in Linux. We're going to install an experimental 64 bits only as well as configure it to run natively in Wayland.

# Install

We're going to install the AUR package called `wine-wow64`. If you haven't done so, enable the use of [AUR](https://github.com/Sawangg/dotfiles/wiki/Manage-your-packages#aur) on your system.
```sh
yay -S wine-wow64
```

# Run natively on Wayland

We're going to edit the Wine registery to run natively

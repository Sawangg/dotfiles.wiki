# Nvidia

Here we go, nvidia is a pain in linux. Here is a good guide to follow to enable make wayland work with nvidia

https://getcryst.al/site/docs/crystal-linux/nvidiawayland

`/etc/environment`

```
QT_QPA_PLATFORMTHEME="wayland;xcb"

GBM_BACKEND=nvidia-drm
__GLX_VENDOR_LIBRARY_NAME=nvidia
ENABLE_VKBASALT=1
LIBVA_DRIVER_NAME=nvidia

WLR_NO_HARDWARE_CURSORS=1
```
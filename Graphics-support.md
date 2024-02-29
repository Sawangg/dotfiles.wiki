# Nvidia

Here we go, nvidia is a pain in linux. Here is a good guide to follow to enable make wayland work with nvidia.

https://getcryst.al/site/docs/crystal-linux/nvidiawayland

We're going to install the `nvidia-dkms` drivers.

`/etc/environment`
```
GBM_BACKEND=nvidia-drm
__GLX_VENDOR_LIBRARY_NAME=nvidia
ENABLE_VKBASALT=1
LIBVA_DRIVER_NAME=nvidia
LIBVA_DRIVER_NAME=nvidia
WLR_BACKEND=vulkan
```

# AMD

TODO when I get an AMD GPU
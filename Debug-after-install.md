If you need to access to your system with a live environment after you rebooted, follow those steps

First connect to your live session. If you're using artix, use the default credentials

```
username: root
password: artix
```

Next open your luks partition

```sh
cryptsetup luksOpen /dev/your-disk-lvm-partition alpha
```

And activate the logical volumes
```sh
vgchange -ay
```

Then mount the root volume
```sh
mount /dev/alpha/volRoot /mnt
```

# When you're done

```sh
umount /mnt
vgchange -an
cryptsetup luksClose alpha
reboot
```


If you need to access to your system with a live environment after you messed up, follow those steps

First connect to your live session. Shutdown your computer, plug the USB containing your live environment, use the boot menu to select the USB drive. If you're using artix, use the default credentials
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

Optionally you can mount your EFI partition using this command
```sh
mount /dev/your-disk-efi-partition /mnt/boot/efi
```

Finally you can access to your system
```sh
artix-chroot /mnt /bin/bash
```

## Update your LUKS passphrase

Here is the command to update your passphrase
```sh
cryptsetup luksChangeKey /dev/your-disk-lvm-partition -S 0
```

# When you're done

```sh
umount -R /mnt
vgchange -an
cryptsetup luksClose alpha
reboot
```


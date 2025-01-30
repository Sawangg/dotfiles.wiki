# AUR
Artix is capable of using Arch Linux's AUR. We're going to setup yay to use it. Keep in mind that we're using Artix linux and NOT Arch Linux. It means that some packages that have systemd dependencies will not work on our system.

## Yay

Yay is an AUR Helper that will install packages from the Arch AUR. Clone the repository and build it.
```sh
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si
cd ..
doas rm -r yay
```

### Doas & Sudo

Because our system doesn't use `sudo`, we need to create an alias in our `~/.bashrc` to run `doas` instead of `sudo` for `yay`
```sh
alias yay='yay --sudo doas --sudoflags -- --save'
```

Now we should be able to use the yay command

# Add additional repositories

This is an example for adding the universe repository from Artix Linux.  
Go to `/etc/pacman.conf` and add at the bottom
```
[universe]
Server = https://universe.artixlinux.org/$arch
```

Run this to update
```sh
doas pacman -Sy
```

> [!NOTE]
> You can view all the logs of pacman located at `/var/log/pacman.log`

### Arch repositories

Artix Linux supports the use of the Arch Linux repositories. 

Add this package to enable support
```sh
doas pacman -S artix-archlinux-support
doas pacman-key --populate archlinux
```

Append your `/etc/pacman.conf` and add whatever Arch Linux repository you want, for example the `extra` repository. 
```
[extra]
Include = /etc/pacman.d/mirrorlist-arch
```
_If you want the community repository, all you have to do is change the `extra` to `community`._
 
```sh
doas pacman -Sy
```

You can now install packages from the `extra` Arch repository.

# List installed AUR packages

If you want to list all the packages not installed by the main repositories (AUR or compiled by yourself), you can use this command
```sh
doas pacman -Qm
```

# List all packages installed explicitly

```sh
doas pacman -Qqe
```

# Clean unnecessary packages
You can clean unreferrenced packages using this command
```sh
doas pacman -Rsn $(doas pacman -Qdtq)
```

# Clean your pacman cache
```sh
doas pacman -Sc
```

# Update repositories
Sometimes, you can get errors when downloading packages. Update the repositories like so
```sh
doas pacman  -Syyu
```

# Update your packages
To update every package installed on your machine run
```sh
doas pacman -Syu
yay -Syu
```

## Handle .pac* files

```sh
doas pacdiff -o
```
[https://wiki.archlinux.org/title/Pacman/Pacnew_and_Pacsave](https://wiki.archlinux.org/title/Pacman/Pacnew_and_Pacsave)

# Files installed by a package
To list all the files installed by a package, run
```
doas pacman -Ql package
```

# Get package infos
To list all infos, for example the current installed version, run
```sh
doas pacman -Qi package
```

# Downgrade packages

Downgrading packages can break your system so be careful. Install this helper script from the `AUR`

```sh
yay -S downgrade
```
Now, visit the [Arch Archive](https://archive.archlinux.org/packages/) to find the version of the package you want to downgrade to. Once you found if, run for example

```
doas downgrade 'inkscape=1.3.2-9'
```

Your package should be downgraded. If you're lucky, you won't have to downgrade additional libraries, but most likely, you will have to. This is the part that can break your system since additional packages can depend on those shared libraries. Here is an example of an error of a downgraded package that uses a shared libraries.

```
inkscape: error while loading shared libraries: libboost_filesystem.so.1.83.0: cannot open shared object file: No such file or directory
```

You'll have to find the package that owns this library. You probably have a more recent version installed so you can use this command to get the package name

```sh
~ ❯ doas pacman -Qo /usr/lib/libboost_filesystem.so.1.86.0
/usr/lib/libboost_filesystem.so.1.86.0 is owned by boost-libs 1.86.0-3
```
You can then use the `downgrade` helper installed previously to downgrade it. Once you have downgraded all the shared libraries used by your original package without breaking your system, you've successfully downgraded a package. Here is an example to downgrade to `inkscape` version 1.3:

```sh
doas downgrade 'inkscape=1.3.2-9' 'boost-libs=1.83.0-9' 'poppler-glib=24.08.0-1' 'poppler=24.08.0-1' 'gspell=1.12.2-3' 'lib2geom=1.3-2'
```

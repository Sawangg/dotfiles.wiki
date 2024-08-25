Fonts are an integral part of your system. They are located in `/usr/share/fonts`. We're going to add a few fonts that we'll be using in our system.

# Install fontconfig
`fontconfig` is the tool that will allow us to manage our fonts easily. Install it by running
```sh
doas pacman -S fontconfig
```

# Install your fonts
## Nerd fonts
Nerd fonts are fonts patched with icons and all kind of crazy. We can easily add them after we added the `extra` Arch repository to `pacman`. If you haven't added it yet, follow [this](https://github.com/Sawangg/dotfiles/wiki/Manage-your-packages#arch-repositories).  
Here is a [list](https://archlinux.org/groups/x86_64/nerd-fonts/) of all the fonts we can install. For example `ttf-dejavu-nerd`
```sh
doas pacman -S ttf-dejavu-nerd
fc-cache
```

## Emojis
We also need to add atleast one emoji font on our system. I'm using `openmoji` but you can install any emoji pack you want
```sh
yay -S otf-openmoji
fc-cache
```

## International
To support extra fonts such as Korean and Japanese, install this font
```
yay -S ttf-kopubworld
fc-cache
```

## Install TTF fonts manually
You can install a downloaded TTF font by running
```sh
doas mv my-ttf-font /usr/share/fonts/TTF
fc-cache
```

# Useful commands
## List all installed fonts
You can list all of the installed fonts info such as path, name and more by running 
```sh
fc-list
```

## Display your current font
You can display the font you're currently using in your terminal by running
```sh
fc-match
```

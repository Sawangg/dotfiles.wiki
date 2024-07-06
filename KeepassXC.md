# Install

```sh
doas pacman -S keepassxc
```

You can then run the GUI like any other app.

# Sync your database

We're going to use rclone for this.

Donwload
```sh
curl https://rclone.org/install.sh | sudo bash
```

and run (in my case I used 44.SFTP)
```sh
rclone config
```

# Browser support

You can enable the browser support for your browser of choice by going to the settings and enabling it. Don't forget to install the extension in your browser.

# Store git credentials

```sh
yay -S git-credential-keepassxc
git-credential-keepassxc caller me
git-credential-keepassxc caller add --uid "$(id -u)" --gid "$(id -g)" "$(command -v git)"
git-credential-keepassxc configure
git config --global --replace-all credential.helper 'keepassxc --git-groups'
```

# 2FA TOTP

You can follow this guide on how to setup 2 factors authentication using KeepassXC.
https://www.linux.org/threads/in-depth-tutorial-how-to-set-up-2fa-totp-with-keepassxc-aegis-and-authy.36577/


# TODO: Store SSH keys

Go to KeepassXC settings and enable the SSH-agent setting. Make sure your ssh-agent is running by executing `ssh-add -l`. If you get an error, add `eval "$(ssh-agent)"` in your `.bashrc` for example if using bash.

Next, generate a key


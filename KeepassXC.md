KeepassXC is an open source password manager that allows us to be in complete control of our passwords without saving them in the Cloud. It also provides all the features we need. You can install it by running
```sh
doas pacman -S keepassxc qt5-wayland
```

# Platform support
In the following sections, you'll learn how to configure KeepassXC for your needs.

## Apps

Your KeepassXC database can be used across all platforms quite easily.

### Browser integration

You can enable the browser support by going to `Settings > Browser Integration` and enabling it for the browser of your choice. Don't forget to install the extension in your browser (e.g [Firefox based browser](https://addons.mozilla.org/en-US/firefox/addon/keepassxc-browser/)). If your browser is not part of the list for example `LibreWolf`, you will have to go in the `Advanced` tab, select the type of browser and enter the configuration path. For `LibreWolf`, enter the following: `~/.librewolf/native-messaging-hosts`.


### iOS
You can download KeePassium via the AppStore.

## Store SSH private keys
We will use `ssh-agent` provided by `openssh` to load and unload our private keys.

### Setup ssh-agent
First, create a custom user service with the path `~/.config/dinit.d/ssh-agent.user` and this content
```
type = process
load-options = sub-vars
command = /usr/bin/ssh-agent -D -a $XDG_RUNTIME_DIR/ssh-agent.socket
```
Don't forget to create this symlink so the service starts when the user logs in
```sh
ln -sf ~/.config/dinit.d/ssh-agent.user ~/.config/dinit.d/boot.d/
```
You can then start the service
```sh
dinitctl start ssh-agent.user
```
Export the env variable, for example in your `.bashrc` and restart your environment
```sh
export SSH_AUTH_SOCK=$XDG_RUNTIME_DIR/ssh-agent.socket
```
You'll also need to update your local `~/.ssh/config` with this so the agent can add keys automatically
```sh
AddKeysToAgent  yes
```
Finally, you can test the connection to your agent by running
```sh
ssh-add -l
```

### Inside KeepassXC
Now that you have a working agent, you can easily use KeepassXC to store your private keys. Go to `Settings > SSH Agent` and check if your agent is correctly detected. Depending on how you exported the value, it is possible that KeepassXC doesn't detect your agent. You can fix this temporarily use the override value with the content of your `SSH_AUTH_SOCK` variable
```sh
echo $SSH_AUTH_SOCK
```
If your agent is detected, you can create a new entry, add your private key as an attachment in the `Advanced` section and select the attachment in the `SSH Agent` section. You should also enable `Add key to agent when database is opened/unlocked` and `Remove key from agent when database is closed/locked`. Save your entry and you should be able to use your SSH key without your passphrase.

## Store Git credentials

Install the AUR package called `git-credential-keepassxc` and configure it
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
If you encounter an error after setting up everything correctly, make sure your system clock time is correct.

# TODO: Sync your database

We're going to setup our own syncing system to be in complete control. You could use a 3rd party solution but you'd add a security risk.



A kill switch is a way to quickly turn off your computer or encrypt your computer so it's protected against intruders.

# Create a simple poweroff

First we will all our user to be able to execute the poweroff command without requiring to tap their password. Add the following line under `%sudo` in `visudo`
```
sudo EDITOR=vim visudo
myuser ALL=(ALL) NOPASSWD: /sbin/poweroff
```

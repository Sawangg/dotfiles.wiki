A kill switch is a way to quickly turn off your computer or encrypt your computer so it's protected against intruders.

# Create a simple poweroff

First we will all our user to be able to execute the poweroff command without requiring to tap their password. Open the sudoers file with `visudo`and add
```
sudo EDITOR=vim visudo -f /etc/sudoers.d/shutdown
%wheel ALL=NOPASSWD: /sbin/reboot, /sbin/poweroff
```

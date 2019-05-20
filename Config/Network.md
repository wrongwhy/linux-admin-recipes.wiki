# Network

You can edit the network configuration stuff using the network applet in the graphic shell. You can also edit it from the command line (of course).  There is a useful website about this at [yolinux.com](http://www.yolinux.com/TUTORIALS/LinuxTutorialNetworking.html)

To edit your network settings from the command line - while bypassing the tool `nmcli` you can go straight to the cfg file for your network adapter.

`/etc/sysconfig/network-scripots/ifcfg-eth0` is your first network cards config file.

It may not have much in it by default but you can add things like the gateway, ip address (if you aren't using DHCP), netmask, and even your dns info to this file.

```sh
GATEWAY=xxx.xx.xx.xxx
IPADDR=xxx.xx.xx.xxx
NETMASK=xxx.xx.xx.xxx
DNS1=xxx.xx.xx.xxx
DNS2=xxx.xx.xx.xxx
```

Note that `IPADDR` is a bit different than the others in that it's abbreviated.  Also note that the hostname isn't set in this file.

Setting the hostname involves editing `/etc/hostname` - or even better, use `hostnamectl set-hostname NAME`

Setting a host "nickname" (shown at the prompt in place of the hostname) involves editing the file /etc/profile.d/prompt.sh

```sh
sudo vi /etc/profile.d/prompt.sh
:i
export NICKNAME=myalias
:wq
```

Open the /etc/bashrc (Red Hat) or /etc/bash.bashrc (Debian/Ubuntu) file in your favorite text editor (such as vim or nano). You need to use sudo with the editor command because /etc/bashrc and /etc/bash.bashrc are owned by root.

Edit the file and change the shell prompt variable (PS1) to display your nickname instead of the hostname. Find the following line that sets the shell prompt in /etc/bashrc or /etc/bash.bashrc (several surrounding lines are shown below for context; look for the line that starts with [ "$PS1"):

```sh
  # Turn on checkwinsize
  shopt -s checkwinsize
  [ "$PS1" = "\\s-\\v\\\$ " ] && PS1="[\u@\h \W]\\$ "
  # You might want to have e.g. tty in prompt (e.g. more virtual machines)
  # and console windows
```

Change the \h (the symbol for hostname) in that line to the value of the NICKNAME variable.

```sh
  # Turn on checkwinsize
  shopt -s checkwinsize
  [ "$PS1" = "\\s-\\v\\\$ " ] && PS1="[\u@ $NICKNAME \W]\\$ "
  # You might want to have e.g. tty in prompt (e.g. more virtual machines)
  # and console windows
```

logout and login again to see the change.  Even better **REBOOT** to make sure everything "sticks" and you didn't break anything.
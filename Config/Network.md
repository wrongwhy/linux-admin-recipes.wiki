# Network

You can edit the network configuration stuff using the network applet in the graphic shell. You can also edit it from the command line (of course).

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

Setting the hostname involves editing `/etc/hostname`

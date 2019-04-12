# Chrony

Chrony is used for computers that connect/disconnect a lot.  It can serve as an NTP replacement.

Chrony configuration is handled in the `/etc/chrony.conf` file

After editing that file you have to restart Chrony

## Example Chrony Config

```sh
server x.y.z offline
server a.b.c offline
keyfile /etc/chrony.keys generatecommandkey
driftfile /var/lib/chrony/drift makestep 10 3
```

`x.y.z` and `a.b.c` represent the ip address of the NTP servers you wan t to connect to.  `offline` indicates that the servers are not contacted unitl chronyd is online (your server has a network connection).

You can have a simpler `chrony.conf` file:

```sh
server x.y.z
server a.b.c
```

This document doesn't get into being the Chrony server.
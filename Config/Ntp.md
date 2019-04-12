# NTP

NTP (the network time protocol) is actually supeceded by the newer chrony but you might have to muck with NTP a little.

NTP configuration is handled in the /etc/ntp.conf file

after editing that file you have to restart NTP

```sh
servicectl restart ntpd
```

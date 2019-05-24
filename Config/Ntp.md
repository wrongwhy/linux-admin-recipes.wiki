# NTP

NTP (the network time protocol) is actually supeceded by the newer chrony but you might have to muck with NTP a little.

NTP configuration is handled in the /etc/ntp.conf file

after editing that file you have to restart NTP

```sh
vi /etc/ntp.conf
:i
//comment out other server(s)
serverX classroom.example.com
:wq!
servicectl stop ntpd
servicectl enable ntpd
servicectl start ntpd
ntpdate //force an update
timedatectl // see what it says
```

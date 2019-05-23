## Swap

### make a new swap drive:

```sh
sudo gdisk /dev/vdb
n
<enter>
first sector: <enter>
last sector: 500M
label: 8200
w
y<enter>
partprobe
makeswap /dev/vdb1
swapon /dev/vdb1
free -m // prove it is there.
```

Mount the swap:

```sh
vi /etc/fstab
:i
//go to last line
/var/vdb1 swap swap defaults 0 0
:wq
mount -a // test the fstab
```

**REBOOT** to make sure you didn't break anything
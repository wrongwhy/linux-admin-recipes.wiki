# Mounting Devices/Drives

## Identify Drives to Mount

```sh
blkid
```

## Mount using UUID

```sh
su
mkdir /mnt/path
mount -UUID="the-uuid" /mnt/path
```

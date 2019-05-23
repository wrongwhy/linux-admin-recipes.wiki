# Linking

## Create a soft/symbolic link to a directory

```sh
ln -s TARGETPATH LINKPATH
```
So, for example, if you are trying to create a softlink link from `/root/myLink` to the directory `/mnt/datadrive`

```sh
ln -s /mnt/datadrive /root/myLink
```

## Create a Hard Link

this will probably fail due to restrictions.  There are two ways:

```sh
ln -d /mnt/datadrive /root/actualDirectory
```

or

```sh
link  /mnt/datadrive /root/actualDirectory
```
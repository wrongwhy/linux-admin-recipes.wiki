# Create Volume Group and Logical Volume

* use `gdisk` or `fdisk` to create a physical disk large enoughto hold our logical volume.
* label the disk as 8e00
* exit `gdisk` or `fdisk`
* `partprobe` to have the linux system identify the new drive.
* `pvcreate /dev/newDisk` - creates a "physical volume"
* `vgcreate -s EXTENT_SIZE VGNAME /dev/newDisk` - extent-size defaults to megabytes if you don't specify a suffix after EXTENT_SIZE.  VGNAME is the logical volume name you choose.  Att his point you've created a volume group using `/dev/newDisk`.  If you don't specify an EXTENT_SIZE it will default to 4MiB.
* `lvcreate -l EXTANTS -n LVNAME VGNAME` - create the logical volume named `LVNAME` inside the volume group `VGNAME`.  the lowercase l means number of "extants" to size the new logical volume as. You can use -L to specify the size of the logical volume in MiB.
* `mkfs.vfat /dev/VGNAME/LVNAME` - turn the logical volume into a `VFAT` volume.  There are different `mxfs.*` options for some file system types.
* `mkdir /mnt/mountPoint` - name the mountpoint something useful. `/mnt` is the directory to definitely create mount points.
* finally you need to set the system to auto mount the logical volume at the mount point.

```sh
vi /etc/fstab
  /dev/VGNAME/LVNAME /mnt/mountPoint vfat defaults 1 2
```
* save fstab
* test the mount!  `mount -a`
* even if the test works, **REBOOT** make sure it is all good and you didn't just bjork the system.

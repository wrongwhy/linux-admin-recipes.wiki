# Extend Logical Volume

If you have to extend a logical volume you'll need to make sure there is a physical volume that is in the same volume group as the logical volume AND that it has sufficient free phyiscal "extents" in it.

If your physical volume isn't big enough you'll want to use either `gdisk` or `fdisk` to create a  disk to add to the volume group.  Lets call the path to the new disk `/dev/newDisk`

After you create the new disk.  Exit `gdisk` or `fdisk` and extecute `partprobe` to have Linux recognize the new disk's presence.

Use `pvcreate` to create a new physical volume

```sh
pvcreate /dev/newDisk
```

Now that you've converted your new disk into a physical volume you can extend the volume group (you need to know the volume group name `VGNAME`).

```sh
vgextend VGNAME /dev/newDisk
```

Finally, you can extend the logical volume `LVNAME` by the number of `MBSIZE` you wish to extend it by

```sh
lvextend -r -L MBSIZE /dev/VGNAME/LVNAME
```

NOTE: -r resizes the filesystem together with the logical volume you're extending.  -L extends or sets the volume size in units of megabytes.  a lowercase -l would extend or set the volume size in logical units.  Try to use -L if you can; it seems a lot easier to understand.
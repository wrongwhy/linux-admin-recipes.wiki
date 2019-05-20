# SELinux Causing Startup Issue?

It's possible that you can't boot your system becuase SELinux is a mess.  You'll need to interrupt the boot process, tweak grub manually as a one-time deal.  Then, when the system reboots you'll have to fix SELinux  by re-indexing probably

## Fix Grub to Boot

* reboot
* hit any key when the boot menu (pick an os menu) appears
* hit `e` on default boot os - this lets you edit the "grub" load on a one time basis
* find the line with boot info. Here is an example:

```sh
linux16 /vmlinuz-3.10.0-327.e17.x86_64 root=/dev/mapper/centos-root ro crashkernal=auto rd.lvm lv=centos/root rd.lvm. lv=centos/swap rhgb quiet LANG=en_US.UTF-8
initrd16 /initramfs-3.10.0-327.e17.x86_64.img
```

You'll need to add `enforcing=0` into the line; maybe right after `crashkernal=auto` would be a good spot?

```sh
linux16 /vmlinuz-3.10.0-327.e17.x86_64 root=/dev/mapper/centos-root ro crashkernal=auto enforcing=0 rd.lvm lv=centos/root rd.lvm. lv=centos/swap rhgb quiet LANG=en_US.UTF-8
initrd16 /initramfs-3.10.0-327.e17.x86_64.img
```

Once that is set you can hit `ctrl+x` to exit the grub editor and startup the system.

After you've gotten the system to boot you need to fix SE-Linux

```sh
touch /.autorelabel
```

will fix selinux mapping on small systems

Need to ask Jim what this part of his notes means:

```sh
getsebool -a | less
semanage -l | less
semanage fcontext -l | less
```

# Grub is a Mess

It's possible that you can't boot your system becuase Grub is a mess.  You'll need to interrupt the boot process, fix grub manually as a one-time deal.  Then, when the system reboots you'll have to fix grub permanantly.

## Fix Grub to Boot

* reboot
* hit any key when the boot menu (pick an os menu) appears
* hit `e` on default boot os - this lets you edit the "grub" load on a one time basis
* find the line with bad boot info. Here is an example:

```sh
linux16 /vmlinuz-3.10.0-327.e17.x86_64 root=/dev/mapper/centos-root ro crashkernal=auto rd.lvm lv=centos/root rd.lvm. lv=centos/swap rhgb quiet LANG=en_US.UTF-8
initrd16 /initramfs-3.10.0-327.e17.BAD.img
```

The line about the initrd16 has `BAD` in it.  We need to change that.

The easiest option is to delete the `BAD` then hit &lt;tab&gt; which gives you some completion.  You might end up with something like this:

```sh
initrd16 /initramfs-3.10.0-327.e17.x86_64.img
```

Once that is set you can hit `ctrl+x` to exit the grub editor and startup the system.  If that one doesn't work, delete more of the initramfs text (everything after initramfs) and &lt;tab&gt; and you might see a recovery initramfs option.  Try that one.

After you've gotten the system to boot you need to fix the grub config

```sh
sudo -i
grub2-mkconfig
```

This will show the intended config. Make sure it is valid.  If everything looks good you have to save it

```sh
grub2-mkconfig > /boot/grub2/grub.cfg
```

reboot and make sure it works.
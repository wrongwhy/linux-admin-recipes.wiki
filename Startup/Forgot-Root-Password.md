# Forgot the Root Password?

* reboot
* hit any key when the boot menu (pick an os menu) appears
* hit `e` on default boot os - this lets you edit the "grub" load on a one time basis
* find the line that mentions linux at the beginning (maybe around the fifth line)
* add `rd.break` to the end of the line
* remove any `console=xxx` parts of the line.  Make sure you leave `vconsole` though.
* hit `ctrl+x` - the system will then boot to a shell you can interact with
* enter the following commands in sequence:

```sh
mount -o remount,rw /sysroot # this changes sysroot from being readonly to read-write
chroot /sysroot # this changs the "root" of your shell to /sysroot.  now your playing!
load_policy -i  # this loads up the security policies
vi /etc/shadow  # edit the shadow file where the encrypted password stuff is kept
```

Now that you are in the editor you need to do the following:

```sh
i  # turns on interactive mode

# delete the password part of the root user

# hit escape when youre done editing

w!  # force a write of the file; the os may insist it is readonly still

q  # exit the editor
```

Back at the bash prompt:

```sh
restorecon /etc/shadow  #restores the security policy on the shadow file
exit #leave this special root area
reboot #dont type exit a second time or it will fail to start because you already loaded the policies once and it will try again. Instead tell it to reboot and you'll be fine.
```

Once the computer restarts you'll be at the login prompt

* login with username: root
* password: {empty string}
* change the password:

```sh
passwd root
```

provide the new root password and you should be good to go.
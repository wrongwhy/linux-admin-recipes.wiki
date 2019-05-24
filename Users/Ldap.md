## LDAP and Kerberos

```sh
yum install - y sshd authconfig-gtk krb5-workstation cifs-utils
authconfig-gtk
```

**NOTE** make sure you go to "Advanced" and click "create home diretories on first login if necessary.


### Test User Creation

```sh
getent passwd USERNAME
```


### Direct Automounting

* get the keytab file from the server

```sh
sudo wget -O /etc/krb6.keytab http://classroom.example.com/pub/keytabs/desktopX.keytab
```

* enable and start the NFS service

```sh
systemctl enable nfs-secure
systemctl start nfs-secure
```

* install autofs

```sh
yum install -y autofs
```

* edit the direct.autofs file

```sh
vi /etc/auto.master.d/direct.autofs
:i
/- /etc/auto.direct
:wq
```

* edit the auto.direct file

```sh
vi /etc/auto.direct
:i
/mnt/public -rw,sync,sec=krb5p serverX:/shares/public
:wq
```

* make the mount point for the direct mount

```sh
mkdir -p /mnt/public
```

* enable and start automount service:

```sh
systemctl enable autofs
systemctl start autofs
```


### Indirect Automounting

* edit shares.autofs

```sh
vi /etc/auto.master.d/shares.autofs
:i
/shares /etc/auto.shares
:wq
```

* edit auto.shares (using `&` providing all the directories under the shares directory)

```sh
vi /etc/auto.shares
:i
* -rw,sync,sec=krb5p serverX:/shares/&
```

* ssh to localhost to test the indirect automount

```sh
ssh ldapuser1@localhost
// login
cd /shares/docs
echo hello > test.txt
cat test.txt
```

### Indirect Automounting of a LDAP Users Home Directory

```sh
yum install autofs* -y
vi /etc/auto.master.d/home.autofs
:i
/home/guests /etc/auto.home
:wq
vi /etc/auto.misc
ldapuserX -rw,vers=3 classroom.example.com:/home/users/ldapuserX
:wq
systemctl restart autofs
systemctl enable autofs
```


**REBOOT** to make sure everything works and you didn't munge the system.

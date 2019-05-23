## SMB

```sh
yum install -y cifs-utils
mkdir /secure
vi /secure/secret.smb
:i
username=student
password=student
domain=WORKGROUP
:wq
chmod 770 /secure
chmod 600 /secure/secret.smb
vi /etc/fstab
:i
//serverX/student /home/student/work cifs credentials=/secure/secret.smb 0 0
:wq
mount -a
```

**REBOOT**

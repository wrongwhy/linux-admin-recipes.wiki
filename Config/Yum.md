# Yum

The main configuration for yum is in `/etc/yum.conf`

Each repository has it's own file in `/etc/yum.repos.d/` in a file that ends with .repo

## Adding a Yum Repository

To define a new repository, you can either add a [repository] section to the /etc/yum.conf file, or to a .repo file in the /etc/yum.repos.d/ directory. All files with the .repo file extension in this directory are read by yum, and it is recommended to define your repositories here instead of in /etc/yum.conf.

Yum repositories commonly provide their own .repo file. To add such a repository to your system and enable it, run the following command as root:

```sh
yum-config-manager --add-repo repository_url
```

## Example repo file

```sh
[epel]
name=Extra Packages for Enterprise Linux 7 - $basearch
baseurl=http://download.fedoraproject.org/pub/epel/7/$basearch
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-7
```

If your repo isn't enabled make sure it is.
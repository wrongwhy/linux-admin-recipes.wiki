# Access Control Lists

Two primary ACL commands; `getfacl` and `setfacl`  use arg: `-m` on `setfacl` to modify the ACL on a file/directory.  If you want to pass in the ACL info from a file use `-M`.  Use `-x` instead of `-m` to delete an ACL.


## User

* User with rwX on a directory but no x on the directories files:

```sh
setfacl -m u::rwX DIRECTORYPATH
```

### Specific user:

```sh
setfacl -m u:bob:rwX DIRECTORYAPTH
```

### User Default

* user "defaults" for new items added to the directory:

```sh
setfacl -m d:u::rwX DIRECTORYPATH
```

## Groups

* set group permissions on a directory:

```sh
setfacl -m g:rwX DIRECTORYPATH
```

### Specific Group:

```sh
setfacl -m g:guests:rwX DIRECTORYAPTH
```


## Masks

ACL are an extended set of permissions.

The POSIX permissions are that each file or directory has an owner, group, and other with read, write, and executable bits.

ACL add additional access, or "mask" and can be used to define additional groups/users and extended permissions.

So what you are seeing is the POSIX permissions + the ACL "mask" and when you put them together you get the effective access.

For example, if you have rwx POSIX permissions and ACL gives you r-- , your effective permissions are read only.

```sh
setfacl -m m::rwX DIRECTORYPATH
```

## Others
Others are users who aren't the owning user/group of a file/directory and are also not expliclty named in the ACL.

So if you have a file owned by *bob* and *mary* hasn't been given explicity permission to the file via her group memberships or via an ACL for *mary* then she would be included in the *others* permissions.

```sh
setfacl -m o::rwX DIRECTORYPATH
```

NOTE:

1. the `d` is default
2. the `u` is user
3. the `g` is group
4. the `m` is mask
5. the `o` is others
6. an uppercase **X** can be used to indicate that execute permission should only be set on directories and not regular files, unless the file already has the relevant execute permission. This is the same behavior as chmod.

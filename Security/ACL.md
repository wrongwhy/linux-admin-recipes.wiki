# Access Control Lists

* User with rwX on a directory but no x on the directories files:

```sh
setfacl -m u::rwX DIRECTORYPATH
```

* user "defaults" for new items added to the directory:

```sh
setfacl -m d:u::rwX DIRECTORYPATH
```

* set group permissions on a directory:

```sh
setfacl -m g:rwX DIRECTORYPATH
```

NOTE:

1. the `d` is default
2. the `u` is user
3. the `g` is group

# User Management

## Create a user with non-interactive login:

```sh
useradd -p PASSWORD -s /bin/nologin -G GROUP username
````

* replace `PASSWORD` with the password
* replace `GROUP` with the users group
* replace 'username' with the users identifier

NOTES:

1. you can omit the `-G GROUP` if you dont want to specify a group.
2. you can omit the `-s /bin/nologin` if you want the user to be able to have an interactive login.  the nologin part changes the users shell from bash or whatever to an invalid option.

## rename a user

```sh
usermod EXISTING_USER_NAME -l NEW_USER_NAME
```

## Create New User with Additional Group

```sh
useradd NEW_USER_NAME -G new_group1,new_group2
```

## What Groups is a User In?

```sh
groups USERNAME
```
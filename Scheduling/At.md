## AT

Schedule 1 time jobs using AT

### schedule a job in 1 minute:

```sh
echo 'date > ~/myjob' | at now +1min
```

### schedule a job tomorrow

```sh
at -q g 16:00 tomorrow
> echo date > ~/myjob2
> Ctrl+D //escape
```
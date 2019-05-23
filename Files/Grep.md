# Grep/EGrep

`egrep` is equivalent to `grep -E` which is a bit easier for me to use; this is "extended regular expression.

## Find Something in a File using a WildCard

```sh
egrep '^Aug *8 1[345]' wall.log
```

* `^` start of line  `^first` - finds lines that start with the word first
* `$` end of line  `dohickey$` - finds lines that end with the word dohickey
* `*` wildcard
* `.` single character wildcard
* `[345]` any of the items in the collection
* `^car[^s]` - would find line starting with car but not cars.


### Find something and the lines before/after it.

* finds the line and the 12 lines after it:

```sh
egrep -A 12 'string to find' wall.log
```

* finds the line and the 12 before it:

```sh
egrep -B 12 'string to find' wall.log
```

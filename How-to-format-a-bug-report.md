_Before opening a new issue, you need to do some steps to help us to solve bug._

# Reminder
* Commands preceded by a **`$`** character can be run as regular user.
* Commands preceded by a **`#`** character must be run as **root**.

# Required stuff
Since [bafb0fc](https://github.com/X0rg/CPU-X/commit/bafb0fc6372e1e0f3b78c73f6ce6856752cf29d3) (unreleased version, only on master branch), you can paste the output of this command:
```
# cpu-x --issue-fmt
```

For released versions, like v3.1.3 or prior, you need to paste output of following commands:
```
$ LC_ALL=C cpu-x -V
# LC_ALL=C cpu-x -ovd
```
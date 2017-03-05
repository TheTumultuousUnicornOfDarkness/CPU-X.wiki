# Index
* [CPU-X won't start](#cpu-x-wont-start)
* [A label is empty](#a-label-is-empty)
* [High CPU usage](#high-cpu-usage)
* [Forbid check for new version](#forbid-check-for-new-version)

***

# Questions and Answers
## CPU-X won't start
* First of all, check binary permissions (do a `chmod 755` if they are wrong).
* If this doesn't solve the problem, run CPU-X with `--verbose` argument, and read produced output in terminal. If you are confronted to a bug, please [open a new issue](https://github.com/X0rg/CPU-X/issues/new).

***

## A label is empty
* If you manually build CPU-X, check dependencies.
* CPU-X needs **root** privileges to run fine. Opening CPU-X as regular user will lead of blank labels.
* If none of previous cases, your hardware is not recognized by a library.

***

## High CPU usage
* You can decrease refresh time with `--refresh` argument to avoid CPU-X high CPU usage.
* If current tab is **Caches** or **Bench** (and a benchmark is running), this is a normal behaviour.

***

## Forbid check for new version
* At build time: add `-DWITH_LIBCURL=0` on CMake invocation.
* At runtime: set `CPUX_NETWORK=0` environment variable.
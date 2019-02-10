**DISCONTINUITED: [[End of portable version]]**

***

If you want to build CPU-X as a portable binary, do:
```
mkdir pbuild && cd pbuild
cmake -DPORTABLE_BINARY=1 ..
make
```
**Don't** do a `make install`!

The produced portable binary is *pbuild/cpu-x* file; it can be moved anywhere.
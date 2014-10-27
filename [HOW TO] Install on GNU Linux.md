If you want to install **CPU-X** on **GNU/Linux**, you need to have **GTK3+**, **NCurses** or both.

First, you can download and install [http://libcpuid.sourceforge.net/](Libcpuid):
```
$ git clone https://github.com/anrieff/libcpuid
$ cd libcpuid
$ libtoolize
$ autoreconf --install
$ ./configure
$ make -j`nproc`
# make install
```

And now, you can download and install CPU-X:
```
$ git clone https://github.com/X0rg/CPU-X.git
$ mkdir CPU-X/build && cd $_
$ cmake -DCMAKE_BUILD_TYPE=Release ..
$ make -j`nproc`
# make install
```

If **libdmi-cpux.so** failed to be loaded, set **LD_LIBRARY_PATH** correctly. By default, use `LD_LIBRARY_PATH/usr/local/lib`.
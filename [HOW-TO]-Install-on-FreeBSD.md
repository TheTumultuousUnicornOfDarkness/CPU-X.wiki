If you want to install **CPU-X** on **FreeBSD**, you need to have **NCurses**.

First, you can install some packages if there are not installed:
```
# pkg install git libtool automake cmake ncurses
# cd /usr/ports/devel/pkgconf && make install clean
```

Then, download and install [Libcpuid](http://libcpuid.sourceforge.net):
```
$ git clone https://github.com/anrieff/libcpuid
$ cd libcpuid
$ libtoolize
$ autoreconf --install
$ ./configure
$ make (or if you want to use all CPU cores, make -j`sysctl -a | egrep -i 'hw.ncpu' | awk '{ print $2}'` )
# make install
# ln -s /usr/local/lib/pkgconfig/libcpuid.pc /usr/local/libdata/pkgconfig/
```

And now, you can download and install CPU-X:
```
$ git clone https://github.com/X0rg/CPU-X.git
$ cd CPU-X
$ mkdir build && cd build
$ cmake -DCMAKE_BUILD_TYPE=Release -DWITH_GTK=0 -DCMAKE_C_FLAGS="-I/usr/local/include" ..
$ make (or if you want to use all CPU cores, make -j`sysctl -a | egrep -i 'hw.ncpu' | awk '{ print $2}'` )
# make install
```
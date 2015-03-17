If you want to install **CPU-X** on **FreeBSD**/**GhostBSD**, you need to have **GTK3+**, **NCurses** or both.

First, you can install some packages if there are not installed:
```
# pkg install git pkgconf libtool automake cmake ncurses libstatgrab 
```
If you want to use GTK3+ GUI (normally GTK3+ is already installed in **GhostBSD**), install this package too:
```
# pkg install gtk3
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


And now, you can download and install CPU-X. Don't forget tu change *VALUE*: if you want GTK GUI, set `-DWITH_GTK=1`, or else `-DWITH_GTK=0`.
```
$ git clone https://github.com/X0rg/CPU-X.git
$ cd CPU-X
$ mkdir build && cd build
$ cmake .. -DCMAKE_BUILD_TYPE=Release -DWITH_GTK=VALUE
$ make (or if you want to use all CPU cores, make -j`sysctl -a | egrep -i 'hw.ncpu' | awk '{ print $2}'` )
# make install
```
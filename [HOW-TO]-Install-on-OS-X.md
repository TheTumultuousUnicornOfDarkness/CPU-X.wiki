If you want to install **CPU-X** on **OS X**, you need to have **GTK3+**, **NCurses** or both.

First, you need to have **Brew** installed on your system. If you don't have it, you can easily install it with:
```
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Then, you can install needed dependencies:
```
$ brew install cmake pkgconfig libtool autoconf automake homebrew/dupes/ncurses Caskroom/cask/xquart gtk+3
```

Download and install [Libcpuid](http://libcpuid.sourceforge.net):
```
$ git clone https://github.com/anrieff/libcpuid
$ cd libcpuid
$ libtoolize
$ autoreconf --install
$ ./configure
$ make (or if you want to use all CPU cores, make -j`sysctl -a | egrep -i 'hw.ncpu' | awk '{ print $2}'` )
$ sudo make install
```
Download and install [Libstatgrab](http://www.i-scream.org/libstatgrab/):
```
$ git clone https://github.com/i-scream/libstatgrab.git
$ cd libstatgrab
$ autoreconf --install
$ ./configure
$ make (or if you want to use all CPU cores, make -j`sysctl -a | egrep -i 'hw.ncpu' | awk '{ print $2}'` )
$ sudo make install
```

And it's ready to build CPU-X:
```
$ git clone https://github.com/X0rg/CPU-X.git
$ cd CPU-X
$ mkdir build && cd build
$ cmake .. -DCMAKE_BUILD_TYPE=Release
$ make (or if you want to use all CPU cores, make -j`sysctl -a | egrep -i 'hw.ncpu' | awk '{ print $2}'` )
$ sudo make install
```
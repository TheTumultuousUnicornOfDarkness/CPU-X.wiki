If you want to install **CPU-X** on **GNU/Linux**, you need to install these [**dependencies**](https://github.com/X0rg/CPU-X#dependencies) before continuing.  
Don't forget to install appropriate **-dev** or **-devel** packages.

[Libcpuid](http://libcpuid.sourceforge.net) is not officially available in a lot of distributions. This is steps to do to install it manually:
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
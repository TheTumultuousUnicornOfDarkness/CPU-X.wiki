CPU-X is a modular software, you can disable some functionalities, as you wish.  

You can disable components **before** build by passing argument `-D<var>=0` to CMake. A list of variables with description can be obtained with `cmake -LH` command.

List of these variables:
* `-DWITH_GTK=0` will disable support of GUI in GTK3+  
* `-DWITH_NCURSES=0` will disable support of TUI in NCurses  
* `-DWITH_GETTEXT=0` will disable support for internationalization
* `-DWITH_LIBCURL=0` will avoid calls to Libcurl
* `-DWITH_LIBCPUID=0` will avoid calls to Libcpuid (not recommended)  
* `-DWITH_LIBPCI=0` will avoid calls to Libpci (not recommended)  
* `-DWITH_LIBPROCPS=0` will avoid calls to Libprocps (not recommended)  
* `-DWITH_LIBSTATGRAB=0` will avoid calls to Libstatgrab (not recommended)  
* `-DWITH_DMIDECODE=0` will not compile built-in [Dmidecode](http://www.nongnu.org/dmidecode/) (not recommended)  
* `-DWITH_BANDWIDTH=0` will not compile built-in [Bandwidth](https://zsmith.co/bandwidth.html) (not recommended)  
* `-DFORCE_LIBSTATGRAB=1` will force to link with Libstatgrab instead of Libprocps
* `-DPORTABLE_BINARY=1` will build a portable version
* `-DIGNORE_STATICLIBS=1` will build a portable version linked against shared libraries (not recommended)  

Example:
```
cmake .. -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_BUILD_TYPE=Release -DWITH_NCURSES=0
```
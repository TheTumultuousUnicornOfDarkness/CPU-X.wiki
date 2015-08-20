This page describes how to translate CPU-X.

**Fork** this repo.  
**Clone** your fork on your computer.
Do this:
```
cd CPU-X
mkdir build && cd build
cmake ..
make newpo
```
**Rename** file *CPU-X/po/NEW_TRANSLATION.po* to *CPU-X/po/`<lang>`.po*.  
**Translate** by editing file *`<lang>`.po*.

To test translation, run:
```
cmake ..
make
# make install
```

Don't forget to add a new comment in files *CPU-X/data/cpu-x.desktop.in* and *CPU-X/data/cpu-x-root.desktop.in*.

**Commit** your changes.  
**Push** your changes.  
Do a **pull request** with the original repo.
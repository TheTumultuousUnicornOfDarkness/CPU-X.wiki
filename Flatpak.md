# Build Flatpak locally

Download manifest from [Flathub](https://github.com/flathub/io.github.thetumultuousunicornofdarkness.cpu-x), then:
```shell
cd io.github.thetumultuousunicornofdarkness.cpu-x
flatpak-builder build-dir io.github.thetumultuousunicornofdarkness.cpu-x.yaml
flatpak-builder --user --install --force-clean build-dir io.github.thetumultuousunicornofdarkness.cpu-x.yaml
```

# Run Flatpak locally

After local build, do:
```shell
flatpak run io.github.thetumultuousunicornofdarkness.cpu-x
```

There is a `/.flatpak-info` file in sandbox, content is the following:
```
[Application]
name=io.github.thetumultuousunicornofdarkness.cpu-x
runtime=runtime/org.freedesktop.Platform/x86_64/23.08

[Instance]
instance-id=3928679191
instance-path=/home/vagrant/.var/app/io.github.thetumultuousunicornofdarkness.cpu-x
app-path=/home/vagrant/.local/share/flatpak/app/io.github.thetumultuousunicornofdarkness.cpu-x/x86_64/master/9d5cb74e5bb5fc2e05d8cab9446676044bbd5da7ae530b7db3707028036f237f/files
app-commit=9d5cb74e5bb5fc2e05d8cab9446676044bbd5da7ae530b7db3707028036f237f
app-extensions=io.github.thetumultuousunicornofdarkness.cpu_x.Locale=3ba334ef5477bb85a1a036f1e81500f8fcf96992a3b740fde9502b4d8f6602af
runtime-path=/var/lib/flatpak/runtime/org.freedesktop.Platform/x86_64/23.08/75d6f5f7daf46127a5e53608274216b46405b7197894970021bb7230113a30a7/files
runtime-commit=75d6f5f7daf46127a5e53608274216b46405b7197894970021bb7230113a30a7
runtime-extensions=org.freedesktop.Platform.GL.default=dcbdd21fd79e177017339995f82e192ccf329b1b1a1a0588d6fd31b9a0f0e132;org.freedesktop.Platform.Locale=18905a9f143dfe796e8a2978bdf5e3f11c4f175ce828febb8d249f9bef701579;org.freedesktop.Platform.openh264=bf24f23f3ba385f6e8c9215ed94d979db99814b0b614504a23a6d0751dc5f063;org.freedesktop.Platform.GL.default=508ed21fd9fe5411af27929f028fa4f39886b24103275371f0ec39fed7ff394b
branch=master
arch=x86_64
flatpak-version=1.15.4
session-bus-proxy=true
system-bus-proxy=true

[Context]
shared=ipc;
sockets=x11;wayland;fallback-x11;
devices=dri;

[Session Bus Policy]
org.freedesktop.Flatpak=talk

[Environment]
ALSA_CONFIG_PATH=/usr/share/alsa/alsa-flatpak.conf
GI_TYPELIB_PATH=/app/lib/girepository-1.0
GST_PLUGIN_SYSTEM_PATH=/app/lib/gstreamer-1.0:/usr/lib/extensions/gstreamer-1.0:/usr/lib/x86_64-linux-gnu/gstreamer-1.0
XDG_DATA_DIRS=/app/share:/usr/share:/usr/share/runtime/share:/run/host/user-share:/run/host/share
ALSA_CONFIG_DIR=/usr/share/alsa
__EGL_EXTERNAL_PLATFORM_CONFIG_DIRS=/etc/egl/egl_external_platform.d:/usr/lib/x86_64-linux-gnu/GL/egl/egl_external_platform.d:/usr/share/egl/egl_external_platform.d
```
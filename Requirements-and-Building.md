## Requirements
* **GTK4** >= 4.0.0
* **GStreamer** >= 1.18.0
* **gobject-introspection**

Clapper uses GTK4 along with `GStreamer` bindings from `GI` repository, so if your distro ships them as separate package, they must be installed first. Additionally Clapper requires [glsinkbin](https://gstreamer.freedesktop.org/documentation/opengl/glsinkbin.html) `GStreamer` element on the host system.

Other required plugins (codecs) depend on video format.

Recommended additional packages you should install manually via package manager:
* `gstreamer-libav` - codecs required to play most videos
* `gstreamer-vaapi` - hardware acceleration

Please note that packages naming varies by distro.

## Build Clapper from git
Run in terminal:
```shell
meson builddir --prefix=/usr/local
sudo meson install -C builddir
```
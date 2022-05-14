## Requirements
* **GTK4** >= 4.6.0
* **GStreamer** >= 1.20.0
* **gobject-introspection**

Clapper uses GTK4 along with `GStreamer` bindings from `GI` repository, so if your distro ships them as separate package, they must be installed first.

Other required plugins (codecs, HW accelerated decoders, etc.) depend on video format. You must install them manually via package manager. Please note that packages naming varies by distro. See [additional GStreamer elements](https://github.com/Rafostar/clapper/wiki/Additional-GStreamer-elements) wiki page for more details.

## Build Clapper from git
Run in terminal:
```shell
meson builddir
sudo meson install -C builddir
```
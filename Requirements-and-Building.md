## Requirements
* **GTK4** >= 3.99.2
* **GStreamer** >= 1.18 (with GstPlayer lib)

Clapper uses GTK4 along with `GStreamer` bindings from `GI` repository, so if your distro ships them as separate package, they must be installed first.
Additionally Clapper requires these `GStreamer` elements:
* [gtk4glsink](https://gitlab.freedesktop.org/gstreamer/gst-plugins-good/-/merge_requests/767)
* [glsinkbin](https://gstreamer.freedesktop.org/documentation/opengl/glsinkbin.html)

**Attention:** `gtk4glsink` is my own port of current GStreamer `gtkglsink` to `GTK4`. The element is not part of `GStreamer` yet (pending review). `Fedora` package is available in my [OBS repository](https://software.opensuse.org//download.html?project=home%3ARafostar&package=clapper). It will be installed along with `Clapper` if you add my repo to `dnf` package manager.

If you might want to build `gtk4glsink` yourself, you can do so by applying `gst-plugins-good-*` patches that can be found inside [pkgs/flatpak/gstreamer-1.0](https://github.com/Rafostar/clapper/tree/master/pkgs/flatpak/gstreamer-1.0) folder over 1.18 branch of [gst-plugins-good](https://gitlab.freedesktop.org/gstreamer/gst-plugins-good) repo. Also please note that the `GTK4` plugin is conflicting with the `GTK3` version of the same plugin. You cannot install both. Use `-Dgtk3=disabled -Dgtk4-experiments=true -Dgtk4=enabled` meson options.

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

Remember that you also need `gtk4glsink` as stated in requirements above.
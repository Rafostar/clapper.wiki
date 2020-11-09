Run in terminal:
```shell
meson builddir --prefix=/usr/local
sudo meson install -C builddir
```

Remember that you also need `gtk4glsink`. You can build it from my github fork of [gst-plugins-good](https://github.com/Rafostar/gst-plugins-good/tree/GTK4) using GTK4 branch.
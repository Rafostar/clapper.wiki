Other required GStreamer elements installation (required for non-Flatpak only):
<details>
  <summary><b>Debian/Ubuntu</b></summary>

```shell
sudo apt install \
  gstreamer1.0-gl \
  gstreamer1.0-plugins-base \
  gstreamer1.0-plugins-good \
  gstreamer1.0-plugins-bad \
  gstreamer1.0-plugins-ugly \
  gstreamer1.0-libav
```
</details>

<details>
  <summary><b>Fedora</b></summary>

Enable RPM Fusion and run:
```shell
sudo dnf install \
  gstreamer1-plugins-base \
  gstreamer1-plugins-good \
  gstreamer1-plugins-bad-free \
  gstreamer1-plugins-bad-free-extras \
  gstreamer1-plugins-ugly \
  gstreamer1-plugins-ugly-free \
  gstreamer1-libav
```
</details>

<details>
  <summary><b>openSUSE</b></summary>

```shell
sudo zypper install \
  gstreamer-plugins-base \
  gstreamer-plugins-good \
  gstreamer-plugins-bad \
  gstreamer-plugins-ugly \
  gstreamer-plugins-libav
```

More information about installing codecs on openSUSE can be found [here](https://en.opensuse.org/SDB:Installing_codecs_from_Packman_repositories).
</details>

<details>
  <summary><b>Arch Linux</b></summary>

```shell
sudo pacman -S \
  gst-plugins-base \
  gst-plugins-good \
  gst-plugins-bad \
  gst-plugins-ugly \
  gst-libav \
  gst-plugin-va
```
</details>

When installing additional packages, in order to use `VA-API` using newer and experimental `va` plugin make sure you have `gst-plugins-bad` (or `gst-plugin-va` on Arch linux). For older `VA-API` codecs, you can additionally install `gstreamer1-vaapi`. Verify with:
```shell
gst-inspect-1.0 va
gst-inspect-1.0 vaapi
```
# libmpv

Follow the docs for libmpv https://github.com/mpv-player/mpv-build#instructions-for-debian-and-ubuntu

Add following options for ffmpeg and mpv

```
cat ffmpeg_options
--enable-libx264
--enable-libmp3lame
--enable-nonfree
--disable-encoders
--disable-muxers
--disable-indevs
--enable-mmal

cat mpv_options
--enable-libmpv-shared
--enable-rpi
--prefix=/usr
--disable-tv
--disable-dvbin
--disable-vaapi
--disable-vdpau
--disable-libbluray
--disable-dvdread
--disable-cdda
```
# libmpv

Follow the docs for libmpv https://github.com/mpv-player/mpv-build#instructions-for-debian-and-ubuntu and makes sure youa re on latest  Debian Jessie for RPi.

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

Additionally install ```libgles2-mesa-dev``` then run ```./build -j4``` and then ```./install```

# champ

Setup your go toolchain, clone champ then in root run ```env GOPATH=$(pwd) make rpi```

Produced binaries will be in root of project

# Systemd unit file for champ

```
cat /etc/systemd/system/champ.service

[Unit]
Description=Champ
After=network.target remote-fs.target

[Service]
ExecStart=/usr/bin/champ -n RPi

[Install]
WantedBy=multi-user.target
```
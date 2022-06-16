## x11-servers/xorg-server

xorg.conf:
```
Section "ServerFlags"
        Option  "AutoAddGPU" "off"
        Option "Debug" "dmabuf_capable"
EndSection

Section "OutputClass"
        Identifier "Panfrost"
        MatchDriver "panfrost"
        Driver "modesetting"
        Option "PrimaryGPU" "true"
EndSection
```

## x11-wm/sway

In order to start sway:
```
setenv MOZ_ENABLE_WAYLAND 1
setenv GDK_BACKEND wayland
setenv QT_QPA_PLATFORM wayland-egl
setenv XDG_RUNTIME_DIR /tmp
setenv WLR_RENDER_DRM_DEVICE /dev/dri/renderD128
sudo chmod 0777 /var/run/seatd.sock
sway
```
Additionally, if debug is needed:
```
export EGL_LOG_LEVEL=debug # IIRC this was most important
export LIBGL_DEBUG=verbose
export MESA_DEBUG=1
```
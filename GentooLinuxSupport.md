**This page contains some tips and tricks for using GLESv2 acceleration in Gentoo Linux**

First it is a good idea to get rid of OpenGL support, just to be sure that we never get both libGL.so and libGLESv2.so linked in the same program with unpredictable results. After all, any use of OpenGL (instead of OpenGL ES) is going to be unaccelerated with Mali400 and the current binary drivers.

To do so, we can:

1. Edit /etc/make.conf and modify USE flags **"-opengl egl gles gles1 gles2"**
2. Edit /etc/portage/env/media-libs/mesa to add **EXTRA_ECONF="--disable-glx --disable-opengl --without-dri-drivers"**
3. Add **virtual/glu** and **media-libs/glu** to /etc/portage/package.mask
4. Emerge **mesa-9.1_rc1**
5. Rebuild everything in the system with the new USE flags and also make sure that there are no stray binaries depending on libGL.so in the system by running **revdep-rebuild**

Switching between Mesa software emulated OpenGL ES and the Mali400 binary drivers can be done by running "eselect opengl set --ignore-missing xorg-x11" (for Mesa) or "eselect opengl set --ignore-missing mali" (for the binary Mali driver).

**The things that are known to work in this setup, while using GLES acceleration**

* KDE 4.9.5 and KWin compositing window manager, see https://bugs.gentoo.org/show_bug.cgi?id=450678

The GLES acceleration is working if you get something like the following messages in the log when starting kde or just when running "kwin_gles --replace" with some other desktop (for example xfce4):
```
OpenGL vendor string:                   ARM
OpenGL renderer string:                 Mali-400 MP
OpenGL version string:                  OpenGL ES 2.0
OpenGL shading language version string: OpenGL ES GLSL ES 1.00
Driver:                                 Unknown
Driver version:                         114.101.102
GPU class:                              Unknown
OpenGL version:                         2.0
GLSL version:                           1.0
X server version:                       1.13.2
Linux kernel version:                   3.4.29
Direct rendering:                       yes
Requires strict binding:                yes
GLSL shaders:                           yes
Texture NPOT support:                   yes
```
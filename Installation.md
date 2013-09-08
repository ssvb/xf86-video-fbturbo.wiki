#### Installation as just a replacement for xf86-video-fbdev (without X11 EGL support for OpenGL ES)

On a Debian-based system such as Debian Wheezy or Raspbian, you will
need to install a number of packages:

        sudo apt-get install build-essential xorg-dev xutils-dev x11proto-dri2-dev
        sudo apt-get install libltdl-dev libtool automake libdrm-dev

Compile by running:

        autoreconf -vi
        ./configure --prefix=/usr
        make

Then install:

        sudo make install

and copy the default xorg.conf subfile to the right location:

        sudo cp xorg.conf /etc/X11/xorg.conf

#### Installation with additional X11 EGL support for OpenGL ES (provided by Mali 400 binary drivers)

Check http://linux-sunxi.org/Binary_drivers
# Linux & macOS

To fetch and compile Redsea from source you will need git, the [liquid-dsp][liquid-dsp] library, and GNU autotools.
Audio files can be decoded if libsndfile is installed. On macOS (OSX) you will
also need XCode command-line tools (`xcode-select --install`).

1. Clone the repository (unless you downloaded a release zip file, in which case git is not needed):

        $ git clone https://github.com/windytan/redsea.git
        $ cd redsea

2. Compile redsea:

        $ ./autogen.sh && ./configure && make

3. Install:

        $ make install

It is also simple to later pull the latest updates and recompile:

        $ git pull
        $ ./autogen.sh && ./configure && make clean && make
        $ make install

For a slower machine it can take some time to compile the TMC support. This can
be disabled (`./configure --disable-tmc`).

If you only need to decode hex or binary input and don't need demodulation,
you can compile redsea without liquid-dsp (`./configure --without-liquid`).

The check for MacPorts directories will fail when cross-compiling. This can be
disabled using the `--without-macports` configure option.

# Windows

redsea can be installed using the same instructions for Linux if you are using Windows 10 or newer and have the [Windows Subsystem for Linux][wsl] installed.

Redsea can also be cross-compiled on Windows via MinGW - see [minwgw64-redsea][mingw64-redsea] on OBS.

Alternatively, redsea can be installed using [Cygwin][cygwin].

1. Use the setup to install [Cygwin][cygwin] and the base-packages if it's not already installed.

2. Install the wget package using the same setup executable

3. Launch the Cygwin Terminal and install apt-cyg (you can skip this if you've already installed it previously):

        $ wget -O apt-cyg https://raw.githubusercontent.com/transcode-open/apt-cyg/master/apt-cyg
        $ install apt-cyg /bin

4. Install the packages required to compile [liquid-dsp][liquid-dsp] and redsea:

        $ apt-cyg install make gcc-core gcc-g++ patch bzip2 perl tar xz git autoconf libsndfile-devel automake libiconv-devel git

5. Clone [liquid-dsp][liquid-dsp] from Github:

        $ git clone https://github.com/jgaeddert/liquid-dsp.git
        $ cd liquid-dsp

6. Build and install [liquid-dsp][liquid-dsp]:

        $ ./bootstrap.sh
        $ ./configure --prefix=/usr
        $ make
        $ make install

7. Repair the header file for liquid-dsp because Cygwin does not allow underscore variables that start with an uppercase when compiling with gcc:

        $ perl -i -p -e 's/(?<=\s)(_[A-Z])(?=[,\)])/\L\1__/g' /usr/include/liquid/liquid.h

8. Clone redsea:

        $ cd ..
        $ git clone https://github.com/windytan/redsea.git
        $ cd redsea

9. Apply fix to auto-configuration for Cygwin so that libiconv is added to the linker settings:

        $ sed -i 's/darwin\*)/darwin*|cygwin*)/g' configure.ac

9. Compile redsea:

        $ ./autogen.sh && ./configure --prefix=/usr CXXFLAGS="-std=gnu++14" && make

10. Install:

        $ make install

It is also simple to later pull the latest updates and recompile:

        $ git pull
        $ ./autogen.sh && ./configure --prefix=/usr CXXFLAGS="-std=gnu++14" && make clean && make
        $ make install

As an additional side-note, to enable decoding from an RTL-SDR device, you can compile the [rtl-sdr][rtl-sdr] utilities (ie. rtl_fm) in Cygwin using the following steps:

        $ apt-cyg install libusb1.0-devel libtool
        $ git clone git://git.osmocom.org/rtl-sdr.git
        $ cd rtl-sdr
        $ autoreconf -i && ./configure --prefix=/usr && make
        $ make install

Ensure the RTL-SDR device has the WinUSB driver loaded via [Zadig][zadig] (as is usually required for most RTL-SDR utilities on Windows).

Refer to [[Use cases|Use-cases]] for example usage of rtl_fm with redsea.

[liquid-dsp]: https://github.com/jgaeddert/liquid-dsp
[mingw64-redsea]: https://build.opensuse.org/package/show/home:mnhauke:mingw:win64:sdr/mingw64-redsea
[wsl]: https://docs.microsoft.com/en-us/windows/wsl/install
[cygwin]: https://www.cygwin.com/
[rtl-sdr]: https://osmocom.org/projects/rtl-sdr/wiki/Rtl-sdr
[zadig]: https://zadig.akeo.ie/
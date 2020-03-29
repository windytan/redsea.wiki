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

Redsea can also be cross-compiled on Windows via MinGW - see [minwgw64-redsea][mingw64-redsea] on OBS.

[liquid-dsp]: https://github.com/jgaeddert/liquid-dsp
[mingw64-redsea]: https://build.opensuse.org/package/show/home:mnhauke:mingw:win64:sdr/mingw64-redsea
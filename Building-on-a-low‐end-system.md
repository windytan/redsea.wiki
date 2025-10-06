Compiling and linking C++ code – also known as building – takes a lot of computer resources. These tricks can help you compile redsea on a low-end system like the Raspberry Pi 3 or 4.

## Increase the swap size

Swapping uses part of the RasPi SD card as extra RAM. By default, the swap size might be too small.

### If you have the dphys-swapfile service

Edit the swap settings:

```bash
sudo nano /etc/dphys-swapfile
```

Change the `CONF_SWAPSIZE` to 2048. Then stop and start the service:

```bash
sudo /etc/init.d/dphys-swapfile stop
sudo /etc/init.d/dphys-swapfile start
```

## Limit the number of build threads

The `ninja` build system, used by `meson`, is unfortunately not designed for computers with *many CPU cores* but *little RAM*. It tries to use every core to the fullest and will easily fill up the memory. ([ninja#1441](https://github.com/ninja-build/ninja/issues/1441))

As a workaround, you can use this command to compile with only a single core:

```bash
taskset -c 0 meson compile
```

This will also make your computer draw less current and help avoid undervoltage issues.

## Close the graphical desktop

If possible, exiting the graphical desktop and compiling in the text-only "console" mode leaves a lot more memory for the compiler.

## Cross-compile

Another option is to cross-compile, i.e. use a faster computer to build the software and then just transfer the binary to the Raspberry Pi. It's more complicated and involves quite a bit of setting up. For instance, you'll need to find a cross-compilation toolchain for the target system of your choice. Meson [supports](https://mesonbuild.com/Cross-compilation.html) cross-compilation.
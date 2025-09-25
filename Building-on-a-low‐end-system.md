Compiling and linking C++ code – also known as building – takes a lot of computer resources. These tricks can help you compile redsea on a low-end system like the Raspberry Pi 3 or 4.

## Limit the number of build threads

The `ninja` build system, used by `meson`, is unfortunately not designed for computers with *many CPU cores* but *little RAM*. It will try to use every core to the fullest and will easily fill up the memory. ([ninja#1441](https://github.com/ninja-build/ninja/issues/1441))

As a workaround, you can use this command to compile with only a single core:

```bash
taskset -c 0 meson compile
```

This will also make your computer draw less current and help avoid undervoltage issues.

## Increase the swap size

Swapping takes part of the RasPi SD card and uses it as an extension of the RAM.

Edit the swap settings:

```bash
sudo nano /etc/dphys-swapfile
```

Change the `CONF_SWAPSIZE` to 2048. Then stop and start the service:

```bash
sudo /etc/init.d/dphys-swapfile stop
sudo /etc/init.d/dphys-swapfile start
```

